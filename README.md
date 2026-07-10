# ✈️ AI Travel Booking System using LangGraph

An intelligent **Multi-Agent AI Travel Planner** built with **LangGraph**, **Groq LLaMA 3.3 70B**, **PostgreSQL Memory**, **Tavily Search**, **AviationStack API**, and **Streamlit**.

The system orchestrates multiple specialized AI agents to collaboratively generate a complete travel plan, including flight information, hotel recommendations, and a personalized itinerary.

---

## 🚀 Features

* 🤖 Multi-Agent Architecture using LangGraph
* ✈️ Flight Search Agent
* 🏨 Hotel Recommendation Agent
* 🗓️ AI Itinerary Generation
* 🧠 Final Response Agent
* 💾 Persistent Conversation Memory with PostgreSQL
* 🌐 Modern Streamlit Interface
* 💻 Command Line (CLI) Support
* 📄 Download Travel Plans
* 🔍 Real-time Web Search using Tavily

---

## 🏗️ Multi-Agent Workflow

```text
                 User Request
                       │
                       ▼
              ✈️ Flight Agent
                       │
                       ▼
              🏨 Hotel Agent
                       │
                       ▼
            🗓️ Itinerary Agent
                       │
                       ▼
             🧠 Final AI Agent
                       │
                       ▼
              Complete Travel Plan
```

---

## 📂 Project Structure

```text
AI-Travel-Booking-System/
│
├── main.py                 # LangGraph workflow
├── frontend.py             # Streamlit UI
├── tools/
│   ├── flight_tool.py
│   └── tavily_tool.py
│
├── travel_plans/           # Generated travel plans
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Technologies Used

| Technology        | Purpose                 |
| ----------------- | ----------------------- |
| Python            | Backend                 |
| LangGraph         | Multi-Agent Workflow    |
| LangChain         | LLM Framework           |
| Groq              | LLaMA 3.3 70B Inference |
| PostgreSQL        | Persistent Memory       |
| Psycopg           | PostgreSQL Connection   |
| Tavily API        | Web Search              |
| AviationStack API | Flight Search           |
| Streamlit         | Frontend                |

---

## 🔑 Environment Variables

Create a **.env** file inside the project root.

```env
GROQ_API_KEY=your_groq_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
TAVILY_API_KEY=your_tavily_api_key
DATABASE_URL=postgresql://username:password@localhost:5432/Langgraph_memory_demo
```

---

## 📦 Installation

Clone the repository

```bash
git clone https://github.com/your-username/AI-Travel-Booking-System.git

cd AI-Travel-Booking-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run PostgreSQL

```bash
Create a PostgreSQL database

Langgraph_memory_demo
```

Run the application

### Command Line

```bash
python main.py
```

### Streamlit

```bash
streamlit run frontend.py
```

---

## 💻 Example User Query

```text
Plan a 7-day Japan trip under ₹2 Lakhs.
```

The AI automatically

* Searches available flights
* Finds suitable hotels
* Creates a day-wise itinerary
* Generates a complete travel plan

---

## 💾 Memory Support

The application uses **LangGraph Checkpointer** with **PostgreSQL**, enabling persistent conversations.

Users can continue previous travel planning sessions using the same `thread_id`.

---

## 📸 Screenshots

### Terminal Interface

*Add your terminal screenshot here*

---

### Streamlit Dashboard

*Add your Streamlit UI screenshot here*

---

## 🚀 Future Improvements

* Flight Booking Integration
* Hotel Booking APIs
* Google Maps Integration
* Budget Optimizer
* Weather Forecasts
* Currency Conversion
* Voice Assistant
* Multi-language Support
* Authentication
* Deployment on Cloud

---

## 👨‍💻 Author

**Your Name**

Feel free to connect and share your feedback.

---

## ⭐ If you found this project useful

Please consider giving this repository a **Star ⭐**.
