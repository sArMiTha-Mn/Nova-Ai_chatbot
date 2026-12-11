# NOVA AI Chatbot

NOVA is a personal AI chatbot developed using Python and Google's Gemini API. It is designed to provide intelligent responses, maintain conversation context, and support memory management for a more personalized chatting experience.

## Features

- AI-powered conversations using Google Gemini API.
- Dynamic Gemini model discovery and testing.
- Primary and fallback model selection.
- Context-aware conversations.
- Conversation history management.
- Memory management system.
- Save important information.
- Personal memory with user approval.
- View and delete saved memories.
- Interactive command-line chat interface.

## Technologies Used

- Python
- Google Gemini API
- Google GenAI SDK
- Google Colab
- JSON

## API Configuration

NOVA uses the Google Gemini API.

The API key is securely accessed through Google Colab Secrets.

1. Open Google Colab.
2. Navigate to Secrets.
3. Add a secret named `GEMINI_API_KEY`.
4. Store your Gemini API key as its value.
5. Enable notebook access to the secret.

The API key is not hardcoded into the source code.

## How to Run

1. Open the notebook in Google Colab.
2. Configure your Gemini API key in Colab Secrets.
3. Run the notebook cells in order.
4. Wait for the Gemini model connection.
5. Start chatting with NOVA.

## Memory Management

NOVA provides three memory settings:

1. No permanent memory.
2. Remember important information.
3. Remember important and approved personal information.

Users can save, view, and delete stored information.

## Available Chat Commands

| Command | Description |
|---|---|
| `exit` | Exit the chatbot |
| `remember` | Save information |
| `memory` | View saved information |
| `forget` | Delete permanent memory |
| `clear history` | Clear conversation history |
| `model` | Show active model |
| `models` | Show available models |
| `help` | Display available commands |

## Project Purpose

The purpose of NOVA is to explore AI-powered conversational systems, API integration, context management, and basic memory functionality using Python.

## Future Improvements

- Develop a graphical user interface.
- Improve long-term memory management.
- Add voice interaction.
- Improve conversation handling.
- Add additional AI capabilities.

## Security

API credentials should never be hardcoded or uploaded to public repositories.

Google Colab Secrets is used to manage API credentials securely.

## Author

Developed as a personal AI chatbot project using Python and Google Gemini API.
