# 适用范围

[首页](../README.md) · [English](../en/FRAMEWORK.md) · [授权条款](TERMS.md)

要判断一份代码是否受 Responsible Source（RS）约束，请查看发行版的 `LICENSE`。权利人须明确列出适用的作品、版本和路径。公开仓库、引用宣言或使用同一作者的其他组件，都不会让 RS 自动适用。

**上游许可优先。** 如果上游许可不允许独立决定整个项目的授权条件，相关分支、移植和派生实现不适用 RS。独立原创组件可单独评估。

采用前，逐项核对第三方代码、素材和外部贡献的许可，以及依赖的组合与分发条件。授权范围或兼容性不明时，沿用原许可。

## 选择一份引用文本

| 基础许可 | 适用场景 | 引入的主要义务或权利 |
| --- | --- | --- |
| [AGPL-3.0](../reference/AGPL-3.0-only.txt) | 独立运营的网络产品 | 分发时的源码义务，以及修改版与用户远程交互时的源码提供义务 |
| [GPL-3.0](../reference/GPL-3.0-only.txt) | 完整应用、交付安装的软件 | 分发时按原文规定提供相应源码，单纯运营服务不会触发 AGPL 的网络条款 |
| [Apache-2.0](../reference/Apache-2.0.txt) | SDK、框架和组件 | 明示专利授权、变更标记及适用的 NOTICE 义务 |
| [MIT](../reference/MIT.txt) | 小型工具、示例、独立组件 | 复制时保留版权和许可声明 |

全部组合适用[主体排除](EXCLUSIONS.md)。AGPL 和 GPL 另适用[ALE 1.0](ALE.md)。允许收费、商用和竞争。完整边界以[授权条款](TERMS.md)和其中引用的原文为准。

## 采用与转交

以 **GPL-3.0 under Responsible Source** 为例。按[授权条款第 1 条](TERMS.md)将完整名称、自定义标识和[双语禁止条款](EXCLUSIONS.md)置于 `LICENSE` 开头，随后列明适用范围、授权依据和排除决定的生效状态。

> 授权人保留未授予的权利。符合随附 RS 条款的接收者，依该版 RS 取得所附 GPL 第 3 版经限定引用的权利，并承担相应义务。每次转交均适用同一条件。随附原文不另行授予标准 GPL 许可。

机器可读字段可用 `LicenseRef-GPL-3.0-under-RS` 指向完整条款。不能以基础许可标识、徽章或链接代替授权文件。

分发修改版时，分发者须履行引用的 GPL 源码义务，随附完整 RS 文件。接收者独立适用同版 RS。分发者遗漏文件不会产生单独的标准 GPL 授权。接收者从其他合法途径取得的独立授权仍依其原有条款执行。

## 与其他许可的关系

主体排除与 [OSI 开源定义第 5 条](https://opensource.org/osd)冲突，因此 RS 采用「源码可用」这一表述。引用原文不保证许可兼容。GPL 和 AGPL 第 7、10 条涉及附加限制的移除与自动授权，RS 的引用范围见[授权条款第 3 条](TERMS.md)。

[Organization for Ethical Source](https://ethicalsource.dev/) 推动技术社区讨论伦理责任。[Hippocratic License 3](https://firstdonoharm.dev/) 已提供人权保护和可选模块，[Anti-996 License](https://github.com/kattgu7/Anti-996-License) 将劳动保障写入许可。RS 进一步规定了**谁有权限制别人、决定何时自动失效、怎样恢复已发布版本的授权**。详见[复核程序](REVIEW.md)。
