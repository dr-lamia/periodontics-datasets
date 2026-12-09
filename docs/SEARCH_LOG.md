# Search and verification log

Search date: 2026-10-26 (Africa/Cairo).

## Sources and strategy

Web discovery used general and site-restricted queries across Mendeley Data, Zenodo, Figshare, NCBI GEO/BioProject, CDC NHANES, GitHub, and primary research papers. Queries included:

- periodontitis dataset mendeley data radiographs gingivitis
- periodontal datasets gingival recession zenodo figshare
- periodontal bone loss dataset public zenodo mendeley
- gingival recession dataset public data
- periodontitis GEO GSE10334 GSE16134 GSE23586
- site:data.mendeley.com/datasets gingivitis
- site:data.mendeley.com/datasets periodontitis
- periodontitis microbiome site:ncbi.nlm.nih.gov/bioproject
- gingival recession dataset zenodo figshare root coverage
- peri implantitis dataset public data
- SDPSeg dataset github

## Evidence and limitations

Catalogue metadata is supported by linked provider pages. GEO direct page opens encountered browser checks; indexed NCBI accession descriptions supplied the three catalogue records. Counts are provider-reported, not independently recounted. Files were not downloaded or inspected. 'Public download listed' means a provider advertises downloads, not that end-to-end downloads were tested.

Zenodo versions were checked: MIO v2 22047269; BoneLoss-PAN769 v2 21939261; TL-pano v2 18715533; perio-KPT v2 17272200. Prior versions were not counted as additional datasets. Orthodontic plaque parts were combined into one record. Six NHANES cycles are counted separately, with upper/lower files combined within each cycle.

This is a targeted discovery catalogue, not a systematic review or exhaustive database export. Search engines can omit records. All unknown terms, sizes and access details remain explicitly unknown. No claim is made that a source's scientific findings have been validated.

## Update: 27 October 2026 (Africa/Cairo)

Searched and cross-checked PhysioNet, Zenodo, Mendeley Data, Figshare, NCBI GEO/SRA/BioProject, ENA, NGDC OMIX, Europe PMC/PubMed, Grand Challenge, NIDCR, Kaggle, Dryad, OSF and Dataverse via targeted web discovery. Some sources yielded no sufficiently verifiable new primary periodontal records; searches were not exhaustive, and primary GEO page rendering was intermittently blocked. No patient files were downloaded. Original provider links and DOI/title/accession checks were compared against all 24 existing catalogue records and general dental-datasets-hub curated/automatic discovery sources.

**Five new verified-metadata records added to the core catalogue (24 → 29):**

