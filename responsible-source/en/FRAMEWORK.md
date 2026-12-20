# Check eligibility before choosing a profile

[Home](../README.md) · [中文](../zh/FRAMEWORK.md) · [Terms](TERMS.md)

## Eligibility

Responsible Source is an independent source-available initiative. **Participation is opt-in.** Repository ownership, public visibility, linking the manifesto or using another component by the same author does not constitute adoption.

1. **Check provenance.** Waline forks, ports and implementations derived from its upstream code are expressly outside the initiative. Other forks, ports and derivatives are also outside it when upstream terms prevent an independent choice of license for the whole project. A root license must never override upstream terms.
2. **Define the scope.** Using a separate third-party library does not by itself decide eligibility. Check how dependencies may be combined and distributed. Identify third-party files, assets, contributions and their licenses. Do not adopt while authority or compatibility is uncertain. An independently authored component can be evaluated separately without enrolling its upstream project.
3. **Consider the goal.** When upstream acceptance, direct reuse by open source projects or a recipient’s license allowlist takes priority, prefer terms those recipients accept. Maturity, revenue and popularity never trigger enrollment.

## Four profiles

**All permit commercial use. All include the [party exclusion policy](EXCLUSIONS.md).** Only the first two include [labor protections](ALE.md). A full profile name looks like `Responsible Source · Network`.

| Profile | Typical delivery | Who receives corresponding source | Labor protections |
| --- | --- | --- | :---: |
| **Network** | Independently operated online products | Recipients of copies and remote users of modified versions | ✓ |
| **Distribution** | Complete applications delivered for installation | Recipients of copies | ✓ |
| **Component** | SDKs and frameworks needing an explicit patent grant | No mandatory disclosure | — |
| **Minimal** | Small utilities, examples and independent snippets | No mandatory disclosure | — |

For example, choose Network for a modified calendar service you host, Distribution for a desktop calendar delivered to customers, Component for an embeddable calendar SDK and Minimal for a date parser. Choose according to what you want recipients to be able to do and how the software reaches them.

A short notice can show the profile and its key duties on two lines.

> **Responsible Source · Network**
>
> Commercial use allowed · Source for distributed copies and modified services · Labor protections · Party exclusions

This summary cannot replace the [terms](TERMS.md) supplied with a release.

## Influences and differences

The four profiles draw on [AGPL section 13](https://opensource.org/license/agpl-3.0), [GPL distribution rules](https://opensource.org/license/gpl-3.0), [Apache 2.0 patent terms](https://www.apache.org/licenses/LICENSE-2.0) and [MIT’s concise grant](https://opensource.org/license/mit), respectively. Only the terms here confer rights under this framework. Do not use the original licenses’ names or standard identifiers for these profiles. Party exclusions conflict with [section 5 of the Open Source Definition](https://opensource.org/osd). Section 6 separately protects fields of endeavor.

The [Organization for Ethical Source](https://ethicalsource.dev/) promotes ethical responsibility in technology communities. The [Hippocratic License 3](https://firstdonoharm.dev/) already offers human rights protections and optional modules. The [Anti-996 License](https://github.com/kattgu7/Anti-996-License) puts labor conditions into a software license. This proposal builds on those ideas and focuses on **who may impose restrictions, when decisions expire automatically and how permissions for past releases can be restored**. See the [review process](REVIEW.md).

Adoption comes with a trade-off. People who require standard open source terms may be unable to use the code. A project can endorse the manifesto while keeping its existing license.
