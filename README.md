# Aether-Poly (v1.0.2)

![Version](https://img.shields.io/badge/version-1.0.2-c5a059?style=for-the-badge)
![License](https://img.shields.io/badge/license-GPL--3.0-8b5a2b?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Zero Dependencies](https://img.shields.io/badge/dependencies-none-2e6f40?style=for-the-badge)

Aether-Poly è un gioco da tavolo browser-based a tema steampunk sviluppato in HTML, CSS, JavaScript e SVG nativi, con sintesi audio procedurale tramite Web Audio API e layout calibrato su singola schermata (`100vh`) senza barre di scorrimento.

Questo è un esperimento di *meta-vibe coding*: ho chiesto a un'AI di scrivermi i prompt che ho poi dato in pasto a un'altra AI. I miei interventi diretti sul codice prodotto dal vibe coder sono stati pochissimi.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Aether-Poly/)

## Caratteristiche principali

- **Partita a 4 giocatori:** 1 giocatore umano (**Lord Inventore**) e 3 automi controllati dall'intelligenza artificiale con comportamenti distinti (**Automa Babbage**, **Baronessa Tesla** e **Magnate Brunel**).
- **Tabellone e Contratti di Proprietà:** terreni divisi per gruppi cromatici, Stazioni Dirigibili con rendita progressiva, Società basate sul lancio dei manometri, caselle speciali e gestione di Caldaie a Vapore e Mega-Fabbriche.
- **Due mazzi da 14 carte ciascuno:** **Dispaccio Telegrafico** e **Archivio Brevetti** (28 carte complessive), con rimescolamento casuale e archivio consultabile con carte in formato verticale `2:3` e rotazione 3D.
- **Sintesi audio Web Audio API:** effetti sonori generati proceduralmente (passi a cadenza di 500 ms, telegrafo, vapore, monete, manometri) e sottofondo ambientale separato (`Ambience`) con ticchettio meccanico e vapore a basso volume.
- **Interfaccia a schermo intero (`100vh`):** manometri analogici centrali, schede compatte per i giocatori, lente d'ingrandimento a 200% al passaggio del mouse (ritardo di 400 ms) in formato contratto di proprietà e modali dedicati a regolamento e istruzioni.

## Istruzioni per l'uso online

1. **Avvio della partita:** apri la pagina del gioco nel browser su schermo desktop o su display con altezza sufficiente a contenere la vista a singola schermata (`100vh`). Il turno inizia dal giocatore umano **Lord Inventore**.
2. **Lancio dei manometri:** nella console centrale, premi il pulsante per azionare i due manometri analogici. I valori estratti determinano l'avanzamento della pedina lungo il perimetro a intervalli di 500 ms per passo.
3. **Gestione degli acquisti:**
   - Quando **Lord Inventore** si ferma su una proprietà, una Stazione Dirigibile o una Società non ancora assegnata, viene proposta la scelta di acquisto tramite finestra modale o controllo dedicato.
   - Quando un automa IA acquista una casella, compare la notifica dell'operazione che resta visibile finché l'utente non fa clic per chiuderla oppure fino alla scadenza del timer di 5 secondi.
4. **Costruzioni su monopolio:** una volta acquisite tutte le caselle appartenenti allo stesso gruppo colore, è possibile utilizzare il pulsante di gestione proprietà per edificare **Caldaie a Vapore** (fino a 4 per proprietà) e successivamente la **Mega-Fabbrica**.
5. **Scheda contratto con lente d'ingrandimento:** mantieni il cursore fermo per 400 ms su una casella del tabellone per aprire l'anteprima ingrandita al 200% in formato contratto, con il dettaglio degli affitti, l'eventuale edificio attivo, il costo di costruzione e il proprietario corrente.
6. **Archivio dei mazzi:** fai clic sul dorso verticale del mazzo **Dispaccio Telegrafico** (colonna sinistra) o **Archivio Brevetti** (colonna destra) per aprire l'archivio delle 14 carte in ordine casuale; il clic su una singola carta (o l'apposito comando) ne ruota la vista tra fronte e dorso.
7. **Controlli audio e documentazione:** usa i pulsanti nella console centrale per attivare o disattivare gli effetti sonori (`Audio`), il sottofondo ambientale (`Ambience`), e per consultare in qualsiasi momento **Regolamento** e **Istruzioni Interfaccia**.

