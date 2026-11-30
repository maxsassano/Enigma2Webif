---
layout: default
title: Privacy Policy - Enigma2Webif
---

# Privacy Policy — Enigma2Webif

🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)

---

## 🇮🇹 Italiano

**Ultimo aggiornamento:** 30 novembre 2026  
**Sviluppatore:** Massimo Sassano — [github.com/maxsassano](https://github.com/maxsassano)  
**Contatti:** [GitHub Issues](https://github.com/maxsassano/Enigma2Webif/issues)

**Enigma2Webif** è un'app Android che controlla il tuo ricevitore Enigma2 tramite OpenWebif. Questa informativa spiega quali dati usa l'app.

### In breve

- Nessun account, nessuna pubblicità, nessuna analisi d'uso.
- **L'app non raccoglie e non invia dati personali allo sviluppatore.**
- La versione pubblicata su Google Play non invia segnalazioni di errore a servizi esterni.
- Tutto resta sul tuo telefono e sul tuo ricevitore.

### Dati salvati sul dispositivo

| Dato | Dove | A cosa serve |
|---|---|---|
| Profili del box (nome, indirizzo, porte, utente) | Memoria dell'app | Collegarsi al tuo ricevitore |
| Password del box (HTTP, FTP, Telnet) | Android SecureStorage (archivio cifrato) | Autenticazione sul tuo ricevitore |
| Impostazioni, preferiti, tasti del telecomando | Memoria dell'app | Personalizzare l'app |
| Cache EPG e altri dati del box | Database locale (SQLite) | Uso più rapido e offline |
| Screenshot salvati | `Pictures/Enigma2Webif` | Solo se premi Salva o attivi il salvataggio automatico |
| Registrazioni scaricate | `Download/Enigma2Webif` | Solo se le scarichi |
| File di backup | Cartella scelta da te | Solo se esporti la configurazione: contiene i tuoi profili, custodiscilo con cura |

Disinstallando l'app, o cancellando i dati dalle impostazioni di Android, questi dati vengono eliminati. I file in Galleria e in Download restano finché non li cancelli tu.

### Connessioni di rete

L'app si collega **solo**:
- al **tuo ricevitore** (OpenWebif via HTTP/HTTPS, FTP, Telnet), in rete locale o all'indirizzo remoto che inserisci tu (DDNS/VPN). OpenWebif usa normalmente HTTP non cifrato: per l'accesso da Internet è consigliata una VPN;
- all'**indirizzo del webhook** (ad esempio Home Assistant), **solo se lo configuri tu**: in quel caso l'app invia eventi come il cambio canale o l'avvio di una registrazione;
- a siti web esterni (OpenWebif, ricerca su IMDb) **solo quando tocchi un link**, che si apre nel browser.

Nella versione distribuita su GitHub, l'app controlla anche se esiste una nuova versione consultando le release di GitHub.

### Comandi vocali

I comandi vocali usano il **riconoscimento vocale di Android**, un servizio di sistema (di solito Google) che elabora l'audio secondo la propria informativa. L'app riceve soltanto il testo riconosciuto e non registra né conserva l'audio.

### Permessi

| Permesso | Perché |
|---|---|
| Internet, stato della rete e del Wi-Fi | Comunicare con il ricevitore |
| Notifiche | Promemoria dei timer, avanzamento dei download |
| Vibrazione | Feedback dei tasti del telecomando |
| Servizio in primo piano, wake lock | Download in background e riproduzione video |

I promemoria nel calendario si creano aprendo l'app Calendario con l'evento già compilato: l'app non legge né modifica il tuo calendario.

### Bambini

L'app non è rivolta ai minori di 13 anni e non raccoglie dati su nessun utente.

### Modifiche

Eventuali modifiche a questa informativa saranno pubblicate in questa pagina, con la data aggiornata.

### Contatti

Per domande: [GitHub Issues](https://github.com/maxsassano/Enigma2Webif/issues).

---

## 🇬🇧 English

**Last updated:** 30 November 2026  
**Developer:** Massimo Sassano — [github.com/maxsassano](https://github.com/maxsassano)  
**Contact:** [GitHub Issues](https://github.com/maxsassano/Enigma2Webif/issues)

**Enigma2Webif** is an Android app that controls your Enigma2 receiver through OpenWebif. This policy explains which data the app uses.

### In short

- No account, no ads, no usage analytics.
- **The app does not collect or send personal data to the developer.**
- The version published on Google Play does not send crash reports to any external service.
- Everything stays on your phone and on your receiver.

### Data stored on your device

| Data | Where | Purpose |
|---|---|---|
| Box profiles (name, address, ports, user) | App storage | Connect to your receiver |
| Box passwords (HTTP, FTP, Telnet) | Android SecureStorage (encrypted) | Authenticate on your receiver |
| Settings, favourites, remote key mapping | App storage | Customise the app |
| EPG cache and other box data | Local database (SQLite) | Faster, offline use |
| Saved screenshots | `Pictures/Enigma2Webif` | Only if you tap Save or turn on auto save |
| Downloaded recordings | `Download/Enigma2Webif` | Only if you download them |
| Backup file | Folder chosen by you | Only if you export the configuration: it contains your profiles, keep it safe |

Uninstalling the app, or clearing its data in Android settings, deletes this data. Files in the Gallery and Downloads stay until you delete them.

### Network connections

The app connects **only**:
- to **your receiver** (OpenWebif over HTTP/HTTPS, FTP, Telnet), on your local network or at the remote address you enter (DDNS/VPN). OpenWebif normally uses plain HTTP: for Internet access a VPN is recommended;
- to the **webhook address** (for example Home Assistant), **only if you set it up**: the app then sends events such as a channel change or the start of a recording;
- to external websites (OpenWebif, IMDb search) **only when you tap a link**, which opens in your browser.

In the version distributed on GitHub the app also checks for a new version by reading the GitHub releases.

### Voice commands

Voice commands use **Android speech recognition**, a system service (usually Google's) that processes the audio under its own privacy policy. The app only receives the recognised text and does not record or keep the audio.

### Permissions

| Permission | Why |
|---|---|
| Internet, network and Wi-Fi state | Talk to the receiver |
| Notifications | Timer reminders, download progress |
| Vibration | Remote key feedback |
| Foreground service, wake lock | Background downloads and video playback |

Calendar reminders are created by opening the Calendar app with the event pre-filled: the app does not read or change your calendar.

### Children

The app is not directed to children under 13 and does not collect data about any user.

### Changes

Any change to this policy will be published on this page with an updated date.

### Contact

For questions: [GitHub Issues](https://github.com/maxsassano/Enigma2Webif/issues).
