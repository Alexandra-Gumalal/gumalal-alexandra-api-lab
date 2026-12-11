DOMANDE:
1. A che cosa serve provideHttpClient() e in quale file si scrive?
2. Perché getFact() restituisce un Observable<CatFact> e non direttamente un CatFact ? In quale
momento parte davvero la richiesta?
3. Perché fatto , loading ed errore sono signal? Che cosa rischieresti usando proprietà semplici?
4. Descrivi la richiesta a catfact.ninja vista nella scheda Network: metodo, stato, Content-Type , durata.
Che cosa è cambiato in modalità Offline e che cosa significa lo stato 0 ?
5. Perché ng g environments crea due file? Quale usa ng serve e quale ng build ?
6. Perché i due file di environment sono nel .gitignore e environment.example.ts no? Che cosa deve fare
chi clona il tuo repository per avviare l’app?
7. Che cosa fa HttpParams e perché si scrive params = params.set(...) invece di params.set(...) ?
8. Quali codici di stato gestisce la pagina NASA e quale situazione corrisponde a ciascuno?
9. Perché a scuola la DEMO_KEY si esaurisce molto prima che a casa?
10. La tua chiave è fuori da GitHub ma visibile nella scheda Network. È un problema? In quali casi sì e come si
risolve?

RISPOSTE:
1. Il ProvideHttpClient serve a iniettare il servizio HttpClient(rendendolo disponibile) e si scrive in app.config.ts dentro i providers
2. Il getFact resistuisce un observable perchè le richieste HTTP sono asincrone. La richiesta parte solo quando viene usato il metodo subscribe
3. Fatto, loading ed errore sono signal, qundi componenti reattivi, ogni volta che il valore cambia invece che modificare l'intera pagina, cambierà solo la parte interessata. Usando proprietà semplici si rischia che eventuali aggiornamenti/cambiamenti non vengano applicati 
4. Il metodo è GET, con stato 200 (indica che tutto è andato a buon fine), Content Type: application json. Nello stato offline la richiesta fallisce pk non riesce a raggiungere il server. Lo stato 0 indica l'assenza di connessione
5. ng g environments crea due file per separare l'ambiente di sviluppo e l'ambiente di produzione. Ng serve usa l'ambiente di sviluppo tramite environment.development.ts, mentre ng build viene usato nell'ambiente di produzione tramite environment.ts
6. I file environments sono in git.ignore pk contengono dati privati dell'ambiente locale (es Chiave API). Environment.example.ts non è ignorato pk non ha dati sensibili. Chi clona il repository deve copiare environment.example.ts creando src/environments/environment.ts e inserire le proprie chiavi
7. HttpParams gestisce i parametri di una richiesa HTTP e si scrive params = params.set(...) pk HttpParams in se non si può modificare, il .set() modifica una nuova istanza di params
8. In nasa.ts: private messaggioErrore(err: HttpErrorResponse): string {
    switch (err.status) {
      case 0:
        return 'Nessuna risposta dal server: controlla la connessione.';
      case 400:
        return 'Data non valida: scegli un giorno tra il 16 giugno 1995 e oggi.';
      case 403:
        return 'Chiave API non valida: controlla nasakey nei file di environment.';
      case 404:
        return 'Nessuna foto per questa data: forse non è ancora stata pubblicata.';
      case 429:
        return 'Troppe richieste: hai superato il limite della chiave. Riprova più tardi.';
      default:
        return `Errore ${err.status}: ${err.message}`;
    }
  }
9. Perchè a scuola ci sono molti studenti che mandano richieste chensi sommano
10. La chiave è visibile nella scheda Network pk il browser deve inviarla nella richiesta. E' un problema quando si tratta di dati privati visto che sono accessibili. Per risolvere ciò possiamo usare chiavi con restrizioni o usando un proxy server