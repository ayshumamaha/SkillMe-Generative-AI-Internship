# Your First LLM API Call

## Project Description
This project demonstrates the integration of a Large Language Model (LLM) API with Python to generate social media captions. Users can enter a topic, and the application generates multiple caption suggestions based on the input.

## Objectives
- Understand LLM API integration.
- Generate captions using Python.
- Create a reusable `generate_caption(topic)` function.
- Handle API errors.
- Store API credentials securely.

## Technologies Used
- Python
- Google Gemini API or Groq
- LLM Python SDK
- python-dotenv

## Features
- Accepts topics from users.
- Generates multiple caption suggestions.
- Uses an external LLM API.
- Handles invalid API keys and network errors.
- Provides an interactive command-line interface.

## Installation
Install the required packages:

```bash
pip install python-dotenv google-genai
```

Install the SDK corresponding to the selected provider if using Groq instead.

## API Configuration
Create a `.env` file in the project directory:

```text
GEMINI_API_KEY=your_api_key
```

Do not upload the `.env` file to GitHub.

## Execution
Run the program:

```bash
python main.py
```

Enter a topic to generate captions. Enter `quit` to exit.

## Expected Result
The application generates multiple social media caption suggestions based on the supplied topic.

## Limitations
- Requires an internet connection.
- Requires a valid API key.
- Generated content depends on the selected LLM provider.

## Author
M. Ayshwarya
