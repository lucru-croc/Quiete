# Quiete

Suoni per rilassarsi, studiare e dormire, creati dal vivo nel browser.

**Prova il sito: [lucru-croc.github.io/Quiete](https://lucru-croc.github.io/Quiete/)**

Quiete è una web app gratuita per comporre e ascoltare paesaggi sonori. Si sceglie un'atmosfera, parte subito, e da lì si può modificare tutto: aggiungere o togliere suoni, spostarli intorno a sé, mescolare più atmosfere. Non serve registrarsi e non c'è niente da installare.

Ogni suono viene generato sul momento dal dispositivo di chi ascolta. Non ci sono registrazioni che si ripetono: la pioggia, le onde, il coro e il flauto cambiano di continuo, quindi l'ascolto non è mai uguale.

## Cosa contiene

Quindici atmosfere pronte, tra cui Rilassamento, Studio, Massaggio, Sonno, Meditazione e Atmosfera mistica. Tre sono pensate per il bagno (Bagno caldo, Doccia rigenerante, Spa) e si ascoltano dall'altoparlante.

Ventuno moduli sonori, divisi in cinque gruppi:

- musica: ritmo lento con basso, coro, flauto e shakuhachi, kalimba, voce eterea con vocalizzi e sussurri;
- natura: pioggia, onde, vento, ruscello, gocce, fuoco, grilli, uccelli, tuoni lontani;
- strumenti: campane e campane tibetane;
- toni: battito binaurale, toni isocronici, frequenze pure come 432 o 528 Hz (oppure qualsiasi valore, per esempio 473), drone;
- rumori: bianco, rosa e marrone.

I moduli musicali suonano insieme sugli stessi accordi, e il giro di accordi cambia da solo ogni 16 battute. Tempo, tonalità e modo si possono scegliere.

## Come si usa

1. Tocca un'atmosfera in "Come vuoi sentirti?": parte subito.
2. Per aggiungere un suono, trascinalo dalla libreria nell'area centrale oppure toccalo. Funziona con il mouse e con le dita.
3. Nella scena circolare sposti ogni suono intorno alla testa: davanti, dietro, di lato, oppure lo fai girare. L'effetto si sente bene in cuffia.
4. In "Mescola atmosfere" unisci due o tre atmosfere: tutte insieme, oppure a turno, con una che prevale piano piano sulle altre.
5. Nel pannello della sessione imposti durata e dissolvenze; per i battiti binaurali puoi programmare delle fasi, per esempio da 10 a 2 Hz in 20 minuti.

Le composizioni si salvano nel browser e si possono esportare in JSON o scaricare come file audio WAV. Il WAV serve per ascoltare senza il sito, per esempio dal lettore musicale del telefono a schermo spento.

## Privacy

Quiete non usa server, cookie di tracciamento o account. Le composizioni salvate restano nel browser di chi le crea e non vengono inviate da nessuna parte. Per lo stesso motivo non passano da un dispositivo all'altro: per spostarle si usa l'esportazione in JSON.

## Avvertenze

Quiete è uno strumento per l'ascolto e non fa affermazioni mediche o terapeutiche. Le frequenze come 432 o 528 Hz sono valori tradizionali: non ci sono prove che una frequenza specifica abbia effetti particolari.

I battiti binaurali funzionano solo in cuffia, perché ogni orecchio deve ricevere un tono diverso. Conviene tenere il volume basso, soprattutto in cuffia e se ci si addormenta ascoltando. In bagno il telefono va tenuto lontano dall'acqua.

Su iPhone e iPad l'audio del browser può fermarsi quando lo schermo si spegne o si cambia app, e l'interruttore del silenzioso lo azzera. Per ascolti lunghi a schermo spento è più affidabile scaricare il WAV.

## Come funziona

Tutta l'app sta in un solo file, `index.html`, senza framework e senza librerie esterne. L'audio è prodotto con la Web Audio API: oscillatori, filtri, rumori generati in codice e riverberi calcolati al caricamento. Non ci sono file audio.

Alcune scelte tecniche:

- i rumori sono buffer di 8 secondi con la coda sfumata nell'inizio, così il loop non fa click;
- ogni cambio di parametro passa da rampe graduali, mai da salti;
- la posizione nella scena usa il panning HRTF, e la rotazione è guidata da oscillatori lenti collegati alla posizione, quindi continua anche con la pagina in secondo piano;
- un "direttore" genera in anticipo battute, tempo e accordi, che i moduli musicali leggono per restare insieme;
- sul bus principale c'è un limitatore, e il volume parte dal 30%;
- l'esportazione WAV usa un OfflineAudioContext, che riproduce la stessa composizione più velocemente del tempo reale.

## Pubblicazione

Il sito è pubblicato con GitHub Pages dal ramo `main`, cartella principale. Il file `.nojekyll` dice a GitHub di servire i file così come sono. Per aggiornare il sito basta sostituire `index.html`.
