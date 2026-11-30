# Enigma2Webif

🇮🇹 [Italiano](#-italiano) · 🇬🇧 [English](#-english)

---

## 🇮🇹 Italiano

App Android per **controllare il tuo ricevitore Enigma2**

![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20Android%20TV-green)
![Framework](https://img.shields.io/badge/.NET%20MAUI-10.0-blueviolet)
![License](https://img.shields.io/badge/License-GPLv3-blue)
![Version](https://img.shields.io/badge/Version-1.0.0-orange)

### ✨ Funzionalità

- 📦 **Più box** — profili multipli, indirizzo locale e remoto (DDNS/VPN) con scelta automatica, Wake-on-LAN
- 📺 **Bouquet e canali** — sfoglia, cerca, cambia canale, modifica i bouquet, dettagli tecnici
- 🗓️ **EPG** — per canale, griglia 12 ore con Prime time, Adesso/Dopo, dettagli evento, promemoria nel calendario
- ⏰ **Timer e registrazioni** — timer, AutoTimer, EPGRefresh, sleep timer, download in background delle registrazioni
- 🎛️ **Telecomando completo** — D-pad, tasti rapidi, ButtonSetup, inserimento testo, domande OSD
- 📸 **Screenshot** — Tutto/Video/OSD, JPG o PNG, aggiornamento automatico, salvataggio in Galleria, condividi, copia, telecomando integrato
- 🎬 **Live TV** — player integrato con PiP, tasto unico Registra/Ferma, audio e sottotitoli
- 🎤 **Comandi vocali** — in 5 lingue, anche da widget e scorciatoia dell'icona
- 🔌 **Plugin Run** — avvia i plugin del box dal telefono e guidali con il telecomando
- 🛠️ **Strumenti** — Telnet, client FTP, info sistema, Signal Finder, manutenzione, softcam, parental control
- 🏠 **Widget** — telecomando e voce sulla schermata Home
- 🔗 **Integrazioni** — webhook Home Assistant, backup e ripristino, controllo aggiornamenti
- 🌐 **Multi-lingua** — Italiano, Inglese, Tedesco, Francese, Spagnolo
- 🌙 **Tema chiaro/scuro** e Material You

### 📸 Screenshot

| Home | Bouquet | Channels |
|:---:|:---:|:---:|
| <img src="Screen/home1.png" height="380"/> | <img src="Screen/bouquet.png" height="380"/> | <img src="Screen/channels.png" height="380"/> |

| EPG Grid | Live TV | Remote |
|:---:|:---:|:---:|
| <img src="Screen/epggrid.png" height="380"/> | <img src="Screen/livetv1.png" height="380"/> | <img src="Screen/remote.png" height="380"/> |

| Timers | Screenshot | Plugin Manager |
|:---:|:---:|:---:|
| <img src="Screen/timers1.png" height="380"/> | <img src="Screen/screenshot.png" height="380"/> | <img src="Screen/pluginmanager.png" height="380"/> |

| Maintenance | Settings | Guide |
|:---:|:---:|:---:|
| <img src="Screen/maintenance.png" height="380"/> | <img src="Screen/settings.png" height="380"/> | <img src="Screen/guida.png" height="380"/> |

### 📥 Download

**Requisiti:**
- Android 8.0 (API 26) o superiore
- Un box Enigma2 con OpenWebif raggiungibile in rete

**Installazione:**
1. Scarica l'ultima `Enigma2Webif.apk` dalla sezione [Releases](https://github.com/maxsassano/Enigma2Webif/releases).
2. Abilita le *Origini sconosciute* e installa.
3. Apri l'app e configura il box in **Impostazioni**.

**Aggiornamento:** l'app controlla da sola le nuove release su GitHub; puoi anche usare *Info → Controlla aggiornamenti*.

### 🕹️ Come si usa

**Prima apertura**
1. **Impostazioni** → inserisci indirizzo IP, porta, utente e password del box → **Test connessione** → **Salva**.
2. Dalla **Home** apri *Bouquet, EPG, Timer, Telecomando, Live TV, Screenshot, Strumenti*.

**Screenshot**
- Apri *Screenshot*, scegli *OSD* e *PNG*, premi **Cattura**: ottieni il menu del box com'è sulla TV.
- **Salva** lo mette in Galleria (`Pictures/Enigma2Webif`).
- Attiva *Aggiornamento automatico* e apri il **telecomando completo** per muoverti nei menu e vedere l'immagine seguire i tasti.

**Registrare da Live TV**
- Premi **Registra**: il tasto diventa arancione e dice *Ferma registrazione*. Premilo di nuovo per fermare.

**Accesso da remoto**
- Nelle impostazioni del box compila *Accesso remoto* con l'indirizzo DDNS (es. `mybox.duckdns.org`) e inoltra la porta HTTP (e 8001 per lo streaming), oppure usa una **VPN**. A casa l'app usa l'indirizzo locale.

**Plugin Launcher** *(opzionale)*
- In **Plugin Manager** tocca **Installa launcher**: l'app carica un piccolo plugin sul box via FTP. Riavvia la GUI quando richiesto.

### 🖥️ Ricevitori supportati

Qualsiasi ricevitore Enigma2 con **OpenWebif 1.5+** (Vu+, Zgemma, Octagon, Dreambox, Gigablue, Edision, Uclan...).
Immagini provate: OpenATV, OpenPLi, OpenBH, OpenVision, OpenEight, OpenSPA.

### 🛠️ Tecnologie

| Componente | Tecnologia |
|------------|-----------|
| Framework | .NET MAUI 10 |
| Linguaggio | C# 13 |
| UI | XAML |
| MVVM | CommunityToolkit.Mvvm |
| Player | Shiny.Maui.Controls.MediaElement |
| Database locale | SQLite (sqlite-net) |
| FTP | FluentFTP |

### 📄 Licenza

Questo progetto è distribuito con licenza **GPL-3.0**.  
Vedi il file [LICENSE](LICENSE) per i dettagli.

### ☕ Sostieni il progetto

Se l'app ti è utile, puoi offrirmi un caffè:

[![PayPal](https://img.shields.io/badge/PayPal-Offrimi%20un%20caffè-0070BA?logo=paypal)](https://paypal.me/veruscatanese)

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Offrimi%20un%20caffè-FF5E5B?logo=kofi&logoColor=white)](https://ko-fi.com/veruscatanese)

### 👤 Autore

**Massimo Sassano**
- GitHub: [@maxsassano](https://github.com/maxsassano)
- Repository: [github.com/maxsassano/Enigma2Webif](https://github.com/maxsassano/Enigma2Webif)

---

## 🇬🇧 English

Android app to **control your Enigma2 receiver** through [OpenWebif](https://github.com/oe-alliance/OpenWebif).

### ✨ Features

- 📦 **Multiple boxes** — several profiles, local and remote address (DDNS/VPN) with automatic choice, Wake-on-LAN
- 📺 **Bouquets & channels** — browse, search, zap, edit bouquets, technical details
- 🗓️ **EPG** — per channel, 12-hour grid with Prime time, Now/Next, event details, calendar reminders
- ⏰ **Timers & recordings** — timers, AutoTimer, EPGRefresh, sleep timer, background download of recordings
- 🎛️ **Full remote** — D-pad, quick keys, ButtonSetup, text input, OSD questions
- 📸 **Screenshot** — All/Video/OSD, JPG or PNG, auto refresh, save to Gallery, share, copy, built-in remote
- 🎬 **Live TV** — built-in player with PiP, single Record/Stop button, audio and subtitles
- 🎤 **Voice commands** — in 5 languages, also from the widget and the icon shortcut
- 🔌 **Plugin Run** — start the box plugins from the phone and drive them with the remote
- 🛠️ **Tools** — Telnet, FTP client, system info, Signal Finder, maintenance, softcam, parental control
- 🏠 **Widgets** — remote and voice on the home screen
- 🔗 **Integrations** — Home Assistant webhook, backup and restore, update check
- 🌐 **Multi-language** — Italian, English, German, French, Spanish
- 🌙 **Light/Dark theme** and Material You

### 📥 Download

**Requirements:**
- Android 8.0 (API 26) or higher
- An Enigma2 box with OpenWebif reachable on your network

**Installation:**
1. Download the latest `Enigma2Webif.apk` from the [Releases](https://github.com/maxsassano/Enigma2Webif/releases) page.
2. Enable *Unknown sources* and install.
3. Open the app and set up your box in **Settings**.

**Updating:** the app checks for new GitHub releases by itself; you can also use *About → Check for updates*.

### 🕹️ How to use

**First launch**
1. **Settings** → enter the box IP address, port, user and password → **Test connection** → **Save**.
2. From the **Home** open *Bouquets, EPG, Timers, Remote, Live TV, Screenshot, Tools*.

**Screenshot**
- Open *Screenshot*, pick *OSD* and *PNG*, press **Capture**: you get the box menu exactly as it is on the TV.
- **Save** puts it in the Gallery (`Pictures/Enigma2Webif`).
- Turn on *Auto refresh* and open the **Full remote** to move through a menu and watch the picture follow your keys.

**Recording from Live TV**
- Press **Record**: the button turns orange and reads *Stop recording*. Press it again to stop.

**Remote access**
- In the box settings fill *Remote access* with your DDNS address (e.g. `mybox.duckdns.org`) and forward the HTTP port (and 8001 for streaming), or use a **VPN**. At home the app keeps using the local address.

**Plugin Launcher** *(optional)*
- In **Plugin Manager** tap **Install launcher**: the app uploads a small plugin to the box over FTP. Restart the GUI when asked.

### 🖥️ Supported receivers

Any Enigma2 receiver with **OpenWebif 1.5+** (Vu+, Zgemma, Octagon, Dreambox, Gigablue, Edision, Uclan...).
Tested images: OpenATV, OpenPLi, OpenBH, OpenVision, OpenEight, OpenSPA.

### 🛠️ Tech stack

| Component | Technology |
|------------|-----------|
| Framework | .NET MAUI 10 |
| Language | C# 13 |
| UI | XAML |
| MVVM | CommunityToolkit.Mvvm |
| Player | Shiny.Maui.Controls.MediaElement |
| Local database | SQLite (sqlite-net) |
| FTP | FluentFTP |

### 📄 License

This project is released under the **GPL-3.0** license.  
See the [LICENSE](LICENSE) file for details.

### ❤️ Support development

[![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-Support-orange?style=for-the-badge&logo=paypal)](https://paypal.me/veruscatanese)

👉 **[PayPal](https://paypal.me/veruscatanese)** · **[Ko-fi](https://ko-fi.com/veruscatanese)**

### 👤 Author

**Massimo Sassano**
- GitHub: [@maxsassano](https://github.com/maxsassano)
- Repository: [github.com/maxsassano/Enigma2Webif](https://github.com/maxsassano/Enigma2Webif)

---

*Ultimo aggiornamento / Last update: Novembre 2026*  
**Versione / Version: 1.8.7**

