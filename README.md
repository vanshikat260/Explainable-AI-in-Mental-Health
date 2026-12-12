# Explainable-AI-in-Mental-Health
A literature review of how Explainable AI (XAI) is used in mental health diagnosis, where current methods fall short, and a proposed framework for disorder-specific, stakeholder-aware explanations.

Why it matters

Many mental health AI models give predictions without reasons. Clinicians need to check the logic, and patients need explanations they can understand and that do not stigmatise them.

What the review covers
Models: logistic regression, tree ensembles, CNNs, LSTMs, BERT and other transformers, multimodal and neuro-symbolic approaches
XAI methods: SHAP, LIME, feature importance, saliency maps, counterfactual explanations, rule extraction
Evaluation: fidelity, interpretability, consistency, sparsity, actionability, robustness and more
Data and ethics: public datasets, bias, privacy and clinical integration

Key findings
SHAP and LIME are widely used, but their outputs are often too technical for real clinical settings.
Explanations need to differ by user (patient, clinician, therapist, researcher) and by disorder.
Accuracy and F1 score do not measure the quality of an explanation.
Heavy reliance on non-clinical data, such as social media, limits clinical relevance.
Limited real-world testing keeps many systems out of practice.

Proposed framework (conceptual, not yet validated)
Human feedback
Multimodal data
Disorder prediction model
Explanation routing module
XAI engine
User-tailored display
Keywords

Explainable AI, Mental Health, Machine Learning, Interpretability, Ethics, Human-Centered AI

