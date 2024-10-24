## General description

The 2013 ShARe/CLEF eHealth dataset was introduced as part of the ShARe/CLEF eHealth Evaluation Lab, which focused on information extraction and information retrieval from clinical text and health records. This dataset was designed to tackle challenges in natural language processing (NLP) in the medical domain by encouraging the development of systems that could understand and process medical language effectively.

The ShARe/CLEF eHealth challenge was motivated by the need to improve access to medical information for both healthcare professionals and patients. The dataset used in the 2013 ShARe/CLEF eHealth tasks was derived from MIMIC II (Multiparameter Intelligent Monitoring in Intensive Care), a publicly available database that contains anonymized health records from ICU patients. The records in the ShARe/CLEF dataset were annotated specifically for disorders and their corresponding SNOMED CT codes.

The 2013 ShARe/CLEF eHealth dataset continues to be relevant in NLP research, particularly in the development of medical language models and systems that require domain-specific knowledge. It laid the groundwork for subsequent developments in medical entity recognition, clinical text normalization, and semantic search in healthcare, and many modern NLP techniques, including deep learning approaches, have been applied to this dataset.

In summary, the 2013 ShARe/CLEF eHealth dataset provided a critical resource for advancing the field of clinical information extraction and retrieval, enabling better patient-centered tools and improving access to meaningful health information.


## Limitations

1. **Mapping to SNOMED CT**: Accurate mapping of extracted disorders to standardized terminologies like SNOMED CT is critical for interoperability across healthcare systems. However, the variability in how disorders are described poses a significant challenge.
2. **Medical Terminology**: Clinical text is filled with jargon, acronyms, and abbreviations that need to be interpreted correctly.
Unstructured Text: Clinical narratives are often unstructured and written informally by healthcare providers, making it difficult to extract structured information from the free text.
3. **Contextual Understanding**: Systems had to distinguish between current, historical, hypothetical, and negated mentions of disorders. For example, identifying whether a patient currently has a disorder or if it is only mentioned in a historical context (e.g., "history of heart disease").


## Related publications

* [Clinical Text Data in Machine Learning: Systematic Review](https://pubmed.ncbi.nlm.nih.gov/32229465/)
* [Overview of the ShARe/CLEF eHealth evaluation lab 2013](https://link.springer.com/chapter/10.1007/978-3-642-40802-1_24)
