# Agentic-AI SmolAgents ML Code Generator

This project demonstrates an **Agentic AI system** that autonomously generates and executes **Machine Learning code** using Google's **Gemini 1.5 Flash model** through the **SmolAgents** framework.  
It combines **automated ML code synthesis**, **evaluation**, and **interactive execution** through a **Gradio UI interface**.

---

## Overview

The **SmolAgents MLCode** project enables users to:
- Generate complete **machine learning pipelines** automatically.
- Use **Gemini 1.5 Flash** for reasoning and ML code generation.
- Integrate **DuckDuckGo search** for real-time ML references.
- Automatically perform **data loading, model training, feature selection, and evaluation**.
- Visualize results interactively with a simple Gradio interface.

---

## Agentic AI Architecture

| Component | Description |
|------------|-------------|
| **LiteLLMModel** | Connects Gemini 1.5 Flash model to SmolAgents. |
| **CodeAgent** | Core agent executing structured ML tasks and generating code. |
| **DuckDuckGoSearchTool** | Enables dynamic retrieval of up-to-date ML references and techniques. |
| **Gradio Interface** | Provides an interactive front-end for user prompts and model responses. |

---

## Workflow

### 1. Model Initialization
```python
from smolagents import CodeAgent, DuckDuckGoSearchTool, LiteLLMModel
import google.generativeai as genai

genai.configure(api_key=os.getenv("GOOGLE_API_KEY"))
model = LiteLLMModel(model_id="gemini/gemini-1.5-flash", api_key=os.getenv("GOOGLE_API_KEY"))
```

### 2. Agent Setup
```python
ml_code_agent = CodeAgent(
    tools=[DuckDuckGoSearchTool()],
    additional_authorized_imports=['pandas', 'numpy', 'sklearn', 'json'],
    model=model
)
```

### 3. ML Code Generation
```python
def generate_ml_code(prompt):
    full_prompt = """
    You are an AI assistant helping with machine learning code.
    Complete ALL 7 steps in a structured manner.

    1. Load the Diabetes dataset using sklearn.
    2. Split the data (75% train / 25% test).
    3. Train a linear regression model.
    4. Find the best 3-feature combination (lowest RMSE).
    5. Apply feature engineering if needed.
    6. List the top 5 models based on RMSE.
    7. Output the results in a structured table.
    """
    response = ml_code_agent.run(full_prompt)
    return response
```

### 4. Gradio Integration
```python
import gradio as gr

iface = gr.Interface(
    fn=generate_ml_code,
    inputs="text",
    outputs="text",
    title="ML Code Generator (Gemini 1.5 Flash)",
    description="Enter a Machine Learning coding task, and the AI will generate Python code using Gemini 1.5 Flash."
)
iface.launch()
```

# Installation & Setup
### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/SmolAgents_MLcode.git
cd SmolAgents_MLcode
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Add API Keys

* Create a .env file or export environment variables:

```bash
export GOOGLE_API_KEY="your_google_api_key_here"
```

### 4. Run the App
```bash
python Smolagents_MLcode.py
```

---

# Metrics & Evaluation

| Metric               | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| **RMSE**             | Root Mean Square Error for model accuracy                  |
| **Feature Ranking**  | Selects top 3 features based on minimum RMSE               |
| **Execution Speed**  | Optimized with Gemini 1.5 Flash for low latency            |
| **Search Relevance** | Uses DuckDuckGoSearchTool for adaptive knowledge retrieval |

---

# Tech Stack

* Python 
* SmolAgents 
* Gemini 1.5 Flash (Google GenAI)
* LiteLLM
* Gradio
* Scikit-Learn, Pandas, NumPy
* DuckDuckGoSearchTool

---
# Thank You
---
