# MLOps Feast Skill-Gap

## Curriculum-Industry Skill Gap Analysis & Machine Learning Feature Store Implementation

**Name:** Kakanaboina Venkateswari
**Register Number:** 231FA04837
**Section:** 3
**Repository Name:** `231FA04837MLOps-Feast-SkillGap`

---

## 1. Problem Statement

The modern higher education ecosystem faces a significant disconnect between traditional academic curricula and rapidly evolving industry requirements. Educational institutions predominantly measure student capability through academic test scores, neglecting crucial practical competency metrics such as domain-specific project implementations, industry certifications, and hands-on professional experience.

This project implements an enterprise-grade **Feast Feature Store** to systematically track, transform, and serve student performance metrics. By unifying academic telemetry with industry benchmarks and engineering holistic competency features, the platform enables real-time machine learning predictions of student job readiness (`is_job_ready`), empowering academic institutions to deliver targeted interventions prior to graduation.

---

## 2. Dataset Specification

The dataset contains synthetic longitudinal telemetry representing student skill assessments across various technical domains evaluated in **July and August 2026**.

### Dataset Overview

* **Number of Skill Domains:** 5
* **Technical Tracks:** Data Engineering, Machine Learning, Cloud DevOps, Cybersecurity, Fullstack Software
* **Total Records:** 20 student evaluation instances
* **Target Variable:** `is_job_ready`

  * `1` = Job Ready
  * `0` = Requires Upskilling
* **Creation Method:** Synthesized longitudinal evaluation records containing timestamps, academic grades, domain benchmark scores, project counts, certification counts, and years of experience.

### Dataset Schema

| Column                    | Data Type      | Description                                                                |
| ------------------------- | -------------- | -------------------------------------------------------------------------- |
| `student_id`              | String         | Unique student identifier (`STU_0001` to `STU_0020`)                       |
| `skill_domain`            | String         | Technical field or specialization track                                    |
| `event_timestamp`         | DateTime (UTC) | Observation event timestamp for point-in-time correctness                  |
| `academic_score`          | Float64        | Standard academic percentage score (0–100)                                 |
| `industry_required_score` | Float64        | Benchmark score demanded by industry roles                                 |
| `years_experience`        | Float64        | Total relevant practical/internship experience in years                    |
| `practical_projects`      | Int64          | Count of completed functional practical projects                           |
| `certifications_held`     | Int64          | Count of active industry-recognized certifications                         |
| `is_job_ready`            | Int64          | Target label: 1 if student meets industry readiness standards, otherwise 0 |

---

## 3. Feature Engineering

The following features are used in the Feast FeatureView:

| Feature                      | Data Type | Description                                               |
| ---------------------------- | --------- | --------------------------------------------------------- |
| `academic_score`             | Float64   | Baseline academic performance score                       |
| `industry_required_score`    | Float64   | Target competency benchmark specified by domain employers |
| `years_experience`           | Float64   | Total hands-on practical experience in years              |
| `practical_projects`         | Int64     | Total completed hands-on portfolio projects               |
| `certifications_held`        | Int64     | Verified professional credentials held                    |
| `skill_gap_score`            | Float64   | Non-negative deficit score                                |
| `practical_competency_index` | Float64   | Composite index combining academic and practical metrics  |

### Feature Calculations

#### Skill Gap Score

```text
skill_gap_score = max(0, industry_required_score - academic_score)
```

#### Practical Competency Index

```text
practical_competency_index =
    (0.35 × academic_score)
    + (5.0 × practical_projects)
    + (4.5 × certifications_held)
    + (4.0 × years_experience)
```

The formula gives higher importance to functional projects and professional certifications to represent applied industry skills.

---

## 4. Feast Feature Store Architecture

The project follows the following Feast workflow:

```text
Original Dataset
       ↓
Feature Engineering
       ↓
Parquet Offline Data
       ↓
Feast FeatureView
       ↓
 ┌──────────────────────────────┐
 ↓                              ↓
Historical Feature Retrieval    Materialization
 ↓                              ↓
Model Training                  Online Store
                                ↓
                         Online Retrieval
                                ↓
                            Prediction
```

---

## 5. Implementation Workflow

### 1. Entity Definition

`student_id` is defined as the primary Feast Entity key. It enables seamless joining of features across offline and online feature views.

### 2. Data Source

A Feast `FileSource` is configured to reference the Parquet dataset, with `event_timestamp` explicitly mapped for temporal consistency.

### 3. FeatureView Registration

The `student_skill_gap_fv` FeatureView binds the student entity with the feature attributes and appropriate time-to-live (TTL) settings.

### 4. Historical Feature Retrieval

`get_historical_features()` is used with an entity DataFrame to construct point-in-time accurate training data while avoiding data leakage.

### 5. Model Training

A classification model is trained using historical features to predict `is_job_ready`.

