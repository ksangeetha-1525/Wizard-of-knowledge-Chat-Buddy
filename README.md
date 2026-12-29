# Wizard-of-knowledge-Chat-Buddy
Apti Genie is a Streamlit web app powered by Google's Gemini 2.5-flash model designed to teach aptitude topics, generate 5-question markdown quizzes, and check answers. The notebook installs required packages, configures custom CSS styles, hosts the app locally on port 8501, and exposes it to a public URL using an Ngrok tunnel.
# 🧞 Apti Genie

**Apti Genie** is an AI-powered interactive web application built with **Streamlit** and powered by Google's **Gemini 2.5-flash** model. Developed as part of the **Infosys Springboard Pragati: Path to Future** program, it acts as a personal aptitude tutor—simplifying concepts, generating quizzes, and checking answers in real time.

---

## ✨ Features

* **Concept Teaching:** Breaks down quantitative, logical, and verbal aptitude topics into clear, easy-to-understand explanations using Gemini 2.5-flash.
* **Dynamic Quiz Generation:** Generates custom **5-question quizzes** formatted cleanly in Markdown based on your chosen topic.
* **Instant Answer Checking:** Evaluates your submitted answers and provides immediate feedback to help you learn from mistakes.
* **Custom UI Styling:** Uses custom CSS injected into Streamlit for a clean, modern, and engaging interface.

---

## 🛠️ Tech Stack

* **Frontend / Web App:** Streamlit
* **AI Model:** Google Gemini 2.5-flash
* **Environment:** Google Colab
* **Deployment / Tunneling:** Ngrok (`pyngrok`)

---

## ⚙️ How It Works

The Google Colab notebook automates the entire setup and deployment workflow:

1. **Package Installation:** Installs all required dependencies (Streamlit, Google Generative AI SDK, Pyngrok).
2. **UI & API Configuration:** Applies custom CSS styles and connects the app to the **Gemini 2.5-flash** model.
3. **Local Hosting:** Launches the Streamlit web server locally on **port `8501`**.
4. **Public Access:** Creates an **Ngrok tunnel** pointing to port `8501` to generate a live, shareable public URL directly from Colab.

---
<img width="862" height="379" alt="Screenshot 2026-07-02 175712" src="https://github.com/user-attachments/assets/e42ebfb2-9d3c-4ccf-ada8-66bee9bcb0fa" />
<img width="935" height="418" alt="Screenshot 2026-07-12 203539" src="https://github.com/user-attachments/assets/c35ef725-ac10-4d33-81a3-a89e2cd9cdb1" />



## 🚀 How to Run

1. Open the `.ipynb` notebook in **Google Colab**.
2. Add your **Gemini API key** (and **Ngrok authtoken** if required) in Colab Secrets or the designated configuration cell.
3. Run the cells sequentially to install packages and start the Streamlit server.
4. Click the generated **Ngrok public URL** in the output to open Apti Genie in your browser.

---

## 🎓 Program Context

This project was created during the **Infosys Springboard Pragati: Path to Future** program, demonstrating hands-on skills in Generative AI integration, prompt engineering, rapid web prototyping with Streamlit, and notebook-based deployment with Ngrok.
<img width="935" height="418" alt="Screenshot 2026-07-12 203539" src="https://github.com/user-attachments/assets/8be6c7e7-4ab7-41de-b889-628b3d73974c" />
<img width="862" height="379" alt="Screenshot 2026-07-02 175712" src="https://github.com/user-attachments/assets/5b0611a0-2a28-49df-93be-c7aa3167a2d7" />
