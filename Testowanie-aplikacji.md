# Testowanie aplikacji

_Ta strona wymaga jeszcze uzupełnienia. Postaram się co jakiś czas uzupełniać tą sekcje_

## Why?
Testy dają pewność siebie przy pisaniu kodu. Nie musimy obawiać się że nasza zmiana zepsuje projekt. Dzięki testom dość wcześnie możemy zdiagnozować problem. Pozwalają one na utrzymanie naszego systemu w lepszym stanie.

## How?
Jest wiele sposobów pisania testów oraz wiele ich rodzajów, poniżej przedstawię podstawowe i ogólne zasady pisania testów.

### Zasada given-when-then
Zasada ta narzuca kolejność oraz konwencje pisania testu. Testy są czytelniejsze.
Polega to na rozdzieleniu testu na sekcje:

* **Given** tworzy sekcję w której tworzymy założenia początkowe. Ustawiamy stan systemu (zwany również stanem świata) na potrzebny do testów.
* **When** w tej sekcji wykonujemy akcję którą chcemy testować.
* **Then** wykonujemy sprawdzenia czy aplikacja zachowała się zgodnie z oczekiwaniami. Najczęściej poprzez wykorzystanie asercji lub interakcji z mockami

_[https://javastart.pl/b/java/given-when-then-w-testach/](https://javastart.pl/b/java/given-when-then-w-testach/)_

Można również część given i then umieścić w funkcji @Before by nie powielać przypadków początkowych, dokładniejsze informacje znajdują się w [dokumentacji](https://docs.spring.io/spring/docs/current/spring-framework-reference/testing.html)

### Zasada F.I.R.S.T
1. Szybkie (Fast) 
2. Niezależne (Independent) Testy nie powinny od siebie zależeć. Powinny uruchamiać się niezależnie. Inaczej powoduje to kaskadową awarie co utrudnia znalezienie problemu.
3. Powtarzalne (Repeatable)
4. Samo-kontrolujące się (Self-Validating) Test może się powieść lub nie. Nie potrzebne są dodatkowe pliki i logi.
5. O czasie (Timetly) Pisane w odpowiednim momencie. Testy jednostkowe powinny być pisane bezpośrednio przed tworzeniem testowanego kodu produkcyjnego.



## Linki

**DOKUMENTACJA:**
[https://docs.spring.io/spring/docs/current/spring-framework-reference/testing.html](https://docs.spring.io/spring/docs/current/spring-framework-reference/testing.html)

TESTY JEDNOSTKOWE, A TESTY INTEGRACYJNE:

[https://dariuszwozniak.net/2013/05/28/kurs-tdd-czesc-2-testy-jednostkowe-a-testy-integracyjne/](https://dariuszwozniak.net/2013/05/28/kurs-tdd-czesc-2-testy-jednostkowe-a-testy-integracyjne/)

Artykuł #2:

[https://kobietydokodu.pl/17-testy-jednostkowe/](https://kobietydokodu.pl/17-testy-jednostkowe/)
