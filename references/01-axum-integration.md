# 第 2 层：Axum 生产集成

> 前置：[SKILL.md](../SKILL.md) 的最小应用已跑通。本层把"能跑"变成"能上线"。
> 需要具体签名查 [02-api-reference.md](02-api-reference.md)；要加 JWT/OAuth2/SSO/WebSocket 等能力去 [03-features.md](03-features.md)。

## 1. 初始化：三条路径怎么选

| 路径 | 适用场景 | 失败行为 |
|------|----------|----------|
| `SaTokenState::builder()...build()` | 应用启动 | 缺 `storage` 等配置错误直接 panic |
| `SaTokenConfig::builder()...try_build()?` + `try_init_manager` | 库代码、测试、需要 `Result` | 返回 `ConfigError` / `AlreadyInitialized` |
| `SaTokenConfig::builder()...build_config()` + `SaTokenManager::new` | 多实例、不想污染全局 | 只产出 manager，不注册全局 |

库代码推荐写法：

```rust
use std::sync::Arc;
use sa_token_plugin_axum::*;

fn init_global() -> Result<(), SaTokenError> {
    let manager = SaTokenConfig::builder()
        .storage(Arc::new(MemoryStorage::new()))
        .timeout(7_200)
        .auto_renew(false)             // 0.2 默认即 false
        .try_build()?;                 // 缺 storage / JWT 密钥非法 → ConfigError

    if let Err(e) = StpUtil::try_init_manager(manager) {
        if !matches!(e, SaTokenError::AlreadyInitialized) {
            return Err(e);
        }
    }
    Ok(())
}
```

- `AlreadyInitialized` 不会替换全局 manager；`build()` 路径只 warn，`try_init_manager` 返回 `Err`。
- 测试里无法重置全局 manager：要么进程内只初始化一次并串行鉴权测试，要么直接用 `SaTokenManager` 实例方法测业务逻辑。
- `.build_config()` 只产出配置，不建 Manager、不初始化 `StpUtil`。

## 2. 路由分层

### 方式 A：单 Layer + exclude

适合路由少、公开路径固定的项目。所有 `.route()` 在前，Layer 在后。

```rust
let path_auth = PathAuthConfig::new()
    .include(vec!["/**".into()])
    .exclude(vec![
        "/".into(),
        "/api/login".into(),
        "/api/health".into(),
    ])
    .check_token_on_exclude(false);    // 纯公开接口不打存储

let app = Router::new()
    .route("/", get(index))
    .route("/api/health", get(health))
    .route("/api/login", post(login))
    .route("/api/me", get(me))
    .layer(SaTokenLayer::with_path_auth(state.clone(), path_auth));
```

### 方式 B：拆 Router（推荐）

公开路由天然不经过门禁，不依赖人工维护 `exclude`。

```rust
let public = Router::new()
    .route("/api/health", get(health))
    .route("/api/login", post(login));

let protected = Router::new()
    .route("/api/me", get(me))
    .route("/api/users", get(list_users))
    .layer(SaTokenLayer::with_path_auth(
        state.clone(),
        PathAuthConfig::new().include(vec!["/**".into()]),
    ));

let app = public.merge(protected);
```

### 需要共享 state 时

只有要把 `SaTokenState` / manager / OAuth2 / SSO 等传给 handler 时才引入 `AppState`：

```rust
#[derive(Clone)]
struct AppState {
    sa_token: SaTokenState,
}

let app = Router::new()
    .route("/api/me", get(me))
    .layer(SaTokenLayer::with_path_auth(state.clone(), path_auth))
    .with_state(AppState { sa_token: state });
```

顺序约束：

- `.route()` 全部先注册；`.layer()` 只包裹调用时已存在的路由。
- `.with_state(...)` 放最后；handler 用 `State<AppState>` 提取。
- `SaTokenLayer` 自己持有 `SaTokenState`，不依赖 Router 的 state 泛型，所以没共享需求时不必 `with_state`。
- `state.manager` 是公开字段（示例用它直接登录），但业务优先 `StpUtil`，避免绕开账号体系与事件。

## 3. 完整错误映射

第 1 层的最小映射只处理常见 401/403。生产版要覆盖全部变体：

