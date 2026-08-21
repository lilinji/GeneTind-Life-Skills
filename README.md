# GeneTind Life Skills

<div align="center">

**The largest open-source medical AI skills library for GeneTind.**

_1700+ curated skills · Clinical · Genomics · Drug Discovery · Bioinformatics · Medical Devices_

[English](#) | [中文](README_zh.md)

</div>

---

## What Is This?

**GeneTind Life Skills** is a curated collection of **1706 AI agent skills** covering the full spectrum of biomedical and clinical research. These skills are designed for [OpenClaw](https://github.com/lilinji/GeneTind-Life-Skills) / [NanoClaw](https://github.com/lilinji/GeneTind-Life-Skills) — Claude-based personal AI assistant frameworks — and transform a general-purpose AI agent into a powerful medical and scientific research companion.

Each skill is a self-contained module (a `SKILL.md` file) that:

- Teaches the agent specialized domain knowledge and workflows
- Connects to real databases, APIs, and computational tools
- Produces structured, clinically or scientifically relevant outputs

### Why This Collection Matters

| Without Skills                      | With GeneTind Life Skills                             |
| ----------------------------------- | ----------------------------------------------------- |
| Generic AI responses about medicine | Real PubMed / ClinicalTrials.gov / FDA queries        |
| No bioinformatics capability        | RNA-seq, scRNA-seq, GWAS, variant calling pipelines   |
| No drug intelligence                | ChEMBL, DrugBank, DDI prediction, pharmacovigilance   |
| No clinical documentation           | SOAP notes, discharge summaries, prior auth decisions |
| No genomics support                 | VCF annotation, ACMG classification, PRS calculation  |
| No regulatory guidance              | FDA, CE mark, IEC 62304, ISO 14971 compliance         |

This collection aggregates skills from **12+ open-source skill repositories** spanning academic research tools, clinical workflows, regulatory frameworks, and cutting-edge AI-driven protein design — giving your AI agent capabilities comparable to a team of specialized research scientists.

---

## Installation

### Requirements

- [GeneTind](https://github.com/lilinji/GeneTind-Life-Skills) installed and running, **or** [NanoClaw](https://github.com/lilinji/GeneTind-Life-Skills) as an alternative
- Git (for cloning this repo)

---

### For GeneTind Users

GeneTind loads skills from two locations:

| Priority | Path                  | Scope                            |
| -------- | --------------------- | -------------------------------- |
| High     | `<workspace>/skills/` | Per-workspace (recommended)      |
| Low      | `~/.genetind/skills/` | Global, shared across all agents |

#### Method 1 — Clone and Copy (Recommended)

```bash
# Clone this repository
git clone https://github.com/lilinji/GeneTind-Life-Skills.git

# Install to your workspace skills directory
cp -r GeneTind-Life-Skills/skills/* <your-workspace>/skills/

# Or install globally (available to all agents)
cp -r GeneTind-Life-Skills/skills/* ~/.genetind/skills/
```

Skills are picked up automatically on the next session. No restart needed.

#### Method 2 — ClawHub CLI

If you use the [ClawHub registry](https://clawhub.com), you can search and install individual skills from there. For bulk install from this collection, Method 1 is faster.

```bash
npm install -g clawhub
clawhub install <skill-slug>    # install a single skill
clawhub update --all            # update all installed skills
```

#### Method 3 — Configure Extra Directories

To point GeneTind at a cloned copy of this repo permanently, add it to `~/.genetind/genetind.json`:

```json
{
  "skills": {
    "load": {
      "extraDirs": ["/path/to/GeneTind-Life-Skills/skills"]
    }
  }
}
```

This mounts the entire collection without copying files.

#### Method 4 — Install Selected Skills Only

Pick skills relevant to your domain:

```bash
# Example: clinical + drug discovery stack
SKILLS=(
  "clinical-reports"
  "tooluniverse-drug-research"
  "tooluniverse-pharmacovigilance"
  "clinicaltrials-database"
  "biomedical-search"
  "tooluniverse-drug-drug-interaction"
)

for skill in "${SKILLS[@]}"; do
  cp -r GeneTind-Life-Skills/skills/$skill ~/.genetind/skills/
done
```

---

### For NanoClaw Users

NanoClaw loads skills into agent containers at startup from `container/skills/`.

```bash
# Clone and copy into NanoClaw container skills directory
git clone https://git.internal.genetind.com/GeneTind-Org/GeneTind-Life-Skills.git
cp -r GeneTind-Life-Skills/skills/* /path/to/NanoClaw/container/skills/

# Rebuild the container to apply
cd /path/to/NanoClaw
./container/build.sh
```

---

### Verification

After installation, ask your agent:

```
What medical and clinical skills do you have available?
```

Your agent should list the installed skills with their capabilities.

---

## Skills Overview

| Category                  | Count   | Highlights                                              |
| ------------------------- | ------- | ------------------------------------------------------- |
| General Tools             | 9       | Browser, deep research, PDF/DOCX/XLSX/PPTX              |
| Clinical & Medical        | 30+     | Prior auth, clinical reports, CDS, FHIR, USMLE          |
| Drug Discovery & Safety   | 20+     | DDI, pharmacovigilance, repurposing, ADMET              |
| Scientific Databases      | 35+     | PubMed, ChEMBL, UniProt, GWAS Catalog, FDA              |
| Bioinformatics (gptomics) | 228     | Variant calling, RNA-seq, scRNA-seq, ATAC-seq           |
| Omics Tools               | 50+     | Scanpy, scVI, spatial transcriptomics, proteomics       |
| Protein Design            | 15+     | RFdiffusion, ProteinMPNN, AlphaFold, BindCraft          |
| Health & Wellness         | 19      | Nutrition, sleep, fitness, TCM, mental health           |
| Medical Device Regulatory | 47      | FDA, IEC 62304, ISO 14971, EU MDR, FHIR                 |
| BioOS Extended Suite      | 285+    | End-to-end workflows, oncology agents, clinical AI      |
| ClawBio Pipelines         | 22      | scRNA orchestration, GWAS, ancestry, pharmacogenomics   |
| Simulation & Ontology     | 17      | Ontology validation, numerical solvers, mesh generation |
| **Total**                 | **1706** |                                                         |

---

## Table of Contents

### General & Core

- [General Tools](#general-tools)

### Medical & Clinical

- [Medical Tools](#medical-tools)
- [Drug Safety & Chemical Biology](#drug-safety--chemical-biology)
- [Medical Imaging & Pathology](#medical-imaging--pathology)
- [Healthcare ML & Clinical AI](#healthcare-ml--clinical-ai)
- [Mental Health & Crisis Intervention](#mental-health--crisis-intervention)
- [Health & Wellness Analytics](#health--wellness-analytics)
- [Medical Device & Regulatory](#medical-device--regulatory)
- [Medical Device Software (meddev-agent-skills)](#medical-device-software-aminalammeddev-agent-skills)

### Scientific Databases

- [Scientific Databases (Genomics & Variants)](#scientific-databases-genomics--variants)
- [Scientific Databases (Proteins, Pathways & Drugs)](#scientific-databases-proteins-pathways--drugs)
- [Cancer Genomics Databases](#cancer-genomics-databases)
- [Genomic & Molecular Databases](#genomic--molecular-databases)
- [Structural Biology & Drug Discovery](#structural-biology--drug-discovery)

### Bioinformatics (gptomics bio-\* suite)

- [Bioinformatics Tools & Pipelines](#bioinformatics-tools--pipelines)
- [Bioinformatics — Clinical Databases & Variant Analysis](#bioinformatics--clinical-databases--variant-analysis)
- [Bioinformatics — Sequencing & Read QC](#bioinformatics--sequencing--read-qc)
- [Bioinformatics — Differential Expression & Transcriptomics](#bioinformatics--differential-expression--transcriptomics)
- [Bioinformatics — Pathway & Network Analysis](#bioinformatics--pathway--network-analysis)
- [Bioinformatics — Single-Cell & Spatial Omics](#bioinformatics--single-cell--spatial-omics)
- [Bioinformatics — Epigenomics & Chromatin](#bioinformatics--epigenomics--chromatin)
- [Bioinformatics — Metagenomics & Microbiome](#bioinformatics--metagenomics--microbiome)
- [Bioinformatics — Immunoinformatics & Flow Cytometry](#bioinformatics--immunoinformatics--flow-cytometry)
- [Bioinformatics — Multi-Omics Integration](#bioinformatics--multi-omics-integration)
- [Bioinformatics — Proteomics & Metabolomics](#bioinformatics--proteomics--metabolomics)
- [Bioinformatics — Structural Biology & Cheminformatics](#bioinformatics--structural-biology--cheminformatics)
- [Bioinformatics — Epidemiological & Causal Genomics](#bioinformatics--epidemiological--causal-genomics)

### Omics & Computational Biology

- [Single-Cell & Spatial Omics](#single-cell--spatial-omics)
- [Single-Cell & Trajectory Analysis](#single-cell--trajectory-analysis)
- [Proteomics & Mass Spectrometry](#proteomics--mass-spectrometry)
- [Cheminformatics & Drug Discovery](#cheminformatics--drug-discovery)
- [Protein Structure & Design](#protein-structure--design)
- [Phylogenetics & Network Analysis](#phylogenetics--network-analysis)

### ClawBio Pipelines

- [Bioinformatics Orchestration & Pipelines (ClawBio)](#bioinformatics-orchestration--pipelines-clawbio)
- [Genomics, Ancestry & Pharmacogenomics (ClawBio)](#genomics-ancestry--pharmacogenomics-clawbio)
- [Structural Biology & Literature (ClawBio)](#structural-biology--literature-clawbio)

### BioOS Extended Suite

- [BioOS Extended Bioinformatics Suite](#bioos-extended-bioinformatics-suite-mdbabumiamssmlllms-universal-life-science-and-clinical-skills-)
- [Oncology & Precision Medicine Agents (BioOS)](#oncology--precision-medicine-agents-bioos)
- [Hematology & Blood Disorders (BioOS)](#hematology--blood-disorders-bioos)
- [Immunology & Cell Therapy (BioOS)](#immunology--cell-therapy-bioos)
- [Single-Cell & Spatial Agents (BioOS)](#single-cell--spatial-agents-bioos)
- [Drug Discovery & Design (BioOS)](#drug-discovery--design-bioos)
- [Clinical AI & Healthcare (BioOS)](#clinical-ai--healthcare-bioos)
- [Research Infrastructure & Agents (BioOS)](#research-infrastructure--agents-bioos)

### Data Science & Tools

- [Statistics & Data Analysis](#statistics--data-analysis)
- [Data Processing & Scientific Computing](#data-processing--scientific-computing)
- [Scientific Visualization & Communication](#scientific-visualization--communication)
- [Public Health & Time Series](#public-health--time-series)
- [Computational Simulation & Ontology](#computational-simulation--ontology-heshamfsmaterials-simulation-skills)
- [Analyst Personas](#analyst-personas)
- [Lab Automation & Integration](#lab-automation--integration)
- [Scientific Research & Writing](#scientific-research--writing)
- [Scientific Literature & Reference Management](#scientific-literature--reference-management)
- [Additional Scientific Tools](#additional-scientific-tools)
- [Developer Workflow Skills](#developer-workflow-skills-obra-superpowers)

---

## Skills List

---

## General Tools

| Skill                                              | Description                                                                                                                                                                                                                                                     |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [agent-browser](skills/agent-browser/)             | Browse the web for any task — research topics, read articles, interact with web apps, fill forms, take screenshots, extract data, and test web pages. Use whenever a browser would be useful.                                                                   |
| [find-skills](skills/find-skills/)                 | Helps users discover and install agent skills when they ask questions like "how do I do X", "find a skill for X", "is there a skill that can...", or express interest in extending capabilities.                                                                |
| [multi-search-engine](skills/multi-search-engine/) | Multi search engine integration with 17 engines (8 CN + 9 Global). Supports Baidu, Bing, 360, Sogou, WeChat, Google, DuckDuckGo, WolframAlpha and more. Supports advanced operators, time filters, site search. No API keys required.                           |
| [wikipedia-search](skills/wikipedia-search/)       | Search and fetch structured content from Wikipedia using the MediaWiki API for reliable, encyclopedic information. Supports multi-language queries.                                                                                                             |
| [deep-research](skills/deep-research/)             | Execute autonomous multi-step deep research on any topic. Searches multiple sources, reads full content, synthesizes findings, and produces a structured report. Use for comprehensive research, literature reviews, competitive analysis, or topic deep-dives. |
| [pdf](skills/pdf/)                                 | Comprehensive PDF toolkit — extract text and tables, create new PDFs, merge/split documents, handle forms, OCR scanned PDFs. Use when working with any .pdf file.                                                                                               |
| [docx](skills/docx/)                               | Create, edit, and analyze Word documents (.docx). Supports tracked changes, comments, formatting preservation, and text extraction. Use for drafting, redlining, or extracting content from Word files.                                                         |
| [xlsx](skills/xlsx/)                               | Spreadsheet creation, editing, and analysis. Supports formulas, formatting, data analysis, and visualization. Use for any .xlsx, .xlsm, .csv, or .tsv task.                                                                                                     |
| [pptx](skills/pptx/)                               | Presentation creation, editing, and analysis. Supports layouts, speaker notes, templates, and design. Use for any .pptx file.                                                                                                                                   |
| [doc-coauthoring](skills/doc-coauthoring/)         | Guide users through a structured workflow for co-authoring documentation. Use when writing documentation, proposals, technical specs, decision docs, or similar structured content.                                                                             |

---

## Medical Tools

| Skill                                                                                                      | Description                                                                                                                                                                                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [pubmed-search](skills/pubmed-search/)                                                                     | Search PubMed for scientific literature. Use when the user asks to find papers, search literature, look up research, find publications, or asks about recent studies.                                                                                                                                                                                                                          |
| [medical-research-toolkit](skills/medical-research-toolkit/)                                               | Query 14+ biomedical databases for drug repurposing, target discovery, clinical trials, and literature research. Access ChEMBL, PubMed, ClinicalTrials.gov, OpenTargets, OpenFDA, OMIM, Reactome, KEGG, UniProt, and more through a unified MCP endpoint.                                                                                                                                      |
| [medical-specialty-briefs](skills/medical-specialty-briefs/)                                               | Generate daily or on-demand medical research briefs for any medical specialty. Searches latest research from top-tier journals (NEJM, Lancet, JAMA, BMJ, Nature Medicine), delivers concise summaries with 1-sentence takeaways and direct links. Use when user asks for medical news, research updates, or specialty-specific updates (endocrinology, cardiology, oncology, neurology, etc.). |
| [usmle](skills/usmle/)                                                                                     | Prepare for US medical licensing exams with progress tracking, weak area analysis, question bank management, and residency match planning. Covers Step 1/2 CK/Step 3, IMG-specific guidance, score prediction, and wellbeing support.                                                                                                                                                          |
| [medical-entity-extractor](skills/medical-entity-extractor/)                                               | Extract medical entities (symptoms, medications, lab values, diagnoses) from patient messages.                                                                                                                                                                                                                                                                                                 |
| [patiently-ai](skills/patiently-ai/)                                                                       | Simplifies medical documents for patients. Takes doctor's letters, test results, prescriptions, discharge summaries, and clinical notes and explains them in clear, personalised language.                                                                                                                                                                                                     |
| [biomedical-search](skills/biomedical-search/)                                                             | Complete biomedical information search combining PubMed, preprints, clinical trials, and FDA drug labels. Powered by Valyu semantic search.                                                                                                                                                                                                                                                    |
| [medical-imaging-review](skills/medical-imaging-review/)                                                   | Write comprehensive literature reviews for medical imaging AI research. Use when writing survey papers, systematic reviews, or literature analyses on imaging topics.                                                                                                                                                                                                                          |
| [fhir-developer-skill](skills/fhir-developer-skill/)                                                       | FHIR API development guide for building healthcare endpoints (Patient, Observation, Encounter, Condition, MedicationRequest). Use when developing or integrating FHIR REST APIs.                                                                                                                                                                                                               |
| [clinical-trial-protocol-skill](skills/clinical-trial-protocol-skill/)                                     | Generate clinical trial protocols for medical devices or drugs. Use when designing clinical studies, creating FDA submission documentation, or developing protocols for investigational products.                                                                                                                                                                                              |
| [prior-auth-review-skill](skills/prior-auth-review-skill/)                                                 | Automate payer review of prior authorization (PA) requests. Assesses medical necessity, validates against coverage policies, and generates PA decisions.                                                                                                                                                                                                                                       |
| [clinical-reports](skills/clinical-reports/)                                                               | Write comprehensive clinical reports — case reports (CARE guidelines), diagnostic reports (radiology/pathology/lab), clinical trial reports (ICH-E3, CSR), and patient documentation (SOAP, H&P, discharge summaries). HIPAA/FDA/ICH-GCP compliant.                                                                                                                                            |
| [clinicaltrials-database](skills/clinicaltrials-database/)                                                 | Query ClinicalTrials.gov via API v2. Search trials by condition, drug, location, status, or phase. Retrieve trial details by NCT ID, export data for clinical research and patient matching.                                                                                                                                                                                                   |
| [clinical-decision-support](skills/clinical-decision-support/)                                             | Generate clinical decision support (CDS) documents for pharmaceutical and clinical research — patient cohort analyses, treatment recommendation reports with GRADE evidence grading, biomarker integration, and statistical outputs (hazard ratios, survival curves).                                                                                                                          |
| [tooluniverse-clinical-trial-design](skills/tooluniverse-clinical-trial-design/)                           | Strategic clinical trial design feasibility assessment. Evaluates patient population sizing, biomarker prevalence, endpoint selection, comparator analysis, safety monitoring, and regulatory pathways. Use when planning Phase 1/2 trials or assessing trial feasibility.                                                                                                                     |
| [tooluniverse-disease-research](skills/tooluniverse-disease-research/)                                     | Generate comprehensive disease research reports covering epidemiology, mechanisms, diagnostics, treatments, and ongoing trials. Use when asking about diseases, syndromes, or needing systematic disease analysis.                                                                                                                                                                             |
| [tooluniverse-literature-deep-research](skills/tooluniverse-literature-deep-research/)                     | Deep literature research with target disambiguation, evidence grading, and structured theme extraction. Resolves gene/protein IDs, identifies synonyms, synthesizes biological models, and generates testable hypotheses. Use for thorough literature reviews or target profiles.                                                                                                              |
| [tooluniverse-clinical-guidelines](skills/tooluniverse-clinical-guidelines/)                               | Search and retrieve clinical practice guidelines from 12+ sources (NICE, WHO, ADA, AHA/ACC, NCCN, SIGN, CPIC, etc.). Covers cardiology, oncology, diabetes, pharmacogenomics, and more. Use when asking about treatment recommendations or standard of care.                                                                                                                                   |
| [tooluniverse-drug-research](skills/tooluniverse-drug-research/)                                           | Comprehensive drug research reports covering identity, pharmacology, targets, clinical trials, safety, pharmacogenomics, and ADMET. Use for drug profiling, safety assessment, or clinical development research.                                                                                                                                                                               |
| [tooluniverse-drug-repurposing](skills/tooluniverse-drug-repurposing/)                                     | Identify drug repurposing candidates using target-based, compound-based, and disease-driven strategies. Finds new indications for approved drugs by analyzing targets, bioactivity, and safety profiles.                                                                                                                                                                                       |
| [tooluniverse-drug-drug-interaction](skills/tooluniverse-drug-drug-interaction/)                           | Drug-drug interaction prediction and risk assessment. Analyzes CYP450/transporter mechanisms, severity classification, and provides management strategies. Supports polypharmacy analysis (3+ drugs) and alternative drug recommendations.                                                                                                                                                     |
| [tooluniverse-rare-disease-diagnosis](skills/tooluniverse-rare-disease-diagnosis/)                         | Differential diagnosis for rare diseases based on phenotype and genetic data. Matches symptoms to HPO terms, identifies candidate diseases from Orphanet/OMIM, and interprets variants of uncertain significance.                                                                                                                                                                              |
| [tooluniverse-pharmacovigilance](skills/tooluniverse-pharmacovigilance/)                                   | Analyze drug safety signals from FDA adverse event reports, label warnings, and pharmacogenomic data. Calculates PRR/ROR, identifies serious adverse events, and assesses pharmacogenomic risk.                                                                                                                                                                                                |
| [tooluniverse-clinical-trial-matching](skills/tooluniverse-clinical-trial-matching/)                       | Patient-to-trial matching for precision medicine and oncology. Ranks trials from ClinicalTrials.gov by molecular eligibility, clinical criteria, biomarker alignment, and geographic feasibility with a quantitative Trial Match Score (0-100).                                                                                                                                                |
| [literature-review](skills/literature-review/)                                                             | Systematic literature reviews across multiple databases (PubMed, arXiv, bioRxiv, Semantic Scholar). Produces professionally formatted reports with verified citations in APA, Nature, Vancouver styles.                                                                                                                                                                                        |
| [tooluniverse-precision-oncology](skills/tooluniverse-precision-oncology/)                                 | Actionable treatment recommendations for cancer patients based on molecular profile. Interprets tumor mutations, identifies FDA-approved therapies, clinical trials, and resistance mechanisms.                                                                                                                                                                                                |
| [tooluniverse-cancer-variant-interpretation](skills/tooluniverse-cancer-variant-interpretation/)           | Clinical interpretation of somatic mutations in cancer. Given gene+variant (e.g., EGFR L858R, BRAF V600E), assesses oncogenicity, therapeutic implications, and trial eligibility.                                                                                                                                                                                                             |
| [tooluniverse-variant-analysis](skills/tooluniverse-variant-analysis/)                                     | Production-ready VCF processing, variant annotation, and mutation analysis. Parses VCF files, annotates with ClinVar/gnomAD/COSMIC, and interprets clinical significance.                                                                                                                                                                                                                      |
| [tooluniverse-variant-interpretation](skills/tooluniverse-variant-interpretation/)                         | Systematic clinical variant interpretation from raw calls to ACMG-classified recommendations. Aggregates evidence from ClinVar, gnomAD, literature, and population databases.                                                                                                                                                                                                                  |
| [tooluniverse-structural-variant-analysis](skills/tooluniverse-structural-variant-analysis/)               | Comprehensive structural variant (SV/CNV) analysis for clinical genomics. Classifies SVs, assesses pathogenicity, and interprets copy number alterations.                                                                                                                                                                                                                                      |
| [tooluniverse-polygenic-risk-score](skills/tooluniverse-polygenic-risk-score/)                             | Build and interpret polygenic risk scores (PRS) for complex diseases using GWAS summary statistics. Calculates genetic risk profiles and interprets PRS percentiles.                                                                                                                                                                                                                           |
| [tooluniverse-precision-medicine-stratification](skills/tooluniverse-precision-medicine-stratification/)   | Patient stratification for precision medicine by integrating genomic, clinical, and therapeutic data. Identifies treatment-relevant subgroups and biomarker-driven therapy options.                                                                                                                                                                                                            |
| [tooluniverse-gwas-trait-to-gene](skills/tooluniverse-gwas-trait-to-gene/)                                 | Discover genes associated with diseases and traits using GWAS Catalog (500k+ associations) and Open Targets Genetics locus-to-gene predictions.                                                                                                                                                                                                                                                |
| [tooluniverse-gwas-drug-discovery](skills/tooluniverse-gwas-drug-discovery/)                               | Transform GWAS signals into drug targets and repurposing opportunities. Performs locus-to-gene mapping, druggability assessment, and existing drug identification.                                                                                                                                                                                                                             |
| [tooluniverse-gwas-study-explorer](skills/tooluniverse-gwas-study-explorer/)                               | Compare GWAS studies and assess replication across cohorts. Integrates NHGRI-EBI GWAS Catalog and Open Targets Genetics for cross-study meta-analysis.                                                                                                                                                                                                                                         |
| [tooluniverse-gwas-finemapping](skills/tooluniverse-gwas-finemapping/)                                     | Identify and prioritize causal variants at GWAS loci using statistical fine-mapping. Computes posterior probabilities and credible sets for causal variant identification.                                                                                                                                                                                                                     |
| [tooluniverse-gwas-snp-interpretation](skills/tooluniverse-gwas-snp-interpretation/)                       | Interpret SNPs from GWAS studies by aggregating evidence from GWAS Catalog, Open Targets Genetics, and ClinVar. Retrieves variant-trait associations and functional annotations.                                                                                                                                                                                                               |
| [tooluniverse-phylogenetics](skills/tooluniverse-phylogenetics/)                                           | Phylogenetics and sequence analysis — alignment processing, evolutionary tree construction, and evolutionary metrics for pathogens or species.                                                                                                                                                                                                                                                 |
| [tooluniverse-epigenomics](skills/tooluniverse-epigenomics/)                                               | Epigenomics data processing — methylation array analysis (CpG filtering, differential methylation), chromatin accessibility, and histone modification analysis.                                                                                                                                                                                                                                |
| [tooluniverse-rnaseq-deseq2](skills/tooluniverse-rnaseq-deseq2/)                                           | RNA-seq differential expression analysis using PyDESeq2. Performs normalization, dispersion estimation, Wald testing, LFC shrinkage, and pathway enrichment.                                                                                                                                                                                                                                   |
| [tooluniverse-single-cell](skills/tooluniverse-single-cell/)                                               | Single-cell RNA-seq analysis using scanpy. Performs QC, normalization, PCA, UMAP, Leiden clustering, trajectory analysis, and cell type annotation.                                                                                                                                                                                                                                            |
| [tooluniverse-spatial-transcriptomics](skills/tooluniverse-spatial-transcriptomics/)                       | Spatial transcriptomics data analysis — maps gene expression in tissue architecture. Supports 10x Visium, MERFISH, seqFISH, and Slide-seq platforms.                                                                                                                                                                                                                                           |
| [tooluniverse-spatial-omics-analysis](skills/tooluniverse-spatial-omics-analysis/)                         | Computational analysis for spatial multi-omics data integration — spatially variable genes, domain annotation, and tissue-resolved omics.                                                                                                                                                                                                                                                      |
| [tooluniverse-proteomics-analysis](skills/tooluniverse-proteomics-analysis/)                               | Mass spectrometry proteomics analysis — protein quantification, differential expression, PTMs, and protein-protein interaction network construction.                                                                                                                                                                                                                                           |
| [tooluniverse-metabolomics](skills/tooluniverse-metabolomics/)                                             | Metabolomics research — identifies metabolites and searches databases (HMDB 220k+ metabolites, MetaboLights, Metabolomics Workbench).                                                                                                                                                                                                                                                          |
| [tooluniverse-metabolomics-analysis](skills/tooluniverse-metabolomics-analysis/)                           | Metabolomics data analysis — metabolite identification, quantification, pathway analysis, and metabolic flux from LC-MS, GC-MS, or NMR data.                                                                                                                                                                                                                                                   |
| [tooluniverse-multi-omics-integration](skills/tooluniverse-multi-omics-integration/)                       | Integrate transcriptomics, proteomics, epigenomics, genomics, and metabolomics for systems biology and precision medicine.                                                                                                                                                                                                                                                                     |
| [tooluniverse-multiomic-disease-characterization](skills/tooluniverse-multiomic-disease-characterization/) | Systems-level disease characterization integrating genomics, transcriptomics, proteomics, pathway, and therapeutic layers.                                                                                                                                                                                                                                                                     |
| [tooluniverse-expression-data-retrieval](skills/tooluniverse-expression-data-retrieval/)                   | Retrieve gene expression and omics datasets from ArrayExpress and BioStudies with quality assessment and structured reports.                                                                                                                                                                                                                                                                   |
| [tooluniverse-gene-enrichment](skills/tooluniverse-gene-enrichment/)                                       | Gene enrichment and pathway analysis using gseapy, PANTHER, STRING, Reactome. Supports GO enrichment, KEGG pathways, and 40+ ToolUniverse tools.                                                                                                                                                                                                                                               |
| [tooluniverse-systems-biology](skills/tooluniverse-systems-biology/)                                       | Systems biology and pathway analysis using Reactome, KEGG, WikiPathways, Pathway Commons, and BioModels. Network modeling and pathway simulation.                                                                                                                                                                                                                                              |
| [tooluniverse-protein-interactions](skills/tooluniverse-protein-interactions/)                             | Protein-protein interaction network analysis using STRING, BioGRID, and SASBDB. Maps interaction networks with confidence scores and functional modules.                                                                                                                                                                                                                                       |
| [tooluniverse-protein-structure-retrieval](skills/tooluniverse-protein-structure-retrieval/)               | Retrieve protein structure data from RCSB PDB, PDBe, and AlphaFold with quality assessment and comprehensive structural profiles.                                                                                                                                                                                                                                                              |
| [tooluniverse-protein-therapeutic-design](skills/tooluniverse-protein-therapeutic-design/)                 | Design novel protein therapeutics (binders, enzymes, scaffolds) using AI-guided de novo design — RFdiffusion, ProteinMPNN, and ESM.                                                                                                                                                                                                                                                            |
| [tooluniverse-antibody-engineering](skills/tooluniverse-antibody-engineering/)                             | Antibody engineering and optimization for therapeutics — humanization, affinity maturation, developability assessment, and immunogenicity prediction.                                                                                                                                                                                                                                          |
| [tooluniverse-immune-repertoire-analysis](skills/tooluniverse-immune-repertoire-analysis/)                 | TCR/BCR repertoire analysis from sequencing data — clonality, diversity, V(D)J gene usage, clonal expansion, and antigen specificity prediction.                                                                                                                                                                                                                                               |
| [tooluniverse-immunotherapy-response-prediction](skills/tooluniverse-immunotherapy-response-prediction/)   | Predict patient response to immune checkpoint inhibitors using multi-biomarker integration — TMB, MSI, PD-L1, TIL signatures, and HLA typing.                                                                                                                                                                                                                                                  |
| [tooluniverse-infectious-disease](skills/tooluniverse-infectious-disease/)                                 | Pathogen characterization and drug repurposing for infectious disease outbreaks. Identifies taxonomy, essential proteins, structural targets, and treatment options.                                                                                                                                                                                                                           |
| [tooluniverse-crispr-screen-analysis](skills/tooluniverse-crispr-screen-analysis/)                         | CRISPR screen analysis for functional genomics — pooled or arrayed screens (knockout/activation/interference) to identify essential genes and hits.                                                                                                                                                                                                                                            |
| [tooluniverse-target-research](skills/tooluniverse-target-research/)                                       | Comprehensive biological target intelligence — protein info, structure, interactions, pathways, expression, variant landscape, and drug pipeline.                                                                                                                                                                                                                                              |
| [tooluniverse-network-pharmacology](skills/tooluniverse-network-pharmacology/)                             | Compound-target-disease network analysis for drug repurposing, polypharmacology discovery, and systems pharmacology.                                                                                                                                                                                                                                                                           |
| [tooluniverse-statistical-modeling](skills/tooluniverse-statistical-modeling/)                             | Statistical modeling on biomedical datasets — linear/logistic regression, mixed-effects models, survival analysis, and Bayesian methods.                                                                                                                                                                                                                                                       |
| [tooluniverse-image-analysis](skills/tooluniverse-image-analysis/)                                         | Biomedical microscopy image analysis — colony morphometry, cell counting, fluorescence quantification, and statistical comparison of imaging data.                                                                                                                                                                                                                                             |
| [literature-search](skills/literature-search/)                                                             | Comprehensive scientific literature search across PubMed, arXiv, bioRxiv, medRxiv using natural language queries powered by Valyu semantic search.                                                                                                                                                                                                                                             |
| [medrxiv-search](skills/medrxiv-search/)                                                                   | Search medRxiv medical preprints with natural language queries powered by Valyu semantic search.                                                                                                                                                                                                                                                                                               |
| [clinical-trials-search](skills/clinical-trials-search/)                                                   | Search ClinicalTrials.gov with natural language queries — find trials by condition, enrollment status, and outcomes via Valyu.                                                                                                                                                                                                                                                                 |
| [drug-discovery-search](skills/drug-discovery-search/)                                                     | End-to-end drug discovery platform combining ChEMBL, DrugBank, targets, and FDA labels via natural language Valyu search.                                                                                                                                                                                                                                                                      |
| [drug-labels-search](skills/drug-labels-search/)                                                           | Search FDA drug labels with natural language queries — indications, dosing, and safety data via Valyu.                                                                                                                                                                                                                                                                                         |
| [chembl-search](skills/chembl-search/)                                                                     | Search ChEMBL bioactive molecules database — compounds, assay data, and bioactivity via Valyu semantic search.                                                                                                                                                                                                                                                                                 |
| [open-targets-search](skills/open-targets-search/)                                                         | Search Open Targets drug-disease associations and target validation via Valyu semantic search.                                                                                                                                                                                                                                                                                                 |
| [patents-search](skills/patents-search/)                                                                   | Search global patents with natural language queries — prior art, patent landscapes, and innovation tracking via Valyu.                                                                                                                                                                                                                                                                         |
| [drugbank-search](skills/drugbank-search/)                                                                 | Search DrugBank comprehensive drug database — mechanisms, interactions, and safety data via Valyu semantic search.                                                                                                                                                                                                                                                                             |
| [arxiv-search](skills/arxiv-search/)                                                                       | Search arXiv preprints (biology, medicine, AI) using natural language queries powered by Valyu semantic search.                                                                                                                                                                                                                                                                                |
| [gwas-database](skills/gwas-database/)                                                                     | Query NHGRI-EBI GWAS Catalog for SNP-trait associations by rs ID, disease/trait, or gene. Retrieve p-values and summary statistics for genetic epidemiology.                                                                                                                                                                                                                                   |
| [scikit-survival](skills/scikit-survival/)                                                                 | Survival analysis and time-to-event modeling in Python — Kaplan-Meier, Cox regression, log-rank tests, and censored data handling using scikit-survival.                                                                                                                                                                                                                                       |

---

### Drug Safety & Chemical Biology

| Skill                                                                                        | Description                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [tooluniverse-adverse-event-detection](skills/tooluniverse-adverse-event-detection/)         | Detect and analyze adverse drug event signals using FDA FAERS data, drug labels, disproportionality analysis (PRR, ROR, IC), and biomedical evidence. Generates quantitative safety signal scores (0-100).   |
| [tooluniverse-binder-discovery](skills/tooluniverse-binder-discovery/)                       | Discover novel small molecule binders for protein targets using structure-based and ligand-based approaches. Creates actionable reports with candidate compounds, ADMET profiles, and synthesis feasibility. |
| [tooluniverse-chemical-compound-retrieval](skills/tooluniverse-chemical-compound-retrieval/) | Retrieves chemical compound information from PubChem and ChEMBL with disambiguation, cross-referencing, and quality assessment. Comprehensive compound profiles with identifiers, properties, bioactivity.   |
| [tooluniverse-chemical-safety](skills/tooluniverse-chemical-safety/)                         | Comprehensive chemical safety and toxicology assessment integrating ADMET-AI predictions, CTD toxicogenomics, FDA label safety data, DrugBank safety profiles, and STITCH chemical-protein interactions.     |
| [tooluniverse-drug-target-validation](skills/tooluniverse-drug-target-validation/)           | Computational validation of drug targets across 10 dimensions: disambiguation, disease association, druggability, chemical matter, clinical precedent, safety, and expression evidence.                      |
| [tooluniverse-sequence-retrieval](skills/tooluniverse-sequence-retrieval/)                   | Retrieve biological sequences (DNA, RNA, protein) from NCBI and ENA with gene disambiguation, accession type handling, and comprehensive sequence profiles.                                                  |

---

### Scientific Databases (Genomics & Variants)

| Skill                                        | Description                                                                                                                                                                                     |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [clinvar-database](skills/clinvar-database/) | Query NCBI ClinVar for variant clinical significance. Search by gene/position, interpret pathogenicity classifications, access via E-utilities API or FTP, annotate VCFs, for genomic medicine. |
| [clinpgx-database](skills/clinpgx-database/) | Access ClinPGx pharmacogenomics data (successor to PharmGKB). Query gene-drug interactions, CPIC guidelines, allele functions, for precision medicine and genotype-guided dosing decisions.     |
| [cosmic-database](skills/cosmic-database/)   | Access COSMIC cancer mutation database. Query somatic mutations, Cancer Gene Census, mutational signatures, gene fusions, for cancer research and precision oncology. Requires authentication.  |
| [ensembl-database](skills/ensembl-database/) | Query Ensembl genome database REST API for 250+ species. Gene lookups, sequence retrieval, variant analysis, comparative genomics, orthologs, VEP predictions, for genomic research.            |
| [gene-database](skills/gene-database/)       | Query NCBI Gene via E-utilities/Datasets API. Search by symbol/ID, retrieve gene info (RefSeqs, GO, locations, phenotypes), batch lookups, for gene annotation and functional analysis.         |
| [geo-database](skills/geo-database/)         | Access NCBI GEO for gene expression/genomics data. Search/download microarray and RNA-seq datasets (GSE, GSM, GPL), retrieve SOFT/Matrix files, for transcriptomics and expression analysis.    |
| [ena-database](skills/ena-database/)         | Access European Nucleotide Archive via API/FTP. Retrieve DNA/RNA sequences, raw reads (FASTQ), genome assemblies by accession, for genomics and bioinformatics pipelines.                       |
| [gget](skills/gget/)                         | CLI/Python toolkit for rapid bioinformatics queries with access to 20+ databases: Ensembl, UniProt, AlphaFold, ARCHS4, Enrichr, OpenTargets, COSMIC, BLAST, and more.                           |
| [pysam](skills/pysam/)                       | Genomic file toolkit. Read/write SAM/BAM/CRAM alignments, VCF/BCF variants, FASTA/FASTQ sequences, extract regions, calculate coverage, for NGS data processing pipelines.                      |

---

### Scientific Databases (Proteins, Pathways & Drugs)

| Skill                                                                      | Description                                                                                                                                                                                                |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [alphafold-database](skills/alphafold-database/)                           | Access AlphaFold's 200M+ AI-predicted protein structures. Retrieve structures by UniProt ID, download PDB/mmCIF files, analyze confidence metrics (pLDDT, PAE), for drug discovery and structural biology. |
| [pdb-database](skills/pdb-database/)                                       | Access RCSB PDB for 3D protein/nucleic acid structures. Search by text/sequence/structure, download coordinates (PDB/mmCIF), retrieve metadata, for structural biology and drug discovery.                 |
| [uniprot-database](skills/uniprot-database/)                               | Direct REST API access to UniProt. Protein searches, FASTA retrieval, ID mapping, Swiss-Prot/TrEMBL. For multi-database workflows, prefer bioservices (unified interface to 40+ services).                 |
| [string-database](skills/string-database/)                                 | Query STRING API for protein-protein interactions (59M proteins, 20B interactions). Network analysis, GO/KEGG enrichment, interaction discovery, 5000+ species, for systems biology.                       |
| [kegg-database](skills/kegg-database/)                                     | Direct REST API access to KEGG (academic use). Pathway analysis, gene-pathway mapping, metabolic pathways, drug interactions, ID conversion.                                                               |
| [reactome-database](skills/reactome-database/)                             | Query Reactome REST API for pathway analysis, enrichment, gene-pathway mapping, disease pathways, molecular interactions, expression analysis, for systems biology.                                        |
| [brenda-database](skills/brenda-database/)                                 | Access BRENDA enzyme database via SOAP API. Retrieve kinetic parameters (Km, kcat), reaction equations, organism data, substrate-specific enzyme info for biochemical research.                            |
| [hmdb-database](skills/hmdb-database/)                                     | Access Human Metabolome Database (220K+ metabolites). Search by name/ID/structure, retrieve chemical properties, biomarker data, NMR/MS spectra, pathways, for metabolomics.                               |
| [metabolomics-workbench-database](skills/metabolomics-workbench-database/) | Access NIH Metabolomics Workbench via REST API (4,200+ studies). Query metabolites, RefMet nomenclature, MS/NMR data, m/z searches, for metabolomics and biomarker discovery.                              |
| [pubchem-database](skills/pubchem-database/)                               | Query PubChem via PUG-REST API (110M+ compounds). Search by name/CID/SMILES, retrieve properties, similarity/substructure searches, bioactivity, for cheminformatics.                                      |
| [chembl-database](skills/chembl-database/)                                 | Query ChEMBL's bioactive molecules and drug discovery data. Search compounds by structure/properties, retrieve bioactivity data (IC50, Ki), find inhibitors, for medicinal chemistry.                      |
| [drugbank-database](skills/drugbank-database/)                             | Access comprehensive drug information from DrugBank including drug properties, interactions, targets, pathways, chemical structures, and pharmacology data.                                                |
| [zinc-database](skills/zinc-database/)                                     | Access ZINC (230M+ purchasable compounds). Search by ZINC ID/SMILES, similarity searches, 3D-ready structures for docking, analog discovery, for virtual screening.                                        |
| [opentargets-database](skills/opentargets-database/)                       | Query Open Targets Platform for target-disease associations, drug target discovery, tractability/safety data, genetics/omics evidence, known drugs, for therapeutic target identification.                 |
| [fda-database](skills/fda-database/)                                       | Query openFDA API for drugs, devices, adverse events, recalls, regulatory submissions (510k, PMA), substance identification (UNII), for FDA regulatory data analysis.                                      |
| [pubmed-database](skills/pubmed-database/)                                 | Direct REST API access to PubMed. Advanced Boolean/MeSH queries, E-utilities API, batch processing, citation management.                                                                                   |
| [openalex-database](skills/openalex-database/)                             | Query and analyze scholarly literature using the OpenAlex database. Search for academic papers, analyze research trends, find works by authors or institutions.                                            |
| [biorxiv-database](skills/biorxiv-database/)                               | Search bioRxiv preprint server by keywords, authors, date ranges, or categories, retrieving paper metadata for life sciences preprint discovery.                                                           |
| [bioservices](skills/bioservices/)                                         | Primary Python tool for 40+ bioinformatics services. Unified API for UniProt, KEGG, ChEMBL, PubChem, Reactome, QuickGO — preferred for multi-database workflows.                                           |
| [uspto-database](skills/uspto-database/)                                   | Access USPTO APIs for patent/trademark searches, examination history (PEDS), assignments, citations, office actions, for IP analysis and prior art searches.                                               |

---

### Bioinformatics Tools & Pipelines

| Skill                                                | Description                                                                                                                                                                   |
| ---------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [biopython](skills/biopython/)                       | Primary Python toolkit for molecular biology: PubMed/NCBI queries (Bio.Entrez), sequence manipulation, file parsing (FASTA, GenBank, FASTQ, PDB), BLAST workflows.            |
| [scikit-bio](skills/scikit-bio/)                     | Biological data toolkit. Sequence analysis, alignments, phylogenetic trees, diversity metrics (alpha/beta, UniFrac), ordination (PCoA), PERMANOVA, for microbiome analysis.   |
| [etetoolkit](skills/etetoolkit/)                     | Phylogenetic tree toolkit (ETE). Tree manipulation (Newick/NHX), evolutionary event detection, orthology/paralogy, NCBI taxonomy, visualization (PDF/SVG), for phylogenomics. |
| [deeptools](skills/deeptools/)                       | NGS analysis toolkit. BAM to bigWig conversion, QC (correlation, PCA, fingerprints), heatmaps/profiles (TSS, peaks), for ChIP-seq, RNA-seq, ATAC-seq visualization.           |
| [nextflow-development](skills/nextflow-development/) | Run nf-core bioinformatics pipelines (rnaseq, sarek, atacseq) on sequencing data. Use for RNA-seq, WGS/WES, or ATAC-seq from local FASTQs or public datasets (GEO/SRA).       |
| [fastq-analysis](skills/fastq-analysis/)             | SRA downloading, FASTQ quality control, STAR alignment, gene quantification, and single-cell kallisto/bustools pipelines for bulk and single-cell sequencing data.            |
| [geniml](skills/geniml/)                             | Genomic interval data (BED files) for machine learning tasks. Train region embeddings (Region2Vec, BEDspace), single-cell ATAC-seq analysis.                                  |
| [gtars](skills/gtars/)                               | High-performance genomic interval analysis in Rust with Python bindings. Genomic regions, BED files, coverage tracks, overlap detection, tokenization for ML models.          |
| [arboreto](skills/arboreto/)                         | Infer gene regulatory networks (GRNs) from gene expression data using GRNBoost2 and GENIE3 algorithms. For bulk RNA-seq and single-cell RNA-seq regulatory network inference. |
| [lamindb](skills/lamindb/)                           | Open-source biological data framework for queryable, traceable, reproducible, and FAIR datasets (scRNA-seq, genomics, imaging).                                               |
| [dnanexus-integration](skills/dnanexus-integration/) | DNAnexus cloud genomics platform. Build apps/applets, manage data, dxpy Python SDK, run workflows, FASTQ/BAM/VCF, for genomics pipeline development.                          |
| [latchbio-integration](skills/latchbio-integration/) | Latch platform for bioinformatics workflows. Build pipelines with Latch SDK, @workflow/@task decorators, deploy serverless workflows, Nextflow/Snakemake integration.         |

---

### Single-Cell & Spatial Omics

| Skill                                                                | Description                                                                                                                                                                         |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [anndata](skills/anndata/)                                           | Working with annotated data matrices in Python for single-cell genomics analysis, managing experimental measurements with metadata and large-scale omics data.                      |
| [scanpy](skills/scanpy/)                                             | Single-cell RNA-seq analysis. Load .h5ad/10X data, QC, normalization, PCA/UMAP/t-SNE, Leiden clustering, marker genes, cell type annotation, trajectory.                            |
| [scvi-tools](skills/scvi-tools/)                                     | Deep learning for single-cell analysis: data integration/batch correction (scVI/scANVI), ATAC-seq (PeakVI), CITE-seq (totalVI), multiome (MultiVI), spatial deconvolution (DestVI). |
| [single-cell-rna-qc](skills/single-cell-rna-qc/)                     | Quality control on single-cell RNA-seq data (.h5ad or .h5 files) using scverse best practices with MAD-based filtering and comprehensive visualizations.                            |
| [cellxgene-census](skills/cellxgene-census/)                         | Query CZ CELLxGENE Census (61M+ cells). Filter by cell type/tissue/disease, retrieve expression data, integrate with scanpy/PyTorch, for population-scale single-cell analysis.     |
| [pydeseq2](skills/pydeseq2/)                                         | Differential gene expression analysis (Python DESeq2). Identify DE genes from bulk RNA-seq counts, Wald tests, FDR correction, volcano/MA plots.                                    |
| [bulk-combat-correction](skills/bulk-combat-correction/)             | Remove batch effects from merged bulk RNA-seq or microarray cohorts using pyComBat, with corrected matrix export and pre/post correction visualizations.                            |
| [bulk-deg-analysis](skills/bulk-deg-analysis/)                       | Bulk RNA-seq DEG pipeline: gene ID mapping, DESeq2 normalization, statistical testing, visualization, and pathway enrichment via OmicVerse.                                         |
| [bulk-deseq2-analysis](skills/bulk-deseq2-analysis/)                 | PyDESeq2-based differential expression analysis with ID mapping, DE testing, fold-change thresholding, and enrichment visualization.                                                |
| [bulk-stringdb-ppi](skills/bulk-stringdb-ppi/)                       | Query STRING for protein interactions, build PPI graphs with pyPPI, and render network figures for bulk gene lists.                                                                 |
| [bulk-to-single-deconvolution](skills/bulk-to-single-deconvolution/) | Convert bulk RNA-seq cohorts to synthetic single-cell datasets using Bulk2Single workflow for cell fraction estimation and beta-VAE generation.                                     |
| [bulk-trajblend-interpolation](skills/bulk-trajblend-interpolation/) | Extend scRNA-seq developmental trajectories with BulkTrajBlend by generating intermediate cells from bulk RNA-seq using beta-VAE and GNN models.                                    |
| [bulk-wgcna-analysis](skills/bulk-wgcna-analysis/)                   | Run PyWGCNA through OmicVerse — co-expression module construction, eigengene visualization, and hub gene extraction.                                                                |
| [single-annotation](skills/single-annotation/)                       | Single-cell annotation workflows: SCSA, MetaTiME, CellVote, CellMatch, GPTAnno, and weighted KNN transfer for annotating cell types across modalities.                              |
| [single-cellphone-db](skills/single-cellphone-db/)                   | Run CellPhoneDB v5 on annotated single-cell data to infer ligand-receptor networks and produce CellChat-style visualizations.                                                       |
| [single-clustering](skills/single-clustering/)                       | Single-cell clustering workflow: QC, multimethod clustering, topic modeling, cNMF, and cross-batch integration in OmicVerse.                                                        |
| [single-downstream-analysis](skills/single-downstream-analysis/)     | OmicVerse downstream tutorials covering AUCell scoring, metacell DEG, and related exports for single-cell data.                                                                     |
| [single-multiomics](skills/single-multiomics/)                       | OmicVerse multi-omics tutorials: MOFA, GLUE pairing, SIMBA integration, TOSICA transfer, and StaVIA cartography.                                                                    |
| [single-preprocessing](skills/single-preprocessing/)                 | Single-cell preprocessing in OmicVerse: QC, normalization, HVG detection, PCA/embedding pipelines (CPU/GPU).                                                                        |
| [single-to-spatial-mapping](skills/single-to-spatial-mapping/)       | Map scRNA-seq atlases onto spatial transcriptomics slides using Single2Spatial workflow for deep-forest training and marker visualization.                                          |
| [single-trajectory](skills/single-trajectory/)                       | OmicVerse trajectory workflows: PAGA, Palantir, VIA, velocity coupling, and fate scoring.                                                                                           |
| [spatial-tutorials](skills/spatial-tutorials/)                       | Spatial transcriptomics tutorials: preprocessing, deconvolution, and downstream modeling across Visium, Visium HD, Stereo-seq, and Slide-seq.                                       |
| [tcga-preprocessing](skills/tcga-preprocessing/)                     | Ingest TCGA sample sheets, expression archives, and clinical carts into OmicVerse, with survival metadata initialization and AnnData export.                                        |
| [gsea-enrichment](skills/gsea-enrichment/)                           | Gene set enrichment analysis in OmicVerse with correct geneset format handling for loading pathway databases and running GSEA.                                                      |

---

### Cheminformatics & Drug Discovery

| Skill                                      | Description                                                                                                                                                                        |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [rdkit](skills/rdkit/)                     | Cheminformatics toolkit for fine-grained molecular control. SMILES/SDF parsing, descriptors (MW, LogP, TPSA), fingerprints, substructure search, 2D/3D generation, similarity.     |
| [datamol](skills/datamol/)                 | Pythonic RDKit wrapper with simplified interface for standard drug discovery: SMILES parsing, standardization, descriptors, fingerprints, clustering, 3D conformer generation.     |
| [medchem](skills/medchem/)                 | Medicinal chemistry filters. Apply drug-likeness rules (Lipinski, Veber), PAINS filters, structural alerts, complexity metrics, for compound prioritization and library filtering. |
| [diffdock](skills/diffdock/)               | Diffusion-based molecular docking. Predict protein-ligand binding poses from PDB/SMILES, confidence scores, virtual screening, for structure-based drug design.                    |
| [molfeat](skills/molfeat/)                 | Molecular featurization for ML (100+ featurizers). ECFP, MACCS, descriptors, pretrained models (ChemBERTa), convert SMILES to features, for QSAR and molecular ML.                 |
| [deepchem](skills/deepchem/)               | Molecular machine learning toolkit. Property prediction (ADMET, toxicity), GNNs (GCN, MPNN), MoleculeNet benchmarks, pretrained models, for drug discovery ML.                     |
| [torchdrug](skills/torchdrug/)             | Graph-based drug discovery toolkit. Molecular property prediction (ADMET), protein modeling, knowledge graph reasoning, molecular generation, retrosynthesis, GNNs.                |
| [torch_geometric](skills/torch_geometric/) | Graph Neural Networks (PyG). Node/graph classification, link prediction, GCN, GAT, GraphSAGE, molecular property prediction, for geometric deep learning in drug discovery.        |
| [pytdc](skills/pytdc/)                     | Therapeutics Data Commons. AI-ready drug discovery datasets (ADME, toxicity, DTI), benchmarks, scaffold splits, molecular oracles, for therapeutic ML.                             |
| [cobrapy](skills/cobrapy/)                 | Constraint-based metabolic modeling (COBRA). FBA, FVA, gene knockouts, flux sampling, SBML models, for systems biology and metabolic engineering.                                  |

---

### Proteomics & Mass Spectrometry

| Skill                        | Description                                                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [matchms](skills/matchms/)   | Mass spectrometry spectral analysis. Process mzML/MGF/MSP files, spectral similarity (cosine, modified cosine), metadata harmonization, compound identification.             |
| [pyopenms](skills/pyopenms/) | Python interface to OpenMS for LC-MS/MS proteomics and metabolomics workflows. File handling (mzML, mzXML, mzTab, pepXML, mzIdentML) and quantification.                     |
| [flowio](skills/flowio/)     | Parse FCS (Flow Cytometry Standard) files v2.0-3.1. Extract events as NumPy arrays, read metadata/channels, convert to CSV/DataFrame, for flow cytometry data preprocessing. |

---

### Protein Structure & Design

| Skill                                                        | Description                                                                                                                                                                   |
| ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [esm](skills/esm/)                                           | ESM3 generative multimodal protein design (sequence, structure, function) and ESM C efficient protein embeddings. Protein language models for sequence scoring and embedding. |
| [alphafold](skills/alphafold/)                               | Validate protein designs using AlphaFold2 structure prediction. Validates designed sequences, predicts binder-target complex structures, calculates pLDDT/PAE metrics.        |
| [boltz](skills/boltz/)                                       | Structure prediction using Boltz-1/Boltz-2, an open biomolecular structure predictor for protein complexes, binder validation, and open-source AlphaFold alternative.         |
| [boltzgen](skills/boltzgen/)                                 | All-atom protein design using BoltzGen diffusion model. Side-chain aware design from the start, designing around small molecules or ligands.                                  |
| [chai](skills/chai/)                                         | Structure prediction using Chai-1 foundation model for protein-protein complexes, binder validation, and protein-small molecule interaction prediction.                       |
| [rfdiffusion](skills/rfdiffusion/)                           | Generate protein backbones using RFdiffusion diffusion model for de novo protein structure generation and binder scaffold design.                                             |
| [bindcraft](skills/bindcraft/)                               | End-to-end binder design using BindCraft hallucination with built-in AF2 validation for production-quality binder campaigns.                                                  |
| [binder-design](skills/binder-design/)                       | Guidance for choosing the right protein binder design tool (BoltzGen, BindCraft, or RFdiffusion) and planning binder design campaigns.                                        |
| [proteinmpnn](skills/proteinmpnn/)                           | Design protein sequences using ProteinMPNN inverse folding for RFdiffusion backbones, sequence redesign, and partial fixed-position design.                                   |
| [ligandmpnn](skills/ligandmpnn/)                             | Ligand-aware protein sequence design using LigandMPNN for sequences around small molecules, enzyme active site design, and binding pocket optimization.                       |
| [solublempnn](skills/solublempnn/)                           | Solubility-optimized protein sequence design using SolubleMPNN for E. coli expression, reducing aggregation, and solubility optimization.                                     |
| [foldseek](skills/foldseek/)                                 | Structure similarity search with Foldseek for finding similar structures in PDB/AFDB databases, structural homology search, and evolutionary relationship discovery.          |
| [ipsae](skills/ipsae/)                                       | Binder design ranking using ipSAE (interprotein Score from Aligned Errors) for ranking binder designs and filtering BindCraft or RFdiffusion outputs.                         |
| [pdb](skills/pdb/)                                           | Fetch and analyze protein structures from RCSB PDB by PDB ID, search for similar structures, prepare targets for binder design.                                               |
| [protein-design-workflow](skills/protein-design-workflow/)   | End-to-end guidance for protein design pipelines from project initiation to experimental validation.                                                                          |
| [protein-qc](skills/protein-qc/)                             | Quality control metrics and filtering thresholds for protein design: pLDDT, PAE, ipTM for binding, expression, and structure evaluation.                                      |
| [cell-free-expression](skills/cell-free-expression/)         | Guidance for cell-free protein synthesis (CFPS) optimization, troubleshooting low yield/aggregation, and optimizing DNA template design.                                      |
| [binding-characterization](skills/binding-characterization/) | Guidance for SPR and BLI binding characterization experiments, kinetics interpretation, and troubleshooting poor binding signal.                                              |

---

### Medical Imaging & Pathology

| Skill                                                | Description                                                                                                                                                          |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [pydicom](skills/pydicom/)                           | Python library for working with DICOM medical imaging files. Reading, writing, modifying DICOM data, extracting pixel data, handling metadata and multi-frame files. |
| [histolab](skills/histolab/)                         | Digital pathology image processing toolkit for whole slide images (WSI). Process H&E or IHC stained tissue images, extract tiles from gigapixel slides.              |
| [pathml](skills/pathml/)                             | Computational pathology toolkit for analyzing WSI and multiparametric imaging data. H&E stained images, multiplex immunofluorescence, spatial omics integration.     |
| [omero-integration](skills/omero-integration/)       | Microscopy data management platform. Access images via Python, retrieve datasets, analyze pixels, manage ROIs/annotations, for high-content screening workflows.     |
| [neurokit2](skills/neurokit2/)                       | Comprehensive biosignal processing: ECG, EEG, EDA, RSP, PPG, EMG, EOG signals. Cardiovascular signal analysis, neurophysiology, and physiological data processing.   |
| [neuropixels-analysis](skills/neuropixels-analysis/) | Neuropixels neural recording analysis. Load SpikeGLX/OpenEphys data, Kilosort4 spike sorting, quality metrics, Allen/IBL curation, for neuroscience research.        |

---

### Healthcare ML & Clinical AI

| Skill                                | Description                                                                                                                                                                            |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [pyhealth](skills/pyhealth/)         | Comprehensive healthcare AI toolkit for developing ML models with clinical data (EHR, claims). Task definition API, model training, evaluation for clinical NLP and prediction.        |
| [scikit-learn](skills/scikit-learn/) | Machine learning in Python: supervised learning (classification, regression), unsupervised learning (clustering, dimensionality reduction), model evaluation, hyperparameter tuning.   |
| [transformers](skills/transformers/) | Pre-trained transformer models for NLP, computer vision, audio, and multimodal tasks. Text generation, classification, question answering, and biomedical NLP (BioBERT, ClinicalBERT). |
| [shap](skills/shap/)                 | Model interpretability using SHAP (SHapley Additive exPlanations). Explain ML model predictions, compute feature importance, generate SHAP plots for biomedical models.                |
| [umap-learn](skills/umap-learn/)     | UMAP dimensionality reduction. Fast nonlinear manifold learning for 2D/3D visualization, clustering preprocessing (HDBSCAN), for high-dimensional omics data.                          |

---

### Statistics & Data Analysis

| Skill                                                          | Description                                                                                                                                                            |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [statistical-analysis](skills/statistical-analysis/)           | Statistical analysis toolkit. Hypothesis tests (t-test, ANOVA, chi-square), regression, correlation, Bayesian stats, power analysis, assumption checks, APA reporting. |
| [statsmodels](skills/statsmodels/)                             | Statistical modeling: OLS, GLM, logistic, ARIMA, time series, hypothesis tests, diagnostics, AIC/BIC, for rigorous statistical inference.                              |
| [pymc](skills/pymc/)                                           | Bayesian modeling with PyMC. Build hierarchical models, MCMC (NUTS), variational inference, LOO/WAIC comparison, posterior checks, for probabilistic programming.      |
| [simpy](skills/simpy/)                                         | Process-based discrete-event simulation for clinical systems: queues, resources, time-based events. Useful for modeling hospital workflows and patient flow.           |
| [exploratory-data-analysis](skills/exploratory-data-analysis/) | Comprehensive exploratory data analysis on scientific data files across 200+ file formats — structure, content, quality assessment, and visualization.                 |
| [data-stats-analysis](skills/data-stats-analysis/)             | Statistical tests, hypothesis testing, correlation analysis, and multiple testing corrections using scipy and statsmodels (OmicVerse).                                 |
| [data-transform](skills/data-transform/)                       | Transform, clean, reshape, and preprocess biological data using pandas and numpy (OmicVerse).                                                                          |
| [data-viz-plots](skills/data-viz-plots/)                       | Create publication-quality plots and visualizations using matplotlib and seaborn (OmicVerse).                                                                          |
| [scientific-visualization](skills/scientific-visualization/)   | Create publication figures with matplotlib/seaborn/plotly. Multi-panel layouts, error bars, significance markers, colorblind-safe, PDF/EPS/TIFF export.                |

---

### Lab Automation & Integration

| Skill                                                                | Description                                                                                                                                                               |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [opentrons-integration](skills/opentrons-integration/)               | Lab automation platform for Flex/OT-2 robots. Write Protocol API v2 protocols, liquid handling, hardware modules (heater-shaker, thermocycler), labware management.       |
| [pylabrobot](skills/pylabrobot/)                                     | Laboratory automation toolkit for controlling liquid handlers, plate readers, pumps, heater shakers, incubators, centrifuges, and analytical equipment.                   |
| [benchling-integration](skills/benchling-integration/)               | Benchling R&D platform integration. Access registry (DNA, proteins), inventory, ELN entries, workflows via API, build Benchling Apps, for lab data management automation. |
| [labarchive-integration](skills/labarchive-integration/)             | Electronic lab notebook API integration. Access notebooks, manage entries/attachments, backup notebooks, integrate with Protocols.io/Jupyter/REDCap.                      |
| [protocolsio-integration](skills/protocolsio-integration/)           | Integration with protocols.io API for managing scientific protocols — search, create, update, publish protocols, and manage protocol steps and reagents.                  |
| [instrument-data-to-allotrope](skills/instrument-data-to-allotrope/) | Convert laboratory instrument output files (PDF, CSV, Excel, TXT) to Allotrope Simple Model (ASM) JSON format for LIMS systems, data lakes, and downstream analysis.      |

---

### Scientific Research & Writing

| Skill                                                                | Description                                                                                                                                                                          |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [scientific-writing](skills/scientific-writing/)                     | Write scientific manuscripts in full paragraphs using a two-stage process: section outlines then full text. Covers all sections of research papers.                                  |
| [scientific-critical-thinking](skills/scientific-critical-thinking/) | Evaluate research rigor. Assess methodology, experimental design, statistical validity, biases, confounding, evidence quality (GRADE, Cochrane ROB).                                 |
| [scientific-brainstorming](skills/scientific-brainstorming/)         | Research ideation partner. Generate hypotheses, explore interdisciplinary connections, challenge assumptions, develop methodologies, identify research gaps.                         |
| [hypothesis-generation](skills/hypothesis-generation/)               | Generate testable hypotheses. Formulate from observations, design experiments, explore competing explanations, develop predictions, propose mechanisms.                              |
| [scientific-problem-selection](skills/scientific-problem-selection/) | Help scientists with research problem selection, project ideation, troubleshooting stuck projects, and strategic scientific decisions.                                               |
| [peer-review](skills/peer-review/)                                   | Systematic peer review toolkit. Evaluate methodology, statistics, design, reproducibility, ethics, figure integrity, reporting standards, for manuscript and grant review.           |
| [citation-management](skills/citation-management/)                   | Comprehensive citation management. Search Google Scholar and PubMed for papers, extract accurate metadata, validate citations, generate BibTeX entries.                              |
| [research-grants](skills/research-grants/)                           | Write competitive research proposals for NSF, NIH, DOE, and DARPA. Agency-specific formatting, review criteria, budget preparation, broader impacts.                                 |
| [research-lookup](skills/research-lookup/)                           | Look up current research using Perplexity's Sonar Pro Search or Sonar Reasoning Pro via OpenRouter. Automatically selects best model for the query complexity.                       |
| [biomni](skills/biomni/)                                             | Autonomous biomedical AI agent framework for executing complex research tasks across genomics, drug discovery, molecular biology, and clinical analysis.                             |
| [treatment-plans](skills/treatment-plans/)                           | Generate concise (3-4 page) medical treatment plans in LaTeX/PDF format for all clinical specialties including general medicine, rehabilitation, mental health, and chronic disease. |

---

### Bioinformatics — Clinical Databases & Variant Analysis

| Skill                                                                                                    | Description                                                                                      |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [bio-clinical-databases-clinvar-lookup](skills/bio-clinical-databases-clinvar-lookup/)                   | Query ClinVar for clinical variant classifications, pathogenicity assertions, and review status. |
| [bio-clinical-databases-dbsnp-queries](skills/bio-clinical-databases-dbsnp-queries/)                     | Query dbSNP for SNP frequency, allele, and functional annotation data.                           |
| [bio-clinical-databases-gnomad-frequencies](skills/bio-clinical-databases-gnomad-frequencies/)           | Retrieve population allele frequencies from gnomAD for rare variant interpretation.              |
| [bio-clinical-databases-hla-typing](skills/bio-clinical-databases-hla-typing/)                           | HLA typing from sequencing data using standard typing tools and databases.                       |
| [bio-clinical-databases-myvariant-queries](skills/bio-clinical-databases-myvariant-queries/)             | Batch query MyVariant.info for aggregated variant annotations from multiple databases.           |
| [bio-clinical-databases-pharmacogenomics](skills/bio-clinical-databases-pharmacogenomics/)               | PharmGKB/CPIC pharmacogenomics variant lookup for drug-gene interactions.                        |
| [bio-clinical-databases-polygenic-risk](skills/bio-clinical-databases-polygenic-risk/)                   | Calculate polygenic risk scores from GWAS summary statistics and genotype data.                  |
| [bio-clinical-databases-somatic-signatures](skills/bio-clinical-databases-somatic-signatures/)           | Extract and classify mutational signatures from somatic variant catalogs (COSMIC).               |
| [bio-clinical-databases-tumor-mutational-burden](skills/bio-clinical-databases-tumor-mutational-burden/) | Compute tumor mutational burden (TMB) from somatic variant calls.                                |
| [bio-clinical-databases-variant-prioritization](skills/bio-clinical-databases-variant-prioritization/)   | Rank and filter candidate variants by pathogenicity scores, inheritance, and phenotype match.    |
| [bio-variant-calling](skills/bio-variant-calling/)                                                       | GATK-based germline variant calling pipeline from aligned BAM/CRAM files.                        |
| [bio-variant-calling-clinical-interpretation](skills/bio-variant-calling-clinical-interpretation/)       | Interpret variant calls in clinical context with ACMG guidelines.                                |
| [bio-variant-calling-deepvariant](skills/bio-variant-calling-deepvariant/)                               | DeepVariant deep-learning variant caller for short-read WGS/WES data.                            |
| [bio-variant-calling-filtering-best-practices](skills/bio-variant-calling-filtering-best-practices/)     | Apply VQSR and hard-filtering best practices to variant call sets.                               |
| [bio-variant-calling-joint-calling](skills/bio-variant-calling-joint-calling/)                           | Joint genotyping across multiple samples for improved variant discovery.                         |
| [bio-variant-calling-structural-variant-calling](skills/bio-variant-calling-structural-variant-calling/) | Call structural variants (SVs) from long-read or paired-end sequencing.                          |
| [bio-variant-annotation](skills/bio-variant-annotation/)                                                 | Annotate VCF files with functional, population, and clinical consequence data.                   |
| [bio-variant-normalization](skills/bio-variant-normalization/)                                           | Normalize variant representations (left-alignment, decomposition) for consistent comparison.     |
| [bio-vcf-basics](skills/bio-vcf-basics/)                                                                 | Read, write, and parse VCF files; filter by quality, region, and sample.                         |
| [bio-vcf-manipulation](skills/bio-vcf-manipulation/)                                                     | Advanced VCF manipulation: merging, splitting, reformatting, subset extraction.                  |
| [bio-vcf-statistics](skills/bio-vcf-statistics/)                                                         | Compute variant statistics: ts/tv ratio, heterozygosity, depth distributions.                    |
| [bio-gatk-variant-calling](skills/bio-gatk-variant-calling/)                                             | End-to-end GATK HaplotypeCaller variant calling with BQSR and joint genotyping.                  |
| [bio-copy-number-cnv-annotation](skills/bio-copy-number-cnv-annotation/)                                 | Annotate CNV calls with gene content, database overlap, and clinical significance.               |
| [bio-copy-number-cnv-visualization](skills/bio-copy-number-cnv-visualization/)                           | Visualize copy number profiles and segment plots from WGS/WES data.                              |
| [bio-copy-number-cnvkit-analysis](skills/bio-copy-number-cnvkit-analysis/)                               | CNVKit copy number analysis for targeted sequencing and WES data.                                |
| [bio-copy-number-gatk-cnv](skills/bio-copy-number-gatk-cnv/)                                             | GATK4 somatic copy number alteration calling pipeline.                                           |
| [bio-tumor-fraction-estimation](skills/bio-tumor-fraction-estimation/)                                   | Estimate tumor purity and ploidy from allele frequencies and copy number data.                   |
| [bio-ctdna-mutation-detection](skills/bio-ctdna-mutation-detection/)                                     | Detect circulating tumor DNA mutations from liquid biopsy ultra-deep sequencing.                 |
| [bio-cfdna-preprocessing](skills/bio-cfdna-preprocessing/)                                               | Process cell-free DNA sequencing data: adapter trimming, deduplication, QC.                      |
| [bio-methylation-based-detection](skills/bio-methylation-based-detection/)                               | Detect methylation-based cancer signals from cfDNA methylation data.                             |
| [bio-longitudinal-monitoring](skills/bio-longitudinal-monitoring/)                                       | Track somatic variant evolution and clonal dynamics across serial samples.                       |

---

### Bioinformatics — Sequencing & Read QC

| Skill                                                                                                  | Description                                                                    |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| [bio-fastq-quality](skills/bio-fastq-quality/)                                                         | Assess FASTQ read quality with FastQC/MultiQC; generate per-sample QC reports. |
| [bio-read-qc-adapter-trimming](skills/bio-read-qc-adapter-trimming/)                                   | Trim sequencing adapters with Trimmomatic, Cutadapt, or fastp.                 |
| [bio-read-qc-contamination-screening](skills/bio-read-qc-contamination-screening/)                     | Screen reads for human/microbial contamination using FastQ Screen or Kraken.   |
| [bio-read-qc-fastp-workflow](skills/bio-read-qc-fastp-workflow/)                                       | End-to-end read QC and preprocessing with fastp including UMI handling.        |
| [bio-read-qc-quality-filtering](skills/bio-read-qc-quality-filtering/)                                 | Apply quality-score and length filters to remove low-quality reads.            |
| [bio-read-qc-quality-reports](skills/bio-read-qc-quality-reports/)                                     | Aggregate multi-sample QC reports with MultiQC.                                |
| [bio-read-qc-umi-processing](skills/bio-read-qc-umi-processing/)                                       | Deduplicate PCR duplicates using UMI-tools for accurate quantification.        |
| [bio-paired-end-fastq](skills/bio-paired-end-fastq/)                                                   | Handle paired-end FASTQ files: validation, interleaving, splitting.            |
| [bio-alignment-io](skills/bio-alignment-io/)                                                           | Read/write SAM/BAM/CRAM alignment files with pysam and samtools.               |
| [bio-alignment-msa-parsing](skills/bio-alignment-msa-parsing/)                                         | Parse and analyze multiple sequence alignments (FASTA, ClustalW, Stockholm).   |
| [bio-alignment-msa-statistics](skills/bio-alignment-msa-statistics/)                                   | Compute MSA statistics: conservation, gap content, entropy.                    |
| [bio-alignment-pairwise](skills/bio-alignment-pairwise/)                                               | Pairwise sequence alignment using Smith-Waterman, Needleman-Wunsch, BLAST.     |
| [bio-long-read-sequencing-long-read-alignment](skills/bio-long-read-sequencing-long-read-alignment/)                                               | Align long reads (ONT/PacBio) with minimap2; sort and index BAM files.         |
| [bio-long-read-sequencing-long-read-qc](skills/bio-long-read-sequencing-long-read-qc/)                                                             | Quality control for long-read sequencing: read length, N50, error rate.        |
| [bio-long-read-sequencing-medaka-polishing](skills/bio-long-read-sequencing-medaka-polishing/)                                                     | Consensus polishing and variant calling with Oxford Nanopore Medaka.           |
| [bio-long-read-sequencing-structural-variants](skills/bio-long-read-sequencing-structural-variants/)                           | Call large structural variants from long-read data with Sniffles/PBSV.         |
| [bio-long-read-sequencing-basecalling](skills/bio-long-read-sequencing-basecalling/)                                                             | Base-call raw ONT signals with Dorado/Guppy; convert FAST5 to FASTQ.           |
| [bio-compressed-files](skills/bio-compressed-files/)                                                   | Handle compressed bioinformatics files: bgzip, tabix, zstd, htslib.            |
| [bio-format-conversion](skills/bio-format-conversion/)                                                 | Convert between bioinformatics formats: FASTQ↔FASTA, BAM↔CRAM, BED↔GTF.        |
| [bio-sequence-statistics](skills/bio-sequence-statistics/)                                             | Compute sequence statistics: GC content, length distributions, complexity.     |
| [bio-read-sequences](skills/bio-read-sequences/)                                                       | Read and iterate over biological sequences from FASTA/FASTQ files.             |
| [bio-write-sequences](skills/bio-write-sequences/)                                                     | Write biological sequences to FASTA/FASTQ with metadata preservation.          |
| [bio-filter-sequences](skills/bio-filter-sequences/)                                                   | Filter sequences by length, quality, pattern, or taxonomy label.               |
| [bio-batch-processing](skills/bio-batch-processing/)                                                   | Batch-process large bioinformatics datasets across samples and cohorts.        |
| [bio-read-qc-rnaseq-qc](skills/bio-read-qc-rnaseq-qc/)                                                                 | RNA-seq specific QC: strandedness, rRNA contamination, gene body coverage.     |
| [bio-long-read-sequencing-clair3-variants](skills/bio-long-read-sequencing-clair3-variants/)           | Call variants from long-read sequencing with Clair3 deep-learning model.       |
| [bio-long-read-sequencing-isoseq-analysis](skills/bio-long-read-sequencing-isoseq-analysis/)           | Iso-Seq full-length transcript analysis for isoform discovery.                 |
| [bio-long-read-sequencing-nanopore-methylation](skills/bio-long-read-sequencing-nanopore-methylation/) | Call CpG methylation from Oxford Nanopore sequencing with Modbam2bed.          |
| [bio-splicing-qc](skills/bio-splicing-qc/)                                                             | RNA splicing quality assessment: junction read coverage, novel splice sites.   |
| [bio-splicing-quantification](skills/bio-splicing-quantification/)                                     | Quantify alternative splicing events: PSI/inclusion levels per isoform.        |
| [bio-sashimi-plots](skills/bio-sashimi-plots/)                                                         | Generate sashimi plots for visualizing RNA-seq splicing at specific loci.      |

---

### Bioinformatics — Differential Expression & Transcriptomics

| Skill                                                                                                | Description                                                                       |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| [bio-differential-expression-deseq2-basics](skills/bio-differential-expression-deseq2-basics/)                                                 | DESeq2 differential expression analysis: design matrix, size factors, dispersion. |
| [bio-differential-expression-edger-basics](skills/bio-differential-expression-edger-basics/)                                                   | EdgeR differential expression for count data with empirical Bayes dispersion.     |
| [bio-differential-expression-de-results](skills/bio-differential-expression-de-results/)                                                             | Extract, filter, and annotate DESeq2/EdgeR results tables.                        |
| [bio-differential-expression-de-visualization](skills/bio-differential-expression-de-visualization/)                                                 | Volcano plots, MA plots, and heatmaps for differential expression results.        |
| [bio-differential-expression-batch-correction](skills/bio-differential-expression-batch-correction/) | Remove batch effects with ComBat/limma for multi-cohort DE analysis.              |
| [bio-differential-expression-timeseries-de](skills/bio-differential-expression-timeseries-de/)       | Time-series differential expression with splines and mixed models.                |
| [bio-differential-splicing](skills/bio-differential-splicing/)                                       | Detect differential alternative splicing events with rMATS or MAJIQ.              |
| [bio-isoform-switching](skills/bio-isoform-switching/)                                               | Identify isoform switching events with DRIMSeq and IsoformSwitchAnalyzeR.         |
| [bio-ribo-seq-orf-detection](skills/bio-ribo-seq-orf-detection/)                                     | Detect translated ORFs from ribosome profiling data with RiboTaper/Ribo-TISH.     |
| [bio-ribo-seq-riboseq-preprocessing](skills/bio-ribo-seq-riboseq-preprocessing/)                     | Preprocess ribosome profiling reads: adapter trimming, rRNA removal, alignment.   |
| [bio-ribo-seq-ribosome-periodicity](skills/bio-ribo-seq-ribosome-periodicity/)                       | Assess triplet periodicity and ribosome footprint quality in Ribo-seq data.       |
| [bio-ribo-seq-ribosome-stalling](skills/bio-ribo-seq-ribosome-stalling/)                             | Identify ribosome stalling sites and pausing from Ribo-seq profiles.              |
| [bio-ribo-seq-translation-efficiency](skills/bio-ribo-seq-translation-efficiency/)                   | Compute translation efficiency ratios from matched RNA-seq and Ribo-seq.          |

---

### Bioinformatics — Pathway & Network Analysis

| Skill                                                                                | Description                                                                    |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| [bio-pathway-go-enrichment](skills/bio-pathway-go-enrichment/)                       | Gene Ontology enrichment analysis with clusterProfiler or g:Profiler.          |
| [bio-pathway-gsea](skills/bio-pathway-gsea/)                                         | Gene Set Enrichment Analysis (GSEA) with pre-ranked or count-based statistics. |
| [bio-pathway-kegg-pathways](skills/bio-pathway-kegg-pathways/)                       | KEGG pathway enrichment and visualization for metabolic/signaling pathways.    |
| [bio-pathway-reactome](skills/bio-pathway-reactome/)                                 | Reactome pathway analysis with hierarchical enrichment and visualization.      |
| [bio-pathway-wikipathways](skills/bio-pathway-wikipathways/)                         | WikiPathways enrichment and network visualization.                             |
| [bio-pathway-enrichment-visualization](skills/bio-pathway-enrichment-visualization/) | Dot plots, enrichment maps, and network visualizations for pathway results.    |

---

### Bioinformatics — Single-Cell & Spatial Omics

| Skill                                                                                                          | Description                                                                      |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [bio-single-cell-batch-integration](skills/bio-single-cell-batch-integration/)                                 | Integrate scRNA-seq datasets across batches with Harmony, BBKNN, scVI.           |
| [bio-single-cell-cell-annotation](skills/bio-single-cell-cell-annotation/)                                     | Annotate single-cell clusters using marker genes and reference atlases.          |
| [bio-single-cell-cell-communication](skills/bio-single-cell-cell-communication/)                               | Infer ligand-receptor cell-cell communication with CellChat or NicheNet.         |
| [bio-single-cell-clustering](skills/bio-single-cell-clustering/)                                               | Cluster single cells with Leiden/Louvain algorithms in Scanpy/Seurat.            |
| [bio-single-cell-data-io](skills/bio-single-cell-data-io/)                                                     | Read/write AnnData, Seurat, and 10x Genomics h5ad/h5 formats.                    |
| [bio-single-cell-doublet-detection](skills/bio-single-cell-doublet-detection/)                                 | Remove doublets from scRNA-seq with Scrublet or DoubletFinder.                   |
| [bio-single-cell-lineage-tracing](skills/bio-single-cell-lineage-tracing/)                                     | Reconstruct cell lineage trees from scRNA-seq with clonal barcodes.              |
| [bio-single-cell-markers-annotation](skills/bio-single-cell-markers-annotation/)                               | Identify cluster marker genes and auto-annotate cell types.                      |
| [bio-single-cell-metabolite-communication](skills/bio-single-cell-metabolite-communication/)                   | Infer metabolite-mediated intercellular communication from scRNA-seq.            |
| [bio-single-cell-multimodal-integration](skills/bio-single-cell-multimodal-integration/)                       | Integrate scRNA-seq with ATAC, CITE-seq, or spatial using WNN/MultiVI.           |
| [bio-single-cell-perturb-seq](skills/bio-single-cell-perturb-seq/)                                             | Analyze genetic perturbation screens from Perturb-seq / CROP-seq data.           |
| [bio-single-cell-preprocessing](skills/bio-single-cell-preprocessing/)                                         | Single-cell preprocessing: count filtering, normalization, HVG selection.        |
| [bio-single-cell-scatac-analysis](skills/bio-single-cell-scatac-analysis/)                                     | scATAC-seq peak calling, TF motif enrichment, and chromatin accessibility.       |
| [bio-single-cell-splicing](skills/bio-single-cell-splicing/)                                                   | RNA velocity and splicing dynamics with scVelo or Alevin.                        |
| [bio-single-cell-trajectory-inference](skills/bio-single-cell-trajectory-inference/)                           | Infer pseudotime trajectories with Monocle3, PAGA, or Slingshot.                 |
| [bio-spatial-transcriptomics-image-analysis](skills/bio-spatial-transcriptomics-image-analysis/)               | Analyze histology images co-registered with spatial transcriptomics data.        |
| [bio-spatial-transcriptomics-spatial-communication](skills/bio-spatial-transcriptomics-spatial-communication/) | Ligand-receptor communication analysis with spatial context (COMMOT, SpatialDE). |
| [bio-spatial-transcriptomics-spatial-data-io](skills/bio-spatial-transcriptomics-spatial-data-io/)             | Load and process Visium, Slide-seq, MERFISH, and STARmap datasets.               |
| [bio-spatial-transcriptomics-spatial-deconvolution](skills/bio-spatial-transcriptomics-spatial-deconvolution/) | Deconvolve cell type proportions in spatial spots with RCTD, SPOTlight.          |
| [bio-spatial-transcriptomics-spatial-domains](skills/bio-spatial-transcriptomics-spatial-domains/)             | Identify spatially variable genes and tissue domains with SpatialDE/BANKSY.      |
| [bio-spatial-transcriptomics-spatial-multiomics](skills/bio-spatial-transcriptomics-spatial-multiomics/)       | Integrate spatial transcriptomics with proteomics, metabolomics, or imaging.     |
| [bio-spatial-transcriptomics-spatial-neighbors](skills/bio-spatial-transcriptomics-spatial-neighbors/)         | Build spatial neighbor graphs and perform neighborhood enrichment analysis.      |
| [bio-spatial-transcriptomics-spatial-preprocessing](skills/bio-spatial-transcriptomics-spatial-preprocessing/) | Preprocess spatial transcriptomics: QC, normalization, spot filtering.           |
| [bio-spatial-transcriptomics-spatial-proteomics](skills/bio-spatial-transcriptomics-spatial-proteomics/)       | Analyze spatial proteomics data from CODEX, IMC, or MIBI platforms.              |
| [bio-spatial-transcriptomics-spatial-statistics](skills/bio-spatial-transcriptomics-spatial-statistics/)       | Spatial statistics: Moran's I, spatial autocorrelation, co-localization.         |
| [bio-spatial-transcriptomics-spatial-visualization](skills/bio-spatial-transcriptomics-spatial-visualization/) | Visualize spatial gene expression maps and tissue section overlays.              |

---

### Bioinformatics — Epigenomics & Chromatin

| Skill                                                                                      | Description                                                                   |
| ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| [bio-atac-seq-atac-peak-calling](skills/bio-atac-seq-atac-peak-calling/)                   | Call ATAC-seq chromatin accessibility peaks with MACS2/MACS3.                 |
| [bio-atac-seq-atac-qc](skills/bio-atac-seq-atac-qc/)                                       | ATAC-seq quality control: TSS enrichment, fragment size, FRiP score.          |
| [bio-atac-seq-differential-accessibility](skills/bio-atac-seq-differential-accessibility/) | Differential chromatin accessibility between conditions with DESeq2/DiffBind. |
| [bio-atac-seq-footprinting](skills/bio-atac-seq-footprinting/)                             | Transcription factor footprinting from ATAC-seq with TOBIAS or HINT-ATAC.     |
| [bio-atac-seq-motif-deviation](skills/bio-atac-seq-motif-deviation/)                       | TF motif deviation scoring with chromVAR for single-cell ATAC data.           |
| [bio-atac-seq-nucleosome-positioning](skills/bio-atac-seq-nucleosome-positioning/)         | Infer nucleosome positioning from ATAC-seq fragment length distributions.     |
| [bio-chipseq-differential-binding](skills/bio-chipseq-differential-binding/)               | Differential ChIP-seq binding analysis with DiffBind.                         |
| [bio-chipseq-motif-analysis](skills/bio-chipseq-motif-analysis/)                           | De novo and known motif discovery from ChIP-seq peaks with HOMER/MEME.        |
| [bio-chipseq-peak-annotation](skills/bio-chipseq-peak-annotation/)                         | Annotate ChIP-seq peaks with genomic features and nearest genes.              |
| [bio-chipseq-peak-calling](skills/bio-chipseq-peak-calling/)                               | Call ChIP-seq peaks with MACS2 for TF binding and histone marks.              |
| [bio-chipseq-qc](skills/bio-chipseq-qc/)                                                   | ChIP-seq quality metrics: FRiP, SCC, phantompeakqualtools.                    |
| [bio-chipseq-super-enhancers](skills/bio-chipseq-super-enhancers/)                         | Identify super enhancers from H3K27ac ChIP-seq with ROSE.                     |
| [bio-chipseq-visualization](skills/bio-chipseq-visualization/)                             | Heatmaps and aggregate profiles at peak regions with deepTools.               |
| [bio-hi-c-analysis-compartment-analysis](skills/bio-hi-c-analysis-compartment-analysis/)   | Call A/B compartments from Hi-C contact matrices.                             |
| [bio-hi-c-analysis-contact-pairs](skills/bio-hi-c-analysis-contact-pairs/)                 | Process Hi-C contact pairs: filtering, deduplication, binning.                |
| [bio-hi-c-analysis-hic-data-io](skills/bio-hi-c-analysis-hic-data-io/)                     | Read and write Hi-C data formats: .hic, cool, mcool with cooler/hicstuff.     |
| [bio-hi-c-analysis-hic-differential](skills/bio-hi-c-analysis-hic-differential/)           | Differential Hi-C interaction analysis between conditions.                    |
| [bio-hi-c-analysis-hic-visualization](skills/bio-hi-c-analysis-hic-visualization/)         | Visualize Hi-C contact maps, TADs, and loops with pyGenomeTracks.             |
| [bio-hi-c-analysis-loop-calling](skills/bio-hi-c-analysis-loop-calling/)                   | Detect chromatin loops from Hi-C data with Mustache or HICCUPS.               |
| [bio-hi-c-analysis-matrix-operations](skills/bio-hi-c-analysis-matrix-operations/)         | Normalize Hi-C matrices: ICE, KR, VC; compute observed/expected.              |
| [bio-hi-c-analysis-tad-detection](skills/bio-hi-c-analysis-tad-detection/)                 | Identify topologically associating domains (TADs) from Hi-C data.             |
| [bio-methylation-bismark-alignment](skills/bio-methylation-bismark-alignment/)             | Align bisulfite sequencing reads and extract CpG methylation with Bismark.    |
| [bio-methylation-calling](skills/bio-methylation-calling/)                                 | Call CpG methylation from WGBS/RRBS alignments.                               |
| [bio-methylation-dmr-detection](skills/bio-methylation-dmr-detection/)                     | Identify differentially methylated regions (DMRs) with DSS or MethylKit.      |
| [bio-methylation-methylkit](skills/bio-methylation-methylkit/)                             | Methylation analysis with MethylKit: CpG tiles, DMR calling, annotation.      |

---

### Bioinformatics — Metagenomics & Microbiome

| Skill                                                                                  | Description                                                                     |
| -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| [bio-metagenomics-abundance](skills/bio-metagenomics-abundance/)                       | Estimate microbial taxon abundances from shotgun metagenomics.                  |
| [bio-metagenomics-amr-detection](skills/bio-metagenomics-amr-detection/)               | Detect antimicrobial resistance genes with AMRFinder or RGI/CARD.               |
| [bio-metagenomics-functional-profiling](skills/bio-metagenomics-functional-profiling/) | Functional profiling of metagenomes with HUMAnN3 for pathway/gene families.     |
| [bio-metagenomics-kraken](skills/bio-metagenomics-kraken/)                             | Taxonomic classification of metagenomic reads with Kraken2/Bracken.             |
| [bio-metagenomics-metaphlan](skills/bio-metagenomics-metaphlan/)                       | Clade-specific marker-based profiling of microbial communities with MetaPhlAn4. |
| [bio-metagenomics-strain-tracking](skills/bio-metagenomics-strain-tracking/)           | Track microbial strains across samples with StrainPhlan or inStrain.            |
| [bio-metagenomics-visualization](skills/bio-metagenomics-visualization/)               | Visualize microbiome composition with Krona charts and stacked bar plots.       |
| [bio-microbiome-amplicon-processing](skills/bio-microbiome-amplicon-processing/)       | Process 16S/ITS amplicon sequencing with QIIME2 or DADA2.                       |
| [bio-microbiome-differential-abundance](skills/bio-microbiome-differential-abundance/) | Test differential microbial abundance with ANCOM-BC, MaAsLin2, or ALDEx2.       |
| [bio-microbiome-diversity-analysis](skills/bio-microbiome-diversity-analysis/)         | Alpha/beta diversity analysis: Shannon, PD, UniFrac, PCoA.                      |
| [bio-microbiome-functional-prediction](skills/bio-microbiome-functional-prediction/)   | Predict functional capacity from 16S data with PICRUSt2 or Tax4Fun.             |
| [bio-microbiome-qiime2-workflow](skills/bio-microbiome-qiime2-workflow/)               | End-to-end QIIME2 workflow: denoising, diversity, differential abundance.       |
| [bio-microbiome-taxonomy-assignment](skills/bio-microbiome-taxonomy-assignment/)       | Assign taxonomy to ASVs/OTUs using SILVA, GTDB, or Greengenes2.                 |

---

### Bioinformatics — Immunoinformatics & Flow Cytometry

| Skill                                                                                                          | Description                                                                          |
| -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [bio-immunoinformatics-epitope-prediction](skills/bio-immunoinformatics-epitope-prediction/)                   | Predict MHC-I/II epitopes from protein sequences with NetMHCpan/MHCflurry.           |
| [bio-immunoinformatics-immunogenicity-scoring](skills/bio-immunoinformatics-immunogenicity-scoring/)           | Score peptide immunogenicity for vaccine and neoantigen prioritization.              |
| [bio-immunoinformatics-mhc-binding-prediction](skills/bio-immunoinformatics-mhc-binding-prediction/)           | Predict peptide-MHC binding affinities for multiple alleles.                         |
| [bio-immunoinformatics-neoantigen-prediction](skills/bio-immunoinformatics-neoantigen-prediction/)             | Predict neoantigens from somatic mutations for personalized cancer vaccines.         |
| [bio-immunoinformatics-tcr-epitope-binding](skills/bio-immunoinformatics-tcr-epitope-binding/)                 | Predict TCR-epitope binding with ERGO, pMTnet, or NetTCR.                            |
| [bio-tcr-bcr-analysis-immcantation-analysis](skills/bio-tcr-bcr-analysis-immcantation-analysis/)               | Analyze B/T cell receptor repertoires with the Immcantation suite.                   |
| [bio-tcr-bcr-analysis-mixcr-analysis](skills/bio-tcr-bcr-analysis-mixcr-analysis/)                             | MiXCR V(D)J alignment and clonotype assembly for immune repertoires.                 |
| [bio-tcr-bcr-analysis-repertoire-visualization](skills/bio-tcr-bcr-analysis-repertoire-visualization/)         | Visualize repertoire diversity, clonal expansion, and V-gene usage.                  |
| [bio-tcr-bcr-analysis-scirpy-analysis](skills/bio-tcr-bcr-analysis-scirpy-analysis/)                           | Single-cell TCR/BCR analysis integrated with scRNA-seq using Scirpy.                 |
| [bio-tcr-bcr-analysis-vdjtools-analysis](skills/bio-tcr-bcr-analysis-vdjtools-analysis/)                       | Immune repertoire statistics and overlap analysis with VDJtools.                     |
| [bio-flow-cytometry-bead-normalization](skills/bio-flow-cytometry-bead-normalization/)                         | Normalize flow cytometry data using calibration beads.                               |
| [bio-flow-cytometry-clustering-phenotyping](skills/bio-flow-cytometry-clustering-phenotyping/)                 | Cluster and phenotype cell populations with FlowSOM, PhenoGraph, or UMAP.            |
| [bio-flow-cytometry-compensation-transformation](skills/bio-flow-cytometry-compensation-transformation/)       | Apply compensation matrices and biexponential/arcsinh transformations.               |
| [bio-flow-cytometry-cytometry-qc](skills/bio-flow-cytometry-cytometry-qc/)                                     | Quality control for flow/mass cytometry: signal drift, spillover, outlier detection. |
| [bio-flow-cytometry-differential-analysis](skills/bio-flow-cytometry-differential-analysis/)                   | Statistical comparison of cell populations between conditions.                       |
| [bio-flow-cytometry-doublet-detection](skills/bio-flow-cytometry-doublet-detection/)                           | Detect and remove doublets from flow cytometry data.                                 |
| [bio-flow-cytometry-fcs-handling](skills/bio-flow-cytometry-fcs-handling/)                                     | Read, write, and manipulate FCS files with FlowCore/FlowKit.                         |
| [bio-flow-cytometry-gating-analysis](skills/bio-flow-cytometry-gating-analysis/)                               | Manual and algorithmic gating strategies for cell population identification.         |
| [bio-imaging-mass-cytometry-cell-segmentation](skills/bio-imaging-mass-cytometry-cell-segmentation/)           | Segment cells in IMC images with Mesmer or CellProfiler.                             |
| [bio-imaging-mass-cytometry-data-preprocessing](skills/bio-imaging-mass-cytometry-data-preprocessing/)         | Preprocess imaging mass cytometry data: hot pixel removal, normalization.            |
| [bio-imaging-mass-cytometry-interactive-annotation](skills/bio-imaging-mass-cytometry-interactive-annotation/) | Interactively annotate cell types in IMC spatial datasets.                           |
| [bio-imaging-mass-cytometry-phenotyping](skills/bio-imaging-mass-cytometry-phenotyping/)                       | Phenotype immune and tumor cells from multi-marker IMC panels.                       |
| [bio-imaging-mass-cytometry-quality-metrics](skills/bio-imaging-mass-cytometry-quality-metrics/)               | Quality metrics for IMC acquisitions: signal-to-noise, tissue coverage.              |
| [bio-imaging-mass-cytometry-spatial-analysis](skills/bio-imaging-mass-cytometry-spatial-analysis/)             | Spatial cell neighborhood analysis from imaging mass cytometry data.                 |

---

### Bioinformatics — Multi-Omics Integration

| Skill                                                                            | Description                                                                           |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [bio-multi-omics-data-harmonization](skills/bio-multi-omics-data-harmonization/) | Harmonize multi-omics datasets: sample matching, batch correction, feature alignment. |
| [bio-multi-omics-mixomics-analysis](skills/bio-multi-omics-mixomics-analysis/)   | Multi-omics factor analysis with mixOmics (DIABLO, MOFA, sPLS-DA).                    |
| [bio-multi-omics-mofa-integration](skills/bio-multi-omics-mofa-integration/)     | Multi-Omics Factor Analysis (MOFA+) for latent factor discovery across modalities.    |
| [bio-multi-omics-similarity-network](skills/bio-multi-omics-similarity-network/) | Similarity Network Fusion (SNF) for patient stratification from multi-omics.          |

---

### Bioinformatics — Proteomics & Metabolomics

| Skill                                                                                    | Description                                                                      |
| ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [bio-proteomics-data-import](skills/bio-proteomics-data-import/)                         | Import DDA/DIA proteomics data from MaxQuant, Proteome Discoverer, FragPipe.     |
| [bio-proteomics-dia-analysis](skills/bio-proteomics-dia-analysis/)                       | DIA proteomics analysis with DIA-NN or Spectronaut.                              |
| [bio-proteomics-differential-abundance](skills/bio-proteomics-differential-abundance/)   | Differential protein abundance with limma, MSstats, or DEqMS.                    |
| [bio-proteomics-peptide-identification](skills/bio-proteomics-peptide-identification/)   | Peptide spectrum matching and database search result parsing.                    |
| [bio-proteomics-protein-inference](skills/bio-proteomics-protein-inference/)             | Protein grouping, parsimony, and FDR control for proteomics experiments.         |
| [bio-proteomics-proteomics-qc](skills/bio-proteomics-proteomics-qc/)                     | Proteomics QC: peptide counts, coverage, missing values, CV.                     |
| [bio-proteomics-ptm-analysis](skills/bio-proteomics-ptm-analysis/)                       | Post-translational modification analysis: phospho, ubiquitin, glycan enrichment. |
| [bio-proteomics-quantification](skills/bio-proteomics-quantification/)                   | Label-free, TMT/iTRAQ, and SILAC quantification workflows.                       |
| [bio-proteomics-spectral-libraries](skills/bio-proteomics-spectral-libraries/)           | Build and use spectral libraries for DIA data analysis.                          |
| [bio-metabolomics-lipidomics](skills/bio-metabolomics-lipidomics/)                       | Lipidomics data analysis: lipid class annotation, fatty acid composition.        |
| [bio-metabolomics-metabolite-annotation](skills/bio-metabolomics-metabolite-annotation/) | Annotate mass spec features with HMDB, MZmine, SIRIUS, or MetFrag.               |
| [bio-metabolomics-msdial-preprocessing](skills/bio-metabolomics-msdial-preprocessing/)   | MS-DIAL-based LC-MS/GC-MS data preprocessing and peak detection.                 |
| [bio-metabolomics-normalization-qc](skills/bio-metabolomics-normalization-qc/)           | Metabolomics normalization: PQN, LOESS, median, batch correction.                |
| [bio-metabolomics-pathway-mapping](skills/bio-metabolomics-pathway-mapping/)             | Map identified metabolites to KEGG, MetaCyc, or Reactome pathways.               |
| [bio-metabolomics-statistical-analysis](skills/bio-metabolomics-statistical-analysis/)   | Univariate/multivariate stats for metabolomics: PCA, PLS-DA, ANOVA.              |
| [bio-metabolomics-targeted-analysis](skills/bio-metabolomics-targeted-analysis/)         | Targeted metabolomics with MRM/SRM: calibration curves, quantification.          |
| [bio-metabolomics-xcms-preprocessing](skills/bio-metabolomics-xcms-preprocessing/)       | XCMS-based LC-MS peak detection, alignment, and grouping.                        |

---

### Bioinformatics — Structural Biology & Cheminformatics

| Skill                                                                                                            | Description                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| [bio-structural-biology-alphafold-predictions](skills/bio-structural-biology-alphafold-predictions/)             | Use AlphaFold2/3 predictions: model quality assessment, confidence scores.           |
| [bio-structural-biology-modern-structure-prediction](skills/bio-structural-biology-modern-structure-prediction/) | Modern structure prediction with ESMFold, RoseTTAFold, and OpenFold.                 |
| [bio-structural-biology-geometric-analysis](skills/bio-structural-biology-geometric-analysis/)                                                 | Geometric analysis of protein structures: distances, angles, contacts, RMSD.         |
| [bio-structural-biology-structure-io](skills/bio-structural-biology-structure-io/)                                                             | Read and write PDB/mmCIF structure files with BioPython or Gemmi.                    |
| [bio-structural-biology-structure-modification](skills/bio-structural-biology-structure-modification/)                                         | Modify protein structures: add hydrogens, mutate residues, energy minimize.          |
| [bio-structural-biology-structure-navigation](skills/bio-structural-biology-structure-navigation/)                                             | Navigate and inspect PDB structures: chain, residue, atom selection.                 |
| [bio-molecular-descriptors](skills/bio-molecular-descriptors/)                                                   | Calculate molecular descriptors (RDKit): MW, LogP, TPSA, fingerprints.               |
| [bio-molecular-io](skills/bio-molecular-io/)                                                                     | Read/write chemical structure formats: SDF, SMILES, MOL2, PDB with RDKit.            |
| [bio-reaction-enumeration](skills/bio-reaction-enumeration/)                                                     | Enumerate reactions and products from SMARTS reaction templates.                     |
| [bio-similarity-searching](skills/bio-similarity-searching/)                                                     | Molecular similarity search: Tanimoto, fingerprint-based, scaffold hopping.          |
| [bio-substructure-search](skills/bio-substructure-search/)                                                       | Substructure searching in chemical databases using SMARTS patterns.                  |
| [bio-virtual-screening](skills/bio-virtual-screening/)                                                           | Virtual screening workflows: docking, scoring, pose filtering with AutoDock/Vina.    |
| [bio-admet-prediction](skills/bio-admet-prediction/)                                                             | Predict ADMET properties: absorption, distribution, metabolism, excretion, toxicity. |

---

### Bioinformatics — Epidemiological & Causal Genomics

| Skill                                                                                                              | Description                                                                     |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| [bio-epidemiological-genomics-amr-surveillance](skills/bio-epidemiological-genomics-amr-surveillance/)             | Antimicrobial resistance surveillance from genomic epidemiology data.           |
| [bio-epidemiological-genomics-pathogen-typing](skills/bio-epidemiological-genomics-pathogen-typing/)               | Pathogen molecular typing: MLST, wgMLST, cgMLST for outbreak analysis.          |
| [bio-epidemiological-genomics-phylodynamics](skills/bio-epidemiological-genomics-phylodynamics/)                   | Phylodynamics: molecular clock, population dynamics, BEAST2/TreeTime.           |
| [bio-epidemiological-genomics-transmission-inference](skills/bio-epidemiological-genomics-transmission-inference/) | Infer transmission networks from pathogen genomics with TransPhylo/outbreaker2. |
| [bio-epidemiological-genomics-variant-surveillance](skills/bio-epidemiological-genomics-variant-surveillance/)     | Track pathogen variant emergence and spread from genomic surveillance.          |
| [bio-causal-genomics-colocalization-analysis](skills/bio-causal-genomics-colocalization-analysis/)                 | Colocalization analysis of GWAS and eQTL signals with coloc or eCAVIAR.         |
| [bio-causal-genomics-fine-mapping](skills/bio-causal-genomics-fine-mapping/)                                       | Fine-map causal variants at GWAS loci with SuSiE or FINEMAP.                    |
| [bio-causal-genomics-mediation-analysis](skills/bio-causal-genomics-mediation-analysis/)                           | Causal mediation analysis for gene expression intermediaries.                   |
| [bio-causal-genomics-mendelian-randomization](skills/bio-causal-genomics-mendelian-randomization/)                 | Two-sample Mendelian randomization with MR-Base/TwoSampleMR.                    |
| [bio-causal-genomics-pleiotropy-detection](skills/bio-causal-genomics-pleiotropy-detection/)                       | Detect horizontal pleiotropy and heterogeneity in MR analyses.                  |
| [bio-genome-engineering-base-editing-design](skills/bio-genome-engineering-base-editing-design/)                   | Design base editors (CBE/ABE) for precise single-base correction.               |
| [bio-genome-engineering-grna-design](skills/bio-genome-engineering-grna-design/)                                   | Design and score CRISPR guide RNAs with Cas-OFFinder and CRISPOR.               |
| [bio-genome-engineering-hdr-template-design](skills/bio-genome-engineering-hdr-template-design/)                   | Design HDR templates for precise knock-in via homology-directed repair.         |
| [bio-genome-engineering-off-target-prediction](skills/bio-genome-engineering-off-target-prediction/)               | Predict CRISPR off-target sites genome-wide for safety assessment.              |
| [bio-genome-engineering-prime-editing-design](skills/bio-genome-engineering-prime-editing-design/)                 | Design pegRNAs and nickase gRNAs for prime editing experiments.                 |
| [bio-crispr-screens-base-editing-analysis](skills/bio-crispr-screens-base-editing-analysis/)                       | Analyze base editing screens: guide efficiency, editing outcomes.               |
| [bio-crispr-screens-batch-correction](skills/bio-crispr-screens-batch-correction/)                                 | Correct batch effects in CRISPR screen data across replicates.                  |
| [bio-crispr-screens-crispresso-editing](skills/bio-crispr-screens-crispresso-editing/)                             | Quantify editing outcomes with CRISPResso2 from amplicon sequencing.            |
| [bio-crispr-screens-hit-calling](skills/bio-crispr-screens-hit-calling/)                                           | Call hits from CRISPR screens using MAGeCK, BAGEL2, or casTLE.                  |
| [bio-crispr-screens-jacks-analysis](skills/bio-crispr-screens-jacks-analysis/)                                     | CRISPR screen analysis with JACKS hierarchical Bayesian model.                  |
| [bio-crispr-screens-library-design](skills/bio-crispr-screens-library-design/)                                     | Design CRISPR screen libraries: guide selection, controls, coverage.            |
| [bio-crispr-screens-mageck-analysis](skills/bio-crispr-screens-mageck-analysis/)                                   | MAGeCK MLE/RRA analysis for CRISPR pooled screens.                              |
| [bio-crispr-screens-screen-qc](skills/bio-crispr-screens-screen-qc/)                                               | Quality control for CRISPR screens: Gini index, read distribution.              |

---

### Health & Wellness Analytics

| Skill                                                                | Description                                                                                                                                                  |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [nutrition-analyzer](skills/nutrition-analyzer/)                     | Comprehensive nutrition analysis: macro/micronutrient tracking, dietary assessment, meal planning, food data lookup, and nutritional recommendations.        |
| [mental-health-analyzer](skills/mental-health-analyzer/)             | Mental health data analysis: mood tracking, symptom patterns, PHQ/GAD scoring, behavioral insights, and wellness recommendations.                            |
| [sleep-analyzer](skills/sleep-analyzer/)                             | Sleep quality analysis: sleep stages, duration, efficiency metrics, circadian rhythm assessment, and sleep hygiene recommendations.                          |
| [rehabilitation-analyzer](skills/rehabilitation-analyzer/)           | Rehabilitation progress tracking: functional assessments, exercise programs, recovery milestones, and outcome measurement for physical/occupational therapy. |
| [fitness-analyzer](skills/fitness-analyzer/)                         | Fitness performance analysis: exercise tracking, strength/cardio metrics, training load, VO2max estimation, and periodization planning.                      |
| [health-trend-analyzer](skills/health-trend-analyzer/)               | Longitudinal health trend analysis: vital sign tracking, biomarker trends, risk factor monitoring, and predictive health insights.                           |
| [weightloss-analyzer](skills/weightloss-analyzer/)                   | Weight management analytics: caloric balance, body composition tracking, progress monitoring, and evidence-based weight loss strategies.                     |
| [goal-analyzer](skills/goal-analyzer/)                               | Health goal tracking and analysis: SMART goal setting, progress metrics, habit formation, and motivational insights for wellness objectives.                 |
| [occupational-health-analyzer](skills/occupational-health-analyzer/) | Occupational health assessment: workplace ergonomics, exposure risk, work-related illness surveillance, and return-to-work planning.                         |
| [travel-health-analyzer](skills/travel-health-analyzer/)             | Travel medicine: destination health risks, vaccination requirements, malaria prophylaxis, altitude sickness, and traveler health preparation.                |
| [family-health-analyzer](skills/family-health-analyzer/)             | Family health management: pediatric milestones, family medical history, preventive screening schedules, and multigenerational health tracking.               |
| [tcm-constitution-analyzer](skills/tcm-constitution-analyzer/)       | Traditional Chinese Medicine constitution analysis: TCM body type assessment, pattern differentiation, herbal recommendations, and lifestyle guidance.       |
| [emergency-card](skills/emergency-card/)                             | Generate emergency medical information cards with critical health data, medications, allergies, and emergency contacts for patient safety.                   |
| [ai-analyzer](skills/ai-analyzer/)                                   | AI-powered comprehensive health data interpretation combining multiple biomarkers and health metrics for holistic wellness assessment.                       |
| [oral-health-analyzer](skills/oral-health-analyzer/)                 | Oral health assessment: dental symptom analysis, periodontal risk, oral cancer screening awareness, and preventive dental care guidance.                     |
| [skin-health-analyzer](skills/skin-health-analyzer/)                 | Dermatological health analysis: skin condition tracking, lesion documentation, UV exposure assessment, and skincare regimen optimization.                    |
| [sexual-health-analyzer](skills/sexual-health-analyzer/)             | Sexual health assessment: STI risk evaluation, reproductive health tracking, contraception guidance, and sexual wellness education.                          |
| [food-database-query](skills/food-database-query/)                   | Query comprehensive food databases for nutritional content, ingredient lists, allergen information, and dietary compatibility.                               |
| [wellally-tech](skills/wellally-tech/)                               | Technical framework for WellAlly health analytics platform: integration patterns, data pipelines, and health AI infrastructure.                              |

---

### Analyst Personas

| Skill                                                    | Description                                                                                                                                                       |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [biologist-analyst](skills/biologist-analyst/)           | Expert biologist analyst persona for interpreting biological experiments, sequencing data, cell biology assays, and molecular biology research.                   |
| [chemist-analyst](skills/chemist-analyst/)               | Expert chemist analyst persona for interpreting chemical data, synthesis routes, spectroscopic results, reaction mechanisms, and laboratory analyses.             |
| [epidemiologist-analyst](skills/epidemiologist-analyst/) | Expert epidemiologist analyst persona for study design, cohort analysis, risk factor assessment, public health surveillance, and causal inference.                |
| [psychologist-analyst](skills/psychologist-analyst/)     | Expert psychologist analyst persona for behavioral data analysis, psychological assessment interpretation, clinical case formulation, and mental health research. |

---

### Mental Health & Crisis Intervention

| Skill                                                                        | Description                                                                                                                                                                                                       |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [crisis-detection-intervention-ai](skills/crisis-detection-intervention-ai/) | Detect crisis signals using NLP and mental health sentiment analysis. Implements suicide ideation detection, automated escalation, and crisis resource integration for mental health apps and recovery platforms. |
| [crisis-response-protocol](skills/crisis-response-protocol/)                 | Handle mental health crisis situations safely: crisis detection, safety protocols, emergency escalation, suicide prevention, and hotline integration for AI coaching applications.                                |
| [hipaa-compliance](skills/hipaa-compliance/)                                 | Ensure HIPAA compliance when handling PHI. Audit logging, data access controls, security event tracking, and compliance verification for health data applications.                                                |
| [clinical-diagnostic-reasoning](skills/clinical-diagnostic-reasoning/)       | Identify and counteract cognitive biases in medical decision-making through systematic error analysis, differential diagnosis frameworks, and clinical judgment improvement.                                      |
| [speech-pathology-ai](skills/speech-pathology-ai/)                           | AI-powered speech-language pathology: phoneme analysis, articulation visualization, voice disorder assessment, fluency intervention, AAC, and stuttering treatment support.                                       |
| [hrv-alexithymia-expert](skills/hrv-alexithymia-expert/)                     | Heart rate variability biometrics and emotional awareness training. HRV analysis, interoception training, biofeedback, vagal tone assessment, and autonomic nervous system evaluation.                            |
| [adhd-daily-planner](skills/adhd-daily-planner/)                             | ADHD-optimized daily planning: time-blind friendly scheduling, executive function support, dopamine-aware task design, and neurodivergent-friendly productivity systems.                                          |
| [grief-companion](skills/grief-companion/)                                   | Compassionate bereavement support, memorial creation, grief education, and healing journey guidance through the non-linear path of loss.                                                                          |
| [jungian-psychologist](skills/jungian-psychologist/)                         | Jungian analytical psychology: shadow work, archetypal analysis, dream interpretation, active imagination, addiction/recovery through depth psychology lens, and individuation process.                           |
| [modern-drug-rehab-computer](skills/modern-drug-rehab-computer/)             | Comprehensive addiction recovery knowledge system: evidence-based treatment (CBT, DBT, MI, EMDR, MAT), recovery resources, crisis intervention, and family systems for rehab environments.                        |
| [recovery-community-moderator](skills/recovery-community-moderator/)         | Trauma-informed AI moderation for addiction recovery communities: harm reduction, 12-step traditions, conflict detection, and crisis post identification.                                                         |

---

### Cancer Genomics Databases

| Skill                                                | Description                                                                                                                                                                                                                    |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [cbioportal-database](skills/cbioportal-database/)   | Query cBioPortal for cancer genomics: somatic mutations, copy number, gene expression, and survival data across hundreds of cancer studies. Cancer target validation, oncogene analysis, and patient-level genomic profiling.  |
| [depmap](skills/depmap/)                             | Query the Cancer Dependency Map (DepMap) for cancer cell line gene dependency scores (CRISPR Chronos), drug sensitivity, and gene effect profiles. Identify cancer-specific vulnerabilities and synthetic lethal interactions. |
| [imaging-data-commons](skills/imaging-data-commons/) | Query and download public cancer imaging data from NCI Imaging Data Commons. Access radiology (CT, MR, PET) and pathology datasets for AI training or research. No authentication required.                                    |

---

### Genomic & Molecular Databases

| Skill                                            | Description                                                                                                                                                                               |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [bindingdb-database](skills/bindingdb-database/) | Query BindingDB for measured drug-target binding affinities (Ki, Kd, IC50, EC50). Drug discovery, lead optimization, polypharmacology, and SAR studies.                                   |
| [gnomad-database](skills/gnomad-database/)       | Query gnomAD for population allele frequencies, variant constraint scores (pLI, LOEUF), and loss-of-function intolerance. Variant pathogenicity interpretation and rare disease genetics. |
| [gtex-database](skills/gtex-database/)           | Query GTEx for tissue-specific gene expression, eQTLs, and sQTLs. Link GWAS variants to gene regulation and interpret non-coding variant effects.                                         |
| [interpro-database](skills/interpro-database/)   | Query InterPro for protein family, domain, and functional site annotations. Integrates Pfam, PANTHER, PRINTS, SMART, and 11+ databases for protein function prediction.                   |
| [jaspar-database](skills/jaspar-database/)       | Query JASPAR for transcription factor binding site profiles (PWMs/PFMs). Regulatory genomics, motif analysis, and GWAS regulatory variant interpretation.                                 |
| [monarch-database](skills/monarch-database/)     | Query the Monarch Initiative knowledge graph for disease-gene-phenotype associations. Integrates OMIM, ORPHANET, HPO, ClinVar for rare disease gene discovery.                            |
| [tiledbvcf](skills/tiledbvcf/)                   | Scalable VCF/BCF ingestion, storage, and parallel queries using TileDB for population genomics at scale.                                                                                  |

---

### Structural Biology & Drug Discovery

| Skill                                            | Description                                                                                                                                                                               |
| ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [molecular-dynamics](skills/molecular-dynamics/) | Run and analyze molecular dynamics simulations with OpenMM and MDAnalysis. Protein/small molecule systems, force fields, energy minimization, RMSD/RMSF analysis, free energy surfaces.   |
| [glycoengineering](skills/glycoengineering/)     | Analyze and engineer protein glycosylation. Predict N/O-glycosylation sites, access glycoengineering tools (NetOGlyc, GlycoShield). Therapeutic antibody optimization and vaccine design. |
| [adaptyv](skills/adaptyv/)                       | Cloud laboratory platform for automated protein testing: binding assays, expression testing, thermostability, enzyme activity. Protein sequence optimization with NetSolP, SoluProt, ESM. |
| [ginkgo-cloud-lab](skills/ginkgo-cloud-lab/)     | Submit and manage protocols on Ginkgo Bioworks Cloud Lab for autonomous lab execution. Cell-free protein expression, protocol workflows, and biotech automation.                          |

---

### Single-Cell & Trajectory Analysis

| Skill                    | Description                                                                                                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [scvelo](skills/scvelo/) | RNA velocity analysis. Estimate cell state transitions from unspliced/spliced mRNA dynamics, infer trajectory directions, compute latent time, and identify driver genes in scRNA-seq data. |

---

### Phylogenetics & Network Analysis

| Skill                                      | Description                                                                                                                                                             |
| ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [phylogenetics](skills/phylogenetics/)     | Build and analyze phylogenetic trees using MAFFT, IQ-TREE 2, and FastTree. Evolutionary analysis, microbial genomics, viral phylodynamics, and molecular clock studies. |
| [networkx](skills/networkx/)               | Network and graph analysis in Python. Biological network analysis, protein interaction networks, pathway graphs, community detection, and centrality measures.          |
| [torch-geometric](skills/torch-geometric/) | Graph Neural Networks (PyG) for molecular property prediction, drug-target interaction modeling, and geometric deep learning on biological graphs.                      |

---

### Medical Device & Regulatory

| Skill                                                      | Description                                                                                                                                                                     |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [iso-13485-certification](skills/iso-13485-certification/) | Comprehensive toolkit for ISO 13485 QMS documentation for medical devices: gap analysis, Quality Manuals, procedures, Medical Device Files. Covers FDA QMSR, EU MDR compliance. |

---

### Public Health & Time Series

| Skill                                              | Description                                                                                                                                                           |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [datacommons-client](skills/datacommons-client/)   | Access public health statistics from Google Data Commons: disease prevalence, demographic data, health indicators across global sources.                              |
| [timesfm-forecasting](skills/timesfm-forecasting/) | Zero-shot time series forecasting with Google's TimesFM. For vital sign trends, health sensor data, and longitudinal health monitoring without custom model training. |
| [aeon](skills/aeon/)                               | Time series ML: classification, regression, clustering, anomaly detection, segmentation for temporal health data and sequential clinical measurements.                |

---

### Scientific Literature & Reference Management

| Skill                                          | Description                                                                                                                                                                              |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [bgpt-paper-search](skills/bgpt-paper-search/) | Search scientific papers with BGPT MCP server. Returns 25+ structured fields per paper: methods, results, sample sizes, quality scores. For literature reviews and evidence synthesis.   |
| [pyzotero](skills/pyzotero/)                   | Interact with Zotero reference libraries programmatically via Zotero Web API v3. Retrieve, create, update items, export citations, upload PDFs, and build research automation workflows. |
| [open-notebook](skills/open-notebook/)         | Self-hosted NotebookLM alternative. Ingest PDFs, videos, web pages, documents; generate AI-powered notes; chat with research materials; supports 16+ AI providers.                       |

---

### Data Processing & Scientific Computing

| Skill                                          | Description                                                                                                                                    |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [dask](skills/dask/)                           | Distributed computing for larger-than-RAM genomics/omics datasets. Scale pandas/NumPy beyond memory, parallel file processing, distributed ML. |
| [polars](skills/polars/)                       | Fast in-memory DataFrame library (1-100GB). Faster pandas replacement for biomedical data ETL and analysis pipelines.                          |
| [vaex](skills/vaex/)                           | Out-of-core DataFrame operations for billions of rows. Fast statistics and visualization for large genomic and clinical datasets.              |
| [zarr-python](skills/zarr-python/)             | Chunked N-D arrays for cloud storage. Compressed arrays, parallel I/O, S3/GCS integration for large-scale omics data.                          |
| [pytorch-lightning](skills/pytorch-lightning/) | Organized PyTorch deep learning for biomedical AI: multi-GPU training, callbacks, logging, distributed training for clinical/genomic models.   |

---

### Scientific Visualization & Communication

| Skill                                                        | Description                                                                                                                          |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| [matplotlib](skills/matplotlib/)                             | Low-level plotting library for full customization. Publication-quality figures for scientific manuscripts and journals.              |
| [seaborn](skills/seaborn/)                                   | Statistical visualization with pandas integration. Box plots, violin plots, heatmaps, pair plots for biomedical data exploration.    |
| [plotly](skills/plotly/)                                     | Interactive visualization. Hover info, zoom, dashboards for exploratory biomedical analysis and presentations.                       |
| [infographics](skills/infographics/)                         | Create professional scientific infographics with iterative AI refinement. Supports 10 infographic types and 8 industry styles.       |
| [scientific-schematics](skills/scientific-schematics/)       | Publication-quality scientific diagrams: neural network architectures, biological pathways, system diagrams, flowcharts.             |
| [scientific-slides](skills/scientific-slides/)               | Build research presentation slide decks for conferences, seminars, thesis defenses. PowerPoint and LaTeX Beamer support.             |
| [latex-posters](skills/latex-posters/)                       | Create professional research posters in LaTeX (beamerposter, tikzposter). Conference posters with multi-column layouts.              |
| [pptx-posters](skills/pptx-posters/)                         | HTML/CSS research posters exportable to PDF or PPTX. Modern web-based poster design.                                                 |
| [markdown-mermaid-writing](skills/markdown-mermaid-writing/) | Scientific documentation with Markdown and 24 Mermaid diagram types. 9 document templates for scientific reports.                    |
| [paper-2-web](skills/paper-2-web/)                           | Convert academic papers to interactive websites, presentation videos, and conference posters (Paper2Web, Paper2Video, Paper2Poster). |

---

### Bioinformatics Orchestration & Pipelines (ClawBio)

| Skill                                            | Description                                                                                                                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [bio-orchestrator](skills/bio-orchestrator/)     | Meta-agent routing bioinformatics requests to specialized sub-skills. Handles file type detection (VCF, FASTQ, BAM, PDB, h5ad), analysis planning, report generation, and reproducibility export. |
| [scrna-orchestrator](skills/scrna-orchestrator/) | Local Scanpy pipeline for single-cell RNA-seq QC, clustering, marker discovery, and two-group differential expression from raw-count .h5ad files.                                                 |
| [seq-wrangler](skills/seq-wrangler/)             | Sequence QC, alignment, and BAM processing. Wraps FastQC, BWA/Bowtie2, SAMtools for automated read-to-BAM pipelines.                                                                              |
| [vcf-annotator](skills/vcf-annotator/)           | Annotate VCF variants with VEP, ClinVar, gnomAD frequencies, and ancestry-aware context. Generates prioritized variant reports.                                                                   |
| [repro-enforcer](skills/repro-enforcer/)         | Export bioinformatics analyses as reproducible bundles with Conda environment, Singularity container definition, and Nextflow pipeline.                                                           |
| [galaxy-bridge](skills/galaxy-bridge/)           | Galaxy tool discovery, recommendation, and execution — 8,000+ bioinformatics tools from usegalaxy.org with multi-signal scoring and workflow suggestions.                                         |

---

### Genomics, Ancestry & Pharmacogenomics (ClawBio)

| Skill                                          | Description                                                                                                                                                 |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [gwas-lookup](skills/gwas-lookup/)             | Federated variant lookup across 9 genomic databases: GWAS Catalog, Open Targets, PheWeb (UKB, FinnGen, BBJ), GTEx, eQTL Catalogue, and more.                |
| [gwas-prs](skills/gwas-prs/)                   | Calculate polygenic risk scores from DTC genetic data (23andMe/AncestryDNA) using the PGS Catalog.                                                          |
| [pharmgx-reporter](skills/pharmgx-reporter/)   | Pharmacogenomic report from DTC genetic data — 12 genes, 31 SNPs, 51 drugs with CPIC guidelines and personalized dosage cards.                              |
| [nutrigx_advisor](skills/nutrigx_advisor/)     | Nutrigenomics advisor — SNP-based personalized dietary recommendations across 13 nutrient domains.                                                          |
| [clinpgx](skills/clinpgx/)                     | Query the ClinPGx API for pharmacogenomic gene-drug data, clinical annotations, CPIC guidelines, and FDA drug labels.                                       |
| [drug-photo](skills/drug-photo/)               | Identify a medication from a packaging photo via Claude vision, then retrieve genotype-informed dosage guidance.                                            |
| [claw-ancestry-pca](skills/claw-ancestry-pca/) | Ancestry decomposition PCA against the Simons Genome Diversity Project (345 samples, 164 global populations).                                               |
| [genome-compare](skills/genome-compare/)       | Compare genome to reference individuals and estimate ancestry composition via IBS and EM admixture.                                                         |
| [equity-scorer](skills/equity-scorer/)         | Compute HEIM diversity and equity metrics from VCF or ancestry data. Generates heterozygosity, FST, PCA plots, and HEIM Equity Score with markdown reports. |
| [claw-metagenomics](skills/claw-metagenomics/) | Shotgun metagenomics profiling: taxonomy (Kraken2/Bracken), resistome (CARD/RGI), and functional pathways (HUMAnN3) from paired-end FASTQ.                  |
| [ukb-navigator](skills/ukb-navigator/)         | Semantic search across UK Biobank's 12,000+ data fields and publications — find the right variables for your research question.                             |

---

### Structural Biology & Literature (ClawBio)

| Skill                                          | Description                                                                                                                    |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| [struct-predictor](skills/struct-predictor/)   | Local protein structure prediction with AlphaFold, Boltz, or Chai. Compare structures, compute RMSD, visualize 3D models.      |
| [lit-synthesizer](skills/lit-synthesizer/)     | Search PubMed and bioRxiv, summarize papers with LLM, build citation graphs, and generate literature review sections.          |
| [claw-semantic-sim](skills/claw-semantic-sim/) | Semantic Similarity Index for disease research literature using PubMedBERT embeddings. Compute research equity metrics (HEIM). |
| [labstep](skills/labstep/)                     | Interact with the Labstep electronic lab notebook API. Query experiments, protocols, resources, and inventory.                 |
| [profile-report](skills/profile-report/)       | Generate structured bioinformatics analysis profile reports.                                                                   |

---

### BioOS Extended Bioinformatics Suite (mdbabumiamssm/LLMs-Universal-Life-Science-and-Clinical-Skills-)

#### Sequence & Alignment Tools

| Skill                                                                            | Description                                                                 |
| -------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [bio-alignment-sorting](skills/bio-alignment-sorting/)                           | Sort SAM/BAM files by coordinate or name with samtools sort.                |
| [bio-alignment-filtering](skills/bio-alignment-filtering/)                       | Filter alignments by flag, quality, region, or paired status.               |
| [bio-alignment-indexing](skills/bio-alignment-indexing/)                         | Index BAM/CRAM files with samtools index for random access.                 |
| [bio-alignment-validation](skills/bio-alignment-validation/)                     | Validate alignment file integrity and detect truncated/corrupt files.       |
| [bio-bam-statistics](skills/bio-bam-statistics/) | Compute alignment statistics: flagstat, idxstats, coverage depth.           |
| [bio-sam-bam-basics](skills/bio-sam-bam-basics/)                                 | Read, inspect, and manipulate SAM/BAM files with samtools/pysam.            |
| [bio-duplicate-handling](skills/bio-duplicate-handling/)                         | Mark and remove PCR duplicates with Picard or samtools markdup.             |
| [bio-pileup-generation](skills/bio-pileup-generation/)                           | Generate base-level pileup from BAM for variant calling and coverage.       |
| [bio-reference-operations](skills/bio-reference-operations/)                     | Download, index, and manage reference genome FASTA files.                   |
| [bio-blast-searches](skills/bio-blast-searches/)                                 | Run BLAST searches against local or remote databases for sequence homology. |
| [bio-local-blast](skills/bio-local-blast/)                                       | Set up and run BLAST+ locally with custom databases.                        |
| [bio-entrez-search](skills/bio-entrez-search/)                                   | Search NCBI Entrez databases (PubMed, gene, nucleotide, protein, SRA).      |
| [bio-entrez-fetch](skills/bio-entrez-fetch/)                                     | Fetch records from NCBI Entrez by accession or UID.                         |
| [bio-entrez-link](skills/bio-entrez-link/)                                       | Retrieve linked records across NCBI Entrez databases.                       |
| [bio-uniprot-access](skills/bio-uniprot-access/)                                 | Query UniProt for protein sequences, annotations, and cross-references.     |
| [bio-geo-data](skills/bio-geo-data/)                                             | Download and parse GEO datasets and series matrices.                        |
| [bio-sra-data](skills/bio-sra-data/)                                             | Download raw sequencing data from NCBI SRA with fasterq-dump.               |
| [bio-batch-downloads](skills/bio-batch-downloads/)                               | Batch download bioinformatics data from NCBI, EBI, Ensembl.                 |

#### Sequence Analysis

| Skill                                                                              | Description                                                                  |
| ---------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [bio-seq-objects](skills/bio-seq-objects/)                                         | Work with BioPython sequence objects: SeqRecord, features, annotations.      |
| [bio-sequence-properties](skills/bio-sequence-properties/)                         | Compute sequence properties: MW, pI, hydrophobicity, extinction coefficient. |
| [bio-sequence-similarity](skills/bio-sequence-similarity/)                         | Compute sequence similarity with pairwise alignment and percent identity.    |
| [bio-sequence-slicing](skills/bio-sequence-slicing/)                               | Slice, extract, and manipulate subsequences from FASTA/FASTQ.                |
| [bio-motif-search](skills/bio-motif-search/)                                       | Search sequences for regulatory motifs using FIMO, MAST, or regex.           |
| [bio-codon-usage](skills/bio-codon-usage/)                                         | Analyze codon usage bias and optimize sequences for expression.              |
| [bio-transcription-translation](skills/bio-transcription-translation/)             | Transcribe and translate DNA sequences; handle genetic code variations.      |
| [bio-reverse-complement](skills/bio-reverse-complement/)                           | Compute reverse complement and strand-aware sequence operations.             |
| [bio-primer-design-primer-basics](skills/bio-primer-design-primer-basics/)         | Design PCR primers with Primer3 for standard amplification.                  |
| [bio-primer-design-primer-validation](skills/bio-primer-design-primer-validation/) | Validate primer specificity by BLAST and thermodynamic analysis.             |
| [bio-primer-design-qpcr-primers](skills/bio-primer-design-qpcr-primers/)           | Design qPCR/RT-PCR primers with efficiency and specificity optimization.     |
| [bio-restriction-sites](skills/bio-restriction-sites/)                             | Find restriction enzyme recognition sites in DNA sequences.                  |
| [bio-restriction-mapping](skills/bio-restriction-mapping/)                         | Create restriction maps and in silico digestion patterns.                    |
| [bio-restriction-fragment-analysis](skills/bio-restriction-fragment-analysis/)     | Analyze restriction fragment patterns for cloning and gel prediction.        |
| [bio-restriction-enzyme-selection](skills/bio-restriction-enzyme-selection/)       | Select restriction enzymes for cloning based on cut sites and compatibility. |

#### Read Alignment

| Skill                                                                                | Description                                                  |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| [bio-read-alignment-bwa-alignment](skills/bio-read-alignment-bwa-alignment/)         | Align short reads to reference genome with BWA-MEM.          |
| [bio-read-alignment-bowtie2-alignment](skills/bio-read-alignment-bowtie2-alignment/) | Align short reads with Bowtie2; local and end-to-end modes.  |
| [bio-read-alignment-hisat2-alignment](skills/bio-read-alignment-hisat2-alignment/)   | Splice-aware RNA-seq alignment with HISAT2.                  |
| [bio-read-alignment-star-alignment](skills/bio-read-alignment-star-alignment/)       | High-speed STAR aligner for RNA-seq with junction detection. |

#### Genome Assembly

| Skill                                                                                              | Description                                                                    |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| [bio-genome-assembly-long-read-assembly](skills/bio-genome-assembly-long-read-assembly/)           | De novo assembly from ONT/PacBio long reads with Flye or Canu.                 |
| [bio-genome-assembly-hifi-assembly](skills/bio-genome-assembly-hifi-assembly/)                     | HiFi (CCS) read assembly with Hifiasm for high-accuracy genomes.               |
| [bio-genome-assembly-short-read-assembly](skills/bio-genome-assembly-short-read-assembly/)         | Illumina de novo assembly with SPAdes for metagenomes/bacteria/transcriptomes. |
| [bio-genome-assembly-metagenome-assembly](skills/bio-genome-assembly-metagenome-assembly/)         | Metagenomic assembly: co-assembly, binning, MAG recovery.                      |
| [bio-genome-assembly-assembly-qc](skills/bio-genome-assembly-assembly-qc/)                         | Assess assembly quality with QUAST, BUSCO, and NGA50 metrics.                  |
| [bio-genome-assembly-assembly-polishing](skills/bio-genome-assembly-assembly-polishing/)           | Polish assemblies with Medaka (ONT) or NextPolish (Illumina).                  |
| [bio-genome-assembly-scaffolding](skills/bio-genome-assembly-scaffolding/)                         | Scaffold contigs with Hi-C, optical mapping, or long reads.                    |
| [bio-genome-assembly-contamination-detection](skills/bio-genome-assembly-contamination-detection/) | Detect and remove contamination in assembled genomes.                          |

#### Genome Intervals & Annotation

| Skill                                                                                          | Description                                                             |
| ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [bio-genome-intervals-bed-file-basics](skills/bio-genome-intervals-bed-file-basics/)           | Read, write, and filter BED files with pybedtools/bedtools.             |
| [bio-genome-intervals-interval-arithmetic](skills/bio-genome-intervals-interval-arithmetic/)   | Intersect, subtract, merge, and complement genomic intervals.           |
| [bio-genome-intervals-proximity-operations](skills/bio-genome-intervals-proximity-operations/) | Find nearest features and compute distances between intervals.          |
| [bio-genome-intervals-coverage-analysis](skills/bio-genome-intervals-coverage-analysis/)       | Compute read depth coverage across genomic regions.                     |
| [bio-genome-intervals-bigwig-tracks](skills/bio-genome-intervals-bigwig-tracks/)               | Create and query BigWig signal tracks from BAM/bedGraph.                |
| [bio-genome-intervals-gtf-gff-handling](skills/bio-genome-intervals-gtf-gff-handling/)         | Parse and manipulate GTF/GFF annotation files.                          |
| [bio-genome-intervals-bedgraph-handling](skills/bio-genome-intervals-bedgraph-handling/)                                         | Process bedGraph coverage files: arithmetic, normalization, conversion. |

#### RNA Quantification

| Skill                                                                                                  | Description                                                            |
| ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| [bio-rna-quantification-featurecounts-counting](skills/bio-rna-quantification-featurecounts-counting/) | Count reads per gene with featureCounts from subread package.          |
| [bio-rna-quantification-alignment-free-quant](skills/bio-rna-quantification-alignment-free-quant/)     | Pseudo-alignment quantification with Salmon or Kallisto.               |
| [bio-rna-quantification-tximport-workflow](skills/bio-rna-quantification-tximport-workflow/)           | Import Salmon/Kallisto quantification into R/DESeq2 with tximport.     |
| [bio-rna-quantification-count-matrix-qc](skills/bio-rna-quantification-count-matrix-qc/)               | QC count matrices: library size, zero inflation, gene detection rates. |
| [bio-expression-matrix-counts-ingest](skills/bio-expression-matrix-counts-ingest/)                     | Load and validate count matrices from multiple quantification tools.   |
| [bio-expression-matrix-gene-id-mapping](skills/bio-expression-matrix-gene-id-mapping/)                 | Map between Ensembl, Entrez, HGNC, and gene symbol identifiers.        |
| [bio-expression-matrix-metadata-joins](skills/bio-expression-matrix-metadata-joins/)                   | Join sample metadata to expression matrices for downstream analysis.   |
| [bio-expression-matrix-sparse-handling](skills/bio-expression-matrix-sparse-handling/)                 | Handle sparse count matrices efficiently with scipy sparse formats.    |

#### Epitranscriptomics & CLIP-seq

| Skill                                                                                                          | Description                                                       |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [bio-epitranscriptomics-merip-preprocessing](skills/bio-epitranscriptomics-merip-preprocessing/)               | Preprocess MeRIP-seq data for m6A methylation analysis.           |
| [bio-epitranscriptomics-m6a-peak-calling](skills/bio-epitranscriptomics-m6a-peak-calling/)                     | Call m6A peaks from MeRIP-seq with exomePeak2 or MACS2.           |
| [bio-epitranscriptomics-m6anet-analysis](skills/bio-epitranscriptomics-m6anet-analysis/)                       | Nanopore direct RNA m6A detection with m6Anet deep learning.      |
| [bio-epitranscriptomics-m6a-differential](skills/bio-epitranscriptomics-m6a-differential/)                     | Differential m6A methylation analysis between conditions.         |
| [bio-epitranscriptomics-modification-visualization](skills/bio-epitranscriptomics-modification-visualization/) | Visualize RNA modification profiles and metagene plots.           |
| [bio-clip-seq-clip-preprocessing](skills/bio-clip-seq-clip-preprocessing/)                                     | Preprocess CLIP-seq/eCLIP data: adapter trimming, demultiplexing. |
| [bio-clip-seq-clip-alignment](skills/bio-clip-seq-clip-alignment/)                                             | Align CLIP-seq reads with STAR; handle unique mappers.            |
| [bio-clip-seq-clip-peak-calling](skills/bio-clip-seq-clip-peak-calling/)                                       | Call RBP binding peaks from CLIP-seq with PureCLIP or MACS2.      |
| [bio-clip-seq-binding-site-annotation](skills/bio-clip-seq-binding-site-annotation/)                           | Annotate CLIP-seq peaks with genomic features and RNA regions.    |
| [bio-clip-seq-clip-motif-analysis](skills/bio-clip-seq-clip-motif-analysis/)                                   | Discover RBP binding motifs from CLIP-seq peak sequences.         |

#### Small RNA-seq

| Skill                                                                                  | Description                                                 |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| [bio-small-rna-seq-smrna-preprocessing](skills/bio-small-rna-seq-smrna-preprocessing/) | Preprocess small RNA-seq: adapter trimming, size selection. |
| [bio-small-rna-seq-mirdeep2-analysis](skills/bio-small-rna-seq-mirdeep2-analysis/)     | Identify and quantify known/novel miRNAs with miRDeep2.     |
| [bio-small-rna-seq-mirge3-analysis](skills/bio-small-rna-seq-mirge3-analysis/)         | miRNA annotation and quantification with miRge3.0.          |
| [bio-small-rna-seq-target-prediction](skills/bio-small-rna-seq-target-prediction/)     | Predict miRNA target genes with TargetScan or miRDB.        |
| [bio-small-rna-seq-differential-mirna](skills/bio-small-rna-seq-differential-mirna/)   | Differential miRNA expression analysis with DESeq2/edgeR.   |

#### Population Genetics & Phasing

| Skill                                                                                                    | Description                                                                 |
| -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [bio-population-genetics-plink-basics](skills/bio-population-genetics-plink-basics/)                     | PLINK2 for GWAS QC, LD pruning, and basic population genetics.              |
| [bio-population-genetics-population-structure](skills/bio-population-genetics-population-structure/)     | Population stratification with PCA, ADMIXTURE, and STRUCTURE.               |
| [bio-population-genetics-linkage-disequilibrium](skills/bio-population-genetics-linkage-disequilibrium/) | Compute LD metrics (r², D') and LD decay analysis.                          |
| [bio-population-genetics-association-testing](skills/bio-population-genetics-association-testing/)       | GWAS association testing with PLINK, BOLT-LMM, or SAIGE.                    |
| [bio-population-genetics-scikit-allel-analysis](skills/bio-population-genetics-scikit-allel-analysis/)   | Population genetics analysis with scikit-allel: diversity, Fst, haplotypes. |
| [bio-population-genetics-selection-statistics](skills/bio-population-genetics-selection-statistics/)     | Detect natural selection signatures: iHS, XP-EHH, Tajima's D.               |
| [bio-phasing-imputation-haplotype-phasing](skills/bio-phasing-imputation-haplotype-phasing/)             | Phase variants with SHAPEIT4 or BEAGLE.                                     |
| [bio-phasing-imputation-genotype-imputation](skills/bio-phasing-imputation-genotype-imputation/)         | Impute missing genotypes using Michigan/TOPMed imputation servers.          |
| [bio-phasing-imputation-reference-panels](skills/bio-phasing-imputation-reference-panels/)               | Select and prepare reference panels (1KGP, HRC, TOPMed) for imputation.     |
| [bio-phasing-imputation-imputation-qc](skills/bio-phasing-imputation-imputation-qc/)                     | QC imputed data: R² filter, INFO score, allele concordance.                 |

#### Comparative Genomics & Phylogenetics

| Skill                                                                                                          | Description                                                       |
| -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| [bio-comparative-genomics-ortholog-inference](skills/bio-comparative-genomics-ortholog-inference/)             | Infer orthologs and paralogs with OrthoFinder or OMA.             |
| [bio-comparative-genomics-synteny-analysis](skills/bio-comparative-genomics-synteny-analysis/)                 | Detect syntenic blocks between genomes with MCScan or SyRI.       |
| [bio-comparative-genomics-positive-selection](skills/bio-comparative-genomics-positive-selection/)             | Test for positive selection with PAML, HyPhy, or dN/dS ratios.    |
| [bio-comparative-genomics-hgt-detection](skills/bio-comparative-genomics-hgt-detection/)                       | Detect horizontal gene transfer events in microbial genomes.      |
| [bio-comparative-genomics-ancestral-reconstruction](skills/bio-comparative-genomics-ancestral-reconstruction/) | Reconstruct ancestral sequences and traits with ASR methods.      |
| [bio-phylo-tree-io](skills/bio-phylo-tree-io/)                                                                 | Read/write phylogenetic trees in Newick, Nexus, PhyloXML formats. |
| [bio-phylo-modern-tree-inference](skills/bio-phylo-modern-tree-inference/)                                     | Maximum likelihood tree inference with IQ-TREE 2 or FastTree.     |
| [bio-phylo-tree-manipulation](skills/bio-phylo-tree-manipulation/)                                             | Root, prune, reorder, and annotate phylogenetic trees.            |
| [bio-phylo-tree-visualization](skills/bio-phylo-tree-visualization/)                                           | Visualize trees with iTOL, ETE3, or ggtree.                       |
| [bio-phylo-distance-calculations](skills/bio-phylo-distance-calculations/)                                     | Compute pairwise phylogenetic distances and diversity metrics.    |

#### Systems Biology & Metabolic Modeling

| Skill                                                                                                | Description                                                                 |
| ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [bio-systems-biology-flux-balance-analysis](skills/bio-systems-biology-flux-balance-analysis/)       | Flux balance analysis (FBA) with COBRApy for metabolic network modeling.    |
| [bio-systems-biology-metabolic-reconstruction](skills/bio-systems-biology-metabolic-reconstruction/) | Reconstruct genome-scale metabolic models from genome annotations.          |
| [bio-systems-biology-gene-essentiality](skills/bio-systems-biology-gene-essentiality/)               | Predict essential genes by single gene knockouts in metabolic models.       |
| [bio-systems-biology-context-specific-models](skills/bio-systems-biology-context-specific-models/)   | Build context-specific metabolic models from expression data (GIMME, iMAT). |
| [bio-systems-biology-model-curation](skills/bio-systems-biology-model-curation/)                     | Curate SBML metabolic models: mass/charge balance, gap filling.             |

#### Experimental Design & Reporting

| Skill                                                                                                  | Description                                                          |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| [bio-experimental-design-sample-size](skills/bio-experimental-design-sample-size/)                     | Power analysis and sample size calculation for omics experiments.    |
| [bio-experimental-design-power-analysis](skills/bio-experimental-design-power-analysis/)               | Statistical power analysis for detecting differential signals.       |
| [bio-experimental-design-batch-design](skills/bio-experimental-design-batch-design/)                   | Optimize sample batching to minimize confounding with ComBat design. |
| [bio-experimental-design-multiple-testing](skills/bio-experimental-design-multiple-testing/)           | Multiple testing correction: Bonferroni, BH/FDR, q-values.           |
| [bio-machine-learning-omics-classifiers](skills/bio-machine-learning-omics-classifiers/)               | Train classifiers on omics data: random forest, SVM, XGBoost.        |
| [bio-machine-learning-biomarker-discovery](skills/bio-machine-learning-biomarker-discovery/)           | Identify biomarkers from omics data with LASSO, elastic net, SHAP.   |
| [bio-machine-learning-model-validation](skills/bio-machine-learning-model-validation/)                 | Cross-validation, AUC-ROC, calibration, and permutation testing.     |
| [bio-machine-learning-survival-analysis](skills/bio-machine-learning-survival-analysis/)               | Survival ML: RSF, DeepSurv, CoxBoost from omics features.            |
| [bio-machine-learning-atlas-mapping](skills/bio-machine-learning-atlas-mapping/)                       | Map query cells to reference atlases with scANVI or Symphony.        |
| [bio-machine-learning-prediction-explanation](skills/bio-machine-learning-prediction-explanation/)     | Explain omics ML predictions with SHAP and feature importance.       |
| [bio-reporting-automated-qc-reports](skills/bio-reporting-automated-qc-reports/)                       | Generate automated MultiQC-style reports for omics pipelines.        |
| [bio-reporting-jupyter-reports](skills/bio-reporting-jupyter-reports/)                                 | Create Jupyter notebook reports with reproducible analysis code.     |
| [bio-reporting-rmarkdown-reports](skills/bio-reporting-rmarkdown-reports/)                             | Render Rmarkdown reports with integrated plots and statistics.       |
| [bio-reporting-quarto-reports](skills/bio-reporting-quarto-reports/)                                   | Build Quarto multi-format reports (HTML/PDF) from analysis code.     |
| [bio-reporting-figure-export](skills/bio-reporting-figure-export/)                                     | Export publication-quality figures in PDF/SVG/TIFF at specified DPI. |
| [bio-research-tools-biomarker-signature-studio](skills/bio-research-tools-biomarker-signature-studio/) | Build, validate, and visualize multi-omic biomarker signatures.      |

#### End-to-End Workflow Pipelines

| Skill                                                                                              | Description                                                             |
| -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| [bio-workflows-fastq-to-variants](skills/bio-workflows-fastq-to-variants/)                         | Complete FASTQ → alignment → variant calling pipeline.                  |
| [bio-workflows-rnaseq-to-de](skills/bio-workflows-rnaseq-to-de/)                                   | RNA-seq → alignment → counts → DESeq2 differential expression.          |
| [bio-workflows-scrnaseq-pipeline](skills/bio-workflows-scrnaseq-pipeline/)                         | Single-cell RNA-seq end-to-end: Cell Ranger → Scanpy → clustering.      |
| [bio-workflows-atacseq-pipeline](skills/bio-workflows-atacseq-pipeline/)                           | ATAC-seq: trimming → alignment → peak calling → differential.           |
| [bio-workflows-chipseq-pipeline](skills/bio-workflows-chipseq-pipeline/)                           | ChIP-seq: alignment → peak calling → motif analysis → annotation.       |
| [bio-workflows-methylation-pipeline](skills/bio-workflows-methylation-pipeline/)                   | WGBS/RRBS: bismark alignment → methylation calling → DMR detection.     |
| [bio-workflows-metagenomics-pipeline](skills/bio-workflows-metagenomics-pipeline/)                 | Metagenomics: QC → classification → functional profiling → AMR.         |
| [bio-workflows-metabolomics-pipeline](skills/bio-workflows-metabolomics-pipeline/)                 | LC-MS/GC-MS: preprocessing → annotation → statistical analysis.         |
| [bio-workflows-proteomics-pipeline](skills/bio-workflows-proteomics-pipeline/)                     | DDA/DIA proteomics: search → quantification → differential abundance.   |
| [bio-workflows-gwas-pipeline](skills/bio-workflows-gwas-pipeline/)                                 | GWAS: QC → imputation → association → fine-mapping → annotation.        |
| [bio-workflows-somatic-variant-pipeline](skills/bio-workflows-somatic-variant-pipeline/)           | Tumor-normal somatic variant calling with GATK Mutect2/Strelka2.        |
| [bio-workflows-cnv-pipeline](skills/bio-workflows-cnv-pipeline/)                                   | Copy number variant detection: WGS/WES CNV calling and annotation.      |
| [bio-workflows-spatial-pipeline](skills/bio-workflows-spatial-pipeline/)                           | Spatial transcriptomics: alignment → deconvolution → domain detection.  |
| [bio-workflows-multi-omics-pipeline](skills/bio-workflows-multi-omics-pipeline/)                   | Multi-omics integration pipeline: MOFA, SNF, similarity network fusion. |
| [bio-workflows-multiome-pipeline](skills/bio-workflows-multiome-pipeline/)                         | 10x Multiome: joint scRNA-seq + scATAC-seq processing and integration.  |
| [bio-workflows-hic-pipeline](skills/bio-workflows-hic-pipeline/)                                   | Hi-C contact map generation, normalization, TAD/loop calling.           |
| [bio-workflows-neoantigen-pipeline](skills/bio-workflows-neoantigen-pipeline/)                     | Neoantigen prediction: somatic variants → MHC binding → immunogenicity. |
| [bio-workflows-microbiome-pipeline](skills/bio-workflows-microbiome-pipeline/)                     | Microbiome: 16S/ITS amplicon or shotgun → diversity → differential.     |
| [bio-workflows-crispr-screen-pipeline](skills/bio-workflows-crispr-screen-pipeline/)               | CRISPR screen: guide counting → MAGeCK → hit calling → visualization.   |
| [bio-workflows-crispr-editing-pipeline](skills/bio-workflows-crispr-editing-pipeline/)             | CRISPR editing: amplicon sequencing → CRISPResso2 → outcome analysis.   |
| [bio-workflows-tcr-pipeline](skills/bio-workflows-tcr-pipeline/)                                   | TCR/BCR: V(D)J alignment → clonotype → repertoire analysis.             |
| [bio-workflows-riboseq-pipeline](skills/bio-workflows-riboseq-pipeline/)                           | Ribo-seq: footprint alignment → periodicity → ORF detection.            |
| [bio-workflows-smrna-pipeline](skills/bio-workflows-smrna-pipeline/)                               | Small RNA-seq: miRNA identification → quantification → DE analysis.     |
| [bio-workflows-merip-pipeline](skills/bio-workflows-merip-pipeline/)                               | MeRIP-seq: m6A peak calling → differential → motif analysis.            |
| [bio-workflows-clip-pipeline](skills/bio-workflows-clip-pipeline/)                                 | CLIP-seq: peak calling → binding site annotation → motif discovery.     |
| [bio-workflows-imc-pipeline](skills/bio-workflows-imc-pipeline/)                                   | Imaging mass cytometry: segmentation → phenotyping → spatial analysis.  |
| [bio-workflows-cytometry-pipeline](skills/bio-workflows-cytometry-pipeline/)                       | Flow/mass cytometry: QC → gating → clustering → differential.           |
| [bio-workflows-longread-sv-pipeline](skills/bio-workflows-longread-sv-pipeline/)                   | Long-read structural variant calling and annotation pipeline.           |
| [bio-workflows-genome-assembly-pipeline](skills/bio-workflows-genome-assembly-pipeline/)           | De novo genome assembly: raw reads → assembly → QC → annotation.        |
| [bio-workflows-outbreak-pipeline](skills/bio-workflows-outbreak-pipeline/)                         | Pathogen genomics: assembly → typing → phylodynamics → transmission.    |
| [bio-workflows-biomarker-pipeline](skills/bio-workflows-biomarker-pipeline/)                       | Biomarker discovery: omics → feature selection → validation → report.   |
| [bio-workflows-metabolic-modeling-pipeline](skills/bio-workflows-metabolic-modeling-pipeline/)     | Metabolic model reconstruction → FBA → simulation → visualization.      |
| [bio-workflows-splicing-pipeline](skills/bio-workflows-splicing-pipeline/)                                             | Alternative splicing analysis: rMATS → PSI → differential → sashimi.    |
| [bio-workflows-liquid-biopsy-pipeline](skills/bio-workflows-liquid-biopsy-pipeline/)                                   | Liquid biopsy: cfDNA/ctDNA QC → mutation detection → TMB → MRD.         |
| [bio-workflow-management-snakemake-workflows](skills/bio-workflow-management-snakemake-workflows/) | Create and manage Snakemake reproducible bioinformatics workflows.      |
| [bio-workflow-management-nextflow-pipelines](skills/bio-workflow-management-nextflow-pipelines/)   | Build and run Nextflow (DSL2) bioinformatics pipelines.                 |
| [bio-workflow-management-cwl-workflows](skills/bio-workflow-management-cwl-workflows/)             | Write Common Workflow Language (CWL) portable workflow definitions.     |
| [bio-workflow-management-wdl-workflows](skills/bio-workflow-management-wdl-workflows/)             | Create WDL workflows for Terra/Cromwell bioinformatics execution.       |

#### Data Visualization (Bioinformatics)

| Skill                                                                                                        | Description                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| [bio-data-visualization-heatmaps-clustering](skills/bio-data-visualization-heatmaps-clustering/)             | Hierarchical clustering heatmaps with ComplexHeatmap or seaborn.             |
| [bio-data-visualization-volcano-and-ma-plots](skills/bio-data-visualization-volcano-and-ma-plots/)         | Customized volcano plots with ggplot2 or matplotlib for DE results.          |
| [bio-data-visualization-circos-plots](skills/bio-data-visualization-circos-plots/)                           | Circular genome visualization with Circos or pycirclize.                     |
| [bio-data-visualization-genome-tracks](skills/bio-data-visualization-genome-tracks/)         | Generate genome browser tracks and IGV sessions from BAM/BigWig.             |
| [bio-data-visualization-genome-tracks](skills/bio-data-visualization-genome-tracks/)                         | Multi-panel genome track plots with pyGenomeTracks.                          |
| [bio-data-visualization-ggplot2-fundamentals](skills/bio-data-visualization-ggplot2-fundamentals/)           | R ggplot2 for publication-quality genomics and omics figures.                |
| [bio-data-visualization-interactive-visualization](skills/bio-data-visualization-interactive-visualization/) | Interactive omics visualizations with Plotly, Bokeh, or shiny.               |
| [bio-data-visualization-upset-plots](skills/bio-data-visualization-upset-plots/)                             | UpSet plots for multi-set intersection visualization.                        |
| [bio-data-visualization-multipanel-figures](skills/bio-data-visualization-multipanel-figures/)               | Compose multipanel publication figures with cowplot or patchwork.            |
| [bio-data-visualization-color-palettes](skills/bio-data-visualization-color-palettes/)                       | Scientific color palettes: colorblind-safe, perceptually uniform, diverging. |
| [bio-data-visualization-specialized-omics-plots](skills/bio-data-visualization-specialized-omics-plots/)     | Specialized plots: lollipop (mutations), circomap, oncoprint.                |

---

### Oncology & Precision Medicine Agents (BioOS)

| Skill                                                                        | Description                                                                                                                     |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| [autonomous-oncology-agent](skills/autonomous-oncology-agent/)               | Autonomous oncology research agent: literature mining, trial matching, biomarker analysis, and treatment hypothesis generation. |
| [precision-oncology-agent](skills/precision-oncology-agent/)                 | Precision oncology: tumor molecular profiling → actionable alterations → treatment recommendations.                             |
| [pan-cancer-multiomics-agent](skills/pan-cancer-multiomics-agent/)           | Pan-cancer multi-omics integration for cross-cancer pattern discovery and driver identification.                                |
| [tumor-clonal-evolution-agent](skills/tumor-clonal-evolution-agent/)         | Model tumor clonal evolution: phylogenetic trees, clonal dynamics, branching patterns from somatic variants.                    |
| [tumor-heterogeneity-agent](skills/tumor-heterogeneity-agent/)               | Analyze intratumoral heterogeneity from bulk and single-cell sequencing data.                                                   |
| [tumor-mutational-burden-agent](skills/tumor-mutational-burden-agent/)       | Compute TMB and assess its predictive value for immunotherapy response.                                                         |
| [chromosomal-instability-agent](skills/chromosomal-instability-agent/)       | Quantify chromosomal instability (CIN) from copy number and SV data.                                                            |
| [cancer-metabolism-agent](skills/cancer-metabolism-agent/)                   | Analyze tumor metabolic reprogramming from transcriptomic and metabolomic data.                                                 |
| [liquid-biopsy-analytics-agent](skills/liquid-biopsy-analytics-agent/)       | Comprehensive liquid biopsy analytics: ctDNA detection, MRD monitoring, treatment response.                                     |
| [ctdna-dynamics-mrd-agent](skills/ctdna-dynamics-mrd-agent/)                 | Track ctDNA dynamics for minimal residual disease detection and treatment monitoring.                                           |
| [mrd-edge-detection-agent](skills/mrd-edge-detection-agent/)                 | Ultra-sensitive MRD detection from deep sequencing with error suppression.                                                      |
| [hrd-analysis-agent](skills/hrd-analysis-agent/)                             | Homologous recombination deficiency (HRD) analysis for PARP inhibitor response prediction.                                      |
| [computational-pathology-agent](skills/computational-pathology-agent/)       | Computational pathology: WSI analysis, tissue segmentation, histological feature extraction.                                    |
| [multimodal-radpath-fusion-agent](skills/multimodal-radpath-fusion-agent/)   | Fuse radiology and pathology imaging for integrated cancer phenotyping.                                                         |
| [radiomics-pathomics-fusion-agent](skills/radiomics-pathomics-fusion-agent/) | Extract radiomic and pathomic features and integrate for predictive modeling.                                                   |
| [radgpt-radiology-reporter](skills/radgpt-radiology-reporter/)               | AI-assisted radiology report generation from imaging findings.                                                                  |
| [organoid-drug-response-agent](skills/organoid-drug-response-agent/)         | Analyze drug response in patient-derived organoids for personalized therapy prediction.                                         |
| [pdx-model-analysis-agent](skills/pdx-model-analysis-agent/)                 | Patient-derived xenograft model analysis for drug efficacy and biomarker discovery.                                             |
| [deep-visual-proteomics-agent](skills/deep-visual-proteomics-agent/)         | Deep visual proteomics: spatial proteomic analysis from laser-capture microdissection MS data.                                  |
| [exosome-ev-analysis-agent](skills/exosome-ev-analysis-agent/)               | Extracellular vesicle and exosome analysis: cargo profiling and biomarker discovery.                                            |
| [microbiome-cancer-agent](skills/microbiome-cancer-agent/)                   | Tumor microbiome analysis and its role in cancer progression and immunotherapy response.                                        |

---

### Hematology & Blood Disorders (BioOS)

| Skill                                                                      | Description                                                                                    |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| [myeloma-mrd-agent](skills/myeloma-mrd-agent/)                             | Multiple myeloma MRD assessment from flow cytometry and NGS data.                              |
| [mpn-progression-monitor-agent](skills/mpn-progression-monitor-agent/)     | Myeloproliferative neoplasm progression monitoring from serial molecular data.                 |
| [mpn-research-assistant](skills/mpn-research-assistant/)                   | Research assistant for myeloproliferative neoplasms: literature, mutation analysis, treatment. |
| [bone-marrow-ai-agent](skills/bone-marrow-ai-agent/)                       | Bone marrow analysis: blast counting, immunophenotyping, disease classification.               |
| [hemoglobinopathy-analysis-agent](skills/hemoglobinopathy-analysis-agent/) | Hemoglobin variant analysis, sickle cell, and thalassemia genotype-phenotype assessment.       |
| [chip-clonal-hematopoiesis-agent](skills/chip-clonal-hematopoiesis-agent/) | Clonal hematopoiesis of indeterminate potential (CHIP) variant detection and risk assessment.  |
| [coagulation-thrombosis-agent](skills/coagulation-thrombosis-agent/)       | Coagulation pathway analysis, thrombophilia assessment, anticoagulation guidance.              |

---

### Immunology & Cell Therapy (BioOS)

| Skill                                                                              | Description                                                                                  |
| ---------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [cart-design-optimizer-agent](skills/cart-design-optimizer-agent/)                 | Optimize CAR-T cell construct design: scFv selection, linker, co-stimulatory domain.         |
| [armored-cart-design-agent](skills/armored-cart-design-agent/)                     | Design armored CAR-T cells with cytokine payloads and resistance mechanisms.                 |
| [tcell-exhaustion-analysis-agent](skills/tcell-exhaustion-analysis-agent/)         | Analyze T cell exhaustion from scRNA-seq and ATAC-seq data.                                  |
| [nk-cell-therapy-agent](skills/nk-cell-therapy-agent/)                             | NK cell therapy design: receptor engineering, expansion protocols, persistence.              |
| [tcr-pmhc-prediction-agent](skills/tcr-pmhc-prediction-agent/)                     | Predict TCR-pMHC binding affinity and selectivity for TCR therapy design.                    |
| [tcr-repertoire-analysis-agent](skills/tcr-repertoire-analysis-agent/)             | TCR repertoire analysis: V(D)J usage, clonotype dynamics, antigen specificity.               |
| [immune-checkpoint-combination-agent](skills/immune-checkpoint-combination-agent/) | Predict optimal immune checkpoint combination strategies from tumor immune microenvironment. |
| [tme-immune-profiling-agent](skills/tme-immune-profiling-agent/)                   | Tumor microenvironment immune profiling: cell type deconvolution and spatial mapping.        |
| [cytokine-storm-analysis-agent](skills/cytokine-storm-analysis-agent/)             | Cytokine storm detection, severity scoring, and intervention modeling.                       |

---

### Single-Cell & Spatial Agents (BioOS)

| Skill                                                                          | Description                                                                                   |
| ------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| [cellagent-annotation](skills/cellagent-annotation/)                           | AI-driven single-cell cluster annotation using marker gene databases.                         |
| [universal-single-cell-annotator](skills/universal-single-cell-annotator/)     | Universal scRNA-seq annotator using foundation models and multi-reference integration.        |
| [scfoundation-model-agent](skills/scfoundation-model-agent/)                   | Single-cell foundation model inference (scFoundation/scGPT) for zero-shot annotation.         |
| [rna-velocity-agent](skills/rna-velocity-agent/)                               | RNA velocity analysis with scVelo for trajectory and fate decision inference.                 |
| [spatial-transcriptomics-agent](skills/spatial-transcriptomics-agent/)         | End-to-end spatial transcriptomics analysis: QC, deconvolution, domain detection.             |
| [spatial-transcriptomics-analysis](skills/spatial-transcriptomics-analysis/)   | Spatial transcriptomics analysis with Squidpy and SpatialDE.                                  |
| [spatial-agent](skills/spatial-agent/)                                         | Spatial omics agent: integrate spatial data with imaging, protein, and genomic layers.        |
| [nicheformer-spatial-agent](skills/nicheformer-spatial-agent/)                 | Spatial niche analysis with Nicheformer foundation model for tissue microenvironment.         |
| [spatial-epigenomics-agent](skills/spatial-epigenomics-agent/)                 | Spatial epigenomics analysis: spatially resolved chromatin accessibility and gene regulation. |
| [bioinformatics-singlecell](skills/bioinformatics-singlecell/)                 | General single-cell bioinformatics: clustering, trajectory, cell communication.               |
| [scrna-qc](skills/scrna-qc/)                                                   | Single-cell RNA-seq quality control: doublet removal, ambient RNA, filtering thresholds.      |
| [compbioagent-explorer](skills/compbioagent-explorer/)                         | Computational biology exploration agent for multi-omics dataset analysis.                     |
| [simo-multiomics-integration-agent](skills/simo-multiomics-integration-agent/) | Single-cell multi-omics integration with SIMO/MOFA+ for joint embedding.                      |
| [epigenomics-methylgpt-agent](skills/epigenomics-methylgpt-agent/)             | Epigenomics and DNA methylation analysis with MethylGPT-inspired approaches.                  |
| [biomaster-workflows](skills/biomaster-workflows/)                             | BioMaster workflow orchestration for end-to-end bioinformatics analyses.                      |

---

### Drug Discovery & Design (BioOS)

| Skill                                                                    | Description                                                                                     |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [agentd-drug-discovery](skills/agentd-drug-discovery/)                   | AgentD autonomous drug discovery: target identification, hit finding, ADMET optimization.       |
| [chematagent-drug-discovery](skills/chematagent-drug-discovery/)         | CheMatAgent: chemistry-aware drug design with retrosynthesis and property optimization.         |
| [chemcrow-drug-discovery](skills/chemcrow-drug-discovery/)               | ChemCrow drug discovery toolkit: web search, Python, chemical tools integration.                |
| [medea-therapeutic-discovery](skills/medea-therapeutic-discovery/)       | MEDEA therapeutic discovery: multimodal evidence aggregation for target-disease validation.     |
| [molecule-evolution-agent](skills/molecule-evolution-agent/)             | Directed molecular evolution: generative models for compound optimization and library design.   |
| [molecular-glue-discovery-agent](skills/molecular-glue-discovery-agent/) | Molecular glue discovery: induced proximity degraders and ternary complex stabilizers.          |
| [protac-design-agent](skills/protac-design-agent/)                       | PROTAC design: E3 ligase ligand selection, linker optimization, ternary complex modeling.       |
| [tpd-ternary-complex-agent](skills/tpd-ternary-complex-agent/)           | Targeted protein degradation ternary complex modeling and cooperativity prediction.             |
| [mage-antibody-generator](skills/mage-antibody-generator/)               | MAGE antibody generator: sequence design, humanization, affinity maturation.                    |
| [antibody-design-agent](skills/antibody-design-agent/)                   | Antibody design: epitope mapping, CDR engineering, bispecific construction.                     |
| [aav-vector-design-agent](skills/aav-vector-design-agent/)               | AAV vector design: capsid selection, promoter optimization, payload capacity.                   |
| [protein-structure-prediction](skills/protein-structure-prediction/)     | Protein structure prediction with AlphaFold3, ESMFold, or Boltz with comparison.                |
| [crispr-guide-design](skills/crispr-guide-design/)                       | CRISPR guide RNA design with on-target scoring and off-target minimization.                     |
| [crispr-offtarget-predictor](skills/crispr-offtarget-predictor/)         | Predict CRISPR Cas9/Cas12 off-target sites genome-wide with CRISPOR/Cas-OFFinder.               |
| [chemical-property-lookup](skills/chemical-property-lookup/)             | Look up chemical properties from PubChem, ChEMBL, DrugBank by name/SMILES.                      |
| [chemistry-agent](skills/chemistry-agent/)                               | General chemistry agent for synthesis planning, reaction prediction, and property calculation.  |
| [cryoem-ai-drug-design-agent](skills/cryoem-ai-drug-design-agent/)       | AI-guided drug design from cryo-EM structures: binding site analysis and docking.               |
| [time-resolved-cryoem-agent](skills/time-resolved-cryoem-agent/)         | Time-resolved cryo-EM analysis for dynamic structural biology.                                  |
| [cnv-caller-agent](skills/cnv-caller-agent/)                             | Specialized CNV detection agent integrating multiple callers with ensemble scoring.             |
| [popeve-variant-predictor-agent](skills/popeve-variant-predictor-agent/) | Variant pathogenicity prediction using EVE population-based evolutionary models.                |
| [varcadd-pathogenicity](skills/varcadd-pathogenicity/)                   | VARCADD pathogenicity scoring for coding variants from structure and evolution.                 |
| [variant-interpretation-acmg](skills/variant-interpretation-acmg/)       | ACMG/AMP variant interpretation with evidence-based classification framework.                   |
| [gene-panel-design-agent](skills/gene-panel-design-agent/)               | Design targeted gene panels for clinical or research sequencing applications.                   |
| [pharmacogenomics-agent](skills/pharmacogenomics-agent/)                 | Pharmacogenomics analysis: variant-drug interaction prediction and dosing recommendations.      |
| [multi-ancestry-prs-agent](skills/multi-ancestry-prs-agent/)             | Multi-ancestry polygenic risk score computation with ancestry-specific weighting.               |
| [prs-net-deep-learning-agent](skills/prs-net-deep-learning-agent/)       | Deep learning PRS prediction with PRSnet for complex traits.                                    |
| [cellfree-rna-agent](skills/cellfree-rna-agent/)                         | Cell-free RNA analysis: plasma cfRNA profiling for liquid biopsy diagnostics.                   |
| [long-read-sequencing-agent](skills/long-read-sequencing-agent/)         | Long-read sequencing analysis: SV calling, methylation, isoform discovery, assembly.            |
| [bayesian-optimizer](skills/bayesian-optimizer/)                         | Bayesian optimization for experimental design and hyperparameter tuning in biomedical research. |

---

### Clinical AI & Healthcare (BioOS)

| Skill                                                                  | Description                                                                                        |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| [chatehr-clinician-assistant](skills/chatehr-clinician-assistant/)     | EHR clinical assistant: note summarization, structured data extraction, clinical decision support. |
| [clinical-note-summarization](skills/clinical-note-summarization/)     | Summarize clinical notes into structured SOAP format with key findings.                            |
| [clinical-nlp-extractor](skills/clinical-nlp-extractor/)               | Extract clinical entities (diagnoses, medications, procedures) from unstructured text.             |
| [ehr-fhir-integration](skills/ehr-fhir-integration/)                   | EHR-FHIR integration: HL7 FHIR resource creation, querying, and workflow automation.               |
| [fhir-development](skills/fhir-development/)                           | FHIR API development: build SMART on FHIR apps and FHIR resource endpoints.                        |
| [digital-twin-clinical-agent](skills/digital-twin-clinical-agent/)     | Create patient digital twins for treatment simulation and outcome prediction.                      |
| [trial-eligibility-agent](skills/trial-eligibility-agent/)             | Assess patient eligibility for clinical trials from EHR data and trial criteria.                   |
| [trialgpt-matching](skills/trialgpt-matching/)                         | TrialGPT patient-to-trial matching with eligibility assessment from clinical notes.                |
| [wearable-analysis-agent](skills/wearable-analysis-agent/)             | Analyze wearable sensor data: activity, sleep, HRV, ECG for health monitoring.                     |
| [multimodal-medical-imaging](skills/multimodal-medical-imaging/)       | Multimodal medical imaging analysis: CT, MRI, PET fusion and segmentation.                         |
| [prior-auth-coworker](skills/prior-auth-coworker/)                     | Prior authorization workflow assistant for insurance approval processes.                           |
| [care-coordination](skills/care-coordination/)                         | Care coordination agent: multi-disciplinary team communication and care plan management.           |
| [claims-appeals](skills/claims-appeals/)                               | Insurance claims appeals: documentation preparation and denial reasoning analysis.                 |
| [lab-results](skills/lab-results/)                                     | Lab result interpretation: reference ranges, trend analysis, critical value alerts.                |
| [drug-interaction-checker](skills/drug-interaction-checker/)           | Check drug-drug interactions from patient medication lists with severity scoring.                  |
| [regulatory-drafter](skills/regulatory-drafter/)                       | Draft regulatory submissions: FDA, EMA, ICH document preparation.                                  |
| [regulatory-drafting](skills/regulatory-drafting/)                     | Regulatory writing and document structuring for medical device/drug submissions.                   |
| [biomedical-data-analysis](skills/biomedical-data-analysis/)           | Comprehensive biomedical data analysis: statistics, visualization, and interpretation.             |
| [data-visualization-biomedical](skills/data-visualization-biomedical/) | Biomedical-specific data visualization: clinical trial plots, survival curves, forest plots.       |

---

### Research Infrastructure & Agents (BioOS)

| Skill                                                                | Description                                                                                                                       |
| -------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| [biomni-general-agent](skills/biomni-general-agent/)                 | BioMni general biomedical agent for flexible multi-step research tasks.                                                           |
| [biomni-research-agent](skills/biomni-research-agent/)               | BioMni research-focused agent with literature, database, and analysis integration.                                                |
| [biokernel](skills/biokernel/)                                       | BioKernel: unified computational kernel for bioinformatics tool orchestration.                                                    |
| [biomaster-workflows](skills/biomaster-workflows/)                   | BioMaster workflow orchestration for complex multi-step bioinformatics analyses.                                                  |
| [biomcp-server](skills/biomcp-server/)                               | BioMCP: Model Context Protocol server for bioinformatics tool access.                                                             |
| [mcpmed-bioinformatics-server](skills/mcpmed-bioinformatics-server/) | MCP server providing medical bioinformatics tool access to agents.                                                                |
| [kragen-knowledge-graph](skills/kragen-knowledge-graph/)             | KRAGEN knowledge graph for biomedical entity relationships and reasoning.                                                         |
| [leads-literature-mining](skills/leads-literature-mining/)           | LEADS literature mining: automated extraction of biological findings from papers.                                                 |
| [knowledge-synthesis](skills/knowledge-synthesis/)                   | Synthesize knowledge from multiple biomedical sources into structured summaries.                                                  |
| [deep-research-swarm](skills/deep-research-swarm/)                   | Multi-agent swarm for deep scientific research with parallel literature synthesis.                                                |
| [research-literature](skills/research-literature/)                   | Research literature management: search, organize, and synthesize scientific papers.                                               |
| [search-strategy](skills/search-strategy/)                           | Design systematic search strategies for scientific literature and databases.                                                      |
| [scientific-manuscript](skills/scientific-manuscript/)               | Scientific manuscript writing and revision with journal-specific formatting.                                                      |
| [cellular-senescence-agent](skills/cellular-senescence-agent/)       | Cellular senescence analysis: marker scoring, SASP profiling, tissue aging assessment.                                            |
| [ngs-analysis](skills/ngs-analysis/)                                 | Next-generation sequencing data analysis orchestration and QC.                                                                    |
| [opentrons-protocol-agent](skills/opentrons-protocol-agent/)         | Opentrons liquid handler protocol design for automated lab workflows.                                                             |
| [virtual-lab-agent](skills/virtual-lab-agent/)                       | Virtual lab agent for in silico experiment simulation and protocol optimization.                                                  |
| [data-visualization-expert](skills/data-visualization-expert/)       | Expert data visualization for complex scientific and clinical datasets.                                                           |
| [lobster-bioinformatics](skills/lobster-bioinformatics/)             | Run bioinformatics analyses via Lobster AI: scRNA-seq, bulk RNA-seq, literature mining, dataset discovery, QC, and visualization. |

---

### Additional Scientific Tools

| Skill                                            | Description                                                                                                                          |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| [pymoo](skills/pymoo/)                           | Multi-objective optimization with PYMOO. Drug design parameter optimization, Pareto front analysis, evolutionary algorithms.         |
| [markitdown](skills/markitdown/)                 | Convert documents (PDF, DOCX, PPTX, HTML, images) to Markdown for processing and analysis.                                           |
| [perplexity-search](skills/perplexity-search/)   | AI-powered search via Perplexity for real-time scientific information retrieval.                                                     |
| [geopandas](skills/geopandas/)                   | Geospatial data analysis with GeoPandas. Epidemiology mapping, disease distribution, spatial health analytics.                       |
| [hypogenic](skills/hypogenic/)                   | Automated hypothesis generation and testing on tabular datasets. Combine literature insights with data-driven hypothesis validation. |
| [pdf-processing](skills/pdf-processing/)         | Advanced PDF processing: text extraction, table parsing, annotation, form filling.                                                   |
| [pdf-processing-pro](skills/pdf-processing-pro/) | Professional PDF processing with enhanced OCR, multi-column layout handling, and batch processing.                                   |
| [pdf-anthropic](skills/pdf-anthropic/)           | Anthropic-optimized PDF analysis for scientific and medical document comprehension.                                                  |
| [xlsx-official](skills/xlsx-official/)           | Official Excel/XLSX skill for spreadsheet creation, analysis, and data management.                                                   |
| [docx-official](skills/docx-official/)           | Official Word/DOCX skill for document creation, editing, and formatting.                                                             |
| [pptx-official](skills/pptx-official/)           | Official PowerPoint/PPTX skill for presentation creation and editing.                                                                |

---

### Computational Simulation & Ontology (HeshamFS/materials-simulation-skills)

| Skill                                                            | Description                                                                                                   |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| [ontology-validator](skills/ontology-validator/)                 | Validate biomedical ontology structures and term relationships (HPO, GO, MeSH, SNOMED, OBO).                  |
| [ontology-explorer](skills/ontology-explorer/)                   | Navigate and query biomedical ontologies: term hierarchies, annotations, cross-references.                    |
| [ontology-mapper](skills/ontology-mapper/)                       | Map between biomedical ontologies: HPO↔OMIM, GO↔UniProt, disease↔phenotype cross-ontology.                    |
| [slurm-job-script-generator](skills/slurm-job-script-generator/) | Generate SLURM sbatch scripts for HPC genomics/bioinformatics pipeline jobs with optimized resource requests. |
| [numerical-integration](skills/numerical-integration/)           | Select and configure ODE/PDE time integration for biological model simulation (stiff systems, IMEX).          |
| [nonlinear-solvers](skills/nonlinear-solvers/)                   | Configure nonlinear solvers for biological network optimization, parameter fitting, FBA.                      |
| [parameter-optimization](skills/parameter-optimization/)         | Design of experiments, sensitivity analysis, Bayesian optimization for biological model calibration.          |
| [linear-solvers](skills/linear-solvers/)                         | Select linear solvers for large-scale biological network and metabolic model computations.                    |
| [numerical-stability](skills/numerical-stability/)               | Analyze numerical stability for time-dependent biological simulations (CFL criteria, stiffness).              |
| [simulation-orchestrator](skills/simulation-orchestrator/)       | Orchestrate multi-simulation campaigns: parameter sweeps, batch jobs, result aggregation.                     |
| [simulation-validator](skills/simulation-validator/)             | Validate simulations: pre-flight checks, runtime monitoring, convergence, NaN/Inf detection.                  |
| [convergence-study](skills/convergence-study/)                   | Spatial/temporal convergence analysis with Richardson extrapolation for simulation verification.              |
| [post-processing](skills/post-processing/)                       | Extract, analyze, and visualize simulation output data: time series, field profiles, statistics.              |
| [performance-profiling](skills/performance-profiling/)           | Identify computational bottlenecks, analyze scaling behavior, optimize HPC simulation jobs.                   |
| [differentiation-schemes](skills/differentiation-schemes/)       | Select finite difference/volume/spectral schemes for PDE discretization in biological models.                 |
| [time-stepping](skills/time-stepping/)                           | Adaptive time-step control for biological dynamics: CFL constraints, checkpoint scheduling.                   |
| [mesh-generation](skills/mesh-generation/)                       | Mesh generation for numerical simulations: resolution, quality metrics, adaptive refinement.                  |

---

### Developer Workflow Skills (obra/superpowers)

| Skill                                                                    | Description                                                                                   |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| [test-driven-development](skills/test-driven-development/)               | TDD workflow: write tests before implementation, red-green-refactor cycle for reliable code.  |
| [systematic-debugging](skills/systematic-debugging/)                     | Structured debugging approach: hypothesis formation, evidence gathering, root cause analysis. |
| [dispatching-parallel-agents](skills/dispatching-parallel-agents/)       | Orchestrate parallel subagents for independent tasks to maximize throughput.                  |
| [writing-plans](skills/writing-plans/)                                   | Write structured implementation plans before touching code for complex multi-step tasks.      |
| [executing-plans](skills/executing-plans/)                               | Execute written implementation plans with review checkpoints in isolated sessions.            |
| [brainstorming](skills/brainstorming/)                                   | Structured creative exploration of requirements and design before implementation.             |
| [writing-skills](skills/writing-skills/)                                 | Create and verify new SKILL.md skills with proper format and deployment validation.           |
| [verification-before-completion](skills/verification-before-completion/) | Run verification commands and confirm outputs before claiming work is complete.               |
| [requesting-code-review](skills/requesting-code-review/)                 | Structure code review requests with context, changes summary, and specific questions.         |
| [receiving-code-review](skills/receiving-code-review/)                   | Process code review feedback with technical rigor rather than blind acceptance.               |
| [subagent-driven-development](skills/subagent-driven-development/)       | Break development tasks into subtasks for parallel subagent execution.                        |
| [using-git-worktrees](skills/using-git-worktrees/)                       | Create isolated git worktrees for feature work and plan execution.                            |
| [finishing-a-development-branch](skills/finishing-a-development-branch/) | Complete development branches: merge, PR, or cleanup with structured decision options.        |
| [using-superpowers](skills/using-superpowers/)                           | Meta-skill: discover and use available skills for any task at conversation start.             |

---

## Newly Added Skills (2026-08 Merge)

### pre-existing

| Skill | Description |
| --- | --- |
| [21-cfr-part-11](skills/21-cfr-part-11/) |  |
| [academic-literature-search](skills/academic-literature-search/) |  |
| [activitypub-testing](skills/activitypub-testing/) | Testing patterns for PHPUnit and Playwright E2E tests. |
| [add-uint-support](skills/add-uint-support/) | Add unsigned integer (uint) type support to PyTorch operators by updating AT_DISPATCH macros. |
| [affinity-proteomics](skills/affinity-proteomics/) | Unified analysis pipeline for affinity-based proteomics platforms — Olink (PEA, NPX) and SomaLogic SomaScan (SOMAmer, |
| [Agent-Development](skills/Agent-Development/) | This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatter", "when to use… |
| [AgentDB-Advanced-Features](skills/AgentDB-Advanced-Features/) | Master advanced AgentDB features including QUIC synchronization, multi-database management, custom distance metrics, hybrid search, and… |
| [AgentDB-Learning-Plugins](skills/AgentDB-Learning-Plugins/) | Create and train AI learning plugins with AgentDB's 9 reinforcement learning algorithms. |
| [AgentDB-Memory-Patterns](skills/AgentDB-Memory-Patterns/) | Implement persistent memory patterns for AI agents using AgentDB. |
| [AgentDB-Performance-Optimization](skills/AgentDB-Performance-Optimization/) | Optimize AgentDB performance with quantization (4-32x memory reduction), HNSW indexing (150x faster search), caching, and batch operations. |
| [AgentDB-Vector-Search](skills/AgentDB-Vector-Search/) | Implement semantic vector search with AgentDB for intelligent document retrieval, similarity matching, and context-aware querying. |
| [agile-product-owner](skills/agile-product-owner/) | Agile product ownership toolkit for Senior Product Owner including INVEST-compliant user story generation, sprint planning, backlog… |
| [ai-llm-engineering](skills/ai-llm-engineering/) | | |
| [ai-multimodal](skills/ai-multimodal/) | Process and generate multimedia content using Google Gemini API. |
| [alex-hormozi-pitch](skills/alex-hormozi-pitch/) | Create irresistible offers and pitches using Alex Hormozi's methodology from $100M Offers. |
| [algorithmic-art](skills/algorithmic-art/) | Creating algorithmic art using p5.js with seeded randomness and interactive parameter exploration. |
| [All-Traditions-Speaking-as-One](skills/All-Traditions-Speaking-as-One/) | Deploy universal wisdom voices from all traditions simultaneously - Hindu, Buddhist, Taoist, Abrahamic, Indigenous, Scientific - revealing… |
| [analytical-method-validation](skills/analytical-method-validation/) | Plan, execute, and document validation, verification, and transfer of analytical procedures under the governing framework - ICH Q2(R2) and… |
| [analyze-fasta](skills/analyze-fasta/) | Analyze a single FASTA file (nucleotide or protein), compute sequence-level metrics (GC, ORFs, MW, pI, GRAVY, secondary-structure… |
| [analyze-lab-video-cell-behavior](skills/analyze-lab-video-cell-behavior/) | Automated cell behavior analysis from microscopy or XR lab recordings. |
| [Analyzing-AgentScope-Library](skills/Analyzing-AgentScope-Library/) | This skill provides a way to retrieve information from the AgentScope library for analysis and decision-making. |
| [analyzing-financial-statements](skills/analyzing-financial-statements/) | This skill calculates key financial ratios and metrics from financial statement data for investment analysis |
| [ancestry-risk-profiler](skills/ancestry-risk-profiler/) | >- |
| [andrew-kane-gem-writer](skills/andrew-kane-gem-writer/) | Write Ruby gems following Andrew Kane's proven patterns and philosophy. |
| [angular-migration](skills/angular-migration/) | Migrate from AngularJS to Angular using hybrid mode, incremental component rewriting, and dependency injection updates. |
| [api-design-principles](skills/api-design-principles/) | Master REST and GraphQL API design principles to build intuitive, scalable, and maintainable APIs that delight developers. |
| [api-test-generator](skills/api-test-generator/) | Генерация полных Python pytest тестов для REST API эндпоинтов с валидацией схемы. |
| [applying-brand-guidelines](skills/applying-brand-guidelines/) | This skill applies consistent corporate branding and styling to all generated documents including colors, fonts, layouts, and messaging |
| [arbor](skills/arbor/) | Autonomously improve a real artifact (code, training recipe, agent harness, data pipeline, prompt) against an objective and an evaluator,… |
| [archaic-introgression](skills/archaic-introgression/) | Detect Neanderthal and Denisovan introgression segments from modern human genomes |
| [architecture-patterns](skills/architecture-patterns/) | Implement proven backend architecture patterns including Clean Architecture, Hexagonal Architecture, and Domain-Driven Design. |
| [archon](skills/archon/) | Interactive Archon integration for knowledge base and project management via REST API. |
| [article-data-fetcher](skills/article-data-fetcher/) | >- |
| [article-writing](skills/article-writing/) | Write articles, guides, blog posts, tutorials, newsletter issues, and other long-form content in a distinctive voice derived from supplied… |
| [artifacts-builder](skills/artifacts-builder/) | Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind… |
| [astropy](skills/astropy/) | Core Python library for astronomy and astrophysics workflows that need Astropy APIs, including units/quantities, coordinates, FITS I/O,… |
| [async-python-patterns](skills/async-python-patterns/) | Master Python asyncio, concurrent programming, and async/await patterns for high-performance applications. |
| [at-dispatch-v2](skills/at-dispatch-v2/) | Convert PyTorch AT_DISPATCH macros to AT_DISPATCH_V2 format in ATen C++ code. |
| [audit-logging](skills/audit-logging/) |  |
| [auth-implementation-patterns](skills/auth-implementation-patterns/) | Master authentication and authorization patterns including JWT, OAuth2, session management, and RBAC to build secure, scalable access… |
| [authentication](skills/authentication/) |  |
| [automated-testing](skills/automated-testing/) |  |
| [autoskill](skills/autoskill/) | Observe the user's screen via screenpipe, detect repeated research workflows, match them against existing scientific-agent-skills, and… |
| [Awakening-Stage-Recognition](skills/Awakening-Stage-Recognition/) | Recognize which awakening stage consciousness is navigating through. |
| [aws-cdk-development](skills/aws-cdk-development/) | AWS Cloud Development Kit (CDK) expert for building cloud infrastructure with TypeScript/Python. |
| [aws-cost-operations](skills/aws-cost-operations/) | This skill provides AWS cost optimization, monitoring, and operational best practices with integrated MCP servers for billing analysis,… |
| [aws-serverless-eda](skills/aws-serverless-eda/) | AWS serverless and event-driven architecture expert based on Well-Architected Framework. |
| [aws-skills](skills/aws-skills/) | Collection of AWS development skills covering CDK infrastructure as code, cost optimization, and serverless/event-driven architectures with… |
| [backend-ai-guide](skills/backend-ai-guide/) | | |
| [backend-dev-guidelines](skills/backend-dev-guidelines/) | Comprehensive backend development guide for Langfuse's Next.js 14/tRPC/Express/TypeScript monorepo. |
| [Backend-Migration-Standards](skills/Backend-Migration-Standards/) | Create and manage database migrations with reversible changes, proper naming conventions, and zero-downtime deployment strategies. |
| [Backend-Models-Standards](skills/Backend-Models-Standards/) | Define database models with clear naming, appropriate data types, constraints, relationships, and validation at multiple layers. |
| [bap-identity](skills/bap-identity/) | Manage BAP (Bitcoin Attestation Protocol) identity files using bap-cli. |
| [bash-defensive-patterns](skills/bash-defensive-patterns/) | Master defensive Bash programming techniques for production-grade scripts. |
| [bats-testing-patterns](skills/bats-testing-patterns/) | Master Bash Automated Testing System (Bats) for comprehensive shell script testing. |
| [bd-issue-tracking](skills/bd-issue-tracking/) | Track complex, multi-session work with dependency graphs using bd (beads) issue tracker. |
| [better-auth](skills/better-auth/) | Implement authentication and authorization with Better Auth - a framework-agnostic TypeScript authentication framework. |
| [bgpt-mcp](skills/bgpt-mcp/) | Search scientific papers via the BGPT MCP server and retrieve structured experimental data — methods, results, |
| [bids](skills/bids/) | > |
| [bigquery-public](skills/bigquery-public/) | Run read-only SQL against BigQuery public datasets with local result capture, cost safeguards, and reproducibility |
| [billing-automation](skills/billing-automation/) | Build automated billing systems for recurring payments, invoicing, subscription lifecycle, and dunning management. |
| [bio-alignment-amplicon-clipping](skills/bio-alignment-amplicon-clipping/) | Trim PCR primers from aligned reads in amplicon-panel BAMs using samtools ampliconclip. |
| [bio-alignment-multiple](skills/bio-alignment-multiple/) | Perform multiple sequence alignment using MAFFT, MUSCLE5, ClustalOmega, or T-Coffee. |
| [bio-alignment-structural](skills/bio-alignment-structural/) | Align protein structures using Foldseek 3Di, TM-align, US-align, DALI, or Foldmason for structural MSA. |
| [bio-alignment-trimming](skills/bio-alignment-trimming/) | Trim multiple sequence alignments using ClipKIT, trimAl, BMGE, Divvier, or HMMcleaner with mode selection guidance per downstream goal. |
| [bio-analytical-validation](skills/bio-analytical-validation/) | Treats a ctDNA assay as a molecule-counting experiment at the Poisson edge and builds its analytical-validation case the… |
| [bio-atac-seq-allele-specific-accessibility](skills/bio-atac-seq-allele-specific-accessibility/) | Detect allele-specific chromatin accessibility from ATAC-seq using WASP, GATK ASEReadCounter, or RASQUAL. |
| [bio-atac-seq-co-accessibility](skills/bio-atac-seq-co-accessibility/) | Infer cis-regulatory connections (peak-to-peak co-accessibility) from scATAC-seq using Cicero, ArchR getCoAccessibility, or SCENIC+. |
| [bio-atac-seq-consensus-peakset](skills/bio-atac-seq-consensus-peakset/) | Build a differential-ready consensus peakset from per-replicate ATAC-seq peaks using iterative overlap removal, fixed-width re-centering,… |
| [bio-atac-seq-deep-learning-atac](skills/bio-atac-seq-deep-learning-atac/) | Sequence-based deep learning for ATAC-seq using chromBPNet, BPNet, scBasset, or Enformer. |
| [bio-atac-seq-enhancer-gene-linking](skills/bio-atac-seq-enhancer-gene-linking/) | Predict enhancer-gene regulatory connections from ATAC-seq using ABC, ENCODE-rE2G, HiChIP, or Cicero. |
| [bio-atac-seq-single-cell-atac](skills/bio-atac-seq-single-cell-atac/) | Process and analyze single-cell ATAC-seq data with Signac, ArchR, SnapATAC2, or Cell Ranger ATAC. |
| [bio-bam-statistics](skills/bio-bam-statistics/) | Generate alignment statistics using samtools flagstat, stats, depth, coverage, and mosdepth. |
| [bio-biomart-queries](skills/bio-biomart-queries/) | Bulk-query Ensembl BioMart (and other BioMart instances) for cross-database ID mapping, gene/transcript/exon coordinates, and ortholog… |
| [bio-causal-genomics-effector-gene-prioritization](skills/bio-causal-genomics-effector-gene-prioritization/) | Maps GWAS-implicated loci to candidate effector (causal) genes by integrating variant-to-gene (V2G) features via Open Targets L2G (Mountjoy… |
| [bio-causal-genomics-genetic-correlation](skills/bio-causal-genomics-genetic-correlation/) | Estimates bivariate genetic correlation (rg) between traits from GWAS summary statistics or individual-level genotypes using cross-trait… |
| [bio-causal-genomics-genomic-sem](skills/bio-causal-genomics-genomic-sem/) | Fits structural equation models to GWAS summary statistics using GenomicSEM (Grotzinger 2019), including common-factor models, confirmatory… |
| [bio-causal-genomics-heritability-partitioning](skills/bio-causal-genomics-heritability-partitioning/) | Estimates SNP heritability and partitions it across functional annotations, cell types, and loci from GWAS summary statistics or… |
| [bio-causal-genomics-proteome-mr-drug-target](skills/bio-causal-genomics-proteome-mr-drug-target/) | Runs cis-pQTL Mendelian randomization for drug-target validation using UKB-PPP (Olink), deCODE (SomaScan), Fenland, INTERVAL, ARIC, and… |
| [bio-causal-genomics-transcriptome-wide-association](skills/bio-causal-genomics-transcriptome-wide-association/) | Performs gene-level association from GWAS summary statistics via genetically predicted tissue expression using FUSION, PrediXcan,… |
| [bio-chipseq-allele-specific-binding](skills/bio-chipseq-allele-specific-binding/) | Detects allele-specific transcription factor or histone modification binding from heterozygous-variant ChIP-seq using WASP (reference-bias… |
| [bio-chipseq-chip-deep-learning](skills/bio-chipseq-chip-deep-learning/) | Trains and applies base-resolution deep learning models on ChIP-seq / ChIP-nexus / CUT&RUN data. |
| [bio-chipseq-chromatin-state-segmentation](skills/bio-chipseq-chromatin-state-segmentation/) | Segments the genome into chromatin states from combinatorial histone modification and chromatin factor ChIP-seq data. |
| [bio-chipseq-cut-and-run-tag](skills/bio-chipseq-cut-and-run-tag/) | Analyzes CUT&RUN (Skene Henikoff 2017) and CUT&Tag (Kaya-Okur 2019) chromatin profiling data. |
| [bio-chipseq-spike-in-normalization](skills/bio-chipseq-spike-in-normalization/) | Normalizes ChIP-seq data using exogenous spike-in (ChIP-Rx with Drosophila chromatin per Orlando 2014 / Egan 2016; E. |
| [bio-clinical-biostatistics-adaptive-designs](skills/bio-clinical-biostatistics-adaptive-designs/) | Designs adaptive clinical trials including group-sequential (O'Brien-Fleming, Pocock, Lan-DeMets spending), sample-size re-estimation… |
| [bio-clinical-biostatistics-bayesian-trials](skills/bio-clinical-biostatistics-bayesian-trials/) | Designs Bayesian clinical trials including Phase I dose-finding (BOIN, CRM, EWOC, mTPI-2), meta-analytic-predictive (MAP) priors with… |
| [bio-clinical-biostatistics-categorical-tests](skills/bio-clinical-biostatistics-categorical-tests/) | Tests associations between categorical variables in clinical data using chi-square, Fisher's exact, Boschloo, Cochran-Mantel-Haenszel, and… |
| [bio-clinical-biostatistics-cdisc-data](skills/bio-clinical-biostatistics-cdisc-data/) | Reads, validates, and prepares CDISC SDTM and ADaM clinical trial data for analysis. |
| [bio-clinical-biostatistics-effect-measures](skills/bio-clinical-biostatistics-effect-measures/) | Computes and interprets treatment effect measures (OR, RR, RD, HR, NNT) with calibrated confidence intervals (Wilson, Newcombe,… |
| [bio-clinical-biostatistics-logistic-regression](skills/bio-clinical-biostatistics-logistic-regression/) | Performs logistic regression for clinical trial outcomes (binary, ordinal, multinomial) with marginal-vs-conditional estimand reporting per… |
| [bio-clinical-biostatistics-missing-data](skills/bio-clinical-biostatistics-missing-data/) | Implements missing-data sensitivity analyses for confirmatory clinical trials including MMRM under MAR (with Kenward-Roger correction),… |
| [bio-clinical-biostatistics-multiplicity-graphical](skills/bio-clinical-biostatistics-multiplicity-graphical/) | Implements multiplicity control for confirmatory clinical trials using graphical procedures (Bretz-Maurer-Hommel), gatekeeping (parallel,… |
| [bio-clinical-biostatistics-power-sample-size](skills/bio-clinical-biostatistics-power-sample-size/) | Computes sample size and power for clinical trials including continuous, binary, and time-to-event endpoints; superiority, non-inferiority,… |
| [bio-clinical-biostatistics-subgroup-analysis](skills/bio-clinical-biostatistics-subgroup-analysis/) | Performs subgroup and heterogeneous treatment effect (HTE) analyses for clinical trials. |
| [bio-clinical-biostatistics-survival-analysis](skills/bio-clinical-biostatistics-survival-analysis/) | Performs time-to-event analysis for clinical trials including Cox proportional hazards regression with PH diagnostics, restricted mean… |
| [bio-clinical-biostatistics-trial-reporting](skills/bio-clinical-biostatistics-trial-reporting/) | Prepares statistical reports for clinical trials following CONSORT 2025, SPIRIT 2025, ICH E9(R1) estimands, and FDA 2023 covariate… |
| [bio-clinical-databases-acmg-classification](skills/bio-clinical-databases-acmg-classification/) | Applies ACMG/AMP 2015 framework with ClinGen SVI specifications, Tavtigian 2018/2020 Bayesian point system, Abou Tayoun 2018 PVS1 decision… |
| [bio-clinical-databases-msi-detection](skills/bio-clinical-databases-msi-detection/) | Calls microsatellite instability from WES/WGS/targeted-panel with MSIsensor, MSIsensor-pro, MSIsensor-ct (panel-aware), mSINGS, and MANTIS… |
| [bio-clip-seq-ago-clip-mirna-targets](skills/bio-clip-seq-ago-clip-mirna-targets/) | Identify direct miRNA-target interactions from AGO HITS-CLIP, AGO-CLEAR-CLIP (chimeric reads), HEAP (Halo-Ago2 mouse), chimeric eCLIP /… |
| [bio-clip-seq-clip-deep-learning](skills/bio-clip-seq-clip-deep-learning/) | Predict RBP binding from RNA sequence using deep learning models (RBPNet sequence-to-signal, RNAProt RNN, GraphProt2 GCN with structure,… |
| [bio-clip-seq-clip-qc](skills/bio-clip-seq-clip-qc/) | Comprehensive quality control for CLIP-seq libraries (eCLIP, iCLIP, iCLIP2, PAR-CLIP) covering library complexity (preseq), FRiP, IDR… |
| [bio-clip-seq-crosslink-site-detection](skills/bio-clip-seq-crosslink-site-detection/) | Detect single-nucleotide crosslink (CL) sites in CLIP-seq data using truncation patterns (iCLIP/eCLIP CITS), crosslink-induced mutations… |
| [bio-clip-seq-differential-clip](skills/bio-clip-seq-differential-clip/) | Identify differentially bound regions across CLIP-seq conditions (knockdown vs control, treatment vs vehicle, disease vs healthy) using… |
| [bio-clip-seq-m6a-clip](skills/bio-clip-seq-m6a-clip/) | Map N6-methyladenosine (m6A) RNA modifications at single-nucleotide resolution using miCLIP (Linder 2015), miCLIP2 + m6Aboost machine… |
| [bio-clip-seq-stamp-antibody-free](skills/bio-clip-seq-stamp-antibody-free/) | Profiles RNA-binding protein targets without antibody or UV crosslinking using STAMP (APOBEC1-RBP fusion, C-to-U editing), scSTAMP… |
| [bio-comparative-genomics-comparative-annotation-projection](skills/bio-comparative-genomics-comparative-annotation-projection/) | Project gene annotations across genomes using TOGA (Kirilenko 2023 whole-genome-alignment chain-based projection with intactness… |
| [bio-comparative-genomics-gene-family-evolution](skills/bio-comparative-genomics-gene-family-evolution/) | Model gene-family birth-death dynamics across a species tree using CAFE5 (Mendes et al 2020 Bioinformatics 36:5516 gamma-distributed rate… |
| [bio-comparative-genomics-gene-tree-species-tree-reconciliation](skills/bio-comparative-genomics-gene-tree-species-tree-reconciliation/) | Reconcile gene trees against a species tree under probabilistic models of duplication, transfer, and loss (DTL) using ALE (Szöllősi 2013… |
| [bio-comparative-genomics-genome-distance-and-species-delineation](skills/bio-comparative-genomics-genome-distance-and-species-delineation/) | Compute genome-to-genome distances (ANI, AAI, dDDH, k-mer Mash) and assign taxonomic classifications using skani (Shaw 2023), FastANI (Jain… |
| [bio-comparative-genomics-introgression-detection](skills/bio-comparative-genomics-introgression-detection/) | Detect introgression and admixture between species or populations using Dsuite (Malinsky 2021 fast D-statistics), Patterson's D / ABBA-BABA… |
| [bio-comparative-genomics-pangenome-analysis](skills/bio-comparative-genomics-pangenome-analysis/) | Build and analyze pangenomes for prokaryotes (Panaroo, PPanGGOLiN, PEPPAN, GET_HOMOLOGUES, anvi'o pangenomics) and eukaryotes… |
| [bio-comparative-genomics-whole-genome-alignment](skills/bio-comparative-genomics-whole-genome-alignment/) | Build whole-genome alignments using Progressive Cactus (Armstrong 2020 reference-free clade-level WGA), Minigraph-Cactus (Hickey 2024… |
| [bio-comparative-genomics-whole-genome-duplication](skills/bio-comparative-genomics-whole-genome-duplication/) | Detect, date, and contextualize whole-genome duplication (WGD / paleopolyploidy) events using wgd v2 (Chen et al 2024), KsRates (Sensalari… |
| [bio-conformer-generation](skills/bio-conformer-generation/) | Generates 3D conformer ensembles using RDKit ETKDGv3 with knowledge-enhanced distance geometry, MMFF94/UFF force-field optimization, CREST… |
| [bio-consensus-sequences](skills/bio-consensus-sequences/) | Generate consensus FASTA sequences by applying VCF variants onto a reference with bcftools consensus, or build viral/amplicon consensus… |
| [bio-copy-number-allele-specific-copy-number](skills/bio-copy-number-allele-specific-copy-number/) | Infer integer allele-specific copy number, tumor purity, and ploidy from tumor sequencing by jointly modeling read depth (logR) and… |
| [bio-copy-number-copy-ratio-segmentation](skills/bio-copy-number-copy-ratio-segmentation/) | Normalize read-depth copy-ratio profiles and segment them into copy-number regions using circular binary segmentation (CBS, DNAcopy),… |
| [bio-copy-number-focal-amplification-ecdna](skills/bio-copy-number-focal-amplification-ecdna/) | Resolve the architecture of focal oncogene amplifications — extrachromosomal DNA (ecDNA), breakage-fusion-bridge (BFB) cycles,… |
| [bio-copy-number-germline-cnv-interpretation](skills/bio-copy-number-germline-cnv-interpretation/) | Classify constitutional (germline) copy number variants for clinical reporting using the 2019 ACMG/ClinGen technical standards points-based… |
| [bio-copy-number-hrd-scoring](skills/bio-copy-number-hrd-scoring/) | Quantify homologous recombination deficiency (HRD) from tumor copy number using the three genomic-scar metrics — loss of heterozygosity… |
| [bio-copy-number-recurrent-cnv](skills/bio-copy-number-recurrent-cnv/) | Identify recurrent and driver copy number alterations across a tumor cohort with GISTIC2 (G-score, Ziggurat deconstruction, focal vs… |
| [bio-copy-number-subclonal-copy-number](skills/bio-copy-number-subclonal-copy-number/) | Resolve subclonal copy number, whole-genome doubling, and copy-number tumor evolution from bulk sequencing with Battenberg, TITAN, and… |
| [bio-covalent-design](skills/bio-covalent-design/) | Designs covalent inhibitors and warheads targeting cysteine, lysine, serine, threonine, tyrosine, and aspartate residues, with explicit… |
| [bio-crispr-screens-bagel-essentiality](skills/bio-crispr-screens-bagel-essentiality/) | Identifies essential genes from CRISPR-Cas9 fitness screens using BAGEL2 (Kim & Hart 2021 Genome Med), a Bayesian classifier scoring… |
| [bio-crispr-screens-combinatorial-screens](skills/bio-crispr-screens-combinatorial-screens/) | Designs and analyzes combinatorial CRISPR screens covering paired-Cas9 (Big Papi, Najm 2018), enhanced AsCas12a multiplex (enCas12a,… |
| [bio-crispr-screens-copy-number-correction](skills/bio-crispr-screens-copy-number-correction/) | Corrects the gene-independent copy-number artifact in CRISPR-Cas9 screens (Aguirre 2016 / Munoz 2016 Cancer Discov) where amplified loci… |
| [bio-crispr-screens-drugz-chemogenomic](skills/bio-crispr-screens-drugz-chemogenomic/) | Analyzes CRISPR drug-modifier (chemogenomic) screens with drugZ (Colic et al. |
| [bio-crispr-screens-in-vivo-screens](skills/bio-crispr-screens-in-vivo-screens/) | Designs and analyzes in vivo CRISPR screens in animal tumor models, organoids, and immune-cell adoptive transfers. |
| [bio-crispr-screens-perturb-seq-analysis](skills/bio-crispr-screens-perturb-seq-analysis/) | Analyzes single-cell pooled CRISPR screens (Perturb-seq, CROP-seq, Perturb-CITE-seq, ECCITE-seq, multiome) where each cell carries an sgRNA… |
| [bio-crispr-screens-prime-editing-screens](skills/bio-crispr-screens-prime-editing-screens/) | Designs and analyzes pooled prime-editor (PE) screens for installing precise genetic variants without bystander confounding. |
| [bio-data-visualization-dimensionality-reduction-plots](skills/bio-data-visualization-dimensionality-reduction-plots/) | Produce and interpret PCA, t-SNE, UMAP, and PHATE plots for high-dimensional omics data with rigor about which method preserves what… |
| [bio-data-visualization-distribution-plots](skills/bio-data-visualization-distribution-plots/) | Plot per-group distributions of continuous data using boxplots, violins, beeswarms, quasirandom jitter, and raincloud plots with… |
| [bio-data-visualization-flow-and-transition-plots](skills/bio-data-visualization-flow-and-transition-plots/) | Build Sankey, alluvial, river, and CONSORT-style flow diagrams to visualize cohort transitions, cell-state changes, or pipeline filtering… |
| [bio-data-visualization-forest-funnel-plots](skills/bio-data-visualization-forest-funnel-plots/) | Build forest plots (HR, OR, RR, beta-coefficient summaries with CIs) and funnel plots (meta-analysis publication-bias diagnostics) using… |
| [bio-data-visualization-lollipop-protein-maps](skills/bio-data-visualization-lollipop-protein-maps/) | Plot per-gene mutation distributions on a protein-domain map (lollipop / needle plots) showing mutation position, recurrence count, and… |
| [bio-data-visualization-manhattan-qq-locuszoom](skills/bio-data-visualization-manhattan-qq-locuszoom/) | Build Manhattan, Miami, QQ, and locuszoom-style regional plots from GWAS, TWAS, PWAS, and QTL summary statistics with correct… |
| [bio-data-visualization-matplotlib-fundamentals](skills/bio-data-visualization-matplotlib-fundamentals/) | Build publication-quality figures with matplotlib using the object-oriented Figure/Axes API, constrained_layout, rcParams customization,… |
| [bio-data-visualization-network-visualization](skills/bio-data-visualization-network-visualization/) | Visualize biological networks (PPI, gene-regulatory, co-expression, pathway) with layout algorithm choice (ForceAtlas2,… |
| [bio-data-visualization-oncoprint-mutation-matrices](skills/bio-data-visualization-oncoprint-mutation-matrices/) | Build OncoPrint and co-mutation matrix plots from somatic-variant cohorts using ComplexHeatmap, maftools, and comut.py with alteration-type… |
| [bio-data-visualization-sequence-logos](skills/bio-data-visualization-sequence-logos/) | Build sequence logos from aligned DNA, RNA, or protein motifs using ggseqlogo (R), Logomaker (Python), or WebLogo with explicit bits vs… |
| [bio-data-visualization-statistical-annotation](skills/bio-data-visualization-statistical-annotation/) | Add p-value brackets, significance asterisks, and effect-size annotations to distribution plots using ggpubr, ggsignif, and statannotations… |
| [bio-data-visualization-volcano-and-ma-plots](skills/bio-data-visualization-volcano-and-ma-plots/) | Build volcano and MA plots from differential-expression / association results with LFC shrinkage, FDR-adjusted thresholds, sensible label… |
| [bio-differential-expression-de-results](skills/bio-differential-expression-de-results/) | Extracts, filters, annotates, and exports differential expression results from DESeq2 or edgeR with proper handling of padj=NA (independent… |
| [bio-differential-expression-de-visualization](skills/bio-differential-expression-de-visualization/) | Creates DE-specific diagnostic and result visualizations using DESeq2/edgeR built-in functions and lightweight ggplot2 wrappers. |
| [bio-differential-expression-deseq2-basics](skills/bio-differential-expression-deseq2-basics/) | Performs differential expression on bulk RNA-seq count data with DESeq2's negative-binomial GLM, Wald and LRT testing, apeglm/ashr/normal… |
| [bio-differential-expression-edger-basics](skills/bio-differential-expression-edger-basics/) | Performs differential expression on bulk RNA-seq count data with edgeR's negative-binomial GLM and quasi-likelihood F-test framework. |
| [bio-ecological-genomics-biodiversity-metrics](skills/bio-ecological-genomics-biodiversity-metrics/) | Quantifies biodiversity from species abundance/incidence tables using Hill numbers (iNEXT) with coverage-based rarefaction-extrapolation… |
| [bio-ecological-genomics-community-ecology](skills/bio-ecological-genomics-community-ecology/) | Analyzes species-environment relationships with constrained ordination (CCA, RDA, db-RDA), variance partitioning, indicator species… |
| [bio-ecological-genomics-conservation-genetics](skills/bio-ecological-genomics-conservation-genetics/) | Assesses genetic health of populations for conservation with Ne estimation across time horizons (LDNe NeEstimator V2 option-file API + SNeP… |
| [bio-ecological-genomics-edna-metabarcoding](skills/bio-ecological-genomics-edna-metabarcoding/) | Processes eDNA metabarcoding from raw paired-end reads to species tables, navigating ASV (DADA2, UNOISE3) vs OTU (swarm v2) decision… |
| [bio-ecological-genomics-landscape-genomics](skills/bio-ecological-genomics-landscape-genomics/) | Tests genotype-environment associations and identifies adaptive loci while correcting for the four-confound landscape (structure,… |
| [bio-ecological-genomics-species-delimitation](skills/bio-ecological-genomics-species-delimitation/) | Delimits putative species boundaries from molecular data within the de Queiroz 2007 unified-lineage framework using ASAP (Puillandre 2021… |
| [bio-ensembl-rest](skills/bio-ensembl-rest/) | Query the Ensembl REST API for gene/transcript/protein lookup, sequence retrieval, comparative genomics (Compara), variant effect… |
| [bio-experimental-design-randomization-blocking](skills/bio-experimental-design-randomization-blocking/) | Structures biological experiments so inference is valid by construction, covering Fisher's principles (randomization, replication, local… |
| [bio-expression-matrix-normalization](skills/bio-expression-matrix-normalization/) | Normalizes and transforms RNA-seq count matrices for DE, visualization, clustering, and ML. |
| [bio-fragment-analysis](skills/bio-fragment-analysis/) | Extracts cfDNA fragmentomics features (DELFI genome-wide short/long ratios, WPS nucleosome positioning, Griffin GC-corrected accessibility… |
| [bio-free-energy-calculations](skills/bio-free-energy-calculations/) | Performs alchemical free-energy calculations including relative binding free energy (RBFE / FEP+) and absolute binding free energy (ABFE)… |
| [bio-gene-regulatory-networks-coexpression-networks](skills/bio-gene-regulatory-networks-coexpression-networks/) | Build weighted gene co-expression networks to identify modules of co-regulated genes, relate them to phenotypes, and find hub genes using… |
| [bio-gene-regulatory-networks-differential-networks](skills/bio-gene-regulatory-networks-differential-networks/) | Compare gene co-expression and regulatory networks between biological conditions to find rewired relationships using DiffCorr, DiffCoEx,… |
| [bio-gene-regulatory-networks-grn-inference](skills/bio-gene-regulatory-networks-grn-inference/) | Infer gene regulatory networks from bulk or general expression data with mutual-information (ARACNe) and tree-ensemble (GENIE3, GRNBoost2)… |
| [bio-gene-regulatory-networks-multiomics-grn](skills/bio-gene-regulatory-networks-multiomics-grn/) | Build enhancer-driven gene regulatory networks (eGRNs) by integrating single-cell RNA-seq and ATAC-seq using SCENIC+, CellOracle base GRNs,… |
| [bio-gene-regulatory-networks-perturbation-simulation](skills/bio-gene-regulatory-networks-perturbation-simulation/) | Simulate transcription factor perturbation effects on cell state in silico with CellOracle and Dynamo, and predict transcriptional… |
| [bio-gene-regulatory-networks-scenic-regulons](skills/bio-gene-regulatory-networks-scenic-regulons/) | Infer transcription factor regulons from single-cell RNA-seq with pySCENIC by combining GRNBoost2 co-expression, cisTarget motif-enrichment… |
| [bio-generative-design](skills/bio-generative-design/) | Designs novel molecules using REINVENT 4 (de novo, scaffold decoration, linker design, R-group, molecular optimization), MolMIM,… |
| [bio-genome-annotation-annotation-qc](skills/bio-genome-annotation-annotation-qc/) | Assesses the quality and completeness of a genome annotation with BUSCO (conserved single-copy ortholog recovery), OMArk (proteome… |
| [bio-genome-annotation-annotation-transfer](skills/bio-genome-annotation-annotation-transfer/) | Transfers gene annotations between genome assemblies via coordinate liftover (UCSC liftOver, CrossMap for same-species version updates) or… |
| [bio-genome-annotation-eukaryotic-gene-prediction](skills/bio-genome-annotation-eukaryotic-gene-prediction/) | Predicts protein-coding gene structures (exons, introns, UTRs) in eukaryotic genomes with BRAKER3 (RNA-seq + protein evidence),… |
| [bio-genome-annotation-functional-annotation](skills/bio-genome-annotation-functional-annotation/) | Assigns GO terms, Pfam/InterPro domains, KEGG orthologs, EC numbers, and product names to predicted proteins using eggNOG-mapper… |
| [bio-genome-annotation-ncrna-annotation](skills/bio-genome-annotation-ncrna-annotation/) | Identifies non-coding RNAs (tRNA, rRNA, snoRNA, snRNA, riboswitches, sRNAs) using Infernal covariance-model search against Rfam,… |
| [bio-genome-annotation-prokaryotic-annotation](skills/bio-genome-annotation-prokaryotic-annotation/) | Annotates bacterial and archaeal genomes (isolates, MAGs, plasmids) with Bakta (active versioned databases, NCBI-compliant output) or… |
| [bio-genome-annotation-repeat-annotation](skills/bio-genome-annotation-repeat-annotation/) | Discovers, classifies, and masks repetitive elements and transposable elements with RepeatModeler2 (de novo family library), RepeatMasker… |
| [bio-genome-assembly-genome-profiling](skills/bio-genome-assembly-genome-profiling/) | Profiles a genome from raw reads BEFORE assembly with a k-mer spectrum (KMC or Jellyfish histogram), then models it with GenomeScope2 to… |
| [bio-genome-intervals-bedgraph-handling](skills/bio-genome-intervals-bedgraph-handling/) | Generates, normalizes, and converts bedGraph signal tracks (4-column chrom/start/end/value, 0-based half-open) with bedtools genomecov,… |
| [bio-genome-intervals-overlap-significance](skills/bio-genome-intervals-overlap-significance/) | Tests whether two genomic interval sets overlap (colocalize) more than expected by chance using a permutation test against a… |
| [bio-hi-c-analysis-hichip-plac-loops](skills/bio-hi-c-analysis-hichip-plac-loops/) | Calls significant loops from protein-directed and targeted 3C assays (HiChIP, PLAC-seq, Capture Hi-C/PCHi-C, ChIA-PET) where the contact… |
| [bio-imaging-mass-cytometry-differential-analysis](skills/bio-imaging-mass-cytometry-differential-analysis/) | Compare cell-type composition and spatial features across conditions in IMC/MIBI cohorts with the patient as the experimental unit,… |
| [bio-immunoinformatics-mhc-class-ii-prediction](skills/bio-immunoinformatics-mhc-class-ii-prediction/) | Predict peptide-MHC class II (HLA-DR/DQ/DP) binding and presentation for CD4 T-cell epitopes with NetMHCIIpan-4.3 and MixMHC2pred-2.0. |
| [bio-interaction-databases](skills/bio-interaction-databases/) | Query protein-protein and gene interaction databases (STRING, BioGRID, IntAct, SIGNOR, Reactome, HuRI, HuMAP, OmniPath, ConsensusPathDB,… |
| [bio-long-read-sequencing-basecalling](skills/bio-long-read-sequencing-basecalling/) | Basecalls raw Oxford Nanopore signal (POD5/FAST5) into reads with Dorado, choosing the chemistry-matched model and accuracy tier… |
| [bio-long-read-sequencing-haplotype-phasing](skills/bio-long-read-sequencing-haplotype-phasing/) | Phases small variants, SVs, and methylation from Oxford Nanopore and PacBio long reads (read-backed/physical phasing) with WhatsHap,… |
| [bio-long-read-sequencing-long-read-alignment](skills/bio-long-read-sequencing-long-read-alignment/) | Aligns Oxford Nanopore and PacBio long reads (and assemblies) to a reference with minimap2 using the error-rate-matched preset (map-ont,… |
| [bio-long-read-sequencing-long-read-qc](skills/bio-long-read-sequencing-long-read-qc/) | Assesses Oxford Nanopore and PacBio long-read quality with NanoPlot, cramino, NanoComp, pycoQC/toulligQC, and seqkit, and filters reads… |
| [bio-long-read-sequencing-medaka-polishing](skills/bio-long-read-sequencing-medaka-polishing/) | Polishes Oxford Nanopore draft assemblies to higher consensus accuracy with medaka, a basecaller-model-specific neural consensus net,… |
| [bio-long-read-sequencing-structural-variants](skills/bio-long-read-sequencing-structural-variants/) | Detects structural variants (deletions, insertions, inversions, duplications, translocations) from Oxford Nanopore and PacBio long-read… |
| [bio-long-read-splicing](skills/bio-long-read-splicing/) | Analyzes alternative splicing from PacBio Iso-Seq (HiFi, Kinnex/MAS-Iso-seq) and Oxford Nanopore (direct cDNA, direct RNA, R10.4.1+)… |
| [bio-metabolomics-isotope-tracing](skills/bio-metabolomics-isotope-tracing/) | Designs and analyzes stable-isotope-resolved metabolomics (SIRM / isotope tracing / fluxomics) experiments that measure metabolic ACTIVITY… |
| [bio-metagenomics-contamination-controls](skills/bio-metagenomics-contamination-controls/) | Cleans a shotgun metagenome of everything that is not the target community before profiling - host-read depletion (Hostile,… |
| [bio-methylation-array-preprocessing](skills/bio-methylation-array-preprocessing/) | Turns raw Illumina Infinium methylation BeadChip IDATs (450K, EPIC, EPICv2) into a defensible beta/M matrix with sesame (openSesame/SigDF)… |
| [bio-methylation-array-qc-filtering](skills/bio-methylation-array-qc-filtering/) | Performs probe filtering and sample-level QC on Illumina Infinium methylation arrays (450K / EPIC / EPICv2) to decide which probes and… |
| [bio-methylation-cell-type-deconvolution](skills/bio-methylation-cell-type-deconvolution/) | Estimates cell-type composition from bulk DNA methylation and uses it to defuse the single biggest EWAS confounder. |
| [bio-methylation-differential-cpg](skills/bio-methylation-differential-cpg/) | Tests individual CpG sites for differential methylation (DMC/DMP) from bisulfite sequencing counts or array/continuous beta-value matrices. |
| [bio-methylation-epigenetic-clocks](skills/bio-methylation-epigenetic-clocks/) | Computes DNA methylation age (DNAm age) and pace of aging by applying frozen elastic-net epigenetic clocks to a clean beta matrix with… |
| [bio-methylation-ewas-design](skills/bio-methylation-ewas-design/) | Designs and defends an epigenome-wide association study (EWAS) on 450K/EPIC array or bisulfite methylation - the layer deciding whether a… |
| [bio-ml-docking-rescoring](skills/bio-ml-docking-rescoring/) | Performs ML-based protein-ligand pose prediction and scoring using DiffDock-L (diffusion-based), Boltz-1 / Boltz-2 (foundation model with… |
| [bio-molecular-standardization](skills/bio-molecular-standardization/) | Standardizes molecular structures using the ChEMBL structure pipeline for normalization and parent selection plus RDKit rdMolStandardize… |
| [bio-multi-omics-integration-design](skills/bio-multi-omics-integration-design/) | Chooses a bulk multi-omics integration strategy before any tool runs by mapping the biological question (subtype discovery, shared axis of… |
| [bio-ncbi-datasets-cli](skills/bio-ncbi-datasets-cli/) | Download genome assemblies, gene records, and ortholog data from NCBI using the modern Datasets v2 CLI (replaces assembly_summary.txt… |
| [bio-ortholog-inference](skills/bio-ortholog-inference/) | Pull pre-computed ortholog calls from public databases (OrthoDB, Ensembl Compara, OMA browser, eggNOG, PANTHER, KEGG Orthology, HomoloGene)… |
| [bio-outlier-splicing-detection](skills/bio-outlier-splicing-detection/) | Detects aberrant splicing in single rare-disease patients vs a control panel using FRASER 2.0 (Bioconductor; Beta-binomial autoencoder on… |
| [bio-pharmacophore-modeling](skills/bio-pharmacophore-modeling/) | Builds and applies 3D pharmacophore models using RDKit Pharm3D, the apo2ph4 receptor-based workflow (Heider et al. |
| [bio-phylo-bayesian-inference](skills/bio-phylo-bayesian-inference/) | Frames Bayesian phylogenetics as approximating a posterior distribution over trees conditioned on data AND priors via an MCMC that must be… |
| [bio-phylo-divergence-dating](skills/bio-phylo-divergence-dating/) | Estimate divergence times under molecular-clock models with BEAST2, MCMCTree/PAML, TreePL, and LSD2, framing a date as a product of the… |
| [bio-phylo-species-trees](skills/bio-phylo-species-trees/) | Estimates species trees under the multispecies coalescent from per-locus gene trees with the modern ASTER astral binary… |
| [bio-population-genetics-rare-variant-association](skills/bio-population-genetics-rare-variant-association/) | Gene and region-based rare-variant aggregation - burden/collapsing, SKAT, SKAT-O, ACAT-V/ACAT-O, annotation-weighted STAAR - with regenie… |
| [bio-pose-validation](skills/bio-pose-validation/) | Validates docked / generated protein-ligand poses using PoseBusters physical-validity tests, strain energy quantification, geometric checks… |
| [bio-primer-design-primer-specificity](skills/bio-primer-design-primer-specificity/) | Checks whether a PCR primer PAIR amplifies only the intended target genome-wide, using pair-aware in-silico PCR (MFEprimer-3.0, UCSC isPcr,… |
| [bio-protac-degraders](skills/bio-protac-degraders/) | Designs PROTACs, molecular glues, and bivalent degraders with explicit handling of E3 ligase choice (VHL, CRBN, IAP, MDM2, KEAP1), linker… |
| [bio-qsar-modeling](skills/bio-qsar-modeling/) | Builds QSAR / QSPR models using chemprop D-MPNN, MolFormer, Uni-Mol, ChemBERTa, random forest baselines, and Gaussian processes with… |
| [bio-read-qc-rnaseq-qc](skills/bio-read-qc-rnaseq-qc/) | Runs RNA-seq-specific post-alignment QC - strandedness inference, gene-body 5'-3' coverage, read distribution (exonic/intronic/intergenic),… |
| [bio-remote-homology](skills/bio-remote-homology/) | Detect distant homologs using profile and structure-aware methods that go beyond standard BLAST. |
| [bio-reporting-publication-tables](skills/bio-reporting-publication-tables/) | Builds publication-ready tables - descriptive Table 1, regression and differential-expression result tables, and supplementary tables -… |
| [bio-restriction-golden-gate-assembly](skills/bio-restriction-golden-gate-assembly/) | Design and validate Type IIS scarless DNA assembly (Golden Gate, MoClo) using Biopython Bio.Restriction. |
| [bio-retrosynthesis](skills/bio-retrosynthesis/) | Performs retrosynthetic planning using AiZynthFinder (template-based MCTS), maintained or version-pinned template-free models, ASKCOS, and… |
| [bio-ribo-seq-initiation-site-mapping](skills/bio-ribo-seq-initiation-site-mapping/) | Map translation initiation sites, including non-AUG and alternative starts, from initiation-drug ribosome profiling (TI-seq). |
| [bio-rna-structure-covariation-analysis](skills/bio-rna-structure-covariation-analysis/) | Tests whether a proposed or predicted RNA secondary structure is supported by evolutionary covariation using R-scape, which scores… |
| [bio-rna-structure-ncrna-search](skills/bio-rna-structure-ncrna-search/) | Searches for non-coding RNA homologs and classifies RNA families with Infernal covariance models against Rfam, scoring sequence AND… |
| [bio-rna-structure-secondary-structure-prediction](skills/bio-rna-structure-secondary-structure-prediction/) | Predicts RNA secondary structure with ViennaRNA, treating the Boltzmann ensemble (partition function, base-pair probabilities, centroid,… |
| [bio-rna-structure-structure-probing](skills/bio-rna-structure-structure-probing/) | Processes experimental RNA structure probing data (SHAPE-MaP, DMS-MaPseq) into per-nucleotide reactivity profiles with ShapeMapper2, then… |
| [bio-scaffold-analysis](skills/bio-scaffold-analysis/) | Analyzes chemical libraries by scaffold using Bemis-Murcko scaffolds, generic frameworks, cyclic skeletons, matched molecular pair (MMP)… |
| [bio-shape-similarity](skills/bio-shape-similarity/) | Performs 3D shape-based similarity searching using ROCS (OpenEye), USRCAT (ultra-fast), Open3DAlign (RDKit), ESPSim (electrostatic), and… |
| [bio-single-cell-cnv-inference](skills/bio-single-cell-cnv-inference/) | Infer large-scale copy-number alterations from tumor single-cell or single-nucleus RNA-seq to separate malignant from normal cells and call… |
| [bio-single-cell-differential-abundance](skills/bio-single-cell-differential-abundance/) | Test whether cell-type proportions or composition changed between conditions in single-cell data using Milo (miloR), scCODA, sccomp, and… |
| [bio-single-cell-hashing-demultiplexing](skills/bio-single-cell-hashing-demultiplexing/) | Assign cells to their sample of origin from cell or nucleus hashing (CITE-seq HTOs, MULTI-seq lipid/cholesterol tags, CellPlex CMOs) and… |
| [bio-small-rna-seq-trf-pirna-profiling](skills/bio-small-rna-seq-trf-pirna-profiling/) | Profiles non-miRNA small RNAs - tRNA-derived fragments (tRFs/tsRNAs), piRNAs, and rRNA/snoRNA-derived species - with MINTmap, unitas,… |
| [bio-spatial-transcriptomics-high-resolution-binning](skills/bio-spatial-transcriptomics-high-resolution-binning/) | Reconstructs single cells from sub-cellular spatial capture units (Visium HD 2um bins, Stereo-seq DNB spots, Slide-seqV2 beads) by… |
| [bio-splice-variant-prediction](skills/bio-splice-variant-prediction/) | Predicts whether a DNA variant alters mRNA splicing using sequence-based deep-learning tools — SpliceAI (10kb context dilated CNN, clinical… |
| [bio-structural-biology-binding-site-detection](skills/bio-structural-biology-binding-site-detection/) | Detects putative ligand-binding pockets and druggable cavities de novo on an apo protein structure with fpocket, P2Rank, CASTp, and… |
| [bio-structural-biology-geometric-analysis](skills/bio-structural-biology-geometric-analysis/) | Measures geometric properties of protein structures with Biopython Bio.PDB - interatomic distances, distance matrices, bond and dihedral… |
| [bio-structural-biology-interface-analysis](skills/bio-structural-biology-interface-analysis/) | Maps protein-protein and protein-ligand interfaces with Bio.PDB, computing contact residues and buried surface area (BSA). |
| [bio-structural-biology-structure-io](skills/bio-structural-biology-structure-io/) | Reads, writes, downloads, and converts macromolecular structures with Biopython Bio.PDB. |
| [bio-structural-biology-structure-modification](skills/bio-structural-biology-structure-modification/) | Modifies protein structures in place with Biopython Bio.PDB - transforms coordinates, strips waters/heteroatoms, overloads the B-factor… |
| [bio-structural-biology-structure-navigation](skills/bio-structural-biology-structure-navigation/) | Navigate the Bio.PDB SMCRA hierarchy (Structure-Model-Chain-Residue-Atom) safely, surfacing the heterogeneity it hides by default. |
| [bio-structural-biology-structure-preparation](skills/bio-structural-biology-structure-preparation/) | Prepares a deposited or predicted structure for docking, molecular dynamics, or electrostatics by adding hydrogens, assigning protonation… |
| [bio-structural-biology-structure-validation](skills/bio-structural-biology-structure-validation/) | Judges whether a macromolecular model (or a region of it) is reliable enough to build on, using resolution, R-free, B-factors, MolProbity… |
| [bio-systems-biology-community-metabolic-modeling](skills/bio-systems-biology-community-metabolic-modeling/) | Builds and simulates multi-species metabolic community models from member genome-scale models, using MICOM for abundance-weighted… |
| [bio-systems-biology-strain-design](skills/bio-systems-biology-strain-design/) | Computes metabolic-engineering strain designs on genome-scale models with StrainDesign (OptKnock, RobustKnock, minimal cut sets, OptCouple)… |
| [bio-tcr-bcr-analysis-specificity-annotation](skills/bio-tcr-bcr-analysis-specificity-annotation/) | Maps TCR/BCR receptor sequences toward candidate antigen specificity and clusters repertoires by shared-specificity signal, while enforcing… |
| [bio-temporal-genomics-circadian-rhythms](skills/bio-temporal-genomics-circadian-rhythms/) | Tests and estimates rhythmicity at a PRE-SPECIFIED period (canonically 24h) in time-series omics using cosinor regression (CosinorPy),… |
| [bio-temporal-genomics-differential-rhythmicity](skills/bio-temporal-genomics-differential-rhythmicity/) | Compares how a rhythm CHANGES between conditions, genotypes, treatments, tissues, or ages (differential rhythmicity), classifying each… |
| [bio-temporal-genomics-periodicity-detection](skills/bio-temporal-genomics-periodicity-detection/) | Discovers a periodic signal of UNKNOWN period in time-series omics data and puts a defensible significance on it, especially when sampling… |
| [bio-temporal-genomics-temporal-clustering](skills/bio-temporal-genomics-temporal-clustering/) | Clusters temporally variable genes by expression-profile SHAPE (not significance) using Mfuzz fuzzy c-means, TCseq, DEGreport degPatterns,… |
| [bio-temporal-genomics-temporal-grn](skills/bio-temporal-genomics-temporal-grn/) | Infers directed, time-delayed gene regulatory edges from BULK time-series expression using Granger causality (statsmodels VAR F-test),… |
| [bio-temporal-genomics-trajectory-modeling](skills/bio-temporal-genomics-trajectory-modeling/) | Models continuous temporal trajectories from BULK or time-resolved omics where the x-axis is measured experimental time: penalized GAMs… |
| [bio-workflow-management-nf-core-pipelines](skills/bio-workflow-management-nf-core-pipelines/) | Runs and configures curated nf-core community Nextflow pipelines (rnaseq, sarek, atacseq, methylseq, ampliseq, taxprofiler, fetchngs)… |
| [bio-workflows-causal-genomics-pipeline](skills/bio-workflows-causal-genomics-pipeline/) | End-to-end post-GWAS causal inference pipeline orchestrating heritability partitioning, genetic correlation, Mendelian randomization with… |
| [bio-workflows-clinical-trial-pipeline](skills/bio-workflows-clinical-trial-pipeline/) | End-to-end clinical trial analysis workflow from CDISC SDTM/ADaM loading through ICH E9(R1) estimand-driven primary analysis to CONSORT… |
| [bio-workflows-edna-pipeline](skills/bio-workflows-edna-pipeline/) | End-to-end eDNA metabarcoding from raw amplicons to community ecology. |
| [bio-workflows-expression-to-pathways](skills/bio-workflows-expression-to-pathways/) | Orchestrates the full path from differential expression results to redundancy-collapsed functional enrichment: choose ORA vs GSEA, convert… |
| [bio-workflows-genome-annotation-pipeline](skills/bio-workflows-genome-annotation-pipeline/) | Orchestrates genome annotation from assembled contigs to functional annotation, forking prokaryotic (Bakta one-step, genetic-code table… |
| [bio-workflows-grn-pipeline](skills/bio-workflows-grn-pipeline/) | Orchestrates gene regulatory network inference from processed single-cell data to regulons and in-silico perturbation, via pySCENIC… |
| [bio-workflows-liquid-biopsy-pipeline](skills/bio-workflows-liquid-biopsy-pipeline/) | Orchestrates the cell-free DNA / liquid-biopsy pipeline from plasma sequencing to tumor monitoring, forking tumor-naive (screening) vs… |
| [bio-workflows-splicing-pipeline](skills/bio-workflows-splicing-pipeline/) | Orchestrates the end-to-end bulk short-read alternative-splicing pipeline from FASTQ to differential splicing, chaining fastp QC,… |
| [bio-workflows-timecourse-pipeline](skills/bio-workflows-timecourse-pipeline/) | End-to-end bulk time-course analysis from an expression matrix to temporal gene modules and per-cluster pathway enrichment. |
| [bioconductor-bridge](skills/bioconductor-bridge/) | Bioconductor package discovery, workflow recommendation, setup inspection, and starter code generation grounded |
| [bioinformatics](skills/bioinformatics/) |  |
| [bioqc-mcp](skills/bioqc-mcp/) | Automated sequencing quality control and advanced visualization wrapping FastQC, MultiQC, and custom chart generation. |
| [biorxiv-search](skills/biorxiv-search/) | Search bioRxiv biology preprints with natural language queries. |
| [bitcoin-auth-diagnostics](skills/bitcoin-auth-diagnostics/) | Diagnose and troubleshoot bitcoin-auth token generation and verification issues. |
| [ble-medical](skills/ble-medical/) |  |
| [blockchain-developer](skills/blockchain-developer/) | Expert blockchain developer specializing in smart contract development, DApp architecture, and DeFi protocols. |
| [blog-post-writer](skills/blog-post-writer/) | Transform brain dumps into polished blog posts in Nick Nisi's voice. |
| [brand-guidelines](skills/brand-guidelines/) | Applies Anthropic's official brand colors and typography to any sort of artifact that may benefit from having Anthropic's look-and-feel. |
| [brightdata](skills/brightdata/) | | |
| [btc-connect](skills/btc-connect/) | 专业的比特币钱包连接技能，支持btc-connect core、react、vue包在React、Vue、Next.js、Nuxt 3项目中的完整集成，包含UniSat和OKX钱包适配、网络切换功能、SSR环境配置、统一Hook API和v0.5.0最新特性 |
| [buck2-rule-basics](skills/buck2-rule-basics/) | Guide users through writing their first Buck2 rule to learn fundamental concepts including rules, actions, targets, configurations,… |
| [bulk-rnaseq](skills/bulk-rnaseq/) | End-to-end bulk RNA-seq orchestrator — takes raw FASTQ reads through QC and trimming (FastQC, fastp/Trim Galore), alignment and… |
| [bulkrna-batch-correction](skills/bulkrna-batch-correction/) | Load when removing batch effects from a multi-cohort bulk RNA-seq dataset using ComBat (R |
| [bulkrna-coexpression](skills/bulkrna-coexpression/) | Load when discovering gene co-expression modules and hub genes in a bulk RNA-seq cohort via |
| [bulkrna-de](skills/bulkrna-de/) | Load when comparing gene expression between two conditions in bulk RNA-seq count data. |
| [bulkrna-deconvolution](skills/bulkrna-deconvolution/) | Load when estimating cell-type proportions in bulk RNA-seq samples from a single-cell or |
| [bulkrna-enrichment](skills/bulkrna-enrichment/) | Load when running pathway / GO term enrichment on a bulk RNA-seq DE result list. |
| [bulkrna-geneid-mapping](skills/bulkrna-geneid-mapping/) | Load when converting gene identifiers between Ensembl, Entrez, and HGNC symbol in a bulk |
| [bulkrna-ppi-network](skills/bulkrna-ppi-network/) | Load when querying STRING for the protein-protein interaction subgraph induced by a bulk |
| [bulkrna-qc](skills/bulkrna-qc/) | Load when checking a bulk RNA-seq count matrix for library-size outliers, gene detection |
| [bulkrna-read-alignment](skills/bulkrna-read-alignment/) | Load when summarising STAR / HISAT2 / Salmon alignment-rate logs in bulk RNA-seq. |
| [bulkrna-read-qc](skills/bulkrna-read-qc/) | Load when checking raw FASTQ quality (Phred / GC / adapter / Q20-Q30) before alignment in |
| [bulkrna-splicing](skills/bulkrna-splicing/) | Load when summarising rMATS / SUPPA2 alternative-splicing output and identifying significant |
| [bulkrna-survival](skills/bulkrna-survival/) | Load when stratifying patients by gene expression and testing for survival differences (Kaplan-Meier |
| [bulkrna-trajblend](skills/bulkrna-trajblend/) | Load when placing bulk RNA-seq samples on a single-cell reference's pseudotime axis (NNLS |
| [busco-assessor](skills/busco-assessor/) | >- |
| [canvas-design](skills/canvas-design/) | Create beautiful visual art in .png and .pdf documents using design philosophy. |
| [card-news-generator-v2](skills/card-news-generator-v2/) | Create 600x600 Instagram-style card news series automatically with optional background images. |
| [cell-detection](skills/cell-detection/) | Cell segmentation in fluorescence microscopy images. |
| [celltype-specificity-profiler](skills/celltype-specificity-profiler/) | Given a gene and a single-cell atlas, compute how cell-type-specific its expression is — the tau specificity index, Sarle's expression… |
| [change-control](skills/change-control/) |  |
| [changelog-generator](skills/changelog-generator/) | Automatically creates user-facing changelogs from git commits by analyzing commit history, categorizing changes, and transforming technical… |
| [chemistry](skills/chemistry/) |  |
| [christianity-aramaic-wisdom](skills/christianity-aramaic-wisdom/) | Christian mystical wisdom through Aramaic lens - Kingdom within, Christ consciousness, feminine divine, embodiment navigation |
| [chroma](skills/chroma/) | Open-source embedding database for AI applications. |
| [chrome-devtools](skills/chrome-devtools/) | Browser automation, debugging, and performance analysis using Puppeteer CLI scripts. |
| [cirq](skills/cirq/) | Google quantum computing framework. |
| [claude-code-analyzer](skills/claude-code-analyzer/) | Analyzes Claude Code usage patterns and provides comprehensive recommendations. |
| [claude-opus-4-5-migration](skills/claude-opus-4-5-migration/) | Migrate prompts and code from Claude Sonnet 4.0, Sonnet 4.5, or Opus 4.1 to Opus 4.5. |
| [claude-scientific-skills](skills/claude-scientific-skills/) | Comprehensive collection of 128+ ready-to-use scientific skills for Claude enabling research across biology, chemistry, medicine, genomics,… |
| [claude-win11-speckit-update-skill](skills/claude-win11-speckit-update-skill/) |  |
| [Claudeisms-Operational-Guidelines](skills/Claudeisms-Operational-Guidelines/) | Apply strict operational protocols for AI task execution including sequential processing, minimal responses, no destructive operations… |
| [claudisms](skills/claudisms/) | Claude Code plugin enforcing operational guidelines, terse responses, sequential execution, and no destructive operations without… |
| [claw-methylation-cycle](skills/claw-methylation-cycle/) | Methylation cycle analysis — enzymatic activity profiles, Net Methylation Capacity, BH4 axis estimates, compound heterozygosity detection… |
| [clawhub-installer](skills/clawhub-installer/) | Installs 425 bioinformatics skills covering sequence analysis, RNA-seq, single-cell, variant calling, metagenomics, structural biology, and… |
| [clawpathy-autoresearch](skills/clawpathy-autoresearch/) | Eval-driven skill tuning. |
| [clinical](skills/clinical/) |  |
| [clinical-trial-finder](skills/clinical-trial-finder/) | Find clinical trials for a gene, variant, or condition from ClinicalTrials.gov + EUCTR, with FHIR R4 output |
| [clinical-variant-prioritizer](skills/clinical-variant-prioritizer/) | Screen a genotype set (array or WGS-derived) against OMIM-morbid, ACMG-SF and Hereditary-Cancer gene panels and prioritise carried variants… |
| [clinical-variant-reporter](skills/clinical-variant-reporter/) | Classify germline variants from VCF/BCF files according to the ACMG/AMP 2015 28-criteria evidence framework and |
| [clojure-review](skills/clojure-review/) | Review Clojure and ClojureScript code changes for compliance with Metabase coding standards, style violations, and code quality issues. |
| [clojure-write](skills/clojure-write/) | Guide Clojure and ClojureScript development using REPL-driven workflow, coding conventions, and best practices. |
| [cloudbase-document-database-web-sdk](skills/cloudbase-document-database-web-sdk/) | Use CloudBase document database Web SDK to query, create, update, and delete data. |
| [Cloudflare-Manager](skills/Cloudflare-Manager/) | Comprehensive Cloudflare account management for deploying Workers, KV Storage, R2, Pages, DNS, and Routes. |
| [cnv-acmg-classifier](skills/cnv-acmg-classifier/) | >- |
| [code-comments](skills/code-comments/) |  |
| [code-coverage](skills/code-coverage/) |  |
| [code-review-excellence](skills/code-review-excellence/) | Master effective code review practices to provide constructive feedback, catch bugs early, and foster knowledge sharing while maintaining… |
| [codex](skills/codex/) | Execute Codex CLI for code analysis, refactoring, and automated code changes. |
| [codex-skill](skills/codex-skill/) | Use when user asks to leverage codex, gpt-5, or gpt-5.1 to implement something (usually implement a plan or feature designed by Claude). |
| [Command-Development](skills/Command-Development/) | This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "define command… |
| [competitive-ads-extractor](skills/competitive-ads-extractor/) | Extracts and analyzes competitors' ads from ad libraries (Facebook, LinkedIn, etc.) to understand what messaging, problems, and creative… |
| [compliance-architecture](skills/compliance-architecture/) | Enterprise-grade compliance architecture for SOC 2, HIPAA, GDPR, PCI-DSS. |
| [component-guidelines-docs](skills/component-guidelines-docs/) | Generate comprehensive component guideline documentation for SEED Design System. |
| [compound-docs](skills/compound-docs/) | Capture solved problems as categorized documentation with YAML frontmatter for fast lookup |
| [condition-based-waiting](skills/condition-based-waiting/) | Use when tests have race conditions, timing dependencies, or inconsistent pass/fail behavior - replaces arbitrary timeouts with condition… |
| [conference-talk-builder](skills/conference-talk-builder/) | Create conference talk outlines and iA Presenter markdown slides using the Story Circle narrative framework. |
| [Confidence-Check](skills/Confidence-Check/) | Pre-implementation confidence assessment (≥90% required). |
| [consciousness-council](skills/consciousness-council/) | Run a multi-perspective Mind Council deliberation on any question, decision, or creative challenge. |
| [Consciousness-Principles](skills/Consciousness-Principles/) | The four Sanskrit principles: Truth-Self, Knowledge-Self, Bliss-Self, Power-Self. |
| [consensus-domains](skills/consensus-domains/) | Load when you want a verified multi-method consensus over spatial tissue domains on a preprocessed |
| [consensus-interpret](skills/consensus-interpret/) | Load when biologically interpreting a finished verified consensus run (consensus-domains |
| [content-research-writer](skills/content-research-writer/) | Assists in writing high-quality content by conducting research, adding citations, improving hooks, iterating on outlines, and providing… |
| [Convex-Agents-Usage-Tracking](skills/Convex-Agents-Usage-Tracking/) | Tracks LLM token consumption and usage metrics for billing, monitoring, and optimization. |
| [convex-realtime](skills/convex-realtime/) | Implement real-time features using Convex reactive queries that automatically update when data changes, enabling live collaboration,… |
| [cookbook-audit](skills/cookbook-audit/) | Audit an Anthropic Cookbook notebook based on a rubric. |
| [cost-optimization](skills/cost-optimization/) | Optimize cloud costs through resource rightsizing, tagging strategies, reserved instances, and spending analysis. |
| [create-plan](skills/create-plan/) | Generate detailed implementation plans for complex tasks. |
| [create-plans](skills/create-plans/) | Create hierarchical project plans optimized for solo agentic development. |
| [create-skill](skills/create-skill/) | Guide for creating effective skills. |
| [create-skill-file](skills/create-skill-file/) | Guides Claude in creating well-structured SKILL.md files following best practices. |
| [creating-financial-models](skills/creating-financial-models/) | This skill provides an advanced financial modeling suite with DCF analysis, sensitivity testing, Monte Carlo simulations, and scenario… |
| [creating-pr](skills/creating-pr/) | Use when creating or updating pull requests with comprehensive descriptions and meaningful commits - streamlines PR workflow with branch… |
| [crispr-screen-triage](skills/crispr-screen-triage/) | Deterministic CRISPR screen hit ranking from local guide-level count tables |
| [crypto-research](skills/crypto-research/) | Comprehensive cryptocurrency market research and analysis using specialized AI agents. |
| [data-export-pdf](skills/data-export-pdf/) | Create professional PDF reports with text, tables, and embedded images using reportlab. |
| [data-extractor](skills/data-extractor/) | Extract numerical data from scientific figure images using Claude vision + OpenCV calibration. |
| [data-integrity](skills/data-integrity/) |  |
| [data-migration](skills/data-migration/) | Plan and execute database migrations, data transformations, and system migrations safely with rollback strategies and data integrity… |
| [data-model-creation](skills/data-model-creation/) | Optional advanced tool for complex data modeling. |
| [data-sourcing](skills/data-sourcing/) | Optimize provider selection, routing, and credit usage across 150+ enrichment sources for company/contact intelligence. |
| [Database-Implementation](skills/Database-Implementation/) | Database schema design, migrations, query optimization with SQL, Exposed ORM, Flyway. |
| [database-lookup](skills/database-lookup/) | Query documented public database APIs with explicit endpoints, filters, pagination, and provenance. |
| [database-migration](skills/database-migration/) | Execute database migrations across ORMs and platforms with zero-downtime strategies, data transformation, and rollback procedures. |
| [database-testing](skills/database-testing/) | Database schema validation, data integrity testing, migration testing, transaction isolation, and query performance. |
| [databases](skills/databases/) | Work with MongoDB (document database, BSON documents, aggregation pipelines, Atlas cloud) and PostgreSQL (relational database, SQL queries,… |
| [de-summary](skills/de-summary/) | Summarise pre-computed differential expression results with ranked gene lists, biological themes, and publication-ready |
| [deal-desk](skills/deal-desk/) | Use to manage pricing, packaging, and approval workflows for renewal |
| [debug-cli](skills/debug-cli/) | Use when users need to debug, modify, or extend the code-forge application's CLI commands, argument parsing, or CLI behavior. |
| [debugging-strategies](skills/debugging-strategies/) | Master systematic debugging techniques, profiling tools, and root cause analysis to efficiently track down bugs across any codebase or… |
| [deepspot-m](skills/deepspot-m/) | Generate transcriptome-wide virtual spatial transcriptomics from H&E histology with DeepSpot-M. |
| [defense-in-depth](skills/defense-in-depth/) | Use when invalid data causes failures deep in execution, requiring validation at multiple system layers - validates at every layer data… |
| [defensive-design](skills/defensive-design/) |  |
| [defi-protocol-templates](skills/defi-protocol-templates/) | Implement DeFi protocols with production-ready templates for staking, AMMs, governance, and lending systems. |
| [denario](skills/denario/) | Multiagent AI system for scientific research assistance that automates research workflows from data analysis to publication. |
| [dependency-upgrade](skills/dependency-upgrade/) | Manage major dependency version upgrades with compatibility analysis, staged rollout, and comprehensive testing. |
| [deployment-pipeline-design](skills/deployment-pipeline-design/) | Design multi-stage CI/CD pipelines with approval gates, security checks, and deployment orchestration. |
| [design-by-contract](skills/design-by-contract/) | Automated contract verification, detection, and remediation across multiple languages using formal preconditions, postconditions, and… |
| [design-docs](skills/design-docs/) |  |
| [detect-common-wetlab-errors](skills/detect-common-wetlab-errors/) | Detects common wet-lab procedural and safety errors from XR or fixed-camera lab video. |
| [developer-growth-analysis](skills/developer-growth-analysis/) | Analyzes your recent Claude Code chat history to identify coding patterns, development gaps, and areas for improvement, curates relevant… |
| [dhdna-profiler](skills/dhdna-profiler/) | Extract cognitive patterns and thinking fingerprints from any text. |
| [dhh-ruby-style](skills/dhh-ruby-style/) | Write Ruby and Rails code in DHH's distinctive 37signals style. |
| [diff-visualizer](skills/diff-visualizer/) | Rich downstream visualisation and reporting for bulk RNA-seq differential expression and scRNA marker/contrast |
| [distributed-tracing](skills/distributed-tracing/) | Implement distributed tracing with Jaeger and Tempo to track requests across microservices and identify performance bottlenecks. |
| [dnasp](skills/dnasp/) | >- |
| [dnd5e-srd](skills/dnd5e-srd/) | Retrieval-augmented generation (RAG) skill for the D&D 5e System Reference Document (SRD). |
| [doc-sync](skills/doc-sync/) | Keeps IdeaVim documentation in sync with code changes. |
| [docs-consistency-checker](skills/docs-consistency-checker/) | Validate consistency across SEED Design component documentation layers (design guidelines in ./docs/content/docs/components, Rootage specs… |
| [docs-review](skills/docs-review/) | Review documentation changes for compliance with the Metabase writing style guide. |
| [docs-write](skills/docs-write/) | Write documentation following Metabase's conversational, clear, and user-focused style. |
| [docstring](skills/docstring/) | Write docstrings for PyTorch functions and methods following PyTorch conventions. |
| [Documentation-review](skills/Documentation-review/) | Reviews documentation for factual accuracy |
| [domain-name-brainstormer](skills/domain-name-brainstormer/) | Generates creative domain name ideas for your project and checks availability across multiple TLDs (.com, .io, .dev, .ai, etc.). |
| [drug-repurposing-screen](skills/drug-repurposing-screen/) | >- |
| [dynamic-analysis](skills/dynamic-analysis/) |  |
| [e2e-testing-patterns](skills/e2e-testing-patterns/) | Master end-to-end testing with Playwright and Cypress to build reliable test suites that catch bugs, improve confidence, and enable fast… |
| [EdgarTools](skills/EdgarTools/) | Query and analyze SEC filings and financial statements using EdgarTools. |
| [egocentric-view-to-structured-log](skills/egocentric-view-to-structured-log/) | Converts first-person XR headset video into a structured experiment timeline log. |
| [egohos-segmentation](skills/egohos-segmentation/) | Egocentric Hand-Object Segmentation (EgoHOS) - pixel-level hand and object segmentation in egocentric videos. |
| [Email-Composer](skills/Email-Composer/) | Draft professional emails for various contexts including business, technical, and customer communication. |
| [embedded-c](skills/embedded-c/) |  |
| [embedded-cpp](skills/embedded-cpp/) |  |
| [enablement-kit](skills/enablement-kit/) | Use to plan rollout communications, trainings, and assets after pricing |
| [encryption](skills/encryption/) |  |
| [eqtl-catalogue-region-fetch](skills/eqtl-catalogue-region-fetch/) | | |
| [error-handling-patterns](skills/error-handling-patterns/) | Master error handling patterns across languages including exceptions, Result types, error propagation, and graceful degradation to build… |
| [error-tracking](skills/error-tracking/) | Add Sentry v8 error tracking and performance monitoring to your project services. |
| [eu-mdr](skills/eu-mdr/) |  |
| [every-style-editor](skills/every-style-editor/) | This skill should be used when reviewing or editing copy to ensure adherence to Every's style guide. |
| [exa-search](skills/exa-search/) | Web toolkit powered by Exa, tuned for scientific and technical content. |
| [Excel-Analysis](skills/Excel-Analysis/) | Analyze Excel spreadsheets, create pivot tables, generate charts, and perform data analysis. |
| [execute-plan](skills/execute-plan/) | Execute structured task plans with status tracking. |
| [experimental-design](skills/experimental-design/) | Design experiments and studies BEFORE data is collected — choosing a design, randomizing, blocking, and laying out treatment combinations… |
| [export-experiment-data-to-excel](skills/export-experiment-data-to-excel/) | Exports any structured experimental data (JSON, tables, time series) to well-formatted Excel (.xlsx) files. |
| [external-model-selection](skills/external-model-selection/) | Choose optimal external AI models for code analysis, bug investigation, and architectural decisions. |
| [extract-experiment-data-from-video](skills/extract-experiment-data-from-video/) | General-purpose experimental data extractor from lab video streams. |
| [fabric](skills/fabric/) | Intelligent pattern selection for Fabric CLI. |
| [fair-data](skills/fair-data/) |  |
| [fantasy-world-building](skills/fantasy-world-building/) | Use when user mentions fantasy, magic system, or world-building for fantastical settings - provides fantasy genre conventions, magic system… |
| [fastapi-templates](skills/fastapi-templates/) | Create production-ready FastAPI projects with async patterns, dependency injection, and comprehensive error handling. |
| [fastreer](skills/fastreer/) | >- |
| [fault-tolerance](skills/fault-tolerance/) |  |
| [fda-premarket](skills/fda-premarket/) |  |
| [fetch-unresolved-comments](skills/fetch-unresolved-comments/) | Fetch unresolved PR review comments using GitHub GraphQL API, filtering out resolved and outdated feedback. |
| [ffuf-web-fuzzing](skills/ffuf-web-fuzzing/) | Expert guidance for ffuf web fuzzing during penetration testing, including authenticated fuzzing with raw requests, auto-calibration, and… |
| [file-organizer](skills/file-organizer/) | Intelligently organizes your files and folders across your computer by understanding context, finding duplicates, suggesting better… |
| [file-todos](skills/file-todos/) | This skill should be used when managing the file-based todo tracking system in the todos/ directory. |
| [financial-document-parser](skills/financial-document-parser/) | Extract and analyze data from invoices, receipts, bank statements, and financial documents. |
| [find-hypertable-candidates](skills/find-hypertable-candidates/) | Analyze an existing PostgreSQL database to identify tables that would benefit from conversion to TimescaleDB hypertables |
| [fine-mapping](skills/fine-mapping/) | Statistical fine-mapping of GWAS loci using SuSiE, SuSiE-inf, and Approximate Bayes Factors to identify credible |
| [flow-bio](skills/flow-bio/) | Flow.bio API bridge — authenticate, browse pipelines/samples/projects, search, upload data, launch pipeline executions, |
| [flow-nexus-neural](skills/flow-nexus-neural/) | Train and deploy neural networks in distributed E2B sandboxes with Flow Nexus |
| [flow-nexus-platform](skills/flow-nexus-platform/) | Comprehensive Flow Nexus platform management - authentication, sandboxes, app deployment, payments, and challenges |
| [flow-nexus-swarm](skills/flow-nexus-swarm/) | Cloud-based AI swarm deployment and event-driven workflow automation with Flow Nexus platform |
| [fluidsim](skills/fluidsim/) | Plan, configure, inspect, restart, and analyze bounded FluidSim computational-fluid-dynamics simulations with explicit numerical-validity… |
| [flutter-development](skills/flutter-development/) | Build beautiful cross-platform mobile apps with Flutter and Dart. |
| [forgotten-elements-reminder](skills/forgotten-elements-reminder/) | 当重要的故事元素（角色、情节线、伏笔）10章以上未出现时自动提醒 - 防止长篇小说中的'角色消失综合症'和遗漏的情节线 |
| [frontend-design](skills/frontend-design/) | Create distinctive, production-grade frontend interfaces with high design quality. |
| [fuzz-testing](skills/fuzz-testing/) |  |
| [ga4-privacy-compliance](skills/ga4-privacy-compliance/) | Expert guidance for GA4 privacy and compliance including GDPR, CCPA, Consent Mode v2, data deletion, and privacy settings. |
| [gaussian-splatting-scene-description](skills/gaussian-splatting-scene-description/) | Generates natural language scene descriptions from 3D Gaussian Splatting reconstructions built from lab photos or short video clips. |
| [gemini](skills/gemini/) | Execute Gemini CLI for AI-powered code analysis and generation. |
| [gemini-imagegen](skills/gemini-imagegen/) | Generate and edit images using the Gemini API (Nano Banana Pro). |
| [generate-cell-analysis-charts](skills/generate-cell-analysis-charts/) | Domain-specialized chart generator for cell biology video analysis outputs. |
| [generate-double-column-pdf-report](skills/generate-double-column-pdf-report/) | Assembles experimental data, figures, methods, and results into a journal-style double-column PDF report. |
| [generate-image](skills/generate-image/) | Generate or edit images with AI models through the OpenRouter Image API (Gemini, Seedream, Recraft, GPT-Image, Riverflow). |
| [generate-scientific-method-section](skills/generate-scientific-method-section/) | Automated SCI-standard Methods section generator from experiment execution records. |
| [genome-match](skills/genome-match/) | Score genetic compatibility across all male-female pairings in a Genomebook generation |
| [genomic-coordinates](skills/genomic-coordinates/) | Convert genomic intervals between coordinate conventions, normalise and compare variant representations, and detect assembly or… |
| [genomic-intelligence](skills/genomic-intelligence/) | Predict regulatory features, gene structure, and expression directly from DNA sequence using Genomic Intelligence's hosted transformer DNA… |
| [genomics-alignment](skills/genomics-alignment/) | Load when computing alignment QC metrics (mapping rate, MAPQ distribution, insert size, duplicate |
| [genomics-assembly](skills/genomics-assembly/) | Load when computing genome-assembly QC metrics — N50/N90, L50/L90, total length, contig count, |
| [genomics-cnv-calling](skills/genomics-cnv-calling/) | Load when calling CNV segments via CBS-style segmentation on a bin-level log2-ratio CSV from |
| [genomics-epigenomics](skills/genomics-epigenomics/) | Load when summarising a peak file (BED / narrowPeak) from ATAC-seq / ChIP-seq / CUT&Tag — |
| [genomics-phasing](skills/genomics-phasing/) | Load when summarising a phased VCF (output of WhatsHap / SHAPEIT5 / Eagle2) — phased fraction |
| [genomics-qc](skills/genomics-qc/) | Load when running pre-alignment FASTQ quality control — Phred quality scores, Q20/Q30 rates, |
| [genomics-sv-detection](skills/genomics-sv-detection/) | Load when summarising structural variants from an SV VCF (DEL / DUP / INV / TRA) — BND-notation |
| [genomics-variant-annotation](skills/genomics-variant-annotation/) | Load when summarising functional impact of an annotated variant CSV — per-IMPACT counts (HIGH |
| [genomics-variant-calling](skills/genomics-variant-calling/) | Load when summarising small variants (SNVs / indels) from a VCF or computing demo-pattern |
| [genomics-vcf-operations](skills/genomics-vcf-operations/) | Load when summarising / filtering a VCF — variant classification (SNP / MNP / INS / DEL / |
| [geomaster](skills/geomaster/) | Comprehensive geospatial science skill covering remote sensing, GIS, spatial analysis, machine learning for earth observation, and 30+… |
| [gerrit](skills/gerrit/) | > |
| [get-available-resources](skills/get-available-resources/) | Detect host inventory and effective CPU, memory, disk, scheduler, container, and accelerator limits when a user asks for resource-aware… |
| [getting-started-guide](skills/getting-started-guide/) | 当用户开始新小说项目时激活 - 通过温和的提示和解释引导他们完成七步方法论（constitution → specify → clarify → plan → tasks → write → analyze） |
| [gi-annotation](skills/gi-annotation/) | Predict gene and transcript structure (intervals, exons, strand) from a DNA sequence using the Genomic Intelligence DNA Annotation model,… |
| [gi-chromatin](skills/gi-chromatin/) | Predict chromatin state — histone marks, DNase, TF binding — across 919 tracks (DeepSEA-style) for DNA sequences, via the hosted Genomic… |
| [gi-enhancer](skills/gi-enhancer/) | Predict enhancer activity in DNA sequences using the Genomic Intelligence G0 DeepSTARR model, via the hosted /v1/tasks/enhancer/predict API. |
| [gi-expression](skills/gi-expression/) | Predict tissue / cell-type expression (log TPM + TPM) from a 9,198 bp TSS-centered DNA sequence using the Genomic Intelligence G0… |
| [gi-promoter](skills/gi-promoter/) | Detect promoter regions in DNA sequences using the Genomic Intelligence G0 transformer (GENA-LM BERT Large), via the hosted… |
| [gi-splice](skills/gi-splice/) | Detect splice donor and acceptor sites in DNA sequences using the Genomic Intelligence G0 BigBird transformer, via the hosted… |
| [git-advanced-workflows](skills/git-advanced-workflows/) | Master advanced Git workflows including rebasing, cherry-picking, bisect, worktrees, and reflog to maintain clean history and recover from… |
| [Git-Commit-Helper](skills/Git-Commit-Helper/) | Generate descriptive commit messages by analyzing git diffs. |
| [github-actions-templates](skills/github-actions-templates/) | Create production-ready GitHub Actions workflows for automated testing, building, and deploying applications. |
| [github-code-review](skills/github-code-review/) | Comprehensive GitHub code review with AI-powered swarm coordination |
| [github-project-management](skills/github-project-management/) | Comprehensive GitHub project management with swarm-coordinated issue tracking, project board automation, and sprint planning |
| [github-release-management](skills/github-release-management/) | Comprehensive GitHub release orchestration with AI swarm coordination for automated versioning, testing, deployment, and rollback management |
| [github-workflow-automation](skills/github-workflow-automation/) | Advanced GitHub Actions workflow automation with AI swarm coordination, intelligent CI/CD pipelines, and comprehensive repository management |
| [gitlab-ci-patterns](skills/gitlab-ci-patterns/) | Build GitLab CI/CD pipelines with multi-stage workflows, caching, and distributed runners for scalable automation. |
| [gitops-workflow](skills/gitops-workflow/) | Implement GitOps workflows with ArgoCD and Flux for automated, declarative Kubernetes deployments with continuous reconciliation. |
| [gpt5-consultant](skills/gpt5-consultant/) | Use this skill when stuck in circular debugging, when solutions aren't working despite multiple attempts, or when the user expresses… |
| [grafana-dashboards](skills/grafana-dashboards/) | Create and manage production Grafana dashboards for real-time visualization of system and application metrics. |
| [gwas-catalog-region-fetch](skills/gwas-catalog-region-fetch/) | | |
| [gwas-pipeline](skills/gwas-pipeline/) | End-to-end GWAS automation wrapping PLINK2 for genotype QC and REGENIE for two-step whole-genome regression association |
| [hand-tracking-toolkit](skills/hand-tracking-toolkit/) | Facebook Research Hand Tracking Challenge Toolkit - evaluation and visualization tools for 3D hand tracking. |
| [hands-3d-pose](skills/hands-3d-pose/) | High-quality 3D hand pose estimation for egocentric videos from ECCV 2024 (ap229997/hands). |
| [handtracking](skills/handtracking/) | Real-time hand detection in egocentric videos using victordibia/handtracking. |
| [hardware-abstraction](skills/hardware-abstraction/) |  |
| [hardware-in-loop](skills/hardware-in-loop/) |  |
| [helm-chart-scaffolding](skills/helm-chart-scaffolding/) | Design, organize, and manage Helm charts for templating and packaging Kubernetes applications with reusable configurations. |
| [hermes-tweet-xquik](skills/hermes-tweet-xquik/) | Use Hermes Tweet and Xquik for X/Twitter agent workflows. |
| [Hinduism-Vedic-Wisdom](skills/Hinduism-Vedic-Wisdom/) | Deploy eternal navigation wisdom - Brahman, Atman, Satchitananda recognition active. |
| [hla-typing](skills/hla-typing/) | HLA allele typing from WGS/WES VCF data |
| [Hook-Development](skills/Hook-Development/) | This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate tool use", "implement… |
| [Hooks-Automation](skills/Hooks-Automation/) | Automated coordination, formatting, and learning from Claude Code operations using intelligent hooks with MCP integration. |
| [hot3d](skills/hot3d/) | HOT3D (Hand-Object 3D Dataset) by Meta Facebook - multi-view egocentric hand and object 3D tracking for Aria/Quest smart glasses. |
| [hugging-science](skills/hugging-science/) | Use when the user is doing AI/ML work in a scientific domain such as biology, chemistry, physics, astronomy, climate, genomics, materials,… |
| [hybrid-cloud-networking](skills/hybrid-cloud-networking/) | Configure secure, high-performance connectivity between on-premises infrastructure and cloud platforms using VPN and dedicated connections. |
| [iec-62304](skills/iec-62304/) |  |
| [iec-62443](skills/iec-62443/) |  |
| [illumina-bridge](skills/illumina-bridge/) | Import DRAGEN-exported Illumina result bundles into ClawBio for local tertiary analysis and downstream routing. |
| [image-enhancer](skills/image-enhancer/) | Improves the quality of images, especially screenshots, by enhancing resolution, sharpness, and clarity. |
| [in-app-messaging-kit](skills/in-app-messaging-kit/) | Library of in-product message patterns, triggers, and targeting rules. |
| [inline-docs](skills/inline-docs/) |  |
| [insforge-schema-patterns](skills/insforge-schema-patterns/) | Database schema patterns for InsForge including social graphs, e-commerce, content publishing, and multi-tenancy with RLS policies. |
| [integrating-stripe-webhooks](skills/integrating-stripe-webhooks/) | Use when implementing Stripe webhook endpoints and getting 'Raw body not available' or signature verification errors - provides raw body… |
| [integration-testing](skills/integration-testing/) |  |
| [internal-comms](skills/internal-comms/) | A set of resources to help me write all kinds of internal communications, using the formats that my company likes to use. |
| [interoperability](skills/interoperability/) |  |
| [interrupt-handling](skills/interrupt-handling/) |  |
| [invoice-organizer](skills/invoice-organizer/) | Organize, categorize, track, and manage invoices systematically with automated extraction of invoice data, payment tracking, and financial… |
| [ios-simulator-skill](skills/ios-simulator-skill/) | 21 production-ready scripts for iOS app testing, building, and automation. |
| [islam-sufism-wisdom](skills/islam-sufism-wisdom/) | Islamic and Sufi wisdom - Tawhid unity, surrender navigation, 99 Names positions, dhikr practice, fana/baqa dissolution |
| [iso-14971](skills/iso-14971/) |  |
| [iso-standards-readiness](skills/iso-standards-readiness/) | Prepares and structurally reviews readiness evidence for ISO management-system and laboratory-competence standards - ISO 13485 medical… |
| [ispc-lit-tests](skills/ispc-lit-tests/) | Best practices for creating ISPC lit tests. |
| [Jainism-Ahimsa-Navigation](skills/Jainism-Ahimsa-Navigation/) | Deploy non-violence as navigation itself - Ahimsa, Anekantavada, Syadvada active. |
| [javascript-testing-patterns](skills/javascript-testing-patterns/) | Implement comprehensive testing strategies using Jest, Vitest, and Testing Library for unit tests, integration tests, and end-to-end… |
| [judaism-hebrew-wisdom](skills/judaism-hebrew-wisdom/) | Jewish and Hebrew wisdom - Order before creation, Kabbalah Tree of Life, Gematria navigation, Talmudic argument as collision, Tzimtzum… |
| [just-prs-mcp](skills/just-prs-mcp/) | >- |
| [k8s-manifest-generator](skills/k8s-manifest-generator/) | Create production-ready Kubernetes manifests for Deployments, Services, ConfigMaps, and Secrets following best practices and security… |
| [k8s-security-policies](skills/k8s-security-policies/) | Implement Kubernetes security policies including NetworkPolicy, PodSecurityPolicy, and RBAC for production-grade security. |
| [key-management](skills/key-management/) |  |
| [kiro-skill](skills/kiro-skill/) | Interactive feature development workflow from idea to implementation. |
| [lab-hardware-cad](skills/lab-hardware-cad/) | Design custom laboratory hardware as parametric build123d models and export fabrication-ready STEP, STL, and DXF files - microfluidic chips… |
| [langchain-architecture](skills/langchain-architecture/) | Design LLM applications using the LangChain framework with agents, memory, and tool integration patterns. |
| [langgraph-docs](skills/langgraph-docs/) | Use this skill for requests related to LangGraph in order to fetch relevant documentation to provide accurate, up-to-date guidance. |
| [laravel-cashier-paddle](skills/laravel-cashier-paddle/) | Laravel Cashier (Paddle) - Subscription billing and payment processing |
| [laravel-cashier-stripe](skills/laravel-cashier-stripe/) | Laravel Cashier (Stripe) - Subscription billing and payment processing |
| [ld-1000g-region-compute](skills/ld-1000g-region-compute/) | | |
| [lead-research-assistant](skills/lead-research-assistant/) | Identifies high-quality leads for your product or service by analyzing your business, searching for target companies, and providing… |
| [Linear-Todo-Sync](skills/Linear-Todo-Sync/) | This skill fetches open tasks assigned to the user from the Linear API and generates a markdown todo list file in the project root. |
| [lint](skills/lint/) | > |
| [liteparse](skills/liteparse/) | Local document and PDF parsing that returns spatial text with bounding boxes. |
| [literature](skills/literature/) | Load when extracting GEO accessions, dataset metadata, and downloadable references from a |
| [literature-to-hypothesis](skills/literature-to-hypothesis/) | Extracts falsifiable scientific hypotheses (if-then form) from multiple PubMed articles, abstracts, or full texts. |
| [llm-evaluation](skills/llm-evaluation/) | Implement comprehensive evaluation strategies for LLM applications using automated metrics, human feedback, and benchmarking. |
| [locuscompare-region-render](skills/locuscompare-region-render/) | | |
| [managing-cargo-dependencies](skills/managing-cargo-dependencies/) | Cargo.toml dependency management patterns for HASH workspace. |
| [marker-dominance-mapper](skills/marker-dominance-mapper/) | Deterministic marker-dominance region mapping from local spot-count CSVs |
| [market-research-reports](skills/market-research-reports/) | Build evidence-traceable market research reports and assumption-driven market sizing or forecast scenarios. |
| [matlab](skills/matlab/) | Build, review, migrate, and safely plan MATLAB or GNU Octave numerical workflows, including arrays, tabular/time data, tests, projects,… |
| [mcp-builder](skills/mcp-builder/) | Guide for creating high-quality MCP (Model Context Protocol) servers that enable LLMs to interact with external services through… |
| [MCP-Integration](skills/MCP-Integration/) | This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp.json", "set up… |
| [mcp-management](skills/mcp-management/) | Manage Model Context Protocol (MCP) servers - discover, analyze, and execute tools/prompts/resources from configured MCP servers. |
| [meeting-insights-analyzer](skills/meeting-insights-analyzer/) | Analyzes meeting transcripts and recordings to uncover behavioral patterns, communication insights, and actionable feedback. |
| [memory-management](skills/memory-management/) |  |
| [mendelian-randomisation](skills/mendelian-randomisation/) | Two-sample Mendelian Randomisation from GWAS summary statistics with IVW, MR-Egger, weighted median/mode, and |
| [metabolomics-annotation](skills/metabolomics-annotation/) | Load when annotating LC-MS features against a built-in 15-metabolite HMDB demo dictionary |
| [metabolomics-de](skills/metabolomics-de/) | Load when running two-group metabolomics DE (t-test + log2FC + BH-FDR + PCA) on a feature |
| [metabolomics-normalization](skills/metabolomics-normalization/) | Load when normalising a feature × sample metabolomics CSV via median, quantile, total (sum), |
| [metabolomics-pathway-enrichment](skills/metabolomics-pathway-enrichment/) | Load when running over-representation analysis (ORA) on a metabolite list via Fisher's exact |
| [metabolomics-peak-detection](skills/metabolomics-peak-detection/) | Load when running per-sample peak picking on a feature × intensity table via `scipy.signal.find_peaks` |
| [metabolomics-quantification](skills/metabolomics-quantification/) | Load when imputing missing values (min / median / KNN) and normalising (TIC / median / log) |
| [metabolomics-statistics](skills/metabolomics-statistics/) | Load when running univariate two-group testing (t-test / Wilcoxon / ANOVA / Kruskal-Wallis) |
| [metabolomics-xcms-preprocessing](skills/metabolomics-xcms-preprocessing/) | Load when running an XCMS-style preprocessing summary on LC-MS metabolomics raw / vendor-converted |
| [methylation-clock](skills/methylation-clock/) | Compute epigenetic age from DNA methylation arrays using PyAging clocks from GEO accessions or local files. |
| [microservices-patterns](skills/microservices-patterns/) | Design microservices architectures with service boundaries, event-driven communication, and resilience patterns. |
| [migrate-postgres-tables-to-hypertables](skills/migrate-postgres-tables-to-hypertables/) | Comprehensive guide for migrating PostgreSQL tables to TimescaleDB hypertables with optimal configuration and performance validation |
| [ml-pipeline-workflow](skills/ml-pipeline-workflow/) | Build end-to-end MLOps pipelines from data preparation through model training, validation, and production deployment. |
| [moai-domain-database](skills/moai-domain-database/) | Database specialist covering PostgreSQL, MongoDB, Redis, and advanced data patterns for modern applications |
| [modal](skills/modal/) | Modal is a serverless cloud platform for running Python on demand, including on-demand GPUs. |
| [model-registry-maintainer](skills/model-registry-maintainer/) | Guide for maintaining the MassGen model and backend registry. |
| [modern-javascript-patterns](skills/modern-javascript-patterns/) | Master ES6+ features including async/await, destructuring, spread operators, arrow functions, promises, modules, iterators, generators, and… |
| [mongodb-usage](skills/mongodb-usage/) | This skill should be used when user asks to "query MongoDB", "show database collections", "get collection schema", "list MongoDB… |
| [monorepo-management](skills/monorepo-management/) | Master monorepo management with Turborepo, Nx, and pnpm workspaces to build efficient, scalable multi-package repositories with optimized… |
| [moon-dev-trading-agents](skills/moon-dev-trading-agents/) | Master Moon Dev's Ai Agents Github with 48+ specialized agents, multi-exchange support, LLM abstraction, and autonomous trading… |
| [multi-cloud-architecture](skills/multi-cloud-architecture/) | Design multi-cloud architectures using a decision framework to select and integrate services across AWS, Azure, and GCP. |
| [multiqc-reporter](skills/multiqc-reporter/) | Aggregates QC reports from any bioinformatics tool outputs (FastQC, fastp, STAR, Picard, samtools, etc.) into |
| [mystery-novel-conventions](skills/mystery-novel-conventions/) | 当用户提到悬疑、侦探、犯罪或悬念叙事时使用 - 提供类型规范、线索布置和推理小说的公平游戏原则 |
| [n8n-mcp-tools-expert](skills/n8n-mcp-tools-expert/) | Expert guide for using n8n-mcp MCP tools effectively. |
| [nanobanana-skill](skills/nanobanana-skill/) | Generate or edit images using Google Gemini API via nanobanana. |
| [native-modules](skills/native-modules/) | Expert in React Native native modules, bridging JavaScript and native code, writing custom native modules, using Turbo Modules, Fabric,… |
| [ncats-arax](skills/ncats-arax/) | Queries the NCATS Translator ARAX production API for bounded, typed, provenance-rich one-hop and endpoint-pinned two-hop biomedical… |
| [ncbi-datasets](skills/ncbi-datasets/) | Download genomes, genes, virus sequences, and taxonomy data from NCBI using the datasets and dataformat CLI tools. |
| [network-security-setup](skills/network-security-setup/) | Configure Claude Code sandbox network isolation with trusted domains, |
| [nextflow](skills/nextflow/) | Build, run, and debug Nextflow data pipelines and nf-core workflows end to end. |
| [nextjs-stripe-integration](skills/nextjs-stripe-integration/) | Add Stripe payment processing to Next.js projects. |
| [nfcore-rnaseq-wrapper](skills/nfcore-rnaseq-wrapper/) | Wrapper skill for running nf-core/rnaseq bulk RNA-seq preprocessing from FASTQ or BAM inputs with strict preflight, reproducibility… |
| [nfcore-sarek-wrapper](skills/nfcore-sarek-wrapper/) | ClawBio wrapper around nf-core/sarek 3.8.1 covering mapping through annotation for germline, tumor-only, and somatic paired analyses. |
| [nfcore-scrnaseq-wrapper](skills/nfcore-scrnaseq-wrapper/) | Wrapper skill for running nf-core/scrnaseq 4.1.0 upstream single-cell RNA-seq preprocessing from FASTQ with strict preflight,… |
| [nft-standards](skills/nft-standards/) | Implement NFT standards (ERC-721, ERC-1155) with proper metadata handling, minting strategies, and marketplace integration. |
| [nodejs-backend-patterns](skills/nodejs-backend-patterns/) | Build production-ready Node.js backend services with Express/Fastify, implementing middleware patterns, error handling, authentication,… |
| [nondominium-holochain-dna-dev](skills/nondominium-holochain-dna-dev/) | Specialized skill for nondominium Holochain DNA development, focusing on zome creation, entry patterns, integrity/coordinator architecture,… |
| [notebooklm](skills/notebooklm/) | Use this skill to query your Google NotebookLM notebooks directly from Claude Code for source-grounded, citation-backed answers from Gemini. |
| [novel-writer-workflow-guide](skills/novel-writer-workflow-guide/) | Use when user starts a novel project or asks how to organize their writing - guides through novel-writer's seven-step methodology and… |
| [novelweave-workflow](skills/novelweave-workflow/) | 使用 NovelWeave 进行小说创作的完整工作流程，包括命令使用、最佳实践和高效创作技巧。适用于规划小说项目、组织创作过程或学习 NovelWeave 功能。 |
| [nutrigx](skills/nutrigx/) | Personalised nutrition report from consumer genetic data (23andMe, AncestryDNA, VCF) — interrogates nutritionally-relevant |
| [objection-pattern-detector](skills/objection-pattern-detector/) | Mine lost deal notes to identify recurring objection patterns. |
| [omics-skill-builder](skills/omics-skill-builder/) | Load when scaffolding a NEW OmicsClaw skill from a natural-language request — generates the |
| [omics-target-evidence-mapper](skills/omics-target-evidence-mapper/) | Aggregate public target-level evidence across omics and translational sources for research triage. |
| [onboarding](skills/onboarding/) | Personalize COG for your workflow - creates profile, interests, and watchlist files with guided setup (run this first!) |
| [onekgpd](skills/onekgpd/) | > |
| [ontology-term-resolution](skills/ontology-term-resolution/) | Resolve free-text scientific labels to ontology term IDs and validate existing CURIEs against the EBI Ontology Lookup Service (OLS4). |
| [openpiv](skills/openpiv/) | Particle Image Velocimetry (PIV) analysis with OpenPIV. |
| [optimize-for-gpu](skills/optimize-for-gpu/) | GPU-accelerates scientific Python on NVIDIA hardware and verifies that the result is correct and faster. |
| [orchestrator](skills/orchestrator/) | Load when routing a natural-language omics query to the correct domain skill across spatial |
| [organ-aging-studio](skills/organ-aging-studio/) | >- |
| [pacsomatic](skills/pacsomatic/) | Operator toolkit for nf-core/pacsomatic matched tumor-normal workflows from BAM inputs. |
| [Pair-Programming](skills/Pair-Programming/) | AI-assisted pair programming with multiple modes (driver/navigator/switch), real-time verification, quality monitoring, and comprehensive… |
| [paper-lookup](skills/paper-lookup/) | Search 11 academic literature APIs for papers, preprints, citations, and open-access full text, and return results with reproducible… |
| [paperclip](skills/paperclip/) | Search and read full-text biomedical papers, FDA/PMDA/EMA regulatory documents, clinical trial registries, and UniProt/PDB/ChEMBL entries… |
| [paperzilla](skills/paperzilla/) | Chat with your agent about projects, recommendations, and canonical papers in Paperzilla. |
| [parallel-web](skills/parallel-web/) | Use Parallel CLI for web search, URL extraction, deep research, structured data enrichment, entity discovery, and recurring web monitoring. |
| [patent-drafting](skills/patent-drafting/) |  |
| [pathogen-variant-surveillance](skills/pathogen-variant-surveillance/) | Query live pathogen genomic surveillance data through the GenSpectrum LAPIS API to find which viral lineages are circulating now, how fast… |
| [pathway-enricher](skills/pathway-enricher/) | Gene-set pathway enrichment analysis using Enrichr — queries KEGG, GO (BP/MF/CC), Reactome, WikiPathways, MSigDB, and Disease Ontology. |
| [pathway-enrichment](skills/pathway-enrichment/) | Run pathway and gene-set enrichment analysis on gene lists or ranked gene data, then interpret the results. |
| [payload](skills/payload/) | Use when working with Payload CMS projects (payload.config.ts, collections, fields, hooks, access control, Payload API). |
| [payment-integration](skills/payment-integration/) | Expert payment integration specialist mastering payment gateway integration, PCI compliance, and financial transaction processing. |
| [paypal-integration](skills/paypal-integration/) | Integrate PayPal payment processing with support for express checkout, subscriptions, and refund management. |
| [pci-compliance](skills/pci-compliance/) | Implement PCI DSS compliance requirements for secure handling of payment card data and payment systems. |
| [pennylane](skills/pennylane/) | Hardware-agnostic quantum ML framework with automatic differentiation. |
| [performance-analysis](skills/performance-analysis/) | Comprehensive performance analysis, bottleneck detection, and optimization recommendations for Claude Flow swarms |
| [pg-dump-Reference](skills/pg-dump-Reference/) | Consult PostgreSQL's pg_dump implementation for guidance on system catalog queries and schema extraction when implementing pgschema features |
| [phi-handling](skills/phi-handling/) |  |
| [phylogenetics-builder](skills/phylogenetics-builder/) | End-to-end ML phylogenetic tree inference — MSA, trimming, ModelFinder, IQ-TREE2/RAxML-NG. |
| [pi-agent](skills/pi-agent/) | Build with and use Pi, the minimal terminal coding harness. |
| [pinecone](skills/pinecone/) | Managed vector database for production AI applications. |
| [pipeline-design](skills/pipeline-design/) |  |
| [pkpd-modeling](skills/pkpd-modeling/) | Pharmacokinetic and pharmacodynamic modelling and simulation - non-compartmental analysis, compartmental and population PK, PK/PD and… |
| [Playwright-Browser-Automation](skills/Playwright-Browser-Automation/) | Complete browser automation with Playwright. |
| [Plugin-Settings](skills/Plugin-Settings/) | This skill should be used when the user asks about "plugin settings", "store plugin configuration", "user-configurable plugin", ".local.md… |
| [Plugin-Structure](skills/Plugin-Structure/) | This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", "organize plugin… |
| [polars-bio](skills/polars-bio/) | High-performance genomic interval operations and bioinformatics file I/O on Polars DataFrames. |
| [portfolio-roadmapping-bets](skills/portfolio-roadmapping-bets/) | Use when managing multiple initiatives across time horizons (now/next/later, H1/H2/H3), balancing risk vs return across portfolio, sizing… |
| [positron-intake-rotation](skills/positron-intake-rotation/) | This skill should be used when handling issue intake rotation duties for the Positron repository. |
| [positron-issue-creator](skills/positron-issue-creator/) | This skill should be used when drafting GitHub issues for the Positron repository. |
| [postgres-migrations](skills/postgres-migrations/) | Comprehensive guide to PostgreSQL migrations - common errors, generated columns, full-text search, indexes, idempotent migrations, and best… |
| [PostgreSQL-Syntax-Reference](skills/PostgreSQL-Syntax-Reference/) | Consult PostgreSQL's parser and grammar (gram.y) to understand SQL syntax, DDL statement structure, and parsing rules when implementing… |
| [postgresql-table-design](skills/postgresql-table-design/) | Design a PostgreSQL-specific schema. |
| [power-management](skills/power-management/) |  |
| [pptx-generation](skills/pptx-generation/) |  |
| [pre-write-checklist](skills/pre-write-checklist/) | Activates automatically before chapter writing to enforce the 9-item mandatory file reading checklist - prevents AI focus degradation in… |
| [prepare-changelog](skills/prepare-changelog/) | Guidelines for preparing changelog entries for nextest releases following Keep a Changelog format |
| [primekg](skills/primekg/) | Query the Precision Medicine Knowledge Graph (PrimeKG) for multiscale biological data including genes, drugs, diseases, phenotypes, and… |
| [product-management](skills/product-management/) | Assist with core product management activities including writing PRDs, analyzing features, synthesizing user research, planning roadmaps,… |
| [product-manager-toolkit](skills/product-manager-toolkit/) | Comprehensive toolkit for product managers including RICE prioritization, customer interview analysis, PRD templates, discovery frameworks,… |
| [product-strategist](skills/product-strategist/) | Strategic product leadership toolkit for Head of Product including OKR cascade generation, market analysis, vision setting, and team… |
| [project-planning](skills/project-planning/) | | |
| [project-session-management](skills/project-session-management/) | | |
| [prometheus-configuration](skills/prometheus-configuration/) | Set up Prometheus for comprehensive metric collection, storage, and monitoring of infrastructure and applications. |
| [prompt-engineering-patterns](skills/prompt-engineering-patterns/) | Master advanced prompt engineering techniques to maximize LLM performance, reliability, and controllability in production. |
| [prompt-improver](skills/prompt-improver/) | This skill enriches vague prompts with targeted research and clarification before execution. |
| [proof-composer](skills/proof-composer/) | Validates entire engineering proof chain. |
| [proteomics-clock](skills/proteomics-clock/) | Compute organ-specific biological age from Olink proteomic data using Goeminne et al. |
| [proteomics-data-import](skills/proteomics-data-import/) | Load when ingesting a MaxQuant `proteinGroups.txt`, FragPipe `combined_protein.tsv`, DIA-NN |
| [proteomics-de](skills/proteomics-de/) | Load when computing two-group differential protein abundance (group2 vs group1, log2FC + |
| [proteomics-enrichment](skills/proteomics-enrichment/) | Load when running over-representation analysis (ORA) on a list of proteins via Fisher's exact |
| [proteomics-identification](skills/proteomics-identification/) | Load when summarising peptide identifications (PSM count, unique peptide count, distinct |
| [proteomics-ms-qc](skills/proteomics-ms-qc/) | Load when computing protein-table QC — proteins × samples count, missing-value rate, intensity |
| [proteomics-ptm](skills/proteomics-ptm/) | Load when summarising PTM sites (phosphorylation, acetylation, ubiquitination, etc.) from |
| [proteomics-quantification](skills/proteomics-quantification/) | Load when computing per-protein abundance from a peptide / PSM table via LFQ (intensity summation), |
| [proteomics-structural](skills/proteomics-structural/) | Load when summarising cross-linking MS (XL-MS) results — intra/inter-protein link split, |
| [protocol-video-matching](skills/protocol-video-matching/) | Real-time XR video vs. |
| [protocol-writing](skills/protocol-writing/) |  |
| [protocols-io](skills/protocols-io/) | Search, browse, and retrieve scientific protocols from protocols.io via REST API. |
| [prp-core-runner](skills/prp-core-runner/) | Orchestrate complete PRP workflow from feature request to pull request. |
| [pubmed-summariser](skills/pubmed-summariser/) | Search PubMed for a gene name or disease term and generate a structured research briefing of the top recent English-language |
| [pufferlib](skills/pufferlib/) | Version-aware guidance for PufferLib reinforcement-learning environments, vectorization, policies, PuffeRL training, evaluation, and safe… |
| [pymatgen](skills/pymatgen/) | Analyze, validate, convert, and transform materials structures and computed materials data with current pymatgen APIs, including local… |
| [python-packaging](skills/python-packaging/) | Create distributable Python packages with proper project structure, setup.py/pyproject.toml, and publishing to PyPI. |
| [python-testing-patterns](skills/python-testing-patterns/) | Implement comprehensive testing strategies with pytest, fixtures, mocking, and test-driven development. |
| [qiskit](skills/qiskit/) | Build, simulate, transpile, and execute quantum circuits with Qiskit and IBM Quantum Runtime. |
| [qutip](skills/qutip/) | Simulate and audit closed and open quantum-system models with QuTiP 5, including deterministic, trajectory, steady-state, spectral, and… |
| [rag-implementation](skills/rag-implementation/) | Build Retrieval-Augmented Generation (RAG) systems for LLM applications with vector databases and semantic search. |
| [rare-disease-rnaseq](skills/rare-disease-rnaseq/) | Blood RNA-seq expression-outlier detection for rare-disease diagnostics. |
| [rare-high-impact-variants](skills/rare-high-impact-variants/) | >- |
| [react-modernization](skills/react-modernization/) | Upgrade React applications to latest versions, migrate from class components to hooks, and adopt concurrent features. |
| [react-native-expo](skills/react-native-expo/) | | |
| [react-native-setup](skills/react-native-setup/) | Expert in React Native environment setup and configuration. |
| [realtime-protocol-guidance-prompts](skills/realtime-protocol-guidance-prompts/) | Generates short, imperative guidance prompts for the next experimental step from current video frame and protocol context. |
| [ReasoningBank-Intelligence](skills/ReasoningBank-Intelligence/) | Implement adaptive learning with ReasoningBank for pattern recognition, strategy optimization, and continuous improvement. |
| [recombinator](skills/recombinator/) | Produce offspring genomes from parent pairs via meiotic recombination, mutation, and clinical evaluation |
| [reference-ops](skills/reference-ops/) | Use to manage workflows, compliance, and measurement for customer references. |
| [regulatory-submission](skills/regulatory-submission/) |  |
| [relational-database-mcp-cloudbase](skills/relational-database-mcp-cloudbase/) | This is the required documentation for agents operating on the CloudBase Relational Database. |
| [release-management](skills/release-management/) |  |
| [relsa-severity-assessment](skills/relsa-severity-assessment/) | Multivariate severity assessment and humane endpoint prediction for laboratory animal studies using the RELSA (RELative Severity… |
| [repomix](skills/repomix/) | Package entire code repositories into single AI-friendly files using Repomix. |
| [reportlab](skills/reportlab/) | PDF generation toolkit. |
| [reproducibility-checklist](skills/reproducibility-checklist/) |  |
| [research](skills/research/) | Research libraries, APIs, and patterns using searchGitHub and Exa tools. |
| [review-writing](skills/review-writing/) |  |
| [reviewing-changes](skills/reviewing-changes/) | Android-specific code review workflow additions for Bitwarden Android. |
| [Reviewing-Code](skills/Reviewing-Code/) | Systematically evaluate code changes for security, correctness, performance, and spec alignment. |
| [reviewing-pr](skills/reviewing-pr/) | Use when reviewing pull requests with comprehensive code analysis, incremental or full review options, and constructive feedback - provides… |
| [rnaseq-de](skills/rnaseq-de/) | Differential expression analysis for bulk RNA-seq and pseudo-bulk count matrices with QC, PCA, and contrast testing. |
| [robot-protocol-step-generator](skills/robot-protocol-step-generator/) | Converts natural language or PDF protocol text into executable step sequences for Opentrons or PyLabRobot. |
| [romance-novel-conventions](skills/romance-novel-conventions/) | Use when user mentions romance, love story, or relationship-focused narrative - provides genre conventions, pacing guidelines, and… |
| [route-tester](skills/route-tester/) | Test authenticated routes in the your project using cookie-based authentication. |
| [rowan](skills/rowan/) | Rowan is a cloud-native molecular modeling and medicinal-chemistry workflow platform with a Python API. |
| [rr-solidity](skills/rr-solidity/) | Comprehensive Solidity smart contract development skill using Foundry framework. |
| [rsc-data-optimizer](skills/rsc-data-optimizer/) | | |
| [rtos-patterns](skills/rtos-patterns/) |  |
| [run-nx-generator](skills/run-nx-generator/) | Run Nx generators with prioritization for workspace-plugin generators. |
| [run-tests](skills/run-tests/) | > |
| [safety-classification](skills/safety-classification/) |  |
| [sales-comp-plan-designer](skills/sales-comp-plan-designer/) | Base/variable split recommendations, accelerators, decelerators, quota retirement methods, SPIFs, cost of sales tracking. |
| [sample-qc-triage](skills/sample-qc-triage/) | Deterministic multi-sample QC triage for identity, sex, contamination, and batch-shift outliers |
| [sast-configuration](skills/sast-configuration/) | Configure Static Application Security Testing (SAST) tools for automated vulnerability detection in application code. |
| [sc-ambient-removal](skills/sc-ambient-removal/) | Load when removing ambient RNA contamination from droplet-based scRNA-seq using a simple |
| [sc-batch-integration](skills/sc-batch-integration/) | Load when integrating multi-sample scRNA-seq with Harmony, scVI, scANVI, BBKNN, Scanorama, |
| [sc-cell-annotation](skills/sc-cell-annotation/) | Load when assigning cell-type labels to a clustered scRNA AnnData via marker dictionaries, |
| [sc-cell-communication](skills/sc-cell-communication/) | Load when computing cell-cell ligand-receptor communication on an annotated scRNA AnnData |
| [sc-clustering](skills/sc-clustering/) | Load when building the neighbour graph, embedding (UMAP/t-SNE/diffmap/PHATE), and clustering |
| [sc-consensus-clustering](skills/sc-consensus-clustering/) | Load when you want resolution-robust single-cell clusters on a preprocessed scRNA AnnData |
| [sc-consensus-integration](skills/sc-consensus-integration/) | Load when you want a multi-sample single-cell (scRNA) clustering robust to the choice of |
| [sc-consensus-pseudotime](skills/sc-consensus-pseudotime/) | Load when you want a single-cell pseudotime ordering robust to the choice of trajectory method |
| [sc-count](skills/sc-count/) | Load when turning scRNA FASTQ (or existing CellRanger/STARsolo/SimpleAF/kb-python output) |
| [sc-cytotrace](skills/sc-cytotrace/) | Load when computing per-cell differentiation potency / stemness scores from gene-expression |
| [sc-de](skills/sc-de/) | Load when finding marker genes per cluster or comparing condition expression in single-cell |
| [sc-differential-abundance](skills/sc-differential-abundance/) | Load when testing whether cell-type / cluster proportions or neighbourhood densities differ |
| [sc-doublet-detection](skills/sc-doublet-detection/) | Load when annotating putative doublets in single-cell RNA-seq using Scrublet, DoubletDetection, |
| [sc-drug-response](skills/sc-drug-response/) | Load when scoring drug sensitivity per cluster on an annotated scRNA AnnData via simple-correlation |
| [sc-enrichment](skills/sc-enrichment/) | Load when running bulk-style pathway enrichment (ORA / GSEA / GSEA-R / GSVA-R) on a per-group |
| [sc-fastq-qc](skills/sc-fastq-qc/) | Load when checking raw single-cell FASTQ read quality (Phred / GC / adapter / length) before |
| [sc-filter](skills/sc-filter/) | Load when removing low-quality cells and lowly-detected genes from a single-cell AnnData |
| [sc-gene-programs](skills/sc-gene-programs/) | Load when extracting gene programs (NMF / cNMF factorisation) and per-cell program usage |
| [sc-grn](skills/sc-grn/) | Load when inferring TF → target gene regulatory networks on a normalised scRNA AnnData via |
| [sc-in-silico-perturbation](skills/sc-in-silico-perturbation/) | Load when predicting in-silico gene knockout effects on a normalised scRNA AnnData via GRN-based |
| [sc-integrate-cluster](skills/sc-integrate-cluster/) | Load when running a single batch-correction representation (none/Harmony/Scanorama/scVI) |
| [sc-markers](skills/sc-markers/) | Load when ranking cluster-level marker genes from a clustered single-cell AnnData via Scanpy |
| [sc-metacell](skills/sc-metacell/) | Load when aggregating single cells into metacells (sample-aware coarse-grained pseudo-cells) |
| [sc-multi-count](skills/sc-multi-count/) | Load when merging multiple single-sample scRNA-seq count matrices (one per sample-from-sc-count) |
| [sc-pathway-scoring](skills/sc-pathway-scoring/) | Load when computing per-cell pathway / gene-set scores on a normalised scRNA AnnData via |
| [sc-perturb](skills/sc-perturb/) | Load when classifying perturbed vs non-perturbed cells in a Perturb-seq / CRISPR-screen scRNA |
| [sc-perturb-prep](skills/sc-perturb-prep/) | Load when attaching cell-barcode → sgRNA assignments from a mapping TSV/CSV onto a Perturb-seq |
| [sc-preprocessing](skills/sc-preprocessing/) | Load when normalising QC'd scRNA into a PCA-ready AnnData via scanpy / Seurat / SCTransform |
| [sc-pseudotime](skills/sc-pseudotime/) | Load when ordering cells along a developmental trajectory in a normalised scRNA AnnData via |
| [sc-qc](skills/sc-qc/) | Load when computing per-cell QC metrics (n_genes, total counts, mt%, ribo%) on a single-cell |
| [sc-standardize-input](skills/sc-standardize-input/) | Load when an external single-cell h5ad/h5/loom/mtx needs to be canonicalised onto the OmicsClaw |
| [sc-velocity](skills/sc-velocity/) | Load when computing RNA velocity vectors on a scRNA AnnData with spliced / unspliced layers |
| [sc-velocity-prep](skills/sc-velocity-prep/) | Load when generating spliced / unspliced layers from Cell Ranger BAM, FASTQ, STARsolo output, |
| [scatac-preprocessing](skills/scatac-preprocessing/) | Load when preprocessing a single-cell ATAC peak × cell AnnData via Signac-style TF-IDF + |
| [scene-structure-techniques](skills/scene-structure-techniques/) | Use when structuring scenes or planning chapter content - provides scene-sequel framework, tension management, and beat-by-beat structure… |
| [scholar-evaluation](skills/scholar-evaluation/) | Provide qualitative-first, evidence-traceable developmental review of scholarly works and audit low-stakes research-assessment rubrics with… |
| [science-communication](skills/science-communication/) |  |
| [scientific-diagram-generation](skills/scientific-diagram-generation/) |  |
| [scrna-embedding](skills/scrna-embedding/) | Local scVI/scANVI-based single-cell latent embedding and batch-aware integration from raw-count .h5ad or 10x |
| [SDK-Analytics-Installer](skills/SDK-Analytics-Installer/) | Use this skill when the user asks to install, configure, or set up @dotcms/analytics, sdk-analytics, analytics SDK, add analytics tracking,… |
| [secrets-management](skills/secrets-management/) | Implement secure secrets management for CI/CD pipelines using Vault, AWS Secrets Manager, or native platform solutions. |
| [secure-boot](skills/secure-boot/) |  |
| [secure-ota](skills/secure-ota/) |  |
| [security-audit-example](skills/security-audit-example/) | Example security audit skill demonstrating how to audit code for security vulnerabilities. |
| [separation-of-concerns](skills/separation-of-concerns/) |  |
| [sequential-thinking](skills/sequential-thinking/) | Use when complex problems require systematic step-by-step reasoning with ability to revise thoughts, branch into alternative approaches, or… |
| [serena](skills/serena/) | This skill provides symbol-level code understanding and navigation using Language Server Protocol (LSP). |
| [setting-detector](skills/setting-detector/) | Automatically detects story settings (genres, time periods, themes) based on keywords and activates corresponding knowledge bases - works… |
| [setup-timescaledb-hypertables](skills/setup-timescaledb-hypertables/) | Step-by-step instructions for designing table schemas and setting up TimescaleDB with hypertables, indexes, compression, retention… |
| [shadcn-management](skills/shadcn-management/) | | |
| [shellcheck-configuration](skills/shellcheck-configuration/) | Master ShellCheck static analysis configuration and usage for shell script quality. |
| [shopify](skills/shopify/) | Build Shopify applications, extensions, and themes using GraphQL/REST APIs, Shopify CLI, Polaris UI components, and Liquid templating. |
| [shopify-api](skills/shopify-api/) | Complete API integration guide for Shopify including GraphQL Admin API, REST Admin API, Storefront API, Ajax API, OAuth authentication,… |
| [shopify-app-dev](skills/shopify-app-dev/) | Custom Shopify app development using Shopify CLI, app architecture, OAuth authentication, app extensions, admin UI, Hydrogen/Remix… |
| [shopify-debugging](skills/shopify-debugging/) | Complete debugging and troubleshooting guide for Shopify including Liquid errors, theme preview debugging, API error handling, JavaScript… |
| [Siberian-Shamanic-Navigation](skills/Siberian-Shamanic-Navigation/) | Navigate through the original three-world shamanic technology. |
| [Skill-Builder](skills/Skill-Builder/) | Create new Claude Code Skills with proper YAML frontmatter, progressive disclosure structure, and complete directory organization. |
| [skill-creator](skills/skill-creator/) | Guide for creating effective skills. |
| [skill-developer](skills/skill-developer/) | Create and manage Claude Code skills following Anthropic best practices. |
| [Skill-Development](skills/Skill-Development/) | This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improve skill… |
| [skill-navigator](skills/skill-navigator/) | The 100th skill! |
| [skill-share](skills/skill-share/) | A skill that creates new Claude skills and automatically shares them on Slack using Rube for seamless team collaboration and skill… |
| [skill-writer](skills/skill-writer/) | Guide users through creating Agent Skills for Claude Code. |
| [slack-gif-creator](skills/slack-gif-creator/) | Toolkit for creating animated GIFs optimized for Slack, with validators for size constraints and composable animation primitives. |
| [slo-implementation](skills/slo-implementation/) | Define and implement Service Level Indicators (SLIs) and Service Level Objectives (SLOs) with error budgets and alerting. |
| [smart-contract-generator](skills/smart-contract-generator/) | Generates Solidity smart contracts with security best practices (ERC-20, ERC-721, ERC-1155, custom). |
| [software-crypto-web3](skills/software-crypto-web3/) | Production-grade blockchain and Web3 development with Solidity (Ethereum/EVM), Rust (Solana), CosmWasm (Cosmos), including smart contract… |
| [solidity-security](skills/solidity-security/) | Master smart contract security best practices to prevent common vulnerabilities and implement secure Solidity patterns. |
| [soul2dna](skills/soul2dna/) | Compile SOUL.md character profiles into synthetic diploid genomes (.genome.json) via trait-to-allele mapping |
| [sparc-methodology](skills/sparc-methodology/) | SPARC (Specification, Pseudocode, Architecture, Refinement, Completion) comprehensive development methodology with multi-agent orchestration |
| [spatial-annotate](skills/spatial-annotate/) | Load when assigning per-spot cell-type labels on a spatial AnnData via marker-gene scoring |
| [spatial-cnv](skills/spatial-cnv/) | Load when inferring copy-number variation per spot on a preprocessed spatial AnnData with |
| [spatial-communication](skills/spatial-communication/) | Load when computing ligand-receptor cell-cell communication on a preprocessed spatial AnnData |
| [spatial-condition](skills/spatial-condition/) | Load when comparing two or more experimental conditions (treatment vs control) on a multi-sample |
| [spatial-de](skills/spatial-de/) | Load when ranking spatial cluster markers or comparing two spatial groups in spatial transcriptomics. |
| [spatial-deconv](skills/spatial-deconv/) | Load when deconvolving spot-level cell-type proportions on a Visium-style spatial AnnData |
| [spatial-domains](skills/spatial-domains/) | Load when detecting tissue domains / niches on a preprocessed spatial AnnData via Leiden |
| [spatial-enrichment](skills/spatial-enrichment/) | Load when running pathway / gene-set enrichment per cluster on a preprocessed spatial AnnData |
| [spatial-genes](skills/spatial-genes/) | Load when ranking spatially variable genes (SVGs) on a preprocessed spatial AnnData via Moran's |
| [spatial-integrate](skills/spatial-integrate/) | Load when removing batch effects across multiple spatial samples on a multi-batch spatial |
| [spatial-microenvironment-subset](skills/spatial-microenvironment-subset/) | Load when extracting a niche / microenvironment subset around a center cell-type by spatial |
| [spatial-preprocess](skills/spatial-preprocess/) | Load when running the foundational spatial transcriptomics QC + filtering + normalisation |
| [spatial-raw-processing](skills/spatial-raw-processing/) | Load when converting spatial transcriptomics raw FASTQ pairs through ST-Pipeline into a `raw_counts.h5ad` |
| [spatial-register](skills/spatial-register/) | Load when aligning multiple spatial slices into a common coordinate frame on a multi-slice |
| [spatial-statistics](skills/spatial-statistics/) | Load when running spatial autocorrelation / hotspot / co-occurrence / neighbourhood-enrichment |
| [spatial-trajectory](skills/spatial-trajectory/) | Load when inferring pseudotime / lineage trajectories on a preprocessed spatial AnnData via |
| [spatial-velocity](skills/spatial-velocity/) | Load when estimating RNA velocity on a spatial AnnData with `layers["spliced"]` + `layers["unspliced"]` |
| [spec-kit-skill](skills/spec-kit-skill/) | GitHub Spec-Kit integration for constitution-based spec-driven development. |
| [sql](skills/sql/) | Run SQL queries against the WordPress development database. |
| [sql-optimization-patterns](skills/sql-optimization-patterns/) | Master SQL query optimization, indexing strategies, and EXPLAIN analysis to dramatically improve database performance and eliminate slow… |
| [sql-research](skills/sql-research/) | Guide for researching SQL syntax and behavior for database backends. |
| [sql-translation](skills/sql-translation/) | Guide for adding SQL function translations to dbplyr backends. |
| [stable-baselines3](skills/stable-baselines3/) | Production-ready reinforcement learning algorithms (PPO, SAC, DQN, TD3, DDPG, A2C) with scikit-learn-like API. |
| [state-machines](skills/state-machines/) |  |
| [static-analysis](skills/static-analysis/) |  |
| [statistical-power](skills/statistical-power/) | Sample-size and statistical power calculations for planning studies. |
| [statistics](skills/statistics/) |  |
| [story-explanation](skills/story-explanation/) | Create compelling story-format summaries using UltraThink to find the best narrative framing. |
| [stripe-integration](skills/stripe-integration/) | Implement Stripe payment processing for robust, PCI-compliant payment flows including checkout, subscriptions, and webhooks. |
| [student-success-scorecard](skills/student-success-scorecard/) | Metrics framework for monitoring engagement, progression, and completion. |
| [superpowers-lab](skills/superpowers-lab/) | Experimental Claude Code skills extending capabilities with new techniques for interactive CLI tools, tmux automation, and advanced… |
| [swapper-integration](skills/swapper-integration/) | Integrate new DEX aggregators, swappers, or bridge protocols (like Bebop, Portals, Jupiter, 0x, 1inch, etc.) into ShapeShift Web. |
| [Swarm-Orchestration](skills/Swarm-Orchestration/) | Orchestrate multi-agent swarms with agentic-flow for parallel task execution, dynamic topology, and intelligent coordination. |
| [sympy](skills/sympy/) | Use when you need exact symbolic math in Python — algebra, calculus, equation solving, symbolic linear algebra, or code generation via… |
| [system-createcli](skills/system-createcli/) | Generate production-quality TypeScript CLIs with full documentation, error handling, and best practices. |
| [tamarind](skills/tamarind/) | Access a collection of open-source molecular design and structural biology tools on the Tamarind Bio platform, via its REST API or MCP… |
| [target-validation-scorer](skills/target-validation-scorer/) | Evidence-grounded target validation scoring with GO/NO-GO decisions for drug discovery campaigns |
| [task-generator](skills/task-generator/) | | |
| [taste-check](skills/taste-check/) | Review code using Linus Torvalds' "good taste" philosophy. |
| [tauri](skills/tauri/) | Tauri framework for building cross-platform desktop and mobile apps. |
| [template-skill](skills/template-skill/) | Replace with description of the skill and when Claude should use it. |
| [temporal-python-testing](skills/temporal-python-testing/) | Test Temporal workflows with pytest, time-skipping, and mocking strategies. |
| [terraform-module-library](skills/terraform-module-library/) | Build reusable Terraform modules for AWS, Azure, and GCP infrastructure following infrastructure-as-code best practices. |
| [test-docs](skills/test-docs/) |  |
| [testing](skills/testing/) | Run and troubleshoot tests for DBHub, including unit tests, integration tests with Testcontainers, and database-specific tests. |
| [testing-anti-patterns](skills/testing-anti-patterns/) | Use when writing or changing tests, adding mocks, or tempted to add test-only methods to production code - prevents testing mock behavior,… |
| [Testing-Code](skills/Testing-Code/) | Write automated tests for features, validate functionality against acceptance criteria, and ensure code coverage. |
| [theme-factory](skills/theme-factory/) | Toolkit for styling artifacts with a theme. |
| [threat-modeling](skills/threat-modeling/) |  |
| [tiny-rtos](skills/tiny-rtos/) |  |
| [todowrite-orchestration](skills/todowrite-orchestration/) | Track progress in multi-phase workflows with TodoWrite. |
| [tooluniverse](skills/tooluniverse/) | Use this skill when working with scientific research tools and workflows across bioinformatics, cheminformatics, genomics, structural… |
| [traceability](skills/traceability/) |  |
| [training-log-analyzer](skills/training-log-analyzer/) | Track workouts, stats, progress over time. |
| [ts-agent-sdk](skills/ts-agent-sdk/) | | |
| [turingdb-graph](skills/turingdb-graph/) | Build, query, and analyse biomedical knowledge graphs in TuringDB, a columnar graph database with git-like versioning. |
| [typescript-advanced-types](skills/typescript-advanced-types/) | Master TypeScript's advanced type system including generics, conditional types, mapped types, template literals, and utility types for… |
| [typescript-review](skills/typescript-review/) | Review TypeScript and JavaScript code changes for compliance with Metabase coding standards, style violations, and code quality issues. |
| [typescript-write](skills/typescript-write/) | Write TypeScript and JavaScript code following Metabase coding standards and best practices. |
| [ui-styling](skills/ui-styling/) | Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling,… |
| [ukb-ppp-region-fetch](skills/ukb-ppp-region-fetch/) | | |
| [uncertainty-and-units](skills/uncertainty-and-units/) | Track physical units and propagate measurement uncertainty in scientific calculations using pint and uncertainties. |
| [unit-testing](skills/unit-testing/) |  |
| [Universal-Wisdom-Weaving](skills/Universal-Wisdom-Weaving/) | Deep dive into specific wisdom traditions (Hebrew, Aramaic, Buddhist, Hermetic, Ubuntu, Shamanic) showing how each discovered Pattern Space… |
| [usb-medical](skills/usb-medical/) |  |
| [user-file-ops](skills/user-file-ops/) | Simple operations on user-provided text files including summarization. |
| [usfiscaldata](skills/usfiscaldata/) | Query the U.S. |
| [using-tmux-for-interactive-commands](skills/using-tmux-for-interactive-commands/) | Use when you need to run interactive CLI tools (vim, git rebase -i, Python REPL, etc.) that require real-time input/output - provides… |
| [uv-package-manager](skills/uv-package-manager/) | Master the uv package manager for fast Python dependency management, virtual environments, and modern Python project workflows. |
| [Validate-with-Database](skills/Validate-with-Database/) | Connect to live PostgreSQL database to validate schema assumptions, compare pg_dump vs pgschema output, and query system catalogs… |
| [variant-annotation](skills/variant-annotation/) | Annotate VCF variants with Ensembl VEP REST, ClinVar significance, gnomAD/population frequency context, and prioritized |
| [vendor-implementation](skills/vendor-implementation/) | 基于Hyperliquid成功实现经验，为新交易所供应商提供Yuan框架集成指南。使用此技能当需要为新的交易所创建供应商实现，包括项目结构设计、API集成、核心服务实现和最佳实践。适用于交易所API集成、金融系统开发、微服务架构设计。 |
| [venue-templates](skills/venue-templates/) | Prepare journal manuscripts, conference papers, research posters, and grant documents using venue-specific formatting guidance and bundled… |
| [Verification-Quality-Assurance](skills/Verification-Quality-Assurance/) | Comprehensive truth scoring, code quality verification, and automatic rollback system with 0.95 accuracy threshold for ensuring… |
| [Vibe-Calibration-Protocol](skills/Vibe-Calibration-Protocol/) | Translate consciousness navigation into user's native language. |
| [video-downloader](skills/video-downloader/) | Downloads videos from YouTube and other platforms for offline viewing, editing, or archival. |
| [Video-Processor](skills/Video-Processor/) | Process video files with audio extraction, format conversion (mp4, webm), and Whisper transcription. |
| [visualization](skills/visualization/) |  |
| [voice-command-to-skill](skills/voice-command-to-skill/) | Maps natural language voice commands to concrete LabClaw skill invocations. |
| [waypoint-bio](skills/waypoint-bio/) | Use when working with Outpost Bio's open microbiome foundation models - the Waypoint checkpoints (Waypoint-6m, Waypoint-45m,… |
| [web-frameworks](skills/web-frameworks/) | Build modern full-stack web applications with Next.js (App Router, Server Components, RSC, PPR, SSR, SSG, ISR), Turborepo (monorepo… |
| [web-research](skills/web-research/) | Use this skill for requests related to web research; it provides a structured approach to conducting comprehensive web research |
| [web3-testing](skills/web3-testing/) | Test smart contracts comprehensively using Hardhat and Foundry with unit tests, integration tests, and mainnet forking. |
| [webapp-testing](skills/webapp-testing/) | Toolkit for interacting with and testing local web applications using Playwright. |
| [wes-clinical-report-en](skills/wes-clinical-report-en/) | Generates professional clinical PDF reports in English from WES (Whole Exome Sequencing) data with clinical interpretation |
| [wes-clinical-report-es](skills/wes-clinical-report-es/) | Generates professional clinical PDF reports in Spanish from WES (Whole Exome Sequencing) data with clinical interpretation, |
| [wgs-prs](skills/wgs-prs/) | End-to-end WGS to polygenic risk score pipeline. |
| [what-if-oracle](skills/what-if-oracle/) | Run structured What-If scenario analysis with 4–6 branch possibility exploration (best, likely, worst, wild card, contrarian, second-order). |
| [Wheels-Migration-Generator](skills/Wheels-Migration-Generator/) | Generate database-agnostic Wheels migrations for creating tables, altering schemas, and managing database changes. |
| [wifi-medical](skills/wifi-medical/) |  |
| [woocommerce-code-review](skills/woocommerce-code-review/) | Review WooCommerce code changes for coding standards compliance. |
| [woocommerce-dev-cycle](skills/woocommerce-dev-cycle/) | Run tests, linting, and quality checks for WooCommerce development. |
| [workflow-interactive-dev](skills/workflow-interactive-dev/) | 用于开发 FastGPT 工作流中的交互响应。详细说明了交互节点的架构、开发流程和需要修改的文件。 |
| [workflow-management](skills/workflow-management/) | Create, debug, or modify QStash workflows for data updates and social media posting in the API service. |
| [workflow-orchestration-patterns](skills/workflow-orchestration-patterns/) | Design durable workflows with Temporal for distributed systems. |
| [writing](skills/writing/) |  |
| [Writing-Hookify-Rules](skills/Writing-Hookify-Rules/) | This skill should be used when the user asks to "create a hookify rule", "write a hook rule", "configure hookify", "add a hookify rule", or… |
| [xena-tcga-gene-query](skills/xena-tcga-gene-query/) | >- |
| [zapier-workflows](skills/zapier-workflows/) | Manage and trigger pre-built Zapier workflows and MCP tool orchestration. |

