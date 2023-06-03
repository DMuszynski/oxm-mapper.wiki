<h2>Opis podobnych rozwiązań mapowania obiektów Java na dokumenty XML</h2>

Przykładem istniejącego rozwiązania, które w podobny sposób realizuje mapowanie obiektów klas na struktury formatu XML jest biblioteka JAXB, która zostanie omówiona na przykładzie w kolejnej części dokumentu.

<h3>Biblioteka JAVBX</h3> 
JAXB, czyli Java Architecture for XML Binding, jest specyfikacją wchodzącą w skład Javy SE pozwalającą na manipulację dokumentami XML. Najczęściej wykorzystywana jest w połączeniu ze specyfikacjami definiowania webserwisów takimi jak JAX-WS i JAX-RS. JAXB przypomina nieco frameworki do mapowania obiektowo relacyjnego takie jak Hibernate, ponieważ przy pomocy zestawu predefiniowanych adnotacji jesteśmy w stanie kontrolować wynik mapowania zarówni do dokumentu XML, jak i odwrotnego do obiektu POJO. 
 <br><br> W rzeczywistości można spotkać się z takimi aplikacjami, gdzie klasa definiująca encję JPA będzie jednocześnie oznaczona dodatkowymi adnotacjami JAXB. JAXB jest częścią platformy Java Standard Edition od wersji 6. Od wersji 2.x oparte jest ono o adnotacje Javy. Do działania JAXB wymagany jest "kontekst" (obiekt klasy JAXBContext) utworzony w oparciu o klasy z adnotacjami JAXB. Do działania nie jest natomiast potrzebny schemat.
 
JAXB definiuje zestaw adnotacji, które pozwalają na konfigurację mapowania obiektów Javy. Dzięki takiemu podejściu jest to specyfikacja nieinwazyjna i mogąca być zastosowana do już istniejących, zwykłych klas POJO bez ingerencji w ich kod. Dwie najważniejsze adnotacje to:

* <b>@XmlRootElement</b> - definiuje, że dana klasa może być mapowana na dokument XML, 
* <b>@XmlAccessorType</b> - określa, czy dostęp do składowych klasy będzie odbywał się bezpośrednio, czy poprzez metody dostępowe.

Oprócz tego można znaleźć zestaw adnotacji pozwalających określić szczegóły mapowania np. @XmlTransient wyłącza dane pole z mapowania dokumentu (analogicznie jak transient przy serializacji), @XmlAttribute mapuje na atrybut XML.

<b>Przykład działania biblioteki JAXB:</b>

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/JABX1.png]] 

Dzięki adnotacjom, JAXB będzie mógł zmapować obiekty typu Product na dokumenty w formacie XML. Warto zauważyć, że adnotacje dodane zostały na poziomie pól klasy, ale można je dodać również na poziomie getterów. Adnotacja @XmlTransient sprawi, że wartość id nie zostanie umieszczone w docelowym XMLu.

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/JABX2.png]]

W celu dokonania mapowania, w pierwszym kroku potrzebne jest stworzenie kontekst JAXB, a następnie obiektu typu Marshaller. Można dokonać jego dodatkowej konfiguracji – poprzez ustawienie np. wartości własności Marshaller.JAXB_FORMATTED_OUTPUT na true, dzięki czemu zostanie uzyskany efekt "pretty format", czyli kod będzie czytelniejszy. Marshaller posiada wiele przeciążonych wersji metody marshal więc wynik może zostać zapisać zarówno w pliku jak i konsoli, czy dowolnym innym strumieniu.

Po uruchomieniu przedstawionego wyżej fragmentu kodu programu, utworzony zostanie plik product.xml z zawartością:

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/JABX3.png]]

<h2>Opis systemu - oxm-mapper</h2>

Działanie aplikacji oparte jest na przetwarzaniu adnotacji i podobnie jak biblioteka JAXB, przypomina w swoim zachowaniu nieco frameworki do mapowania obiektowo relacyjnego, jak np. Hibernate. Przy pomocy zestawu predefiniowanych adnotacji, użytkownik jest w stanie kontrolować proces mapowania obiektów do dokumentów w formacie XML. Zestaw udostępnionych adnotacji, umożliwiają konfiguracje serializowanych klas języka Java oraz ich instancji, zachowując przy tym nieinwazyjność.

Struktura narzędzia oxm-mapper składa się z następujących elementów: <br> 

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/struktura.PNG]] 

<h3>Opis pakietów:</h3>

* <b>context</b> - jest to pakiet przechowujący interfejs oraz klasy kontekstu aplikacji. Kontekst w tym wypadku pozwala na odczytanie informacji, o każdym obiekcie java poddawanym serializacji z wykorzystaniem dodatkowo mechanizmu odczytywania wartości z przypisanych do klas i interfejsów adnotacji. Przykładami implementacji kontekstu są klasy: ElementData, ElementContext.
* <b>excepiton</b> - jest to pakiet przechowujący implementacje wyjątku InvalidXMLContextException, który zostaje wywołany po wykryciu błędnego użycia adnotacji względem serializowanego obiektu.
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

<h2>Opis wybranych elementów systemu oxm-mapper</h2>

 W oprogramowaniu zdefiniowana została klasa XmlConverter, która deklaruje parametr typu (Class) w konstruktorze, odpowiadającemu mapowanej klasie. Na podstawie przekazanego typu, zostanie utworzony wewnętrzny kontekst, którego obiekty będą następnie używane podczas procesu serializacji instancji przekazanej klasy do dokumentów formatu XML. 

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/XmlConverter.png]]