```rust
use axum::{
    http::StatusCode,
    response::{IntoResponse, Response},
    Json,
};
use sa_token_plugin_axum::SaTokenError;

pub enum ApiError {
    Unauthorized(String),
    Forbidden(String),
    BadRequest(String),
    Unavailable(String),
    Internal(String),
}

impl From<SaTokenError> for ApiError {
    fn from(err: SaTokenError) -> Self {
        use SaTokenError::*;
        let message = err.to_string();
        match err {
            NotLogin | TokenNotFound | TokenExpired | TokenEmpty | TokenTooShort
            | TokenInactive | InvalidToken(_) | SessionNotFound | LoginIdNotNumber
            | AccountBanned(_) | AccountKickedOut | AccountReplaced
            | NotSafe(_) | SameTokenInvalid | BasicAuthFailed { .. }
            | SignInvalid | SignTimestampExpired
            | TempTokenNotFound | TempTokenExpired => ApiError::Unauthorized(message),

            PermissionDenied | PermissionDeniedDetail(_) | RoleDenied(_)
            | TerminalDenied { .. } | DisableService { .. } => ApiError::Forbidden(message),

            StorageError(_) => ApiError::Unavailable(message),

            InvalidNonceFormat | InvalidNonceTimestamp | NonceAlreadyUsed
            | RefreshTokenNotFound | RefreshTokenInvalidData
            | RefreshTokenMissingLoginId | RefreshTokenInvalidExpireTime => {
                ApiError::BadRequest(message)
            }

            NotInitialized | ConfigError(_) | SerializationError(_) | InternalError(_) => {
                ApiError::Internal(message)
            }

            other => ApiError::BadRequest(other.to_string()),
        }
    }
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let (status, message) = match self {
            ApiError::Unauthorized(m) => (StatusCode::UNAUTHORIZED, m),
            ApiError::Forbidden(m) => (StatusCode::FORBIDDEN, m),
            ApiError::BadRequest(m) => (StatusCode::BAD_REQUEST, m),
            ApiError::Unavailable(m) => (StatusCode::SERVICE_UNAVAILABLE, m),
            ApiError::Internal(m) => (StatusCode::INTERNAL_SERVER_ERROR, m),
        };
        (
            status,
            Json(serde_json::json!({ "code": status.as_u16(), "message": message })),
        )
            .into_response()
    }
}
```

状态码口径：

| 状态 | 场景 |
|------|------|
| 401 | 未登录、token 缺失/无效/过期、被踢/顶号/封禁、二次认证未通过 |
| 403 | 缺权限、缺角色、终端不符、服务级禁用 |
| 400 | OAuth2 / SSO 协议错误、Nonce 重放、Refresh Token 数据错误 |
| 503 | `StorageError`：存储抖动，可重试 |
| 500 | `NotInitialized`、`ConfigError`、`SerializationError`、`InternalError` |

注意：

- Layer 的 401/503 是插件自己产出的响应，格式与业务 `ApiError` 不同；需要统一响应体时，在前端/网关兼容两种结构，或把 Layer 当兜底、入口统一用宏。
- `err.is_auth_error()` / `err.is_authz_error()` 可做粗分类，但不要用它代替显式映射，新变体容易落错桶。

## 4. Extractor 与请求上下文

```rust
use sa_token_plugin_axum::*;

async fn me_extractor(SaTokenExtractor(token): SaTokenExtractor) -> String {
    token.as_str().to_string()
}
```

插件还导出 `OptionalSaTokenExtractor`、`LoginIdExtractor`，解构方式相同；内部类型以插件导出为准。Extractor 依赖 Layer 写入的上下文，未挂 Layer 时不要用。

Layer 执行后，handler 内可无参调用：

```rust
let token = StpUtil::get_token_value()?;
let login_id = StpUtil::get_login_id_as_string().await?;
let id_num = StpUtil::get_login_id_as_long().await?;   // 非数字 → LoginIdNotNumber
let logged_in = StpUtil::is_login_current();           // 弱校验：只看上下文
StpUtil::check_login_current_async().await?;           // 强校验：查存储
StpUtil::logout_current().await?;
```

没有请求上下文的地方（后台任务、定时任务、MQ worker、`tokio::spawn`）：

```rust
let token = StpUtil::login("10001").await?;
StpUtil::check_permission("10001", "user:list").await?;
StpUtil::logout(&token).await?;
```

`tokio::spawn` 不会继承 `SaTokenContext`；把 `login_id` / `token` 作为参数传进去。

## 5. Token 传输

### Bearer（API / SPA 推荐）

```rust
let state = SaTokenState::builder()
    .storage(Arc::new(MemoryStorage::new()))
    .token_name("Authorization")
    // 不配 token_prefix → 自动剥离 "Bearer "
    .build();
```

```http
Authorization: Bearer <token>
```

- 配置了 `.token_prefix("Bearer ")` 后只认该前缀；配了别的值则 `Bearer` 不兼容。
- 只允许 Header 时，显式 `is_read_header(true)` 并关闭 Cookie/query 通道。

