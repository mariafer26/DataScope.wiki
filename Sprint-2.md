#  DataScope Project Wiki

##  Table of Contents 

## 1. [Updated Business Plan](#1-updated-business-plan)
- [Marketing and Sales Strategy](#marketing-and-sales-strategy)  
- [Pre-Operation Budget](#pre-operation-budget)  
- [Operational Budget](#operational-budget)  
- [Product or Service Type and Unit Price](#product-or-service-type-and-unit-price)  
- [First-Year Projection](#first-year-projection)  
- [Balance and Break-Even Analysis](#balance-and-break-even-analysis) 

## 2. [Usability Testing Protocol](#2-usability-testing-protocol)
- [Usability Test Planning](#usability-test-planning)  


## 3. [Code Development | Demo](#3-code-development--demo)
- [Backlog Update](#backlog-update)   


## 4. [Automated Software Testing | Demo](#4-automated-software-testing--demo)
- [Testing Strategy](#testing-strategy)  


## 5. [Extras](#5-extras)
- [Static Code Analysis Fixes](#static-code-analysis-fixes)  
- [Pull Request Testing Enforcement](#pull-request-testing-enforcement)  
- [Code Coverage Monitoring](#code-coverage-monitoring) 

## 6. [Meetings Evidence](#6-meetings-evidence)

## 7. [Agreements Update](#7-agreements-update)

## 8. [Sources and References](#10-sources-and-references)

***

## 1. Updated Business Plan
### Marketing and Sales Strategy

DataScope continues to prioritize simplicity: allowing users to ask questions about files (Excel/CSV) or relational databases and receive ready-to-share tables, metrics, databases, and PDFs.

##  Target Audience

Immediate focus:
- Small and medium-sized service/retail businesses
- Nonprofits and foundations
- Academic departments

These groups currently rely on Excel and need fast answers without a technical team.

## Market Strategy

We’ll combine:
- **Bilingual content** (Spanish and English):
  - Guides
  - Real-world case studies
  - Monthly webinars

- **Direct outreach** led by our team:
  - Email sequences
  - 20-minute demos
  - 14-day free trial

- **Strategic partnerships** with universities and integrators acting as referrers in exchange for a referral fee.

## Landing Page & Onboarding

Landing page highlights:
- “Try for free” CTA
- Short explainer video
- Customer testimonials

Guided onboarding flow:
1. Upload file  
2. View metrics  
3. Link another database  
4. Get answers  
5. Download PDF

## Key Metrics

We’ll measure three key moments:
- **Sign-up**
- **Activation** (first file + first question)
- **Conversion to paid**

##  Marketing Tactics

- Low-budget search campaigns:
  - “Analyze Excel without coding”
  - “NL→SQL queries”

- Referral program with extra days for recommendations

##  Budget Allocation

Marketing budget includes:
- Ads
- Email and landing page tools
- Webinar logistics

Infrastructure and LLM costs are reflected under **Operations/COGS**.

### Pre-Operation Budget

| **Category** | **Own funds (Team)** | **Other sources (specify)** | **Total (COP)** |
|---------------|----------------------|-----------------------------|-----------------|
| **Personnel** | $5,000,000 | — | $5,000,000 |
| **Equipment** | $2,000,000 | — | $2,000,000 |
| **Software** | $3,000,000 | — | $3,000,000 |
| **Materials** | $500,000 | — | $500,000 |
| **Field activities** | — | — | — |
| **Bibliographic material** | $300,000 | — | $300,000 |
| **Publications / Software registration** | $1,200,000 | — | $1,200,000 |
| **Technical services** | $2,500,000 | — | $2,500,000 |
| **Travel** | $500,000 | — | $500,000 |
| **TOTAL** | — | — | **$15,000,000 COP** |

**Summary:**  
The pre-operational budget includes the total investment required to develop and launch *DataScope*.  
This amount covers MVP development, technological infrastructure (servers, domains, licenses), technical consulting, and initial marketing actions.  
All funding comes from the founding team’s own resources.

### Operational Budget

#### Fixed Costs

| **Category** | **Monthly Value (COP)** |
|---------------|--------------------------|
| Hosting and servers | $200,000 |
| Maintenance and support | $150,000 |
| Licenses and software services | $100,000 |
| Marketing and digital advertising | $150,000 |
| Other administrative expenses | $50,000 |
| **Total monthly** | **$650,000 COP** |

#### Variable Costs

| **Category** | **Cost per user/client (COP)** |
|---------------|--------------------------------|
| Data processing and storage | $3,000 |
| Customer support and service | $2,000 |
| Transactional or external API costs | $1,000 |
| **Total variable per user** | **$6,000 COP** |

**Summary:**  
The operational budget defines the monthly costs necessary to maintain and scale *DataScope*.  
Fixed costs include infrastructure, support, marketing, and software licenses, ensuring platform stability and visibility.  
Variable costs depend directly on the number of active users, representing cloud data usage, support workload, and third-party API expenses.

### Product or Service Type and Unit Price
The **Unit Price** is defined as one organization with a monthly recurring subscription (MRR). Plans differ based on enabled features and support level. The available plans are:
- **Basic Subscription**
- **Professional Subscription**
- **Enterprise Plan**
- **Custom Deployment / License**

### Commercial Notes

- Prices are listed in **COP** (Colombian Pesos), per organization/month (MRR).
- The **Custom Deployment / License** is a **one-time, non-recurring payment**.
- **Prepaid annual** and **volume discounts** are available upon negotiation.

### First-Year Projection

**Product / Service Description:**
DataScope is an AI-powered web platform that enables organizations to query and visualize data from spreadsheets or databases using natural language — without requiring SQL or technical knowledge.

**Pricing Model:**
The prices are adjusted to the Latin American market, offering accessible plans for SMEs, foundations, and organizations in Colombia.
| **Product or Service**         | **Value per Unit or Client (COP/month)** | **Description** |
|--------------------------------|------------------------------------------|-----------------|
| Basic Subscription             | $100,000                                 | Access to data upload, basic queries, and table visualization. |
| Professional Subscription      | $200,000                                 | Includes natural language queries, charts, statistics, and PDF export. |
| Enterprise Plan                | $400,000                                 | Custom integrations (PostgreSQL, MySQL), role management, and technical support. |
| Custom Deployment / License    | $800,000 (one-time)                      | On-premise installation and advanced analytics setup. |


### Projection for the First Year of Operation (COP)


| **Month** | **1** | **2** | **3** | **4** | **5** | **6** | **7** | **8** | **9** | **10** | **11** | **12** |
|------------|-------|-------|-------|-------|-------|-------|-------|-------|-------|--------|--------|--------|
| **Estimated Clients / Subscriptions** | 5 | 10 | 20 | 30 | 45 | 60 | 80 | 100 | 130 | 160 | 190 | 220 |
| **Revenue (COP)** | 500,000 | 1,000,000 | 2,000,000 | 3,000,000 | 4,500,000 | 6,000,000 | 8,000,000 | 10,000,000 | 13,000,000 | 16,000,000 | 19,000,000 | 22,000,000 |
| **Expenses (COP)** | 3,200,000 | 3,600,000 | 4,000,000 | 4,800,000 | 5,200,000 | 5,600,000 | 6,000,000 | 6,400,000 | 6,800,000 | 7,200,000 | 7,600,000 | 8,000,000 |
| **Total (Profit / Loss)** | -2,700,000 | -2,600,000 | -2,000,000 | -1,800,000 | -700,000 | +400,000 | +2,000,000 | +3,600,000 | +6,200,000 | +8,800,000 | +11,400,000 | +14,000,000 |




### Balance and Break-Even Analysis

<img width="2000" height="1200" alt="image" src="https://github.com/user-attachments/assets/13c3adc9-1553-40e4-8495-a38225900419" />


**Break-even point: Between months 5 and 6, when total revenue begins to exceed expenses.**
**First profitable month: Month 6, showing stable growth from that point onward**

***


## 2. Usability Testing Protocol

### Usability Test Planning

### 2.1 Planning Usability Tests with End Users

The goal of this protocol is to plan and structure the usability tests that will be conducted with the system’s final users during **Sprint 3**. The purpose is to evaluate how intuitive, efficient, and satisfying the user experience is when interacting with the system.

These tests will **not yet be executed** — this phase focuses only on **planning** based on the official “Usability Testing Protocol” reference. 

---

### Objective

Evaluate the ease of use, clarity, and efficiency of the system’s user interface for real end users. The test will focus on identifying potential usability issues and areas for improvement before deployment.

---

### Target Users

| Role | Profile Description | Level of Experience | Estimated Participants |
|------|----------------------|--------------------|------------------------|
| End Users (Primary) | Individuals who will use the system on a daily basis to manage and visualize information. | Medium (Familiar with web interfaces) | 4–6 |
| Admin / Manager (Secondary) | Users with access to administrative features (data management, validation). | High (Tech-savvy) | 2–3 |

---

### Test Scenarios

| ID | Scenario Description | Expected Action | Success Criteria |
|----|----------------------|-----------------|------------------|
| S1 | Log in to the system with valid credentials. | User accesses the system without errors. | Login completed in less than 30 seconds. |
| S2 | Navigate to the main dashboard and access relevant sections. | User finds and interacts with navigation menus easily. | 90% of users locate target sections without external help. |
| S3 | Edit or update a data record. | User successfully updates a record and saves changes. | Task completed in less than 2 minutes without confusion. |
| S4 | Interpret information displayed in tables or charts. | User correctly understands key data points. | At least 80% of users interpret information correctly. |
| S5 | Logout process. | User logs out successfully. | Task completed in less than 20 seconds. |

---

### Metrics to be Collected

| Metric | Description | Evaluation Method |
|---------|--------------|------------------|
| Task Success Rate | Percentage of successfully completed tasks. | Observation & logs |
| Time on Task | Time taken to complete each task. | Stopwatch / system logs |
| Error Rate | Number of mistakes or failed attempts. | Observation |
| User Satisfaction | Qualitative feedback on ease of use. | Post-test questionnaire |
| Navigation Efficiency | Number of clicks or steps per task. | Observation / heatmap tools |

---

### Testing Logistics

| Item | Description |
|------|--------------|
| **Phase** | Sprint 3 (Execution phase) |
| **Duration per Session** | ~30 minutes |
| **Location** | Remote via video call and screen sharing (or in-person if available) |
| **Tools** | Screen recorder, observation form, post-test survey |
| **Facilitator** | Usability testing coordinator (project team) |
| **Observers** | 1–2 developers or designers taking notes |

---

###  Deliverables (After Sprint 3 Execution)

- **Usability Test Report:** Consolidated results of all user sessions.  
- **Identified Usability Issues:** List of problems prioritized by severity.  
- **Recommendations:** Proposals for UI/UX improvements before final deployment.  
- **Updated Prototype:** Improved interface incorporating user feedback.


***


## 3. Code Development | Demo and Documentation
Follow the link and the instructions available in the README.md file. 
[DeataScope Repository](https://github.com/mariafer26/DataScope/tree/main)

### Backlog Update

[Backlog Link](https://github.com/users/mariafer26/projects/4/views/2)

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/2b2321bc-0c40-4490-bf20-df3ca25e72ef" />
---

<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/eb099a12-718e-4cea-bdb6-9d458ca100bf" />


***

## 4. Automated Software Testing | Demo

### Testing Strategy
<p>This document describes the automated testing strategy implemented in the <em>DataScope</em> project to ensure software quality, reliability, and correct system behavior.<br>
All delivered functionalities are covered by at least one automated test, following the Sprint 2 – MVP v2 evaluation criteria.</p>
<hr>
<h3>Testing Environment</h3>
<ul>
<li>
<p><strong>Framework:</strong> Django 4.2.16</p>
</li>
<li>
<p><strong>Testing Library:</strong> pytest 8.4.2 + pytest-django</p>
</li>
<li>
<p><strong>Coverage Tool:</strong> coverage.py (XML and terminal output)</p>
</li>
<li>
<p><strong>Security &amp; Quality Tools:</strong> bandit, flake8, black</p>
</li>
<li>
<p><strong>Automation:</strong> GitHub Actions CI/CD workflow (<code inline="">.github/workflows/ci.yml</code>)</p>
</li>
</ul>
<p>A virtual environment (<code inline="">.venv</code>) isolates dependencies and ensures test reproducibility.</p>
<hr>
<h3>Continuous Integration (CI/CD)</h3>
<p>Automated tests and quality checks are executed on every <strong>push</strong> or <strong>pull request</strong> through GitHub Actions.<br>
The workflow performs the following steps:</p>
<ol>
<li>
<p>Set up Python and dependencies.</p>
</li>
<li>
<p>Run static code analysis (<code inline="">flake8</code>, <code inline="">bandit</code>).</p>
</li>
<li>
<p>Execute all tests (<code inline="">pytest</code>).</p>
</li>
<li>
<p>Generate coverage reports (<code inline="">coverage.xml</code>).</p>
</li>
<li>
<p>Optionally upload results to Codecov if <code inline="">CODECOV_TOKEN</code> is configured.</p>
</li>
</ol>
<h3>Implemented Automated Tests</h3>
<p>All core features from Sprints 1 and 2 are now covered by automated tests.<br>
The following table summarizes the testing coverage according to the required format.</p>

Functionality (FR) | Type of Test | Justification
-- | -- | --
FR1 – User Registration | Integration (Functional Flow) | Validates correct user registration and rejection of invalid data.
FR2 – User Login / Logout | Integration | Confirms that session management works properly.
FR4 – Role Management (Admin / Standard) | Access Control | Ensures that standard users cannot access admin views.
FR6 – CSV/XLSX Upload | Unit + Integration | Tests file validation, upload, and parsing logic.
FR8 – Tabular Structure Validation | Integration | Ensures that uploaded files contain valid columns and rows.
FR10 – Natural Language Question Input | Unit | Validates reception and preprocessing of user questions.
FR11 – Automatic SQL Query Generation | Unit (Mocked AI Call) | Tests LLM integration logic without calling the API.
FR17 – Basic Statistics Calculation | Integration | Verifies computation of mean, median, max, and min values.
FR18 – Export to PDF | Integration | Confirms correct PDF generation and file download.
FR22 – Responsive Web Interface | Manual | Verified through exploratory testing on multiple devices.

<img width="985" height="609" alt="image" src="https://github.com/user-attachments/assets/c5ccf347-c8c9-4902-a2c3-54c0027445c0" />

<img width="497" height="530" alt="image" src="https://github.com/user-attachments/assets/c9806ca4-9088-4497-a61c-a53791f9a01e" />



## 5. Extras
### Static Code Analysis Fixes
From the extras we were able to fix some of the errors on the pipeline without including bandir for the check, took this solution because of the previous implementation with Flake and Black, also with code structure reviewing.
You can check the pipeline state on the master (principal) branch.


## 6. Meetings Evidence

### Weeklie: 12/8/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/6eeefbde-bbb8-4aae-86b0-ac727a3fe2b4" />
---

### Weeklie: 19/8/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/dfc3091c-b599-4e56-985b-6e9ae40f2c52" />
---

### Weeklie: 26/8/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/cad58547-f382-4bd7-89e1-06c9e67b705b" />
---

### Weeklie: 2/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/a5b92cea-2cbc-4801-b6ba-bc755652afdc" />
---

### Weeklie: 9/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/7833ad97-53ef-4076-bbeb-80fc202a3b15" />
---

### Weeklie: 16/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/e3063e37-f493-406a-9fec-53c865a2759e" />
---

### Weeklie: 30/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/f07c8e0f-8e11-4abe-aa64-13db874898b1" />
---

### Weeklie: 14/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/04092cf3-37d4-45d3-b085-183c1c6d4be5" />
---

### 7. Agreements Update
- Weeklies Frequency: Every 15 days (Twice or Three a Month).
- Weeklies Schedule: Tuesday - 9:30AM.
- Meetings and Communication: Teams, Outlook and WhatsApp Group.
- Techonolgies: Defined on First and Second Meeting (Previously mentioned).

### 8. Sources and References
* https://www.gartner.com/en/information-technology/glossary/dark-data
* https://www.founderjar.com/big-data-statistics/
* https://dataladder.com/es/el-impacto-de-la-mala-calidad-de-los-datos-riesgos-retos-y-soluciones/
* https://chat.openai.com/
* https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/
* https://black.readthedocs.io/en/stable/
* https://flake8.pycqa.org/en/latest/
* https://bandit.readthedocs.io/en/latest/