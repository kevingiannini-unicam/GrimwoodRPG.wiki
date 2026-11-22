# Documentazione Tecnica — Grimwood: The Cursed Forest

**Corso:** Metodologie di Programmazione (A.A. 2025/26)  
**Package radice:** `it.unicam.cs.mpgc.rpg124913`  
**Stack tecnologico:** Java 17+, Gradle, Jackson Databind, Java Swing, JUnit 5

---

## Indice
1. [Panoramica e Funzionalità Implementate](#1-panoramica-e-funzionalità-implementate)
2. [Architettura e Responsabilità Macroscopiche](#2-architettura-e-responsabilità-macroscopiche)
3. [Catalogo delle Classi e Interfacce](#3-catalogo-delle-classi-e-interfacce)
4. [Organizzazione dei Dati e Persistenza](#4-organizzazione-dei-dati-e-persistenza)
5. [Estendibilità e Supporto Multipiattaforma](#5-estendibilità-e-supporto-multipiattaforma)
6. [Strategia di Testing](#6-strategia-di-testing)
7. [Dichiarazione dettagliata sull'uso di strumenti di AI](#7-dichiarazione-dettagliata-sulluso-di-strumenti-di-ai)

---

## 1. Panoramica e Funzionalità Implementate

*Grimwood: The Cursed Forest* è un Gioco di Ruolo (GDR) a turni ad ambientazione dark fantasy. Nella release corrente sono state implementate le seguenti funzionalità:

- **Esplorazione a Nodi:** Il mondo di gioco è modellato come una sequenza di nodi (`GrimNode`) dotati di descrizione atmosferica ed eventuali incontri ostili gestiti in modo sicuro tramite `Optional`.
- **Combattimento a Turni basato su Comandi:** Le azioni di combattimento (attacchi fisici e abilità di danno psicologico alla Sanità mentale) sono incapsulate come comandi eseguibili e risolvibili dal motore di gioco, inclusa la gestione automatica del contrattacco nemico e della sconfitta.
- **Gestione Parametri Vitali e Sanità:** Tracciamento rigoroso dei punti vita (HP) tramite componente dedicato con controllo dei limiti, affiancato dalla statistica `Sanity` tipica del genere dark fantasy.
- **Interfaccia Grafica Reattiva (Java Swing):** Finestra desktop a tema scuro con barra di telemetria in tempo reale, log narrativo degli eventi e pulsanti di controllo, aggiornata in modo asincrono sul *Swing Event Dispatch Thread (EDT)*.
- **Salvataggio e Ripristino dello Stato:** Persistenza su disco in formato JSON tramite libreria Jackson, che consente di salvare e ricaricare lo stato del cacciatore e la sua posizione nella foresta.

---

## 2. Architettura e Responsabilità Macroscopiche

L'applicativo adotta un'architettura **Event-Driven** affiancata ai principi **SOLID** e alla **Composizione rispetto all'Ereditarietà** (*Composition over Inheritance*). Il flusso di comunicazione è rigorosamente unidirezionale e disaccoppiato:

```text
+-------------------+      invoca comandi      +--------------------+
|   GrimwoodFrame   | -----------------------> |     GameEngine     |
|  (Swing UI / Obs) |                          | (Core Orchestrator)|
+-------------------+                          +--------------------+
          ^                                               |
          | notifica GameEvent                            | esegue GameAction
          |                                               v
+-------------------+                          +--------------------+
|  EventDispatcher  | <----------------------- |  Entities / Nodes  |
|   (Event Bus)     |      emette eventi       | (Domain & Vitality)|
+-------------------+                          +--------------------+
          |
          +---> [StorageGateway] ---> [JacksonStorageGateway] ---> grimwood_save.json
```

Le responsabilità architetturali sono suddivise in cinque domini indipendenti:
1. **Domain Model (`entities`):** Mantiene stato e invarianti delle entità di gioco senza conoscere né il motore né la UI.
2. **Action System (`engine.actions`):** Isola la logica delle singole mosse applicando il *Command Pattern*.
3. **Event Bus & Engine (`engine`, `engine.events`, `engine.exploration`):** Coordina i turni, gestisce la topologia dei nodi e propaga gli aggiornamenti tramite *Observer Pattern*.
4. **Persistence Layer (`storage`):** Gestisce la serializzazione e deserializzazione tramite *Memento/Snapshot Pattern* e astrazione di gateway.
5. **Presentation Layer (`ui`):** Ascolta gli eventi di gioco e traduce gli input grafici in invocazioni al motore, senza contenere alcuna logica di dominio.

---

## 3. Catalogo delle Classi e Interfacce

### Root Package (`it.unicam.cs.mpgc.rpg124913`)
| Tipo | Nome | Responsabilità |
| :--- | :--- | :--- |
| Class | `GrimwoodApp` | *Composition Root* dell'applicazione: istanzia le entità, costruisce la sequenza dei nodi, collega le dipendenze (`EventDispatcher`, `StorageGateway`) e avvia la GUI sul thread EDT. |

### Domain & Composition (`entities`, `entities.core`, `entities.components`)
| Tipo | Nome | Responsabilità |
| :--- | :--- | :--- |
| Interface | `GameEntity` | Contratto base che identifica qualsiasi elemento del mondo tramite `name()` e `description()`. |
| Interface | `DamageReceiver` | Segrega la capacità di subire danni e verificarne la vitalità (ISP), permettendo di creare anche ostacoli distruttibili non combattenti. |
| Interface | `DamageDealer` | Segrega la capacità offensiva (`damageOutput()`), consentendo la modellazione di trappole o pericoli ambientali non attaccabili. |
| Class | `Vitality` | Componente riutilizzabile (SRP) che incapsula la logica dei punti vita (`reduce`, `restore`, clamping tra `0` e `maxHealth`). Sostituisce l'ereditarietà di classe. |
| Class | `BeastHunter` | Protagonista giocabile. Compone `Vitality`, implementa le capacità di combattimento, gestisce la `Sanity` ed espone il factory method `restoreState(...)` per il ripristino da salvataggio. |
| Class | `Fiend` | Creatura ostile della foresta. Compone `Vitality` e modella le statistiche offensive e la classificazione del nemico. |

### Engine, Actions & Events (`engine`, `engine.actions`, `engine.events`, `engine.exploration`)
| Tipo | Nome | Responsabilità |
| :--- | :--- | :--- |
| Interface | `GameAction` | Contratto del *Command Pattern*: astrae qualsiasi azione eseguibile tra un iniziatore e un bersaglio, fornendo il messaggio di log associato. |
| Class | `PhysicalStrike` | Implementazione concreta di `GameAction` per gli attacchi fisici; verifica le capacità (`DamageDealer` / `DamageReceiver`) e applica il danno. |
| Class | `EldritchHorrorAction` | Implementazione specializzata di `GameAction` che riduce la sanità mentale del `BeastHunter`, dimostrando come gestire meccaniche specifiche senza alterare il motore. |
| Record | `GameEvent` | *Data carrier* immutabile (Java Record) contenente categoria (`type`) e payload narrativo (`message`) di ogni evento di gioco. |
| Interface | `EventListener` | Contratto dell'*Observer Pattern* per i componenti interessati a reagire agli eventi emessi dal motore. |
| Class | `EventDispatcher` | Bus centrale degli eventi: gestisce la sottoscrizione dei listener (`subscribe`) e la distribuzione dei `GameEvent` (`dispatch`). |
| Class | `GrimNode` | Rappresenta un luogo esplorabile della foresta con descrizione atmosferica e un incontro opzionale (`Optional<Fiend>`). |
| Class | `GameEngine` | Orchestratore del gameplay: gestisce gli spostamenti (`travelTo`) e la risoluzione dei turni (`processPlayerTurn`), notificando tutti i cambi di stato tramite `EventDispatcher`. |

### Persistence (`storage`)
| Tipo | Nome | Responsabilità |
| :--- | :--- | :--- |
| Record | `HunterSnapshot` | Oggetto immutabile (*Memento / DTO*) che fotografa i dati serializzabili della partita (statistiche del cacciatore e nome del nodo corrente). |
| Interface | `StorageGateway` | Astrazione (DIP) per le operazioni di scrittura (`persist`) e lettura (`retrieve`) basate su `java.nio.file.Path`. |
| Class | `JacksonStorageGateway` | Implementazione concreta basata su `ObjectMapper` di Jackson per la serializzazione JSON formattata su file locale. |

### User Interface (`ui`)
| Tipo | Nome | Responsabilità |
| :--- | :--- | :--- |
| Class | `GrimwoodFrame` | Finestra principale Swing. Implementa `EventListener` per aggiornare in modo reattivo il log e la barra di stato, delegando ogni comando utente al `GameEngine` e allo `StorageGateway`. |

---

## 4. Organizzazione dei Dati e Persistenza

Per impedire che la libreria di serializzazione contamini il modello di dominio con annotazioni o costruttori vuoti, lo stato di gioco non viene serializzato direttamente a partire da `BeastHunter`.

Il meccanismo segue tre fasi:
1. **Acquisizione dello Snapshot:** Al salvataggio, lo stato vitale del personaggio e il nodo corrente vengono estratti in un `HunterSnapshot` (Java `record` immutabile).
2. **Serializzazione tramite Gateway:** `StorageGateway` astrae il supporto di memorizzazione. L'implementazione `JacksonStorageGateway` converte il record in un file JSON leggibile (`grimwood_save.json`).
3. **Ricostruzione Incapsulata:** In fase di caricamento, Jackson deserializza il file in un `HunterSnapshot` e il metodo factory `BeastHunter.restoreState(...)` ricrea l'entità di dominio preservando tutti i vincoli interni di `Vitality`.

Sostituire il file locale con un database relazionale (es. SQLite) o un servizio remoto richiede unicamente una nuova implementazione di `StorageGateway`, senza alcuna modifica al motore o alle entità.

---

## 5. Estendibilità e Supporto Multipiattaforma

L'architettura è stata progettata fin dall'inizio per facilitare l'evoluzione del progetto:

- **Nuove Interfacce e Dispositivi (Web, Mobile, CLI):** Il `GameEngine` non ha alcun riferimento a Swing. Per realizzare un client web (es. REST/WebSocket), un'app mobile o un'interfaccia a riga di comando è sufficiente creare un componente che implementi `EventListener` e si registri sull'`EventDispatcher`.
- **Nuove Abilità, Incantesimi e Oggetti:** Grazie al *Command Pattern* (`GameAction`), aggiungere cure, incantesimi o abilità difensive equivale a creare nuove classi che implementano `GameAction` (Principio Open/Closed), senza modificare `GameEngine`.
- **Nuove Entità Ambientali:** L'uso della composizione (`Vitality`) e di interfacce segregate (`DamageReceiver`, `DamageDealer`) permette di introdurre elementi come porte distruttibili o trappole velenose combinando solo i comportamenti necessari.
- **Topologie di Mappa Complesse:** `GrimNode` può essere facilmente esteso per supportare grafi non lineari (bivi, porte chiuse o generazione procedurale) mantenendo invariato il contratto di `travelTo`.

---

## 6. Strategia di Testing

La verifica della correttezza è affidata a una suite di test automatizzati con **JUnit 5** eseguita automaticamente da `./gradlew build`:
- `EntitiesTest`: Verifica tramite classi `@Nested` i vincoli di integrità di `Vitality` (clamping e valori negativi) e della sanità di `BeastHunter`.
- `GameEngineTest`: Utilizza un listener lambda in memoria collegato all'`EventDispatcher` per verificare l'emissione degli eventi di esplorazione, combattimento, contrattacco e l'esecuzione di `PhysicalStrike` ed `EldritchHorrorAction`.
- `JacksonStorageGatewayTest`: Sfrutta `@TempDir` di JUnit per testare l'intero ciclo di scrittura/lettura JSON su file temporaneo e la fedele ricostruzione di `BeastHunter`.

---

## 7. Dichiarazione dettagliata sull'uso di strumenti di AI

Nel rispetto della trasparenza accademica, si dichiara l'utilizzo di strumenti di Intelligenza Artificiale generativa (LLM) con ruolo di supporto metodologico e revisione tecnica:

- **Scopo dell'utilizzo:**
  - Confronto sulle alternative architetturali (scelta dell'approccio *Event-Driven* con *Observer Pattern* e *Composition over Inheritance* rispetto a gerarchie di classi rigide).
  - Revisione critica del rispetto dei principi SOLID e individuazione di possibili miglioramenti nell'incapsulamento (es. introduzione del record `HunterSnapshot` e del factory method `restoreState`).
  - Supporto nella stesura dei commenti Javadoc tecnici in lingua inglese e nella configurazione delle dipendenze Jackson/JUnit in Gradle.
- **Contributo dello studente:** La definizione del dominio dark fantasy, la struttura dei package, l'implementazione, la verifica tramite test unitari e il controllo versione su GitHub sono stati guidati, validati e integrati direttamente dallo studente.