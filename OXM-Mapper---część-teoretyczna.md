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


<h3>Omówienie wybranych zagadnień dotyczących projektu:</h3>



<br><br>
refleksje, adnotacje



(OXM)
W części teoretycznej powinno znaleźć się omówienie odwzorowania pomiędzy wybranym językiem obiektowym oraz XML, a w części praktycznej jego implementacja.