Po przekazaniu typu, będącym celem procesu serializacji, następuje utworzenie instancji klasy XmlSerializer, która dostarcza funkcjonalność mapowania obiektów typu kontekstu. Klasa ta jest również przekazywana do konstruktora serializatora, w celu utworzenia wewnętrznego obiektu kontekstu typu Context<T>, którego głównym zadaniem jest wczytywanie oraz przechowywanie danych związanych z mapowaną klasą. Obiekt kontekstu tworzony jest poprzez wywołanie statycznej metody klasy ElementContext, która przyjmuje dwa parametry: typ mapowanej klasy oraz kontekst nadrzędny (w przypadku zagnieżdżonych typów). Klasa ElementContext implementuje generyczny interfejs Context<T>, dla typu ElementData, który odpowiada za model podstawowej jednostki przechowującą dane serializowanych własności klas, oznaczonych predefiniowanymi adnotacjami. 

Interfejs Context<T> został zaprojektowany z myślą o przyszłych rozszerzeniach, jak np. dodanie obsługi mapowania obiektów do innych formatów, np. formatu JSON.

W tym celu należy dodać nową implementację interfejsu, która pozwoli na taką serializację.

Interfejs Context<T> zawiera metody służące do zarządzania obiektem danego kontekstu oraz  jego podkontekstami. Zaimplementowana została również metoda statyczna find, służąca do odnajdywania zagnieżdżonych kontekstów, w innym kontekście

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/ElementContext.png]] 

[[https://github.com/DMuszynski/oxm-mapper/blob/main/img/Context.png]] 

W chwili przekazania typu mapowanej klasy do konstruktora klasy ElementContex, zostaje rozpoczęta procedura wczytywania wszelkich danych związanych z serializowanym typem. Aplikacja w pierwszym kroku inicjalizuje pola typu tworzonego kontekstu, typu nadrzędnego oraz poziomowi głębi kontekstu. Następnie poprzez mechanizm refleksji, odczytuje on własności wszystkich oznaczonych pól, które mają zostać zmapowane na odpowiadające im tagi oraz atrybuty dokumentu XML. Pobierane są również zadeklarowane klasy oraz pola adapterów, które będą później wykorzystane w procesie konwersji nieserializowalnych typów oraz pola zagnieżdżonych referencji klas, które zostaną w odpowiedni sposób przetworzone. W kolejnym etapie tworzone są konteksty zagnieżdżonych klas występujących w klasie głównego kontekstu, które zostały w odpowiedni sposób przygotowane do procesu serializacji (oznaczone zestawem adnotacjami).

W ostatnim kroku, dzięki wykorzystaniu zebranych wcześniej danych, tworzony jest zbiór obiektów wspomnianej klasy ElementData, który będzie przechowywać kombinacje wszystkich informacji o polach, używanych w procesie serializacji. Wykorzystywane są tutaj dane o oznaczonych polach, zdefiniowanych adapterów typów czy zagnieżdżonych referencji. Dzięki takiemu podejściu, w procesie serializacji instancji klas kontekstu, dostęp do tych informacji będzie możliwy z jednego miejsca. Jest to więc kluczowy zbiór, który umożliwia późniejsze poprawne mapowanie wartości pól serializowanych obiektów.

Sam typ ElementData jest abstrakcyjną klasą, która wyodrębnia oraz przechowuje wspólne własności oraz metody, używane w dwóch jego podtypach. Wspomnianymi typami są NodeData oraz AttributeData.
 
Typ AttributeData jest odpowiedzialny za przechowywanie danych związanych z polami, które odpowiadają atrybutom dokumentu XML, natomiast typ NodeData, odpowiedzialny jest za przechowywanie danych pól, które zostaną zmapowane na tagi.

Po zainicjalizowaniu obiektu kontekstu w konstruktorze klasy XmlSerializer, obiekt typu XmlConverter, jest gotowy do użycia. Główną funkcjonalnością biblioteki jest serializacja obiektów klas do dokumentów formatu XML. W tym celu należy wywołać metodę serializer, która zwróci przygotowany wcześniej obiekt serializera. Implementuje on interfejs Serializer, który podobnie jak interfejs Context został zaprojektowany z myślą o późniejszym rozszerzeniu jego funkcjonalności w przyszłości. Interfejs serializer, deklaruje jedną metodę serialize, dostępną w dwóch wariantach przeciążenia. W pierwszym z nich po wykonaniu serializacji obiektu zwraca on dokument XML w obiekcie typu String, natomiast drugi wariant dodatkowo zapisuje wynik serializacji do pliku, ale nie zwraca przy tym wyniku samego mapowania.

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


<h2>Podsumowanie</h2>

Celem projektu było stworzenie biblioteki, która umożliwi użytkownikowi serializację obiektów dowolnej klasy języka Java do dokumentu w formacie XML. Zrealizowany i opisany projekt spełnia wszystkie wyznaczone cele oraz założone wymagania, poprzez dostarczenie oprogramowania, które pozwala użytkownikowi na wykonywanie operacji mapowania instancji dowolnych klas na struktury dokumentów formatu XML. Dzięki zastosowanie predefiniowanych adnotacji na serializowanych klasach oraz ich polach, aplikacja umożliwia szeroko konfigurowalny proces serializacji ich obiektów. Dodatkowo oprogramowanie pozwala na definiowania oraz stosowanie własnych adapterów typów, dzięki którym niekompatybilne typy mogą zostać w prosty i kontrolowany sposób przetworzone podczas procesu serializacji. Problem związany z dziedziczeniem oraz występowaniem zagnieżdżonych referencji obiektów klas, również został rozwiązany przez użycie odpowiednich adnotacji i może zostać wykorzystany przez użytkownika podczas projektowania oraz konfiguracji procesu mapowania klas. 

