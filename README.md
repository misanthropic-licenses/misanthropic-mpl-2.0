# Misanthropic MPL 2.0

Based on MPL 2.0

**Custom draft version 0.2** · Same foundations. Different permissions.

**[Read the complete example](EXAMPLE.txt)** · [Original text](comparison/original.txt) · [Exact diff](comparison/changes.diff)

This source-available draft differs from the original MPL 2.0 license. It is designed for sharing changes to covered files on distribution while keeping independent files under separate terms. It is not open source. Its exclusions conflict with the [Open Source Definition, §5](https://opensource.org/osd). It grants no rights in an existing project merely by appearing here.

**Who and what are excluded?** Anthropic, PBC, the entities it controls and all their current employees receive no permission, even for private work. For everyone else the limit concerns knowingly giving covered material to any Claude model or having it handle that material through any provider. This includes knowingly training or evaluating Claude on that material. A subscription alone changes nothing. See the [test and tool examples](#what-counts-in-practice) below.

## What changed and why

The comparison starts with the complete [Mozilla Public License 2.0](https://www.mozilla.org/media/MPL/2.0/index.txt). [Original §10.3](https://www.mozilla.org/en-US/MPL/2.0/) allows a renamed and debranded version for software outside that license. [Mozilla's FAQ, Q21](https://www.mozilla.org/en-US/MPL/2.0/FAQ/) discourages variants because adoption and compatibility suffer. No affiliation or endorsement is implied. Do not put these restrictions on files received under the original.

- **Name and recipient.** A new heading, identifier and difference statement distinguish this text. Section 1.14 treats recipients separately so one affiliate's actions do not automatically affect another. Distributions between affiliates may now trigger source duties.
- **Grants and termination.** Section 2.1 puts both grants within §2.8. Paragraphs (a)–(e) cover status, knowing handling, directed execution, independent rights and targeted mining. Paragraph (f) keeps outsourced manufacture within scope and prevents a single excluded act from triggering general termination under §5.1. Independent failures such as withholding required source still matter. Section 2.7's conditions and §5's cure, litigation and survival rules stay in place.
- **Other licenses.** Sections 3.2 and 3.3 keep flexibility for executables and larger works without allowing broader rights in covered material. The original §3.3 route to GPL, LGPL or AGPL terms could bypass the limits. It is removed along with the related definitions, §10.4 and Exhibit B. Sections 1.5, 1.12 and 2.4 are reserved to keep numbering stable. Neither a secondary license nor a later version is offered, so the old §2.4 no-additional-grants rule has no remaining role.
- **Versions and notices.** Sections 10.1–10.2 fix the draft version at 0.2. No steward can switch your files to new terms. Section 10.3 requires another name for a changed form and gives no power to relicense covered files. Exhibit A points to the enclosed custom terms. The original steward appears only in the statement of difference.
- **Other provisions.** The original file definitions, source duties, notice protections, contributor representations, fair use, support obligations, legal impediments, disclaimers, litigation forum and interpretation rules remain. Review §§3.5 and 4 and §§6–9 before offering support or distributing across jurisdictions.

## Applying Misanthropic MPL 2.0

1. Identify the release and covered files, obtain contributor authority and attach Exhibit A to each covered source file. Where impractical or undesirable, put it where recipients would look, such as a license file in that directory. Include the full terms, accurate credits and a path list. Use `LicenseRef-Misanthropic-MPL-2.0-Draft-0.2` with the matching text, never `MPL-2.0`.
2. Distribute covered source and modifications under these terms. Tell recipients which terms apply and how to get them. Preserve the substance of license, copyright and patent notices, disclaimers and liability limits, correcting only known factual inaccuracies. Do not add restrictions on recipients' source rights.
3. If you ship a binary, make the corresponding covered source available, including changes. Tell recipients how to get it by reasonable means in a timely way for at most distribution cost. A release-specific source archive alongside the binary is a practical choice. Different binary terms must respect both source rights and §2.8.
4. For example, edit a covered parser or copy its code into a new source file and the modified or new file is covered. Distribute the resulting app and you must offer those files in source form. An independent UI in a separate file can keep its own terms. Merely running the app privately does not trigger source distribution. Check compatibility before combining code.
5. Check patent authority under §§1.11 and 2.1–2.3. The grant concerns contributions and contributor versions, with exclusions for removed code, certain modifications, combinations and independent claims. Under §5.2 a qualifying patent suit ends **all** §2.1 grants for the covered software. Declaratory actions, counterclaims and cross-claims are excepted. Review §5.1's separate reinstatement deadlines and §5.3's protection for valid prior end-user agreements.

## What counts in practice

These are intended outcomes under this grant, assuming its other conditions are met. The person or entity relying on permission is responsible for operations they knowingly cause or authorize. A model cannot accept terms for them.

| Situation | Intended result |
| --- | --- |
| A current employee of Anthropic, PBC or a controlled subsidiary works at home. | No grant, even privately. On departure, eligibility can return prospectively. Control changes work the same way. A second employer remains separate. |
| A contractor acts as an excluded party's agent. | No grant for that assignment. Ordinary suppliers and customers remain eligible in their own right. |
| A subscriber uses Claude on an isolated part of the same app. | Allowed if the covered component stays out of that operation. No loss of rights across the project or employer. |
| A reviewer knowingly lets a Claude-backed IDE index a covered file, rewrite a function or read protected lines in a log. | Outside the grant, including via resellers, renamed endpoints and zero-retention services. Hidden routing alone does not establish knowledge. Reassess retries once informed. |
| Claude directs a benchmark of the component or calls it as a tool. | Outside when knowingly authorized, even if only an exit code returns. Clicking approval does not change who directed it. |
| An app test merely loads the unchanged dependency. | Allowed even if Claude starts the suite, provided it does not target the dependency or process its contents. Independently run tests and bare scores are also fine. Check logs and fixtures separately. |
| Someone passes on a compliant bundle or forks an older release. | No general recipient-screening duty. A recipient gets no broader rights through the bundle. Earlier grants continue on their own terms. |

## Before adopting

- Map ownership, employment agreements, contributions and third-party components by release and path. Obtain all necessary permissions. Keep other licenses and notices, and check copyleft compatibility. A maintainer role alone proves no authority. An unrestricted parallel grant can defeat the intended limit.
- Test the actual archive, binary, editor context, review bots and CI logs. Verify package metadata and automated detection manually. Check [GitHub's terms, section D](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and other hosts for separate rights, including viewing and forking. Public files can be copied.
- Ask local counsel which acts require permission. Passive reading, transient execution and remote calls can be especially difficult to reach or prove. Consider separately accepted terms where appropriate. Review [US copyright law, §§106, 107 and 117](https://www.copyright.gov/title17/92chap1.html) on exclusive rights, fair use and certain copies by owners of program copies, and the [EU Software Directive, Arts 4–6 and 8](https://eur-lex.europa.eu/eli/dir/2009/24/oj/eng) on lawful use, testing, backup and interoperability.
- Check whether a targeted mining reservation works locally and whether machine-readable notices are needed at each distribution point. A license file alone may be insufficient. Preserve applicable research exceptions. See [EU Directive 2019/790, Arts 3, 4 and 7](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0790).
- Weigh the burden on volunteers and downstream teams. They may avoid the dependency entirely. Choose independently and seek competition advice before any coordinated action. This example offers no guarantee of enforceability.

**Reusing the form.** Follow §10.3 and the original modification conditions. To the extent we control the new wording, you may copy and distribute it for that purpose. Check authority separately for the software itself.
