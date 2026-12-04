# Conversational AI Chatbot

## Overview
A Streamlit template-based conversational AI demo using the OpenAI Python SDK and Chat Completions API.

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
