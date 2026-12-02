# Eroi, PNG e Mostri

La sezione **Eroi, PNG e Mostri** raccoglie tutte le schede base dei personaggi dell’app. È il punto in cui si creano, si modificano e si clonano i record che poi possono essere collegati alle avventure, ai luoghi e ai combattimenti.

Questa pagina è importante perché in DnDino esistono **più livelli di personaggio**, ognuno con uno scopo diverso:

- la **scheda base**
- il **personaggio avventura**
- la **presenza nel luogo**
- il **partecipante al combattimento**

Non sono duplicazioni inutili: servono per mantenere **dati contestuali separati**, come nome visualizzato, punti ferita, condizioni, iniziativa e note DM, senza perdere il collegamento con la scheda originale.

## Consultazione, duplicati ed eliminazione sicura

La visualizzazione rapida può aprire la **scheda compatta**, con caratteristiche, modificatori, tiri salvezza, immagini, incantesimi e link operativi. L'opzione di apertura si imposta dalla topbar nelle preferenze.

I mostri SRD sono disponibili nella lista e possono essere personalizzati. **Gestisci duplicati** consente di confrontare schede personali e ufficiali senza cancellazioni automatiche: vedi [Contenuti ufficiali e duplicati](official-content.md).

Non puoi eliminare una scheda utilizzata da un combattimento attivo: l'avviso indica personaggio, scontro e avventura e può portarti al luogo interessato. Eliminare una scheda personale rimuove anche tutte le sue presenze nei luoghi, comprese le copie. Rimuovere un personaggio dalla sola avventura è invece un'operazione distinta, soggetta alla conferma globale quando abilitata.

Per PNG e mostri del luogo, **CA e PF massimi** sono locali: vengono copiati all'assegnazione e poi gestiti nella presenza. Le vecchie presenze senza valore usano la scheda base. I PG dell'avventura restano condivisi. Consulta [Luoghi](places.md) per modifica singola e di gruppo.

## Scheda base

La **scheda base** è il record principale salvato nella sezione `Eroi, PNG e Mostri`.

Qui definisci tutto ciò che appartiene al personaggio in modo generale:

- nome
- tipo: `Eroe`, `PNG` o `Mostro`
- razza, classe, taglia, allineamento
- caratteristiche
- CA, PF massimi, dadi punti ferita, velocità, iniziativa e bonus competenza
- tiri salvezza per caratteristica
- descrizione, abilità, attacchi
- immagini collegate
- incantesimi collegati
- equipaggiamento e altri dati di riferimento

La scheda base non rappresenta automaticamente un personaggio “presente” in un’avventura, in un luogo o in un combattimento. È il modello da cui partono i livelli successivi.

## Creare, modificare e clonare un personaggio

Per creare una nuova scheda:

1. apri la sezione `Eroi, PNG e Mostri`
2. premi il pulsante di aggiunta
3. compila il form del personaggio
4. salva il record

Nel form puoi creare:

- eroi
- PNG
- mostri

Il tipo scelto influenza campi e comportamenti nelle sezioni successive. Per esempio:

- per gli **eroi** hanno senso presenza in avventura, ispirazione e stato contestuale
- per i **mostri** diventano più rilevanti GS, attacchi e uso multiplo nei contesti operativi

Aprendo una scheda esistente puoi modificarla in ogni sua parte. Le modifiche fatte qui aggiornano il record sorgente, ma non sovrascrivono sempre automaticamente tutti i dati contestuali già creati in avventura, nei luoghi o nel combattimento. Questo è voluto.

La **clonazione** crea una nuova scheda base partendo da una già esistente, copiando anche elementi collegati come:

- campi della scheda
- incantesimi collegati
- attacchi strutturati
- immagini collegate

È utile soprattutto per:

- creare varianti simili dello stesso mostro
- partire da un PNG già impostato
- costruire rapidamente più schede con struttura simile

## Inquadratura del ritratto {#portrait-framing}

