# Oral Pathology Datasets

A curated guide to **29 resources** for oral and maxillofacial pathology, including oral cancer, potentially malignant disorders, odontogenic lesions, salivary tumours, cytology and clinical oral images. The collection links to original dataset providers whenever possible.

> **This is a directory, not a copy of the image files.** Data access, licensing, consent and clinical suitability vary by source. Always check the dataset page and any data-use agreement before downloading, training models or redistributing files.

**[Browse detailed records](DATASET_DETAILS.md)** · **[Download the searchable catalogue](datasets.csv)** · **[How to use and contribute](CONTRIBUTING.md)**

## Quick guide

- **Egyptian histopathology:** Alexandria OSCC and SinaiU-OMP.
- **Oral cancer grading and prognosis:** ORCHID and Multi-OSCC.
- **Dysplasia and leukoplakia:** NDB-UFES and IISc OPMD WSI.
- **Cysts and tumours:** DOLCHID (paired CBCT and histology), plus SinaiU-OMP.
- **Brush cytology:** Multicentre Oral Cytology, UFSC OCPap and OOPID.
- **Clinical lesion detection:** OralTriD, SMART-OM, MeMoSA and the Egyptian Cairo dataset.
- **Salivary tumours:** SALV is included as an author-request resource; SinaiU-OMP includes pleomorphic adenoma images.

The access descriptions below summarize source statements; download functionality and current terms may change. In particular, **request / approval** does not mean immediate public download. Counts reflect the unit stated by each source: patients, slides, fields, patches and augmented images must not be treated as interchangeable.

## Histopathology: oral cancer and potentially malignant disorders

