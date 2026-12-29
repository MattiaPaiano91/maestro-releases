## 2026-12-29 — Versione 3.0.0: IDE, mobile e continuità delle Aule

- Nuovo pannello multipagina per Aule, Explorer, Git, ricerca nel codice, Memoria e note di progetto. Le ricerche aggiornano i risultati durante la digitazione; i file si aprono nell’editor Monaco con icone locali per tipo di file.
- Git Diff confronta i file completi con righe aggiunte e rimosse evidenziate. Le schede nascoste non si sovrappongono alla chat. Il pulsante AI di Git genera il messaggio del commit con Codex, usando il diff in stage o tutte le modifiche secondo la casella selezionata. La generazione usa la quota Codex, lavora in sola lettura e lascia il testo modificabile; il commit resta un’azione separata. Disponibili anche fetch, pull e push.
- Titoli delle Aule persistenti tra sessioni e cambi di agente. Le note appartengono al progetto, sono condivise tra le sessioni dell’Aula e restano disponibili dopo la sua eliminazione.
- Terminale remoto con profili di shell e modalità nativa della VPS, configurabile dall’amministratore. L’isolamento resta disponibile. Le sessioni chiuse possono essere riaperte con Riconnetti.
- Su mobile la navigazione passa da Progetti ad Aule e infine all’IDE, con breadcrumb, pulsante Indietro e strumenti a scomparsa. Composer a icone, finestre per modello e sforzo, quote in primo piano e safe area per l’app Chrome installata.
- Ripresa della connessione al ritorno nell’app usando l’identità del dispositivo già salvata. Rinnovo della sessione senza autenticazioni concorrenti o eventi tardivi di socket precedenti.
- Messaggi brevi per i limiti di utilizzo, composer ridimensionabile, note leggibili anche su laptop e data/menu delle Aule affiancati. Notifiche applicative rimosse anche dal database.

Il server deve essere aggiornato insieme al client. Le migrazioni SQLite si applicano automaticamente all’avvio. Il recupero dopo il blocco fisico dello schermo richiede ancora una prova sul telefono reale; la sospensione del browser può chiudere una shell PTY.

[Scarica Maestro per Windows](https://github.com/MattiaPaiano91/maestro-releases/releases/tag/v3.0.0)

Source-Commit: e248359445f1f53d272bab81f10046f2485e6e94