Nella scheda di un eroe, PNG o mostro, apri **Immagini** e scegli **Inquadratura** sul ritratto. Seleziona un’anteprima quadrata, verticale o orizzontale. Trascina l’immagine lungo l’asse indicato o usa le frecce della tastiera. Con **Ripristina inquadratura** torni alla posizione predefinita.

Premi **Applica**, poi **Salva** nella scheda. L’inquadratura si usa nelle anteprime, anche nelle dashboard e sullo Schermo giocatori. Puoi regolare anche i ritratti SRD inclusi. Il file originale resta disponibile per la visualizzazione integrale.

## Link interni nei testi del personaggio

Una delle funzioni più utili della scheda base, soprattutto per **PNG** e **Mostri**, è il sistema dei **link interni** nei campi rich text.

Questa funzione è particolarmente preziosa nella sezione **Attacchi**, perché ti permette di trasformare il testo descrittivo in strumenti operativi pronti da usare durante la sessione e nel combattimento.

In pratica puoi inserire link che aprono direttamente:

- un tiro di dado
- un tiro per colpire
- un attacco completo con danni
- un personaggio
- un luogo
- un incantesimo
- un talento
- una regola del glossario

## Dove conviene usarli

I link interni sono particolarmente utili nei campi rich text della scheda, per esempio:

- `Attacchi`
- `Abilità speciali`
- `Descrizione`
- altri campi descrittivi in cui vuoi inserire riferimenti rapidi

Il caso più utile in assoluto resta però **Attacchi**, perché ti permette di rendere immediatamente cliccabili:

- il tiro per colpire
- i dadi danno
- un attacco completo già pronto

Per i mostri è molto comodo, perché riduce il tempo speso a leggere formule o ricostruire ogni volta i tiri a mano.

## Come si inserisce un link

Il flusso corretto è questo:

1. apri un campo rich text della scheda
2. seleziona il testo che vuoi trasformare in link, oppure posiziona il cursore dove vuoi inserirlo
3. premi il pulsante `Link`
4. scegli il tipo di collegamento dal picker
5. conferma la creazione del link

In base al testo selezionato, il picker può proporti alcuni link automatici già pronti.

## I quattro link più utili per i lanci

### Tiro libero

`Tiro libero` è il link più flessibile. È sempre disponibile nel picker e serve quando vuoi creare un lancio configurabile senza dover rispettare una struttura rigida.

È utile per:

- una formula completa come `1d6+3`
- un semplice dado come `1d20`
- una formula che vuoi poi modificare al volo prima del lancio

### Tira Dadi

`Tira Dadi` compare solo se il testo selezionato è una **formula dadi valida**.

Esempi validi:

- `1d6`
- `2d8+4`
- `4d4 + 1`

Questo link è ideale per danni singoli, dadi di guarigione, effetti casuali e lanci rapidi separati.

### Tiro per colpire

`Tiro per colpire` compare solo se il testo selezionato è un **modificatore valido**, non una formula completa `1d20`.

Esempi validi:

- `+5`
- `-1`
- `0`
- `2`

Quando crei questo link, DnDino sa che deve eseguire un **1d20** usando quel modificatore. È quindi perfetto quando negli attacchi vuoi scrivere qualcosa di leggibile, per esempio:

- `Morso +6`
- `Artigli +4`

### Attacco completo

`Attacco completo` è il link più potente per la sezione **Attacchi**.

È sempre disponibile nel picker e apre un configuratore dedicato in cui puoi impostare:

- se l’attacco usa un tiro per colpire o una CD di tiro salvezza
- modificatore al tiro per colpire oppure CD del tiro salvezza
- tipo di attacco, per esempio mischia, distanza, area o un testo libero
- eventuale soglia di critico
- più formule danno modulari
- titolo dei singoli danni

È il modo migliore per costruire un attacco completo da mostro o PNG, perché in un solo link puoi concentrare:

- il tiro per colpire o la CD da superare
- i danni principali
- eventuali danni secondari
- eventuali danni aggiuntivi

