# SixSafety - Toronto Neighbourhood Safety Advisor

![SixSafety Logo](assets/logos/Logo_White_Circular.png)

A conversational AI-powered survey system that provides personalized safety recommendations for Toronto neighbourhoods using LLM agents and interactive Streamlit interface.

---

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [Technologies](#technologies)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Overview

**SixSafety** is Part 1 of a two-part system designed to enhance public safety awareness in Toronto neighbourhoods. This repository contains the interactive survey intake system that:

1. Collects user neighbourhood information
2. Uses AI agents to ask contextual questions about safety concerns
3. Generates dynamic forms based on conversation flow
4. Submits structured survey data to a safety plan generation service

**Part 2** (Safety Plan Generation) can be found at: [MMAI5040_TP_Model](https://github.com/TangoMango223/MMAI5040_TP_Model)

---

## ✨ Features

- **🤖 Intelligent Conversational AI**: LLM-powered agents generate contextual follow-up questions
- **🗺️ Neighbourhood-Specific Data**: Loads crime statistics for 158 Toronto neighbourhoods
- **📊 Dynamic UI Generation**: Automatically creates appropriate input forms based on context
- **🔄 Real-time Streaming**: See AI responses generate in real-time
- **📝 Structured Data Collection**: Validates and formats survey responses
- **🔗 API Integration**: Seamlessly connects to safety plan generation service
- **💾 Session Management**: Maintains conversation state and user inputs

---

## 📸 Screenshots

### Home Screen
*[Screenshot Placeholder: Main landing page with neighbourhood selector]*

![Home Screen Placeholder](docs/screenshots/home-screen.png)

### Conversational Survey
*[Screenshot Placeholder: AI asking contextual questions with dynamic form elements]*

![Survey Interaction Placeholder](docs/screenshots/survey-interaction.png)

### Neighbourhood Selection
*[Screenshot Placeholder: Dropdown showing Toronto neighbourhoods]*

![Neighbourhood Selection Placeholder](docs/screenshots/neighbourhood-selection.png)

### Safety Plan Generation
*[Screenshot Placeholder: Progress bar showing plan generation]*

![Plan Generation Placeholder](docs/screenshots/plan-generation.png)

### Final Safety Plan
*[Screenshot Placeholder: Displayed personalized safety recommendations]*

![Safety Plan Display Placeholder](docs/screenshots/safety-plan.png)

---

## 🏗️ Architecture

```
┌─────────────┐
│   User      │
└──────┬──────┘
       │
       ▼
┌─────────────────────────┐
│   Streamlit UI          │
│  - Neighbourhood Select │
│  - Chat Interface       │
│  - Dynamic Forms        │
└──────────┬──────────────┘
           │
           ▼
┌──────────────────────────┐
│   LLM Agent Framework    │
│  ┌────────────────────┐  │
│  │ Conversational     │  │
│  │ Agent              │  │
│  └────────────────────┘  │
│  ┌────────────────────┐  │
│  │ UI Agent           │  │
│  └────────────────────┘  │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ Survey Processing        │
│  - Data Validation       │
│  - Format Structuring    │
└──────────┬───────────────┘
           │
           ▼
┌──────────────────────────┐
│ External Safety Plan API │
│  - Plan Generation       │
│  - Recommendations       │
└──────────────────────────┘
```

See [Architecture Documentation](docs/ARCHITECTURE.md) for detailed component descriptions.

---

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager
- API keys for OpenAI or Google Generative AI

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/allangalli/WiseNeighbourhood.git
   cd WiseNeighbourhood
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure API Keys**

   Create a `.streamlit/secrets.toml` file:
   ```toml
   openai_api_key = "your-openai-key"
   google_api_key = "your-google-key"
   ```

4. **Verify data files**

   Ensure the following files exist in `assets/data/`:
   - `Safety Risks by Neighbourhood & Offence.csv`
   - `Neighbourhoods - 4326.geojson`

---

## 💻 Usage

### Running the Application

Start the Streamlit server:

```bash
streamlit run main.py
```

The application will open in your browser at `http://localhost:8501`

### User Workflow

1. **Select Neighbourhood**: Choose your Toronto neighbourhood from the dropdown
2. **Answer Questions**: Respond to AI-generated contextual questions
3. **Submit Survey**: Complete the conversation (typically 2-3 questions)
4. **Receive Safety Plan**: Wait ~2 minutes for personalized recommendations
5. **Restart**: Begin a new session for different scenarios

### Finding Your Neighbourhood

Not sure which neighbourhood you're in? Use Toronto's official tool:
[Find Your Neighbourhood](https://www.toronto.ca/city-government/data-research-maps/neighbourhoods-communities/neighbourhood-profiles/find-your-neighbourhood/)

---

## 📁 Project Structure

```
WiseNeighbourhood/
├── main.py                      # Streamlit application entry point
├── requirements.txt             # Python dependencies
├── README.md                    # This file
├── .gitignore                   # Git ignore patterns
│
├── src/                         # Source code modules
│   ├── llm_utils/               # LLM agent utilities
│   │   ├── agents.py            # Conversational and UI agents
│   │   ├── conversation.py      # Conversation management
│   │   ├── prompt_assembly.py   # Prompt construction
│   │   ├── pydantic_models.py   # Data validation models
│   │   ├── config_loader.py     # Configuration loading
│   │   ├── stream_handler.py    # Real-time streaming
│   │   └── maps.py              # Neighbourhood mapping
│   │
│   └── streamlit_utils/         # Streamlit UI utilities
│       ├── initialization.py    # Session initialization
│       └── ui_creator.py        # Dynamic UI generation
│
├── configs/                     # Configuration files
│   ├── config.json              # Main configuration
│   ├── few_shot_examples.json   # Conversation examples
│   ├── few_shot_json_examples.json
│   ├── acting_examples.json
│   └── reasoning_examples.json
│
├── assets/                      # Static assets
│   ├── data/                    # Data files
│   │   ├── Safety Risks by Neighbourhood & Offence.csv
│   │   ├── Neighbourhoods - 4326.geojson
│   │   └── neighbourhood-profiles-2021-158-model.xlsx
│   ├── logos/                   # Logo images
│   │   ├── Logo_White_Circular.png
│   │   └── TPS_Logo.png
│   └── presentations/           # Project presentations
│
└── docs/                        # Documentation
    ├── SETUP.md                 # Detailed setup guide
    ├── ARCHITECTURE.md          # System architecture
    └── API.md                   # API documentation
```

---

## 📚 Documentation

Detailed documentation is available in the `docs/` directory:

- **[Setup Guide](docs/SETUP.md)** - Installation, configuration, and troubleshooting
- **[Architecture](docs/ARCHITECTURE.md)** - System design and component details
- **[API Documentation](docs/API.md)** - External API integration and internal functions

---

## 🛠️ Technologies

### Core Framework
- **[Streamlit](https://streamlit.io/)** - Interactive web application framework
- **[LangChain](https://python.langchain.com/)** - LLM application framework

### AI/ML
- **[OpenAI GPT-4](https://openai.com/)** - Large language models
- **[Google Gemini](https://ai.google.dev/)** - Alternative LLM provider
- **[Pydantic](https://pydantic-docs.helpmanual.io/)** - Data validation

### Data Processing
- **[Pandas](https://pandas.pydata.org/)** - Data manipulation
- **[GeoPandas](https://geopandas.org/)** - Geographic data processing
- **[Matplotlib](https://matplotlib.org/)** & **[Seaborn](https://seaborn.pydata.org/)** - Data visualization

### External Services
- Custom Safety Plan Generation API

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project was developed as part of the Toronto Police MCI Project.

---

## 👥 Authors

- **Allan Galli** - [GitHub](https://github.com/allangalli)

---

## 🙏 Acknowledgments

- Toronto Police Service for crime data
- City of Toronto for neighbourhood boundary data
- MMAI 5040 course team

---

## 📞 Support

For issues, questions, or feedback:
- Open an issue on GitHub
- Contact the development team

---

**Part 2 (Safety Plan Generation)**: [https://github.com/TangoMango223/MMAI5040_TP_Model](https://github.com/TangoMango223/MMAI5040_TP_Model)
