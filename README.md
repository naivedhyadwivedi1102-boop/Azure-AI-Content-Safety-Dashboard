# Azure AI Content Safety Dashboard

A modern multi-modal content moderation project that analyzes **text** and **images** for harmful content using **Microsoft Azure AI Content Safety**.

This repository includes:
- A **Streamlit app** (`app.py`) for full Python-based workflow
- A **Live Server friendly web app** (`index.html`) for quick browser-based testing

## Owner
- **Name:** Naivedhya Dwivedi
- **Roll No:** 25LBCS3034

## What This Project Does
The dashboard evaluates content across Azure safety categories and returns severity scores so users can quickly understand risk levels.

Supported categories:
- Hate
- Self-Harm
- Sexual
- Violence

Severity interpretation:
- 0: Safe
- 2: Low Risk
- 4: Medium Risk
- 6: High Risk

## Key Features
- Text safety analysis
- Image safety analysis (JPG/PNG)
- Category-wise severity display
- Action message when content is flagged
- Dark, modern UI for web version
- Owner/project branding in UI

## Tech Stack
- **AI Service:** Microsoft Azure AI Content Safety
- **Backend (Python app):** Streamlit + Azure Content Safety SDK
- **Frontend (web app):** HTML, CSS, JavaScript
- **Language:** Python, JavaScript

## Project Structure
```text
.
+-- app.py                 # Streamlit app (Python)
+-- index.html             # Live Server-friendly web UI
+-- requirements.txt       # Python dependencies
+-- 5678876674654.jpg      # Microsoft branding image
+-- README.md
```

## How It Works

### 1) Streamlit app (`app.py`)
- User enters Azure endpoint + key
- User selects Text or Image input
- App sends request to Azure Content Safety
- Results are shown with category severity
- Session keeps recent analysis history

### 2) Browser app (`index.html`)
- User enters Azure endpoint + key
- Browser sends REST API call directly to Azure
- Shows category severity cards and risk status
- Uses internal API version constant: `2024-09-01`

## Azure Requirements
You need an active Azure Content Safety resource:
- Endpoint URL (example: `https://<resource>.cognitiveservices.azure.com`)
- API Key

## Run Option A: GitHub Codespaces + Live Server
1. Push this project to your GitHub repository.
2. Open repository on GitHub.
3. Click **Code** -> **Codespaces** -> **Create codespace on main**.
4. In Codespaces VS Code, open **Extensions**.
5. Install **Live Server** (by Ritwick Dey).
6. Right-click `index.html` -> **Open with Live Server**.
7. Enter endpoint and key, then analyze text/images.

## Run Option B: Local Streamlit
1. Install Python 3.9+.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start app:
   ```bash
   streamlit run app.py
   ```
4. Open the local URL shown in terminal.

## Run Option C: Codespaces Streamlit
Inside Codespaces terminal:
```bash
pip install -r requirements.txt
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
```
Then open forwarded port `8501`.

## API Version Note
Azure endpoints require an `api-version` query parameter.  
In this project’s web app, it is set internally to:
- `2024-09-01`

You usually do not need to change it unless Azure updates requirements.

## Troubleshooting

### Live Server opens but analysis fails
Possible causes:
- Wrong endpoint or API key
- Azure resource not enabled for Content Safety
- CORS restrictions in browser

If CORS blocks browser requests, use the Streamlit app (`app.py`) instead.

### No category results returned
- Verify Azure endpoint format
- Check API key validity
- Confirm service region/resource configuration

### Image not analyzing
- Use supported formats (`.jpg`, `.jpeg`, `.png`)
- Try smaller image size

## Security Notes
- Never publish your Azure API key in public repos.
- Rotate keys if accidentally exposed.
- Prefer environment secrets for production deployments.

## Future Improvements
- Authentication and user roles
- Persistent database for analysis logs
- Export reports (PDF/CSV)
- Category threshold customization
- Batch moderation pipeline

## License
Use an appropriate license before public release (for example, MIT).

---
Built for academic/project demonstration of Azure AI Content Safety workflows.
