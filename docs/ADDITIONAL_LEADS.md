# Additional leads, related resources and gaps

These leads are not counted as separate catalogue records unless explicitly promoted. Some are supplementary-only, unconfirmed releases, general-purpose resources or paper-level leads. Do not treat them as ready-to-train datasets.

| Lead | Source | What remains to verify |
|---|---|---|
| SDPSeg stained plaque segmentation: 565 scanner and 1,304 camera images described | https://github.com/anaanaa/SDPSeg-dataset | README still says dataset will come soon; download release unconfirmed |
| Root-coverage prediction from intraoral photographs (Sun et al., 2025) | https://pmc.ncbi.nlm.nih.gov/articles/PMC12699937/ | Promoted to IMG09 on 2026-12-03; author request confirmed; do not count twice |
| GEO GSE223328, GSE223924, GSE243173, GSE273165, GSE27993 | https://pmc.ncbi.nlm.nih.gov/articles/PMC12666856/ | Primary accession metadata and subject overlap need verification; paper reports these additional expression cohorts |
| Pooled periodontal oral metagenomics | https://pmc.ncbi.nlm.nih.gov/articles/PMC11575188/ | Retrieve constituent accessions and avoid counting pooled samples as a new independent cohort |
| Macrophage-associated periodontitis biomarkers | https://data.mendeley.com/datasets/sgszyym28d | Deposit describes supplementary tables, not a confirmed raw multi-omics cohort |
| Periodontitis and diabetic kidney disease experimental results | https://data.mendeley.com/datasets/mj43mc6kvy | Separate in-vivo/in-vitro data from human clinical data; inspect files and license |
| hBD3 chiral configurations and periodontitis | https://data.mendeley.com/datasets/3ystwvct9c | Experimental material; inspect biological system, files and license |
| Local sustained-release drugs in periodontitis and diabetes | https://data.mendeley.com/datasets/npnhbbr3mf | Meta-analysis deposit; identify extractable tables; not individual-patient data |
| Gingival recession and quality of life supplement | https://frontiersin.figshare.com/articles/dataset/Data_Sheet_1_The_impact_of_perceived_gingival_recession_on_oral_health-related_quality_of_life_a_cross-sectional_study_of_Saudi_adults_docx/32990837/1 | DOCX supplement; raw participant data not confirmed |
| Dental Implant Periapical Radiograph Dataset | https://data.mendeley.com/datasets/2ghjcpwphd/1 | Sparse metadata; peri-implantitis labels not confirmed |
| Implant panoramic dataset | https://data.mendeley.com/datasets/x4gr6mmwy4/1 | Implant-type classes; not a peri-implantitis benchmark |
| STS-Tooth | https://zenodo.org/records/10597292 | Supporting tooth segmentation; periodontal labels not established |
| Teeth3DS+ | https://crns-smartvision.github.io/teeth3ds | Supporting 3D anatomy; recession/root-coverage labels not established |

## New leads and cautions from 27 October 2026

| Lead | Source | What remains to verify |
|---|---|---|
| Spatially resolved single-cell atlas of periodontal epithelium (2026) | https://pubmed.ncbi.nlm.nih.gov/42805970/ | Paper reports spatial transcriptomics (4 healthy, 6 periodontitis) and scRNA-seq (2 healthy, 6 periodontitis); primary data accession and licence not yet established; **publication lead only** |
| Ferroptosis-driven periodontitis single-cell study (2026) | https://pubmed.ncbi.nlm.nih.gov/42780883/ | Identify primary accession, independently generated versus reused cells, sample IDs, and access; **publication lead only** |
| DentalOPG-1550 v2 (cross-specialty panoramic imaging) | https://data.mendeley.com/datasets/rtt726b26d/2 | 1,550 panoramics and only 38 periodontitis-labeled objects. Included in the general dental imaging catalogue, **not** counted as an independent periodontal-disease cohort in this dedicated list; determine diagnostic label granularity and patient overlap before periodontal benchmarking |
| Periodontal-Reasoning-40k (Hugging Face) | https://huggingface.co/datasets/Wildstash/periodontal-reasoning-40k | 40,000 labelled prompt/completion rows, apparently a synthetic/preference-training resource; provenance, clinical correctness and independence not verified. Do not treat as real patient data or validated diagnostic benchmark |
| InReDD/BoneLoss-PAN769 annotation release comparison | https://physionet.org/content/inredd-pan924-ext-boneloss-769/1.0.0/ | The 2026-09-17 PhysioNet extension reports 21,047 annotations, whereas the Zenodo v2 record reports 21,064; both derive from the same 769-image InReDD cohort. Reconcile audit versions; do **not** count as separate independent datasets |

