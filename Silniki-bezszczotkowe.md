### Anatomia
Silnik bezszczotkowy (BLDC) posiada rotor ze stałymi magnesami i stator z uzwojeniami. Najpopularniejszym układem jest wielokrotność układu gwiazdy trzech obwodów.

![](images/an857-diagram.png)

Przykładem silnika BLDC jest silnik ze stacji dyskietek - poniżej z podpisanymi domenami magnetycznymi rotora (obraz pochodzi z serwisu [Mikrokontrolery - Jak zacząć?](http://mikrokontrolery.blogspot.com/2011/03/silnik-bldc-spis-tresci.html))

![](images/silnik-bldc-stacji-dyskietek.jpg)

### Sterowanie sensorowe
Droższe BLDC posiadają [hallotrony](http://pl.wikipedia.org/wiki/Hallotron) dostarczające informacje o położeniu rotora. Sterowanie sensorowe polega na wysterowaniu uzwojeń w funkcji położenia rotora wskazanej przez hallotrony.

![](images/4-pole-bldc-motor021804.gif)

### Sterowanie bezsensorowe
Tańsze BLDC nie posiadają hallotronów, a sterowanie oparte jest o siłę elektromotoryczną wytworzoną na uzwojeniach przez silnik w wyniku obrotu (Back-EMF) - silnik działa jako prądnica. Warto zauważyć, że mierzalny Back-EMF pojawia się dopiero przy pewnych obrotach, stąd niezbędna jest procedura rozruchowa, która w pierwszym kroku ustawia rotor w pozycji początkowej, a następnie na ślepo wysterowuje go aż do uzyskania dostatecznego sprzężenia zwrotnego (Back-EMF).

![](images/back-emf.png)

### Prędkość
Regulację prędkości obrotowej można uzyskać poprzez regulację prądu uzwojeń. Najczęściej stosowaną metodą regulacji obrotów w sterownikach modelarskich i przemysłowych jest PWM kluczowania zasilania uzwojeń.

![](images/pwm.gif)

### Kąt wyprzedzenia
Przy dostatecznie wysokich obrotach BLDC siła elektromotoryczna powstająca na uzwojeniach (Back-EMF) jest zbliżona do napięcia zasilania tych uzwojeń. Prąd płynący przez uzwojenia jest stosunkowo niski, a co za tym idzie moment obrotowy jest również niski.

![](images/high-speed-current.png)

Zabieg, jaki można tutaj wykonać, to wyprzedzenie w czasie komutacji uzwojeń względem przebiegu wynikającego z danej pozycji rotora. W ten sposób można zwiększać prąd płynący przez uzwojenia, a co za tym idzie oddziaływania elektromagnetyczne rotor-stator, a więc i moment obrotowy.

![](images/torque-advance.png)

Warto zauważyć, iż mowa tutaj o zwiększaniu i tak wysokich prądów uzwojeń, co nieuchronnie niesie za sobą straty mocy w postaci ciepła, a dalej możliwości uszkodzenia elektrycznego i mechanicznego silnika (zmiany własności fizycznych materiałów tworzących rotor, stator i łożyska - w tym uszkodzenie izolacji uzwojeń, wyparowanie smaru łożysk, rozmagnesowanie magnesów stałych).

Sterowniki modelarskie standardowo pozwalają na ustawienie kąta wyprzedzenia komutacji.

### Odnośniki
[Mikrokontrolery - Jak zacząć? - Silnik BLDC](http://mikrokontrolery.blogspot.com/2011/03/silnik-bldc-spis-tresci.html) - przystępny cykl artykułów o sterowaniu silników bezszczotkowych, w tym o recyclingu silników ze stacji dyskietek

[AN857 - Brushless DC Motor Control Made Easy](http://ww1.microchip.com/downloads/en/appnotes/00857a.pdf) - podstawy sterowania silnika bezszczotkowego z hallotronami wraz z kodem źródłowym

[Sensorless Trapezoidal Control of BLDC Motors](http://www.ti.com/lit/an/sprabq7/sprabq7.pdf) - BLDC w zamkniętej pętli sterowania prędkości obrotowej i prądu, Back-EMF, przebiegi, PID

[Brushless DC Motor Performance Improvement through Switch-on and Switch-off Angles Control](http://www.sdaengineering.com/MEPCON10/Papers/285.pdf) - analiza kąta wyprzedzenia, przemawiające wykresy

[Sensorless BLDC Control with Back-EMF Filtering Using a Majority Function](http://ww1.microchip.com/downloads/en/AppNotes/01160b.pdf) - poza szczególną metodą dobry ogólny opis sterowania przy Back-EMF, rozruch silnika

### Słowniczek modelarski
**ESC** (Electronic Speed Controller) - sterownik (mikroprocesor, falownik, jakieś sprzężenie zwrotne), zasilany pakietem akumulatorów o wyższym napięciu, np. 12V

**BEC** (Battery Eliminator Circuit) - sterownik posiada wbudowany dodatkowy stabilizator 5V do zasilania innych komponentów modelu RC (np. odbiornika radiowego, serwomechanizmów)

**UBEC** (Ultimate Battery Eliminator Circuit) - nazwa marketingowa - "lepszy BEC" lub SBEC

**SBEC** (Switching Battery Eliminator Circuit) - BEC z przetwornicą impulsową obniżającą napięcie w stabilizatorze zamiast elementami liniowymi

**VP** (Voltage Protection) - odcięcie zasilania silnika przy niskim napięciu zasilania, BEC jest dalej zasilany (np. aby model stracił napęd, ale pozostał sterowny)

**OPTO** - wejścia sterownika są optoizolowane

### Kontekst Cubli
Projekt Cubli wymaga, aby napęd umożliwiał zarówno obrót koła zamachowego z prędkością nie wyższą niż kilkadziesiąt RPM do balansowania, jak i rozkręcenie koła zamachowego do kilku tysięcy RPM w celu odzyskania momentu do poderwania całej konstrukcji i ustawienia jej na krawędzi. Na polskim rynku dostępny jest pełen wachlarz modeli BLDC, a najtańsze to wysokoobrotowe silniki bezsensorowe + sterowniki do napędu śmigieł modeli latających, które nie umożliwiają pracy na niskich obrotach. Najbardziej użytecznymi w projekcie są silniki sensorowe, które nie stwarzają problemów przy niskich obrotach, przy czym ze względów ekonomicznych ich zastosowanie może nie być uzasadnione. Kwestię regulacji kąta wyprzedzenia komutacji można całkowicie pominąć.

