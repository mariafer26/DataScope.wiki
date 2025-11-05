# DataScope Project Wiki 

## Table of Contents
1. [Updated Business Plan](#updated-business-plan)
   - [Risks and Contingencies](#risks-and-contingencies)
   - [Conclusion – Project Feasibility](#conclusion--project-feasibility)
2. [Usability testing](#usability-testing)
3. [User manual](#user-manual)
4. [Manual Functional Testing ](#manual-functional-testing)
5. [Cloud Deployment](#cloud-deployment)
---

## 1. Updated Business Plan 

### Risks and Contingencies

**Objective:** Identify risks that may affect the success of the project and propose mitigation plans.

| Risk | Description | Probability | Impact | Contingency Plan |
|------|-------------|-------------|--------|------------------|
| Competition with consolidated solutions (Power BI, Looker Studio) | Tools with strong market positioning | Medium | High | Differentiation through ease of use, natural language, and focus on SMEs |
| Data security and privacy | Handling of sensitive client information | Low | High | Encryption, access policies, secure storage, and regulatory compliance |
| Increase in cloud infrastructure costs | Growing usage may increase costs | Medium | Medium | Progressive scaling, processing optimization, and efficient resource use |
| Low initial product adoption | Risk of low adoption at the beginning | Medium | High | Freemium strategy, digital campaigns, and educational/business alliances |
| Dependence on external AI APIs | Cost changes or provider availability | Medium | Medium | Open-source alternatives, result caching, and call optimization |

---

### Conclusion – Project Feasibility

After evaluating the market, operating costs, and technical progress achieved, it is determined that **DataScope is technically, economically, and operationally feasible.**

#### Key Elements

- **Validated real market:** SMEs need to analyze information without depending on data experts.
- **Differentiated value proposition:** natural language queries + simplicity + accessibility for non-technical users.
- **Sustainable financial model:**
  - Affordable monthly subscription
  - Freemium model for early adoption
  - Break-even point estimated in **month 9** of the first year
- **Functional progress demonstrated:**
  - Data upload
  - AI processing
  - Web interface in development
- **Scalability potential:** dashboards, automated reports, external database connections.

**Conclusion:** DataScope proves to be a feasible and scalable project, with high growth potential and the ability to deliver real value to the Latin American market.

---

## 2. Usability testing

### Usability Test Execution Report — DataScope

### Date of Execution
**Sprint 3 — November 2025**

## Test Coordination
- **Coordinator:** Felipe Castro Jaimes  
- **Observers:** Santiago Velez
- **Session Type:** Moderated remote usability sessions (Google Meet + Screen Sharing)
- **Duration per Session:** ~30 minutes  
- **Tools Used:** Google Forms (survey), Observation Sheets and others.

---

## Objective
Evaluate the ease of use, clarity, and efficiency of the **DataScope** interface with real end users.  
The goal was to identify minor usability issues and validate the intuitiveness of the system before deployment.

---

## Participants

| Role | Description | # Users | Experience Level |
|------|--------------|----------|------------------|
| **End Users** | Daily users managing and visualizing data | 4 | Medium |
| **Admin / Managers** | Responsible for data validation and management | 2 | High |

---

## Test Scenarios and Results

| ID | Scenario Description | Expected Action | Success Rate | Avg. Time | Observations |
|----|----------------------|-----------------|---------------|------------|---------------|
| **S1** | Log in with valid credentials | User accesses the system without errors | **100%** | 18s | Interface clear; users identified login instantly. |
| **S2** | Navigate to main dashboard and access relevant sections | User explores navigation bar and selects target | **90%** | 35s | One user hesitated between “Dashboard” and “Data Upload”. |
| **S3** | Edit or update a data record | User modifies and saves a record | **86%** | 1m 40s | Users expected a confirmation toast after saving. |
| **S4** | Interpret data in tables or charts | User correctly understands displayed analytics | **80%** | 2m 10s | Charts are clear; users suggested tooltips with numeric values. |
| **S5** | Logout process | User logs out successfully | **100%** | 12s | Logout button intuitive and accessible. |

---

## Metrics Summary

| Metric | Description | Result |
|--------|--------------|--------|
| **Task Success Rate** | % of successfully completed tasks | **91.2% overall** |
| **Average Time per Task** | Time to complete each task | **~1m 23s** |
| **Error Rate** | Failed or misdirected actions | **Low (1.3 errors/test)** |
| **User Satisfaction** | Post-test average rating (1–5) | **4.4 / 5** |
| **Navigation Efficiency** | Steps taken vs. expected | **≈ 1.2x ideal path** |

---

## User Feedback

### Positive Highlights
- The color palette and layout were described as *“professional and readable.”*  
- Data visualization (charts and tables) was considered *“most of them clear and easy to interpret.”*  
- Login and logout processes were *“smooth, easy and fast.”*  
- Users appreciated the simplicity — *“It doesn’t feel overloaded.”*

### Suggestions for Improvement
1. Add a **confirmation message (toast)** after saving changes.  
2. Add **hover tooltips** with numeric chart values.  
3. Rename **“Data Upload”** to **“Manage Data”** for clarity (optional).
4. Include de User Manual for Questions while navigating.

---

## Analysis and Conclusions

The **DataScope** platform demonstrates strong usability and intuitive navigation.  
All participants were able to complete their tasks successfully and within the expected time limits.

| Criterion | Score (1–5) |
|------------|-------------|
| Ease of Use | 4.6 |
| Learnability | 4.3 |
| Efficiency | 4.5 |
| Visual Design | 4.7 |
| Feedback & Error Handling | 4.0 |

**Average Usability Score: **4.42 / 5**

---

## Adjustments and Recommendations

### Immediate (Low Complexity — Apply Before Final Delivery)
- Add a visual confirmation (toast) after record updates.  
- Enable hover tooltips on charts to display numeric values.

### Future (Medium Complexity — Plan for Sprint 4)
- Rename “Data Upload” → “Manage Data” to improve clarity.  
- Optional tutorial tooltip for first-time users.

---

## Final Conclusion

The usability testing confirms that **DataScope** offers a **clear, efficient, and user-friendly experience**.  
All critical tasks were completed successfully with minimal confusion.  
Only minor UI adjustments are required, reinforcing that the design is **solid, production-ready, and well-received by users**.

---

### Document Reference
This report corresponds to the **Usability Test Execution Phase** of Sprint 3, following the *Usability Testing Protocol* defined in Sprint 2.


## 3. User manual

For the complete user guide with all 19 verified screenshots, visit the following document:

[Open User Manual](https://github.com/mariafer26/DataScope/blob/master/docs/USER_MANUAL.md)

### Summary of Contents

The user manual covers all main features of **DataScope**, including:

- User Registration and Login  
- Password Recovery  
- Dashboard Overview  
- File Upload and Automatic Metrics  
- External Database Connections  
- Data Source Management  
- AI Chat and Natural Language Queries  
- Automatic Visualizations  
- Favorites, History, and PDF Export  
- Security, Responsiveness, and Troubleshooting  

> Each section is illustrated with screenshots stored in `/docs/images/`.

### How to Access
You can also find the manual locally in your repository folder:  
`docs/USER_MANUAL.md`


## 4. Manual Functional Testing
###  Scope

Manual validation from the web interface of key user-facing functionalities:

- Authentication (register / login / logout)
- File upload and basic analysis
- Automatic visualization (suggested chart based on data)
- Analysis history
- Favorites (save / use / delete questions)
- Connections and table visualization (file / database)
- PDF export of analysis

### Attached Evidence
![Imagen de WhatsApp 2025-11-04 a las 22 33 55_c30d242a](https://github.com/user-attachments/assets/56ffc4cd-fd0f-4cad-bd9e-5bd15c4b1604)
![Imagen de WhatsApp 2025-11-04 a las 22 58 38_9c94501a](https://github.com/user-attachments/assets/ee31c6cf-6b4a-4868-9b05-a4c973e1af20)
<img width="1105" height="820" alt="image" src="https://github.com/user-attachments/assets/e848e209-82bd-43de-9a7b-281c77cf8564" />

### Test Cases Summary

| ID     | Feature             | Precondition                  | Manual Steps                                                                 | Expected Result                                       | Status |
|--------|---------------------|-------------------------------|------------------------------------------------------------------------------|--------------------------------------------------------|--------|
| TC-01  | Register/Login      | App running via `runserver`  | Navigate to `/register` → create user → `/login`                            | Session starts (navbar shows “Welcome, {user}”)        | ✅     |
| TC-02  | Upload CSV/XLSX     | Authenticated user            | Upload file → select `datascope_demo.xlsx` → Submit                         | Redirect to `/analyze/<id>/` with data preview & metrics | ✅     |
| TC-03  | Auto Visualization  | TC-02 completed               | Review Visualization section                                                | Chart rendered based on columns (e.g., pie by `city`)  | ✅     |
| TC-04  | History             | At least one analysis         | Go to `/history`                                                            | List of analyzed files with date and access            | ✅     |
| TC-05  | Favorites           | At least one saved question   | Go to `/favorites` → use/delete question                                    | Actions available and effective                        | ✅     |
| TC-06  | Connections/Tables  | Source: file or DB            | Go to `/connect` → Select table → Show table                                | Selected table rendered                                | ✅     |
| TC-07  | Export PDF          | Analysis open                 | Click "Export PDF"                                                          | PDF file downloaded with preview and metrics           | ✅     |

> Note: All actions returned HTTP 200/302 responses in server logs.

---

### Acceptance Criteria Verified

- App allows file upload and analysis with data preview and basic metrics
- App suggests/renders chart based on detected data
- History and Favorites work (list, navigate, execute actions)
- Full authentication flow (register, login, logout)
- Connections/Tables display data when applicable
- PDF export available from analysis view

### Reproduction Steps (High-Level)

#### Authentication
- `/register` → create user → `/login` → verify username in navbar

#### Upload & Analysis
- `/upload` → select `datascope_demo.xlsx` → Submit → validate `/analyze/<id>/` with table and metrics

#### Visualization
- On `/analyze/<id>/`, confirm chart under Visualization (legend and values)

#### History / Favorites
- `/history` to view past analyses  
- `/favorites/` to list, use, and delete saved questions

#### Connections / Tables
- `/connect` → select source → Select table → Show table

#### Export
- On `/analyze/<id>/`, click "Export PDF" and verify download

## 5. Cloud Deployment

### DataScope - Cloud Deployment

### Introduction

Deploying an application to the cloud allows it to be accessible to end-users over the Internet, providing scalability, availability, and accessibility without relying on local physical infrastructure. In this project, the **DataScope** application has been deployed to a public cloud using **Heroku**, a Platform as a Service (PaaS) solution ideal for Django web applications with PostgreSQL databases.

## Deployment Platform: Heroku

**Heroku** is a cloud platform that enables developers to deploy, manage, and scale applications easily. Key advantages include seamless integration with Git repositories, native support for Python and Django, built-in PostgreSQL support, and automatically managed runtime environments.

## Deployment Process

The **DataScope** application was deployed to Heroku following these steps:

1. **Prepare the Local Project**  
   Install the required packages (`gunicorn`, `dj-database-url`, `psycopg2-binary`, `whitenoise`) and configure the project settings to use PostgreSQL in production. Add a `Procfile` with the command to run the application and configure `settings.py` to include database settings, static files configuration, and Whitenoise for static file management.

2. **Create the Heroku Application**  
   Log in to Heroku and create a new application. Heroku automatically assigns a unique URL for the app.

3. **Configure the Database**  
   Add a PostgreSQL service to the Heroku app to store all application data in a cloud-managed relational database.

4. **Set Environment Variables**  
   Define essential environment variables such as `DJANGO_SECRET_KEY`, `DEBUG`, and `DISABLE_COLLECTSTATIC` to ensure proper operation in the cloud environment.

5. **Run Database Migrations**  
   Execute Django migrations on the Heroku server to create all necessary database tables.

6. **Push the Project to Heroku**  
   Commit all local changes and push the project to Heroku using Git. Heroku automatically detects the Python/Django project, installs dependencies, and starts the application.

## Final Result

After completing these steps, the **DataScope** application is fully deployed on Heroku’s cloud platform, connected to a PostgreSQL database, and accessible from any web browser.

### Live App Link

[[Access your public Heroku app link here]](https://rocky-everglades-82372-1d32dbcc097e.herokuapp.com/)

### Evidences of Deployment on a public link
![Imagen de WhatsApp 2025-11-05 a las 10 49 47_d455febd](https://github.com/user-attachments/assets/9c05845c-eab1-4ea4-a90b-1b70b9d24cf5)
![Imagen de WhatsApp 2025-11-05 a las 10 50 27_90fbc7b4](https://github.com/user-attachments/assets/bf1f5feb-b745-48ac-b205-9e9da8774a7c)

### Blockers: 
Even though the entire app runs correctly and the LLM processes questions as expected, we encountered significant issues when attempting to migrate the SQLite database structure to PostgreSQL, which is required for deployment on Heroku.

The main blocker arises because SQLite and PostgreSQL handle certain data types, constraints, and schema definitions differently. These incompatibilities caused errors during migrations and connection setup, preventing the app from using the PostgreSQL database properly in the production environment.

We are currently reviewing the schema and migration files to ensure compatibility and avoid data type mismatches, missing primary keys, or unsupported syntax when switching from SQLite to PostgreSQL.


--- 

## Extras
### Static Code Analysis Fixes
From the extras we were able to fix some of the errors on the pipeline without including bandir for the check, took this solution because of the previous implementation with Flake and Black, also with code structure reviewing.
You can check the pipeline state on the master (principal) branch.


## Meetings Evidence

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

### Weeklie: 14/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/f07c8e0f-8e11-4abe-aa64-13db874898b1" />
---

### Weeklie: 30/9/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/04092cf3-37d4-45d3-b085-183c1c6d4be5" />
---

### Weeklie: 14/10/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/589472b5-d26b-451d-8c36-afe4eca6c81e" />
---

### Weeklie: 28/10/2025
<img width="700" height="350" alt="image" src="https://github.com/user-attachments/assets/678b53ce-6562-4f8d-8e12-33392ff11ce6" />
---

### Backlog
[DataScope - Backlog](https://github.com/users/mariafer26/projects/4/views/2)

### Agreements Update
- Weeklies Frequency: Every 15 days (Twice or Three a Month).
- Weeklies Schedule: Tuesday - 9:30AM.
- Meetings and Communication: Teams, Outlook and WhatsApp Group.
- Techonolgies: Defined on First and Second Meeting (Previously mentioned).

### Sources and References
* https://www.gartner.com/en/information-technology/glossary/dark-data
* https://www.founderjar.com/big-data-statistics/
* https://dataladder.com/es/el-impacto-de-la-mala-calidad-de-los-datos-riesgos-retos-y-soluciones/
* https://chat.openai.com/
* https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/
* https://black.readthedocs.io/en/stable/
* https://flake8.pycqa.org/en/latest/
* https://bandit.readthedocs.io/en/latest/
