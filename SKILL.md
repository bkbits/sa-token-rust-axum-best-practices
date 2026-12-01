---
name: sa-token-rust-axum-best-practices
description: Axum 项目集成 sa-token-rust 0.2.x 的实践指南。用于编写或评审登录鉴权代码：SaTokenState 初始化、SaTokenLayer 与 PathAuthConfig 路径鉴权、sa_check_* 宏、StpUtil 登录态/权限/会话、401/403/503 错误映射，以及 Redis 存储、JWT、OAuth2、SSO、多账号、WebSocket 与在线用户等扩展能力。当任务涉及 Axum 鉴权中间件、权限校验、token 读写、登录态排查或从 0.1.x 迁移时使用。
---

# sa-token-rust × Axum 最佳实践

面向 `sa-token-rust` 0.2.x + `axum` 0.8。本文件是**第一层：最小可运行**。先让应用跑起来，再按需往下读。

## 分层阅读路径

| 层 | 文件 | 什么时候读 |
|----|------|-----------|
| 1 | 本文件 | 首次接入，要一个能跑的最小应用 |
| 2 | [references/01-axum-integration.md](references/01-axum-integration.md) | 上线前做对：路由分层、完整错误映射、测试、多实例 |
| 3 | [references/02-api-reference.md](references/02-api-reference.md) | 查方法、配置项、宏、错误变体、存储能力 |
| 4 | [references/03-features.md](references/03-features.md) | 接 Redis、JWT、OAuth2、SSO、多账号、WebSocket 等 |

规则：先按第 1 层写代码；遇到"要上线/要排错"读第 2 层；需要具体签名读第 3 层；要加扩展能力读第 4 层。不要一开始把所有参考文件全量加载。

## 五条铁律

1. **只依赖 `sa-token-plugin-axum`**，一行 `use sa_token_plugin_axum::*;`。0.2 已删除 `sa-token-plugin-*-core`；只依赖插件时不要写 `use sa_token_core::...`（传递依赖不能直接 `use`），需要 `router` / `event` / `oauth2` / `sso` 子模块时再显式添加 `sa-token-core`。
2. **全局只初始化一次**。应用启动用 `SaTokenState::builder()...build()`；库、测试用 `SaTokenConfig::builder()...try_build()?` + `StpUtil::try_init_manager(...)`，把 `AlreadyInitialized` 视为成功。
3. **Router 顺序固定**：先注册全部 `.route()`，再 `.layer(SaTokenLayer::with_path_auth(...))`；若用 `.with_state(...)`，放在最后。`layer` 之后追加的路由不受保护。
4. **匿名路由必须写进 `PathAuthConfig::exclude`**；`#[sa_ignore]` 只跳过宏检查，不跳过 Layer。`include` 不能为空。
5. **状态码分开**：401 未登录 / token 无效，403 授权不足，503 存储抖动。`has_*` 返回 `bool`，`check_*` 才返回 `Result`。

## 最小应用

### Cargo.toml

```toml
[dependencies]
sa-token-plugin-axum = "0.2"          # 默认 features = ["axum-08", "memory"]
axum = "0.8"
tokio = { version = "1", features = ["full"] }
serde = { version = "1", features = ["derive"] }
serde_json = "1"
anyhow = "1"
```

### main.rs

```rust
use std::sync::Arc;
use axum::{
    http::StatusCode,
    response::{IntoResponse, Response},
    routing::{get, post},
    Json, Router,
};
use sa_token_plugin_axum::*;
use serde::{Deserialize, Serialize};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 1) 初始化：build() 内部完成 StpUtil 全局注册
    let state = SaTokenState::builder()
        .storage(Arc::new(MemoryStorage::new()))
        .token_name("Authorization")
        .timeout(86_400)                    // 秒
        .build();

    // 演示权限；生产从用户库/权限中心加载
    StpUtil::set_permissions("10001", vec!["user:list".into()]).await?;

    // 2) 路径门禁：/api/** 需要登录，登录接口放行
    let path_auth = PathAuthConfig::new()
        .include(vec!["/api/**".into()])
        .exclude(vec!["/api/login".into()])
        .check_token_on_exclude(false);

    // 3) route → layer；Layer 自己持有 state，无需 with_state
    let app = Router::new()
        .route("/api/login", post(login))
        .route("/api/me", get(me))
        .route("/api/users", get(list_users))
        .layer(SaTokenLayer::with_path_auth(state.clone(), path_auth));

    let listener = tokio::net::TcpListener::bind("0.0.0.0:3000").await?;
    axum::serve(listener, app).await?;
    Ok(())
}

#[derive(Deserialize)]
struct LoginRequest {
    username: String,
    password: String,
}

#[derive(Serialize)]
struct LoginResponse {
    token: String,
}

async fn login(Json(req): Json<LoginRequest>) -> Result<Json<LoginResponse>, ApiError> {
    let login_id = verify_credentials(&req).await?;
    let token = StpUtil::login(login_id.as_str()).await?; // 固定 default 体系
    Ok(Json(LoginResponse { token: token.to_string() }))
}

async fn verify_credentials(_req: &LoginRequest) -> Result<String, ApiError> {
    // 占位：换成数据库查询 + 密码哈希校验
    Ok("10001".to_string())
}

#[sa_check_login]
async fn me() -> Result<Json<String>, ApiError> {
    Ok(Json(StpUtil::get_login_id_as_string().await?))
}

#[sa_check_permission("user:list")]
async fn list_users() -> Result<Json<Vec<String>>, ApiError> {
    Ok(Json(vec![]))
}
```

### 最小错误类型

同一文件，沿用上面的 `use`。

```rust
pub enum ApiError {
    Unauthorized(String),
    Forbidden(String),
    Internal(String),
}

impl From<SaTokenError> for ApiError {
    fn from(err: SaTokenError) -> Self {
        match err {
            SaTokenError::NotLogin
            | SaTokenError::TokenNotFound
            | SaTokenError::TokenExpired
            | SaTokenError::InvalidToken(_) => ApiError::Unauthorized(err.to_string()),
            e if e.is_authz_error() => ApiError::Forbidden(e.to_string()),
            other => ApiError::Internal(other.to_string()),
        }
    }
}

impl IntoResponse for ApiError {
    fn into_response(self) -> Response {
        let (status, message) = match self {
            ApiError::Unauthorized(m) => (StatusCode::UNAUTHORIZED, m),
            ApiError::Forbidden(m) => (StatusCode::FORBIDDEN, m),
            ApiError::Internal(m) => (StatusCode::INTERNAL_SERVER_ERROR, m),
        };
        (status, Json(serde_json::json!({ "message": message }))).into_response()
    }
}
```

这个精简版不含 503 与协议错误分类。生产用完整映射，见第 2 层。

## 跑通验证

```bash
TOKEN=$(curl -s -X POST localhost:3000/api/login \
  -H 'content-type: application/json' \
  -d '{"username":"demo","password":"demo"}' | jq -r .token)

curl -i localhost:3000/api/me                                  # 401
curl -i localhost:3000/api/me -H "Authorization: Bearer $TOKEN" # 200
curl -i localhost:3000/api/users -H "Authorization: Bearer $TOKEN" # 200（已 seed user:list）
```

`token_prefix` 未配置时会自动剥离 `Bearer `；改过 `token_name` 就换成对应 Header 名。

## 下一步

- 上线前：读 [01-axum-integration.md](references/01-axum-integration.md)，补路由分层、完整错误映射、503 处理、测试与 Redis。
- 查签名：读 [02-api-reference.md](references/02-api-reference.md)。
- 加能力：读 [03-features.md](references/03-features.md)。
