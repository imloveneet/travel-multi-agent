# ✈️ AI Travel Booking System

An AI-powered multi-agent travel planning application built using **LangGraph**, **LangChain**, **Groq**, **PostgreSQL**, and **Streamlit**.

The system coordinates multiple specialized AI agents to search flights, discover hotels, generate personalized itineraries, and provide a complete travel plan through an interactive web interface.

---

## 🌟 Features

* 🤖 Multi-Agent Workflow powered by LangGraph
* ✈️ Flight Search Agent
* 🏨 Hotel Discovery Agent
* 🗺️ AI Travel Itinerary Generation
* 💬 Natural Language Travel Planning
* 🧠 Groq LLM Integration
* 🔍 Tavily Search Integration
* 🗄️ PostgreSQL State Persistence
* 🎨 Streamlit Frontend

---

## 🏗️ Architecture

```text
User Query
    │
    ▼
Flight Agent
    │
    ▼
Hotel Agent
    │
    ▼
Itinerary Agent
    │
    ▼
Final Response Agent
    │
    ▼
User
```

### Agent Responsibilities

| Agent           | Responsibility                          |
| --------------- | --------------------------------------- |
| Flight Agent    | Searches flight information             |
| Hotel Agent     | Finds hotel recommendations             |
| Itinerary Agent | Creates a personalized travel itinerary |
| Final Agent     | Generates the final travel plan         |

---

## 🛠️ Tech Stack

### Backend

* Python
* LangGraph
* LangChain
* Groq
* PostgreSQL
* Psycopg

### Frontend

* Streamlit

### APIs & Tools

* Tavily Search API
* Flight Search Tools

---

## 📁 Project Structure

```text
Travel-Multi-Agent/
│
├── frontend.py
├── main.py
├── README.md
├── .env
│
├── tools/
│   ├── flight_tools.py
│   └── tavily_tools.py
│
└── screenshots/
```

---

## ⚙️ Environment Variables

Create a `.env` file in the project root directory.

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
DATABASE_URL=postgresql://postgres:password@localhost:5432/travel_db
```

---

## 🗄️ PostgreSQL Setup

Create a PostgreSQL database:

```sql
CREATE DATABASE travel_db;
```

Example connection string:

```env
DATABASE_URL=postgresql://postgres:password@localhost:5432/travel_db
```

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Travel-Multi-Agent.git
cd Travel-Multi-Agent
```

### Install Dependencies

Using uv:

```bash
uv sync
```

Or:

```bash
uv pip install -r requirements.txt
```

---

## ▶️ Running the Application

Start the Streamlit frontend:

```bash
uv run streamlit run frontend.py
```

or

```bash
streamlit run frontend.py
```

The application will be available at:

```text
http://localhost:8501
```

---

## 🧪 Example Queries

```text
Plan a 5-day trip to Dubai from Delhi.
```

```text
Find flights and hotels for a Bali vacation next month.
```

```text
Create a budget-friendly itinerary for Singapore.
```

```text
Suggest the best hotels and flights for a trip to Thailand.
```

---

## 📸 Screenshots

Add screenshots of your application here.

### Home Screen

![Home](screenshots/home.png)

### Travel Results

### Generated Itinerary
![Results](screenshots/results.png)

---

## 🔄 Workflow Persistence

The application uses PostgreSQL checkpointing through LangGraph to:

* Persist workflow state
* Resume interrupted executions
* Enable durable agent execution
* Improve scalability

---

## 🎯 Future Improvements

* Real-time flight booking APIs
* Real-time hotel booking APIs
* Travel budget estimation
* Cost optimization
* Weather integration
* Visa requirement assistance
* Multi-city travel planning
* Booking links generation
* Travel document checklist

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository

2. Create a new branch

```bash
git checkout -b feature/my-feature
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push your branch

```bash
git push origin feature/my-feature
```

5. Open a Pull Request

---

## 📄 License

This project is intended for educational and learning purposes.

---

## 👨‍💻 Author

Built with ❤️ using:

* LangGraph
* LangChain
* Groq
* PostgreSQL
* Streamlit
