##  Pobieram Java SDK w wersji 1.8 (Java SE Development Kit 8u161) 

[http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

##  Instaluje IDE (preferujemy IntelliJ IDEA)

[https://www.jetbrains.com/idea/](https://www.jetbrains.com/idea/)

##  Ustawienie SDK w IDE

W oknie startowym IntelliJ klikamy "Create New Project", następnie w prawym górnym rogu wciskamy przycisk "New",
wybieramy JDK i wskazujemy katalog w którym zainstalowaliśmy Java SDK.

##  Połączenie GitHub w IntelliJ

Wciskamy kombinacje klawiszy "Ctrl+Alt+S" , z panelu po lewej rozwijamy "Version Control", zaznaczamy "GitHub".
w "Auth Type" zaznaczamy Password, wpisujemy swoje dane z konta GitHub i przyciskiem "Test" sprawdzamy czy 
mamy połączenie.

**Ale po co jak mamy terminal...** 

### Pobieram repozytorium 

Na ekranie startowym IntelliJ wciskamy "Check out from Version Control", wybieramy "Git".
W polu URL wybieramy "https://github.com/Dyzio18/office-management-system.git" a w polu
"Directory" wskazujemy gdzie chcemy sklonować repozytorium.
Po szczegółowe informacje zachęcam do przeczytania tego rozdziału:
https://www.jetbrains.com/help/idea/manage-projects-hosted-on-github.html


## Baza danych (MySQL)

Połączenie z BD:
[https://dev.mysql.com/downloads/connector/j/](https://dev.mysql.com/downloads/connector/j/)

Polecam pobrać sobie program MySQL Workbench do zarządzania bazą danych , którą potem można
zaimportować do phpMyAdmin.
https://dev.mysql.com/downloads/file/?id=474210

## Lokalna baza danych

Jeżeli ktoś potrzebuje dla własnych potrzeb lub też testów może skorzystać z oprogramowania MAMP. Link : 
https://www.mamp.info/en/downloads/
W czasie instalacji odznaczamy opcję dotyczącą MAMP PRO.
Po uruchomieniu wciskamy przycisk "Open start page", następnie w górnym menu klikamy "Tools" i naciskamy
przycisk "phpMyAdmin". Otwiera nam się okno w którym możemy po lewej stronie tworzyć nowe bazy danych. 
 
