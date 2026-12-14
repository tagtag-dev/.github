<div align="center">

<img src="https://github.com/tagtag-dev.png" width="88" height="88" alt="tagtag-dev" />

# tagtag

**企业级前端，从可交付的骨架开始。**&#8203;

基于 Vite+ · Vue 3 · Nuxt UI 的开源企业前端底座，向多语言服务端框架延伸

[tagtag/ui](https://github.com/tagtag-dev/ui) · [tagtag/admin](https://github.com/tagtag-dev/ui/tree/main/apps/admin) · [tagtag.cn](https://tagtag.cn) · [tagtag.dev](https://tagtag.dev)

</div>

---

## 我们在做什么

企业应用的骨架高度相似：应用外壳、鉴权、菜单、标签页、主题、表单与数据视图。tagtag 把这些重复劳动收拢成一套可组合的包，让团队从第一天就拥有能交付的产品，而不是从零搭布局。

## 项目

| 项目 | 说明 |
| --- | --- |
| [tagtag/ui](https://github.com/tagtag-dev/ui) | 前端底座：运行时、组件库、设计令牌，Vite 与 Nuxt 双接入 |
| [tagtag/admin](https://github.com/tagtag-dev/ui/tree/main/apps/admin) | 基于 tagtag/ui 的完整应用：门户工作台 + 企业后台 |

`tagtag/admin` 覆盖登录、工作台、数据看板、用户、角色、组织、系统设置与插件管理等常见后台场景，可直接作为产品起点。

## 路线图

| 方向 | 说明 | 状态 |
| --- | --- | --- |
| **服务端基础框架** | Java / Rust / Go / Python，与前端共享权限、菜单与接口约定 | 规划中 |

> 路线图不设日期，进展以仓库 Issues 与 Release 为准。欢迎参与讨论优先级。

## 技术底座

`Vite+` · `Vue 3` · `TypeScript` · `Nuxt UI 4` · `Tailwind CSS 4` · `Pinia` · `Vue Router`

## 设计原则

- **语义令牌优先**：基于 Nuxt UI 扩展，不另起设计体系
- **可组合、可透传**：组件统一支持 `ui` / `class` / slots 覆写
- **默认可用，渐进增强**：开箱即跑的演示，也能接真实后端
- **可访问性是底线**：键盘导航与 ARIA 不缺席

## 参与贡献

欢迎 Issue 与 PR。提交前请确保 `pnpm check` 与 `pnpm test` 通过。

## 联系

- 组织主页：https://github.com/tagtag-dev
- 问题与建议：https://github.com/tagtag-dev/ui/issues

<div align="center"><sub>Built with care by tagtag-dev</sub></div>
