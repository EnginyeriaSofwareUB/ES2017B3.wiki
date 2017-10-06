**ChSquads** és un joc d'estratègia per torns, que involucra a dos equips de pollastres en una batalla.

Per guanyar la partida has **d'aconseguir un número especificat de punts abans que els altres** o eliminar tot l'enemic. Per a fer-ho, cada personatge disposa d'un **petit arsenal d'armes i eines**. Durant la partida, a part de matar els enemics i mantenir viu el teu 'squad', has de preocupar-te de tenir banderes al teu poder. Les banderes, a més, modifiquen les habilitats del teu personatge.
Tot seguit, detallem algunes característiques i regles que hem escollit com a guies a l'hora de pensar les concrecions del joc en el seu funcionament i en com s'ha de programar i dissenyar el HUD, el terreny i els personatges.

## Característiques 

* **Mapa finit 2D**, d'amplada 50 vegades la d'un dels personatges. Presència de **relleu i estructures** al llarg del terreny, que dónen joc a l'enfrontament i dónen peu a estratègies i jugades en les que s'aprofita el mapa per protegir-se o ser més letal. 
* **Terreny destruïble**: es poden cavar túnels o trinxeres, foradar parets... *Els límits del mapa no estan barrats*: et pots caure fora del mapa pels costats i per sota.
* Arsenal d'**armes i estris** per exemple utilitzarà 3 tipus:
-- Foc a distància: Pistola (Amb angle, controlat pel ratolí)
-- Foc d'Àrea: Granada (Estil semtex + també la pots plantar amb el clic dret)
-- Foc cos a cos i ús com a estri: Pala
* Al mapa hi haurà banderes que, quan les tinguis al teu poder, guanyaràs més punts. Les banderes es poden perdre pels límits del mapa, poden aparèixer-ne aleatòriament de noves durant la partida, i són susceptibles als efectes de les armes. 
* Per poder tenir armes, eines o altres avantatges nous, poden sortir side-quests, com agafar caixes força inaccessibles en el mapa o tal i qual.

## Regles 

* El **número de soldats** de cada equip **es pot escollir a l'inici de la partida**. Els soldats tindran un **indicador de vida**, que serà bastant abundant, per fer-los **difícils de matar**. El nivell de vida no afectarà l'estat de forma del soldat.
* **A cada torn**, el jugador podrà controlar **un membre de la squad**: **moure'l** a través del mapa durant una certa distància, i/o **utilitzar un element del seu arsenal**. Si és una arma, tindrà un o dos trets/cops, i un cop efectuats, s'aturarà el temporitzador del torn i tindrà **uns segons fixats per reposicionar el personatge**. Si és una eina, podrà utilitzar-la durant el temps del torn, però pot ser que també estigui limitada a una quantitat d'usos. 
* Quan un personatge d'un equip agafa una bandera, es torna 'abanderat'. Això afectarà les seves habilitats. Aquest personatge pot agafar més banderes, que en multipliquen l'efecte. Quan el matin, la bandera es quedarà a on hi havia el jugador, esperant a que l'agafin. Si tal com queda el joc queda molt fàcil perquè l'equip que l'ha perdut la pugui recuperar, tampoc passa res: acaben de perdre un membre de l'squad, deixa'ls que es quedin la bandera. 


*SITUACIÓ INICIAL*
![](https://i.imgur.com/ccVERPL.jpg)
![](https://i.imgur.com/ei1d1Gk.jpg)
![](https://i.imgur.com/d1rcgWh.png)

![](https://i.imgur.com/oja58TB.png)
Video del mapa amb unity per poder veure els efectes de moviment, etc..: 

https://screencast-o-matic.com/watch/cbQvrAIyXJ

Altres pantalles:
![](https://i.imgur.com/rAwiQwv.jpg)

Controls: https://imgur.com/a/r2d1o

Base diseny del personatge
pollastre![](https://i.imgur.com/AZsBZjT.jpg) pollastre run![](https://i.imgur.com/Q6yLvZw.jpg)
Armat ![](https://i.imgur.com/F3IQRwO.jpg)

HUD sense terreny: https://imgur.com/a/1XaS0

Exemple d'inventari d'armes/eines: https://imgur.com/a/bSlDc

Escenes bàsiques: https://i.imgur.com/Pd6LAY4.jpg

