# Dzień 4: Poszukiwania Ceres

"Wygląda na to, że Szefa tu nie ma. Następny!" Jeden z Historyków wyciąga urządzenie i naciska jedyny przycisk na nim. Po krótkim błysku rozpoznajesz wnętrze stacji monitorującej Ceres!

W trakcie poszukiwań Szefa, mała Elfka mieszkająca na stacji ciągnie cię za koszulę; chciałaby wiedzieć, czy mógłbyś pomóc mu w wyszukiwaniu słów (twoja łamigłówka). Musi znaleźć tylko jedno słowo: ```XMAS```.

Ta łamigłówka pozwala na pisanie słów poziomo, pionowo, po skosie, od tyłu, a nawet na nakładanie się na inne słowa. Jest to jednak nieco nietypowe, ponieważ nie musisz znaleźć tylko jednego wystąpienia ```XMAS``` - musisz znaleźć wszystkie. Oto kilka sposobów, w jakie może pojawić się ```XMAS```, w których nieistotne znaki zostały zastąpione przez ```.```:
```
..X...
.SAMX.
.A..A.
XMAS.S
.X....
```
Rzeczywista łamigłóka będzie pełna liter. Na przykład:
```
MMMSXXMASM
MSAMXMSMSA
AMXSXMAAMM
MSAMASMSMX
XMASAMXAMM
XXAMMXXAMA
SMSMSASXSS
SAXAMASAAA
MAMMMXMMMM
MXMXAXMASX
```
W nej ```XMAS``` występuje łącznie ```18``` razy; oto ta sama łamigłówka, ale w której litery niebędące częścią żadnego ```XMAS``` zostały zastąpione przez ```.```:
```
....XXMAS.
.SAMXMS...
...S..A...
..A.A.MS.X
XMASAMX.MM
X.....XA.A
S.S.S.S.SS
.A.A.A.A.A
..M.M.M.MM
.X.X.XMASX
```
Spójrz na łamigłówkę małego Elfa. **Ile razy pojawia się słowo ```XMAS```?**

# Część druga

Elf patrzy na ciebie pytająco. Czy źle zrozumiałeś zadanie?

Szukając instrukcji, odwracasz krzyżówkę, aby dowiedzieć się, że to nie jest w rzeczywistości łamigłówka świąteczna; to łamigłówka świąteczna, w której musisz znaleźć dwa ```MAS``` w kształcie ```X```. Jednym ze sposobów na osiągnięcie tego jest to:
```
M.S
.A.
M.S
```
Nieistotne znaki zostały ponownie zastąpione przez ```.``` na powyższym diagramie. W obrębie X każdy MAS może być zapisany do przodu lub do tyłu.

Oto ten sam przykład, ale tym razem zachowano wszystkie ```X-MAS```:
```
.M.S......
..A..MSMS.
.M.S.MAA..
..A.ASMSM.
.M.S.M....
..........
S.S.S.S.S.
.A.A.A.A..
M.M.M.M.M.M.
..........
```
W tym przykładzie ```X-MAS``` pojawia się ```9``` razy.

Odwróć łamigłówkę z strony z instrukcją na stronę krzyżówki i spróbuj ponownie. **Ile razy pojawia się ```X-MAS```?**