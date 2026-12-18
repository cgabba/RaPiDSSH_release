# RaPiDSSH Distribution & Release Repository

Repository ufficiale per la distribuzione e l'aggiornamento automatico di **RaPiDSSH** (Remote Desktop & SSH Session Manager).

## 🚀 Ultima Versione: **v1.4.109**
- **Data rilascio**: 2026-12-18
- **Pacchetto Portable (Zero Installazione)**: [Scarica RaPiDSSH-v1.4.109-Portable.zip](https://github.com/cgabba/RaPiDSSH_release/releases/download/v1.4.109/RaPiDSSH-v1.4.109-Portable.zip)
- **Feed Manifest Aggiornamenti**: [version.json](https://raw.githubusercontent.com/cgabba/RaPiDSSH_release/main/version.json)

### Novità di questa versione:
Novità di RaPiDSSH v1.4.109:

• Sincronizzazione Cloud Google Drive (appDataFolder nascosto) & Modalità Master / Slave:
  - Login sicuro tramite account Google (OAuth 2.0 PKCE nel browser, compatibile con password e 2FA/OTP), con refresh token salvato localmente tramite Windows DPAPI.
  - Salvataggio dei backup cifrati AES-256-GCM (.rsbak) nella cartella nascosta 'appDataFolder' di Google Drive (invisibile in Il mio Drive), con storico snapshot e hash SHA-256 per evitare upload duplicati.
  - Scelta ruolo per PC: 'Master' (può modificare e caricare le configurazioni su Drive) o 'Slave' (scarica e usa la configurazione da Drive senza mai caricare modifiche locali).
  - Recupero completo su un nuovo PC (impostazioni, database .enc, chiavi SSH e comandi post-install) e credenziali OAuth integrate tramite file locale/Secrets non esposto nella UI.

---
*Per il codice sorgente e la documentazione del progetto, visitare il repository principale.*
