# RaPiDSSH Distribution & Release Repository

Repository ufficiale per la distribuzione e l'aggiornamento automatico di **RaPiDSSH** (Remote Desktop & SSH Session Manager).

## 🚀 Ultima Versione: **v1.4.107**
- **Data rilascio**: 2026-12-10
- **Pacchetto Portable (Zero Installazione)**: [Scarica RaPiDSSH-v1.4.107-Portable.zip](https://github.com/cgabba/RaPiDSSH_release/releases/download/v1.4.107/RaPiDSSH-v1.4.107-Portable.zip)
- **Feed Manifest Aggiornamenti**: [version.json](https://raw.githubusercontent.com/cgabba/RaPiDSSH_release/main/version.json)

### Novità di questa versione:
Novità di RaPiDSSH v1.4.107:

• Generatore & Gestore Chiavi SSH Integrato:
  - Nuova finestra SshKeyManagerWindow accessibile da Strumenti, dal click destro su un server SSH e dal pulsante '✨ Genera...' in ServerDialog.
  - Generazione pura .NET / BouncyCastle di chiavi Ed25519 e RSA 4096-bit (con o senza passphrase) salvate nella cartella portabile ssh_keys/.
  - Deploy automatizzato sul server remoto (~/.ssh/authorized_keys con chmod 700/600 e SELinux restorecon) più opzioni sicure per sshd_config (backup, sshd -t, verifica login a chiave prima di disabilitare password e reload).

---
*Per il codice sorgente e la documentazione del progetto, visitare il repository principale.*
