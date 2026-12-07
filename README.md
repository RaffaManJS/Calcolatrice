# Calcolatrice

Una semplice calcolatrice web, realizzata per esercitarsi sulla manipolazione del DOM con JavaScript.

## Funzionalità

- Addizione, sottrazione, moltiplicazione e divisione
- Numeri decimali, con controllo sul punto (non può essere il primo carattere né comparire due volte)
- Espressione visibile mentre si digita e totale aggiornato premendo `=`
- Risultati arrotondati a un massimo di 2 decimali
- Nuovo conto digitando un numero dopo un risultato
- Tasto `C` per annullare il conto in corso
- Cronologia dei calcoli

## Tecnologie

- HTML
- JavaScript, scritto direttamente nel file HTML
- Tailwind CSS

## Come usarla

1. Apri il file HTML nel browser.
2. Digita il primo numero.
3. Scegli un'operazione.
4. Digita il secondo numero.
5. Premi `=`.

Se Tailwind è caricato da CDN, serve la connessione a internet.

## Cosa ho esercitato

- Selezione degli elementi (`getElementById`, `querySelector`, `querySelectorAll`)
- Gestione degli eventi con `addEventListener`
- Attributi `data-*` e `dataset`
- Stato dell'applicazione in variabili
- Creazione di elementi (`createElement`, `appendChild`)
- `if / else` e `switch`

## Limiti noti

- La divisione per zero non mostra un messaggio dedicato
- Si può eseguire una sola operazione alla volta (niente calcoli a catena)

## Prossimi sviluppi

- [ ] Tasto per cancellare l'ultima cifra
- [ ] Potenza e radice quadrata
- [ ] Messaggio per la divisione per zero
- [ ] Uso della tastiera del computer