Nel combattimento questo link è particolarmente utile, perché la finestra collegata può essere usata anche per selezionare i bersagli e applicare i danni.

## Esempio pratico per Attacchi

Un modo molto efficace di scrivere un attacco di mostro è usare testo leggibile per il DM e link cliccabili solo nei punti utili.

Per esempio:

- `Morso +6, portata 1,5 m, un bersaglio. Colpisce: 1d8+4 perforanti.`

Poi puoi trasformare:

- `+6` in `Tiro per colpire`
- `1d8+4` in `Tira Dadi`

oppure creare direttamente un solo link `Attacco completo` sul nome dell’attacco o su una parte del testo.

## Collegare luoghi, personaggi e altri riferimenti

Il sistema di link non serve solo per i tiri. Nei campi descrittivi puoi anche creare collegamenti verso altri contenuti dell’app, per esempio:

- un `Luogo`
- un altro `Personaggio`
- un `Incantesimo`
- un `Talento`
- una `Regola`

Questo è molto utile quando vuoi rendere il testo navigabile.

Quando premi `Link`, il picker prova anche a usare il testo selezionato come filtro iniziale:

- se trova una corrispondenza reale nel nome dei record, apre il picker già filtrato
- se non trova risultati reali, il filtro iniziale viene svuotato e vedi la lista completa

## Caratteristiche, tiri salvezza e bonus competenza

Nel form del personaggio le caratteristiche sono organizzate in modo da leggere subito:

- valore della caratteristica
- modificatore calcolato
- tiro salvezza associato

Il modificatore viene calcolato automaticamente dal valore della caratteristica.

Il tiro salvezza parte dallo stesso valore del modificatore, ma resta modificabile: questo serve per gestire competenze, bonus speciali, penalità o creature con valori diversi da quelli standard.

Il campo `Bonus Competenza` è separato e può essere positivo o negativo. Serve come riferimento della scheda e per importazioni o gestione avanzata.

Il campo `Dadi Punti Ferita` raccoglie la parte descrittiva dei PF, per esempio `6d8 + 12`, utile quando vuoi conservare il formato del manuale.

Il modificatore di iniziativa viene proposto a partire dalla Destrezza, ma resta modificabile. Nei tiri automatici di iniziativa per PNG e mostri DnDino usa il campo iniziativa già valorizzato, senza sommare di nuovo la Destrezza.

## Personaggi avventura

Il **personaggio avventura** è il livello che collega una scheda base a una specifica campagna.

Questo record serve a gestire valori che hanno senso **solo dentro un’avventura**, per esempio:

- punti ferita attuali
- punti ferita temporanei
- condizioni
- stato
- ispirazione eroica

In altre parole:

- la scheda base dice **chi è** il personaggio
- il personaggio avventura dice **come sta** quel personaggio dentro una certa campagna

## Presenze nei luoghi

La **presenza nel luogo** è un record diverso ancora. Serve per dire che un personaggio o una creatura è presente in un luogo specifico, con un nome e uno stato eventualmente locali.

Nel form `Aggiungi presenza al luogo` esistono due origini possibili:

- `Personaggio Avventura`
- `PNG / Mostro`

### Presenza da Personaggio Avventura

Se scegli `Personaggio Avventura`, il record del luogo viene collegato a un personaggio già presente nella campagna.

In questo caso:

- la presenza mantiene il collegamento con il personaggio avventura
- non crea una copia autonoma del personaggio
- nel luogo non puoi aggiungere lo stesso personaggio avventura più di una volta

### Presenza da PNG / Mostro

Se scegli `PNG / Mostro`, il luogo crea invece una **presenza locale clonata** a partire da una scheda base di tipo `PNG` o `Mostro`.

Questo record ha dati propri per il luogo, come:

- nome visualizzato
- PF attuali
- PF temporanei
- condizioni
- stato
- disposizione
- note DM

In questo caso il comportamento cambia in base al tipo:

- i **Mostri** possono avere più presenze locali nello stesso luogo
- il selettore non ripropone un PNG già presente; **Duplica presenza** permette di crearne esplicitamente altre copie

