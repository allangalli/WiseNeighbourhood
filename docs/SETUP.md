# Setup Guide

## Prerequisites

- Python 3.8 or higher
- pip package manager

## Installation

1. Clone the repository:
```bash
git clone https://github.com/allangalli/WiseNeighbourhood.git
cd WiseNeighbourhood
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

3. Set up configuration:
   - Review the configuration files in the `configs/` directory
   - Update API endpoints if necessary in `main.py`

## Running the Application

Start the Streamlit application:
```bash
streamlit run main.py
```

The application will open in your default web browser at `http://localhost:8501`

## Configuration

### Config Files

The application uses several configuration files located in the `configs/` directory:

- `config.json` - Main configuration settings
- `few_shot_examples.json` - Conversation examples
- `few_shot_json_examples.json` - JSON format examples
- `acting_examples.json` - Action-based examples
- `reasoning_examples.json` - Reasoning examples

### Data Files

Crime and neighbourhood data is located in `assets/data/`:
- `Safety Risks by Neighbourhood & Offence.csv` - Crime statistics
- `Neighbourhoods - 4326.geojson` - Geographic data

## Troubleshooting

### Common Issues

1. **Module Import Errors**: Ensure all dependencies are installed via `pip install -r requirements.txt`
2. **API Connection Issues**: Verify the API endpoint in `main.py` is accessible
3. **Data File Not Found**: Ensure data files are in the correct `assets/data/` directory

## Environment Variables

Currently, the application does not require environment variables. API endpoints are configured directly in the code.
