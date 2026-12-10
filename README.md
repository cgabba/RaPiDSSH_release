# RaPiDSSH Distribution & Release Repository

Repository ufficiale per la distribuzione e l'aggiornamento automatico di **RaPiDSSH** (Remote Desktop & SSH Session Manager).

## 🚀 Ultima Versione: **v1.4.108**
- **Data rilascio**: 2026-12-10
- **Pacchetto Portable (Zero Installazione)**: [Scarica RaPiDSSH-v1.4.108-Portable.zip](https://github.com/cgabba/RaPiDSSH_release/releases/download/v1.4.108/RaPiDSSH-v1.4.108-Portable.zip)
- **Feed Manifest Aggiornamenti**: [version.json](https://raw.githubusercontent.com/cgabba/RaPiDSSH_release/main/version.json)

### Novità di questa versione:
Novità di RaPiDSSH v1.4.108:

• Fix Terminale SSH (Backspace):
  - Corretto l'aggiornamento della cache grafica delle righe in TerminalBuffer.EraseInLine(0) (TruncateFrom), ripristinando la cancellazione visiva immediata con Backspace (\b\x1b[K).

• Fix Deploy Chiavi SSH (sshd_config):
  - Sostituito 'trap ... ERR' con 'trap ... EXIT' POSIX compatibile con /bin/sh (dash) e reso sicuro il ciclo su sshd_config.d/*.conf sotto set -e.

---
*Per il codice sorgente e la documentazione del progetto, visitare il repository principale.*
