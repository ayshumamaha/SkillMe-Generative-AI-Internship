# Streamlit UI, Evaluation and Guardrails

## Project Description
This project transforms ContentForge into an interactive content calendar application using Streamlit. Users can generate, edit, regenerate, and download content calendar entries. The application also includes banned-word guardrails and an evaluation system for checking generated content.

## Objectives
- Develop a Streamlit user interface.
- Generate and edit content calendars.
- Regenerate individual calendar entries.
- Implement content guardrails.
- Download calendar data.
- Create an evaluation dataset.
- Develop a pass/fail evaluation script.

## Technologies Used
- Python
- Streamlit
- LLM API
- JSON
- Python File Handling

## Features
- Interactive content generation interface.
- Editable calendar using `st.data_editor`.
- Individual day regeneration.
- Banned-word checking.
- JSON and text download options.
- Evaluation dataset with at least eight test topics.
- Automated pass/fail evaluation.

## Installation
Install the required packages:

```bash
pip install streamlit python-dotenv google-genai
```

## API Configuration
Create a `.env` file containing:

```text
GEMINI_API_KEY=your_api_key
```

## Execution
Start the Streamlit application:

```bash
streamlit run app.py
```

Run the evaluation script separately:

```bash
python evaluate.py
```

## Project Files
- `app.py` – Streamlit application.
- `eval_prompts.json` – Evaluation test topics.
- `evaluate.py` – Evaluation and validation script.
- `.env` – API credentials.

## Expected Result
An interactive content calendar application that allows users to generate, modify, validate, and download AI-generated content.

## Limitations
- Requires a valid LLM API key.
- Content filtering depends on the predefined banned-word list.
- Evaluation checks do not guarantee factual accuracy or overall content quality.

## Author
M. Ayshwarya
