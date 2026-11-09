# MAILSPECTRA — Project Overview

> **Email Forensics | Explainable AI | Threat Intelligence | SOC Investigation**

MAILSPECTRA is an evolving email forensics and AI-powered threat intelligence platform designed to help security analysts investigate suspicious emails, identify potential cyber threats, and discover relationships between malicious activities.

The platform aims to transform raw email evidence into structured, explainable, and actionable security intelligence.

**Repository:** https://github.com/SwapnanilTripathy/MAILSPECTRA

**Issues and Roadmap:** https://github.com/SwapnanilTripathy/MAILSPECTRA/issues

**Discussions:** https://github.com/SwapnanilTripathy/MAILSPECTRA/discussions

---

## 1. Introduction

Email remains one of the most common attack vectors in cybersecurity.

Attackers exploit email through:

- Phishing and credential harvesting
- Business Email Compromise (BEC)
- Sender impersonation
- Financial fraud
- Malicious URLs and attachments
- Spoofed email headers
- Coordinated phishing campaigns

Traditional email filtering systems may identify suspicious messages but often provide limited forensic context.

Security analysts need to understand not only whether an email is suspicious, but also why it is suspicious, what infrastructure it uses, and whether it is connected to other attacks.

MAILSPECTRA aims to address these investigation requirements through a unified platform.

## 2. Problem Statement

Investigating suspicious emails involves several challenges:

1. Extracting and interpreting complex email headers.
2. Identifying spoofed senders and suspicious authentication results.
3. Detecting malicious URLs, domains, IP addresses, and attachments.
4. Understanding machine learning predictions.
5. Enriching indicators with external threat intelligence.
6. Connecting related emails and identifying potential campaigns.
7. Presenting findings in a useful format for SOC analysts.

MAILSPECTRA aims to bring these capabilities into a single investigation workflow.

## 3. Project Objectives

| Objective | Description |
|---|---|
| Email Forensics | Parse and investigate email files, headers, and attachments. |
| Threat Detection | Identify phishing, fraud, impersonation, and suspicious messages. |
| Explainable AI | Explain the reasoning behind automated classifications. |
| Threat Intelligence | Enrich IP addresses, domains, and URLs. |
| Evidence Correlation | Discover relationships across multiple email investigations. |
| Threat Visualization | Represent entities and connections through interactive graphs. |
| SOC Investigation | Support structured investigation and reporting workflows. |
| Scalability | Build toward handling larger email collections and complex investigations. |

## 4. Project Background — DEEPTRACE

MAILSPECTRA builds upon the foundational concepts explored in the original DEEPTRACE email threat investigation prototype.

The original prototype explored:

- Email parsing and forensic analysis
- Header and authentication checks
- Security feature extraction
- Machine learning-based email classification
- SHAP-based model explainability
- Threat intelligence enrichment
- Risk assessment

The inspected DEEPTRACE baseline used traditional machine learning involving TF-IDF, engineered security features, and Logistic Regression.

MAILSPECTRA extends this foundation with a broader focus on investigation depth, evidence correlation, scalability, and SOC-oriented workflows.

**Important:** The original DEEPTRACE implementation and the current MAILSPECTRA implementation are separate development stages. Historical findings must not automatically be treated as current implementation facts.

## 5. High-Level System Workflow

The following diagram illustrates the conceptual end-to-end workflow of MAILSPECTRA.

```mermaid
flowchart TD
    A["Email Evidence (.eml)"] --> B["Email Parsing"]
    B --> C["Header Analysis"]
    B --> D["Body and URL Extraction"]
    B --> E["Attachment Analysis"]
    C --> F["Security Feature Extraction"]
    D --> F
    E --> F
    F --> G["AI/ML Threat Classification"]
    F --> H["Threat Intelligence Enrichment"]
    G --> I["Risk Assessment"]
    H --> I
    I --> J["Explainable Investigation Results"]
    J --> K["SOC Analyst Dashboard"]
    K --> L["Evidence Correlation"]
    L --> M["Threat Graph and Reporting"]
```

### Workflow Explanation

1. **Evidence Intake:** Accept an email artifact for investigation.
2. **Email Parsing:** Extract metadata, headers, body content, and attachments.
3. **Feature Extraction:** Identify security-relevant indicators.
4. **Threat Classification:** Analyze suspicious characteristics using available detection models.
5. **Threat Intelligence:** Enrich extracted indicators using configured providers.
6. **Risk Assessment:** Combine relevant evidence and automated analysis.
7. **Analyst Review:** Present results for investigation.
8. **Correlation:** Discover potential relationships between investigated emails.
9. **Reporting:** Provide structured investigation findings.

## 6. Email Forensics

Email forensics is one of the foundational components of MAILSPECTRA.

### 6.1 Evidence Extraction

**Message Metadata**
- Sender and recipient
- Subject and date
- Message-ID
- Return-Path
- MIME structure

**Email Transport Information**
- Received header chain
- Sending infrastructure
- Relay information
- Authentication-Results

**Authentication**
- SPF
- DKIM
- DMARC

