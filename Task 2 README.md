# Prompt Templates for Multiple Content Types

## Project Description
This project extends the ContentForge application by introducing reusable prompt templates for generating social media captions, tweets, and blog outlines. It also provides content history management using JSON file storage.

## Objectives
- Create reusable prompt templates.
- Generate different content formats.
- Implement few-shot prompting.
- Store generated content in JSON.
- Retrieve previous generations.
- Support content regeneration.

## Technologies Used
- Python
- LLM API
- JSON
- File Handling
- python-dotenv

## Features
- Caption generation.
- Tweet generation.
- Blog outline generation.
- Reusable system prompts.
- Few-shot examples for tweets.
- Content history management.
- JSON-based persistent storage.
- Content regeneration with modified instructions.

## Installation
Install the required packages:

```bash
pip install python-dotenv google-genai
```

## API Configuration
Create a `.env` file containing your API key:

```text
GEMINI_API_KEY=your_api_key
```

Keep the API key private.

## Execution
Run the application:

```bash
python main.py
```

Select the required content type from the menu and enter a topic.

## Data Storage
Generated content is stored in:

```text
history.json
```

The application can retrieve previously generated entries when restarted.

## Expected Result
The application generates different types of content using dedicated prompt templates and maintains a persistent history of generated responses.

## Limitations
- Requires an active LLM API connection.
- Output quality depends on the prompt and selected model.
- JSON history should be protected from accidental modification.

## Author
M. Ayshwarya
