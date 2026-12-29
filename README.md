# Jazz & Confidenze — 1940

Cena con delitto *masterless* (6–8 giocatori) con schede su smartphone, lettura QR e kit di stampa.

## File inclusi
- `index.html` — Web app (accesso giocatore, console arbitro, schede, taccuino, lettore QR, fase finale).
- `stampa.html` — Generatore PDF per targhette e cartellini QR degli oggetti.

## Prima di pubblicare su GitHub Pages
1. Carica `index.html` e `stampa.html` nel repository e attiva **GitHub Pages** (branch principale).
2. In Firebase Console → **Compila → Realtime Database → Regole**, pubblica le regole su `rooms/$roomCode` senza scadenza.
3. In `stampa.html` (riga 24 o dal campo in alto), imposta l'URL pubblico `https://<utente>.github.io/<repo>/` e scarica/stampa il PDF.

## Come giocare una serata
1. L'arbitro apre `index.html`, preme **Nuovo codice** (es. `BURL84`) e sceglie un **PIN** personale.
2. I giocatori entrano con lo stesso codice stanza, nome e sesso.
3. L'arbitro preme **1. Assegna Ruoli** (ogni giocatore vede la scheda), poi **2. Avvia Partita** (invia la storia e apre la schermata di gioco).
4. Durante l'indagine i giocatori usano **Scheda Personaggio**, **Taccuino**, **Leggi QR** (o codice manuale) e il cassetto laterale **Indizi & Chat** con badge.
5. L'arbitro preme **3. Fase Finale** per raccogliere le accuse; all'invio collettivo compaiono tutte le accuse e la soluzione.