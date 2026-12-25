# Structured JSON Output for a Content Calendar

## Project Description
This project generates structured content calendars using a Large Language Model. The application requests JSON-formatted responses containing daily topics, content types, generated text, and hashtags. It validates the generated information and stores valid calendar entries in a JSON file.

## Objectives
- Design a JSON schema for calendar entries.
- Generate multi-day content calendars.
- Parse LLM responses.
- Validate required JSON fields.
- Implement a retry mechanism.
- Save and retrieve calendar information.

## Technologies Used
- Python
- LLM API
- JSON
- Python JSON Module
- File Handling

## Features
- Structured JSON generation.
- Multi-day content calendar creation.
- JSON response parsing.
- Required-field validation.
- Automatic retry for invalid responses.
- Persistent calendar storage.
- Readable calendar display.

## Installation
Install the required packages:

```bash
pip install python-dotenv google-genai
```

## API Configuration
Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key
```

## Execution
Run the program:

```bash
python main.py
```

Provide the topics and the number of days required for the calendar.

## Data Storage
The generated calendar is saved in:

```text
calendar.json
```

## Expected Result
The application produces a structured content calendar, validates its JSON format, and saves valid entries for future use.

## Limitations
- Requires an internet connection and API credentials.
- Generated JSON may require correction through the retry mechanism.
- Calendar quality depends on the supplied topics and model.

## Author
M. Ayshwarya
