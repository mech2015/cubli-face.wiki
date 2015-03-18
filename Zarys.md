### Zarys projektu

#### Wybór silnika
  - koło zamachowe osadzone jest na osi napędowej silnika
  - silnik bezszczotkowy (BLDC) ma duży moment, ale nie jest przeznaczony do dość precyzyjnego pozycjonowania
  - silnik krokowy umożliwia precyzyjne pozycjonowanie koła zamachowego, ale nie umożliwia pracy na bardzo wysokich obrotach, które byłyby wskazane przy podnoszeniu konstrukcji (ramy) z pozycji spoczynkowej
  - wstępnie silnik krokowy jest tutaj prawdopodobnie lepszy, przy czym nie zależy nam na krokach, ale aby móc "poodziaływać" trochę na koło zamachowe bez wykonywania pełnego obrotu

Propozycja: [42BYGHM809](http://allegro.pl/silnik-krokowy-400-krokow-obr-3v-0-48nm-i5179213960.html) - 200g wagi, 4,8kg*cm momentu trzymającego, wymary 42x42x48, cena 80zł, wyrób chiński.

#### Zasilanie układu
  - silnik bezszczotkowy to do 18A, krokowy mniej, bo do 2A
  - docelowo w pełnym Cubli zasilanie akumulatorowe (do 100A przy 300g - Wiesiek)
  - jednej ściance wystarczy zasilacz 12V 2A dla silnika krokowego

#### Stopień mocy
  - silniki bezszczotkowe wykorzystywane są w modelarstwie przede wszystkim do napędu śmigieł i najpopularniejsze tutaj sterowniki nie nadają się (od razu rozkręcają silnik do wysokich obrotów - Wiesiek)
  - silniki bezszczotkowe bywają wykorzystywane w modelarstwie do napędów pojazdów (przez przekładnię), prawdopodobnie właściwy tutaj sterownik byłby całkiem niezły, ale nadal - potrzebujemy w zasadzie ruchu krokowego
  - do silników krokowych jest dostępna cała gama tanich stopni mocy
  - w razie czego konwersja napięć nie będzie problemem (zaproponuję prosty układ - Piotrek)

Propozycja: [A4988](http://allegro.pl/sterownik-silnika-krokowego-a4988-stepstick-2a-i5158114193.html) - 10zł, 2A, wbudowana logika, [cyfrowe sterowanie](https://www.pololu.com/file/0J450/a4988_DMOS_microstepping_driver_with_translator.pdf), [całkiem niezła biblioteka Arduino](https://www.pjrc.com/teensy/td_libs_AccelStepper.html)

#### MEMS - położenie i przyspieszenie
  - moją miarą dostępności elementu jest to, czy jest a) produkowany, b) dostępny na Allegro, c) dostępny w polskich sklepach internetowych, d) dostępny w polskiej dystrybucji (tme.pl, mouser.com), e) cena - kilkadziesiąt zł to za dużo (Piotrek)
  - w pełnym Cubli przydałby się kompas i żyroskop, a przy jednej ściance wystarczy nam sam żyroskop
  - jeden czujnik dla całej kostki (Wiesiek)

Propozycja: [MPU-6050](http://www.invensense.com/mems/gyro/documents/PS-MPU-6000A-00v3.4.pdf) - najtańszy na Allegro i masowo importowany, żyroskop + akcelerometr (6 osi), ma I2C i przy okazji czujnik temperatury, 25zł.

#### Mikrokontroler
  - można zaprojektować płytkę pod mikrokontroler, ale sensowniej jest wykorzystać gotowy zestaw deweloperski
  - na topie dzisiaj jest [STM32 Nucleo](http://allegro.pl/stm32-nucleo-f411re-stm32f411ret6-arm-cortex-m4-i5135239645.html) - 100MHz, Cortex M3, 58zł
  - ciekawe i nowoczesne rozwiązania na http://developer.mbed.org/platforms/

Propozycja: najtańsze Arduino (klon; ATmega) - najłatwiej się nauczyć (nam i innym), w razie potrzeby skierować się na Nucleo (np. przy LQR)

#### Hamulec
  - żeby uzyskać odpowiednio dużą siłę do podniesienia konstrukcji, to raczej musimy użyć zewnętrznego hamulca
  - oryginalne Cubli miało na początku blokadę wkładaną w światło łbów śrub wkręconych w obwód koła zamachowego, ale pewnie się całość rozsypała i teraz mają hamulec gumowy
