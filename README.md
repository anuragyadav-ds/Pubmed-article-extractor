# PubMed Article Extractor: Biomedical Literature Data Pipeline

## Project Overview

A Python-based biomedical literature extraction and data processing project designed to automatically retrieve scientific publication metadata from PubMed using the NCBI E-utilities API.

This project combines REST API integration, XML parsing, data cleaning and structured JSON generation to automate scientific literature collection.

## Problem Statement

Researchers and data analysts often need to collect scientific publications for literature reviews, biomedical research and knowledge discovery.

Manually searching, extracting and organizing publication metadata can be time-consuming and inefficient.

Can Python and publicly available biomedical APIs automate scientific literature extraction and convert unstructured XML responses into structured, machine-readable data?

## Why It Matters

Automated scientific literature extraction can potentially support:

- Biomedical literature mining
- Scientific literature reviews
- Pharmaceutical research
- Bioinformatics data collection
- Research knowledge management
- Biomedical natural language processing
- Scientific publication analytics
- AI-based research applications

Structured publication data provides a foundation for downstream text mining, statistical analysis and machine learning applications.

## Business and Research Questions

- How can scientific publication metadata be retrieved programmatically?
- How can XML responses be converted into structured JSON records?
- How can missing metadata and inconsistent formatting be handled?
- Can automated data extraction reduce manual literature collection?
- How can structured biomedical literature support downstream analytical applications?

## Data Source

**Source:** PubMed — National Center for Biotechnology Information (NCBI).

**API:** NCBI Entrez Programming Utilities (E-utilities).

**Search keyword:** Oncology biomarkers.

**Articles retrieved:** 50.

**Input format:** XML.

**Output format:** JSON.

- PubMed: https://pubmed.ncbi.nlm.nih.gov/
- NCBI E-utilities documentation: https://www.ncbi.nlm.nih.gov/books/NBK25501/

## Methodology

1. Define the biomedical literature search query.
2. Connect to the NCBI E-utilities API.
3. Retrieve PubMed identifiers using ESearch.
4. Retrieve publication metadata using EFetch.
5. Parse XML responses.
6. Extract relevant publication fields.
7. Handle missing metadata.
8. Clean unnecessary whitespace.
9. Organize publication records into structured objects.
10. Export the processed records into JSON format.

## API Integration

| API Endpoint | Purpose |
|---|---|
| ESearch | Searches PubMed and retrieves matching publication identifiers |
| EFetch | Retrieves detailed publication metadata using PubMed identifiers |

The workflow combines these endpoints to automate publication discovery and metadata extraction.

## Data Extraction

The following metadata fields are extracted from each publication:

| Field | Description |
|---|---|
| PMID | Unique PubMed publication identifier |
| Title | Scientific article title |
| Authors | Publication author information |
| Abstract | Available article abstract |
| Publication Date | Publication date information |
| Journal | Journal in which the article was published |

## Data Cleaning and Processing

The extracted publication metadata undergoes basic preprocessing to improve consistency and usability.

The processing workflow includes:

- Whitespace normalization
- Missing-value handling
- XML metadata extraction
- Structured record generation
- JSON serialization

## Workflow Architecture

```text
Search Keyword
      |
      v
NCBI ESearch API
      |
      v
Retrieve PubMed IDs
      |
      v
NCBI EFetch API
      |
      v
XML Publication Metadata
      |
      v
Data Extraction and Cleaning
      |
      v
Structured JSON Dataset
```

## Results

The project retrieved and processed 50 PubMed publication records related to oncology biomarkers.

| Evaluation Parameter | Result |
|---|---|
| Search keyword | Oncology biomarkers |
| Publications retrieved | 50 |
| Metadata fields extracted | 6 |
| API endpoints used | 2 |
| Input data format | XML |
| Output data format | JSON |
| Missing-value handling | Implemented |
| Whitespace cleaning | Implemented |

The generated dataset provides structured biomedical literature metadata suitable for further research and computational analysis.

## Technologies Used

- Python
- NCBI E-utilities API
- REST API Integration
- HTTP Requests
- XML Parsing
- JSON
- Data Extraction
- Data Cleaning
- Biomedical Data Processing
- Data Engineering

## Output File

`pubmed_articles.json`

The output file contains an array of 50 structured publication objects with extracted bibliographic metadata.

This JSON dataset can serve as input for downstream applications such as biomedical text mining, publication analytics and natural language processing.

## Potential Applications

| Application | Potential Use |
|---|---|
| Literature mining | Automated collection of scientific publications |
| Oncology research | Collection of biomarker-related literature |
| Pharmaceutical research | Scientific evidence discovery |
| Natural language processing | Abstract classification and text analysis |
| Bibliometric analysis | Publication and author trend analysis |
| Knowledge discovery | Identification of biomedical research topics |
| AI applications | Biomedical document retrieval and research assistants |

## Limitations

- The current workflow retrieves 50 publications for a specific search query.
- Publication metadata availability varies across PubMed records.
- Some publications may not contain abstracts or complete author information.
- PubMed metadata does not necessarily provide access to full-text articles.
- Search results may change as new publications are indexed.
- Retrieved publications are not independently evaluated for scientific quality.
- API usage must comply with NCBI request limits and usage policies.

## Future Improvements

- Custom keyword-based literature searches
- Publication date filtering
- Large-scale article retrieval with pagination
- API rate limiting and retry mechanisms
- Duplicate publication detection
- CSV and Excel export
- SQLite or PostgreSQL database integration
- Biomedical named entity recognition
- Gene, protein and disease entity extraction
- Abstract summarization using NLP
- Semantic literature search
- Interactive literature analytics dashboard using Streamlit
- Automated scientific literature monitoring

## Responsible Use

This independent educational portfolio project uses publicly accessible scientific publication metadata from PubMed.

It is intended to demonstrate Python programming, API integration, biomedical data extraction and data engineering skills.

Publication metadata and abstracts remain subject to their respective copyright and usage conditions. Users should cite original publications and comply with NCBI API usage policies.

## Author

**Anurag Yadav**

M.Tech Bioinformatics | University of Hyderabad

Research interests: Data Science, Python Development, Bioinformatics, Biomedical Text Mining, Artificial Intelligence and Data Engineering.