Quando aggiungi più istanze dello stesso mostro, DnDino propone automaticamente un nome progressivo, per esempio:

- `Goblin 2`

## Perché esiste il nome visualizzato

Sia nelle presenze dei luoghi sia nei partecipanti al combattimento esiste un campo `Nome visualizzato`.

Questo campo serve a mantenere un nome **contestuale** senza dover rinominare la scheda base. È utile, per esempio, quando vuoi:

- distinguere copie simili della stessa creatura
- dare un nome specifico a un PNG in un solo luogo
- usare un nome diverso nel combattimento senza cambiare il record sorgente

## Partecipanti al combattimento

Il **partecipante al combattimento** è il livello operativo usato nello scontro.

Un partecipante può nascere da tre sorgenti diverse:

- un **personaggio avventura**
- una **presenza del luogo**
- una **scheda base**

Ogni partecipante al combattimento ha il proprio record con dati specifici dello scontro, come:

- nome visualizzato
- iniziativa
- CA
- PF massimi
- PF attuali
- PF temporanei
- condizioni
- stato
- tiri salvezza contro la morte
- ordine nel round

### Partecipanti da personaggio avventura

Se il partecipante nasce da un personaggio avventura:

- resta collegato al personaggio della campagna
- a fine combattimento i valori finali vengono sincronizzati di nuovo sul record avventura

### Partecipanti da presenza del luogo

Se il partecipante nasce da una presenza del luogo:

- resta collegato a quel record del luogo
- se la presenza ha stato locale, il combattimento può sincronizzare di nuovo PF, condizioni e stato sul record del luogo

### Partecipanti da scheda base

Se il partecipante nasce direttamente da una scheda base:

- il record combattimento usa quella scheda come sorgente
- il comportamento rispetto alle istanze multiple dipende dal tipo

Nel selettore combattimento, infatti:

- un record base di tipo **Mostro** può essere aggiunto più volte
- un record base di tipo **PNG** o **Eroe** non viene riproposto più volte nello stesso combattimento

## Sincronizzazione tra i livelli

Alcuni valori vengono sincronizzati tra livelli diversi, ma non tutto viene sovrascritto sempre.

### Dalla scheda base verso i contesti

La scheda base fornisce:

- identità del personaggio
- statistiche di riferimento
- incantesimi
- attacchi
- immagini

### Dai contesti verso i record collegati

I livelli operativi possono invece sincronizzare dati situazionali, soprattutto:

- PF
- condizioni
- stato
- alcune note locali

Nel combattimento, per esempio, i valori finali possono tornare:

- sul personaggio avventura collegato
- sulla presenza del luogo collegata, se quella presenza usa stato locale

## Differenza pratica tra i livelli

Per ricordare meglio la logica, puoi leggerla così:

- `Scheda base`: il **modello generale** del personaggio
- `Personaggio avventura`: lo **stato del personaggio dentro la campagna**
- `Presenza nel luogo`: la **presenza contestuale del personaggio in un luogo specifico**
- `Partecipante al combattimento`: la **versione operativa del personaggio nello scontro**

## Quando conviene usare ogni livello

### Usa la scheda base quando:

- devi creare il personaggio
- vuoi modificare i dati strutturali
- devi collegare immagini, incantesimi o attacchi

### Usa il personaggio avventura quando:

- vuoi collegare un eroe alla campagna
- devi tenere traccia di PF, stato, condizioni e ispirazione in modo persistente nell’avventura

### Usa la presenza nel luogo quando:

- vuoi popolare un luogo con personaggi o creature
- vuoi dare nomi contestuali a PNG e mostri
- vuoi creare istanze locali separate dentro un luogo

### Usa il partecipante al combattimento quando:

- stai preparando o gestendo uno scontro
- ti servono iniziativa, PF e condizioni di battaglia
- vuoi che il combattimento lavori su record contestuali senza sporcare direttamente la scheda base

## In sintesi