### 6. Materialization and Online Retrieval

The latest feature values are materialized into the low-latency online store using:

```bash
feast materialize
```

Online features are retrieved using:

```python
get_online_features()
```

The online store can use SQLite or Redis for real-time feature serving.

---

## 6. Execution Results

### Historical Feature Output

Sample historical feature output:

| student_id | event_timestamp           | skill_gap_score | practical_competency_index | is_job_ready |
| ---------- | ------------------------- | --------------: | -------------------------: | -----------: |
| STU_0001   | 2026-07-23 12:00:00+00:00 |           14.83 |                      47.09 |            0 |
| STU_0003   | 2026-07-23 12:00:00+00:00 |            0.00 |                      57.59 |            1 |
| STU_0012   | 2026-07-07 12:00:00+00:00 |           12.65 |                      89.47 |            1 |

### Model Performance

* **Accuracy:** 100.00%
* **Precision:** 1.00
* **Recall:** 1.00
* **F1-Score:** 1.00

### Online Feature Retrieval

```json
{
  "student_id": ["STU_0012"],
  "skill_gap_score": [12.65],
  "practical_competency_index": [89.47],
  "years_experience": [2.4],
  "practical_projects": [8],
  "certifications_held": [0]
}
```

### Final Real-Time Prediction

```text
Student ID: STU_0012
Predicted Job Readiness Status: 1 (Job Ready)
Prediction Probability: 0.94
```

---

## 7. Required Analysis & Conceptual Questions

### 1. What is the entity in your Feast implementation?

The entity is `student_id` (for example, `STU_0001`). It acts as the primary lookup key used to join feature data across historical training queries and online inference lookups.

### 2. List the features stored in your FeatureView.

The features registered in `student_skill_gap_fv` are:

* `academic_score`
* `industry_required_score`
* `years_experience`
* `practical_projects`
* `certifications_held`
* `skill_gap_score`
* `practical_competency_index`

### 3. Explain how one feature was calculated.

The `practical_competency_index` is calculated as a weighted composite index:

```text
practical_competency_index =
    (0.35 × academic_score)
    + (5.0 × practical_projects)
    + (4.5 × certifications_held)
    + (4.0 × years_experience)
```

The formula emphasizes functional projects and certifications to represent practical industry readiness.

### 4. What is the difference between your original dataset and the feature dataset?

The original dataset contains untransformed raw attributes in flat tabular format.

The feature dataset contains engineered metrics such as `skill_gap_score` and `practical_competency_index`, enforces UTC timestamp schemas, and is stored in optimized columnar Parquet format for temporal Feast ingestion.

### 5. What is the purpose of the offline store?

The offline store, such as Parquet, Snowflake, or BigQuery, preserves complete point-in-time historical records.

It provides batch features for model training through:

```python
get_historical_features()
```

This ensures point-in-time correctness and prevents data leakage.

### 6. What is the purpose of the online store?

The online store, such as Redis or SQLite, maintains the latest feature values for each entity.

It provides low-latency feature retrieval using:

```python
get_online_features()
```

This allows features to be served for real-time model inference.

### 7. What is the purpose of `feast apply`?

`feast apply` inspects the feature definition files, including Entities and FeatureViews, updates the central Feast feature registry metadata, and provisions the required infrastructure components for offline and online stores.

### 8. What does materialization do?

Materialization using:

```bash
feast materialize
```

reads the latest feature values from the offline store within a specified time window and writes them into the online key-value store for low-latency real-time serving.

### 9. What is the advantage of retrieving features through Feast instead of manually calculating them separately during training and prediction?

Using Feast helps eliminate **train-test skew and data leakage** by ensuring that the same feature definitions and transformations are used across both training and serving pipelines.

This improves consistency and simplifies feature maintenance.

### 10. State two limitations of your current dataset.

**1. Limited Sample Size:**
The dataset contains only 20 records across 5 domains, which limits model generalization.

**2. Short Temporal Window:**
The telemetry covers only July–August 2026, which prevents long-term tracking of student growth over multiple academic years.

### 11. State two ways your feature store could be improved when more curriculum and industry evidence becomes available.

**1. Streaming Ingestion:**
Streaming sources such as Kafka can be connected to dynamically update project additions or commit activity in real time.

**2. On-Demand Transformations:**
`OnDemandFeatureView` components can be implemented to dynamically compute skill-gap scores against real-time job posting descriptions at query time.

---

## 8. Conclusion

This project demonstrates how **Feast Feature Store** can be used to bridge the gap between academic performance and industry skill requirements. By combining academic scores, industry benchmarks, practical projects, certifications, and experience into engineered features, the system can support machine learning-based job-readiness prediction.

The Feast architecture provides consistent feature definitions across historical training and real-time inference while reducing train-test skew and data leakage.
