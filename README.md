# Hey, I’m Kavya 👋

### Product-minded data & AI · Aspiring Product Manager · Data Analytics

The work I’m drawn to sits between a real user need and the evidence behind a product decision. I like getting specific about the problem first: who needs the outcome, what information would help, and how we can tell whether an idea is working. That interest has taken me into data quality, NLP research, model evaluation, and an IoT pet-care prototype.

I’m building my perspective across product management, data analytics, and applied AI. In my projects, I try to make the path from input to result easy to inspect: show the data issues, state the evaluation setup, and explain what a model’s output can and cannot tell us.

## Projects

### [DataLens](https://github.com/kavyajariwala23/DataLens) · Data exploration to model evaluation

DataLens gives someone working with CSVs, Excel workbooks, or pandas DataFrames one place to profile a dataset, explore charts, review preparation choices, and train a tabular classifier. It is useful for an analyst or project team who wants to move from an unfamiliar table to a reviewable first modeling workflow without hiding the steps in a notebook.

- **Task:** summarize column types, missing cells, distinct values, and exact duplicates; rank useful charts; compare preparation options; evaluate classification results on held-out data.
- **Application:** explore a dataset, spot data-quality questions early, and export a reusable model pipeline and run report.
- **Tools:** Python, pandas, NumPy, scikit-learn, Plotly, FastAPI, Next.js, React, TypeScript.

### [Gujarati Headline Classification](https://github.com/kavyajariwala23/gujarati-headline-classification-benchmark) · NLP research

This co-authored study asks how classifier choice and label volume affect ten-category Gujarati headline classification. It compares TF–IDF with Linear SVM, supervised fastText, IndicBERT v2, and mBERT across six training-data budgets and three seeds.

- **Application:** inform model selection and annotation planning for Gujarati NLP, where labeled examples take effort to create.
- **Evaluation:** all models are measured on the same clean, held-out test set of 3,134 headlines. In the paper’s full-data condition, IndicBERT v2 reached **0.945 mean Macro-F1** across three runs.
- **Tools:** Python, pandas, NumPy, scikit-learn, TF–IDF, Linear SVM, fastText, IndicBERT v2, mBERT.

### [DataSentry AI](https://github.com/kavyajariwala23/DataSentry) · Data quality and cleaning experiments

DataSentry is a Streamlit workspace for checking tabular data and testing whether a cleaning choice changes prediction quality. Its examples cover student grades, red wine quality, and building heating load.

- **Task:** flag missing values, exact duplicate rows, possible numeric outliers, and text-pattern variants; compare cleaning strategies on matched splits.
- **Application:** help a team review data issues and see how preprocessing affects a specific regression or classification task. Synthetic corruption is applied to training features, while strategies are scored on the same untouched held-out rows.
- **Tools:** Python, Streamlit, pandas, NumPy, scikit-learn, Matplotlib.

### [PatchProbe](https://github.com/kavyajariwala23/PatchProbe) · Upgrade review support

PatchProbe is a course NLP MVP that reads version-pinned Django release-note entries and suggests the first downstream area a developer should verify after an upgrade. Its portal supports one-note review, CSV batches, and human review of suggestions.

- **Application:** give an upgrade or QA review a focused starting point by turning release notes into prioritized checks; a prediction is a review suggestion, not proof that an upgrade is safe.
- **Evaluation:** a release-held-out pilot scored **0.733 accuracy** and **0.555 five-label Macro-F1** on 105 test notes. The rarest class has very limited examples, so the result is a pilot baseline.
- **Tools:** Python, pandas, scikit-learn, TF–IDF, logistic regression, Streamlit, Next.js, React, TypeScript.

### [HealthPaw](https://github.com/kavyajariwala23/HealthPaw) · IoT feeding prototype

HealthPaw connects a smart-feeder prototype to a dashboard so a pet owner can follow more than the dispense command. A scheduled or requested portion is tracked alongside bowl-weight readings and the device’s response.

- **Task:** capture weight and feeder telemetry, detect eating events, complete meal sessions, and present meal history, daily intake, device status, and feeding-pattern summaries.
- **Application:** review how a feeding session unfolded and explore intake patterns over time through a dashboard for dogs and their feeders.
- **Tools:** ESP32, Arduino framework, PlatformIO, HX711 load cell, servo motor, MQTT, Python, FastAPI, PostgreSQL, SQLAlchemy, scikit-learn, React, Vite.

## Tools across my projects

| Area | Tools and methods |
| --- | --- |
| Data analysis | Python, pandas, NumPy, Matplotlib, Plotly |
| Machine learning | scikit-learn, tabular classification and regression, held-out evaluation, Macro-F1, confusion matrices |
| NLP | TF–IDF, Linear SVM, fastText, IndicBERT v2, mBERT, release-note classification |
| Apps and APIs | Streamlit, FastAPI, Next.js, React, TypeScript, Vite |
| IoT and storage | ESP32, Arduino, PlatformIO, MQTT, PostgreSQL, SQLAlchemy |

## AWS Academy credentials

<table>
  <tr>
    <td align="center">
      <a href="https://www.credly.com/earner/earned/badge/7b930ef4-ed36-4abe-8163-b7b615f91d0a">
        <img src="assets/aws-data-engineering.png" width="96" alt="AWS Academy Graduate — Data Engineering badge" />
      </a><br />
      <strong>Data Engineering</strong>
    </td>
    <td align="center">
      <a href="https://www.credly.com/earner/earned/badge/1127a40f-bcbb-473d-839d-27523dae5b47">
        <img src="assets/aws-generative-ai.png" width="96" alt="AWS Academy Graduate — Generative AI Foundations badge" />
      </a><br />
      <strong>Generative AI Foundations</strong>
    </td>
    <td align="center">
      <a href="https://www.credly.com/earner/earned/badge/dde34c23-c5af-4f60-ba36-a76403f59f85">
        <img src="assets/aws-machine-learning-nlp.png" width="96" alt="AWS Academy Graduate — Machine Learning for Natural Language Processing badge" />
      </a><br />
      <strong>Machine Learning for NLP</strong>
    </td>
    <td align="center">
      <a href="https://www.credly.com/earner/earned/badge/aae58435-9d7e-4fc7-9db5-4be0fff5acd5">
        <img src="assets/aws-machine-learning-foundations.png" width="96" alt="AWS Academy Graduate — Machine Learning Foundations badge" />
      </a><br />
      <strong>Machine Learning Foundations</strong>
    </td>
  </tr>
</table>
