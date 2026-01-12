# Swiggy Delivery Analytics & Late Prediction Demo

Interactive analysis of synthetic food delivery data (inspired by Swiggy/Zomato)

## Demo (already running)
https://huggingface.co/spaces/YOUR_USERNAME/swiggy-delivery-demo

## Quick Features

- Synthetic realistic dataset generator
- Delivery time distribution & late probability analysis
- Interactive visualizations (Plotly + Matplotlib/Seaborn)
- Clean data samples and summary statistics

## How to run locally

```bash
git clone https://github.com/YOUR_USERNAME/swiggy-delivery-analysis.git
cd swiggy-delivery-analysis

# Recommended: virtual environment
python -m venv .venv
source .venv/bin/activate    # Windows → .venv\Scripts\activate

pip install -r requirements.txt

# Run Gradio demo
python app.py