**Message Content**
- Text and HTML bodies
- Embedded URLs
- Domains and IP addresses
- Suspicious language and impersonation indicators

**Attachments**
- Filenames
- MIME types
- File sizes
- Cryptographic hashes
- Other supported attachment indicators

### 6.2 Email Forensics Pipeline

```mermaid
flowchart TD
    A["Raw Email"] --> B["MIME and Header Parser"]
    B --> C["Metadata Extraction"]
    B --> D["Received Chain Analysis"]
    B --> E["Authentication Analysis"]
    B --> F["Body and URL Extraction"]
    B --> G["Attachment Extraction"]
    C --> H["Structured Evidence"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["Security Analysis"]
    I --> J["Analyst Review"]
```

### 6.3 Forensic Interpretation Principles

- Email headers are evidence, but their reliability depends on the trustworthiness of the systems that introduced them.
- A failed authentication result does not independently prove malicious intent.
- Passing authentication does not guarantee that an email is safe.
- The earliest visible public IP address is not automatically the sender's physical location.
- Observations, automated predictions, and analyst conclusions must remain distinguishable.

## 7. AI and Machine Learning

MAILSPECTRA aims to use AI and machine learning to support automated email threat detection.

### 7.1 Research Areas

- Traditional machine learning classifiers
- TF-IDF and NLP-based feature extraction
- Engineered email security features
- Explainable AI using SHAP
- Larger and more diverse labeled datasets
- Advanced NLP and pretrained language models
- Hybrid rule-based and AI-driven threat analysis

### 7.2 AI/ML Pipeline

```mermaid
flowchart TD
    A["Email Dataset"] --> B["Data Cleaning"]
    B --> C["Label Validation"]
    C --> D["Feature Extraction"]
    D --> E["Text Features"]
    D --> F["Security Features"]
    E --> G["Model Training"]
    F --> G
    G --> H["Model Evaluation"]
    H --> I["Email Classification"]
    I --> J["Explainability"]
    J --> K["Risk Assessment"]
    K --> L["Analyst Review"]
```

### 7.3 Future AI/ML Improvements

1. Expand the dataset using reliable and diverse email corpora.
2. Reduce data leakage and duplicate samples.
3. Evaluate multiple traditional machine learning models.
4. Improve class balance and per-class performance.
5. Investigate pretrained language models and advanced NLP.
6. Compare fine-tuning, embeddings, and hybrid approaches.
7. Preserve explainability and evidence-grounded outputs.

A larger model does not automatically mean better detection. Improvements must be demonstrated through reliable evaluation.

## 8. Threat Intelligence

Threat intelligence enriches extracted indicators with external information.

Potential indicators include:

- Public IP addresses
- Domains
- URLs
- Autonomous System Numbers (ASN)
- Network reputation
- Known malicious infrastructure

### 8.1 Intelligence Enrichment Workflow

```mermaid
flowchart TD
    A["Extracted Indicators"] --> B["Indicator Validation"]
    B --> C["Indicator Classification"]
    C --> D["IP Intelligence"]
    C --> E["Domain Intelligence"]
    C --> F["URL Intelligence"]
    D --> G["Enrichment Results"]
    E --> G
    F --> G
    G --> H["Source and Timestamp Tracking"]
    H --> I["Analyst Interpretation"]
```

### 8.2 GeoIP Considerations

IP geolocation can provide information about the approximate network location of an IP address.

However:

- It does not identify the attacker's physical location.
- VPNs, proxies, Tor, cloud infrastructure, and compromised systems can affect interpretation.
- Private and reserved IP addresses should not be treated as ordinary public geolocation results.
- Intelligence providers may have different coverage and accuracy.

Every enrichment result should ideally include its source, lookup time, and limitations.

## 9. Threat Graph and Relationship Analysis

A threat graph helps analysts understand how different indicators and email messages are connected.

### 9.1 Entity Relationship Model

```mermaid
graph TD
    A["Email"] --> B["Sender"]
    A --> C["Recipient"]
    A --> D["IP Address"]
    A --> E["URL"]
    A --> F["Attachment Hash"]
    E --> G["Domain"]
    D --> H["ASN"]
    A --> I["Potential Campaign"]
    F --> I
    G --> I
```

### 9.2 Planned Graph Capabilities

- Interactive entity exploration
- Expandable relationship neighborhoods
- Sender and recipient connections
- IP and domain relationships
- Shared attachment hash detection
- Campaign clusters
- Timeline-based filtering
- Risk-based filtering
- Evidence and provenance inspection

The long-term goal is to support large investigations involving hundreds or thousands of emails, rather than limiting the graph to a small number of messages.

## 10. Campaign Correlation

Campaign correlation aims to identify potentially coordinated email attacks.

Two emails should not be considered part of the same campaign simply because they share a sender.

Correlation should consider multiple indicators:

- Shared URLs and domains
- Similar message templates
- Shared attachment hashes
- Related infrastructure
- Similar timestamps
- Common recipient patterns
- Header and authentication characteristics

### Campaign Correlation Workflow

