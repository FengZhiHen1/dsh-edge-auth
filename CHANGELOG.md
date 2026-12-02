# Unreleased

## 0.1.2 (2026-12-02)

- **修复：Cloudflare Access 会话到期后首次访问仍 401。** 根因是 `authorizeIndex` 沿用了 `/api` 的 Host/Origin 围栏
  （要求 `requestRejection()` 为空）。Access 登录成功是**跨站**重定向回受保护域名，浏览器对这次顶层导航发
  `Sec-Fetch-Site: cross-site`，围栏返回 403 → 插件退回 token 认证；而 `SameSite=Strict` 的 DSH cookie 在这一跳不发
  ⇒ 首次访问仍是 401，刷新（同站）才好——正是本插件要消除的摩擦。
- 行为变更：`authorizeIndex` 只要带边缘断言头即放行 **静态 index 文档**，不再套 `/api` 的 Host/Origin 围栏
  （与 DSH 原生 `authorizeIndex` 只校验 token/cookie 的判定一致）。`/api`、SSE 与 WebSocket 的 403 围栏
  （含跨站拒绝）保持不变；`admit` 的 401→peer 升级逻辑未变。
- 单测同步：把「断言但围栏拒绝 ⇒ 不放行 index」改为「断言即可放行 index（含围栏拒绝场景）」，
  并新增「无断言 + 围栏拒绝 ⇒ 交回原实现」用例。

## 0.1.1

- 声明口径确认并发布：`engines.dsh` 维持 `>=0.2.1-rc.2 <0.3.0-0`（覆盖 0.2.1-rc.2 与 0.2.2-rc.1，不对 0.3 作承诺）；`peerDependencies` 仅 `@deepseek-ai/cordis` 与 `@deepseek-ai/schemastery`——本插件不 import 任何 `@deepseek-ai/dsh-*` 包，宿主能力经 `ctx.connection` / `ctx.logger` 注入，版本门禁由 `engines.dsh` 单独决定。
- 行为零变化：本版不含代码改动，包含 2026-10-24 的计划文档提交。

## 0.1.0

- 首个版本：把带边缘认证断言（默认 `Cf-Access-Jwt-Assertion`）的请求认作已认证的 owner 浏览器会话，
  使经 Cloudflare Access 访问的浏览器不再需要 DSH 启动 token 登录。
- 包 `ctx.connection` 的已声明成员 `admit` / `authorizeIndex`，只把 401 放大为已认证；403（Host/Origin 围栏）
  与 `/connect` 的程序化 API operator 认证保持原样。
- 卸载时删除自有属性恢复原始实现；`ctx.connection` 契约不符时拒绝加载而非静默不生效。
- 撤除与防重改为按**自有属性描述符**判身份，并在安装后自检包装确实落到实例上（否则回滚报错）；实例上若已有他人的
  自有 `admit`/`authorizeIndex` 则拒绝加载。修复点：`ctx.connection` 是 cordis traceable proxy，读函数型成员每次返回新包装，
  早期用 `connection.admit === 包装` 做守卫会在停用/卸载时静默留下有效包装（test 实例 0.2.1-rc.2 实测）。
