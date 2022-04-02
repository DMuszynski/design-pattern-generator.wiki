# Fasada
Fasada jest strukturalnym wzorcem projektowym, który wyposaża bibliotekę, framework lub inny złożony zestaw klas w uproszczony interfejs.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/strukturalne/3.Facade-1.png?raw=true" />
</p>

## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/strukturalne/3.Facade-2.png?raw=true" />
</p>

### Zastosowanie
**Użyj wzorca Fasada gdy potrzebujesz ograniczonego, ale łatwego w użyciu interfejsu do złożonego podsystemu.**

Zazwyczaj podsystemy stają się coraz bardziej złożone z biegiem czasu. Nawet stosowanie wzorców projektowych prowadzi do przyrostu liczby klas. Podsystem może wprawdzie stać się elastyczniejszym i łatwiejszym do ponownego użycia w różnych kontekstach, ale ilość kodu konfigurującego i przygotowawczego wymagana od klienta wzrośnie. Fasada jest sposobem rozwiązania tego problemu poprzez udostępnienie skrótów do najczęściej używanych funkcji podsystemu, zgodnie z wymaganiami klienta.

**Stosuj Fasadę gdy chcesz ustrukturyzować podsystem w warstwy.**

Twórz fasady by zdefiniować punkty wejścia do każdego poziomu podsystemu. Możesz ograniczyć sprzęgnięcie pomiędzy wieloma podsystemami, zmuszając je do komunikacji ze sobą wyłącznie poprzez fasady.

Dla przykładu, wróćmy do naszego frameworku konwersji wideo. Można go podzielić na dwie warstwy: związaną z obrazem i związaną z dźwiękiem. Dla każdej z warstw możesz utworzyć fasadę i sprawić, by klasy każdej warstwy komunikowały się ze sobą za pośrednictwem tych fasad. Takie podejście przypomina wzorzec Mediator.

### Zalety i wady
**Zalety:**
* Można odizolować kod od złożoności podsystemu.

**Wady:**
* Fasada może stać się boskim obiektem sprzężonym ze wszystkimi klasami aplikacji.

### Powiązania z innymi wzorcami
* Fasada definiuje nowy interfejs istniejącym obiektom, zaś Adapter zakłada zwiększenie użyteczności zastanego interfejsu. Adapter na ogół opakowuje pojedynczy obiekt, zaś Fasada obejmuje cały podsystem obiektów.
* Fabryka abstrakcyjna może służyć jako alternatywa do Fasady gdy jedyne co chcesz zrobić, to ukrycie przed kodem klienckim procesu tworzenia obiektów podsystemu.
* Pyłek przedstawia sposób na stworzenie wielkiej liczby małych obiektów, zaś Fasada na stworzenie pojedynczego obiektu reprezentującego cały podsystem.
* Fasada i Mediator mają podobne zadania: służą zorganizowaniu współpracy pomiędzy wieloma ściśle sprzęgniętymi klasami.
> * Fasada definiuje uproszczony interfejs podsystemu obiektów, ale nie wprowadza nowej funkcjonalności. Podsystem jest nieświadomy istnienia fasady. Obiekty w obrębie podsystemu mogą komunikować się bezpośrednio.
> * Mediator centralizuje komunikację pomiędzy komponentami podsystemu. Komponenty wiedzą tylko o obiekcie mediator i nie komunikują się ze sobą bezpośrednio.
* Klasa Fasada może często być przekształcona w Singleton, ponieważ pojedynczy obiekt fasady jest w większości przypadków wystarczający.
* Fasada przypomina wzorzec Pełnomocnik w tym sensie, że oba buforują złożony podmiot i inicjalizują go samodzielnie. W przeciwieństwie do Fasady, Pełnomocnik ma taki sam interfejs jak obiekt udostępniający usługę który ją reprezentuje, co czyni je wymienialnymi.