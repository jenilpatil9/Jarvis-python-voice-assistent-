# 🤖 Jarvis - Python Voice Assistant

Jarvis is a simple voice assistant built with Python that responds to the wake word **"Jarvis"** and performs everyday tasks through voice commands. It can open websites, play music, read the latest news, and answer general questions using the OpenAI API.

This project helped me learn about speech recognition, text-to-speech, API integration, and Python automation.

## Features

* Wake word detection ("Jarvis")
* Voice command recognition
* AI-powered responses using the OpenAI API
* Open websites like Google, YouTube, Facebook, and LinkedIn
* Play songs from a custom music library
* Read the latest Indian news headlines using NewsAPI
* Speak responses using Google Text-to-Speech (gTTS)

## Tech Stack

* Python
* SpeechRecognition
* gTTS
* Pygame
* Requests
* OpenAI API
* NewsAPI

## Project Structure

```text
Jarvis/
├── main.py
├── musicLibrary.py
├── client.py
└── README.md
```

## Getting Started

Clone the repository:

```bash
git clone https://github.com/your-username/jarvis.git
cd jarvis
```

Install the required packages:

```bash
pip install SpeechRecognition pyttsx3 requests openai gTTS pygame pocketsphinx
```

Add your **OpenAI API key** and **NewsAPI key** in the appropriate places inside `main.py` and `client.py`.

Run the project:

```bash
python main.py
```

Once the program starts, say **"Jarvis"** and then speak your command.

### Example Commands

* Open Google
* Open YouTube
* Open LinkedIn
* Play Skyfall
* Play Wolf
* News
* What is Machine Learning?

## What's Next

I plan to keep improving this project by adding features like:

* Weather updates
* Desktop GUI
* WhatsApp and email automation
* File management
* System controls
* Better conversation memory

## Acknowledgements

This project was created while following a guided tutorial by **CodeWithHarry** on YouTube. I built it as part of my learning journey to better understand Python, APIs, and voice assistant development.

## Author

**Jenil Patil**

AI & Data Science Engineering Student
