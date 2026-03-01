# n8n Atmospheric Photo Brief Generator

A sophisticated AI agent workflow that creates hyper-detailed, photorealistic art direction briefs for product photography and image editing.

## 🚀 Overview
Instead of simple prompts, this workflow acts as a Creative Director. It takes an original product photo and generates a 3,500+ word "Atmospheric" brief to guide image models or professional editors in placing the product into a high-end, brand-aligned scene.

## ✨ Features
- **Deep Reasoning**: Uses an n8n "Think" node to clarify logic and composition at least 5 times before final generation.
- **Web Research**: Integrates **Tavily** to perform 10+ searches for real-world lighting, materials, and environmental references.
- **Brand Consistency**: Queries a **Pinecone** vector database (specifically for Welhof) to ensure all props and colors match brand guidelines.
- **Preservation Logic**: Strictly instructs the AI to keep the original product untouched while building a 4K environment around it.
- **Cloud Integration**: Automatically uploads original photos to Google Drive for processing.

## 🛠️ Requirements
- **n8n** (v1.0+)
- **OpenRouter/OpenAI API Key**
- **Tavily API Key** (for web search)
- **Pinecone API Key** (for brand guidelines)
- **Google Drive Credentials**

## 📝 Setup
1. Import `Atmospheric Photos.json` into n8n.
2. Update the **Pinecone** node with your specific index and environment.
3. Ensure the **Tavily** tool node has your API key.
4. Run the workflow using the provided n8n Form Trigger.
