
# Piano Maratona — App (Next.js)

App web minimale per consultare il tuo file Excel del piano maratona su iPhone/Android (PWA), con:
- Filtri per **Settimana** e **Periodo**
- Riga interamente **colorata per periodo**
- **Feedback** editabile e salvato in locale
- **Cadenza target** visibile in ogni allenamento
- **Esporta PNG** della settimana per salvarla nella Galleria

## Requisiti
- Node.js 18+
- pnpm / npm / yarn

## Avvio locale
```bash
npm install
npm run dev
# apri http://localhost:3000
```

Clicca **Importa Excel** e seleziona `piano_maratona_target_3h30_v5.xlsx` (foglio "Piano"). I dati verranno salvati in `localStorage`.

## Deploy su Vercel
1. Crea un repo su GitHub e carica questo codice.
2. Vai su https://vercel.com/import e collega il repo.
3. Build preset: **Next.js**. Variabili: nessuna.
4. Deploy. L'URL risultante può essere aggiunto alla schermata Home su iPhone.

## Modalità App su iPhone
- Apri l'URL in Safari → **Condividi** → **Aggiungi a schermata Home**.
- L'app funziona anche offline (cache di base) e i tuoi feedback restano sul dispositivo.

## Privacy
Tutti i dati restano **solo sul dispositivo** (non esiste backend).

## Note
- Se il tuo file ha nomi di colonne diversi, modifica i campi in `app/page.tsx`.
- Per righe più grandi su iPhone, regola i font in `app/globals.css`.
```
