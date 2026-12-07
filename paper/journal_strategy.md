# Journal strategy under a USD 500 publication budget

Research date: 2026-12-07. Fees and policies can change; verify them on the journal site immediately before submission.

## Recommended first target: Communications in Transportation Research (COMMTR)

Official publisher page: https://www.sciopen.com/journal/join_journal/about_journal?id=1498119308628897794&issn=2097-5023

- Scope explicitly includes emerging technologies integrated with transport systems, transport connectivity, big-data analytics and field experiments.
- Publisher describes it as peer-reviewed, fully open access, published by Tsinghua University Press and co-sponsored by Tsinghua's State Key Laboratory of Automotive Safety and Energy and China ITS.
- Publisher's current notice: APC waived for accepted manuscripts from 2026-01-01 through 2027-12-31.
- Research articles exceeding 10 pages in final online form incur mandatory USD 150 per extra page. Keep the final version at or below 10 pages to stay within the budget.
- Publisher indexing page lists Scopus, SCIE, Ei Compendex, DOAJ and other databases.
- Official submission guidelines provide a manuscript template and a Data and Code Policy. Review the latter before submission.
- Note: the publisher lists a Word template; LaTeX acceptance/template availability must be confirmed with the editorial office before locking the production workflow.

## Alternative: Journal of Mechatronics, Electrical Power, and Vehicular Technology (MEV)

Official site: https://mev.brin.go.id/mev/index

- Published by Indonesia's National Research and Innovation Agency (BRIN); site describes peer review by at least two referees and lists Scopus and DOAJ.
- Scope includes vehicular technology and related applications.
- Latest fee notice located for submissions from 2026-09-04: USD 250 for corresponding authors affiliated outside Indonesia.
- The older DOAJ record says no APC, but it predates the new 2026 fee policy; use the journal's current fee notice, not the stale DOAJ fee field.
- This is a plausible budget-compliant backup, but its scope is less specifically focused on V2X communications than COMMTR.

## Not recommended as a budget solution

- IEEE OJVT: current IEEE open-access pricing is far above USD 500; the OJVT page currently displays a 2025 APC figure of USD 2,075, while IEEE's general 2026 OA pricing page lists USD 2,160 for most fully OA titles. Confirm the exact OJVT rate if revisited.
- IET Intelligent Transport Systems: fully gold OA; current APC listed as USD 2,800.
- Vehicular Communications (Elsevier): open-access APC listed as USD 2,550. A subscription route may exist, but confirm any mandatory charges, page limits and access terms in the live guide for authors before choosing it.
- Journal of V2X Vehicular Communications and Systems: a search result advertises USD 50 APC, but the venue's standing/indexing and publisher credibility were not established to the same standard. Do not select a journal solely because its fee is very low.

## Recommendation

Aim first for COMMTR with a strict 10-page ceiling and reproducibility package; retain MEV as a backup if COMMTR rejects the paper or its fit is judged insufficient. Do not submit simultaneously. No fee level guarantees peer-review acceptance.

## Scope fit and framing

For COMMTR, frame the contribution around the transportation impact of communication-aware cooperative perception at urban intersections: information coverage, freshness, deadline success, safety-relevant object retention, and resource efficiency. The NR-V2X Mode 2 implementation remains essential to substantiate radio claims.

## Current experimental status

The v0.1.0 prototype is not a validated NR-V2X Mode 2 simulator. It uses synthetic mobility, an abstract shared-resource collision model, placeholder VoI, a serialization-plus-fixed-delay latency proxy, and an inter-success-gap AoI proxy. It has not processed pNEUMA or MONA. Its exploratory PRR results must not be reported as NR-V2X evidence.

## Data acquisition constraints

- pNEUMA Zenodo record: https://zenodo.org/records/10491409 (15.8 GB archive). Dataset terms require citing Barmpounakis and Geroliminis (2020), the dataset DOI, and the acknowledgment phrase specified by the official portal.
- MONA documentation: https://tum-cps.pages.gitlab.lrz.de/mona-dataset/getting_started.html. The dataset download requires logging in to the CommonRoad website and browsing its dataset portal. The documentation says raw, processed and reference data may be used freely and asks users to cite Gressenbuch et al. (ITSC 2022).
- The present execution environment cannot directly access arbitrary internet downloads, and no MONA credentials are available. Thus real-data campaigns cannot honestly be marked complete until the data files are obtained in an environment with access.

