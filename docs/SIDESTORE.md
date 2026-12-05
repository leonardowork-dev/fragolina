# SideStore: installare, rinnovare e aggiornare Fragolina dal telefono

Verificato sul web il 05/12/2026 (fonti in fondo). Dove una fonte non basta c'è scritto **NON VERIFICATO**.
Voci di menu: **IT** = iPhone di Leonardo (iPhone X, iOS 16.7, in italiano). **EN** = iPhone di Nikole (iOS recente, in inglese).

**In breve:** il PC serve **una volta per telefono** (per mettere SideStore). Poi rinnovo e aggiornamenti si fanno dal telefono, su **qualsiasi Wi-Fi** (casa, amici, hotel: non serve quella di casa). Con i **dati mobili non funziona**.

---

## 0. Cosa serve (una volta)
- **PC Windows 64 bit** con **iTunes** (meglio dal sito Apple: https://www.apple.com/it/itunes/) e **iloader** (già installato sul PC di Leonardo; se manca: https://github.com/nab138/iloader/releases → file `.msi` → doppio clic → Avanti fino a Fine).
- Il **cavo** del telefono.
- L'**Apple ID** di quel telefono (lo stesso usato con Sideloadly; meglio un Apple ID secondario). Attenzione: maiuscole e minuscole contano.
- Sul telefono, dall'App Store: **LocalDevVPN** (gratis, iOS 14 o più nuovo).
- SideStore funziona su iOS 16.0–17.7.7 e su iOS 18 e successivi: vanno bene **tutti e due** i telefoni.

## 1. Prima di tutto: il codice di recupero (su OGNI telefono)
Passare da Sideloadly a SideStore di solito installa **sopra** l'app che c'è già (i dati restano). Ma se compare una **seconda** icona di Fragolina, quella nuova parte vuota. Il codice di recupero ti riporta al tuo posto (coppia, pet, ricordi sono sul server).
1. Apri Fragolina → **Noi** → **Codice di recupero** → **Crea il codice**.
2. **Copialo subito** nelle Note del telefono. Vale 14 giorni, una volta sola.
3. Nikole fa lo stesso sul suo telefono (ognuno ha il suo codice).

## 2. Installare SideStore (PC + cavo, una volta per telefono)
Fai tutto su un telefono, poi ripeti per l'altro.

**Sul PC**
1. Collega il telefono al PC col cavo. Sbloccalo. Se chiede "Autorizzare questo computer?" / "Trust This Computer?" → **Autorizza** / **Trust** e scrivi il codice del telefono.
2. Apri **iloader** (menu Start → scrivi `iloader` → Invio).
3. Accedi con l'**Apple ID di quel telefono** (Leonardo il suo, Nikole il suo).
4. Scegli il telefono nella lista → **Install SideStore (Stable)**. Aspetta che finisca. Puoi staccare il cavo.

**Sul telefono**
| Passo | iPhone di Leonardo (IT) | iPhone di Nikole (EN) |
|---|---|---|
| a. Fidati dello sviluppatore | Impostazioni → Generali → **VPN e gestione dispositivo** → sotto "App sviluppatore" tocca la tua email → **Autorizza** | Settings → General → **VPN & Device Management** → under "Developer App" tap the email → **Trust** (o **Allow & Restart**) |
| b. Modalità sviluppatore (se non è già attiva) | Impostazioni → **Privacy e sicurezza** → in fondo **Modalità sviluppatore** → attiva → **Riavvia** → dopo il riavvio **Attiva** | Settings → **Privacy & Security** → at the bottom **Developer Mode** → on → **Restart** → after restart **Turn On** (già fatto) |
| c. VPN | Apri **LocalDevVPN** → **Connect**. Se chiede "Consenti configurazioni VPN" → **Consenti** + codice | Open **LocalDevVPN** → **Connect**. If asked "Allow VPN Configurations" → **Allow** + passcode |
| d. SideStore | Apri **SideStore** → accedi con lo **stesso Apple ID** di iloader | Open **SideStore** → sign in with the **same Apple ID** used in iloader |
| e. Primo rinnovo | SideStore → **My Apps** → tocca **7 DAYS** accanto a **SideStore**. Se chiede di revocare/creare un certificato → sì. SideStore si chiude e torna dopo qualche secondo | Same: **My Apps** → tap **7 DAYS** next to **SideStore** → accept revoke/new certificate |

Importante (dalla FAQ): **prima di installare Fragolina, fai il passo "e"** (rinnova SideStore da solo). Serve a fargli usare il suo gruppo di app.

## 3. Mettere Fragolina dentro SideStore (una volta per telefono)
1. Sul telefono apri **Safari** e vai a: `https://github.com/leonardowork-dev/fragolina/releases/tag/latest-build`
2. Sotto "Assets" tocca **Fragolina.ipa** → **Scarica** / **Download**.
3. **LocalDevVPN** acceso (Connect). Apri **SideStore** → **My Apps** → **+** in alto a sinistra → **Download** / **Downloads** → **Fragolina.ipa**.
4. **NON cancellare** la Fragolina vecchia prima: SideStore installa sopra e i dati restano (FAQ di SideStore).
5. Se chiede cosa fare con l'**estensione** (il widget): scegli **Keep** / tienila. Senza estensione niente widget.
6. Apri Fragolina:
   - **Vedi i tuoi dati?** Fatto.
   - **Riparte da zero, o vedi due icone di Fragolina?** Nella nuova: **Noi** → **Ho un codice di recupero** → scrivi il codice del punto 1 → **Riprendi il mio posto**. Poi togli la vecchia: tieni premuta l'icona → **Rimuovi app** → **Elimina app** (EN: **Remove App** → **Delete App**).
7. **Widget:** controlla che si aggiornino (cambia l'umore e guarda il widget). Se un widget mostra la fragola che dorme: toglilo e rimettilo (tieni premuto sul widget → **Rimuovi widget**; poi tieni premuto su uno spazio vuoto → **+** → **Fragolina**). Se dorme ancora, scrivi a Claude "il widget dorme dopo SideStore".

**Limiti dell'Apple ID gratuito:** 3 app attive per telefono (SideStore + Fragolina = 2; LocalDevVPN viene dall'App Store e non conta) e 10 "app diverse" (App ID) a settimana. Non installare altre app con SideStore.

## 4. Rinnovo a mano (30 secondi, entro i 7 giorni)
In Noi e in Home Fragolina dice quando scade. Fallo ogni 5-6 giorni, o quando SideStore avvisa.
1. **Wi-Fi** acceso (qualsiasi rete).
2. **LocalDevVPN** → **Connect**.
3. **SideStore** → **My Apps** → in alto **Refresh All** (rinnova SideStore **e** Fragolina insieme). Aspetta che i contatori tornino a **7 DAYS**.
4. Puoi disconnettere la VPN.

## 5. Rinnovo automatico ogni giorno (Comandi rapidi / Shortcuts)
Funziona bene ma **non è garantito** (Wi-Fi spento, telefono bloccato, server lenti). Tieni comunque d'occhio la scadenza in Noi.
Prima, **una volta**: apri SideStore e fai un rinnovo a mano (punto 4), così compaiono le sue azioni in Comandi rapidi.

**iPhone di Leonardo (iOS 16, italiano)**
1. Apri l'app **Comandi rapidi** → in basso **Automazione** → **Crea automazione personale** (o **+** in alto a destra).
2. **Ora del giorno** → scegli **21:30** → **Ripeti: Ogni giorno** → **Avanti**.
3. **Aggiungi azione** → cerca `VPN` → **Imposta VPN** → tocca "Attiva/Disattiva" e scegli **Connetti**, poi tocca "VPN" e scegli **LocalDevVPN**.
4. **+** (cerca) → `Attendi` → **Attendi** → **5** secondi.
5. **+** → cerca `SideStore` → **Refresh All Apps** (se ne vedi due, prendi la prima; se l'automazione non rinnova, prova l'altra).
6. **+** → **Attendi** → **90** secondi.
7. **+** → **Imposta VPN** → **Disconnetti** → **LocalDevVPN**.
8. **Avanti** → spegni **Chiedi prima di eseguire** → **Non chiedere** → **Fine**.
9. Prova subito: tocca l'automazione → in alto a destra ▶︎ (oppure metti l'ora tra 2 minuti e aspetta). Se chiede permessi → **Consenti sempre**. Poi rimetti 21:30.

