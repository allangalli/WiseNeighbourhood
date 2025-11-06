# API Documentation

## External API Integration

### Safety Plan Generation API

The application integrates with an external Node.js service for generating personalized safety plans.

#### Base URL
```
https://api.ai-fundamentals.live/api2/
```

### Endpoints

#### 1. Create Plan Request

**Endpoint**: `/plan`
**Method**: `POST`
**Content-Type**: `application/json`

**Request Body**:
```json
{
  "inputData": "{\"Neighbourhood\": \"...\", \"Crime Type\": [...], \"user-context\": [...]}",
  "id": "unique-user-id"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Plan generation started"
}
```

**Example Usage**:
```python
import requests

url = 'https://api.ai-fundamentals.live/api2/plan'
payload = {
    'inputData': json.dumps(survey_data),
    'id': user_id
}
headers = {'Content-Type': 'application/json'}

response = requests.post(url, json=payload, headers=headers)
```

#### 2. Retrieve Generated Plan

**Endpoint**: `/getPlan`
**Method**: `POST`
**Content-Type**: `application/json`

**Request Body**:
```json
{
  "id": "unique-user-id"
}
```

**Response**:
```json
{
  "success": true,
  "plan": "Generated safety plan text..."
}
```

**Example Usage**:
```python
import requests

url = 'https://api.ai-fundamentals.live/api2/getPlan'
payload = {'id': user_id}
headers = {'Content-Type': 'application/json'}

response = requests.post(url, json=payload, headers=headers)
plan_data = response.json()
```

## Internal Functions

### Survey Data Processing

#### `get_survey_respond(info)`

Processes the conversation history and extracts structured survey data.

**Parameters**:
- `info` (list): List of conversation messages (HumanMessage, AIMessage)

**Returns**:
```python
{
    "Neighbourhood": str,
    "Crime Type": list[str],
    "user-context": list[str]
}
```

**Example**:
```python
response = {
    "Neighbourhood": "Downtown Toronto",
    "Crime Type": [
        "Assault: High",
        "Theft: Medium"
    ],
    "user-context": [
        "Q: What time of day are you most concerned?",
        "A: Evening hours"
    ]
}
```

### Neighbourhood Data

#### `neighbourhoods()`

Returns a pandas Series of all available neighbourhoods.

**Returns**: `pd.Series` - List of neighbourhood names

#### `get_offence_risk(region)`

Retrieves crime statistics for a specific neighbourhood.

**Parameters**:
- `region` (str): Neighbourhood name

**Returns**: `str` - Formatted string with neighbourhood and crime risks

**Example Output**:
```
"Neighbourhood: West Humber-Clairville - Assault: 3, Break and Enter: 2, Theft Over: 1"
```

## Error Handling

All API calls include error handling for:
- Network timeouts
- HTTP errors (4xx, 5xx)
- Invalid response formats
- Connection failures

**Example**:
```python
try:
    response = requests.post(url, json=payload, headers=headers)
    response.raise_for_status()
    return response.json()
except requests.exceptions.RequestException as e:
    st.error(f"Error: {e}")
    return None
```

## Rate Limiting

No explicit rate limiting is currently implemented. Plan generation typically takes 1.5-2 minutes per request.

## Authentication

Currently, no authentication is required for API endpoints. Sessions are identified by UUID.
