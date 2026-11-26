# Computing Research Framework (CRF)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24568843.svg)](https://doi.org/10.5281/zenodo.24568843)

**Structured scientific inquiry and research competency development**  
**Repository:** [NUSSRI/sri-research-framework](https://github.com/NUSSRI/sri-research-framework)

The **Computing Research Framework (CRF)** provides adaptable research guidance across computing disciplines. It develops the principles of the **Metaverse Research Canvas (CS4240/CS4350)** and the **NUS School of Computing Summer Research Internship (SRI)** technical report framework.

The CRF emphasises research formulation, critical analysis of literature, appropriate methodology, systematic evaluation, research traceability, responsible research, reproducibility and scientific communication. Publication is encouraged, never implied to be a requirement of CRF itself.

The CRF is the general-purpose core framework for independent adoption and adaptation. The NUS SRI Programme represents a programme-specific adaptation of the current framework, incorporating institutional reporting and administrative requirements.

## Report Templates and Programme Requirements

The SRI report templates provided in this repository are the official report templates for the NUS School of Computing Summer Research Internship (SRI) Programme. SRI participants should use these templates when preparing their final research reports.

The Computing Research Framework (CRF) and its general-purpose report templates are designed to support structured scientific inquiry, research competency development and scientific reporting across computing disciplines.

Students undertaking other programmes and courses, including FYP, UROP, MComp and research-based course projects, are encouraged to use the CRF guidelines and general-purpose templates as a starting point to structure, develop and document their research.

Before final submission, students must ensure that their reports comply with the latest requirements of their respective programmes or courses, including front matter, declarations, acknowledgements, endorsements, formatting and submission requirements. Where differences exist, programme-specific requirements take precedence.

## Start here

| Resource | Intended use |
|---|---|
| [Computing Research Canvas (PDF)](canvas/Computing_Research_Canvas.pdf) | Printable, six-stage visual planning canvas |
| [Metaverse Research Canvas](canvas/Metaverse_Research_Canvas.jpg) | Original course-oriented canvas and intellectual precursor |
| [Research guide](RESEARCH_GUIDE.md) | Research lifecycle, evidence by discipline and working tables |
| [Research Traceability Matrix](RESEARCH_TRACEABILITY_MATRIX.md) | Explicit alignment between gaps, RQs, methods, evidence and claims |
| [Research quality checklist](RESEARCH_CHECKLIST.md) | Discipline-independent scientific self-review |
| [Programme guidelines](PROGRAMME_GUIDELINES.md) | Official SRI templates and programme-specific requirements |

### Word and LaTeX report templates

| | General-purpose CRF templates | Official SRI report templates |
|---|---|---|
| Word | [CRF_Report_Template.docx](word/CRF_Report_Template.docx) | [SRI_Report_Template.docx](word/SRI_Report_Template.docx) |
| LaTeX | [crf.tex](latex/crf.tex) | [main.tex](latex/main.tex) |
| Compiled preview | [CRF_Report_Preview.pdf](latex/CRF_Report_Preview.pdf) | [SRI_Report_Preview.pdf](latex/SRI_Report_Preview.pdf) |

The generic templates contain **no prescribed institutional cover sheet, student declaration or faculty endorsement**. Replace the generic front matter with official programme front matter if required. **SRI participants:** Use either official SRI template above. Both include the required Student Declaration and Faculty Advisor Endorsement. No separate report template needs to be obtained from the SRI Secretariat. Optional chapter headings may be adapted and combined, subject to official requirements.

### Using the LaTeX Templates in Overleaf

You do not need to download or clone the entire repository. Download only the files required for your report.

#### A. Official SRI Report Template

SRI participants should download the following two files:

- [main.tex](latex/main.tex)
- [references.bib](latex/references.bib)

The official SRI template includes the required Student Declaration and Faculty Advisor Endorsement.

#### B. General-Purpose CRF Report Template

Students undertaking FYP, UROP, MComp or other research-based projects are encouraged to use the general-purpose CRF template.

Download the following two files:

- [crf.tex](latex/crf.tex)
- [references.bib](latex/references.bib)

Adapt the template to comply with the requirements of your respective programme or course before final submission.

#### C. Setting Up Your Overleaf Project

1. Open [Overleaf](https://www.overleaf.com/) and sign in.
2. Select **New Project → Blank Project**.
3. Enter a suitable project name.
4. Delete the default `main.tex` file generated by Overleaf.
5. Upload the two downloaded files into the project's root directory. On GitHub, open each file and use **Download raw file** (or open **Raw** and save the file with its original extension).
6. Set the main document to `main.tex` for SRI or `crf.tex` for CRF.
7. Select **pdfLaTeX** as the compiler and click **Recompile**.
8. Replace the placeholders with your research content and update `references.bib` with your references.

The templates include instructional guidance to support research development and report writing. Change `\showguidancetrue` to `\showguidancefalse` to hide the guidance notes before final submission.

Keep your Overleaf project private and share it only with authorised collaborators and supervisors. Do not upload completed reports or confidential research materials to this public GitHub repository.

## Programme-specific requirements

The framework is independent of the final format: technical reports, theses, dissertations, short papers and journal articles may organise scientific content differently. Students are encouraged to use the framework throughout their research and should check programme requirements early, ensuring compliance before final submission. See [Programme Guidelines](PROGRAMME_GUIDELINES.md).

## Research integrity and privacy

Obtain required approvals **before** collecting regulated or human-participant data. A public template does not confer permission to release research artefacts, student data, signatures, unpublished results, NUS branding or third-party copyrighted material. Do not commit completed student reports, personal information, confidential data, credentials or proprietary materials here. Contributions and AI/tool assistance must be disclosed when required.

## Adoption and attribution

The framework is intended to be adapted by educators and research programmes worldwide. Please [report your adoption](ADOPTIONS.md) and cite the original source using [`CITATION.cff`](CITATION.cff). GitHub forks and stars indicate visibility but do not prove educational adoption.

## Academic origin

Developed from research guidance used in NUS SoC's SRI programme and teaching in CS4240/CS4350. The label "NUS SoC" identifies educational context and does not imply formal School approval of these generic templates.

## Research Artefact and Permanent Archive

The core Computing Research Framework (CRF) v2.0.0 is
permanently archived on Zenodo.

DOI: https://doi.org/10.5281/zenodo.24568843

The archived release contains the general-purpose CRF and
its supporting research artefacts. Programme-specific
adaptations, including the official NUS SRI report
templates, are maintained separately within this GitHub
repository.

## Citation

If you use or adapt the Computing Research Framework (CRF)
in your research, please cite:

Anand, B. (2026). *Computing Research Framework (CRF):
Structured Scientific Inquiry and Research Competency
Development* (Version 2.0.0). Zenodo.
https://doi.org/10.5281/zenodo.24568843

The DOI refers to the archived core CRF and its supporting
research artefacts, excluding programme-specific adaptations.

Machine-readable citation metadata is available in
[CITATION.cff](CITATION.cff).

## Licence and contact

**Licence:** Original research framework materials in this repository are offered under [CC BY 4.0](LICENSE) to the extent that the repository maintainer has authority to license them. This licence does not grant rights to third-party materials, institutional names/logos/trademarks or completed student submissions. The [official licence terms](https://creativecommons.org/licenses/by/4.0/legalcode.en) apply.

**SRI enquiries:** SRI Secretariat. **CRF feedback:** [GitHub Issues](https://github.com/NUSSRI/sri-research-framework/issues).