**iPhone di Nikole (iOS recente, inglese)**
1. Open **Shortcuts** → **Automation** (bottom) → **+** (top right) → **Time of Day**.
2. Set **9:30 PM** → **Daily** → select **Run Immediately** (not "Run After Confirmation") → **Next** → **New Blank Automation**.
3. **Add Action** → search `VPN` → **Set VPN** → tap the first blue word and pick **Connect**, then pick **LocalDevVPN**.
4. Search `Wait` → **Wait** → **5** seconds.
5. Search `SideStore` → **Refresh All Apps** (if there are two, use the first; if nothing refreshes, try the other one).
6. **Wait** → **90** seconds.
7. **Set VPN** → **Disconnect** → **LocalDevVPN**.
8. **Done**. Test it once (tap the automation → ▶︎ or set the time 2 minutes ahead). If asked for permission → **Always Allow**. Then set it back to 9:30 PM.

Perché 21:30: di solito il telefono è a casa sul Wi-Fi e acceso. Se la sera non siete sul Wi-Fi, scegli un'altra ora. Se a volte compare "Operazione troppo lunga" / "The operation took too long", di solito il rinnovo è riuscito lo stesso: guarda i giorni in SideStore. Se la VPN resta accesa, non fa danni (resta sul telefono, non tocca internet).
Se non vedi **LocalDevVPN** in "Imposta VPN": apri LocalDevVPN, fai Connect una volta e riprova. In alternativa usa le azioni di LocalDevVPN stessa (cerca `LocalDevVPN` invece di `VPN`: ha un'azione per avviarla e una per fermarla).

## 6. Se vi dimenticate e passano i 7 giorni
- **Non si perde niente.** Fragolina e SideStore smettono solo di **aprirsi**; i dati restano sul telefono, e coppia/pet/ricordi sono comunque sul server.
- **Se SideStore si apre ancora** (lui scade dopo, o è stato rinnovato da solo): LocalDevVPN → Connect → SideStore → My Apps → **Refresh All**. Fatto, niente PC.
- **Se SideStore NON si apre più** (scaduto anche lui): serve **di nuovo il PC e il cavo, una volta**. Rifai solo il **punto 2** (iloader → Install SideStore (Stable)) **senza cancellare niente** dal telefono, poi LocalDevVPN → SideStore → My Apps → **Refresh All**. Fragolina riparte con i suoi dati.
  - Se dopo la reinstallazione SideStore non elenca più Fragolina: rifai il **punto 3** (scarica l'IPA e **+**): installa sopra, i dati restano. Se proprio riparte vuota, usa il codice di recupero (Noi → Ho un codice di recupero). Il codice si crea solo da un'app che funziona: per questo conviene **crearne uno nuovo ogni due settimane** (vale 14 giorni) e tenerlo nelle Note.
- Il **file di abbinamento** (pairing) resta sul telefono e non scade con i 7 giorni. Si rompe solo dopo un aggiornamento/ripristino di iOS o "a caso": in quel caso SideStore dà errori di connessione anche con la VPN accesa → iloader sul PC (stesso punto 2, che lo rimette da solo).

**Consiglio:** l'automazione del punto 5 + il promemoria `docs/rinnovo-fragolina.ics` (ogni 6 giorni). Così SideStore non scade quasi mai.

## 7. Aggiornare Fragolina quando c'è una build nuova
Quando Claude fa una build "release", GitHub Actions mette il file nuovo nella release fissa `latest-build` (sempre lo stesso indirizzo). Tre modi, dal più comodo:
1. **Dall'app:** Fragolina → **Noi** → "**Aggiornamento disponibile (build N)**" → **Aggiorna con SideStore** (LocalDevVPN acceso). Si apre SideStore e installa sopra. (Il link che apre SideStore è **NON VERIFICATO**: se non succede niente, usa il modo 2.)
2. **A mano (sicuro):** stesso del punto 3: Safari → `https://github.com/leonardowork-dev/fragolina/releases/tag/latest-build` → **Fragolina.ipa** → Scarica → LocalDevVPN Connect → SideStore → My Apps → **+** → Downloads → **Fragolina.ipa**. Installa sopra: i dati restano. **Non** cancellare prima l'app.
3. **Come "negozio" (facoltativo, NON VERIFICATO):** SideStore → **Sources** → **+** → incolla `https://github.com/leonardowork-dev/fragolina/releases/download/latest-build/source.json` → **Add**. Fragolina compare nella sorgente; quando c'è una build nuova SideStore potrebbe mostrare **Update** in My Apps. Se non lo fa, usa il modo 2.

Dopo un aggiornamento il conto dei 7 giorni riparte da capo. Nikole fa lo stesso sul suo telefono (lo stesso file va bene per tutti e due).

## 8. Se qualcosa va storto
| Cosa vedi | Cosa fai |
|---|---|
| iloader non vede il telefono | Altro cavo, sblocca il telefono, **Autorizza/Trust**, riapri iloader. Serve iTunes installato. |
| "Sviluppatore non autorizzato" / "Untrusted Developer" | Punto 2a. |
| SideStore non accede / errore Anisette | SideStore → **Settings** → **Anisette URL** → scegli un altro server dall'elenco → riprova. Se persiste, aspetta qualche ora. |
| Errori di connessione anche con la VPN | Spegni e riaccendi la VPN e il Wi-Fi. Se persiste: pairing rotto → iloader (punto 2). |
| "Maximum number of apps" | Hai 3 app firmate: togli quelle che non servono (vecchia Fragolina). |
| Widget che dorme dopo SideStore | Togli e rimetti il widget; poi scrivi a Claude. |

## Piano B
Sideloadly col cavo, come prima: `scripts/SIDELOAD.md`. Una cosa alla volta: se usi SideStore, non rinnovare anche con Sideloadly (stesso Apple ID, certificati che si revocano a vicenda).

## Fonti
- SideStore, installazione: https://docs.sidestore.io/docs/installation/install
- SideStore, prerequisiti (Wi-Fi, LocalDevVPN, iTunes, Windows 64 bit): https://docs.sidestore.io/docs/installation/prerequisites
- SideStore FAQ (3 app, 10 App ID, rinnovo in background, Anisette, passaggio da Sideloadly senza perdere dati, gruppi di app): https://docs.sidestore.io/docs/faq
- iloader: https://github.com/nab138/iloader
- LocalDevVPN (App Store, azioni per Comandi rapidi dalla 1.0.1/1.1.2): https://apps.apple.com/app/id6755608044
- Guida della comunità (SideStore scaduto → serve il PC): https://sideguide.pages.dev/
- Automazione (comunità): https://jilaxzone.com/2024/02/04/heres-how-to-setup-sidestore-to-do-auto-refresh-so-sideloaded-apps-never-expire-works-for-altstore-too/

**NON VERIFICATO sul nostro telefono:** widget/App Group dopo la ri-firma di SideStore (il `GroupResolver` cerca il gruppo a runtime, quindi dovrebbe andare), link "Aggiorna con SideStore", aggiornamenti dalla sorgente, affidabilità dell'automazione su iOS 16.
