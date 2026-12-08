## Live demo
https://YOUR-PRODUCTION-URL.vercel.app
Demo login: password `sales@123` (retail pricing view)


# SalesCompass AI

An AI product-catalogue assistant for sales teams. Reps ask about specs, pricing, stock and comparisons and get instant answers, with follow-up questions remembered within a session.

## Features
- Chat assistant over a 60+ SKU catalogue across 8 categories
- Role-based pricing: the distribution login sees distributor and retail prices, the sales login sees retail only
- Conversation memory for follow-up questions
- Flask REST API with a vanilla JS frontend

## Tech stack
Python, Flask, Groq API (Llama 3.3), HTML/CSS/JS, deployed on Vercel

## How it works
The product catalogue (`data/products.json`) is loaded into the LLM's system prompt, and the last 10 messages are sent with each request for context. For a catalogue of 20,000+ SKUs, the next step would be a vector database with retrieval (RAG).

## Run locally
    git clone <this repo>
    cd salescompass-ai
    python3 -m venv venv && source venv/bin/activate
    pip install -r requirements.txt
    # create .env with GROQ_API_KEY, SECRET_KEY, SALES_PASSWORD, DISTRIBUTION_PASSWORD
    python app.py

## Note
Built as a portfolio project after scoping the requirements with a real client. The product data is sample data.
