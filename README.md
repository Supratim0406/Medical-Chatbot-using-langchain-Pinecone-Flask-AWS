# 🏥 Medical Chatbot with LLMs, LangChain, Pinecone, Flask & AWS

A **Medical Question Answering Chatbot** built using **Large Language
Models (LLMs)** and a **Retrieval-Augmented Generation (RAG)** pipeline.

The application retrieves medical knowledge from documents stored in a
vector database and generates accurate responses using an LLM.

------------------------------------------------------------------------

# 🚀 Features

-   Medical Question Answering
-   Retrieval-Augmented Generation (RAG)
-   Pinecone Vector Database
-   Groq Llama Models for fast inference
-   Flask Web Application
-   AWS CI/CD Deployment with Docker & GitHub Actions

------------------------------------------------------------------------

# 🏗️ Project Architecture

User Query\
↓\
Flask Web App\
↓\
LangChain RAG Pipeline\
↓\
Sentence Transformers Embeddings\
↓\
Pinecone Vector Database\
↓\
Groq Llama Model\
↓\
Generated Medical Answer

------------------------------------------------------------------------

## 🎥 Demo

[▶️ Watch Demo Video](https://github.com/user-attachments/assets/59d6ffdb-1bce-463e-8f3f-f9c52ab6f711)

------------------------------------------------------------------------

# 📂 Project Setup

## 1️⃣ Clone the Repository

``` bash
git clone https://github.com/Supratim0406/Medical-Chatbot-using-langchain-Pinecone-Flask-AWS.git
cd Medical-Chatbot-using-langchain-Pinecone-Flask-AWS
```

------------------------------------------------------------------------

# 🐍 Create Python Environment

``` bash
conda create -n medibot python=3.10 -y
conda activate medibot
```

------------------------------------------------------------------------

# 📦 Install Dependencies

``` bash
pip install -r requirements.txt
```

------------------------------------------------------------------------

# 🔑 Environment Variables

Create a `.env` file in the root directory.

    PINECONE_API_KEY=your_pinecone_api_key
    GROQ_API_KEY=your_groq_api_key

------------------------------------------------------------------------

# 🧠 Build Vector Index

Generate embeddings and store them in Pinecone.

``` bash
python store_index.py
```

------------------------------------------------------------------------

# ▶️ Run the Application

``` bash
python app.py
```

Open in browser:

    http://localhost:8080

------------------------------------------------------------------------

# 🧰 Tech Stack

-   Python
-   LangChain
-   Pinecone
-   Groq
-   Llama Models
-   Sentence Transformers
-   Flask
-   AWS
-   Docker
-   GitHub Actions

------------------------------------------------------------------------

# ☁️ AWS CI/CD Deployment

## 1. Login to AWS Console

https://aws.amazon.com

------------------------------------------------------------------------

## 2. Create IAM User

Required permissions:

-   AmazonEC2FullAccess
-   AmazonEC2ContainerRegistryFullAccess

------------------------------------------------------------------------

## 3. Create ECR Repository

Example:

    315865595366.dkr.ecr.us-east-1.amazonaws.com/medicalbot

------------------------------------------------------------------------

## 4. Launch EC2 Instance

Recommended:

-   Instance Type: t2.medium
-   OS: Ubuntu

------------------------------------------------------------------------

## 5. Install Docker

``` bash
sudo apt-get update -y
sudo apt-get upgrade -y

curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

sudo usermod -aG docker ubuntu
newgrp docker
```

------------------------------------------------------------------------

## 6. Configure Self‑Hosted GitHub Runner

Repository → Settings → Actions → Runners → New Self Hosted Runner

Run the provided commands on your EC2 machine.

------------------------------------------------------------------------

## 7. Configure GitHub Secrets

Add the following secrets:

    AWS_ACCESS_KEY_ID
    AWS_SECRET_ACCESS_KEY
    AWS_DEFAULT_REGION
    ECR_REPO
    PINECONE_API_KEY
    GROQ_API_KEY

------------------------------------------------------------------------

# ⭐ Future Improvements

-   Chat memory
-   LangGraph agents
-   Streaming responses
-   React frontend
-   AWS Bedrock integration

------------------------------------------------------------------------

# 🤝 Contributing

1.  Fork the repository
2.  Create a feature branch
3.  Commit your changes
4.  Submit a Pull Request

------------------------------------------------------------------------

# 📜 License

MIT License
