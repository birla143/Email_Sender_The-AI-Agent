# 📧 Demo: My First Email Sending AI Agent in n8n  

This project is an **AI-powered Email Agent** built in **n8n**.  
It uses **Google Gemini + LangChain** to automatically generate and send professional emails directly from chat input.  

---

## 🚀 Features  
🤖 **AI Agent** – Understands chat input and converts it into structured email.  
📧 **Automated Gmail Sending** – Sends emails via Gmail API.  
🧠 **Memory Support** – Maintains context for multi-turn conversations.  
🔗 **LangChain + Google Gemini** – Smart text generation for subject & body.  
💬 **Chat Trigger** – Starts workflow when a chat message is received.  

---

## 📂 Workflow Overview  
The workflow includes:  

- **When Chat Message Received** – Starts on user input.  
- **AI Agent** – Central brain handling tasks.  
- **Google Gemini Chat Model** – Generates email subject & body.  
- **Simple Memory** – Stores conversation context.  
- **Send a Message in Gmail** – Sends the actual email.  

---

## 🛠️ Tech Stack  
- **n8n** – Workflow automation  
- **LangChain** – AI orchestration  
- **Google Gemini** – LLM for natural language tasks  
- **Gmail API** – Email sending  

---

## 📜 Agent Rules  
The Agent always calls the tool in this format:  

```
sendEmail(to, subject, message)
```  
