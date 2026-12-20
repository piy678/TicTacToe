# TicTacToe

Tic-Tac-Toe für zwei Spieler in der Konsole, geschrieben in Java mit Maven.

## Funktionen

- Spielfeld 3×3 (`Board`), Spieler X und O (`Player`)
- Eingabe per Zeile und Spalte (0–2)
- Erkennung von Gewinnern in Zeilen, Spalten und Diagonalen
- Erkennung eines Unentschiedens
- Fehlerbehandlung bei ungültigen oder fehlenden Eingaben
- Unit-Tests mit JUnit 5

## Projektstruktur

- `src/main/java/org/example/`
  - `Main.java`: Einstiegspunkt
  - `TicTacToe.java`: Spielablauf und Gewinnprüfung
  - `Board.java`: Spielfeld
  - `Player.java`: Spieler mit Markierung
- `src/test/java/org/example/`: Tests für `Board`, `Player` und `TicTacToe`
- `.github/workflows/`: GitHub Actions
- `checkstyle.xml`: Stilregeln für Checkstyle

## Voraussetzungen

- Java 22 (die CI verwendet Java 22)
- Maven 3

## Spielen

```bash
mvn package
java -cp target/classes org.example.Main
```

Eingabe als zwei Zahlen, Zeile und Spalte, z. B. `1 2`. Die Felder sind von 0 bis 2 nummeriert.

## Tests und Code-Prüfung

```bash
mvn test
mvn checkstyle:check
```

## Continuous Integration

- Push auf `feature/**`: führt `mvn test` aus.
- Push auf `main`: baut die JAR-Datei mit `mvn package` und stellt sie als Artefakt bereit.

## Mitwirkende

- piy678
- yunyun333 (Yuwen Peng)
- Haishajiang
