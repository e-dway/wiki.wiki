# Standards

I nuovi framework di sviluppo frontend permettono di riutilizzare i componenti scritti. Grazie a questa funzionalità, ritengo sia necessario creare una libreria di commons (componenti base riutilizzabili, di seguito gli esempi) in modo da garantire un'esperienza consistente all'utente.

Personalmente, per una formazione per il frontend, giro sempre i Design Principles che Microsoft ha creato per la sua libreria di Fluent UI 2 (applicabili a tutti i frontend).

## Design Principles - Fluent 2 Design System

### Errori
In caso di errore, è necessario presentare all'utente un Toast o comunque una notifica a scomparsa, permettendo sempre di poter riprovare l'azione. Non bisogna mai bloccare l’interfaccia in caso di errore.

### Bottoni

#### Stati e Visibilità
Il bottone è ciò che permette all'utente di interagire con l’interfaccia. Pertanto, lo stato del bottone deve rispecchiare l’intero stato del sistema. Ecco alcuni esempi:

- Quando un'azione è effettuabile, il bottone deve essere disponibile.
- Quando l’azione è in corso, il bottone deve essere disabilitato in attesa del risultato, e l’utente deve essere notificato del caricamento in corso (vedi la sezione "Caricamenti").
- Quando un'azione non è effettuabile, è necessario nascondere o disabilitare il bottone. Ci sono diverse scuole di pensiero riguardo a questa scelta, e la modalità varia in base al caso specifico. Personalmente, nasconderei il bottone solo se il ruolo dell’utente non ne permette l’uso.

#### Colori
Il colore del bottone è importante perché aiuta l’utente a comprendere come "proseguire" nell’interfaccia. 

I colori in genere sono:
- Primary
- Secondary
- Tertiary (a volte)
- Success
- Warning
- Error

Le azioni principali nelle pagine, come quelle che azionano una navigazione o l’apertura di un popup, dovrebbero essere colorate con il colore **primary** (es. "Prosegui", "Indietro"), mentre le azioni di supporto dovrebbero essere colorate con il colore **secondary** (es. "Modifica", "Copia", "Inoltra", ecc.).

Per maggiori dettagli, consulta la documentazione di Microsoft per Fluent UI 2: [Color - Fluent 2 Design System](https://www.microsoft.com/design/fluent/).

### Chiamate all'API
Le chiamate all'API devono essere limitate ai dati visibili nell’interfaccia o ai dati necessari per il proseguimento della navigazione (es. ID oggetto). Questo aiuta a ridurre lo spreco di risorse nel sistema.

### Caricamenti
Durante i caricamenti dei dati da visualizzare in un'interfaccia, è buona pratica informare l'utente che c’è un caricamento in corso. Generalmente, si utilizzano degli **spinners** o degli **skeletons**.

Preferisco gli **Skeletons** perché hanno un effetto più moderno e danno già un'idea dell’interfaccia che l’utente sta per visualizzare.

Per un esempio, puoi usare il [ngx-skeleton-loader](https://www.npmjs.com/package/ngx-skeleton-loader).

### Paginazione e Infinite Scrolling
I due principali metodi di visualizzazione dei dati sono:
1. **Paginazione a tabella**
2. **Infinite scroll verticale**

Oggi, la maggior parte degli applicativi implementa lo scroll verticale, soprattutto con l’avvento degli smartphone. Personalmente, ritengo che lo scroll verticale sia più funzionale e completo. Inoltre, in caso di bisogno di rivedere i risultati precedenti, non è necessario ricaricare i dati, poiché rimangono in memoria.

Per maggiori dettagli, leggi: [What is Infinite Scrolling? | IxDF](https://www.interaction-design.org/literature/topics/infinite-scrolling).

Una tecnica comune consiste nel caricare inizialmente 25 risultati e, quando l'utente si avvicina al 20° risultato, fare una chiamata all'API per recuperare i dati dal 25° al 35° e aggiungerli alla lista.

### Campi di ricerca - SearchBars
Se in un'applicazione è presente una **SearchBar**, nei frontend moderni il bottone di ricerca è spesso facoltativo. Si predilige invece l'uso del **debounce**, che aiuta a mantenere un buon bilanciamento tra automatismo e sforzo sull'API.

Per un esempio, consulta la documentazione: [DebounceTime & Debounce in Angular - TekTutorialsHub](https://www.tektutorialshub.com).

Un esempio di implementazione è disponibile su [React App](https://reactjs.org).
