<h1 align="center">Hi, I'm Om Dixit 👋</h1>
<h3 align="center">Software Engineer at LTM · Backend Engineering & Applied AI</h3>

<p align="center">
  Bengaluru, India · UTC+5:30 · Open to remote roles
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omdixit03/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="Connect on LinkedIn"></a>
  <a href="https://github.com/omdixit-2709?tab=repositories"><img src="https://img.shields.io/badge/Repositories-24292F?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Browse my GitHub repositories"></a>
</p>

## 👨‍💻 About me

I build APIs that connect machine learning models to business applications. Two questions guide my work. **Can someone check the answer? What happens when the model is unavailable?**

- At **LTM**, I've built document summarization and field extraction workflows, integrated banking services with Spring Boot, and improved SQL reporting pipelines.
- For my **document assistant**, I built a retrieval pipeline that answers questions about PDFs and Markdown with references to the source text. If one provider fails, the application can switch between OpenAI and Claude.
- In my [sentiment analysis API](https://github.com/omdixit-2709/CICD_MLOP), I expose model readiness and prediction latency so callers can distinguish a slow prediction from an unavailable model.

## 🚀 Featured project

### [Serving a sentiment model with FastAPI](https://github.com/omdixit-2709/CICD_MLOP)

Send a sentence to `POST /predict` and the API returns the predicted sentiment, its probability, and the processing time. If the model or vectorizer is missing, the endpoint returns HTTP 503.

| Engineering question | Where to look |
| --- | --- |
| Is the model ready to serve requests? | [Readiness check in `/health`](https://github.com/omdixit-2709/CICD_MLOP/blob/main/direct_api.py#L145-L159) |
| How long does a prediction take? | [Prometheus timer and prediction response](https://github.com/omdixit-2709/CICD_MLOP/blob/main/direct_api.py#L187-L215) |
| How do I check the API behavior? | [FastAPI tests](https://github.com/omdixit-2709/CICD_MLOP/blob/main/tests/test_api.py) · [GitHub Actions workflow](https://github.com/omdixit-2709/CICD_MLOP/blob/main/.github/workflows/ci-cd.yml) |

📖 [Read my project report on model training, API design, and deployment choices](https://github.com/omdixit-2709/CICD_MLOP/blob/main/PROJECT_REPORT.md)

## 📡 Monitoring and real-time systems

- **[Network anomaly alerts](https://github.com/omdixit-2709/Netword-Intrusion_Detection)** · Follow a [prediction through the FastAPI backend](https://github.com/omdixit-2709/Netword-Intrusion_Detection/blob/main/backend/main.py#L240-L328) to see how it records an alert in MongoDB and sends an update over WebSockets.
- **[Network traffic monitor](https://github.com/omdixit-2709/network-analyzer)** · See how I [turn packet data into CloudWatch metrics](https://github.com/omdixit-2709/network-analyzer/blob/main/packet-analyser.py#L213-L241) and check when to trigger an alert.

## 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-285A83?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-00776D?style=for-the-badge&logo=fastapi&logoColor=white)
![Java](https://img.shields.io/badge/Java-99431E?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-357421?style=for-the-badge&logo=springboot&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-365A73?style=for-the-badge)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-075AAA?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-B53B20?style=for-the-badge&logo=prometheus&logoColor=white)

## 🌱 Open source & collaboration

I'm interested in contributing regression tests and runnable examples to Python libraries. I'm especially keen to work on document retrieval, API reliability, and observability.

If you're building a backend or applied AI team, or have a Python issue I could help reproduce, [let's connect on LinkedIn](https://www.linkedin.com/in/omdixit03/).

