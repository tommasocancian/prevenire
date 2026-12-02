<p align="center">
  <img src="assets/icon-only.png" width="120" alt="Icona di Prevenire">
</p>

# Prevenire

Promemoria semplice per pillole, gocce, integratori e farmaci, pensato per essere facile da usare e da leggere.
L'ho creata per provare a costruire un'app Android completa: è gratuita, senza account, senza pubblicità e senza internet, e tutto resta sul telefono.

Il logo è un'orchidea e il colore principale è il rosso, ma si può cambiare tutto (vedi [Personalizzare](#personalizzare)).

> **Attenzione:** Prevenire è un semplice promemoria, non un dispositivo medico. Non sostituisce il parere del medico
> e non garantisce che una notifica arrivi sempre: il risparmio energetico di alcuni telefoni può ritardarle o bloccarle.

<p align="center">
  <img src="assets/screenshots/oggi.png" width="220" alt="Schermata Oggi">
  <img src="assets/screenshots/calendario.png" width="220" alt="Calendario">
  <img src="assets/screenshots/promemoria.png" width="220" alt="Promemoria">
</p>

## Cosa fa

- **Oggi**: l'elenco di ciò che c'è da prendere, con il pulsante "L'ho preso" e il conteggio della giornata.
- **Sposta solo per oggi**: come "Posticipa" di Google Calendar, sposta una dose più avanti solo per oggi senza cambiare il promemoria di sempre.
- **Calendario**: un pallino per ogni promemoria in ogni giorno (pieno = preso, mezzo = in parte, vuoto = non preso). Toccando un giorno passato si può segnare ciò che ci si era dimenticati di spuntare.
- **Promemoria**: più voci al giorno, con nome, dose o note, più orari (sempre in 24 ore), ripetizione con "Ripeti ogni N giorni / settimane / mesi / anni" (ad esempio una volta al mese o ogni due settimane, scegliendo i giorni), data di inizio e di fine. Scorrendo una voce verso sinistra compaiono *Modifica* ed *Elimina*.
- **Colore per ogni promemoria** (6 colori morbidi) e tema chiaro, scuro o automatico, con colori poco abbaglianti.
- Se una dose è già stata segnata come presa prima dell'orario, la notifica di quel giorno non suona.
- Se non segni la dose come presa, la notifica si ripete dopo 30 e dopo 60 minuti (si può disattivare per ogni promemoria). Appena la segni come presa, i solleciti non suonano più.
- Le notifiche arrivano anche a schermo spento e sugli smartband collegati al telefono (se la loro app inoltra le notifiche).

## Installare l'app (solo Android)

1. Vai nella sezione **Releases** di questo repository e scarica `app-debug.apk`.
2. Aprilo dal telefono (ad esempio da **File → Download**) e consenti l'installazione da questa fonte.
   Se Google Play Protect avvisa che l'app non è verificata, scegli *Installa comunque*: è una versione di prova non firmata. Sui Samsung recenti può servire spegnere per un momento *Auto Blocker*.
3. Alla prima apertura accetta le notifiche e, se compare, il permesso per **Sveglie e promemoria**.
4. Imposta la batteria su **Senza restrizioni**: *Impostazioni → App → Prevenire → Batteria*.
   Sui telefoni Huawei, Xiaomi, Oppo e simili serve anche abilitare l'avvio automatico e l'esecuzione in background, altrimenti le notifiche possono non arrivare a schermo spento.
5. Fai una prova con un promemoria a 2-3 minuti da ora, con lo schermo bloccato.

I dati (promemoria e spunte) sono salvati solo sul telefono: se disinstalli l'app, si perdono.

## Costruire l'app da soli

Servono [Node.js](https://nodejs.org) (versione LTS) e [Android Studio](https://developer.android.com/studio).

```bash
npm install
npx cap sync android
npx cap open android
```

Poi, in Android Studio, attendi la sincronizzazione di Gradle e scegli
**Build → Generate App Bundles or APKs → Generate APKs**. L'APK si trova in
`android/app/build/outputs/apk/debug/app-debug.apk`.

L'app è una pagina web (`www/index.html`, un unico file con HTML, CSS e JavaScript) impacchettata con [Capacitor](https://capacitorjs.com).
Le notifiche usano il plugin `@capacitor/local-notifications`. Per provare solo la grafica puoi aprire `www/index.html` nel browser: le notifiche funzionano solo nell'app Android.

Dopo ogni modifica a `www/index.html` esegui `npx cap sync android` e rifai l'APK. Installandolo sopra quello vecchio, i dati restano.

## Personalizzare

**Nome dell'app.** In Android Studio apri `app/res/values/strings.xml` e cambia il testo di `app_name` e `title_activity_main`.
Facoltativo: cambia anche `appName` in `capacitor.config.json`.

**Logo.** Sostituisci i tre file in `assets/` (`icon-only.png`, `icon-foreground.png`, `icon-background.png`, tutti 1024×1024 px), poi:

```bash
npx capacitor-assets generate --android
```

Il logo in primo piano (`icon-foreground.png`) deve restare nella parte centrale dell'immagine, perché Android ritaglia i bordi.

**Colori.** In `www/index.html`, all'inizio, le variabili `:root` definiscono il tema chiaro (`--rosso`, `--pieno`, `--carta`, `--testa`, ...) e `[data-tema=scuro]` il tema scuro.
I colori tra cui si sceglie nei promemoria sono nella lista `COLORI` (con i nomi in `CNOMI`).

**Dimensione del testo.** In `www/index.html`, la regola `body{font:20px/1.35 ...}` imposta la dimensione di base: aumentala per rendere tutto più grande.

**Identificativo dell'app.** L'app si chiama a livello di sistema `it.cancio.promemoria`. Per uso personale non serve cambiarlo.
Se vuoi pubblicare una tua versione, cambialo in `capacitor.config.json`, in `android/app/build.gradle` (`applicationId` e `namespace`) e nel percorso del package di `MainActivity`.

## Limiti noti

- Solo Android. Non c'è una versione per iPhone (su iPhone esistono già i Promemoria di Apple).
- Se il telefono mette l'app in sospensione, le notifiche possono arrivare in ritardo o non arrivare: controlla le impostazioni della batteria.
- Se elimini un promemoria, sparisce anche dal suo storico nel calendario. Se ne cambi giorni o orari, i giorni passati si ricalcolano con le impostazioni nuove.
- Non c'è nessun backup dei dati.

## Licenza

[MIT](LICENSE): puoi usare, modificare e ridistribuire l'app liberamente, anche per uso personale o regalarla a qualcuno.
