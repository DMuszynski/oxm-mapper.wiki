<h1>Object XML Mapper (OXM)</h1>

<b><i>Object XML Mapper</i></b> jest to autorska implementacja konwertera służącego do odwzorowywania hierarchii powiązanych plików napisanych w języku obiektowym <b>Java</b> na ich strukturalną reprezentacje w uniwersalnym języku znaczników XML.<br>

<h3>Cechy systemu:</h3>

* System generuje kod XML na podstawie typów języka Java przy użyciu mechanizmu refleksji 
* System wykorzystuje mechanizm adnotacji do odczytywania metadanych z konkretnych elementów hierarchii klas obiektowych
* System odczytuje dane z atrybutów będącymi reprezentacją:
  * Klas prymitywnych, 
  * Klas obiektowych (zarówno tych zdefiniowanych np. LocalDateTime, jak również utworzonych przez użytkownika)
  * Kolekcji poprzednio opisanych atrybutów
* System obsługuje mechanizm dziedziczenia klas,
* System został zaimplementowany w języku Java z wykorzystaniem frameworków: 
  * Lombok - jest biblioteką Javy, która w znaczącym stopniu ułatwia definiowanie klas, szczególnie klas modelu
  * Log4J - biblioteka języka programowania Java służąca do tworzenia logów podczas działania aplikacji
  * Apache Commons - biblioteki języka programowania Java służące do określonego celu, np. posiada narzędzia walidacji obiektów typu String.

***
<h3>Słownik pojęć dotyczący zagadnień zawartych w dokumentacji projektu:</h3>

* <b><i>Refleksja</i></b> - definiuje proces, dzięki któremu program komputerowy może być modyfikowany w trakcie działania w sposób zależny od własnego kodu oraz od zachowania w trakcie wykonania.

* <b><i>Adnotacje</i></b> - w języku programowania Java są składniową formą metadanych, które mogą zostać dodane do kodu źródłowego. 
Klasy, metody, zmienne, parametry czy też moduły mogą zostać oznaczone adnotacjami. Tak jak tagi w dokumentacji Javy, adnotacje mogą być odczytywane z plików źródłowych, jednak w przeciwieństwie do nich, adnotacje mogą być wbudowane oraz odczytywane z plików o rozszerzeniu .class generowanych przez kompilator. Pozwala to na pozostawienie ich w kodzie przez maszynę wirtualną javy w trakcie wykonywania się programu, a następnie odczytanie ich za pomocą refleksji. Możliwe jest tworzenie meta-adnotacji z tych już istniejących w Javie

* <b><i>Serializacja</i></b> - w programowaniu proces przekształcania obiektów, tj. instancji określonych klas, do postaci szeregowej, czyli w strumień bajtów, z zachowaniem aktualnego stanu obiektu. Serializowany obiekt może zostać utrwalony w pliku dyskowym, przesłany do innego procesu lub innego komputera poprzez sieć.

* <b><i>XML (eXtensible Mark-up Language)</i></b> - jest uniwersalnym metajęzykiem, umożliwiającym zapisywanie danych wraz z ich strukturą. Funkcjonalność ta realizowana jest przez użycie znaczników (tagów) oraz ich atrybutów, w których zapisywane są konkretne wartości. Pod tym względem sposób zapisu struktury dokumentu XML-owego zbliżony jest do stosowanego w języku HTML systemu znaczników.

***
https://pl.wikipedia.org/wiki/Adnotacja_(Java)<br>
https://pl.wikipedia.org/wiki/Serializacja<br>
https://pl.wikipedia.org/wiki/Mechanizm_refleksji<br>
https://www.edi.pl/dokumenty-edi/xml<br>

