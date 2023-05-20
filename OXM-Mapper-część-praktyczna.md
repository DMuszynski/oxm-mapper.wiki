<h2>Skrócony opis systemu: oxm-mapper</h2>

Struktura narzędzia oxm-mapper składa się z następujących elementów: <br> 

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/struktura.PNG]] 

<h3>Opis pakietów:</h3>

* <b>context</b> - jest to pakiet przechowujący interfejs oraz klasy kontekstu aplikacji. Kontekst w tym wypadku pozwala na odczytanie informacji, o każdym obiekcie java poddawanym serializacji z wykorzystaniem dodatkowo mechanizmu odczytywania wartości z przypisanych do klas i interfejsów adnotacji. Przykładami implementacji kontekstu są klasy: ElementData, ElementContext.
* <b>excepitons</b> - jest to pakiet przechowujący implementacje wyjątku InvalidXMLContextException, który zostaje wywołany po wykryciu błędnego użycia adnotacji względem serializowanego obiektu.
* <b>samples</b> - jest to pakiet zawierający hierarchie klas małej firmy kurierskiej, oznaczonej adnotacjami sterylizatora oraz wykorzystywanej do przetestowania działania narzędzia.
* <b>serializer</b> - jest to klasa zawierająca interfejs oraz implementacje serializatora. Serializator w tym wypadku odczytuje zawartość wygenerowanego względem hierarchii klas kontekstu i przeprowadza względem każdego zagnieżdżonego w nim obiektu serializacje do formatu znaczników XML.
* <b>tools</b> - jest to pakiet zawierający interfejsy i implementację względem adnotacji wykorzystywanych do wydobywania informacji o serializowanych obiektach. 

<h3>Pozostałe ważne pliki i foldery</h3>

* <b>Folder resource/xml</b> -w nim przechowywane są pliki XML dotyczące skonwertowanych z języka Java obiektów na język znaczników XML.
* <b>pom.xml</b> - plik pozwalający na budowanie projektu. Zawiera informacje konfiguracyjne projektu oraz wszystkie odnośniki do zaciągnietych bibliotek wykorzystywanych w projekcie. 

<h2>Opis adnotacji wykorzystywanych w projekcie</h2>

* <b>@Node</b> - Adnotacja przechwytująca nazwę pola w klasie. Węzły reprezentują pola opakowane
* <b>@NodeAdapter</b> - Adnotacja przechwytująca typ klasy pola, który reprezentuje obiekty wbudowane Javy. Wykorzystywana jest do wykrywania i konwertowania na String obiektów typu np. LocalDate
* <b>@Property</b> - Adnotacja przechwytująca nazwę pola w klasie. Reprezentuje typy proste oraz typ String.
* <b>@RootNode</b> - Adnotacja przechwytująca nazwę klasy, wykorzystywanej w ramach referencji do pola oznaczonego adnotacją @Node. Jest jej rodzicem i definiuje zagnieżdżenie obiektu jednej klasy w innej.
* <b>@RootMapRef</b> - Adnotacja przechwytująca metadane odnośnie map obiektów.

<h2>Przykład implementacji hierarchii klas wykorzystujących powyższe adnotacje</h2>

Dla przykładu stworzono hierarchie klas reprezentujących małą firmę kurierską. <br>
* Klasa reprezentująca adres (Address) wykorzystywana jest zarówno do opisu lokalizacji dostawy oraz do opisu zamieszkania Osób (np. Courier czyli osoba kuriera).

  * Wykorzystuje ona zarówno adnotacje <b>@Property</b> do opisu typów prostych oraz wartości typu String oraz <b>@RootNode</b> w celu odczytania kolejnych zagnieżdżeń (w przypadku wykorzystania obiektu klasy jako pola bądź kolekcji).

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/Address.PNG]]

* Klasa reprezentująca Osobę (Person) wykorzystywaną względem rozszerzania klasy Courier.

  * Wykorzystuje ona zarówno adnotacje <b>@Property</b>(typy proste, String), <b>@RootNode</b>(Obsługa dziedziczenia, zagnieżdżeń), <b>@Node</b> (jako oznaczenie obiektów zagnieżdżonych).

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/person.PNG]]

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/DateAdapter.PNG]]

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/Vehicle.PNG]]

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/Shipping.PNG]]

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/Delivery.PNG]]

<h2>Opis wybranych elementów systemu oxm-mapper</h2>
