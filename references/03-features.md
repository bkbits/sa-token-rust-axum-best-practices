# 第 4 层：扩展能力接入

> 前置：[第 2 层](01-axum-integration.md) 的基本集成已就绪。本文件按能力分节，**按需跳读**。
> 查具体签名/配置项去 [02-api-reference.md](02-api-reference.md)。

按需接入，不要为了"全都要"把 feature 和依赖堆满。

> 导入说明：本文用 `sa_token_core::...` 写类型路径以便对照文档。若项目只依赖 `sa-token-plugin-axum`，这些类型多数已在 `use sa_token_plugin_axum::*;` 中，可直接使用；需要 `sa_token_core::event` / `::router` / `::oauth2` 这类子模块路径时，把 `sa-token-core` 加成直接依赖。

## 选型速查

| 需求 | 方案 |
|------|------|
| 单机开发 / 测试 | `MemoryStorage`（默认） |
| 多实例共享登录态 | `redis` feature + `RedisStorage` |
| 想少查存储、token 自带信息 | `TokenStyle::Jwt` + `jwt_secret_key` |
| 管理端 + 用户端两套账号 | `login_type` + `TokenBuilder` / `login_with_type` / `SaLogic` |
| 第三方接入、发 access token | OAuth2（`OAuth2Manager`） |
| 多应用单点登录 | SSO（`SsoServer` / `SsoClient`） |
| 实时在线状态、推送、踢人通知 | `OnlineManager` + WebSocket |
| 跨服务共享业务会话 | `DistributedSessionManager` |
| 审计登录/登出/踢人 | `SaTokenListener` + 事件总线 |

---

## 1. 存储与序列化

```toml
sa-token-plugin-axum = { version = "0.2", features = ["redis"] }
```

```rust
let storage = RedisStorage::new("redis://localhost:6379/0", "sa-token:").await?;

let state = SaTokenState::builder()
    .storage(Arc::new(storage))
    .timeout(86_400)
    .build();
```

- `memory`：进程内，重启丢数据，不能跨实例。
- `redis`：生产推荐；`pool_size` 默认 10。
- `database`：PostgreSQL KV；**不支持** `get_del` / CAS / `set_if_absent` / `list_*` / `scan`。
- `fory`（core feature）：二进制编码，更紧凑；默认仍是 JSON。滚动升级先全节点具备 fory，再切写路径。

