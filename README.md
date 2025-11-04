# Multi-Agent-Resume-Engine: Agentic AI for Resume Optimization & Interview Preparation

This repository contains a multi-agent system built with `crewAI` that automates resume tailoring and generates targeted interview prep materials to help job seekers land more interviews.


## ✨ Features
-   **Automated Resume Tailoring**: Analyzes job descriptions and rewrites your resume (`fake_resume.md`) to match key requirements.
-   **AI-Powered Crew**: Uses a team of AI agents for job research, candidate profiling, and strategy.
-   **Interview Prep**: Automatically generates a list of targeted questions and talking points for your interview.

## 🚀 How to Use
The easiest way to run this project is with Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tusaryan/Multi-Agent-Resume-Engine/blob/main/job_application_crew.ipynb)

### Setup Instructions
1. **Clone the Repository**:
    ```bash
    git clone https://github.com/tusaryan/Multi-Agent-Resume-Engine.git
    cd Multi-Agent-Resume-Engine
    ```

2. **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

3. **Add API Keys**:  
    This notebook requires API keys to connect to AI services. The code is designed to read them from a `utils.py` file you will create.  

    **Steps to add API keys:**  
    - **Get your secret keys**: Ensure that you've Sign up to these platforms to get an API Key.
        - **OpenAI API Key**: Get it from [platform.openai.com/api-keys](https://platform.openai.com/api-keys).
        - **Serper API Key**: Get it from [serper.dev/api-key](https://serper.dev/api-key).  
    - **Create a new file** in the project folder and name it exactly `utils.py`.  
    - **Copy and paste the following code** into your `utils.py` file:  

    ```python
    import os

    def get_openai_api_key():
        """
        Retrieves the OpenAI API key.
        Replace the placeholder with your actual key.
        """
        api_key = "YOUR_OPENAI_API_KEY_HERE"
        return api_key

    def get_serper_api_key():
        """
        Retrieves the Serper API key.
        Replace the placeholder with your actual key.
        """
        api_key = "YOUR_SERPER_API_KEY_HERE"
        return api_key

    # Set environment variables for the notebook
    os.environ["OPENAI_API_KEY"] = get_openai_api_key()
    os.environ["SERPER_API_KEY"] = get_serper_api_key()
    ```

    - Finally, replace the placeholder text (`"YOUR_..._KEY_HERE"`) with your actual keys and save the file.

4. **Run the Notebook**:  
    Launch `job_application_crew.ipynb` and run the cells!
