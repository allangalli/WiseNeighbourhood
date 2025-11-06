# Architecture Documentation

## System Overview

SixSafety is a two-part system designed to provide personalized safety recommendations for Toronto neighbourhoods:

1. **Part 1 (This Repository)**: Interactive survey intake system using Streamlit
2. **Part 2**: LLM-based safety plan generation (separate repository)

## Architecture Diagram

```
[User Input]
    ↓
[Streamlit UI]
    ↓
[LLM Agent Framework]
    ├── Conversational Agent (Question Generation)
    └── UI Agent (Dynamic Form Creation)
    ↓
[Survey Response Processing]
    ↓
[API Request] → [External Safety Plan Service]
    ↓
[Safety Plan Display]
```

## Components

### 1. Main Application (`main.py`)

The entry point for the Streamlit application that:
- Manages the UI layout and styling
- Handles user interactions and session state
- Coordinates between components
- Communicates with external API for safety plan generation

### 2. LLM Utilities (`src/llm_utils/`)

#### `agents.py`
- **ConversationalAgent**: Generates contextual follow-up questions
- **UIAgent**: Creates dynamic UI components based on conversation context

#### `conversation.py`
- Manages the conversation flow between agents
- Coordinates message passing and response generation

#### `prompt_assembly.py`
- Assembles prompts from user inputs and conversation history
- Formats data for LLM consumption

#### `pydantic_models.py`
- Defines data validation models using Pydantic
- Ensures type safety for LLM outputs

#### `config_loader.py`
- Loads configuration and few-shot examples
- Manages application settings

#### `stream_handler.py`
- Handles real-time streaming of LLM responses
- Provides visual feedback during generation

#### `maps.py`
- Handles neighbourhood selection and mapping
- Processes geographic data

### 3. Streamlit Utilities (`src/streamlit_utils/`)

#### `initialization.py`
- Initializes session state
- Sets up agent configurations

#### `ui_creator.py`
- Dynamically generates UI components
- Renders forms, buttons, and interactive elements

### 4. Configuration (`configs/`)

Contains JSON configuration files for:
- System prompts and instructions
- Few-shot learning examples
- Agent behavior configurations

### 5. Data Assets (`assets/data/`)

- Crime statistics by neighbourhood
- Geographic boundary data
- Neighbourhood profiles

## Data Flow

1. **User Selection**: User selects their neighbourhood from dropdown
2. **Risk Analysis**: System loads relevant crime statistics for the neighbourhood
3. **Conversational Survey**: LLM agents generate contextual questions to understand user concerns
4. **Dynamic Forms**: UI agent creates appropriate input components (checkboxes, text fields, etc.)
5. **Response Collection**: User responses are collected and structured
6. **API Submission**: Structured data is sent to external safety plan generation service
7. **Plan Display**: Generated safety plan is retrieved and displayed to user

## External Dependencies

### LLM Services
- Supports multiple LLM providers (OpenAI, Google Generative AI)
- Configured through LangChain framework

### Safety Plan API
- Endpoint: `https://api.ai-fundamentals.live/api2/plan`
- Handles safety plan generation based on survey inputs
- Returns personalized recommendations

## Session Management

The application uses Streamlit's session state to maintain:
- Conversation history
- User inputs and selections
- Agent instances
- Generated plan data
- UI state (submitted, plan displayed, etc.)

## Error Handling

- Retry logic for API requests
- Validation errors handled with user-friendly messages
- Graceful degradation for LLM failures
- Progress indicators for long-running operations
