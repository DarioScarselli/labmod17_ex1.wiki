#  TUTORIAL per la realizzazione del mestolo - Scarselli Dario

##  ecco l'oggetto da modellare:

![](https://github.com/strumet/labmod17/blob/master/ex1/obj/873455.jpg?raw=true)

### Immagini di riferimento

Ho posizionato in 3ds max due immagini, ortogonali fra loro, di vista frontale e laterale del mestolo, con il manico perpendicolare al pavimento.

### Cilindro/manico 

Si inizia creando un cilindro a 16 sides e 8 height segments come base per la modellazione del manico in modo che sia pressappoco allineato con il manico nelle due viste in foto.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/nove.JPG)

Ragionando per gruppi di vertici appartenenti al medesimo height segment uso soprattutto il comando scala per adeguare le dimensioni del cilindro al manico. 

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/dieci.JPG)

Dettaglio della chiusura sul fondo del manico, per la quale si fondono i vertici appartenenti all'ultimo height segment. Per fonderli ho posto a 0 sux,y,z il fattore scala tra di essi.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/tredici.JPG)

Avendo un piano di simmetria verticale, il manico può essere modellato solo da un fianco aggiungendo poi un modificatore symmetry. 

### La testa del mestolo

Separatamente al manico, svolgo la modellazione della conca del mestolo. Ancora una volta mi servo di un cilindro come forma base.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/undici.JPG)

Stesso ragionamento di prima, ragiono per gruppi di vertici che adeguo alla forma del mestolo nelle due viste. Queste trasformazioni le ho effettuate al cilindro raddrizzato rispetto alla "testa", in modo da avere trasformazioni uniformi. Avrei potuto in effetti adeguare il pivot al piano della testa ed effettuare più comodamente tutte le trasformazioni con il riferimento subito dietro.
![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/dodici.JPG)

### Risultato testa fase 1

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/quattordici.JPG)

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/tre.JPG)

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/sette.JPG)

### Bucare la superficie

Per la fase successiva, per velocizzare il procedimento, consideriamo solo un quarto della testa del mestolo, applicandogli una doppia simmetria.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/quindici.JPG)

In questa fase mi sono servito di un immagine di supporto che inquadra perpendicolarmente la forma circolare della testa del mestolo.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/otto.JPG)

Per bucare la superficie ho usato il comando insert vertex disponibile usando la sub object mode "edit edges". Collocati dei vertici di supporto su alcune edges ho fatto in modo di creare un contorno al buco costituito da almeno 6 lati affinché il comando turbosmooth ne approssimasse la forma correttamente. E' stato quindi un lavoro sulla topologia di un quarto del mestolo replicato per simmetria sulle altre tre parti. 

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/sedici.JPG)

### Risultato testa fase 2

Ecco tutti i buchi. Ora sono entrato nella modalità edit borders per selezionare i margini dei buchi nonché di tutta la testa per estruderli. L'obbiettivo infatti è quello di ottenere anche lo spessore del mestolo, quindi di passare da una superficie aperta (solo la parte dietro o quella davanti della conca) ad una superficie chiusa, per cui l'oggetto modellato assume una fisicità realistica.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/diciassette.JPG)

estrusione

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/diciotto.JPG)

Per creare il nostro mestolo come solido lo raddoppiamo secondo lo schema qui sotto, cioè creando una copy da anteporre all'originale che subirà lo stesso trattamento di estrusione ma in direzione opposta per cercare di colmare il gap tra il fronte e il retro.

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/quattro.JPG)

ogni gruppo di borders provenienti dal fronte e dal retro va estruso due volte, in modo che ci sia un loop di supporto per il turbo smooth. Qui sotto è raffigurato il procedimento di sutura tra le due parti. Consiste nel trasformare le due parti in un oggetto unico con il comando attach, dopodiché si considerano coppie di vertici corrispondenti e su di essi si applica un fattore di scala 0 su x,y,z per fonderli. 

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/diciannove.JPG)

Qui sotto è raffigurato il procedimento di sutura tra le due parti. Consiste nel trasformare le due parti in un oggetto unico con il comando attach, dopodiché si considerano coppie di vertici corrispondenti e su di essi si applica un fattore di scala 0 su x,y,z per fonderli.

[](https://raw.githubusercontent.com/strumet/labmod17_ex1/a3f917d122818f83d2e5d44123a677912543731a/img/tutorial/venti.JPG)

### Risultato

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/dcea3a13a58b8a8a2ec40d048ca521f63765cf3c/img/tutorial/completo.JPG)

### Risultato finale - modificatore turbosmooth

![](https://raw.githubusercontent.com/strumet/labmod17_ex1/dcea3a13a58b8a8a2ec40d048ca521f63765cf3c/img/tutorial/smooth.JPG)


