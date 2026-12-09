## 2026-12-09 — Versione 2.1.9: cambio agente e pipeline

- Il cambio agente non trasferisce il modello del provider precedente alla nuova sessione.
- I modelli vengono ricaricati per la sessione selezionata; le risposte obsolete non sostituiscono il catalogo attivo.
- Lo storico delle altre sessioni dell'Aula viene caricato in parallelo, senza bloccare la chat attiva. Le risposte tardive di un'altra Aula vengono scartate.
- Corretta la formattazione Rust che bloccava la pipeline della versione 2.1.8.

[Scarica Maestro per Windows](https://github.com/MattiaPaiano91/maestro-releases/releases/tag/v2.1.9)

Source-Commit: 87f1ac6ca190796c4066d33ee2f2de318dd4d0a2
