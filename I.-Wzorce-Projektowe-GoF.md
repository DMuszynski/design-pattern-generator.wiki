## Wzorce projektowe GoF

Początkowo Banda Czterech założyła, że istnieją dwa podstawowe rodzaje klasyfikacji wzorców. Pierwsza z nich dotyczy rodzaju wzorca i opisuje to, co on robi. Według tego kryterium wzorce możemy podzielić na trzy rodziny:

* **kreacyjne** (konstrukcyjne) – opisujące proces tworzenia nowych obiektów; ich zadaniem jest tworzenie, inicjalizacja oraz konfiguracja obiektów, klas oraz innych typów danych;
* **strukturalne** – opisujące struktury powiązanych ze sobą obiektów;
* **czynnościowe** (behawioralne, operacyjne) – opisujące zachowanie i odpowiedzialność współpracujących ze sobą obiektów.

Drugi model dzieli wzorce na kategorie według ich zakresów. Kategoryzacja polega na określeniu czy wzorzec dotyczy klas, czy obiektów. Tutaj wzorce dzielimy na:

* **klasowe** – opisujące statyczne związki pomiędzy klasami;
* **obiektowe** – opisujące dynamiczne związki pomiędzy obiektami.

Uwzględniając powyższe założenia klasyfikacja podstawowych wzorców wygląda następująco:

### Wzorce kreacyjne
* Budowniczy (obiektowy),
* Fabryka abstrakcyjna (obiektowy),
* Metoda wytwórcza (klasowy),
* Prototyp (obiektowy),
* Singleton (obiektowy);

### Wzorce strukturalne
* Adapter (klasowy oraz obiektowy),
* Dekorator (obiektowy),
* Fasada (obiektowy),
* Kompozyt (obiektowy),
* Most (obiektowy),
* Pełnomocnik (obiektowy),
* Pyłek (obiektowy);

### Wzorce czynnościowe/operacyjne
* Łańcuch zobowiązań/odpowiedzialności (obiektowy),
* Polecenie (obiektowy),
* Interpreter (klasowy),
* Iterator (obiektowy),
* Mediator (obiektowy),
* Pamiątka/Memento (ang. Memento) (obiektowy),
* Metoda szablonowa (ang. template method) (klasowy),
* Obserwator (obiektowy),
* Stan (obiektowy),
* Strategia (obiektowy),
* Odwiedzający/Wizytator (ang. visitor) (obiektowy),
* Zabór Zasobu Jest Inicjalizacją (obiektowy).