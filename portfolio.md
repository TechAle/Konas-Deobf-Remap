---
name: Konas Deobf Remap
tagline: Un client offuscato, riportato a codice leggibile
description: Reverse engineering collaborativo su un client offuscato, 1.636 file e 152.000 righe decompilate con tre strumenti, rimappate sulle mapping di Minecraft e rinominate a mano. Il mio contributo è sui moduli di combattimento.
highlight: 152.000 righe · 3 decompilatori · remap
stack:
  linguaggi: [Java]
  devops: [Gradle]
types: [tool, reverse-engineering]
priority: 5
status: finished
start_date: 2021-10
end_date: 2021-10
---

Un client Minecraft offuscato riportato a codice leggibile, un file alla volta, con il lavoro condiviso su un fork.

## Contesto

Konas è un client per Minecraft distribuito **offuscato**: classi chiamate `class_0`, `class_103`, campi senza nome, metodi sovraccaricati fino a renderli indistinguibili. Per capire come funziona, o per studiarne una parte, quel codice va prima riportato a qualcosa di leggibile.

Questo repository è il risultato di quel lavoro, fatto a più mani: deobfuscamento, applicazione delle mapping di Minecraft, decompilazione e poi rinomina manuale di classi, campi e metodi.

## Il mio ruolo

Ho contribuito al **reverse engineering dei moduli di combattimento**: ho sostituito i blocchi decompilati con codice leggibile, rinominato le variabili globali e i metodi (tutti tranne due, che sono rimasti), e risolto i conflitti di merge con il repository originale.

Il lavoro è collettivo: il README accredita Gopro336, ybeu, mrnv e gli altri autori del deobfuscamento. I miei contributi sono del 30 e 31 ottobre 2021, sul remap dei moduli di combattimento.

## Cosa contiene

- **1.636 file Java** per circa **152.000 righe**, tutti decompilati e in parte rimappati.
- **Mapping di Minecraft** già applicate, quindi i nomi delle classi del gioco sono quelli veri.
- **Rinomine manuali** dove le mapping non arrivano: classi, campi e metodi con nomi generici diventano nomi che significano qualcosa.
- **Librerie incluse** nel progetto (ViaVersion, ViaBackwards, Reflections, EventDispatcher), perché il client le usa e servivano per leggere il codice.
- **Un progetto Gradle** che le tiene insieme, dichiaratamente non compilabile: è materiale di studio, non un prodotto.

## Perché è interessante

**La pipeline del reverse engineering, per intero.** Prima il deobfuscamento, poi le mapping di Minecraft, poi la rinomina dei nomi generici, poi la decompilazione con tre strumenti diversi (CFR per la maggior parte, Procyon e Fernflower per i casi che CFR sbagliava) e infine il remap manuale dentro IntelliJ con gli strumenti di refactoring. Ogni passo dipende dal precedente: se le mapping sono sbagliate, la rinomina peggiora il codice invece di migliorarlo.

**Lavorare su codice che nessuno ha scritto.** Non c'è un autore da interrogare, non ci sono commenti, e ogni nome è una deduzione. Capire cosa fa un metodo significa leggerlo, provarlo, e scegliere un nome che spieghi il comportamento a chi verrà dopo.

**Contribuire a un progetto condiviso.** Il repository è un fork, e il lavoro è di sei persone: si mergia dall'originale, si risolvono i conflitti su file enormi, e si mantiene uno stile comune. È la parte che assomiglia di più a un lavoro di squadra vero.

## Scelte tecniche

- **Mapping di Minecraft invece di nomi inventati**: così il codice rimappato parla la stessa lingua delle mod e dei client, e chi lo legge riconosce subito le classi del gioco.
- **Nomi generici dove non si sa**: meglio `class_103` di un nome sbagliato. Un nome inventato è peggio di nessun nome, perché inganna chi legge.
- **Tre decompilatori invece di uno**: CFR è il migliore in generale, ma su costrutti particolari sbaglia, e Procyon o Fernflower recuperano quei casi.
- **Fork e merge continui con l'originale**: il progetto è condiviso, e lavorare su un fork permetteva di contribuire senza bloccare gli altri.

## Stato e limiti

Progetto chiuso: **non è compilabile**, ed è dichiarato così nel README. Era materiale di studio, non un prodotto da rilasciare.

I limiti: una parte consistente del codice usa ancora nomi generici; il deobfuscamento e la maggior parte delle rinomine sono di altri autori, e i crediti sono nel README; e senza il client originale non c'è modo di verificare che un nome scelto sia davvero quello giusto.
