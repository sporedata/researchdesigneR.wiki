## General description

The 2015 SemEval/THYME dataset was introduced as part of the SemEval-2015 Task 6: Clinical TempEval, a competition within the broader SemEval series (Semantic Evaluation). This task focused on identifying and extracting temporal information in clinical narratives, primarily drawn from the THYME (Temporal Histories of Your Medical Events) project, which aimed to develop methods for automatically extracting temporal relations from clinical texts to support medical decision-making.

The dataset consists of de-identified clinical notes from the Mayo Clinic, focused on colon cancer patients. These notes contain rich temporal expressions, events, and relations, which are essential for understanding the chronological progression of clinical events, such as treatments, symptoms, and outcomes.

The THYME dataset, as part of this SemEval task, has been widely used to develop and evaluate Natural Language Processing (NLP) systems for clinical applications. It serves as a benchmark for systems aiming to extract temporal data from clinical notes, which is vital for building clinical timelines, supporting retrospective studies, and improving clinical decision support systems.

The dataset provides a real-world application for temporal reasoning in NLP, especially in healthcare, where understanding the timing of medical events can influence treatment plans, prognosis, and patient care strategies.

The systems competing in SemEval-2015 Task 6 were evaluated based on their performance in identifying events, temporal expressions, and relations. Metrics like precision, recall, and F1-score were used to assess the accuracy of the participating systems.


## Limitations

1. Handling vague or ambiguous temporal expressions and inferring implicit temporal relations added complexity to the task.
2. Extracting temporal information from clinical narratives is difficult due to the unstructured nature of the data, variability in language use, and the need for accurate temporal normalization (e.g., converting expressions like "next Monday" into an absolute date).


## Related publications

* [Clinical Text Data in Machine Learning: Systematic Review](https://pubmed.ncbi.nlm.nih.gov/32229465/)
* [Semeval-2015 task 6: Clinical tempeval](https://aclanthology.org/S15-2136.pdf)
* [Multilayered temporal modeling for the clinical domain](https://pubmed.ncbi.nlm.nih.gov/26521301/)