### Cookie（浏览器会话）

```rust
let state = SaTokenState::builder()
    .storage(Arc::new(MemoryStorage::new()))
    .is_write_cookie(true)
    .cookie_http_only(true)
    .build();
```

- 默认 `is_write_cookie = false`，登录不会自动 `Set-Cookie`。
- 登录成功后在响应路径调用 core 的 `write_token_cookie(res, token, config)`；登出调用 `delete_token_cookie`。文档没有给出 Axum handler 级封装示例，落地前先确认插件导出的响应适配类型；无法确认就保持 Bearer。
- 读取顺序 Header → Cookie → Query（`is_read_body` 实际指 query/param）。

## 6. 测试

```rust
use axum::{body::Body, http::{Request, StatusCode}};
use tower::ServiceExt; // oneshot

#[tokio::test]
async fn me_requires_login() {
    let app = build_app().await; // 你的构建函数：完成初始化并返回 Router

    let res = app
        .clone()
        .oneshot(Request::builder().uri("/api/me").body(Body::empty()).unwrap())
        .await
        .unwrap();
    assert_eq!(res.status(), StatusCode::UNAUTHORIZED);
}

#[tokio::test]
async fn me_returns_login_id() {
    let app = build_app().await;
    let token = StpUtil::login("10001").await.unwrap();

    let res = app
        .oneshot(
            Request::builder()
                .uri("/api/me")
                .header("Authorization", format!("Bearer {token}"))
                .body(Body::empty())
                .unwrap(),
        )
        .await
        .unwrap();
    assert_eq!(res.status(), StatusCode::OK);
}
```

- 同进程只初始化一次全局 manager；测试并行会互相影响登录态，鉴权用例建议串行或每例用独立 `SaTokenManager`。
- 至少覆盖：无 token（401）、有 token 无权限（403）、有 token 有权限（200）。503 需要故障注入或 mock 存储。

## 7. 多实例存储

```rust
let storage = RedisStorage::new("redis://localhost:6379/0", "sa-token:").await?;

let state = SaTokenState::builder()
    .storage(Arc::new(storage))
    .timeout(86_400)
    .build();
```

- 多实例必须共享 Redis / DB；`MemoryStorage` 只适合单进程与测试。
- `DatabaseStorage` 不支持 `get_del` / CAS / `set_if_absent` / `list_*` / `scan`；依赖原子消费的能力（nonce、在线索引、多端列表）不要选 database。
- Redis `pool_size` 默认 10，可用 `new_with_pool(url, prefix, n)` 调整。

## 8. 排错表

| 现象 | 常见原因 | 处理 |
|------|----------|------|
| 所有请求 401 | 登录接口没进 `exclude`；Header 名不是 `token_name`；前缀不匹配 | 检查 `exclude` 与 `token_name` / `token_prefix` |
| 登录成功但后续 401 | 用了另一套存储/实例；`MemoryStorage` 多实例 | 统一后端，多实例换 Redis |
| 200 但 `login_id` 为空 | exclude 软登录打存储失败；纯公开接口未关 `check_token_on_exclude` | `.check_token_on_exclude(false)` 或按匿名处理 |
| 403 但用户有权限 | 登录体系用错（`StpUtil::login` 永远 default）；权限未 seed / 被覆盖；Ant 层级不匹配 | 换 `login_with_type` / `SaLogic`；核对权限串 |
| 500 而不是 401 | 错误映射把 `TokenExpired` / `TokenNotFound` 归到 `_ => 500` | 用第 3 节完整映射 |
| 503 | 存储不可用 | 静默重试，**不要**清前端登录态 |
| 测试互相污染 | 全局 manager 单例，并行登录 | 串行化鉴权测试或改用独立 manager |
| 多实例在线状态不一致 | `OnlineManager::local()` | `OnlineManager::distributed(dao)` |

## 9. 上线检查

- 所有 `route` 在 `layer` 之前；`with_state` 在最后（如果用了）。
- 匿名路由在 `exclude` 中，或位于独立的公开 Router。
- 纯公开接口设置了 `check_token_on_exclude(false)`。
- 错误映射 401/403/400/503/500 分开，没有"一律 500"。
- `StpUtil::login` 只用于 default 体系；管理端用 `login_with_type` / `TokenBuilder`。
- 生产存储为 Redis 或 DB，多实例共用。
- 监听器不阻塞登录主链路（重活放队列）。
- 前端收到 503 时重试，不清登录态。

## 下一步

- 查具体方法 / 配置项 / 宏 / 错误变体：[02-api-reference.md](02-api-reference.md)。
- 接扩展能力：[03-features.md](03-features.md)。
