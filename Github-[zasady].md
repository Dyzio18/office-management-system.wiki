# TL;DR

1. `git pull`
2. `git branch`
3. Jeśli nie jestem na swojej gałęzi to `git checkout <twoj_branch>` 
4. Dopiero teraz mozemy zacząć pisać kod...
5. **Nie pracujemy na master**, wszelkie stabilne zmiany idą na branch `dev` a dopiero później na master

## Branch

Gdy rozpoczynamy prace sprawdź na jakim branchu jesteś. Pamiętaj to **ważne!**. 

`git branch` 

Powinieneś zobaczyć Twoją aktualną gałąź i pozostałe (lokalne).
Żeby zobaczyć wszystkie branche (zdalne) to `git branch -a` 
Jeżeli nie jesteś na swojej gałęzi to przejdziesz na nią poleceniem `git checkout <twoj_branch>` upewnij się czy na pewno jesteś na odpowiednim branchu. Jeżeli chcesz utworzyć nowy branch to wykonaj polecenie `git branch <nazwa>` 

Pamiętaj żeby nie pracować na głównym branchu **dev** oraz **master** - tam wrzucamy stabilne i sprawdzone rozwiązania.
Nazwy branchy też są ważne. Nie nazywaj go _robert-branch_ albo _poprawka_ czy coś w tym stylu. Nazwa brancha jest ważna bo odnosi sie do tego co na nim robimy. 

Dobre nazwy to:
_feature/login_ , _feature/admin-panel_ , _bug/auth-user_, po takich nazwach widzimy nad jaką funkcjonalnością pracujemy.
wiecej możecie przeczytać [tutaj](https://gist.github.com/digitaljhelms/4287848) oraz tu [dobre praktyki [github]](https://github.com/agis/git-style-guide)

Dodatkowo każdy branch to osobna funkcjonalność. Pozwoli nam to na prace bez zbędnych konfliktów. Pamiętaj że możesz nie być jedyną osobą która pracuje nad tym plikiem. Dlatego ważne jest to by mądrze rozdzielić pracę między siebie i nie mieszać zbytnio w kodzie całego projektu jeśli nie potrzebujemy tego robić. 

### Podsumowanie: 

* Zawsze zaczynamy prace od ściągnięcia aktualnego kodu z repo `git pull`
* Nazwy powinny być wymowne i jednoznacznie określać co robimy.
* Każdy branch to oddzielna funkcjonalność. Pracujemy nad jedną rzeczą by zredukować występowanie konfliktów.


## Commit 

Pamietaj zeby commit miał odpowiednią nazwe. Treść powinna odnosić sie do tego **co zrobiliśmy** a nie koniecznie jak. 
Proponowałbym angielskie nazewnictwo choć tutaj przy takim projekcie nie jest to konieczne.
* Q: Dlaczego nazywać swoje commity i po co to komu?
* A: Żeby kod i repozytorium było uporządkowanie i czytelne.

Ta komenda dodaje wszystkie zmiany i dodaje message do commita `git commit -am 'remove invalid default value' `

Ale lepiej dodawajcie commity w taki sposób:
1. Sprawdzam zmiany `git status`
2. Dodaje zmiany `git add <path1/plik1> <path2/plik1> <path2/plik2>`
3. `git commit -m 'twoja nazwa commita'`

Taka kolejność umożliwia nam dodanie tylko tych plików które chcemy. Chroni nas to przed dodaniem jakiś niepożądanych zmian i wystąpieniem konfliktów.
[Rejestrowanie zmian w repozytorium](https://git-scm.com/book/pl/v1/Podstawy-Gita-Rejestrowanie-zmian-w-repozytorium)

## Pull request

Po dodaniu commitów i wrzuceniu tego brancha na serwer (repozytorium zdalne) przychodzi czas na połączenie naszych zmian ze zmianami innych osób. Możemy to robić na kilka sposobów poniżej przedstawie jeden z nich. Myślę że jest to najbezpieczniejsza metoda która pozwala na dosyć sprawną prace w grupie. 
Gdy już mamy zmiany na naszym branchu lokalnie robimy `git push` . Gdy pierwszy raz wrzucamy naszego brancha 
będziemy musieli wykonać jeszcze jedną komende (wyswietli sie w konsoli).
Gdy już w zdalnym repozytorium mamy nasze zmiany na naszej gałęzi nadchodzi czas wrzucenia ich na **dev**. Robimy pull request. Przechodzimy na naszą gałąź i klikamy guzik: 

![pull request 1](https://patryk-nizio.pl/files/img/github-poradnik/pull_request.PNG)

Następnie wybieramy do jakiego brancha mamy dołączyć nasze zmiany. Nie wrzucamy ich na **master** bo to jest branch na którym chcemy hostować naszą stabilną wersje i robimy to dopiero gdy zakończymy jakiś większy etap. Jeżeli juz skończyliśmy daną funkcjonalność albo naszych zmian potrzebuje ktoś inny wrzucamy to na branch **dev**.  

![pull request 1](https://patryk-nizio.pl/files/img/github-poradnik/pull_request-1.PNG)

Wybieramy do jakiego brancha chcemy dołączyć nasze zmiany [1].
Jeżeli wszystko jest okej [3] i nie ma konfliktów to kontynuujemy. Jeżeli są konflikty najpierw musimy je rozwiązać i wybrać odpowiednie fragmenty w kodzie. Następnie wpisujemy tytuł commita [4] i dłuższy komentarz [5] czego on dotyczył. 
Dalej Przydzielamy osoby by zrobiły **review** i możemy oznaczyć odpowiednie pola. 
Reviewer to osoba która zaakceptuje nasze zmiany i da "zielone światło". Jest to dobra praktyka żeby ktoś poza nami sprawdził nasz kod. Po tym wszystim tworzymy pull request [7]

![pull request 2](https://patryk-nizio.pl/files/img/github-poradnik/pull_request-2.PNG) 

Zostaniemy przekierowani na strone danego pull requestu. Teraz czekamy aż ktoś sprawdzi je i zaakceptuje. Od tego momentu Twoje zmiany zostaną połączone z główną częscią projektu.


Wizualizacja naszych branchy: [https://github.com/Dyzio18/office-management-system/network](https://github.com/Dyzio18/office-management-system/network)