- TRT04: [PhysioNet Supportive Periodontal Therapy v1.0.0](https://physionet.org/content/supportive-periodontal-therapy/1.0.0/) (released 2026-10-05; DOI 10.13026/cn9b-2632): 883 patients and 11,842 longitudinal visits, public CC BY 4.0. Clinical visits are nested within patients; source paper 2019 uses the same historical cohort, not new patients. Direct files not independently downloaded.
- MIC02: [Mendeley 16S GCF/subgingival plaque](https://data.mendeley.com/datasets/99t29dynkz/1) (2026-08-06; DOI 10.17632/99t29dynkz.1): 40 participants with periodontitis (19 with Alzheimer disease, 21 cognitively normal); public download listed, CC BY 4.0. Raw and processed 16S described; subject/sample mapping not inspected.
- GEO04: [GSE294615](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE294615), corroborated by [original Journal of Clinical Periodontology paper](https://doi.org/10.1111/jcpe.70048): 3 UK patient-derived scRNA-seq samples; SRA SRP578643, BioProject PRJNA1250847. Original paper explicitly cites accession; re-used comparator cohorts are not independent new patients. NCBI/depositor terms; no CC licence inferred.
- GEO05: [GSE299738](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE299738), corroborated by [NCBI SRA BioSample](https://www.ncbi.nlm.nih.gov/biosample/SAMN44413079) and [original paper](https://doi.org/10.1111/jcpe.70108): 3 scRNA-seq samples, while the related multi-assay parent cohort reports 49 periodontitis patients; BioProject PRJNA1177177, SRA SRP540527. The 16S, histology and scRNA-seq modalities from the parent study share patients; do not multiply cohort counts. NCBI/depositor terms; direct downloads not audited.
- OMX01: [OMIX017754](https://ngdc.cncb.ac.cn/omix/release/OMIX017754) (2026-06-17; PRJCA060690): six human gingival biopsies (3 healthy, 3 periodontitis); primary provider says all files are **unavailable** pending human genetic resource registration. Included as a controlled/unavailable discovery record, not as downloadable training data. Licence not established.

**Review leads only:** [spatial periodontal atlas paper](https://pubmed.ncbi.nlm.nih.gov/42805970/) and [ferroptosis single-cell paper](https://pubmed.ncbi.nlm.nih.gov/42780883/) have no independently confirmed dataset accessions in this check. [DentalOPG-1550 v2](https://data.mendeley.com/datasets/rtt726b26d/2) is a general dental image resource with only 38 periodontitis-labelled objects, not a standalone periodontal cohort. [InReDD PhysioNet](https://physionet.org/content/inredd-pan924-ext-boneloss-769/1.0.0/) and [BoneLoss-PAN769 Zenodo](https://zenodo.org/records/21939261) describe the same source images with annotation count differences (21,047 vs 21,064), so the discrepancy is flagged, not duplicated.

Checks: schema preserved; CSV and JSON record IDs/fields compared; README counts and sections updated. Source metadata and licences were read from provider pages where possible, but no binary download, checksum or clinical annotation audit was performed. A public Lovable preview does not prove website publication or synchronization; verify the Atlas separately.

### Further source verification, 27 October 2026: Dryad and Hugging Face

- **EXP01 added (29 → 30):** [Dryad experimental gingival mechanobiology deposit](https://datadryad.org/dataset/doi:10.5061/dryad.xksn02vw6), published 2026-03-16. The provider exposes ~318.63 KB of figure-level CSVs with a detailed README documenting gingival collagen, ECM stiffness, cytokine, gene-expression and ex-vivo explant measures. [Dryad's current terms](https://datadryad.org/terms) describe published datasets as made public under CC0; the individual dataset page did not separately state a licence. It is experimental figure-level data, **not** a clinical patient dataset; donor count, file integrity and biological replication structure were not independently audited.
- [Periodontal-Reasoning-40k](https://huggingface.co/datasets/Wildstash/periodontal-reasoning-40k) added to unconfirmed leads only: the 40k preference-labelled text prompts may contain intentionally incorrect completions; clinical provenance and validation are not established. Do not use as patient ground truth.

After this additional discovery the dedicated catalogue has 30 records, including experimental datasets and restricted records. The same 883-patient SPT cohort remains one dataset regardless of its appearance in the general catalogue.

### Citation correction (27 October 2026)

OMIX017754 associated paper DOI corrected and verified against [PubMed PMID 42552554](https://pubmed.ncbi.nlm.nih.gov/42552554/): [10.1186/s12967-026-08623-y](https://doi.org/10.1186/s12967-026-08623-y). An earlier unverified DOI was replaced; the OMIX access status remains unavailable.

## Update: 3 November 2026 (Africa/Cairo)

Reviewed all five dedicated periodontics repository files before changes and compared accession/title/DOI/URLs with the 30 curated entries and the general Atlas discovery feed updated 2 November 2026. Targeted web searches across Zenodo, Figshare, Mendeley Data, PhysioNet, NCBI GEO, Europe PMC and periodontal research publications; coverage remains non-exhaustive. Confirmed the existing DentScanNet ultrasound (32 participants), MIO (765 images) and supportive periodontal therapy (883 patients) records were already present, so no duplicate additions. The 2023 Dryad-linked Kondo mouse gingival experimental workbook was not previously listed and was added as OMI07 (30 → 31). The record explicitly does not imply public scRNA-seq raw counts or microCT volumes. Source: https://doi.org/10.5061/dryad.hqbzkh1pb (mirror https://zenodo.org/records/10225488). Its listed file sizes are 27.0 kB XLSX plus 3.8 kB README; primary record describes mouse ligature-induced periodontitis and microCT measurements. Exact Dryad reuse terms and possible underlying raw-sequencing overlap remain to be verified. No files downloaded. Also inspected 2026-10-13 Mendeley Oral Health Care deposit (https://data.mendeley.com/datasets/mbznptkr26/1) but insufficient periodontal metadata to promote; noted as lead. The general catalogue added 916 intraoral periapical radiographs for endodontic/restorative segmentation, not a periodontal clinical cohort. No claim of rendered Atlas synchronization.

## Update: 10 November 2026 (Africa/Cairo)

Read current README.md, data/datasets.csv, data/datasets.json, docs/ADDITIONAL_LEADS.md and docs/SEARCH_LOG.md before edits. Compared the existing 31 dedicated records against the general Atlas discovery feed (last update 2026-11-09T15:16:35Z; 171 unverified leads) by title, source URL and DOI. Reviewed current external discovery candidates from Zenodo, Figshare, Hugging Face and Europe PMC and checked one previously missed primary Zenodo v2 record directly. Added **OMI08** (https://zenodo.org/records/21648577), published 2026-07-28, four XLSX files (58.1 MB) of therapy-resistant periodontitis FPKM, metabolomics, ELISA and qPCR. The original record confirms DOI, version and files, but does not establish a reuse licence or donor-level sample identifiers; neither is inferred. V1/v2 not double-counted. New dedicated total: **32 metadata records**. Other November salivary metabolomics, gingival fibroblast and clinical therapy records remain in ADDITIONAL_LEADS because direct primary record details, patient counts or licences could not be verified. No patient files were downloaded or redistributed. General hub integration and rendered Atlas visibility require separate verification; cross-repository links do not imply an additional independent cohort.

## Update: 3 December 2026 (Africa/Cairo)

Compared all 32 existing JSON entries and README/CSV/lead records with recent photographic and recession resources. Added IMG04–IMG10 (39 metadata records total). Source links are in the catalogue. The GingivitisSeg preprint reports 961 images and public release but the direct repository and Zenodo record could not be opened; secondary catalogue reports overlap with IMG01. Roboflow masood and dental project metadata verified from indexed/provider pages; Azureen Naja project indexed but direct page and licence not verified. FDTooth PhysioNet primary record confirms credentialed access, DUA and 241 patients. Sun et al. publisher explicitly confirms author-request availability; promoted from leads rather than double-counting. MouthCare provider search excerpt confirms sample size; direct dataset page inaccessible. BinaModel and registry studies retained as leads only. MIO, DentScanNet and gingivitis captioning already present, not duplicated. No image downloads, clinical annotation audit, patient-level overlap audit or reuse approval performed.

### Catalogue formatting correction — 3 December 2026

Rebuilt the photographic tables with contiguous Markdown rows and matching headers. Grouped IMG05, IMG06 and IMG09 under Gingival recession and root coverage; IMG08 under Periodontal anatomy and multimodal imaging; IMG04, IMG07 and IMG10 remain under Photographs and multimodal. Updated CSV and JSON categories to match. All 39 record IDs and access/rights metadata preserved; no new source verification or downloads performed.

## Correction: 9 December 2026 — MIO licence verification

- Rechecked the primary [MIO v2 Zenodo record](https://zenodo.org/records/22047269): the Rights section explicitly states **Creative Commons Attribution 4.0 International (CC BY 4.0)**. This corrects the earlier unconfirmed licence text in `data/datasets.csv`, `data/datasets.json` and `README.md`.
- The v2 deposit lists 765 intraoral photographs as three openly accessible ZIP archives. Prior versions (including the formerly restricted release) represent the same underlying dataset and are **not** added as independent cohorts.
- No images were downloaded and patient-level identifiers, actual download integrity and independent consent/reuse implications have not been audited. This was a metadata correction, **not a new dataset**.
- CSV and JSON both retain **39 records**; the general hub cross-link was also reviewed and corrected from 32 to 39 without adding these as new independent hub rows.
