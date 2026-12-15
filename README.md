# Loto Calendario - Release 4.0 (Aptoide Edition)

**Ultimo aggiornamento:** 14 Dicembre 2026  
**Build / Versione:** `4.0` (`versionCode 4`)  
**Metriche di sviluppo:** 615 giorni lavorati — 5526 ore lavorate

---

## 📌 Descrizione Generale

**Loto Calendario** è un'applicazione avanzata personalizzabile, progettata per gestire appuntamenti, impegni, attività lavorative, scolastiche e note. L'applicazione è progettata per garantire efficienza e rapidità nell'uso pratico e offre un'interfaccia utente nativa ottimizzata per schermi di varie dimensioni (smartphone e tablet).

---

## 🔒 Informativa sulla Privacy e Gestione dei Dati (`loto-calendario-privacy`)

**Ultimo aggiornamento:** 14 Dicembre 2026

La presente informativa descrive le modalità di gestione dell'applicazione **LotoCalendario** in merito alla privacy e al trattamento dei dati degli utenti:

1. **Raccolta dei Dati Personali: L'applicazione NON raccoglie, NON memorizza, NON registra e NON trasmette alcun dato personale dell'utente verso server esterni, cloud di terze parti o soggetti terzi.

2. **Condivisione con Terze Parti: Nessun dato dell'utente viene venduto, ceduto o condiviso con servizi analitici o pubblicitari di terze parti.

3. **Gestione dei Dati Locali e Selezione File: L'applicazione memorizza le informazioni riguardanti incarichi, appuntamenti o note inserite dall'utente esclusivamente in locale nella directory interna dell'app. Quando l'utente sceglie di aprire un file esterno per portarlo dentro o di esportare/salvare con nome all'esterno tramite la procedura guidata, l'operazione passa attraverso i meccanismi standard del sistema Android (come il file manager di sistema), senza richiedere permessi estesi di memoria o il vecchio file manager integrato.

4. **Sicurezza: Poiché gli incarichi creati dall'utente sono salvati in locale all'interno dell'applicazione, i dati restano protetti dalle politiche di isolamento del sistema operativo Android.

---

## 🛡️ Dettaglio Permessi e Dichiarazioni (`AndroidManifest.xml`)

Per garantire trasparenza in fase di revisione, di seguito è riportato l'elenco effettivo delle autorizzazioni e dichiarazioni presenti nell'`AndroidManifest.xml` della versione `4.0`:

1. **Connettività e Browser (`INTERNET`, `<queries>` con `ACTION_VIEW` / `BROWSABLE` / `https`)**
   - **Scopo:** Apertura della documentazione e supporto utente online (Guida Online).
   - **Utilizzo:** Permette di aprire in modo sicuro il browser predefinito di sistema tramite `Intent` quando l'utente sceglie l'opzione di guida online. L'applicazione non utilizza la rete per inviare dati personali o telemetria.
2. **Rimozione vecchie autorizzazioni di archiviazione / USB:**
   - Nella versione `4.0` non sono più dichiarate `MANAGE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE` né `USB_PERMISSION`, in quanto il vecchio modulo di file manager integrato è stato eliminato e non viene più utilizzato.

---

## ⌛ Changelog e Storico Aggiornamenti

1. **Release 4.0 (`versionCode 4` — 14 Dicembre 2026):**
   - Nuovo namespace/package `loto.calendario.bauletto.lotocalendario` e allineamento dei metadati nel manifest (`LAST_UPDATED`, `WORKED_DAYS`, `WORKED_HOURS`, `BUILD_VERSION`).
   - Completamento e rifinitura del flusso **Salva con nome** collegato alla procedura guidata di creazione appuntamento, con passaggio dati pulito verso l'editor e rilascio/pulizia della memoria a fine operazione.
   - Rimozione delle autorizzazioni di memoria/storage non più necessarie (`MANAGE_EXTERNAL_STORAGE`, `READ_EXTERNAL_STORAGE`, `WRITE_EXTERNAL_STORAGE`, `USB_PERMISSION`) ed eliminazione del vecchio file manager proprietario.
   - Bonifica dei log superflui e preparazione del pacchetto per la revisione su Aptoide.
2. **Release precedenti (storico):**
   - Rimozione della richiesta di permesso `com.android.vending.BILLING` dalle release precedenti e inserimento del dialog per l'accesso alla guida interna ed esterna.
   - Pulizia di riferimenti obsoleti, rimozione di log di debug superflui e ottimizzazioni visive e di navigazione dell'interfaccia.

---

*Documentazione e specifiche tecniche aggiornate in conformità con il rilascio della **Versione 4.0** (`versionCode 4`) del pacchetto software **Loto Calendario**.*

