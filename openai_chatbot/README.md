# 🟢 OpenAI Chatbot — Streamlit

A streaming chatbot built with the OpenAI Python SDK and Streamlit, ready to deploy on Streamlit Community Cloud.

## Features
- 🔄 Streaming responses (tokens appear as they're generated)
- 🧠 Full conversation history + system prompt sent on every turn
- 🎛️ Sidebar: model selector, system prompt editor, max tokens, temperature, clear chat
- 🎨 Dark theme

## Models available
| Model | Best for |
|---|---|
| `gpt-4o` | Best quality, multimodal |
| `gpt-4o-mini` | Fast & cheap |
| `gpt-4-turbo` | Long context |
| `gpt-3.5-turbo` | Fastest, lowest cost |

---

## Local development

```bash
pip install -r requirements.txt

mkdir -p .streamlit
echo 'OPENAI_API_KEY = "sk-..."' > .streamlit/secrets.toml

streamlit run app.py
```

Get an API key at https://platform.openai.com/api-keys

---

## Deploy to Streamlit Community Cloud

1. Push this folder as the root of a GitHub repo.
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**.
3. Select repo, branch, set **Main file path** to `app.py`.
4. Open **Advanced settings → Secrets** and paste:
   ```toml
   OPENAI_API_KEY = "sk-your-real-key"
   ```
5. Click **Deploy**.

> ⚠️ Never commit `.streamlit/secrets.toml`. It's already in `.gitignore`.

---

## Project structure

```
chatbot/
├── app.py                        # Streamlit app
├── requirements.txt              # openai + streamlit
├── .gitignore
└── .streamlit/
    ├── config.toml               # Dark theme & server settings
    └── secrets.toml.example      # Key template (safe to commit)
```
