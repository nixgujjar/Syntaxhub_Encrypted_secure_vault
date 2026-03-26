📦 What's included
server.py — Flask backend with:

AES-256-GCM encryption (authenticated — detects tampering)
PBKDF2-HMAC-SHA256 key derivation (600,000 iterations + random salt)
HMAC-SHA256 integrity check over full file
Chunked processing (1 MB blocks — handles large files)
REST API: upload / download / list / delete

client.py — CLI tool to upload, download, list and delete files from terminal
index.html — Full web UI with drag & drop, progress bar, file manager, and threat model tab
README.md — Complete documentation for your internship submission

▶️ How to run
bashcd server
pip install -r requirements.txt
python server.py
# Then open client/index.html in browser
