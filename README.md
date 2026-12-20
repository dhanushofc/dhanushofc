<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Dhanush Ginkala — Building reliable forecasting, computer vision, and applied ML systems." src="./assets/header-light.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://portfolio-eta-woad-62.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0969DA?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/dhanush-ginkala"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  <a href="mailto:dhanushhyd25@gmail.com"><img src="https://img.shields.io/badge/Email-1F2328?style=flat-square&logo=gmail&logoColor=EA4335" alt="Email" /></a>
</p>

## About

B.Tech CSE graduate from **ICFAI Foundation for Higher Education (IFHE)** focused on applied machine learning, time-series forecasting, and computer vision. I care about turning messy real-world signals—oceanographic grids, financial streams, unstructured text, and webcam feeds—into evaluated, reproducible systems.

## Experience

**INCOIS** · *Deep Learning Intern*  
Built and benchmarked 7-day rolling Sea Surface Temperature (SST) forecasting pipelines over the Arabian Sea using **ConvLSTM**, **Amazon Chronos**, and **IBM Granite TSFM**. Introduced **PostGain** slope calibration on NetCDF4/OISST data, validated against 37 in-situ Argo floats.  
→ [Repository](https://github.com/dhanushofc/SatelliteGAN) · [Research Manuscript](https://github.com/dhanushofc/SatelliteGAN/blob/main/docs/manuscript-dhanush.md)

**Skillbanc** · *Educational Content Contributor*  
Authored programmatic **Manim** animation templates for Grades 1–8 math (geometry, measurement, symmetry) with **10+ merged pull requests**.  
→ [Upstream Repository](https://github.com/Skillbanc/manim-templates)

## Featured Work

### Flagship — [Sea Surface Temperature Forecasting (`SatelliteGAN`)](https://github.com/dhanushofc/SatelliteGAN)

Compared three fundamentally different architectures—a custom **ConvLSTM** (~300K params), zero-shot **Amazon Chronos** (200M), and zero-shot **IBM Granite TTM** (71K)—on 16,290 days of 0.25° OISST data (`60×48` spatial grid, 90-day rolling evaluation). Applied a ridge residual + **PostGain** slope correction pipeline without retraining the foundation models.

| Model | RMSE (↓) | Slope | 5-Gate Eval | Note |
| :--- | :---: | :---: | :---: | :--- |
| **IBM Granite TTM** | **0.1196°C** | **0.9436** | **5 / 5** | Best single model with PostGain (`×1.020`) |
| Amazon Chronos (det.) | 0.1200°C | 0.9488 | 5 / 5 | Zero-shot Transformer with PostGain (`×1.040`) |
| ConvLSTM Baseline | 0.1417°C | 0.9408 | 5 / 5 | Top Argo float validation (**R² = 0.943**, 37 floats) |

*Note: Repo retains its original `SatelliteGAN` name from early internship exploration.*  
`PyTorch` · `Amazon Chronos` · `IBM Granite TSFM` · `scikit-learn` · `NetCDF4` · `SciPy` · `Git LFS`

### Selected ML & Data Systems

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/dhanushofc/Automated-Financial-Anomaly-Detection-Trend-Forecasting">Financial Anomaly Detection &amp; Forecast</a></strong><br/>
      End-to-end transaction monitoring pipeline (RTGS, ACH, Card) with ETL trust-boundary validation, autoregressive <strong>Ridge regression</strong> (30-day out-of-sample), and 3σ residual outlier alerts visualized in ApexCharts.<br/>
      <sub>Python · scikit-learn · Pandas · ApexCharts</sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/dhanushofc/Dynamic-Policy-Input-Trend-Analysis-Engine-for-Consumer-Complaints">Consumer Complaints Trend Engine</a></strong><br/>
      NLP policy-analytics platform using a pure-Python Naive Bayes token classifier (optional Gemini 1.5 Flash fallback) and tunable Z-score anomaly detection with an interactive systemic risk heatmap.<br/>
      <sub>Python · NLP · SQLite · Chart.js · Gemini API</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/dhanushofc/Macro-Climate-Financial-Risk-Stress-Testing-Simulator">Macro-Climate Stress-Testing Simulator</a></strong><br/>
      Zero-dependency banking portfolio stress tester solving analytic 3×3 OLS regressions (Cramer's rule) over 20 years of climate/default records to project Basel III CAR under NGFS scenarios.<br/>
      <sub>Python · OLS · SQLite3 · SVG Reporting</sub>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/dhanushofc/emergency-alert-system">Real-Time Emergency Alert System</a></strong><br/>
      Passive webcam distress detector extracting 21 MediaPipe hand landmarks (63-feature vector) for scikit-learn classification, triggering Twilio SMS and voice calls with a 60s cooldown.<br/>
      <sub>Python · MediaPipe · OpenCV · scikit-learn · Twilio</sub>
    </td>
  </tr>
</table>

### More Work

- **[Chat App](https://github.com/dhanushofc/chat-app-frontend)** — Real-time full-stack messaging with Socket.IO, Express, and MongoDB Atlas ([Backend](https://github.com/dhanushofc/chat-app-backend) · [Live Demo](https://chat-app-frontend-liart-beta.vercel.app))
- **[Manim Templates](https://github.com/Skillbanc/manim-templates)** — 10+ merged PRs contributing programmatic math animations ([Fork](https://github.com/dhanushofc/manim-templates))

## Tech Stack

**ML & Deep Learning**  
![Python](https://img.shields.io/badge/Python-1F2328?style=flat-square&logo=python&logoColor=FFD43B)
![PyTorch](https://img.shields.io/badge/PyTorch-1F2328?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1F2328?style=flat-square&logo=scikitlearn&logoColor=F7931E)
![Amazon Chronos](https://img.shields.io/badge/Amazon_Chronos-1F2328?style=flat-square)
![IBM Granite TSFM](https://img.shields.io/badge/IBM_Granite_TSFM-1F2328?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-1F2328?style=flat-square&logo=opencv&logoColor=5C88DA)
![MediaPipe](https://img.shields.io/badge/MediaPipe-1F2328?style=flat-square&logo=mediapipe&logoColor=0097A7)

**Data & Scientific Computing**  
![NumPy](https://img.shields.io/badge/NumPy-1F2328?style=flat-square&logo=numpy&logoColor=4DABCF)
![Pandas](https://img.shields.io/badge/Pandas-1F2328?style=flat-square&logo=pandas&logoColor=E7E9ED)
![SciPy](https://img.shields.io/badge/SciPy-1F2328?style=flat-square&logo=scipy&logoColor=8CAAE6)
![Matplotlib](https://img.shields.io/badge/Matplotlib-1F2328?style=flat-square&logo=python&logoColor=79C0FF)
![NetCDF4](https://img.shields.io/badge/NetCDF4-1F2328?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-1F2328?style=flat-square&logo=sqlite&logoColor=7CC5E3)
![Manim](https://img.shields.io/badge/Manim-1F2328?style=flat-square&logo=python&logoColor=A371F7)

**Web & Supporting Stack**  
![TypeScript](https://img.shields.io/badge/TypeScript-1F2328?style=flat-square&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-1F2328?style=flat-square&logo=javascript&logoColor=F7DF1E)
![C++](https://img.shields.io/badge/C++-1F2328?style=flat-square&logo=cplusplus&logoColor=659AD2)
![React](https://img.shields.io/badge/React-1F2328?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-1F2328?style=flat-square&logo=tailwindcss&logoColor=38B2AC)
![Node.js](https://img.shields.io/badge/Node.js-1F2328?style=flat-square&logo=nodedotjs&logoColor=5FA04E)
![Express](https://img.shields.io/badge/Express-1F2328?style=flat-square&logo=express&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-1F2328?style=flat-square&logo=socketdotio&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-1F2328?style=flat-square&logo=mongodb&logoColor=47A248)
![Chart.js](https://img.shields.io/badge/Chart.js-1F2328?style=flat-square&logo=chartdotjs&logoColor=FF6384)
![ApexCharts](https://img.shields.io/badge/ApexCharts-1F2328?style=flat-square)

**Tools & Deployment**  
![Git](https://img.shields.io/badge/Git-1F2328?style=flat-square&logo=git&logoColor=F05032)
![Git LFS](https://img.shields.io/badge/Git_LFS-1F2328?style=flat-square&logo=gitlfs&logoColor=F64935)
![Vercel](https://img.shields.io/badge/Vercel-1F2328?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-1F2328?style=flat-square&logo=render&logoColor=46E3B7)
![Twilio](https://img.shields.io/badge/Twilio-1F2328?style=flat-square)
