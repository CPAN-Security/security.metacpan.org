---
layout: single
title: Presentations
toc: false
mermaid: true
permalink: /presentations/
---

This directory contains presentations relevant to CPANSec given at conferences and other events. For now, the following have been published:

* Perl Toolchain Summit (PTS) 2023 in Lyon, France – Introduction to NIS2 and CRA ([Video](https://www.youtube.com/watch?v=7RjIh0b7fsI), [Slides](pts2023-nis2-cra-intro/), [Blog post](https://code.foo.no/2023/05/05/can-nis2-and-cra-save-open-source/))
* The Perl and Raku Conference (TPRC) 2023 in Toronto, Canada – Lightning talk [Video](https://www.youtube.com/watch?v=_lOiXFXZv3I), [Slides](tprc2023-cpan-sec-lightning-talk/)
* Perl & Koha con 2023 in Helsinki, Finland – Lightning talk ([Slides](perlkohacon-cpan-sec-lightning-talk/))
* Perl & Koha con 2023 in Helsinki, Finland – SBOM Introduction ([Slides](perlkohacon-cpan-sbom-talk/))
* FOSDEM 2024 ([Perl and Raku devroom](https://fosdem.org/2024/schedule/track/perl-raku/)) in Brussels, Belgium – [The CPAN Security Working Group](https://fosdem.org/2024/schedule/event/fosdem-2024-2395-the-cpan-security-working-group/) ([slides](fosdem2024-cpan-sec-talk/))
* FOSDEM 2024 ([Software Bill of Materials devroom](https://archive.fosdem.org/2024/schedule/track/software-bill-of-materials/)) in Brussels, Belgium – [Can SBOMs become first-class citizens in Open Source ecosystems?](https://archive.fosdem.org/2024/schedule/event/fosdem-2024-3358-can-sboms-become-first-class-citizens-in-open-source-ecosystems-/) ([Slides](fosdem2024-sbom-in-open-source-ecosystems-talk/), [Video](https://archive.fosdem.org/2024/schedule/event/fosdem-2024-3358-can-sboms-become-first-class-citizens-in-open-source-ecosystems-/))
* Perl Toolchain Summit (PTS) 2024 in Lisbon, Portugal – CRA Update ([Video](https://www.youtube.com/watch?v=TMkqKB03y4g), [Slides](pts2024-cra-update/))
* London Perl and Raku Workshop 2024 (LPW) in London, UK – [Metadata, CPAN, Supply Chains, and EU's Cyber Resilience Act](https://act.yapc.eu/lpw2024/talk/7915) ([Video](https://www.youtube.com/watch?v=QYcsH5ehkrg), [Slides](lpw2024-metadata-cpan-foss-cra/))
* Norwegian Unix User Group member meeting 2024-11-12 in Oslo, Norway — [Open Source forsyningskjeder, metadata og kravene fra EUs Cyber Resilience Act](https://www.nuug.no/aktiviteter/20241112-Open-Source-forsyningskjeder-metadata-og-kravene-fra-EUs-Cyber-Resilience-Act/), ([Video](https://www.youtube.com/live/31dkI0P7dkk?si=bjk67TUtFBTniQLH&t=17) in Norwegian, [Slides](nuug2024-metadata-foss-cra/))
* FOSDEM 2025 ([Software Bill of Materials devroom](https://fosdem.org/2025/schedule/track/sbom/)) — [Where in the OSS Supply Chain do SBOM attributes come from?](https://fosdem.org/2025/schedule/event/fosdem-2025-6483-where-in-the-oss-supply-chain-do-sbom-attributes-come-from-/) ([Slides](fosdem2025-where-do-sbom-attributes-come-from/), [Video](https://fosdem.org/2025/schedule/event/fosdem-2025-6483-where-in-the-oss-supply-chain-do-sbom-attributes-come-from-/))
* German Perl Workshop 2025 — [CPAN Security and Sustainability in light of the EU Cyber Resilience Act](https://act.yapc.eu/gpw2025/talk/7956) ([Slides](gpw2025-cpan-security-sustainability/))
* German Perl Workshop 2025 — Metadata Clapalong 👏 (Lightning talk, [Slides](gpw2025-metadata-clapalong/))
* London Perl Workshop 2025 — An update on CPANSec (Lightning talk, [Slides](lpw2025-cpansec-update/))
* German Perl Workshop 2026 — [What might a CPAN Steward organization look like?](https://act.yapc.eu/gpw2026/talk/8037) ([Slides](gpw2026-steward-proposal/), Video)
* German Perl Workshop 2026 — An update on CPANSec (Lightning talk, ([Slides](gpw2026-cpansec-update/))
* ORC WG "Due Diligence & Vulnerability Handling Task Force" meeting, 2026-05-07 – Due Diligence, Due Care, Reasonable Person, ([Slides, PDF](orcwg-due-diligence-due-care-reasonable-person-2025-05-07.pdf))
* London Perl Workshop 2026 — [What is an OSS Ecosystem Steward, and can we have one?](https://act.yapc.eu/lpw2026/talk/8062) ([Slides](lpw2026-ecosystem-steward/), Video)
* YAPC::Tokyo 2026 — [What is an OSS Ecosystem Steward, and can we have one?](https://fortee.jp/yapc-tokyo-2026/proposal/71b322a4-14f5-42d9-bac6-18a9956019c4) (Slides [HTML](yapctokyo2026-ecosystem-steward/) or [PDF](yapctokyo2026-ecosystem-steward.pdf), Video)

---

```mermaid
---
config:
  theme: redux-color
  look: neo
---
venn-beta
    title "I code because I…"
    set WANT["I Want to"]:10
        text want1["Fun"]
        text want2["Learn"]
        text want3["Show"]
        text want4["Cool"]
    set MUST["I Must"]:20
        text must1["Contract"]
        text must2["Law"]
        text must3["Job"]
    union MUST,WANT["I Care"]:4
    style MUST fill:skyblue
    style WANT fill:lightgreen
```