| Resource | Main use | Size reported | Access |
|---|---|---|---|
| [Alexandria OSCC](https://doi.org/10.17632/7m9zkcx539.1) | OSCC histopathology | 115 patients/cases; 1714 images | Download; check terms |
| [SinaiU-OMP](https://doi.org/10.17632/y9cjhmf8rz.1) | Oral and maxillofacial histopathology | Not reported; 300 images | Download; check terms |
| [Multi-OSCC](https://doi.org/10.5281/zenodo.16842637) | OSCC diagnosis and prognosis | 1325 patients/cases; 7950 images; approximately 34 GB | Download; check terms |
| [ORCHID](https://zenodo.org/records/12636426) | Oral pathology classification | 150 patient samples; 14,705 original images reported by archive; approximately 300,000 derived patches… | Download; check terms |
| [NDB-UFES](https://data.mendeley.com/datasets/bbmmm4wgr8/4) | Leukoplakia dysplasia and OSCC histopathology | 69 patients; 77 lesions; 237 image-and-metadata samples; 3,763 additional patches | Download; check terms |
| [Rahman Oral Histopathology](https://data.mendeley.com/datasets/ftmp4cvtmb/2) | OSCC histopathology | 230 patients/cases; 1224 images | Download; check terms |
| [OCDC](https://data.mendeley.com/datasets/9bsc36jyrt/1) | OSCC tumour segmentation | Not reported; 1020 patches from 15 whole-slide images | Download; check terms |
| [IISc OPMD WSI Repository](https://www.midas.iisc.ac.in/fe/datasets/oral/oral-pathology-a-whole-slide-imaging-repository-for-opmd) | OPMD histopathology | Not reported; Whole-slide repository | Verify access |

## Cytopathology

| Resource | Main use | Size reported | Access |
|---|---|---|---|
| [Multicentre Oral Cytology](https://doi.org/10.5281/zenodo.20686174) | Oral cytology screening and early OSCC detection | 234 patients/cases; 368 whole-slide images; approximately 700 GB; 858 annotated patches; 39246… | Download; check terms |
| [UFSC OCPap](https://data.mendeley.com/datasets/dr7ydy9xbk/2) | Oral cytology nucleus detection and segmentation | 8 distinct patients; 8 slides; 9,797 labelled tiles reported; supplied split describes a smaller subset | Download; check terms |
| [OOPID](https://oopid.jp/) | Oral exfoliative cytology | Not reported on dataset page; v0: 100 patches; v1: 9,593 patches | Download; policy applies |

## Odontogenic lesions and multimodal pathology

| Resource | Main use | Size reported | Access |
|---|---|---|---|
| [DOLCHID](https://doi.org/10.6084/m9.figshare.30156622) | Odontogenic lesion diagnosis | 262 patients/cases; 262 paired cases | Download; check terms |

## Clinical photographs of oral lesions

| Resource | Main use | Size reported | Access |
|---|---|---|---|
| [Cairo Annotated Oral Lesions](https://zenodo.org/records/14571990) | Oral lesion risk triage | Not reported; 9201 images | Request / approval |
| [Annotated Oral Cavity Images](https://zenodo.org/records/10664056) | Oral mucosal lesions and cancer | 714 patients/cases; 3000 images | Request / approval |
| [MeMoSA](https://workbench.memosa.my) | Oral mucosal lesions and referral triage | 6426 patients/cases; 30039 images | Request / approval |
| [SMART-OM](https://doi.org/10.6084/m9.figshare.31341790.v1) | Oral mucosa OPMD and cancer | 331 patients/cases; 2469 images | Download; check terms |
| [OralTriD](https://doi.org/10.5281/zenodo.15702341) | Oral lichen planus leukoplakia and benign-ulcer classification and segmentation | 350 patients/cases; 808 images; approximately 3 GB | Download; check terms |
| [Autooral](https://drive.google.com/file/d/1n29L25N4H0XFfyWxle95PqS6lyQwNv64/view?usp=sharing) | Oral-ulcer segmentation and classification | 80 patients/cases; 420 processed clinical photographs | Download; check terms |
| [BMIOCD](https://doi.org/10.17632/x4rkbb9zbk.1) | Oral cancer clinical photography and referral triage | Not reported; 800 images | Download; check terms |
| [PhotoMOCI](https://doi.org/10.34740/KAGGLE/DS/6080111) | Oral lesion classification detection segmentation and referral triage | 700 participants; one image per patient; 700 clinical photographs; 730 annotated lesions | Download; check terms |
| [CODE Oral Mucosa](https://doi.org/10.6084/m9.figshare.30550889.v5) | Normative oral mucosa photography and anomaly detection | 704 patients/cases; 5566 quality-assured images from 5632 acquired | Download; check terms |

## Adjacent head and neck cohorts and oral cancer records

| Resource | Main use | Size reported | Access |
|---|---|---|---|
| [TCGA-HNSC](https://portal.gdc.cancer.gov/projects/TCGA-HNSC) | Head and neck cancer multi-omics | 528 patients/cases; 528 project cases | Mixed open / controlled |
| [CPTAC-HNSCC](https://www.cancerimagingarchive.net/collection/cptac-hnscc/) | Head and neck cancer proteogenomics and imaging | 207 patients/cases; 207 patients; multimodal files | Mixed open / controlled |
| [HANCOCK](https://doi.org/10.7937/rcty-5h16) | Head and neck cancer multimodal cohort | 763 patients/cases; 13684 pathology images; 4.5 TB | Download; check terms |
| [lyDATA KSA Oral Cavity](https://zenodo.org/records/18231357) | Oral cavity squamous cell carcinoma lymphatic metastatic progression | 66 patients/cases; 66 patient records | Download; check terms |
| [SALV Registry](https://pmc.ncbi.nlm.nih.gov/articles/PMC13241568/) | Salivary gland tumour clinicopathology | 685 tumour resections; Digitised tumour-containing H&E slides; total slides not verified | Author request |

## Teaching and derivative research resources

| Resource | Main use | Size reported | Access |
|---|---|---|---|
| [COOP](https://openoralpathology.org/) | Oral pathology education and research cases | Not reported; De-identified scanned cases | Verify access |
| [OralPatho Reproducibility Assets](https://doi.org/10.5281/zenodo.19551358) | OSCC WSI detection and grading reproducibility | Source study: 1925 WSIs; patient count not reported; 12.3 GB archive with feature embeddings; model weights; prediction CSVs; sample WSIs | Public assets; full cohort restricted |
| [COLLECT](https://doi.org/10.5683/SP3/KXYCNY) | Counterfactual explainability and shortcut-learning evaluation | 40 base clinical images; patient count not reported; 600 concept-series images derived from 40 base images | Download; check terms |

## Choosing data for a study

1. Check the **case count**, diagnostic standard, country and whether the data contain images, slides, patches or only model outputs.
2. Separate patients and specimens across training, validation and test sets. Keep related fields, patches and augmented images together; where identifiers are unavailable, contact the creators or report the limitation.
3. Check for overlap between cohorts and derivative datasets before claiming external validation. Head-and-neck cohorts include non-oral subsites and need anatomical filtering.
4. Confirm the licence and any conditions for research, commercial use, derivative data and redistribution. Restricted collections may need an institutional email and approval.
5. Cite the original dataset and its associated article. Do not upload identifiable patient information or the original data files to this repository.

## Important notes

- **MeMoSA** requires an approved account and data-use request; licences differ between contributing collections.
- **ORCHID** lists 14,705 source images in the Indian Biological Images Archive and approximately 300,000 derived patches on the project site. The 150 patient samples are the more meaningful independent unit.
- **NDB-UFES** includes 237 image-and-metadata samples from 77 lesions in 69 patients, plus 3,763 patches.
- **UFSC OCPap** contains thousands of tiles from only eight patients. Its advertised split must be audited at slide/patient level.
- **lyDATA KSA Oral Cavity:** KSA refers to Kantonsspital Aarau, Switzerland.
- **SALV** is not openly downloadable; partial data may be made available upon author request.
- **OralPatho** consists mainly of derived embeddings, model weights, predictions and a small WSI sample. The full source cohort is restricted.

## Related projects

- [Oral Medicine AI Datasets](https://github.com/dr-lamia/oral-medicine-ai-datasets): broader clinical and research catalogue.
- [Dental Datasets Hub](https://github.com/dr-lamia/dental-datasets-hub): dental and maxillofacial datasets across specialties.

Sources have different last-review dates, recorded per row in the [catalogue](datasets.csv). A listed dataset may require further verification before use. This collection is a starting point, not a claim that every dataset in the field has been found.
