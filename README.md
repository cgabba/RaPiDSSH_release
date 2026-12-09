# RaPiDSSH Distribution & Release Repository

Repository ufficiale per la distribuzione e l'aggiornamento automatico di **RaPiDSSH** (Remote Desktop & SSH Session Manager).

## 🚀 Ultima Versione: **v1.4.105**
- **Data rilascio**: 2026-12-09
- **Pacchetto Portable (Zero Installazione)**: [Scarica RaPiDSSH-v1.4.105-Portable.zip](https://github.com/cgabba/RaPiDSSH_release/releases/download/v1.4.105/RaPiDSSH-v1.4.105-Portable.zip)
- **Feed Manifest Aggiornamenti**: [version.json](https://raw.githubusercontent.com/cgabba/RaPiDSSH_release/main/version.json)

### Novità di questa versione:
Novità di RaPiDSSH v1.4.105:

• Terminale SSH & Copia/Incolla:
  - Risolto il bug off-by-one nella selezione testo del terminale che copiava un carattere in più rispetto a quello evidenziato.
  - Aggiunto supporto a Ctrl+Shift+C / Ctrl+Insert per copiare la selezione e Shift+Insert per incollare, con retry automatico in caso di blocco temporaneo degli appunti.

• Fluidità & Prestazioni SSH:
  - Eliminato il polling Thread.Sleep(10) in lettura SSH passando a lettura bloccante diretta con decoder UTF-8 persistente e buffer da 64 KB.
  - Introdotta coda asincrona di scrittura per pane e cache per riga dei DrawingGroup con cursore su layer dedicato e frame coalescing a 60 FPS.

---
*Per il codice sorgente e la documentazione del progetto, visitare il repository principale.*
