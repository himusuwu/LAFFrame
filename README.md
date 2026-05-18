# LAFFrame - Look & Feel i JOptionPane

## O projekcie
Ten projekt to prosta aplikacja Swing w Javie, która pozwala na:
- wybór Look & Feel z listy dostępnych motywów,
- wyświetlanie „skaczących” dialogów `JOptionPane` w losowych miejscach ekranu,
- obserwację aktualnego Look & Feel w treści dialogu.

## Struktura projektu
- `LAFFrame.java` - główna klasa z GUI i obsługą Look & Feel,
- `build/` - katalog na skompilowane klasy.

## Kompilacja i uruchomienie
W katalogu projektu uruchom:

```bash
javac -d build LAFFrame.java
java -cp build LAFFrame
```

## Co robi program
Po uruchomieniu aplikacji:
- w górnej części okna jest `JComboBox` z listą dostępnych Look & Feel,
- po zmianie wyboru aplikacja natychmiast aktualizuje wygląd wszystkich komponentów,
- przycisk „Pokaż Dialog” otwiera dialog w losowej pozycji ekranu,
- każdy dialog zawiera numer oraz nazwę aktywnego Look & Feel,
- opcja „Pokaż kolejny” otwiera następny dialog (również w losowej pozycji).

## Wymagania
- Java JDK (zalecana wersja 8 lub nowsza),
- terminal lub IDE (np. VS Code, IntelliJ).