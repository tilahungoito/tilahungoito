<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0F0C29,45:302B63,100:00C2FF&text=Tilahun%20Goitom&fontColor=FFFFFF&fontSize=56&fontAlignY=36&animation=twinkling&desc=Agentic%20AI%20%C2%B7%20Machine%20Learning%20%C2%B7%20ERP%20%26%20Health%20Systems%20%C2%B7%20Ethiopia&descAlignY=58&descSize=18&descColor=A5F3FC" alt="Tilahun Goitom — Agentic AI, Machine Learning, ERP and Health Systems, Ethiopia" width="100%"/>

<a href="https://tilahun.pro.et">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=19&duration=2800&pause=900&color=22D3EE&center=true&vCenter=true&width=760&height=40&lines=Building+AI+agents+that+plan%2C+use+tools+and+stay+in+bounds;Training+vision+and+tabular+models+in+Google+Colab;Shipping+ML+into+real+web+and+mobile+products;Auditable+ERP+and+finance+systems+for+Africa" alt="Typing animation" />
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tilahun.pro.et)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tilahun-goitom-559401302/)
[![Email](https://img.shields.io/badge/Email-EC4899?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tilahun1goitomg@gmail.com)

</div>

<br/>

I build **AI that ships**: agents with guardrails, machine-learning models trained on real image and tabular data, and the production software around them, from health assistants to ERP and finance systems for Ethiopia and Africa. B.Sc. in Software Engineering (Mekelle University), Cisco Networking Academy trained.

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:7C3AED,50:22D3EE,100:EC4899&animation=fadeIn" width="100%" alt=""/>

## 🤖 Agentic AI

Agents that reason and act, always inside explicit permission and approval boundaries.

| | Agent | What it does |
|---|---|---|
| 🩺 | **AI doctor** (HealthyDoc / RealDoc) | Multi-turn consultation and structured symptom analysis with Llama 3.1, with triage guidance in English, Amharic and Tigrinya |
| 💬 | **Nutrition assistant** (Nourish AI) | LLM assistant for parent education, working from the project's nutrition data and the child's assessment results |
| 📒 | **Finance assistant** (SERK ERP) | Answers questions about the books and prepares draft journals, invoices and bills. It acts as the signed-in user and **can never submit, approve or post** |
| 📄 | **CV and matching agent** (jobs marketplace) | Parses CVs with AI and produces explainable matches between candidates and roles |

<sub>Design rule: the agent proposes, a human approves. Autonomy is bounded by the same permissions as any user.</sub>

## 🧠 Machine learning, from Colab to production

I train models in **Google Colab** on image and raw tabular datasets, evaluate them honestly, then export them (`.h5`, ONNX, TFLite, TensorFlow.js) and serve them in real apps.

```mermaid
flowchart LR
    D["Raw data<br/>images + tabular"] --> C["Google Colab<br/>clean, augment, train"]
    C --> E["Evaluate<br/>per-class metrics"]
    E --> X["Export<br/>h5 · ONNX · TFLite · TF.js"]
    X --> S["FastAPI / Flask service"]
    S --> A["Agent + guardrails"]
    A --> U["Web and Flutter apps"]
    classDef n fill:#1e1b4b,stroke:#22d3ee,color:#e0f2fe,stroke-width:1.5px
    class D,C,E,X,S,A,U n
```

| Model | Data | Result |
|---|---|---|
| 🥗 Ethiopian food recognition (MobileNetV2) | 29 local foods, about 1,000 images | **80% validation accuracy**, macro F1 0.73 |
| 🦟 Malaria detection (CNN) | Blood-smear cell images | Integrated and served in the app |
| 🫁 Pneumonia detection (CNN) | Chest X-rays | Integrated and served in the app |
| 👶 Child malnutrition status (Random Forest) | WHO z-score synthetic records | Learns the WHO classification rules |
| ❤️ Heart-disease risk · 💳 credit scoring | Tabular clinical and financial data | Flask app and notebook |

Full write-up with honest limits: [**Nourish Ethiopia AI**](https://github.com/tilahungoito/nourish-ethiopia-ai).

<img src="https://capsule-render.vercel.app/api?type=rect&height=3&color=0:EC4899,50:22D3EE,100:7C3AED&animation=fadeIn" width="100%" alt=""/>

## 🚀 Selected work

**🥗 Nourish Ethiopia AI** · *graduation research* · [write-up](https://github.com/tilahungoito/nourish-ethiopia-ai)
Child malnutrition assessment, local-food recognition and a nutrition-education assistant, with a local-first mobile client.
`Python` `FastAPI` `TensorFlow` `Next.js` `Flutter`

**🩺 HealthyDoc & RealDoc** · *graduation research* · [web](https://github.com/tilahungoito/healthydoc) · [mobile](https://github.com/tilahungoito/healthAssistaint-mobileApp)
AI health assistant with symptom analysis, AI doctor chat, CNN malaria and pneumonia detection and a facility finder.
`Next.js` `Flutter` `TensorFlow` `PostgreSQL`

**📒 SERK business platform** · *private* · [Finance ERP write-up](https://github.com/tilahungoito/serk-finance-erp)
IFRS-oriented finance ERP (double-entry ledger, maker-checker approvals, VAT, payroll), grain-mill and pharmacy POS with offline-first Flutter clients, and a P2P payments platform with escrow.
`Go` `Django` `PostgreSQL` `Flutter` `Docker`

**🏭 Manufacturing ERP / MES** · *private* · [write-up](https://github.com/tilahungoito/manufacturing-erp-mes)
Construction-materials (PVC, HDPE, PPR pipe) plant system with an append-only inventory ledger, versioned BOMs, QC, MRP, costing and offline shop-floor terminals.
`Django` `DRF` `PostgreSQL` `Redis` `Celery`

**🔗 ledger-seal** · *open source* · [code and tests](https://github.com/tilahungoito/ledger-seal) · [try it live](https://tilahun.pro.et/#proof)
Shows when someone quietly changes an old record, using a SHA-256 hash chain. No dependencies.
`JavaScript` `Node.js`

<sub>Private projects are available as architecture walkthroughs and demos on request.</sub>

## 🛠️ Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

Also: NestJS · .NET · Node.js · React Native · Redis · Solidity · Cisco networking

## 🐍 Contribution activity

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tilahungoito/tilahungoito/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tilahungoito/tilahungoito/output/github-contribution-grid-snake.svg">
  <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/tilahungoito/tilahungoito/output/github-contribution-grid-snake.svg">
</picture>
</div>

## 📬 Contact

Open to engineering roles and collaborations: [portfolio](https://tilahun.pro.et) · [email](mailto:tilahun1goitomg@gmail.com) · [LinkedIn](https://www.linkedin.com/in/tilahun-goitom-559401302/)

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:00C2FF,50:302B63,100:0F0C29&section=footer&animation=fadeIn" width="100%" alt=""/>
