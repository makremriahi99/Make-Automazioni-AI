# Make.com Automazioni AI — 9 Scenari di Business Automation

Raccolta di **9 scenari Make.com** pronti all'importazione, costruiti per casi d'uso reali di business automation: content marketing con AI, gestione clienti, trascrizione audio, notifiche WhatsApp intelligenti e molto altro.

Tutti gli scenari integrano servizi come **OpenAI (GPT, Whisper, DALL-E)**, **Telegram**, **WhatsApp Business**, **Google Workspace**, **WordPress** e **Calendly**.

---

## Scenari inclusi

| # | File | Nome | Servizi | Descrizione |
|---|------|------|---------|-------------|
| 01 | `01-raccolta-notizie-ansa.json` | **Raccolta Notizie ANSA** | RSS, Google Sheets | Legge il feed RSS di ANSA.it ogni 15 min, filtra le notizie su lavoro/carriera/pensioni e le salva in un foglio Google |
| 02 | `02-pipeline-content-marketing-wordpress.json` | **Pipeline Content Marketing WordPress** | Google Sheets, HTTP, OpenAI GPT, DALL-E, Google Drive, WordPress | Pipeline completa: da un link notizia genera automaticamente post WordPress, contenuto LinkedIn, contenuto Instagram, keyword SEO, meta description e immagine di copertina con DALL-E |
| 03 | `03-trascrizione-audio-telegram-ai.json` | **Trascrizione Audio Telegram + AI** | Telegram, Whisper, OpenAI GPT, Google Drive, Google Docs, Google Sheets | Riceve messaggi audio su Telegram, trascrive con Whisper, elabora il testo con GPT e salva la trascrizione strutturata su Google Drive/Docs/Sheets |
| 04 | `04-gestione-immagini-telegram-drive.json` | **Gestione Immagini Telegram → Drive** | Telegram, Google Drive, Google Docs, Google Sheets | Riceve immagini via Telegram, le carica su Google Drive con cartella organizzata, le inserisce in Google Docs e aggiorna il registro su Google Sheets |
| 05 | `05-promemoria-documenti-clienti-whatsapp.json` | **Promemoria Documenti Clienti via WhatsApp** | Google Calendar, Google Sheets, OpenAI GPT, WhatsApp Business | Ogni mattina alle 9 controlla il calendario del giorno seguente, per ogni appuntamento genera con GPT un messaggio WhatsApp personalizzato che ricorda i documenti da portare |
| 06 | `06-benvenuto-clienti-excel-whatsapp.json` | **Benvenuto Clienti Excel + WhatsApp** | Microsoft Excel (OneDrive), OpenAI GPT, WhatsApp Business | Quando viene aggiunta una nuova riga su Excel, GPT genera un messaggio di benvenuto personalizzato e lo invia via WhatsApp Business |
| 07 | `07-bot-telegram-trascrizione-ai.json` | **Bot Telegram Trascrizione AI** | Telegram, Whisper, OpenAI GPT, Google Docs | Bot Telegram che ascolta messaggi vocali, li trascrive con Whisper e salva la trascrizione su Google Docs con timestamp |
| 08 | `08-form-clienti-anamnesi-email-benvenuto.json` | **Form Clienti: Anamnesi + Email di Benvenuto** | Webhook, Google Docs, Gmail | Riceve i dati di un form via webhook, crea automaticamente un documento Google con le risposte dell'anamnesi e manda una email di benvenuto HTML al cliente |
| 09 | `09-calendly-conferma-appuntamento.json` | **Calendly: Conferma Appuntamento Automatica** | Calendly, Google Calendar, Gmail | Quando un cliente prenota via Calendly, aggiorna automaticamente l'evento su Google Calendar con il nome del cliente e invia un'email HTML di conferma con tutti i dettagli dell'appuntamento |

---

## Come importare un blueprint in Make.com

1. Vai su [make.com](https://www.make.com) e accedi al tuo account
2. Clicca su **Crea nuovo scenario**
3. Nel nuovo scenario vuoto, clicca sui **tre puntini (...)** in alto a destra
4. Seleziona **Import Blueprint**
5. Carica il file `.json` desiderato
6. Lo scenario verrà importato con tutta la struttura dei moduli
7. **Ricollega le connessioni**: clicca su ogni modulo e ricollega il tuo account (Google, OpenAI, Telegram, ecc.)
8. Sostituisci i valori segnaposto come `YOUR_SPREADSHEET_ID`, `YOUR_CALENDAR_EMAIL@gmail.com`, ecc.

---

## Scenari più complessi: come funzionano

### Pipeline Content Marketing WordPress (02)

Lo scenario più articolato — pipeline end-to-end per il content marketing automatizzato:

```
Google Sheets (watch changes)
  └─ Legge riga con URL articolo e Action = "Create & Post"
      └─ HTTP GET → scarica contenuto articolo
          └─ OpenAI GPT-4o → genera:
          │   ├─ Post WordPress (HTML)
          │   ├─ Post LinkedIn
          │   ├─ Post Instagram
          │   ├─ Keyword SEO
          │   └─ Meta description
          └─ DALL-E → genera immagine di copertina
              └─ Google Drive → carica immagine
                  └─ WordPress → crea post con immagine
```

**Abbinato con lo scenario 01 (ANSA_NEWS):**
- `01` monitora ANSA ogni 15 minuti e salva le notizie sul tema lavoro nel Google Sheet
- `02` si attiva quando l'utente imposta "Create & Post" sulla riga e completa l'intera pipeline

### Trascrizione Audio Telegram (03 e 07)

Due varianti:
- **03** include elaborazione GPT + salvataggio su Drive/Docs/Sheets (più completo)
- **07** è più semplice: trascrizione → salvataggio su Docs (più facile da adattare)

---

## Servizi richiesti

Per utilizzare questi scenari avrai bisogno di account su:

| Servizio | Usato in |
|----------|----------|
| [Make.com](https://www.make.com) | Tutti |
| [OpenAI API](https://platform.openai.com) | 02, 03, 05, 06, 07 |
| Telegram Bot ([@BotFather](https://t.me/BotFather)) | 03, 04, 07 |
| Google Workspace (Sheets, Docs, Drive, Calendar, Gmail) | 01, 02, 03, 04, 05, 08, 09 |
| [WhatsApp Business Cloud API](https://developers.facebook.com/docs/whatsapp) | 05, 06 |
| WordPress (con API REST abilitata) | 02 |
| [Calendly](https://calendly.com) | 09 |
| Microsoft 365 / OneDrive | 06 |

---

## Note

- I blueprint **non contengono chiavi API né credenziali** — tutte le connessioni vanno riconfigurate dopo l'importazione
- I valori `YOUR_CONNECTION_ID`, `YOUR_SPREADSHEET_ID`, `YOUR_CALENDAR_EMAIL@gmail.com` ecc. sono segnaposto da sostituire
- Gli scenari 08 e 09 contengono template email HTML: il placeholder `<!-- HTML: ... -->` nel campo `content` va sostituito con il tuo template
- Lo scenario 02 richiede Make.com con operazioni sufficienti (pipeline pesante: HTTP + GPT + DALL-E + Drive + WordPress)

---

## Tag

`make` `make-com` `integromat` `automation` `no-code` `workflow` `ai` `openai` `gpt` `telegram` `whatsapp` `wordpress` `google-workspace` `content-marketing` `italiano`
