<p align="center"><img src="docs/site/logo.svg" width="90" alt="Spring AI · Retrieval-Augmented Chat project mark"></p>

<p align="center">🌐 <strong><a href="https://brianlukonsolo.github.io/Spring-AI-Ollama-Chat-RAG-API/">Open the live project page →</a></strong></p>

<p align="center"><img src="docs/site/preview.gif" width="800" alt="Recorded browser companion preview for Spring AI · Retrieval-Augmented Chat; no backend execution is implied"></p>

# Spring AI - Ollama Chat with Retrieval Augmented Generation (RAG)
The bare minimum setup required to chat with your locally running Ollama AI models using Retrieval-Augmented Generation (RAG). Any file you provide containing private or domain-specific knowledge is stored in the ChromaDB vector store, and the Large Language Model leverages that context to generate responses. This is particularly useful when you need to ask about the details of a contract or request a summary of a report. At present, the project supports .txt files, but it can be easily extended to handle other formats such as PDF, CSV, Excel, and Word documents.

## Architecture

<p align="center">
  <a href="documents/architecture.png">
    <img src="documents/architecture.png" alt="Architecture" width="600">
  </a>
</p>

## Pre-requisites:

- Java 21
- Docker
- Ollama

## Install ollama

Download and install Ollama
-  here: https://ollama.com/. 

This will allow you to run AI models locally on your computer. See documentation here:
- https://docs.ollama.com/

Pull a model by running the following command in your CMD prompt:
- ```ollama pull mistral```

Make sure you also have mistral as it is the default used by Spring AI
- ```ollama pull mistral:latest```

_Note: This project uses mistral by default but you can change to a model of your choice by updating application.properties. Ensure that you have pulled the model of your choice before attempting to run this Java project.  You can also (optionally) pull and run models from Huggingface on Ollama: https://huggingface.co/docs/hub/en/ollama_

## Start infrastructure
```mvn package install```
or
```docker compose up --build```

## Destroy infrastructure
```mvn clean```
or
```docker compose down```

## Cleanup Docker (optional)
```docker system prune -f```
then
```docker network prune -f```
and finally
```docker volume prune -f```

## Developer details
- Brian Lukonsolo

## 🌐 GitHub Pages

The [live project page](https://brianlukonsolo.github.io/Spring-AI-Ollama-Chat-RAG-API/) publishes from **`main` → `/docs`**. Its browser companion is static; use the original application instructions for backend, model, database or compiler execution. Edit `docs/index.html` and `docs/site/` to update the site. The project logo and GIF above preview the browser page.
