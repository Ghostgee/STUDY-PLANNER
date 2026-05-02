AI-Powered Study Planner

An interactive educational platform built with Streamlit that helps students organize their study plans, track progress, and get instant lesson explanations using the Google Gemini AI engine.
 Getting Started
Prerequisites

Before running the application, ensure you have Python 3.9+ installed on your system.
Installation

    Clone or download this project folder to your desktop.

    Open your terminal (or Command Prompt) inside the project folder.

    Install the required libraries using the following command:

Bash

pip install streamlit google-generativeai pysqlite3

 Tech Stack & Libraries

This project leverages the following technologies:

    Streamlit: The core framework used to build the web interface.

    Google Generative AI (Gemini): Powers the AI Assistant to provide real-time lesson explanations.

    SQLite3: A lightweight database used to save, search, and manage study plans locally.

    OS & Shell Utilities: Used for environment variable management and process handling.

 Project Structure & Pages

The app is organized into a main landing page and specialized sub-pages for a streamlined user experience.
1.  Main App (Main_App.py)

The gateway to the application. It features:

    An overview of the "Study Smarter" philosophy.

    A navigation sidebar to access all modules.

    Quick links to get started immediately.

2. 📊 Progress Tracker (pages/2_📊_Progress.py)

Allows students to visualize their journey.

    Displays completed lessons vs. remaining tasks.

    Includes status indicators for different subjects.

3. 💡 AI Lesson Helper (pages/3_💡_AI_Assistant.py)

The most advanced feature of the app, utilizing Gemini 1.5/2.0 Flash.

    Input: Users type in a difficult topic.

    Output: The AI generates a simplified explanation and 3 learning tips.

    Logic: Includes automated "quota clearing" to ensure the API key runs smoothly without background interference.

4.  Sorting & Search (pages/4_Sorting.py)

The organization hub for saved data.

    Search Functionality: Connects to sqlite3 to filter saved study plans by subject name.

    Data Display: Shows results in a clean table format including lesson counts and exam dates.

Configuration:

To use the AI features, you must provide a valid Google Gemini API Key.

    Obtain a key from Google AI Studio.

    In the AI_Assistant.py file, replace MY_NEW_KEY with your actual key string.
    
    How to Run:

To launch the app, run the following command in your terminal:
Bash

streamlit run Main_App.py
