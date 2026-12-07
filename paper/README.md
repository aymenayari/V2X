# UrbanV2X OJVT manuscript workspace

Target: IEEE Open Journal of Vehicular Technology (OJVT). Format: IEEEtran journal LaTeX; language: English.

**Status: scaffold only, not a submission-ready paper.** The current v0.1.0 simulator is a pipeline-validation prototype: synthetic mobility, abstract shared-resource collisions, placeholder VoI, serialization-plus-fixed-delay proxy, and inter-success-gap AoI proxy. It is not a 3GPP NR-V2X Mode 2 implementation and has not processed pNEUMA or MONA.

Build with a TeX installation containing IEEEtran, BibTeX and the listed packages: `pdflatex main.tex; bibtex main; pdflatex main.tex; pdflatex main.tex`. Check the latest official IEEE/OJVT template and requirements before submission.

Required next steps: author-written scientific narrative; real pNEUMA and MONA preprocessing; pinned and validated NR-V2X Mode 2 stack; formally defined object-level semantic utility; receiver-side information coverage/freshness; adequate seeds and statistical uncertainty; frozen reproducible outputs.

**OJVT AI policy:** current author instructions say AI tools may not replace authors to generate article content. They may be used to modify existing author-written text (e.g., grammar), with disclosure in acknowledgments. This scaffold is a structure/checklist, not AI-generated scientific prose. Authors must write and approve the scientific content.

Official links:
- https://vtsociety.org/publication/ieee-ojvt/author-instructions
- https://vtsociety.org/publication/ieee-ojvt/paper-submission
- https://ieee.atyponrex.com/submission/dashboard?siteName=ojvt
- https://template-selector.ieee.org/