```mermaid
flowchart TD
    A["New Email"] --> B["Extract Indicators"]
    B --> C["Compare With Existing Emails"]
    C --> D{"Shared Evidence?"}
    D -->|No| E["Keep Independent"]
    D -->|Yes| F["Create Campaign Candidate"]
    F --> G["Evaluate Correlation Evidence"]
    G --> H["Assign Confidence"]
    H --> I["Analyst Review"]
    I --> J{"Confirmed?"}
    J -->|Yes| K["Associate With Campaign"]
    J -->|No| L["Reject or Reassess"]
    K --> M["Update Threat Graph"]
```

Campaign association should remain evidence-based, explainable, and reviewable.

## 11. SOC Analyst Investigation Workflow

MAILSPECTRA is intended to support an analyst-centered investigation process.

```mermaid
flowchart TD
    A["Analyst Receives Suspicious Email"] --> B["Upload Email Evidence"]
    B --> C["Review Parsed Information"]
    C --> D["Inspect Authentication and Headers"]
    D --> E["Review URLs, IPs, and Attachments"]
    E --> F["Review AI/ML Results"]
    F --> G["Inspect Threat Intelligence"]
    G --> H["Explore Related Entities"]
    H --> I["Review Potential Campaigns"]
    I --> J["Analyst Decision"]
    J --> K["Generate Investigation Report"]
```

The analyst remains responsible for interpreting the evidence and making the final investigation decision.

## 12. Security and Evidence Integrity

Security and evidence integrity are essential for forensic software.

Important engineering considerations include:

- Treat email bodies and attachments as untrusted input.
- Protect against malicious HTML and unsafe attachment handling.
- Prevent email content from controlling AI or LLM instructions.
- Protect API keys and external intelligence credentials.
- Apply appropriate authentication and authorization.
- Preserve evidence provenance.
- Record important analyst actions.
- Avoid exposing sensitive email content unnecessarily.
- Separate automated predictions from verified forensic findings.

## 13. Technology and Architecture

MAILSPECTRA's technology choices should be documented against the current source code.

The platform's architecture is organized conceptually around:

| Layer | Responsibility |
|---|---|
| Presentation | Analyst dashboard and investigation interface |
| API | Application endpoints and request handling |
| Forensics | Email parsing and evidence extraction |
| AI/ML | Automated classification and explainability |
| Intelligence | External indicator enrichment |
| Correlation | Relationship and campaign analysis |
| Persistence | Investigation records and associated evidence |
| Reporting | Investigation summaries and exports |

See the repository's architecture documentation for implementation-specific details.

## 14. Development Roadmap

The major research and development priorities are:

1. Audit and improve the AI/ML architecture.
2. Build a larger and more reliable email dataset.
3. Evaluate advanced NLP and language models.
4. Validate live GeoIP and threat intelligence providers.
5. Develop a SOC-scale interactive threat graph.
6. Implement evidence-based campaign correlation.
7. Improve the forensic investigation dashboard.
8. Strengthen security, monitoring, and production readiness.

### Related GitHub Issues

| Issue | Area |
|---|---|
| [#14](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/14) | AI/ML architecture audit |
| [#15](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/15) | Larger email dataset |
| [#16](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/16) | LLM and advanced NLP research |
| [#17](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/17) | GeoIP and threat intelligence |
| [#18](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/18) | SOC-scale threat graph |
| [#19](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/19) | Campaign correlation |
| [#20](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/20) | Forensic dashboard |
| [#21](https://github.com/SwapnanilTripathy/MAILSPECTRA/issues/21) | Production readiness |

## 15. Project Documentation

For deeper technical information, refer to the documentation available in the main repository:

- [Architecture](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/ARCHITECTURE.md)
- [Email Forensics](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/EMAIL_FORENSICS.md)
- [Analyst Workflow](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/ANALYST_WORKFLOW.md)
- [API Documentation](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/API.md)
- [Graph and Correlation](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/GRAPH_AND_CORRELATION.md)
- [ML Model Card](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/ML_MODEL_CARD.md)
- [Risk Scoring](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/RISK_SCORING.md)
- [Security](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/SECURITY.md)
- [Threat Model](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/THREAT_MODEL.md)
- [Deployment](https://github.com/SwapnanilTripathy/MAILSPECTRA/blob/main/docs/DEPLOYMENT.md)

## 16. Contributing

MAILSPECTRA is an evolving project.

Contributions and research are welcome in areas such as:

- Email security and digital forensics
- Machine learning and NLP
- Threat intelligence
- Graph analytics
- Security engineering
- Backend and frontend development
- Testing and documentation

Use GitHub Issues to track tasks and report bugs. Use Pull Requests to propose code and documentation changes.

## 17. Conclusion

MAILSPECTRA aims to evolve beyond basic email classification into a comprehensive email forensics and threat intelligence platform.

By combining forensic evidence, explainable AI, threat intelligence, graph-based investigation, and analyst-driven workflows, the project seeks to make email threat investigations more structured, transparent, and effective.

---

**MAILSPECTRA — Turning Email Evidence into Actionable Threat Intelligence.**