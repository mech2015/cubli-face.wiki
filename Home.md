### Cel

Zaprojektowanie, budowa, oprogramowanie i zbadanie odwróconego wahadła opartego o bezwładność koła zamachowego. Wzorujemy się na [Cubli](http://raffaello.name/projects/cubli/), które powstało w Institute for Dynamic Systems and Control na ETH Zurich.

### Zastosowanie

Potencjalnym zastosowaniem robotów zdolnych do przemieszczania się bez przeniesienia napędu opartego o tarcie (koła, gąsienice, nogi), a jedynie dzięki reakcji na moment pędu lub moment bezwładności (Cubli) jest eksploracja trudnych środowisk o niskiej grawitacji lub miękkim i niejednolitym podłożu, np. komety i planety gazowe.

Przyziemne zastosowanie dla Cubli to przede wszystkim rozrywka i edukacja. Niewątpliwa atrakcyjność działania mechanizmu Cubli powinna zachęcić uczniów do zapoznania się z jego zasadą działania i np. podjęcia próby samodzielnego oprogramowania algorytmów regulacji [PID](http://pl.wikipedia.org/wiki/Regulator_PID) lub [LQR](http://pl.wikipedia.org/wiki/Regulator_liniowo-kwadratowy).

### Zakres projektu

Ograniczony czas na realizacje projektu wymaga ograniczenia jego zakresu do jednej ściany Cubli. Zaprojektowany i zbudowany zostanie mechanizm odwróconego wahadła o konstrukcji w kształcie kwadratu i połączonego z podstawą przez przegub walcowy (jeden stopień swobody; róg kwadratu). Konstrukcja będzie zawierała kosz utrzymujący silnik krokowy, który będzie napędzał koło zamachowe. Koło zamachowe będzie miało średnicę mniejszą niż obrys kwadratowej konstrukcji, a jego środek i oś napędowa silnika będą pokrywały się ze środkiem kwadratu. Mechanizm zostanie wzbogacony minimum o czujnik MEMS (żyroskop, akcelerometr) i będzie sterowany mikrokontrolerem jednoukładowym, którego zadaniem będzie takie wysterowanie silnika, aby przekątna kwadratowej konstrukcji pozostawała w pionie mimo zewnętrznych sił.