# 先看授权范围，再选方案

[首页](../README.md) · [English](../en/FRAMEWORK.md) · [授权条款](TERMS.md)

## 参加条件

Responsible Source 是独立的源码可用倡议。**默认不参加。** 仓库归属、公开可见、引用这份宣言、使用同一作者的组件，均不构成采用。

1. **先查来源。** Waline 的分支、移植及基于其上游代码的派生实现明确不参加。其他受上游授权约束、无法独立决定整套代码许可的 fork、移植和派生项目也不参加。不得通过改写根目录许可覆盖上游条款。
2. **划清范围。** 使用独立第三方库本身不决定项目能否参加。须核对依赖的组合与分发条件，列出第三方文件、素材、贡献及各自许可。无法确认授权范围或兼容性时不采用。独立原创组件可单独评估，但不能借此把上游项目纳入计划。
3. **再看目标。** 如果首要目标是让上游合并、让标准开源项目直接复用或满足对方的许可清单，优先沿用对方接受的许可。成熟度、商业收入和项目知名度都不会自动触发加入。

## 四种方案

**全部允许商业使用，全部受[主体排除](EXCLUSIONS.md)约束。** 只有前两种适用[劳动保障](ALE.md)。完整名称以 `Responsible Source · Network` 为例。

| 方案 | 适合的交付方式 | 谁可以取得相应源码 | 劳动保障 |
| --- | --- | --- | :---: |
| **Network** | 可独立运营的在线产品 | 分发副本的接收者，以及远程使用修改版的用户 | ✓ |
| **Distribution** | 交付给用户安装的完整应用 | 分发副本的接收者 | ✓ |
| **Component** | 需要明确专利授权的 SDK 和框架 | 无强制提供义务 | — |
| **Minimal** | 小工具、示例、独立代码片段 | 无强制提供义务 | — |

例如，托管修改过的日历服务选 Network，交给客户安装的桌面日历选 Distribution，可供其他应用嵌入的日历 SDK 选 Component，解析日期的小函数选 Minimal。以希望保留的权利和交付方式为准。

采用时，建议把名称和最重要的义务分成两行。以下是示例。

> **Responsible Source · Network**
>
> 允许商用 · 分发和修改版网络服务须提供相应源码 · 劳动保障 · 主体排除

此提示不能代替随发行版提供的[授权条款](TERMS.md)。

## 设计来源与差异

这四档分别借鉴 [AGPL 第 13 节](https://opensource.org/license/agpl-3.0)、[GPL 的分发规则](https://opensource.org/license/gpl-3.0)、[Apache 2.0 的专利授权](https://www.apache.org/licenses/LICENSE-2.0)和 [MIT 的简明许可](https://opensource.org/license/mit)。具体权利只由本框架的条款授予。不得以原许可名或标准标识符标注本方案。主体限制与 [OSI 开源定义第 5 条](https://opensource.org/osd)冲突，第 6 条另要求不得限制活动领域。

[Organization for Ethical Source](https://ethicalsource.dev/) 推动技术社区讨论伦理责任。[Hippocratic License 3](https://firstdonoharm.dev/) 已提供人权保护和可选模块，[Anti-996 License](https://github.com/kattgu7/Anti-996-License) 将劳动保障写入许可。这里沿用这些思路，重点放在**谁有权限制别人、决定何时自动失效、怎样恢复已发布版本的授权**。详见[复核程序](REVIEW.md)。

采用前还须接受一个取舍。需要标准开源许可的使用者可能无法接收这些代码。项目可以支持这份宣言，同时保留原许可。
