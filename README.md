<h1 align="center">Rohit Dhamale</h1>

<h3 align="center">
Software Engineering · Data Engineering · AI & Machine Learning
</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/rohitdhamale/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://leetcode.com/u/RohitDhamale05/">
    <img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"/>
  </a>
  <a href="https://www.kaggle.com/rohitdhamale28">
    <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/>
  </a>
</p>

---

## About Me

I'm a Computer Engineering graduate based in Pune, India.

I enjoy building backend systems, working with large datasets
and understanding how databases and distributed systems work
under the hood.

- Contributing to the Aerospike Python Client.
- Building CricQuery, a cricket analytics platform.
- Exploring distributed data processing, machine learning
  and database internals.
- Pursuing PGCP in Big Data Analytics at C-DAC.
- Interested in software engineering, data infrastructure
  and applied AI opportunities.

---

## Technical Stack

### Programming Languages

![Languages](https://skillicons.dev/icons?i=python,java,c,cpp,js,ts,r,bash)

### Backend & Web Development

![Development](https://skillicons.dev/icons?i=nodejs,express,react,html,css)

REST APIs · Authentication · Middleware · JDBC · API Integration

### Databases & Data Engineering

![Databases](https://skillicons.dev/icons?i=postgres,mysql,mongodb)

![Aerospike](https://img.shields.io/badge/Aerospike-C41E25?style=flat-square)
![Hadoop](https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square)
![Hive](https://img.shields.io/badge/Apache_Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![HBase](https://img.shields.io/badge/HBase-BF0000?style=flat-square)

HDFS · YARN · MapReduce · Spark SQL · ETL · Parquet · Data Pipelines

### Machine Learning & Analytics

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

Statistical Analysis · Feature Engineering · Predictive Modelling
· Model Evaluation · LLM APIs · OCR

### Cloud, DevOps & Developer Tools

![Tools](https://skillicons.dev/icons?i=linux,ubuntu,docker,aws,git,github,githubactions,postman,vscode,vim)

AWS EC2 · S3 · Lambda · SNS · CI/CD · Shell Scripting
· Linux Administration · pytest

<details>
<summary><b>Additional Technical Knowledge</b></summary>

- **Computer Science** — Data Structures, Algorithms, OOP,
  Operating Systems, DBMS and SDLC.
- **Software Testing** — Regression Testing, API Testing,
  Debugging, Bug Reproduction and Patch Validation.
- **Data Architecture** — Data Lakehouse, Medallion Architecture,
  Batch Processing and Distributed Systems.
- **Red Hat Training** — RHEL, Ansible, Podman and OpenShift.
- **Currently Exploring** — Kafka, Airflow, DuckDB,
  Delta Lake and Apache Iceberg.

</details>

---

## Open Source Contributions

### [Aerospike Python Client](https://github.com/aerospike/aerospike-client-python)

While experimenting with cricket data in Aerospike, I discovered
an inconsistency in how the Python client handled record keys.

I could store and retrieve a record using a Python `bytes` key,
but couldn't calculate its digest using the same key.

| Contribution | Description |
|---|---|
| [Issue #1355](https://github.com/aerospike/aerospike-client-python/issues/1355) | Identified and reproduced inconsistent byte-key validation. |
| [PR #1359](https://github.com/aerospike/aerospike-client-python/pull/1359) | Submitted a C extension fix, updated Python type hints and added regression tests. |
| [PR #1365](https://github.com/aerospike/aerospike-client-python/pull/1365) | Corrected batch write API documentation and fixed Python examples. |

**Validation**

- Reproduced three test failures before implementing the fix.
- All 50 targeted tests passed on Linux and macOS after the fix.
- Full documentation build completed with zero warnings.

---

## Featured Projects

### 🏏 CricQuery

**Cricket Analytics Platform · In Development**

An analytics platform designed to answer historical, live
and predictive cricket questions across multiple formats.

- Ball-by-ball data processing using PySpark.
- Bronze, Silver and Gold data architecture.
- Player matchups and venue-level analytics.
- Planned live match updates and predictive modelling.

`Python` `PySpark` `SQL` `DuckDB` `Machine Learning`

### 📊 CricBase

**Cricket Data Engineering Pipeline**

Built a seven-stage PySpark pipeline to transform historical
cricket records into structured analytical datasets.

| Metric | Coverage |
|---|---:|
| Matches | 23,241 |
| Ball-by-ball records | 11,739,488 |
| Parquet tables | 7 |

[Explore the dataset on Kaggle](https://www.kaggle.com/datasets/rohitdhamale28/cricbase)

`Python` `PySpark` `Parquet` `ETL`

### 🏨 Hotel Booking Platform

A full-stack web application for managing accommodation
listings, user accounts and reviews.

- Session-based user authentication.
- Listing management and ownership validation.
- Review management and input validation.
- Image upload integration.

[View Repository](https://github.com/rohitdhamale28/Hotel-Booking)

`Node.js` `Express.js` `MongoDB` `Passport.js` `EJS`

---

## Research & Publications

### Using OCR for the Extraction of Data for Warranty and Receipt Management

Co-author of a research paper published by Springer in
*ICT for Intelligent Systems*, ICTIS 2025.

[View Publication](https://doi.org/10.1007/978-981-96-8895-1_49)

`OCR` `Document Processing` `Data Extraction`

---

## Training & Achievements

- **GATE 2026** — Score of 480.
- **LeetCode** — 300+ submissions.
- **Open Source** — Two pull requests submitted to Aerospike.

<details>
<summary><b>Red Hat Academy Training</b></summary>

| Course | Training |
|---|---|
| [RH124](https://www.credly.com/badges/2ababc62-5c32-46c8-b226-ef54c95a82d6) | Red Hat System Administration I |
| [RH134](https://www.credly.com/badges/1018ccaa-3061-4a7a-bc32-6002415f223f) | Red Hat System Administration II |
| [RH294](https://www.credly.com/badges/1e9e6e24-f70b-4070-b403-00c43cb4e9ec) | RHEL Automation with Ansible |
| [RH304](https://www.credly.com/badges/38b859e8-3108-48a3-a34e-19955063ff55) | New Features in RHEL |
| [AD141](https://www.credly.com/badges/af13a4fe-fbb8-437b-bb2a-c0f17f88ec7d) | Python Programming with Red Hat |
| [DO188](https://www.credly.com/badges/f5dec8c3-7478-4eca-9599-e5a888149b19) | Introduction to Containers with Podman |
| [DO180](https://www.credly.com/badges/e377d516-4e3b-48bc-b3ba-e6153441088d) | OpenShift Administration I |

Certificates of Attendance

</details>

---

<p align="center">
  <b>Interested in databases, distributed systems, open source and applied machine learning.</b>
</p>
