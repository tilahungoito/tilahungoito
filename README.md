<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:0B1220,100:1E293B&text=Tilahun%20Goitom&fontColor=F8FAFC&fontSize=46&fontAlignY=40&desc=Software%20Engineer%20%C2%B7%20AI%2C%20ERP%20%26%20Health%20Systems%20%C2%B7%20Ethiopia&descAlignY=68&descSize=16&descColor=94A3B8" alt="Tilahun Goitom — Software Engineer building AI, ERP and health systems in Ethiopia" width="100%"/>

<sub>Go &nbsp;·&nbsp; TypeScript &nbsp;·&nbsp; Python / Django &nbsp;·&nbsp; PostgreSQL &nbsp;·&nbsp; Flutter &nbsp;·&nbsp; Applied AI &nbsp;·&nbsp; 🇪🇹 Ethiopia</sub>

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-0B1220?style=flat-square&logo=googlechrome&logoColor=white)](https://tilahungoito.github.io/tilahun-tech-radar/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tilahun-goitom-559401302/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:tilahun1goitomg@gmail.com)

</div>

<br/>

I'm a software engineer, IT administrator and Cisco-certified network professional with a **B.Sc. in Software Engineering from Mekelle University**. I build **business-critical software for Ethiopia and Africa**: applied AI for health and nutrition, ERP and ledgers, manufacturing and retail systems, marketplaces and payments. These are systems where correctness, auditability and offline-tolerant design matter more than demos.

<br/>

## 🎓 Graduation research: applied AI for health

My final-year research, built over two semesters, applies machine learning and LLMs to health and nutrition problems in Ethiopia. Each project ships as a working web app and a Flutter mobile client.

### Nourish Ethiopia AI: nutrition recommender and child growth monitoring

An AI-first system that gives parents personalised nutrition guidance, recognises local foods from a photo and flags child malnutrition early.

- **Child health assessment:** WHO/UNICEF growth standards combined with a Random Forest model to classify *healthy, stunted, wasted or underweight*
- **Food recognition:** a MobileNetV2 CNN identifies local dishes such as shiro, injera and gomen, then looks up nutrients in the **Ethiopian Food Composition Table (EFCT 2025)**
- **Deficiency detection:** a real-time Nutrient Sufficiency Ratio engine that prioritises corrective meals (for example iron-rich lentils) when a child falls into a critical zone
- **Nutrition education:** a GPT-4o chatbot grounded in the system's own nutrition data
- **Built for low resources:** lazy model loading, memory reclamation for 512 MB hosts and a local-first mobile client with atomic sync
- **Privacy by design:** trained on synthetic data that follows WHO z-score distributions, so no protected health information is used

`Python` `FastAPI` `TensorFlow / Keras` `scikit-learn` `Next.js` `Flutter` `PostgreSQL` `Prisma`

### HealthyDoc and RealDoc: AI health assistant (web and mobile)

[**HealthyDoc**](https://github.com/tilahungoito/healthydoc) is the web app. [**RealDoc**](https://github.com/tilahungoito/healthAssistaint-mobileApp) is the Flutter app with the same functionality.

- **AI symptom analysis and AI doctor consultation** using Llama 3.1 on Groq
- **Medical image detection:** CNN models for **malaria** (blood-cell images) and **pneumonia** (chest X-rays)
- **Body scanner:** a visual body map for symptom analysis
- **Health facility finder:** nearby hospitals, clinics and pharmacies on an interactive map
- **Voice input** and full **English / Amharic / Tigrinya** support
- **Secure accounts:** Better Auth with Google sign-in, a guest mode and a private health history

`Next.js 16` `TypeScript` `Flutter` `Python` `TensorFlow` `Prisma` `PostgreSQL` `Groq`

<br/>

## 🏭 Currently building: SERK products

Production-minded platforms for Ethiopian businesses, mostly **Go, Django and PostgreSQL** back ends with **Next.js** and **Flutter** clients, containerized and deployed with Docker, Kubernetes and Railway.

| Product | What it is | Stack | Status |
|---|---|---|---|
| **SERK Finance ERP** | IFRS-oriented accounting and ERP: double-entry ledger with maker-checker approval, sales, purchases, inventory, payroll, VAT and period close | Go · PostgreSQL · TypeScript | Release candidate |
| **Manufacturing ERP / MES** | ERP and shop-floor system for **construction-materials manufacturing** (PVC, HDPE and PPR pipes and fittings): append-only inventory ledger, versioned BOMs and formulas, production orders, QC, MRP, costing and accounting, with offline factory-floor terminals | Django · DRF · PostgreSQL · Redis · Celery | Architecture and implementation |
| **SERK Mill** | Point of sale and mini-ERP for grain mills: offline-first Flutter cashier app, thermal receipt printing, row-level security and Amharic / Tigrinya / English UI | PostgreSQL · Django · Flutter | v2.0 |
| **SERK PharmaOS** | Pharmacy operating system: secure POS, mini-ERP, built-in intelligence and multi-branch management | Python · PostgreSQL · TypeScript · Docker | Release candidate |
| **Duka** | Offline-first shop manager for retail and wholesale, with conflict-free sync, reservations, scan-to-receive and a portable company file | Node.js · PostgreSQL · PWA | In development |
| **SerkBirr** | Peer-to-peer USDT ↔ ETB trading PWA with escrow, KYC, merchant tools and an admin console | Go · Next.js · PostgreSQL · Solidity | In testing (test networks) |
| **Bider** | Configurable auction platform: PWA, wallet payments and a deterministic winner-selection formula engine | TypeScript · PostgreSQL | In development |

<sub>These repositories are private. Happy to walk through architecture and demos on request.</sub>

<br/>

## Other systems I've built

- **Multi-branch restaurant, delivery and hotel management:** Django 5, Alpine.js, offline-capable, with an English and Amharic user manual
- **Furniture e-commerce platform:** omnichannel storefront, order tracking and staff back office, as a Docker-based monorepo
- **Job and freelance marketplace PWA:** AI-parsed CVs, explainable matching, a lightweight ATS and milestone escrow, on Next.js and PostgreSQL with pgvector
- **Tender and auction hub** for Ethiopia, built as an installable PWA
- **Mining bureau governance system:** NestJS and PostGIS API with a Next.js interface
- **Health insurance management (EHealthSuite):** contributor on a multi-tenant NestJS and PostgreSQL platform covering policies, members, claims and fraud rules

<br/>

## Public repositories

| Project | Description | Stack |
|---|---|---|
| [**FindProducts**](https://github.com/tilahungoito/Findproducts) · [live](https://findproducts-2.onrender.com/) | Full-stack marketplace for listing and trading products, with Google OAuth and JWT sessions | MERN · Vite |
| [**Heart disease predictor**](https://github.com/tilahungoito/CodeAlpha_diseases_predictor) | Flask web app that predicts heart disease risk with machine learning | Python · Flask · scikit-learn |
| [**Credit scoring model**](https://github.com/tilahungoito/CodeAlpha_score_predictor) | Credit scoring model built from scratch in Python | Python |
| [**Data Science (COIL)**](https://github.com/tilahungoito/TrainingDataScience-tomasmore) | Coursework from the COIL data science programme with Thomas More | Python · Jupyter |

<br/>

## Tech stack

<table>
<tr><td><b>Languages</b></td><td>

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

</td></tr>
<tr><td><b>Backend</b></td><td>

![Go](https://img.shields.io/badge/chi-00ADD8?style=flat-square&logo=go&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)

</td></tr>
<tr><td><b>Frontend &amp; mobile</b></td><td>

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)

</td></tr>
<tr><td><b>Data</b></td><td>

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle-C5F74F?style=flat-square&logo=drizzle&logoColor=black)

</td></tr>
<tr><td><b>AI / ML</b></td><td>

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

</td></tr>
<tr><td><b>Infra &amp; networking</b></td><td>

![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=flat-square&logo=cisco&logoColor=white)

</td></tr>
</table>

<br/>

## Engineering principles

- **Correctness first** with integer money, double-entry ledgers, maker-checker approvals and audit trails
- **Local context** from multi-language UIs (English, Amharic, Tigrinya) to offline-tolerant, low-bandwidth operation
- **Operable by default** with Docker, health checks, migrations, runbooks and staged deployments
- **Documented** with requirements docs, implementation plans and user manuals shipped alongside the code

<br/>

## GitHub

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=tilahungoito&show_icons=true&theme=transparent&title_color=94A3B8&text_color=CBD5E1&icon_color=60A5FA&hide_border=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=tilahungoito&show_icons=true&theme=default&hide_border=true">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=tilahungoito&show_icons=true&theme=default&hide_border=true" alt="GitHub stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=tilahungoito&layout=compact&theme=transparent&title_color=94A3B8&text_color=CBD5E1&hide_border=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=tilahungoito&layout=compact&theme=default&hide_border=true">
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=tilahungoito&layout=compact&theme=default&hide_border=true" alt="Top languages" />
</picture>

</div>

<br/>

## Education &amp; certifications

**B.Sc. Software Engineering**, Mekelle University &nbsp;·&nbsp; **Cisco** Enterprise Networking &nbsp;·&nbsp; **Data Science COIL**, Thomas More (Belgium)

<br/>

<div align="center">

<sub>Open to collaborations and engineering roles. Reach me by <a href="mailto:tilahun1goitomg@gmail.com">email</a> or on <a href="https://www.linkedin.com/in/tilahun-goitom-559401302/">LinkedIn</a>.</sub>

</div>
