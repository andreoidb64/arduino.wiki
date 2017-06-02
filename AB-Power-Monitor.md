# AB Power Monitor
.
<br>
<br>
![](https://andreoidb64.github.io/img/ABPowerMonitor001.jpg)
<br>
Tutti i contratti di fornitura elettrica prevedono un limite di prelievo della potenza.
<br>
<br>Questo, tradotto in termini pratici per mia moglie e mia figlia, significa che non possono accendere tutto quanto insieme ma occorre fare la somma algebrica dei consumi dei singoli elettrodomestici per evitare che ...
<br>... di solito, a questo punto della spiegazione, salta il contatore e devo andare giù a riarmare l'interruttore generale.
<br>Colpa mia, non posso pretendere che ascoltino una spiegazione di elettrotecnica così a lungo.
<br>
<br>Forse, se invece qualcosa si mettesse a **SUONARE** per avvertirle che bisogna spegnere qualcosa, magari sarebbe più semplice far passare il concetto della somma bla bla algebri-cosa-stai-dicendo-guarda-che-non-si-capisce-niente!
<br>
<br>Questo, in breve, è lo scopo di questo progetto.
<br>Un progetto semplice, tuttavia non banale e, appunto per questo, ho pensato meritasse uno spazio su GitHub.
<br>
<br>Premesso che non ho trovato un apparecchio in commercio che svolgesse esattamente questa funzione, ho dunque pensato di riprendere in mano stagno e saldatore, come ai vecchi tempi, e di costruire quello che mi serviva.
<br>
<br>Dal punto di vista elettrico, Arduino mette a disposizione un certo numero di ingressi/uscite digitali e analogiche e capacità di elaborazione che costituiscono una base di partenza semplice ed economica per molti progetti.
<br>Tutto quello che sta intorno ad Arduino, va invece progettato e studiato di volta in volta.
<br>
<br>Nel nostro caso, la parte centrale del progetto è costituita, ovviamente, dalla misurazione della corrente utilizzata dall'impianto elettrico che quindi si dovrà misurare sul conduttore di uscita dell'interruttore generale.
<br>
Dati i valori di potenza e tensione in gioco, non è opportuno utilizzare uno shunt per misurare la corrente, ma dobbiamo per forza impiegare un trasformatore amperometrico (TA), ciò al fine di garantire il necessario isolamento galvanico dell'apparecchio rispetto all'impianto ad alta tensione.
<br>
<br>
Per prima cosa occorre dunque procurarsi un TA con idonee caratteristiche, nel nostro caso si tratta di un dispositivo abbastanza comune su ebay, caratterizzato da un rapporto di corrente di 2000/1. Ciò significa che se il conduttore dell'impianto da misurare viene attraversato a da una corrente di 10A, il nostro TA produrrà 10A/2000=5mA (vedremo più avanti in quali condizioni ciò avviene).
<br>
<br>
La prima cosa che viene in mente, trattandosi a tutti gli effetti di un trasformatore, è quella di prendere la tensione in uscita e di trasformarla in tensione continua con un semplice ponte di diodi, prima di inviarla ad un ingresso analogico.
<br>Per intenderci, sarebbe un circuito di questo tipo:
<br>
<br>
![](https://andreoidb64.github.io/img/ABPowerMonitor001a.jpg)
<br>
<br>Tuttavia, l'errore introdotto dalla caduta di tensione dei diodi (circa 2 x 0,6 V) rispetto alla massima tensione erogabile dal TA (che dalle prove effettuate perde di linearità oltre gli 8V) non ci consente, nella pratica, di utilizzare questo circuito.
<br>
<br>
Il circuito di principio utilizzato in questo progetto è invece il seguente:
<br>
<br>
![](https://andreoidb64.github.io/img/ABPowerMonitor001b.jpg)
<br>
<br>
In questo circuito, la tensione di uscita del TA viene "sollevata" di un valore pari alla metà del range di misura analogica tramite un partitore resistivo. La misurazione della tensione avviene poi per campionamento della tensione istantanea e calcolata in base al suo valor medio RMS.
<br>
<br>Nello schema reale, al fine di migliorare la precisione della misura, la tensione in uscita del TA viene suddivisa in tre range di misurazione i quali fanno capo a tre distinti ingressi analogici che misurano la tensione rispettivamente su:
<br>
<pre>
V(A0) = V(R11+R12+R13)
V(A1) = V(R11+R12)
V(A2) = V(R11)
</pre>
Il software poi, in funzione dei livelli di corrente prodotta dal TA, seleziona l'ingresso analogico più appropriato per effettuare la misurazione, evitando sia la saturazione del circuito di ingresso che i livelli troppo bassi rispetto alla risoluzione di misura che, per questo modello di arduino, è di 10 bits (=1024).
<br>
<br>
![](https://andreoidb64.github.io/img/AbPowerMonitor-v002_schem.png)
<br>
<br>I diodi zener D4, D5, D6 non hanno una vera e propria funzione circuitale ma servono semplicemente per proteggere da eventuali sovratensioni gli ingressi analogici.
<br>Infatti, nell'ipotesi di impegnare una corrente che può arrivare anche a 20A nel circuito primario, si avranno, in  uscita sul TA 20/2000 = 0,01A che moltiplicati per R11+R12+R13 = 530ohm fanno 5,3V di tensione efficace pari a 7,6V di tensione di picco.
<br>Tale tensione può danneggiare il circuito di ingresso analogico di Arduino e, pertanto, è opportuno inserire dei diodi di protezione.
<br>
<br>I diodi D1, D2, D3 posti in serie tra loro, servono invece semplicemente per adattare la tensione di alimentazione del circuito (5V) a quella del display tipo Nokia5110.
<br>
<br>La resistenza variabile R14 serve per tarare lo "0" dello strumento in assenza di corrente d'ingresso.
<br>
<br>Infine, il buzzer SG1 collegato all'uscita digitale D8, segnala acusticamente eventuali condizioni di superamento delle soglie di consumo con suono continuo o intermittente all'avvicinarsi della soglia di allarme impostata via software.
<br>
<br>Nelle tre immagini che seguono, potete vedere quello che appare sul display nelle condizioni di consumo "Normale", "Attenzione" e "Allarme".
<br>
![](https://andreoidb64.github.io/img/ABPowerMonitor002.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor003.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor004.jpg)
<br>
<br>Questo è il circuito stampato lato rame (prima della saldatura dei componenti).
<br>Nella directory principale del progetto, trovate anche una versione PDF stampabile direttamente con una stampante laser su fogli PnP la preparazione del circuito stampato (almeno questo è il metodo che ho utilizzato io).

![](https://andreoidb64.github.io/img/ABPowerMonitor005.jpg)
<br>
<br>Questo è invece il kit utilizzato per la taratura del software. In basso a destra, potete vedere lo strumento che ho utilizzato come riferimento per la misura della potenza mentre, in alto, una semplice stufetta utilizzata come carico di prova.

![](https://andreoidb64.github.io/img/ABPowerMonitor006.jpg)
<br>
<br>A causa della dispersione delle caratteristiche elettriche dei dispositivi, non è possibile affidarsi totalmente ai calcoli teorici, ma può essere necessario fare qualche piccolo "aggiustamento" ai coefficienti moltiplicativi presenti nel software:
<br>
![](https://andreoidb64.github.io/img/ABPowerMonitor008.gif)
<br>
<br>Infine, un piccolo "trucco" da utilizzare per simulare l'impiego di una potenza superiore rispetto a quella effettiva ed evitare quindi di far sganciare il contatore durante le prove.
<br>Facendo passare il conduttore di corrente due o tre volte all'interno del TA si otterrà una misura della corrente due o tre volte superiore rispetto a quella realmente utilizzata:
![](https://andreoidb64.github.io/img/ABPowerMonitor007.jpg)
<br>