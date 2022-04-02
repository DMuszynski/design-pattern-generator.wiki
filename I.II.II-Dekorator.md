# Dekorator
Dekorator to strukturalny wzorzec projektowy pozwalający dodawać nowe obowiązki obiektom poprzez umieszczanie tych obiektów w specjalnych obiektach opakowujących, które zawierają odpowiednie zachowania.

<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/strukturalne/2.Decorator-1.png?raw=true" />
</p>

## Struktura
<p align="center">
<br> <img src="https://github.com/DMuszynski/design-pattern-generator/blob/main/wiki/strukturalne/2.Decorator-2.png?raw=true" />
</p>

### Zastosowanie
**Stosuj wzorzec Dekorator gdy chcesz przypisywać dodatkowe obowiązki obiektom w trakcie działania programu, bez psucia kodu, który z tych obiektów korzysta.**

Dekorator pozwala ustrukturyzować logikę biznesową w formie warstw, tworząc dekorator dla każdej warstwy i składać obiekty z różnymi kombinacjami tej logiki w czasie działania programu. Kod klienta może traktować wszystkie obiekty w taki sam sposób, ponieważ wszystkie są zgodne pod względem wspólnego interfejsu.

**Stosuj ten wzorzec gdy rozszerzenie zakresu obowiązków obiektu za pomocą dziedziczenia byłoby niepraktyczne, lub niemożliwe.**

Wiele języków programowania posiada słowo kluczowe final, za pomocą którego uniemożliwia się dalsze rozszerzanie klasy. W przypadku klasy finalnej, jedynym sposobem na ponowne wykorzystanie istniejącego zachowania jest opakowanie jej nakładkami swojego autorstwa — zgodnie ze wzorcem Dekorator.

### Zalety i wady
**Zalety:**
*  Można rozszerzać zachowanie obiektu bez tworzenia podklasy.
*  Można dodawać lub usuwać obowiązki obiektu w trakcie działania programu.
*  Możliwe jest łączenie wielu zachowań poprzez nałożenie wielu dekoratorów na obiekt.
*  Zasada pojedynczej odpowiedzialności. Można podzielić klasę monolityczną, która implementuje wiele wariantów zachowań, na mniejsze klasy.

**Wady:**
*  Zabranie jednej konkretnej nakładki ze środka stosu nakładek jest trudne.
*  Trudno jest zaimplementować dekorator w taki sposób, aby jego zachowanie nie zależało od kolejności ułożenia nakładek na stosie.
*  Kod wstępnie konfigurujący warstwy może wyglądać brzydko.

### Powiązania z innymi wzorcami
* Adapter zmienia interfejs istniejącego obiektu, zaś Dekorator rozszerza go bez zmiany interfejsu. Ponadto Dekorator wspiera rekursywną kompozycję, co nie jest możliwe gdy zastosuje się Adapter.
* Adapter wyposaża “opakowywany” obiekt w inny interfejs, Pełnomocnik w taki sam, zaś Dekorator wprowadza rozszerzony interfejs.
* Łańcuch zobowiązań i Dekorator mają bardzo podobne struktury klas. Oba wzorce bazują na rekursywnej kompozycji w celu przekazania obowiązku wykonania przez ciąg obiektów. Istnieją jednak kluczowe różnice.
* Obsługujący Łańcucha zobowiązań mogą wykonywać działania niezależnie od siebie. Mogą również zatrzymać dalsze przekazywanie żądania na dowolnym etapie. Z drugiej strony, różne Dekoratory mogą rozszerzać obowiązki obiektu zachowując zgodność z interfejsem bazowym. Dodatkowo, dekoratory nie mają możliwości przerwania przepływu żądania.
* Kompozyt i Dekorator mają podobne diagramy struktur ponieważ oba bazują na rekursywnej kompozycji w celu zorganizowania nieokreślonej liczby obiektów.
* Dekorator przypomina Kompozyt, ale posiada tylko jeden element podrzędny. Ponadto, kolejną różnicą jest to, że Dekorator przypisuje dodatkowe obowiązki opakowywanemu obiektowi, zaś Kompozyt jedynie “sumuje” wyniki otrzymane od elementów podrzędnych.
* Wzorce mogą też współpracować: Dekorator może służyć rozszerzeniu zachowania określonego obiektu w drzewie Kompozytowym
* Projekty intensywnie korzystające ze wzorców Kompozyt i Dekorator mogą skorzystać również na zastosowaniu Prototypu. Zastosowanie tego wzorca pozwala klonować złożone struktury zamiast konstruować je ponownie od zera.
* Dekorator pozwala zmienić otoczkę obiektu, zaś Strategia jej wnętrze.
* Dekorator i Pełnomocnik mają podobne struktury, ale inne cele. Oba wzorce bazują na zasadzie kompozycji — jeden obiekt deleguje część zadań innemu. Pełnomocnik dodatkowo zarządza cyklem życia obiektu udostępniającego jakąś usługę, zaś komponowanie Dekoratorów leży w gestii klienta.