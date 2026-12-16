# 🧬 Game of Life – grafisk versjon (Java Swing)

En grafisk versjon av **Conways Game of Life** skrevet i Java med Swing. Prosjektet bygger videre på [terminalversjonen](https://github.com/ShahiFtah/Game-Of-Life) og gjør simuleringen om til et vindu med klikkbare celler og knapper for å styre spillet.

Prosjektet er laget i emnet **IN1010 – Objektorientert programmering** ved Universitetet i Oslo og er bygget etter **MVC-mønsteret** (Modell–View–Kontroll).

---

## 🎮 Hva er Game of Life?

Game of Life er en *cellulær automat* som matematikeren John Conway fant opp i 1970. Brettet er et rutenett der hver celle er **levende** eller **død**. For hver generasjon bestemmer fire enkle regler hva som skjer med hver celle, basert på de åtte naboene:

| Situasjon | Resultat |
|---|---|
| Levende celle med **færre enn 2** levende naboer | Dør (underbefolkning) |
| Levende celle med **2 eller 3** levende naboer | Overlever |
| Levende celle med **flere enn 3** levende naboer | Dør (overbefolkning) |
| Død celle med **nøyaktig 3** levende naboer | Blir levende (reproduksjon) |

Av disse reglene oppstår overraskende komplekse mønstre som svingninger, stabile figurer og «gliders» som beveger seg over brettet.

---

## ✨ Funksjoner

- **Rutenett på 8 × 12 celler.** Levende celler er blå, døde er hvite.
- **Start** fyller brettet med tilfeldige celler (cirka 1/3 levende) og kjører en ny generasjon **hvert 2. sekund**.
- **Nullstill** stopper simuleringen og tømmer brettet.
- **Avslutt** lukker programmet.
- **Klikk på en celle** for å gjøre den levende eller død, også mens spillet går.

---

## 🚀 Kom i gang

### Krav

- Java JDK 8 eller nyere (`javac` og `java` i terminalen)

### Kompiler og kjør

```bash
git clone https://github.com/ShahiFtah/GUI-Game-Of-Life.git
cd GUI-Game-Of-Life
javac *.java
java Hovedprogram
```

Et vindu på 700 × 500 piksler åpner seg. Trykk **Start** for å sette i gang.

---

## 🗂️ Struktur (MVC)

```
GUI-Game-Of-Life/
├── Hovedprogram.java   # Startpunkt: lager Kontroll og viser vinduet
├── Modell.java         # MODELL: rutenettet (boolean[][]), reglene og naboteller
├── Kontroll.java       # KONTROLL: kobler modell og visning, håndterer handlinger
├── GameOfLifeGUI.java  # VIEW: hovedvinduet (JFrame), samt Board og ControlPanel
└── Celle.java          # VIEW: én klikkbar celle (JPanel)
```

| Klasse | Ansvar |
|---|---|
| `Modell` | Holder tilstanden til alle celler. `oppdater()` regner ut neste generasjon i en ny tabell, slik at alle celler oppdateres samtidig. `tellLevendeNaboer()` teller naboene og hopper over celler utenfor kanten. |
| `Kontroll` | Lager en `Modell` på 8 × 12 og et `GameOfLifeGUI`. Tilbyr `nesteGenerasjon()`, `nullstill()`, `faaRandomCells()` og `veksleCelle()`. |
| `GameOfLifeGUI` | Hovedvinduet. Legger `ControlPanel` (knappene) øverst og `Board` (rutenettet) i midten. |
| `Board` | Et `GridLayout` med én `Celle` per rute, som tegnes på nytt etter hver generasjon. |
| `ControlPanel` | Knappene Start, Nullstill og Avslutt, og en Swing-`Timer` som driver simuleringen. |
| `Celle` | Viser én celle og sender klikk videre til kontrolleren. |

Flyten er alltid den samme: **knapp eller klikk → Kontroll → Modell oppdateres → Board tegnes på nytt.**

---

## 🔗 Relaterte prosjekter

- [Game-Of-Life](https://github.com/ShahiFtah/Game-Of-Life): den opprinnelige terminalversjonen i Java
- [Random-Rutenett-Generator](https://github.com/ShahiFtah/Random-Rutenett-Generator): Game of Life i Python

---

Laget av [Shahi Ftah](https://shahiftah.me) som del av IN1010 ved UiO.
