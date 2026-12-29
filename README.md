# Om Dixit

**Software engineer at LTM · Bengaluru, India (UTC+5:30)**  
Python & FastAPI · Java & Spring Boot · SQL · AWS

I build APIs that connect AI models to business applications. At LTM, I’ve built workflows that summarize documents and extract key fields, written Spring Boot integrations for banking services, and improved SQL pipelines for reporting.

**How can someone check an AI answer?** That question shaped my document assistant. I built a retrieval-augmented generation (RAG) pipeline for PDFs and Markdown that returns source references with each answer. I also added a fallback between OpenAI and Claude when a provider fails.

## Selected projects

| Project | What to look for in the code |
| --- | --- |
| [Sentiment analysis API](https://github.com/omdixit-2709/CICD_MLOP) | A FastAPI [prediction endpoint](https://github.com/omdixit-2709/CICD_MLOP/blob/main/direct_api.py#L168) that reports class probabilities, measures inference time with Prometheus, and returns HTTP 503 when the model is unavailable. |
| [Network traffic monitor](https://github.com/omdixit-2709/network-analyzer) | How I turn Scapy packet data into [bandwidth, packet rate, and protocol metrics](https://github.com/omdixit-2709/network-analyzer/blob/main/packet-analyser.py#L213) for an AWS CloudWatch dashboard. |
| [Network anomaly alerts](https://github.com/omdixit-2709/Netword-Intrusion_Detection) | Follow a [traffic prediction](https://github.com/omdixit-2709/Netword-Intrusion_Detection/blob/main/backend/main.py#L240) through the FastAPI service to alert storage and live WebSocket updates. |

## Get in touch

I’m interested in remote backend and applied AI roles, especially work on document retrieval, API integrations, and observability. I also welcome open-source collaboration on Python libraries, regression tests, and examples.

[Connect with me on LinkedIn](https://www.linkedin.com/in/omdixit03/)
