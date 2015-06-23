## Wolnostojący nagłówek TEI („free-standing TEI header”) dla dzieła Kazimierza Twardowskiego „O czynnościach i wytworach”

### Opis zadania

Nagłówek TEI („TEI header”) do wersji PDF dzieła „O czynnościach i wytworach” Kazimierza Twardowskiego jest zbiorem metadanych sporządzonym na potrzeby projektu e-LV (Archives Numériques de l’École de Lvov et de Varsovie), cf. [1]. Metadane zostały wyekstrahowane ze zbioru tagów Dublin Core towarzyszącemu skanowi [2] oraz bezpośrednio z pliku PDF w wersji z 9 marca 2015. Pierwsze wersje nagłówka zostały sporządzone przez dra Piotra Bańskiego w ramach seminarium DELab UW i Instytutu Filozofii UW “Humanistyka Cyfrowa – Projekty, Ludzie, Teoria” (3501-S-HUMCYFR-OG), koordynowanego przez prof. Wiolettę Miśkiewicz.

Struktura nagłówka jest wynikiem poprzednich doświadczeń dra Bańskiego zebranych przy różnych projektach cyfrowych; została ona przedyskutowana na liście TEI-L oraz przedstawiona na zajęciach seminaryjnych. Nagłówek może być dalej opracowywany (może np. zostać zagnieżdżony w nagłówku opisującym plik tekstowy powstały z obecnego PDF-a w rezultacie OCR) oraz modyfikowany – np. dostosowany do skanu innego egzemplarza dzieła Twardowskiego (z własnoręcznie naniesionymi notatkami Autora). Naniesione na niego zostaną także zmiany wprowadzone w przyszłych wydaniach TEI Guidelines. Warto zaznaczyć, że z uwagi na to, że nagłówek jest umieszczony w otwartym serwisie GitHub [3], modyfikować może go każdy, albo na swoje potrzeby, albo poprzez zgłaszanie propozycji modyfikacji oryginału w ramach systemu kontroli wersji git (na którym opiera się GitHub).

Zastosowany w nagłówku schemat XML odpowiada z grubsza popularnemu schematowi “TEI Lite” [4], wzbogaconemu o elementy konieczne do opisania pliku PDF odpowiednimi informacjami, określającymi m.in. typ MIME opisywanego pliku, jego rozmiar, ale także umożliwiającymi ustrukturyzowany opis źródła za pomocą elementu `<biblStruct>`. Modyfikacje TEI Lite opisane są dwojako: krótko, prozą, w elemencie `<revisionDesc>` wewnątrz samego nagłówka oraz w sposób czytelny dla specjalistów oraz dla procesora TEI – czyli w obligatoryjnie towarzyszącym każdemu projektowi TEI tzw. „pliku ODD”[5], w tym wypadku nazwanym `TEILite4Twardowski.xml` [6].

Nagłówek TEI użyty do opisu pliku PDF musi z natury rzeczy być od opisywanego przez siebie obiektu odseparowany, a więc jest to tzw. „free-standing header”, co można przetłumaczyć np. jako „nagłówek wolnostojący”. Okazuje się, nieco paradoksalnie, że omawiany tu nagłówek jest tworem dość nowatorskim – po latach promowania wolnostojących nagłówków, część społeczności TEI odeszła od tego typu zastosowań, zapewne przynajmniej po części w związku z rozwojem schematów i systemów dedykowanych na potrzeby przechowywania i obróbki metadanych związanych z obiektami innymi niż XML TEI. Rok 2015 może być pod tym względem przełomowy, zarówno dzięki obiecanemu na czerwiec 2015 wprowadzeniu elementu `<xenoData>`, umożliwiającego użycie „obcych” formatów wewnątrz nagłówka TEI, a być może także dzięki omawianemu tu nagłówkowi, który używa elementu `<facsimile>` na potrzeby mocnego dowiązania opisu metadanych do przedmiotu tego opisu. Publiczną część dyskusji, która wywiązała się w trakcie tworzenia nagłówka, można odnaleźć w archiwach listy TEI-L [7], [8].

Sposób dostosowania TEI Lite na potrzeby sporządzenia schematu dla nagłówka, a także elementy infrastruktury TEI oraz sposoby kontaktowania się ze społecznością TEI posłużyły jako ilustracja do wykładu i dyskusji w trakcie dwóch warsztatow wspomnianego wyżej seminarium „Humanistyka Cyfrowa”.  

Zadanie zostało sfinansowane w ramach mikrograntu DELab.

### Opis znakowania
Nagłówek jest pierwszym elementem każdego opisu TEI, a więc należy szukać go na samym początku każdego dokumentu, najczęściej wewnątrz tagów `<teiHeader>` (czasem nagłówek może kryć się w elemencie `<xi:include>`, będącym praktycznie dyrektywą dla parsera XML, skutkującą zastąpieniem elementu `<xi:include>` inną, wskazaną zawartością -- przykład takiego użycia można znaleźć w opisie Narodowego Korpusu Języka Polskiego (NKJP): [9]). Pełna dokumentacja nagłówka stanowi osobny rozdział "TEI Guidelines" [10]. Świetny opis dydaktyczny można znaleźć w serwisie "TEI by Example" [11].

