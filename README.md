# HospitalShield 🏥

**AI-Powered Hospital Operations & Resource Management Dashboard**

HospitalShield is an AI-powered hospital operations dashboard designed to help hospital staff monitor resource availability, identify potential shortages, and make more informed operational decisions.

The project combines interactive resource monitoring, large language model capabilities, and external web search to demonstrate how AI can assist with hospital operations while keeping human staff in control of final decisions.

🏆 **Achievement: 3rd Place – Hackathon**

---

## Features

- **Hospital Resource Monitoring:** Monitor hospital staffing, medical supplies, and emergency resource availability through an interactive dashboard.
- **AI-Powered Insights:** Integrates Groq-powered language model capabilities to analyze operational conditions and provide contextual recommendations.
- **External Information Retrieval:** Uses Tavily web search to retrieve relevant external information to support AI-generated insights.
- **Scenario-Based Monitoring:** Simulates hospital operational scenarios to identify potential resource shortages and evaluate resource availability.
- **Human Oversight:** Presents AI-generated recommendations as decision-support information rather than autonomous decisions.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Interactive dashboard and user interface |
| Groq API | AI-powered analysis and recommendations |
| Tavily API | External web search and information retrieval |
| Git & GitHub | Version control and collaboration |

## How It Works

HospitalShield combines resource monitoring with AI-assisted analysis to demonstrate a potential approach to hospital operations management.

1. **Monitor:** Hospital operational information, including staffing and resource availability, is presented through the dashboard.
2. **Analyze:** The application uses AI capabilities to analyze operational conditions.
3. **Retrieve:** Tavily web search retrieves relevant external information when needed.
4. **Identify:** Scenario-based monitoring helps identify potential shortages and operational concerns.
5. **Assist:** AI-generated insights provide additional context to support human decision-making.

## Getting Started

### Prerequisites

- Python 3.x
- pip
- Groq API key
- Tavily API key

### Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd HospitalShield
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Environment Variables

Create a `.env` file in the project root and configure your API keys:

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
```

**Important:** Never commit API keys or other sensitive credentials to GitHub.

### Run the Application

```bash
streamlit run app.py
```

*Note: Update the entry-point filename and setup instructions if your repository uses a different structure.*

## Project Goals

HospitalShield explores how artificial intelligence and external information retrieval can be incorporated into hospital operations workflows.

The project focuses on:
- Improving visibility into hospital resource availability.
- Identifying potential operational shortages.
- Exploring practical applications of LLMs in resource management.
- Supporting human decision-making through AI-generated insights.

## Future Improvements

Potential areas for further development include:

- Integration with more comprehensive hospital resource datasets.
- Expanded predictive analytics for resource demand.
- Improved scenario simulations and resource allocation.
- Enhanced dashboard visualizations and reporting.
- More extensive evaluation of AI-generated recommendations.

## Disclaimer

HospitalShield is a hackathon demonstration and is not intended for actual clinical use or autonomous hospital resource allocation. Its outputs should not replace professional judgment or validated hospital management systems.

---

**Built with Python, Streamlit, Groq, and Tavily.**
