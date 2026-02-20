# Study Bot AI

An AI-powered Study Assistant built using FastAPI, Groq LLM, and MongoDB.

---

## 📌 Project Overview

Study Bot is a context-aware chatbot designed to answer academic and study-related questions. The system integrates a Large Language Model (LLM) to generate intelligent responses and uses MongoDB to store chat history. 

Unlike basic chatbots that respond independently to each query, this application maintains conversation memory by retrieving previous interactions from the database and sending them along with new user input to the LLM.

This project demonstrates real-world AI assistant architecture including backend API development, database integration, and deployment readiness.

---

## 🚀 Features

- AI-powered academic assistant  
- Context-aware conversation  
- MongoDB persistent memory  
- FastAPI REST API backend  
- LLM integration (Groq - LLaMA3)  
- Deployment ready  

---

## 🛠️ Tech Stack

- Python  
- FastAPI  
- Groq LLM (LLaMA3)  
- MongoDB Atlas  
- Uvicorn  
- LangChain
- ---

## ⚙️ How It Works

1. User sends a message to the `/chat` API endpoint.
2. The system retrieves previous chat history from MongoDB.
3. The conversation history is combined with a system prompt.
4. The data is sent to the LLM to generate a contextual response.
5. The new interaction is stored back in MongoDB for future use.

---

## ▶️ Run Locally

### 1️⃣ Install dependencies

### 2️⃣ Configure environment variables in `.env`
### 3️⃣ Start the server
### 4️⃣ Open in browser
http://127.0.0.1:8000/docs

---

## 🌐 API Endpoint

### POST `/chat`

Example request body:

```json
{
  "user_id": "raj123",
  "message": "Explain Newton's First Law"
}


---

## 📂 Project Structure
