MEGSYRA Task 6 – MEG-FLOW

Integrated End-to-End AI Workflow Platform

Overview

MEG-FLOW is an AI-powered workflow platform developed using Python, Streamlit, and Google Gemini API. It integrates multiple AI modules into a sequential processing workflow.

Features

- Multiple AI module selection
- Sequential workflow execution
- AI-powered summarization
- Text analysis
- Question answering
- Structured report generation
- Workflow progress indicator
- Workflow history
- Downloadable JSON report

Technologies Used

- Python
- Streamlit
- Google Gemini API
- JSON
- Python-dotenv

How It Works

1. Enter the input content.
2. Select the required AI modules.
3. Execute the workflow.
4. Each module processes the previous module's output.
5. View the final workflow result.
6. Download the complete JSON report.

Installation

pip install streamlit google-genai python-dotenv

API Configuration

Create a ".env" file and add:

GEMINI_API_KEY=your_api_key_here

Never upload your actual API key or ".env" file to GitHub.

Run the Application

streamlit run task6_ai_workflow.py

Project Status

Successfully developed and tested.

Author

Kavin

Internship

Megsyra Solutions – AI Internship