## Regolamento del gioco

### Scopo del gioco
L'obiettivo di Aether-Poly è diventare l'unico magnate ancora attivo sulla plancia portando alla bancarotta gli altri tre contendenti (**Automa Babbage**, **Baronessa Tesla** e **Magnate Brunel**).

### Turni e movimento
Ogni giocatore inizia la partita con un capitale di **1500 £**. Nel proprio turno, il giocatore attivo aziona i due manometri (valori da 1 a 6 ciascuno) e sposta la propria pedina in senso orario lungo il perimetro del tabellone. Il passaggio o l'arresto sulla casella **Via del Vapore** assegna un incasso di **200 £**. I turni procedono in ordine sequenziale tra i partecipanti ancora in gara.

### Proprietà, Stazioni e Società
- **Caselle libere:** fermandosi su una proprietà, una Stazione Dirigibile o una Società priva di proprietario, il giocatore può acquistarla versando il prezzo indicato se dispone di fondi sufficienti.
- **Caselle occupate:** fermandosi su una casella appartenente a un avversario, il giocatore paga l'importo dovuto in base alla tipologia di casella e allo stato degli impianti o dei possessi del proprietario.
- **Stazioni Dirigibili:** la rendita cresce in funzione del numero di Stazioni Dirigibili possedute dallo stesso proprietario.
- **Società:** la rendita è calcolata in base al punteggio ottenuto sui manometri e al numero di Società possedute dal proprietario.

### Monopoli e costruzioni
Il possesso di tutte le proprietà appartenenti a uno stesso gruppo colore costituisce un **monopolio**. Con un monopolio attivo:
- l'affitto base del terreno non edificato raddoppia;
- è consentito costruire **Caldaie a Vapore** (fino a un massimo di 4 per singola proprietà) e, completato il ciclo delle Caldaie, realizzare una **Mega-Fabbrica**, aumentando progressivamente la rendita della casella.

### Dispaccio Telegrafico e Archivio Brevetti
Fermandosi sulle caselle corrispondenti si pesca una carta dal mazzo **Dispaccio Telegrafico** oppure dall'**Archivio Brevetti** (14 carte per mazzo, 28 in totale). Le carte applicano effetti immediati o condizionati, tra cui:
- incassi o pagamenti in sterline;
- spostamenti su caselle specifiche, verso la Stazione Dirigibile o Società più vicina, oppure arretramenti;
- contributi di manutenzione calcolati sul numero di Caldaie a Vapore e Mega-Fabbriche possedute;
- carte per uscire gratuitamente di prigione, conservabili dal giocatore e utilizzate automaticamente alla successiva condanna o detenzione.

### Prigione e bancarotta
- **Prigione:** chi finisce sulla casella **Vai in Prigione** o pesca una carta che lo dispone viene trasferito in Prigione senza riscuotere il passaggio dal Via e salta il turno, salvo il possesso di una carta utile a liberarsi o il verificarsi delle condizioni di rilascio previste dal gioco.
- **Bancarotta:** se il saldo di un giocatore scende sotto **0 £**, il giocatore va in bancarotta ed è eliminato dalla partita. La sua pedina viene rimossa, tutte le sue proprietà tornano libere sul tabellone prive di costruzioni e il gioco prosegue tra i contendenti rimasti fino alla proclamazione dell'ultimo giocatore superstite.

## Licenza

Questo progetto è rilasciato sotto licenza **GNU General Public License v3.0 (GPL-3.0)**. Consulta il testo completo della licenza nel file `LICENSE` del repository.

---

**Officina degli Enigmi**  
Copyright Alessandro Valli