W najbardziej typowym dokumencie TEI, po nagłówku następuje element `<text>`, zawierający znakowany tekst danego utworu. W dokumencie tutaj opisywanym jest nieco inaczej -- nie zawiera on tekstowej postaci dzieła Twardowskiego, a jedynie odnośnik do jego wersji elektronicznej, w PDF. Stąd, zamiast `<text>`, używam elementu `<facsimile>` [12], zawierającego element `<media>`, wskazujący na plik PDF oraz podający podstawowe informacje istotne dla znalezienia w systemie aplikacji odpowiedniej do obsługi tego typu plików (tzw. MIME type).

Formalnym wymogiem "Guidelines" dotyczącym każdego nagłówka jest aby składał się on przynajmniej z elementu `<fileDesc>`, który z kolei musi zawierać element `<titleStmt>`, `<publicationStmt>` oraz `<sourceDesc>`.

`<fileDesc>` to skrót dla "file description" -- oznacza miejsce, w którym musi się znaleźć opis danego dokumentu czy ogólniej obiektu w wersji cyfrowej. W naszym przypadku jest to opis pliku PDF, a nie samego dzieła Twardowskiego -- to jest szczególnie istotne gdy spojrzymy na pierwszy obligatoryjny element wewnątrz `<fileDesc>`, a mianowicie `<titleStmt>`.

#### `<titleStmt>`
Ten element podaje szeroko pojęte informacje tytułowe, a więc sam tytuł wersji elektronicznej (stąd afiks 'wydanie cyfrowe') oraz informacje o osobach i instytucjach odpowiedzialnych za powstanie tej wersji. Informacje o zakresie/rodzaju wkładu mogą być wyrażone albo za pomocą wyspecjalizowanych elementów typu `<author>` czy `<sponsor>`, albo za pomocą elementu `<respStmt>`, który pozwala na określenie dodatkowych ról. W tym przypadku wyróżniony został np. Autor oryginału dzieła. Warto zwrócić uwagę na jeszcze dwa szczegóły tego akurat elementu:

            <respStmt>
               <resp>autor oryginału</resp>
               <name xml:id="KaTw">Kazimierz Twardowski</name>
               <!-- tu należy dodać ref zewn.-->
            </respStmt>

Atrybut `@xml:id` nadaje identyfikator elementowi `<name>`. Późniejsze odwołania do Twardowskiego wewnątrz nagłówka będą używały atrybutu `@ref` o tej dokładnie wartości, aby podkreślić, że zbieżność imienia i nazwiska nie jest przypadkowa. Ten mechanizm pozwala na wyrażenie informacji o tożsamości danego elementu (a pośrednio i jego zawartości, a więc w tym przypadku nazwiska) w obrębie jednego pliku elektronicznego. Rodzi się jednak pytanie o to, jak upewnić się, że element `<name xml:id="KaTw">Kazimierz Twardowski</name>` z niniejszego nagłówka odnosi się do tej samej postaci co przykładowy element `<name xml:id="KazTwa">Kazimierz Twardowski</name>` z innego nagłówka. Tego typu tożsamość można wyrazić poprzez odwołanie się do zewnętrznej, oficjalnej listy/katalogu autorów, z jednoznacznym identyfikatorem. Najprościej byłoby do tego celu użyć atrybutów z przestrzeni `dcr` [13], a w szczególności `@dcr:ValueDatcat` -- o ile znalibyśmy jednoznaczny identyfikator Kazimierza Twardowskiego w jakimś ogólnie uznanym katalogu. W trakcie zajęć seminaryjnych pozostawiliśmy kwestię odnalezienia takiego katalogu nieokreślonej przyszłości.



[1]: http://www.elv-akt.net/ 

[2]: http://www.elv-akt.net/fichiers/archives/kazimierz_twardowski/publications/13_o_czynnosciach_i_wytworach.pdf 

[3]: https://github.com/bansp/Twardowski/

[4]: http://www.tei-c.org/Guidelines/Customization/Lite/ 

[5]: http://wiki.tei-c.org/index.php/ODD 

[6]: https://github.com/bansp/Twardowski/blob/master/O_czynnosciach/tei_lite4Twardowski.xml 

[7]: https://listserv.brown.edu/archives/cgi-bin/wa?A2=tei-l;9892d91e.1502 

[8]: https://listserv.brown.edu/archives/cgi-bin/wa?A2=tei-l;62152f9.1502 

[9]: http://nlp.ipipan.waw.pl/TEI4NKJP/example_all_levels/text_structure.xml

[10]: http://www.tei-c.org/release/doc/tei-p5-doc/en/html/HD.html

[11]: http://www.teibyexample.org/

[12]: http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-facsimile.html

[13]: http://www.tei-c.org/release/doc/tei-p5-doc/en/html/ref-att.datcat.html