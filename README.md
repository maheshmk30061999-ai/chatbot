# Conversational AI Chatbot

## Overview
A Streamlit template-based conversational AI demo using the OpenAI Python SDK and Chat Completions API.

## Implementation evidence

[View original Streamlit implementation](streamlit_app.py). The application uses password-masked key input, a message list in session state and streamed Chat Completions. It is a template-based learning demo, not an original RAG or agentic system.

## Manual verification checklist

- No key entered: app prompts for a key.
- Valid API key and available model: message is sent and streamed response displayed.
- Second prompt: prior messages are included in history during the current session.
- Invalid key, API limit or unavailable model: add explicit exception handling before a production release.

This checklist describes expected behavior, not completed live API testing.

## Features
- Password-masked API key input.
- Interactive chat interface.
- Conversation history retained in Streamlit session state.
- Streaming model responses.

## Architecture
User message → Streamlit chat interface → session message history → OpenAI Chat Completions API → streamed response → updated session history.

## Technology Stack
Python, Streamlit and OpenAI Python SDK.

## Run Locally
```bash
git clone https://github.com/maheshmk30061999-ai/chatbot.git
cd chatbot
pip install -r requirements.txt
streamlit run streamlit_app.py
```
Enter your own OpenAI API key in the application. API usage may incur charges. Never commit API keys or credentials.

## Limitations
The current code requests `gpt-3.5-turbo`; model availability depends on the API account and may require a code update. No IBM watsonx integration, RAG or persistent database is present in the inspected application. Runtime API access has not been tested.

## Future Improvements
Add configurable model selection, secure deployment configuration, error handling and conversation reset.

## Attribution
Based on the [Streamlit chatbot template](https://chatbot-template.streamlit.app/) and [Streamlit conversational apps tutorial](https://docs.streamlit.io/develop/tutorials/llms/build-conversational-apps).
