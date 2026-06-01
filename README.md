# 🎨 Branding Assistant

An AI-powered branding tool built with Streamlit and OpenAI. Enter your business idea and get brand name suggestions, catchy slogans, and an AI-generated logo — all in one place.

## ✨ Features

- **Brand Name Generator** — Get 5 creative and relevant brand name ideas for your business
- **Slogan Generator** — Pick a brand name and generate 3 catchy slogans tailored to your idea
- **AI Logo Generator** — Generate a custom logo using OpenAI's image model based on your brand and style preference

## 🛠️ Tech Stack

- [Python](https://www.python.org/)
- [Streamlit](https://streamlit.io/)
- [OpenAI API](https://platform.openai.com/) (GPT-4o Mini + gpt-image-1)
- [python-dotenv](https://pypi.org/project/python-dotenv/)

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/fildha-p/branding-assistant.git
cd branding-assistant
```

### 2. Install dependencies

```bash
pip install streamlit openai python-dotenv
```

### 3. Set up your API key

Create a `.env` file in the project folder:

```
OPENAI_API_KEY=your_openai_api_key_here
```

> ⚠️ Never share or commit your `.env` file. It is already in `.gitignore`.

### 4. Run the app

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`.

## 📁 Project Structure

```
branding-assistant/
├── app.py          # Main Streamlit app
├── .env            # Your API key (not committed)
├── .gitignore      # Ignores .env
└── README.md       # This file
```

## 🔑 Getting an OpenAI API Key

1. Go to [platform.openai.com](https://platform.openai.com/)
2. Sign up or log in
3. Navigate to **API Keys** and create a new key
4. Paste it into your `.env` file

## 📸 Usage

1. Enter a description of your business idea
2. Click **Generate Branding Names**
3. Select a name you like from the dropdown
4. Click **Generate Slogans**
5. Describe your logo style and click **Generate Logo**
