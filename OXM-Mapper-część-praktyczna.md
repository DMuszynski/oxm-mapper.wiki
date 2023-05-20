<h2>Skrócony opis systemu: oxm-mapper</h2>

Struktura narzędzia oxm-mapper składa się z następujących elementów: <br> 

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/struktura.PNG]] 

<h3>Opis pakietów:</h3>

* <b>context</b> - jest to pakiet przechowujący interfejs oraz klasy kontekstu aplikacji. Kontekst w tym wypadku pozwala na odczytanie informacji, o każdym obiekcie java poddawanym serializacji z wykorzystaniem dodatkowo mechanizmu odczytywania wartości z przypisanych do klas i interfejsów adnotacji. Przykładami implementacji kontekstu są klasy: ElementData, ElementContext.
* <b>excepitons</b> - jest to pakiet przechowujący implementacje wyjątku InvalidXMLContextException, który zostaje wywołany po wykryciu błędnego użycia adnotacji względem serializowanego obiektu.
* <b>samples</b> - jest to pakiet zawierający hierarchie klas małej firmy kurierskiej, oznaczonej adnotacjami sterylizatora oraz wykorzystywanej do przetestowania działania narzędzia.
* <b>serializer</b> - jest to klasa zawierająca interfejs oraz implementacje serializatora. Serializator w tym wypadku odczytuje zawartość wygenerowanego względem hierarchii klas kontekstu i przeprowadza względem każdego zagnieżdżonego w nim obiektu serializacje do formatu znaczników XML.
* <b>tools</b> - jest to pakiet zawierający implementację klas pomocniczych. W tym wypadku obsługujących mechanizm loggowania zdarzeń biblioteki Log4j.

<h3>Pozostałe ważne pliki i foldery</h3>

* <b>Folder resource/xml</b> -w nim przechowywane są pliki XML dotyczące skonwertowanych z języka Java obiektów na język znaczników XML.
* <b>pom.xml</b> - plik pozwalający na budowanie projektu. Zawiera informacje konfiguracyjne projektu oraz wszystkie odnośniki do zaciągnietych bibliotek wykorzystywanych w projekcie. 


<h2>Opis wybranych elementów systemu</h2>
