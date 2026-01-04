# Image Generation Chatbot (Flask)

Quick instructions to run this project on Windows PowerShell.

Prerequisites
- Python 3.8+ installed and available as `python`.

Setup (PowerShell)
```powershell
# 1) Create and activate a virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# 2) Install dependencies
pip install -r requirements.txt

# 3) Set your Stability API key for this session
$env:STABILITY_API_KEY = 'your_real_api_key_here'

# 4) Run the Flask app
python .\app.py
```

Notes
- The Flask app listens on `http://127.0.0.1:5000` by default.
- Endpoint: `POST /chat` with JSON body `{"message":"your prompt"}`.

Example PowerShell test (while the app is running)
```powershell
$payload = @{ message = 'a scenic lighthouse at sunset' } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:5000/chat" -Body $payload -ContentType "application/json"
```

Running the standalone generator script
```powershell
# This script is a quick test client that calls the stability API directly
python .\main.py
# The script will prompt whether to save the image to disk
```

If PowerShell blocks venv activation due to execution policy, run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

Security
- Do not commit your real API key to source control. Use environment variables or a secrets manager.
