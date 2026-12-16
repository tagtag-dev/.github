<div align="center">

![tagtag-dev](https://github.com/tagtag-dev.png)

# tagtag

**企业级前端，从可交付的骨架开始。**&#x200B;

开源企业前端底座：Vite+ · Vue 3 · Nuxt 4 · Nuxt UI，内置门户后台、Nuxt 接入与低代码设计器，并向多语言服务端框架延伸

[tagtag.cn](https://tagtag.cn) · [tagtag.dev](https://tagtag.dev) · [组件文档](https://ui.tagtag.cn)

</div>

---

## 我们在做什么

企业应用的骨架高度相似：应用外壳、鉴权、菜单、标签页、主题、表单与数据视图。tagtag 把这些重复劳动收拢成一套可组合的包，让团队从第一天就拥有能交付的产品，而不是从零搭布局。

同一套底座同时覆盖 Vue 3 与 Nuxt 4：既能作为纯前端 SPA 接入现有后端，也能以 Nuxt 模块方式嵌入并产出无需 Node 运行时的纯静态产物；需要低代码能力时，再按需叠加 Pro 的表单 / 流程设计器。

## 项目

| 项目                                                                    | 说明                                                                                   |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [tagtag/ui](https://github.com/tagtag-dev/ui)                         | 前端底座：运行时、组件库、设计令牌与 CLI，提供 `@tagjs/core` / `@tagjs/ui` / `@tagjs/cli`，Vite 与 Nuxt 双接入 |
| [tagtag/admin](https://github.com/tagtag-dev/ui/tree/main/apps/admin) | 基于 tagtag/ui 的完整应用：门户工作台 + 企业后台                                                      |
| [tagtag/nuxt](https://github.com/tagtag-dev/ui/tree/main/apps/nuxt)   | Nuxt 4 集成示例：复用同一套外壳与页面，静态产物可直接托管到 CDN                                                |
| [tagtag/pro](https://github.com/tagtag-dev/ui/tree/main/packages/pro) | 免费开源增强层：低代码表单 / 流程设计器与运行态引擎，MIT 无付费墙                                                 |
| [tagtag/docs](https://github.com/tagtag-dev/ui/tree/main/apps/docs)   | 官网与组件文档，全程使用 tagtag/ui 自身构建                                                          |

> admin / nuxt / pro / docs 同处 `tagtag/ui` 单仓（pnpm workspace），上表通过目录链接直达。

`tagtag/admin` 覆盖登录、工作台、数据看板、用户、角色、组织、系统设置与插件管理等常见后台场景，可直接作为产品起点；`tagtag/nuxt` 演示同一批页面在 Nuxt 4 下的文件路由、自动导入与静态部署方式；`tagtag/pro` 提供可拖拽的表单设计器、流程设计器与纯函数运行态引擎，实例快照可 JSON 持久化，不绑定后端。

### 在线体验

- Vue 3 后台：<https://vue.tagtag.cn>
- Nuxt 4 后台：<https://nuxt.tagtag.cn>
- 组件文档：<https://ui.tagtag.cn>

## 路线图

| 方向             | 说明                                        | 状态       |
| -------------- | ----------------------------------------- | -------- |
| **Pro 低代码设计器** | 表单 / 流程设计器与运行态引擎，作为 BPM 等业务系统的原语          | 已开源，持续增强 |
| **服务端基础框架**    | Java / Rust / Go / Python，与前端共享权限、菜单与接口约定 | 规划中      |
| **BPM 业务系统**   | 基于 Pro 设计器构建表单设计、流程编排与审批闭环                | 规划中      |

> 路线图不设日期，进展以仓库 Issues 与 Release 为准。欢迎参与讨论优先级。

## 技术底座

`Vite+` · `Vue 3` · `Nuxt 4` · `TypeScript` · `Nuxt UI 4` · `Tailwind CSS 4` · `Pinia` · `Vue Router` · `Vitest` / `Playwright`

## 设计原则

- **语义令牌优先**：基于 Nuxt UI 扩展，不另起设计体系
- **可组合、可透传**：组件统一支持 `ui` / `class` / slots 覆写
- **默认可用，渐进增强**：开箱即跑的演示，也能接真实后端
- **双框架同源**：Vue 3 与 Nuxt 4 共用一套外壳、组件与页面，不维护两套实现
- **增强同样开源**：Pro 低代码组件采用 MIT，不设付费墙与功能阉割
- **可访问性是底线**：键盘导航与 ARIA 不缺席

## 参与贡献

欢迎 Issue 与 PR。提交前请确保 `pnpm check` 与 `pnpm test` 通过。

## 联系

- 组织主页：<https://github.com/tagtag-dev>
- 问题与建议：<https://github.com/tagtag-dev/ui/issues>

<div align="center"><sub>Built with care by tagtag-dev</sub></div>
