# TUTORIAL MODELLAZIONE Coltello da cucina

## 1
Per realizzare il coltello ho deciso di lavorare su metà di esso essendo simmetrico.

## 2
Per prima cosa ho realizzato con Box un parallelepipedo della stessa lunghezza del coltello, dandogli uno spessore molto piccolo e l'ho trasformato in EDIT POLY. A questo punto ho aumentato il numero di LOOP, 3 in orizzontale e 11 in verticale. Dopo di che ho spostato i vertici seguendo il perimetro del coltello;

![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/1.png)

![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/2.png)

## 3
MANICO: spostando gli EDGES in modo corretto con il comando MOVE ho creato l'impugnatura del coltello;
![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/3.png)

## 4
COMPONENTE METALLICA: anche qui giocando con i VERTEX e gli EDGES ho dato forma al componente
![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/4.png)

## 5
MANICO-C.M: poi selezionando le FACES, con comando MOVE e SCALE, ho aumentato la bombatura del manico rendendola più ergonomica;

![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/5.png)
## 6
LAMA: usando gli EDGES e il comando MOVE ho aumentato o diminuito lo spessore della lama;
![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/6.png)

## 7
LAMA: usando le FACE e comando MOVE e SCALE ho dato maggione volume alla parte alta della lama che è più spessa;
![](https://raw.githubusercontent.com/Francescovergni/labmod17_ex1/master/img/tutorial/7.png)

## 8 
Dopo di che ho applicato il TURBOSMOOTH per vedere il risultato;
![](https://github.com/Francescovergni/labmod17_ex1/blob/master/img/tutorial/8.png)

## 9
Lavorando su metà coltello, ho eliminato il TURBOSMOOTH e con l'opzione FACE ho eliminato tutta la superficie interna del coltello;
![](https://github.com/Francescovergni/labmod17_ex1/blob/master/img/tutorial/9.png)
![](https://github.com/Francescovergni/labmod17_ex1/blob/master/img/tutorial/10.png)

## 10
A questo punto, con il comando MIRROR, ho ottenuto anche l'altra metà del coltello che con gli SNAP dei vertici ho attaccato alla prima metà; così ho unto le due metà col comando ATTACH e poi, selezionando i VERTEX dell'asse di simmetria, ho usato il comando WELD per unire i vertici. Poi ho applicato nuovamente il TURBOSMOOTH.
![](https://github.com/Francescovergni/labmod17_ex1/blob/master/img/tutorial/11.png)