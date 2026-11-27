# One

## Skill Claude Code inclusa

- **watch** (`.claude/skills/watch/`) — fa "guardare" un video a Claude: da URL o file locale
  estrae fotogrammi con timestamp e trascrizione (sottotitoli nativi, oppure WhisperX locale /
  Groq / OpenAI), oppure usa Gemini se è configurata `GEMINI_API_KEY`.
  Requisiti: Python 3.10+, FFmpeg/ffprobe, yt-dlp. Uso: in una sessione Claude Code su questo
  repo, `/watch <url o file> ...` oppure "usa la skill watch su ...".
  Fonte: https://github.com/bradautomates/claude-video (MIT).

Non committare chiavi API: `.env` è in `.gitignore`.
