### Anatomia

Silnik bezszczotkowy (BLDC) posiada rotor ze stałymi magnesami i stator z uzwojeniami. Najpopularniejszym układem jest wielokrotność układu gwiazdy trzech obwodów.

![](images/an857-diagram.png)

Przykładem silnika BLDC jest silnik ze stacji dyskietek - poniżej z podpisanymi domenami magnetycznymi rotora (obraz pochodzi z serwisu [Mikrokontrolery - Jak zacząć?](http://mikrokontrolery.blogspot.com/2011/03/silnik-bldc-spis-tresci.html))

![](images/silnik-bldc-stacji-dyskietek.jpg)

### Sterowanie sensorowe
Droższe BLDC posiadają [Hallotrony](http://pl.wikipedia.org/wiki/Hallotron) dostarczające informacje o położeniu rotora. Sterowanie sensorowe polega na wysterowaniu uzwojeń w funkcji położenia rotora wskazanej przez Hallotrony.

![](images/4-pole-bldc-motor021804.gif)

### Sterowanie bezsensorowe
Tańsze BLDC nie posiadają Hallotronów, a sterowanie oparte jest od siłę elektromotoryczną wytworzoną na uzwojeniach przez silnik w wyniku obrotu (Back-EMF) - silnik działa jako prądnica.



### Prędkość

### Kąt wyprzedzenia

### Odnośniki

[Mikrokontrolery - Jak zacząć? - Silnik BLDC](http://mikrokontrolery.blogspot.com/2011/03/silnik-bldc-spis-tresci.html) - przystępny cykl artykułów o sterowaniu silników bezszczotkowych, w tym o recyclingu silników ze stacji dyskietek

[AN857 - Brushless DC Motor Control Made Easy](http://ww1.microchip.com/downloads/en/appnotes/00857a.pdf) - podstawy sterowania silnika bezszczotkowego z hallotronami wraz z kodem źródłowym

### Podsumowanie
