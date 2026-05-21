# Personal AI Data Analyst

A Streamlit-based interactive data analysis dashboard that accepts CSV, Excel, or JSON uploads and generates deterministic prompts and analysis outputs.

## Project structure

- `app.py` - Streamlit entrypoint and UI logic.
- `analyst/` - Python package with modular helpers:
  - `data.py` - data loading utilities.
  - `prompts.py` - prompt suggestion and prompt-to-code translation.
  - `executor.py` - runtime execution of generated code and image handling.
  - `llm.py` - local Ollama LLM integration helper.
- `requirements.txt` - Python dependencies.
- `.gitignore` - files and directories excluded from version control.

## Requirements

The app relies on these packages:

- `streamlit`
- `pandas`
- `matplotlib`
- `numpy`
- `scipy`
- `openpyxl`

Install them with:

```bash
python -m pip install -r requirements.txt
```

## Run locally

Activate your virtual environment, then run:

```bash
streamlit run app.py
```

 app link: https://personaldataanalyst-zkgfkzkuvysmaywmssbpf7.streamlit.app/

> Note: the local `ollama` option will not work on Streamlit Cloud. Use the built-in prompt suggestions for remote deployment.