## Deliberate exclusions

- Apical lesions: https://data.mendeley.com/datasets/kx52tk2ddj/3 — endodontic scope.
- Endodontic microbiome: https://data.mendeley.com/datasets/8f5nmkxxrt — apical disease, not periodontal pocket microbiome.
- Reviews and case-report PDFs without reusable dataset files are not promoted to core datasets.
- Unattributed scraped images and mirrors without clear provenance are not promoted to verified resources.

## Coverage gaps

Continue searching for paired pre/post periodontal surgery photographs, recession segmentation, peri-implantitis labels, furcation-specific datasets, periodontal CBCT annotations, histology, single-cell/spatial omics, proteomics/metabolomics and longitudinal clinical cohorts. No exhaustive coverage claim is made.

## 3 November 2026 — follow-up checks

- [Oral Health Care analytical dataset (Mendeley v1)](https://data.mendeley.com/datasets/mbznptkr26/1): published 13 October 2026, CC BY 4.0 indicated, but description contains only “Oral Health Care Analytical Dataset”; periodontal scope, samples, labels and downloadable file contents are **not confirmed**. Do not promote without inspecting the files.
- [Periodontal systemic-connections bibliometric corpus (Zenodo)](https://zenodo.org/records/23362563): open research bibliography and code over 3,937 Scopus publications; not a new clinical or molecular patient cohort. Already in general discovery feed; do not count as periodontal training dataset.
- [Intraoral periapical radiographs with 916 images (Mendeley)](https://data.mendeley.com/datasets/znby8r7bvc/1): periapical lesion, caries and restoration segmentation. Despite the category “Periapical Periodontitis”, **not** a verified gingivitis or periodontal bone-loss dataset. Curated in general dental imaging only.

## 10 November 2026 — leads requiring further verification

- [Salivary metabolomic profiles across periodontitis stages in pregnant women (Zenodo v2)](https://zenodo.org/records/23955083) and [earlier record](https://zenodo.org/records/23902174): automated source metadata lists metabolite data and analysis code, but primary pages were not accessible during this review. Verify whether these are versions of one deposit, sample counts, file list, licence and cohort overlap before adding a curated record.
- [Hypoxia/DMOG gingiva-derived mesenchymal stromal cell raw data](https://zenodo.org/records/23919304): candidate experimental gingival biology dataset; verify file contents, sample provenance and rights before promotion.
- [Gingival thickness and response to non-surgical periodontal therapy](https://figshare.com/articles/dataset/_b_Association_of_Gingival_Thickness_with_Stage-Specific_Response_to_Non-Surgical_Periodontal_Therapy_b_/34886751): Figshare candidate; determine whether actual patient-level outcomes or only supplementary figure/table material are deposited.
- [Multi-omics fibroblast supplementary table](https://frontiersin.figshare.com/articles/dataset/Table_1_Multi-omics_characterization_of_fibroblast_subpopulations_involved_in_osteogenic_differentiation_in_periodontitis_xlsx/34920597): publisher supplemental table only until original study data accessions are confirmed; do not count as independent transcriptomic cohort.

## 3 December 2026 — additional leads

- [BinaModel](https://github.com/BinaDental/BinaModel): pipeline reports merged recession class of approximately 1,961 images; source datasets are gitignored, include team-owned and third-party data, and may overlap other sources. Do not count the merged class as a separate downloadable cohort. Investigate original Roboflow sources `cards-fhyat/spot-yfdxr` and `bibbbs/gum-detection-merged-dataset-2` separately for rights and duplicates.
- [NCT07693322](https://clinicaltrials.gov/study/NCT07693322) and [NCT07775365](https://clinicaltrials.gov/study/NCT07775365): potential gingival recession/root-coverage collaboration leads from earlier discovery. Current registry details and dataset availability not independently established in this check; not training datasets.
