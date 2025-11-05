# DataScope Project Wiki 

## Table of Contents
1. [Updated Business Plan](#updated-business-plan)
   - [Risks and Contingencies](#risks-and-contingencies)
   - [Conclusion – Project Feasibility](#conclusion--project-feasibility)
2. [Usability testing](#usability-testing)
3. [User manual](#user-manual)
4. [Manual Functional Testing ](#manual-functional-testing)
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
