# Who can adopt RS?

[Home](../README.md) · [中文](../zh/FRAMEWORK.md) · [Terms](TERMS.md)

## Eligibility

Responsible Source (RS) is a conditional licensing framework for source-available software. **Participation is opt-in.** Repository ownership, public visibility, linking the manifesto or using another component by the same author does not constitute adoption.

1. **Check provenance.** Waline forks, ports and implementations derived from its upstream code are expressly outside the initiative. Other forks, ports and derivatives are also outside it when upstream terms prevent an independent choice of license for the whole project. A root license must never override upstream terms.
2. **Define the scope.** Using a separate third-party library does not by itself decide eligibility. Check how dependencies may be combined and distributed. Identify third-party files, assets, contributions and their licenses. Do not adopt while authority or compatibility is uncertain. An independently authored component can be evaluated separately without enrolling its upstream project.
3. **Consider the goal.** When upstream acceptance, direct reuse by open source projects or a recipient’s license allowlist takes priority, prefer terms those recipients accept. Maturity, revenue and popularity never trigger enrollment.

## Select one reference text

| Base text | Typical use | Principal terms incorporated |
| --- | --- | --- |
| [AGPL-3.0](../reference/AGPL-3.0-only.txt) | Independently operated network products | Source duties on distribution and source offers to remote users interacting with a modified version |
| [GPL-3.0](../reference/GPL-3.0-only.txt) | Complete applications and installable software | Corresponding source under the distribution rules. Hosting alone does not trigger the AGPL network clause |
| [Apache-2.0](../reference/Apache-2.0.txt) | SDKs, frameworks and components | Express patent grant, change marking and applicable NOTICE duties |
| [MIT](../reference/MIT.txt) | Utilities, examples and standalone components | Retention of copyright and permission notices on copying |

[Party exclusions](EXCLUSIONS.md) apply throughout. AGPL and GPL also carry [labor protections](ALE.md). Charging fees, commercial use and competition are allowed. The [terms](TERMS.md) and the text they incorporate define the full scope.

## Example adoption notice

This example uses **GPL-3.0 under Responsible Source** and grants no rights in this repository. Begin the license file with the full name and custom identifier, immediately followed by the [bilingual prohibition](EXCLUSIONS.md) and its effective scope. Then identify the licensor, actual copyright notices, release, covered paths and exceptions. The following is an example grant paragraph.

> The licensor reserves all ungranted rights. Eligible recipients receive the rights and assume the duties of the enclosed GPL version 3 as incorporated and qualified by the accompanying RS edition. The same conditions govern every transfer. The enclosed text supplies no separate standard GPL grant.

Include the edition and decision records required by [section 1](TERMS.md). A short label, badge or URL cannot replace the license file. A machine-readable field may use a custom identifier such as `LicenseRef-GPL-3.0-under-RS` pointing to the complete combined terms. Do not use the base identifier alone.

## Downstream example

A gives B software under this notice. When B passes a modified version to C, B must meet the incorporated GPL source obligations and include the complete RS materials. C qualifies independently under that same edition. Even if B omits the files, the omission does not give C a separate standard GPL grant. If C independently obtained a standard GPL grant from an authorized rightsholder, that grant continues on its own terms.

## Influences and differences

Party exclusions conflict with [section 5 of the Open Source Definition](https://opensource.org/osd). Describe the work as source-available with additional conditions. Incorporating text alone establishes no compatibility with a standard license. In particular, GPL and AGPL sections 7 and 10 address removal of further restrictions and automatic licensing. The scope of incorporation states the licensor’s intent. Interpretation may vary across jurisdictions.

The [Organization for Ethical Source](https://ethicalsource.dev/) promotes ethical responsibility in technology communities. The [Hippocratic License 3](https://firstdonoharm.dev/) already offers human rights protections and optional modules. The [Anti-996 License](https://github.com/kattgu7/Anti-996-License) puts labor conditions into a software license. This proposal builds on those ideas and focuses on **who may impose restrictions, when decisions expire automatically and how permissions for past releases can be restored**. See the [review process](REVIEW.md).

Adoption comes with a trade-off. People who require standard open source terms may be unable to use the code. A project can endorse the manifesto while keeping its existing license.
