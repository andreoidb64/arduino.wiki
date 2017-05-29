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
<br>Forse, se invece qualcosa si mettesse a **SUONARE** per avvertirle che bisogna spegnere qualcosa, magari sarebbe più semplice far passare il concetto della somma bla bla algebri-cosa-stai-dicendo-guarda-che-non-si-capisce-niente. Uh-che-buio!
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
<br>Tuttavia, l'errore introdotto dalla caduta di tensione dei diodi (circa 2 x 0,6 V) rispetto alla massima tensione erogabile dal TA (che dalle prove effettuate perde di linearità oltre i gli 8V) non ci consente, nella pratica, di utilizzare questo circuito.
<br>
<br>
Il circuito di principio utilizzato in questo progetto è invece il seguente:
<br>
<br>
![](https://andreoidb64.github.io/img/ABPowerMonitor001b.jpg)
<br>
<br>
In questo circuito, la tensione di uscita del TA viene "sollevata" di un valore pari alla metà del range di misura analogica tramite un partitore resistivo. La misurazione della tensione avviene poi per campionamento della tensione istantanea e calcolata in base al suo valor medio RMS.


![](https://andreoidb64.github.io/img/AbPowerMonitor-v002_schem.png)
![](https://andreoidb64.github.io/img/ABPowerMonitor002.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor003.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor004.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor005.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor006.jpg)
![](https://andreoidb64.github.io/img/ABPowerMonitor007.jpg)

