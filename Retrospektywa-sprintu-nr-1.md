W ramach Sprintu 1 zbudowaliśmy działającą wersję aplikacji **Building Info** z architekturą opartą o wzorce Kompozyt i Wizytator, warstwą REST API, automatycznym budowaniem paczki `.jar` oraz generowaniem dokumentacji Javadoc w GitHub Actions.

## Co powinniśmy zacząć robić?

- Powinniśmy bardziej przygotować się do oddania drugiego sprintu.

## Co powinniśmy przestać robić?

- **Odkładanie dokumentacji i logowania na ostatnią chwilę:** zostawianie opisów klas, SLF4J, diagramu UML oraz weryfikacji testów na sam koniec sprintu.
- Mergowanie zmian bez sprawdzania wpływu na działanie aplikacji.

## Co powinniśmy kontynuować?

- Utrzymanie CI budującego projekt i wystawiającego paczkę `.jar` oraz dokumentację Javadoc jako artefakty.
- GitHub Issues i etykiety statusu.
- Pisanie komentarzy Javadoc.

---

# Planowanie Sprintu 2

- **Dokumentacja Javadoc:** rozszerzenie pełnej dokumentacji z obecnych 5 klas do minimum 7 klas.
- **Testy:** testy jednostkowe oraz testy wywołań metod z zewnętrznych klas przy użyciu *mock objects* zgodnie z DoD.
- **GUI:** stworzenie prostego interfejsu webowego, który pozwala wkleić lub wybrać strukturę budynku w formacie JSON, uruchomić obliczenia przez REST API i czytelnie wyświetlić wynik.
