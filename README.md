# Timer intervalli

Web app (PWA) in italiano per allenamenti a intervalli: HIIT, Tabata, EMOM, AMRAP e For Time. Si installa sull'iPhone dalla schermata Home e funziona anche offline. Niente pubblicità né tracciamento.

## Funzioni

- Lavoro, recupero, round, cicli, pausa tra i cicli e defaticamento
- Esercizi con nome e durata propri
- Beep, guida vocale e schermo sempre acceso durante l'allenamento
- Storico, backup e condivisione di un allenamento con un link

Allenamenti e storico restano solo sul telefono, dentro l'app.

## Installazione su iPhone

1. Apri l'indirizzo del sito in Safari.
2. Tocca Condividi, poi "Aggiungi alla schermata Home".

L'iPhone non aggiorna l'icona di un'app già installata: per vedere quella nuova bisogna toglierla dalla Home e aggiungerla di nuovo. Prima esporta un backup da Impostazioni, perché allenamenti e storico potrebbero andare persi.

## File

| File | Contenuto |
| --- | --- |
| `index.html` | Tutta l'app: interfaccia, stile e codice |
| `sw.js` | Service worker per l'uso offline |
| `manifest.webmanifest` | Nome, colori e icone dell'app installata |
| `icona-firstfit-*.png` | Icone da 180, 192 e 512 pixel |
| `favicon.ico` | Icona per le schede del browser |

Non ci sono dipendenze né passaggi di build.

## Sviluppo e pubblicazione

Per provarla in locale:

```sh
python3 -m http.server 8000
```

e apri http://localhost:8000.

Ogni push su `main` viene pubblicato da Cloudflare. Prima di pubblicare:

- aumenta il numero di `VERSION` in `sw.js` (per esempio da `timer-v21` a `timer-v22`), così i telefoni scaricano la nuova versione;
- se cambi le icone, cambia anche il nome dei file e i riferimenti in `index.html`, `manifest.webmanifest` e `sw.js`, altrimenti l'iPhone può riusare quelle vecchie.

## Crediti

Ideata da Vise, sviluppata insieme a Claude.
