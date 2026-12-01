# 第 3 层：API 速查（sa-token-rust 0.2.x）

> 前置：[第 2 层](01-axum-integration.md) 的生产写法。本文件是**查询手册**，按需跳转，不建议通读。
> 要接扩展能力（JWT/OAuth2/SSO/Redis 等）：[03-features.md](03-features.md)。

只记录文档与 `examples/` 中确认过的 API；标注"文档未注明"的默认值不要当成事实使用。

## 目录

1. [Crate 与 feature](#1-crate-与-feature)
2. [初始化](#2-初始化)
3. [Builder 配置项](#3-builder-配置项)
4. [StpUtil](#4-stputil)
5. [PathAuthConfig](#5-pathauthconfig)
6. [Layer 与 Extractor](#6-layer-与-extractor)
7. [宏](#7-宏)
8. [token_io](#8-token_iocore)
9. [错误](#9-错误)
10. [存储](#10-存储)
11. [0.2 迁移对照](#11-02-迁移对照)

## 1. Crate 与 feature

| Crate | 用途 |
|-------|------|
| `sa-token-plugin-axum` | Axum 一体化：核心类型 + 宏 + 存储 feature |
| `sa-token-core` | 核心（插件已重导出大部分类型） |
| `sa-token-adapter` | `SaRequest` / `SaResponse` / `SaStorage` / 序列化器 |
| `sa-token-plugin-common` | `SaTokenState`、rejection |
| `sa-token-storage-memory` / `-redis` / `-database` | 存储实现 |

插件 feature：`memory`（默认）、`redis`、`database`、`full`。core/根 crate 另有 `fory`、`sso-http`。

> 不要依赖 `sa-token-plugin-*-core`：0.2 已删除，统一改为 `sa-token-plugin-common`。
>
> 只依赖插件时，统一用 `use sa_token_plugin_axum::*;` 或 `sa_token_plugin_axum::Xxx`。代码里出现 `use sa_token_core::...` 子模块路径（`router` / `event` / `oauth2` / `sso`）时，必须把 `sa-token-core` 加成直接依赖；传递依赖不能直接 `use`。

## 2. 初始化

```rust
// 应用启动（会 panic；内部完成 StpUtil 全局注册）
let state = SaTokenState::builder()
    .storage(Arc::new(MemoryStorage::new()))
    .token_name("Authorization")
    .timeout(86_400)
    .build();

// 库 / 测试 / 需要 Result
fn init_global() -> Result<(), SaTokenError> {
    let manager = SaTokenConfig::builder()
        .storage(Arc::new(MemoryStorage::new()))
        .timeout(7_200)
        .try_build()?;                 // 缺 storage、JWT 密钥非法 → ConfigError

    if let Err(e) = StpUtil::try_init_manager(manager) {
        if !matches!(e, SaTokenError::AlreadyInitialized) {
            return Err(e);
        }
    }
    Ok(())
}
```

| API | 行为 |
|-----|------|
| `StpUtil::try_init_manager(m)` | 成功 / `AlreadyInitialized`（不 panic，不替换已有 manager） |
| `StpUtil::try_get_manager()` | 成功 / `NotInitialized` |
| `StpUtil::init_manager(m)` | 已废弃；失败 panic |
| `StpUtil::is_login(...)` | 未初始化时返回 `false`，不报错 |
| `StpUtil::event_bus()` | `Option<&SaTokenEventBus>` |
| `StpUtil::register_listener(...)` | 同步；未初始化静默跳过 |

## 3. Builder 配置项

`SaTokenState::builder()` 与 `SaTokenConfig::builder()` 共享同名链式方法。

| 方法 | 作用 | 默认值 |
|------|------|--------|
| `.storage(Arc<dyn SaStorage>)` | 存储后端 | 必填（缺失 panic / `ConfigError`） |
| `.timeout(secs)` | 登录有效期（秒） | 文档未注明 |
| `.active_timeout(secs)` | 无活跃超时，超时 → `TokenInactive` | 文档未注明 |
| `.auto_renew(bool)` | 读 token 时是否写回 TTL | `false`（0.2） |
| `.renew_threshold(secs)` | 自动续期阈值（配合 `auto_renew`） | 文档未注明 |
| `.token_name(&str)` | token 键名 | `"sa-token"` |
| `.token_prefix(&str)` | 强制前缀；`None` 时自动剥 `Bearer ` | `None` |
| `.is_read_header(bool)` | 从 Header 读 | 文档未注明 |
| `.is_read_cookie(bool)` | 从 Cookie 读 | 文档未注明 |
| `.is_read_body(bool)` | 从 query/param 读（名为 body，实为 query） | 文档未注明 |
| `.is_write_cookie(bool)` | 是否允许写 Cookie | `false` |
| `.cookie_http_only(bool)` | Cookie HttpOnly | 文档未注明 |
| `.token_style(TokenStyle)` | token 形态 | `Uuid` |
| `.jwt_secret_key(&str)` | JWT 密钥 | JWT 风格必填 |
| `.jwt_algorithm(&str)` | HS256 / HS384 / HS512 / RS256 / RS384 / RS512 / ES256 / ES384 | `HS256` |
| `.jwt_issuer(&str)` / `.jwt_audience(&str)` | 设置后强制校验 | 无 |
| `.jwt_fallback_on_error(bool)` | JWT 失败是否退化 UUID | `false` |
| `.enable_nonce(bool)` / `.nonce_timeout(secs)` | Nonce 防重放 | 关闭 / `-1`（无 TTL） |
| `.enable_refresh_token(bool)` / `.refresh_token_timeout(secs)` | Refresh Token | 关闭 / `604800` |
| `.is_concurrent(bool)` | 是否允许多端同时在线 | `true` |
| `.role_wildcard(bool)` | 角色也用 Ant 通配 | `false`（精确匹配） |
| `.sign_secret_key(&str)` / `.sign_window_secs(n)` | 请求签名 | 密钥必填才可用 |
| `.serializer(SharedSerializer)` | 存储编码 | JSON |
| `.register_listener(Arc<dyn SaTokenListener>)` | 注册事件监听器 | 无 |
| `.event_bus(SaTokenEventBus)` | 注入自定义分发策略 | 默认总线 |

Token-Session 相关（文档提及，默认值未注明）：`right_now_create_token_session`、`token_session_check_login`、`is_logout_keep_token_session`。

> `SaTokenState::builder()` 覆盖常用配置；若某个 setter 在当前版本不存在，退回 `SaTokenConfig::builder()` + `try_build()` 再自行初始化 `StpUtil`。

## 4. StpUtil

### 登录与登出

| API | 说明 |
|-----|------|
| `login(login_id)` | 登录默认 `default` 体系，返回 token |
| `login_with_extra(login_id, json)` | 带 extra_data，仍固定 default |
| `login_with_type(login_id, login_type)` | 显式账号体系 |
| `builder(login_id)....login(None)` | 链式登录；`Some(id)` 可覆盖 id |
| `logout(&token)` / `logout_current()` | 登出 |
| `logout_by_login_id(id)` | 当前上下文的 login_type，否则 default |
| `kick_out(id)` / `kick_out_with_type(type, id)` | 强制下线（标记 KickOut） |
| `kick_out_by_token(&token)` | 按单个 token 踢下线 |
| `kick_out_batch(&ids)` | 批量踢人（接收切片） |

`TokenBuilder` 方法：`.login_type("admin")`、`.device("pc")`、`.extra_data(json)`、`.nonce("...")`（需 `enable_nonce`）、`.expire_at(DateTime<Utc>)`、`.expire_at_unix(secs)`；`expire_time` 是废弃别名。

### 当前请求上下文

| API | 说明 |
|-----|------|
| `get_token_value()` | 当前 token（`TokenValue`） |
| `get_login_id_as_string()` | 当前 login_id |
| `get_login_id_as_long()` | 数字 login_id，非数字 → `LoginIdNotNumber` |
| `is_login_current()` | 弱校验：只看上下文有无 token |
| `check_login_current_async()` | 强校验：token 且存储仍有效 |
| `logout_current()` | 登出当前 token |

解析当前 login_type 的规则：多数非登录 API 优先用请求上下文，否则回落 `default`；显式 `*_with_type` 不猜测。

### 登录态查询

| API | 说明 |
|-----|------|
| `is_login(&token)` | token 是否有效 |
| `check_login(&token)` | 无效则 `Err` |
| `is_login_by_login_id(id)` | 该账号是否有有效 token |
| `get_login_id(&token)` | 从 token 取 login_id |
| `get_token_info(&token)` | `TokenInfo` |
| `get_token_timeout(&token)` | `Option<i64>` 剩余秒数 |
| `renew_timeout(&token, secs)` | 重置为 now+secs（不是累加） |

### 账号 Session

| API | 说明 |
|-----|------|
| `set_session_value(login_id, key, value)` | 按 login_id + 当前 login_type |
| `get_session_value::<T>(login_id, key)` | `Option<T>`；反序列化失败为 `Err` |
| `get_token_session(&token)` / `get_token_session_current()` | 按 token 的 Session |
| `save_token_session(&token, &sess)` / `delete_token_session(&token)` | 保存 / 删除 |

### 权限与角色

| API | 返回 | 说明 |
|-----|------|------|
| `set_permissions(id, Vec<String>)` / `set_roles(...)` | `Result<()>` | **覆盖** |
| `add_permission(id, perm)` | `Result<()>` | 追加 |
| `get_permissions(id)` / `get_roles(id)` | `Vec<String>` | 查询 |
| `has_permission(id, "user:add")` | `bool` | 未初始化 → `false` |
| `has_all_permissions(id, &[...])` / `has_any_permission(id, &[...])` | `bool` | 别名 `has_permissions_and` / `has_permissions_or` |
| `has_role(id, "admin")` | `bool` | 默认精确匹配 |
| `check_permission(id, p)` / `check_role(id, r)` | `Result<()>` | 失败向上抛 |
| `*_with_type(type, id, ...)` | 同上 | 显式账号体系 |

`has_*` 一律 `bool`，禁止 `?`。`check_*` 才返回 `Result`。

### 安全能力

| API | 说明 |
|-----|------|
| `open_safe("transfer", 300)` / `check_safe("transfer")` | 二级认证，单位秒，绑定当前 token |
| `disable(id, secs)` / `disable_with_type(type, id, secs)` | 封禁 |
| `disable_level(id, service, level, secs)` | 按服务等级封禁 |
| `get_disable_level(id, service)` / `check_disable(id)` / `untie_disable(id, service)` | 查询 / 校验 / 解封 |
| `get_same_token()` / `check_same_token(&t)` / `refresh_same_token()` | 集群 Same-Token（当前值与上一值都有效） |
| `sign_params(BTreeMap)` / `check_sign(&signed)` | 请求签名（需 `sign_secret_key`） |
| `create_temp_token("reset:user_1", 300)` / `parse_temp_token(&t)` / `delete_temp_token(&t)` | 短时令牌 |
| `http_basic::check("sa-token", "admin:secret")` | HTTP Basic 校验（realm, 账号:密码） |

### 多账号

| API | 说明 |
|-----|------|
| `StpUtil::stp_logic("admin")` | 返回绑定 login_type 的 `SaLogic` 门面 |
| `manager.stp_logic("admin")` | 同上 |
| `SaLogic::new("admin", manager.clone())` | 手动构造 |
| `put_stp_logic` / `remove_stp_logic` | **废弃空操作**，不报错也不生效 |

`SaLogic` 是廉价 Clone 门面（manager 克隆 + 固定 login_type），没有全局注册表。

## 5. PathAuthConfig

```rust
use sa_token_plugin_axum::*;

let cfg = PathAuthConfig::new()
    .include(vec!["/**".into()])
    .exclude(vec!["/api/login".into()])
    .check_token_on_exclude(false)
    .validator(|login_id| !login_id.is_empty());
```

| 方法 / 项 | 说明 |
|-----------|------|
| `include` | 需要鉴权的 Ant 风格路径 |
| `exclude` | 放行路径 |
| `check_token_on_exclude(bool)` | exclude 是否仍做软登录；默认 `true` |
| `validator(fn(&str) -> bool)` | 对"需要鉴权且 token 有效"的 login_id 附加校验 |
| `check(path)` | 是否 `need_auth` |
| `validate_login_id(id)` | 走 validator |

规则：`need_auth = 匹配 include 且不匹配 exclude`。

| 模式 | 含义 |
|------|------|
| `/**` | 全部 |
| `/api/**` | 前缀匹配 |
| `/api/*` | 仅一层（`/api/a` 命中，`/api/a/b` 不命中） |
| `*.html` | 后缀 |
| `/exact` | 精确 |

底层流水线：

```rust
let flow = run_auth_flow(&adapter, &manager, Some(&cfg)).await;
flow.should_service_unavailable(); // 503：存储抖动
flow.should_reject();              // 401：缺失 / 无效 / 过期
flow.login_id;                     // Option<String>
flow.run(handler_future).await;    // 在 SaTokenContext::scope 内执行
```

`path_config = None`：不按路径拒绝，有 token 才校验并填上下文。

## 6. Layer 与 Extractor

| API | 说明 |
|-----|------|
| `SaTokenLayer::with_path_auth(state, cfg)` | 路径门禁 + 填上下文 |
| `SaTokenLayer::new(state)` | 有 token 校验收，匿名放行 |
| `SaTokenExtractor` | 解构取当前 token |
| `OptionalSaTokenExtractor` | 解构取可选 token |
| `LoginIdExtractor` | 解构取当前 login_id |

```rust
async fn me(SaTokenExtractor(token): SaTokenExtractor) -> String {
    token.as_str().to_string()
}
```

## 7. 宏

| 宏 | 作用 |
|----|------|
| `#[sa_check_login]` | 必须登录（`check_login_current_async` 强校验） |
| `#[sa_check_permission("user:add")]` | 检查单个权限 |
| `#[sa_check_role("admin")]` | 检查单个角色 |
| `#[sa_check_permissions_and("a", "b")]` / `#[sa_check_permissions_or(...)]` | 多权限 |
| `#[sa_check_roles_and("a", "b")]` / `#[sa_check_roles_or(...)]` | 多角色 |
| `#[sa_check_or(...)]` | 权限或角色组合 |
| `#[sa_check_safe("transfer")]` | 二级认证 |
| `#[sa_check_disable]` | 封禁检查 |
| `#[sa_check_terminal("pc")]` | 终端/设备匹配 |
| `#[sa_check_http_basic("admin:secret")]` | HTTP Basic |
| `#[sa_check_same_token]` | Same-Token |
| `#[sa_ignore]` | 本函数不插入宏检查；不绕过 Layer |

约束：

- 目标必须是 `async fn`，返回 `Result<T, E>` 且 `E: From<SaTokenError>`。
- `#[sa_ignore]` 与 `#[sa_check_*]` 同时出现 → 编译期报错。

## 8. token_io（core）

| 函数 | 作用 |
|------|------|
| `read_token(&req, config)` | 按 `is_read_*` 顺序读取并应用前缀 |
| `apply_token_prefix(raw, prefix)` | `None`：兼容剥离 `Bearer `；`Some(p)`：强制前缀 |
| `write_token_cookie(&mut res, token, config)` | 仅 `is_write_cookie == true` 时写入 |
| `delete_token_cookie(&mut res, config)` | 同上开关下清除（`max_age = 0`） |
| `read_token_from_maps(headers, query, config)` | WebSocket 等 map 场景 |

`SaRequest` / `SaResponse` 是适配层 trait；普通 Axum 应用不要自己实现。

## 9. 错误

`SaTokenResult<T> = Result<T, SaTokenError>`。`err.is_auth_error()` / `err.is_authz_error()` 可做粗分类。

| 分组 | 变体 |
|------|------|
| Token / 登录 | `TokenNotFound`、`InvalidToken(String)`、`TokenExpired`、`NotLogin`、`TokenInactive`、`TokenEmpty`、`TokenTooShort`、`LoginIdNotNumber`、`SessionNotFound` |
| 授权 | `PermissionDenied`、`PermissionDeniedDetail(String)`、`RoleDenied(String)`、`TerminalDenied { expected, actual }` |
| 账号安全 | `AccountBanned(String)`、`AccountKickedOut`、`AccountReplaced`、`NotSafe(String)`、`DisableService { service, level }`、`SameTokenInvalid`、`BasicAuthFailed { realm }`、`SignInvalid`、`SignTimestampExpired`、`TempTokenNotFound`、`TempTokenExpired` |
| 初始化 | `NotInitialized`、`AlreadyInitialized` |
| 存储 / 配置 / 编码 | `StorageError(String)`、`ConfigError(String)`、`SerializationError(String)`、`InternalError(String)` |
| OAuth2 | `OAuth2ClientNotFound`、`OAuth2InvalidCredentials`、`OAuth2ClientIdMismatch`、`OAuth2RedirectUriMismatch`、`OAuth2CodeNotFound`、`OAuth2AccessTokenNotFound`、`OAuth2RefreshTokenNotFound`、`OAuth2InvalidRefreshToken`、`OAuth2InvalidScope`、`OAuth2PkceRequired`、`OAuth2PkceMismatch`、`OAuth2TokenRevokeFailed(String)`、`OAuth2UnsupportedGrant`、`OAuth2PkceRequiredForPublicClient` |
| SSO | `InvalidTicket`、`TicketExpired`、`ServiceMismatch`、`SsoSessionNotFound`、`SsoSignInvalid` |
| Nonce / Refresh | `NonceAlreadyUsed`、`InvalidNonceFormat`、`InvalidNonceTimestamp`、`RefreshTokenNotFound`、`RefreshTokenInvalidData`、`RefreshTokenMissingLoginId`、`RefreshTokenInvalidExpireTime` |

推荐 HTTP 映射：

| 状态 | 变体 |
|------|------|
| 401 | Token/登录全部、账号安全全部（`NotSafe` 可视为需二次认证） |
| 403 | 授权全部（含 `DisableService`） |
| 400 | OAuth2 / SSO 协议错误、Nonce 重放、Refresh Token 类 |
| 503 | `StorageError` |
| 500 | `NotInitialized`、`ConfigError`、`SerializationError`、`InternalError` |

## 10. 存储

| 能力 | Memory | Redis | Database |
|------|--------|-------|----------|
| get / set / delete | 是 | 是 | 是 |
| `get_del` / CAS / `set_if_absent` | 是 | 是 | **不支持** |
| `list_*` / `scan` | 是 | 是 | **不支持** |

构造：

```rust
// Memory
let storage = Arc::new(MemoryStorage::new());
storage.cleanup_expired().await; // 可选

// Redis
let storage = RedisStorage::new("redis://:pass@localhost:6379/0", "sa-token:").await?;
let storage = RedisStorage::connect("redis://localhost:6379/0").await?;
let storage = RedisStorage::builder()
    .host("localhost").port(6379).pool_size(10).key_prefix("sa-token:")
    .build().await?;

// Database（PostgreSQL）
let storage = DatabaseStorage::new("postgres://user:pass@localhost/db").await?;
```

`database` 后端不要用于依赖原子消费/列表的能力（nonce、在线索引、多端列表）。

序列化：默认 JSON；`fory` feature 启用二进制（写入带魔数 `\u{0001}STF`，读取兼容存量 JSON）。滚动升级时先全节点具备 fory 再切写路径。

## 11. 0.2 迁移对照

| 已移除 / 废弃 | 替代 |
|---------------|------|
| `SaStorage::keys` | `SaStorage::scan` 直到 `next_cursor == 0` |
| 直接握 `SaStorage` | `SaTokenDao` |
| `sa-token-plugin-*-core` | `sa-token-plugin-common` |
| `FrameworkAdapter` | `SaTokenPlugin` |
| `init_manager` 主路径 | `try_init_manager` / `try_build` |
| `put_stp_logic` / 全局注册 | `SaLogic::new` / `StpUtil::stp_logic` |
| 进程内 OAuth2/SSO HashMap | Dao 后端存储 |
| 读 token 顺带续期 | `auto_renew` 默认 `false` |
