AI Pattern Analyzer v4 — Fullscreen Neon Edition
Files included:
- ai_pattern_analyzer_v4_offline.html
- ai_pattern_analyzer_v4_online.html
- README.txt (this file)

Usage:
1) Offline file:
   - Open ai_pattern_analyzer_v4_offline.html in your browser.
   - Enter up to 10 numeric entries (manual).
   - Click "Analisis Pola (local)" to run a simple local heuristic analysis.
   - Use "Geser Otomatis" to shift history up (slot #10 becomes empty).
   - Data is saved in your browser's localStorage.
   - Use "Salin Semua" or "Download .txt" to export data.

2) Online file:
   - Open ai_pattern_analyzer_v4_online.html in your editor.
   - Replace OPENAI_API_KEY in the CONFIG section with your OpenAI API key.
   - The online file uses model 'gpt-4-turbo' to analyze patterns.
   - Enter your up to 10 numeric entries and press "Analisis (AI)".
   - The page will send the data to OpenAI and display JSON response (summary + suggestion).
   - Keep your API key private; do not commit it to public repos.

Security & Legal:
- This tool is for educational pattern analysis only.
- Do not use it to promote or facilitate real-world gambling or illegal activities.
- The online version sends data to OpenAI; ensure your API key is stored locally and not shared.

Support:
- If you want, I can help you deploy the online server-side proxy to keep your API key secret (recommended) or help deploy to GitHub Pages for static hosting of the client file.
- Contact: Made by Rogerio & ChatGPT-AI