能力矩阵与构造参数见 [02-api-reference.md §10](02-api-reference.md#10-存储)。

业务层只经 `SaTokenDao`，不要在 service 里直接持有 `SaStorage`。

---

## 2. JWT

```rust
let _state = SaTokenState::builder()
    .storage(Arc::new(MemoryStorage::new()))
    .token_style(TokenStyle::Jwt)
    .jwt_secret_key("change-me-to-a-long-random-secret")
    .jwt_algorithm("HS256")     // 可选
    .jwt_issuer("my-app")       // 可选，设置后强制校验
    .jwt_audience("api")        // 可选
    .build();                   // 内部完成 StpUtil 全局注册
```

```rust
// 独立签发 / 校验（不经过登录流水线）
let jwt = JwtManager::new("secret").set_issuer("my-app").set_audience("api");
let mut claims = JwtClaims::new("user_10086");
claims.set_expiration(3600);            // now + 3600
claims.set_login_type("user");
claims.add_claim("role", serde_json::json!("admin"));

let token = jwt.generate(&claims)?;
let decoded = jwt.validate(&token)?;
```

要点：

- `TokenStyle::Jwt` 必须配非空 `jwt_secret_key`，否则构建失败（`try_build` 返回 `ConfigError`，`build()` panic）。
- `jwt_fallback_on_error` 默认 `false`：生成失败直接报错，不会静默降级 UUID。
- JWT 风格仍写 token 映射/索引，**不是纯无状态**；登出、踢人依旧有效。
- `refresh(token, extend_secs)` 会先验签且 `validate_exp = true`，已过期 token 刷不了。
- `extract_login_id` 不验签，只用于快速识别。

---

## 3. 多账号与终端

`login_type` 隔离 token 映射、Session、权限/角色键空间；`device` 标记终端，参与顶号范围。

```rust
// 默认体系：default
let user_token = StpUtil::login("10001").await?;

// 管理端：显式 login_type
let admin_token = StpUtil::login_with_type("10001", "admin").await?;
let admin_token = StpUtil::builder("10001")
    .login_type("admin")
    .device("pc")
    .login(None)
    .await?;

// 门面：绑定 login_type，后续调用无需重复传
let admin = StpUtil::stp_logic("admin")?;
admin.login("10001").await?;
admin.check_permission("10001", "user:delete").await?;
admin.kick_out("10001").await?;
```

要点：

- `StpUtil::login` / `login_with_extra` **永远**写 `default`，不跟随上下文。用错会导致"登录成功但权限全空"。
- 非登录 API 在有请求上下文时优先用当前 `login_type`，否则回落 `default`；`*_with_type` 不猜测。
- `put_stp_logic` / `remove_stp_logic` 是废弃空操作，没有全局注册表。
- `device` 与 `is_concurrent` / `replaced_range` 一起决定顶号是整账号还是同设备。
- 宏 `#[sa_check_terminal("pc")]` 校验当前 token 的设备。

---

## 4. 权限匹配

```rust
SaTokenConfig::builder()
    .storage(storage)
    .role_wildcard(true)   // 角色也用 Ant 通配；默认精确匹配
    .try_build()?;
```

权限按 `:` 分段，默认 `AntPermissionMatcher`：

| 已持有 | 覆盖 | 不覆盖 |
|--------|------|--------|
| `user:read` | `user:read` | 其他 |
| `*` / `**` | 任意 | — |
| `user:*` | `user:add` | `user`、`user:add:vip` |
| `user:**` | `user`、`user:add`、`user:add:vip` | `userx` |
| `user:*:read` | `user:add:read` | `user:read` |

角色默认字符串全等；开启 `role_wildcard(true)` 后走 Ant。也可注入自定义 `PermissionMatcher`（`with_permission_matcher` / `with_role_matcher`）。

---

## 5. 安全特性

### Nonce 防重放

```rust
let nonce_mgr = NonceManager::from_dao(manager.dao().clone(), 60);

let nonce = nonce_mgr.generate();
nonce_mgr.validate_and_consume(&nonce, "user_1").await?; // 原子消费
// 第二次消费 → NonceAlreadyUsed

// 或登录时携带（需 .enable_nonce(true)）
StpUtil::builder("user_1").nonce(nonce).login(None).await?;
```

`validate_and_consume` 用 `set_if_absent` 原子消费，不需要先 `store`。`DatabaseStorage` 不支持该原语。

### Refresh Token

```rust
let refresh = RefreshTokenManager::from_dao(manager.dao().clone());
let (new_access, login_id) = refresh.refresh_access_token(&refresh_token).await?;
```

- 开启：`.enable_refresh_token(true)` + `.refresh_token_timeout(2_592_000)`。
- 刷新会更新 token 体、反向映射、多设备索引，并**删除旧 access** → 旧 access 立即失效；并发刷新会互踢。
- 刷新路径硬编码 `default`，多账号体系不适用。

### 二级认证

```rust
StpUtil::open_safe("transfer", 300).await?; // 秒
StpUtil::check_safe("transfer").await?;
```

宏：`#[sa_check_safe("transfer")]`。

### 封禁

```rust
StpUtil::disable("user_1", 86400).await?;
StpUtil::disable_with_type("admin", "user_1", 86400).await?;
StpUtil::disable_level("user_1", "comment", 2, 3600).await?; // (id, service, level, secs)
StpUtil::check_disable("user_1").await?;
StpUtil::untie_disable("user_1", "comment").await?;
```

宏：`#[sa_check_disable]`。

### Same-Token（集群口令）

```rust
let t = StpUtil::get_same_token().await?;
StpUtil::check_same_token(&t).await?;
let rotated = StpUtil::refresh_same_token().await?;
```

当前值与上一值都有效，存在宽限窗口，不能当"立即吊销"用。宏：`#[sa_check_same_token]`。

### 请求签名

```rust
use std::collections::BTreeMap;

let mut params = BTreeMap::new();
params.insert("userId".into(), "42".into());
let signed = StpUtil::sign_params(params).await?; // 含 timestamp / nonce / sign
StpUtil::check_sign(&signed).await?;
```

必须在配置里设 `sign_secret_key`；nonce 去重需 `RequestSign::with_dao`。

### 临时令牌与 HTTP Basic

```rust
let t = StpUtil::create_temp_token("reset:user_1", 300).await?;
let record = StpUtil::parse_temp_token(&t).await?;
StpUtil::delete_temp_token(&t).await?;

use sa_token_core::http_basic;
http_basic::check("sa-token", "admin:secret")?; // realm, 账号:密码
```

宏：`#[sa_check_http_basic("admin:secret")]`、`#[sa_check_http_basic(account = "admin:secret", realm = "sa-token")]`。

---

## 6. 事件监听

```rust
use async_trait::async_trait;
use sa_token_core::{SaTokenListener, SaTokenEvent};

struct AuditListener;

#[async_trait]
impl SaTokenListener for AuditListener {
    async fn on_login(&self, login_id: &str, token: &str, login_type: &str) {
        let _ = (login_id, token, login_type); // 注意脱敏
    }
    async fn on_logout(&self, login_id: &str, token: &str, login_type: &str) {
        let _ = (login_id, token, login_type);
    }
    async fn on_kick_out(&self, login_id: &str, token: &str, login_type: &str) {
        let _ = (login_id, token, login_type);
    }
    async fn on_event(&self, event: &SaTokenEvent) {
        let _ = event;
    }
}
```

注册（构建期，推荐）：

```rust
let state = SaTokenState::builder()
    .storage(storage)
    .register_listener(Arc::new(AuditListener))
    .register_listener(Arc::new(LoggingListener))
    .build();
```

运行期：`StpUtil::register_listener(Arc::new(...))`（同步，未初始化静默跳过）。

分发策略：

```rust
use std::time::Duration;
use sa_token_core::event::{DispatchMode, EventBusConfig, SaTokenEventBus};

let bus = SaTokenEventBus::with_config(EventBusConfig {
    dispatch_mode: DispatchMode::Concurrent,     // Sequential（默认）| Concurrent | Detached
    listener_timeout: Some(Duration::from_secs(5)),
});
```

要点：

- 默认 `Sequential`，监听器会拖慢登录/登出；重活放队列。
- `Detached` 不阻塞调用方，但不保证顺序与完成时机。
- 覆盖 `on_event` 会与具名钩子重复收到同一事件。
- WebSocket 认证也会发 Login 事件（`login_type = "websocket"`）。

---

## 7. 在线用户与 WebSocket

```rust
// presence：在线状态，不等于 token 有效
// 单进程：
let online = OnlineManager::local();
// 多实例改用：
// let online = OnlineManager::distributed(manager.dao().clone());

let manager = manager.with_online_manager(Arc::new(online));

let user = OnlineUser {
    login_type: "default".into(),
    login_id: "user_1".into(),
    token: token_str.clone(),
    device: "pc".into(),
    connect_time: Utc::now(),
    last_activity: Utc::now(),
    metadata: HashMap::new(),
};
online.mark_online(user).await?;
online.update_activity("user_1", &token_str).await?;
online.mark_offline("user_1", &token_str).await?;   // 不吊销 token
```

推送：

```rust
online.register_pusher(Arc::new(InMemoryPusher::new())).await; // 仅测试
online.push_to_user("user_1", "hello".into()).await?;
online.broadcast("maintenance".into()).await?;
online.kick_out_notify("user_1", "kicked".into()).await?;
```

自定义推送实现 `MessagePusher::push` 后 `register_pusher`。生产多实例必须用 `distributed(dao)` 或 `manager.with_distributed_online()`。

### Axum 握手

```rust
use std::collections::HashMap;
use axum::{
    extract::{ws::WebSocketUpgrade, Query, State},
    http::HeaderMap,
    response::IntoResponse,
};

#[derive(Clone)]
struct AppState {
    sa_token: SaTokenState,
}

// Router::new()
//     .route("/ws", get(ws_handler))
//     .layer(SaTokenLayer::with_path_auth(state.clone(), path_auth))
//     .with_state(AppState { sa_token: state });

async fn ws_handler(
    ws: WebSocketUpgrade,
    headers: HeaderMap,
    Query(query): Query<HashMap<String, String>>,
    State(state): State<AppState>,
) -> Result<impl IntoResponse, ApiError> {
    let header_map: HashMap<String, String> = headers
        .iter()
        .filter_map(|(k, v)| {
            v.to_str()
                .ok()
                .map(|v| (k.as_str().to_owned(), v.to_owned()))
        })
        .collect();

    let ws_auth = WsAuthManager::new(Arc::new(state.sa_token.manager.clone()));
    let info = ws_auth.authenticate(&header_map, &query).await?;

    Ok(ws.on_upgrade(move |mut socket| async move {
        // info.login_id / info.token / info.session_id
        while let Some(Ok(_msg)) = socket.recv().await {}
    }))
}
```

`ApiError` 用第 2 层的实现（`From<SaTokenError>`），否则 `?` 编译不过。连接期间与断开（在 `on_upgrade` 闭包内、把 `ws_auth` 与 `info` clone 进去）：

```rust
ws_auth.refresh_ws_session(&info).await?; // 续期 + 更新活跃
ws_auth.end_ws_session(&info).await?;     // 断开时
```

- `authenticate` 收扁平化的 `HashMap<String, String>`；重复 query key 会被覆盖，需要多值语义时先自己定策略。
- 挂了 `OnlineManager` 时，认证成功会自动 `mark_online`；再手动调用是重复写入。
- 认证事件是 `login_type = "websocket"`，别拿默认体系去查在线状态。
- presence ≠ token 有效：`mark_offline` 不吊销 token。
- token 提取顺序：`token_name` → `Authorization` → `Sec-WebSocket-Protocol` → query。

---

## 8. 分布式 Session

跨服务共享的**业务** Session，不是 presence，也不是账号 `SaSession`。

```rust
use sa_token_core::{
    DistributedSessionManager, SaStorageDistributedStorage, ServiceCredential,
};
use std::time::Duration;

let storage = Arc::new(SaStorageDistributedStorage::from_dao(manager.dao().clone()));
let dsm = DistributedSessionManager::new(
    storage,
    "order-service".into(),
    Duration::from_secs(3600),
);

dsm.register_service(ServiceCredential {
    service_id: "order-service".into(),
    service_name: "Order".into(),
    secret_key: "svc-secret".into(),
    created_at: Utc::now(),
    permissions: vec![],
}).await?;
dsm.verify_service("order-service", "svc-secret").await?;

let session = dsm.create_session("user_1".into(), token_str.clone()).await?;
dsm.set_attribute(&session.session_id, "cart".into(), "[1,2]".into()).await?;
let cart = dsm.get_attribute(&session.session_id, "cart").await?;
dsm.refresh_session(&session.session_id).await?;
dsm.delete_session(&session.session_id).await?;
```

- 属性值是 `String`，结构化数据自己序列化。
- 同一 `login_id` 可有多条会话；用 `get_sessions_by_login_id` 查。
- 跨服务必须共用同一后端；`InMemoryDistributedStorage` 只适合单进程。
- 可挂到 manager：`manager.with_distributed_manager(Arc::new(dsm))`。

---

## 9. OAuth2

```rust
use sa_token_core::oauth2::{OAuth2Client, OAuth2Manager};

let oauth = OAuth2Manager::from_manager(&manager)   // 共用 Dao，推荐
    .with_ttl(600, 3600, 2_592_000)                 // code / access / refresh
    .with_require_pkce(false);

let client = OAuth2Client {
    client_id: "web-app".into(),
    client_secret: "plain-secret-at-register".into(),
    client_secret_hash: String::new(),
    redirect_uris: vec!["https://app.example/callback".into()],
    grant_types: vec!["authorization_code".into(), "refresh_token".into()],
    scope: vec!["openid".into(), "profile".into()],
    public_client: false,
};
oauth.register_client(&client).await?;
```

授权码流程（示例签名）：

```rust
let auth_code = oauth.generate_authorization_code(
    client.client_id.clone(),
    "user_42".into(),
    "https://app.example/callback".into(),
    vec!["openid".into()],
    None,   // Option<PkceChallenge>
    None,   // Option<state>
);
oauth.store_authorization_code(&auth_code).await?;   // 忘记落库 → 兑换必失败

let token = oauth
    .exchange_code_for_token(
        &auth_code.code,
        &client.client_id,
        "plain-secret-at-register",
        "https://app.example/callback",
        None, // code_verifier
    )
    .await?;

let info = oauth.verify_access_token(&token.access_token).await?;
oauth.revoke_token(&token.access_token).await?;
```

要点：

- 指南里另有 `issue_token(TokenIssueRequest { grant_type, ... })` 统一入口；两套写法在不同版本/示例中存在差异，落地前以实际导出的签名为准。
- `client_secret` 只在注册时使用，持久化的是 Argon2 PHC 哈希。
- 授权码一次性消费；`generate_authorization_code` 不落库，必须 `store_authorization_code`。
- 公共客户端（`public_client = true`）授权码流程必须 PKCE；`with_require_pkce(true)` 可对机密客户端强制。
- `refresh_access_token` 轮换 refresh token，旧 refresh 立即失效，并删除旧 access。
- 密码模式需实现 `PasswordVerifier::verify_password` 并通过 `with_password_verifier` 注入。

---

## 10. SSO

```rust
use std::sync::Arc;
use sa_token_core::sso::{SsoClient, SsoConfig, SsoServer};
use sa_token_core::{LocalTicketChecker, SsoTicketStore};

let manager = Arc::new(manager);   // 两个构造器都接收 Arc<SaTokenManager>

let cfg = SsoConfig::builder()
    .server_url("https://sso.example/sso")
    .ticket_timeout(300)
    .allow_cross_domain(true)
    .add_allowed_origin("https://app.example".to_string())
    .sign_secret("sso-hmac-secret")
    .sign_window_secs(300)
    .build();

let server = SsoServer::new(manager.clone())
    .with_config(&cfg)
    .with_ticket_timeout(300);

let ticket = server.create_ticket("user_1".into(), "https://app.example".into()).await?;
let login_id = server.validate_ticket(&ticket.ticket_id, "https://app.example").await?;

let checker = LocalTicketChecker {
    store: SsoTicketStore::new(manager.dao().clone(), cfg.ticket_timeout),
};
let client = SsoClient::new(
    manager.clone(),
    "https://sso.example/sso".into(),
    "https://app.example".into(),
)
.with_ticket_checker(Arc::new(checker));

let login_url = client.get_login_url();
let login_id = client.process_ticket(&ticket_id, "https://app.example").await?;
let local_token = client.login_by_ticket(login_id).await?;
client.handle_logout("user_1").await?;

// 统一登出：返回待通知的客户端 URL
let logout_urls = server.logout_with_slo("user_1").await?;
```

- ticket 短期、一次性：`validate_ticket` / `check_ticket` 会消费，第二次必失败。
- SSO 会话记录已登录的客户端 URL；`logout` 会删会话，未兑换的 ticket 一并失效。
- 默认 `NoopSloNotifier`；要 HTTP 通知需在 `sa-token-core` 启用 `sso-http`，换 `HttpTicketChecker` / `HttpSloNotifier`。
- `allow_cross_domain = true` 时 service URL 必须命中 `allowed_origins`（支持 `"*"`）。
- `cleanup_expired_tickets()` 是空实现，TTL 靠存储过期。

---

## 11. 从 0.1.x 迁移清单

1. 所有 `sa-token-*` 升到 0.2。
2. `sa-token-plugin-*-core` → `sa-token-plugin-common` 或插件 prelude。
3. `init_manager` → `try_init_manager`；库代码用 `try_build`。
4. 处理 JWT / 在线用户 / Token 生成的 `Result`。
5. 需要旧续期行为时显式 `auto_renew(true)` + `renew_threshold(...)`。
6. 公开路由改为 `PathAuthConfig::exclude`；`#[sa_ignore]` 不再绕过中间件。
7. 按需配置 `token_prefix` / `is_write_cookie`。
8. 重读 OAuth2（密钥哈希、PKCE）与 SSO（ticket 一次性消费）。
9. `put_stp_logic` → `SaLogic::new` / `StpUtil::stp_logic`。
10. 需要二进制存储编码时启用 `fory` 并设置 `.serializer(...)`。
11. `cargo check --workspace`，再 `cargo clippy --workspace --lib`。