La sezione `Eroi, PNG e Mostri` non è solo un archivio di schede. È il **livello sorgente** da cui nasce tutta la gestione contestuale dei personaggi dentro l’app.

La logica generale è questa:

- la **scheda base** definisce il personaggio
- il **personaggio avventura** lo inserisce nella campagna
- la **presenza nel luogo** lo contestualizza in un luogo
- il **partecipante al combattimento** lo rende operativo nello scontro

!!! tip
    Se vuoi evitare confusione, pensa sempre a questa distinzione: la scheda base descrive il personaggio, mentre avventura, luogo e combattimento descrivono il suo stato in un contesto preciso. Non serve fissarsi troppo sulla separazione teorica: considera soprattutto che alcuni campi esistono solo nel loro contesto.

<!-- guide-coverage: MOD-021 MOD-022 MOD-031 MOD-063 MOD-064 MOD-065 MOD-155 -->

## Form a sezioni e navigazione da tastiera

Creazione e modifica usano sezioni separate: **Informazioni principali**, **Dettagli**, **Incantesimi**, **Immagini**; le modifiche contestuali aggiungono lo **stato nell'avventura o nel luogo**. Cambiare sezione conserva la bozza: premi **Salva** per registrare le modifiche. Le immagini si aggiungono anche dalla loro sezione.

Il nome è pronto alla digitazione. **Tab** attraversa i campi principali, poi tutte le caratteristiche da FOR a CAR, quindi tutti i TS e i campi degli incantesimi; **Maiusc+Tab** torna indietro. I rich text sono esclusi da questo percorso: al loro interno Tab resta una tabulazione.

Nel menu rapido della topbar ogni risultato ha pulsanti distinti **Visualizzazione** e **Modifica**: non serve scegliere una modalità globale nelle impostazioni. La scheda si può consultare anche dalle card dei personaggi avventura.

## Progressioni e slot degli eroi

Per gli **Eroi**, la sezione **Privilegi e Dadi Vita** è disponibile nella creazione e modifica della scheda, anche senza Hero. Puoi aggiungere, modificare o rimuovere progressioni fisse o a consumo, con nome e descrizione facoltativa. Quelle a consumo separano il massimo dai **Residui/Totale** e offrono meno/più. La riga della descrizione è cliccabile per intero.

Configura classi e livelli, anche multiclasse, e i dadi vita per classe con tipo di dado, totale e residui. Il nome della classe accompagna il dado. Gli slot si configurano in **Incantesimi**, con righe allineate **Nr. slot** e **Utilizzati** per livello. Le modifiche rimangono in bozza fino a **Salva**; nella visualizzazione risorse e dadi vita sono consultabili senza modifica.

Le risorse ricevute da Hero sono riconoscibili e vengono sostituite dai successivi aggiornamenti della scheda. **Conserva sempre** è disponibile soltanto per le risorse create sul Mac: permette di mantenerle durante l'importazione da Hero. Un import esplicito allinea anche i valori Live del PG associato, senza creare una nuova identità; una semplice riconnessione recupera invece gli invii in coda. Vedi [Collegamento con Hero](hero-sync.md).

I valori della scheda inizializzano nuove associazioni all'avventura, senza riscrivere automaticamente i contatori delle altre avventure. Per creare una scheda indipendente da una presenza, vedi [Luoghi](places.md).


## Effetti e formule nell'Attacco completo

In modalità **Tiro salvezza**, imposta sia la CD sia la caratteristica richiesta. Ogni danno può avere un testo **Effetto**, mostrato soltanto se compilato: è utile per descrivere effetti di incantesimi senza inventare automatismi.

Le formule accettano anche `*`, `/` e parentesi. Per dimezzare tutto il danno scrivi `(1d6+3)/2`, non `1d6+3/2`; il risultato viene arrotondato per difetto. Prima del tiro i dadi mostrano trattini, non un risultato già ottenuto. Nel combattimento la verifica contro CA compare soltanto per i bersagli selezionati dopo un tiro per colpire.
