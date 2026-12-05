# Quiete

Web app per comporre e ascoltare paesaggi sonori rilassanti: battiti binaurali, toni isocronici, frequenze come 432 Hz, rumori colorati, suoni della natura, gocce d'acqua, campane tibetane, voci eteree sintetizzate e moduli musicali generativi (ritmo, coro, flauto, kalimba) che cambiano nel tempo.

L'audio è generato interamente nel browser con la Web Audio API. Non ci sono file audio né dipendenze esterne: tutto sta in `index.html`.

## Come si usa

1. Apri il sito e scegli un'atmosfera in "Come vuoi sentirti?": parte subito.
2. Aggiungi o togli suoni dalla libreria dei moduli, trascinandoli o toccandoli.
3. "In vasca o in doccia" raccoglie atmosfere pensate per il bagno, da ascoltare dall'altoparlante.
4. In "Mescola atmosfere" puoi unire due o tre atmosfere, insieme oppure a turno.
5. Le composizioni si salvano nel browser e si possono esportare in JSON o come file audio WAV.

Per i battiti binaurali serve la cuffia.

## Pubblicazione

Il sito è pubblicato con GitHub Pages dal ramo `main`, cartella principale. Il file `.nojekyll` dice a GitHub di servire i file così come sono, senza elaborarli.

Per aggiornare il sito basta sostituire `index.html` con la nuova versione.

## Nota

Quiete è uno strumento per l'ascolto e non fa affermazioni mediche o terapeutiche.
