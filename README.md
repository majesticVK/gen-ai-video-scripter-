#   <p align="center">  🎥 AI Video Generator</p>   
## <p align="center">  Transform ideas into AI-generated videos using LLMs and computer visio</p>  

<p align="center"> <img src="https://img.shields.io/badge/Python-3.10-blue"> <img src="https://img.shields.io/badge/Streamlit-App-red"> <img src="https://img.shields.io/badge/OpenCV-Video-green"> <img src="https://img.shields.io/badge/Status-Active-success"> <img src="https://img.shields.io/badge/AI-Enabled-purple"> </p>

### An end-to-end pipeline that converts text ideas into videos using:

Large Language Models (LLMs)
AI-based image generation
OpenCV video rendering

Built for experimenting with Generative AI + Visual Pipelines.

## ✨ Key Features

✔️ Storyboard Generation
Generate structured multi-scene storyboards from simple prompts

✔️ AI Image Creation
Scene-wise image generation using Stability AI API

✔️ Fallback System
Gracefully handles API failures with text-rendered images

✔️ Automated Video Rendering
Combines frames into videos using OpenCV

✔️ Interactive UI
Simple and clean interface built with Streamlit

## 🧠 Pipeline Architecture
User Input → LLM (Storyboard) → Image Generation → OpenCV → Final Video
🖥️ Project Structure


├── app.py          # Streamlit interface

├── model.py        # LLM + image generation

├── video.py        # Video pipeline (OpenCV)

├── config.py       # Prompt templates

├── requirements.txt

## ⚙️ Installation

git clone https://github.com/your-username/ai-video-generator.git
cd ai-video-generator
pip install -r requirements.txt
🔑 Environment Setup

## Create a .env file:

STABILITY_API_KEY=your_key 

GROQ_API_KEY=your_key

## ▶️ Run the App

streamlit run app.py

 

## 🎬 Example Workflow

Input

Idea: A robot learning human emotions
Style: Futuristic

Output

** AI-generated storyboard **

Scene images

Final video




## ⚠️ Limitations

Depends on external APIs

No audio support

Static frames (no animation yet)



## 🛠️ Tech Stack

LangChain – LLM orchestration

Groq (Mixtral) – fast inference

Stability AI – image generation

OpenCV – video processing

## Streamlit – UI
📈 Future Improvements
🎙️ Add voice narration
🎞️ Scene transitions & animations
🌐 Web deployment
🧠 Local model integration
