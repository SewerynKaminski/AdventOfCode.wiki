# Rozważ to 

„Nasze komputery mają problemy, więc nie mam pojęcia, czy mamy w magazynie jakichś Głównych Historyków! Możesz jednak sprawdzić magazyn”, mówi lekko zdenerwowany właściciel sklepu z wypożyczalnią sanek na biegunie północnym. Historycy wychodzą, żeby rzucić okiem.

Właściciel sklepu zwraca się do ciebie. „Czy masz szansę zobaczyć, dlaczego nasze komputery znów mają problemy?”

Wygląda na to, że komputer próbuje uruchomić program, ale jego pamięć (twoja łamigłówka) jest uszkodzona. Wszystkie instrukcje zostały pomieszane!

Wygląda na to, że celem programu jest po prostu pomnożenie pewnych liczb. Robi to za pomocą instrukcji takich jak ```mul(X,Y)```, gdzie ```X``` i ```Y``` to liczby 1-3-cyfrowe. Na przykład ```mul(44,46)``` mnoży ```44``` przez ```46```, aby uzyskać wynik ```2024```. Podobnie ```mul(123,4)``` mnoży ```123``` przez ```4```.

Jednak ponieważ pamięć programu została uszkodzona, istnieje również wiele nieprawidłowych znaków, które należy zignorować, nawet jeśli wyglądają jak część instrukcji mul. Sekwencje takie jak ```mul(4*, mul(6,9!, ?(12,34)``` lub ```mul ( 2 , 4 )``` nic nie robią.

Na przykład rozważ następującą sekcję uszkodzonej pamięci:

```xmul(2,4)%&mul[3,7]!@^do_not_mul(5,5)+mul(32,64]then(mul(11,8)mul(8,5))```
Tylko cztery wyróżnione sekcje to prawdziwe instrukcje mul. Zsumowanie wyniku każdej instrukcji daje **```161```** (```2*4 + 5*5 + 11*8 + 8*5```).

Przeskanuj uszkodzoną pamięć w poszukiwaniu nieuszkodzonych instrukcji mul. **Co otrzymasz, jeśli zsumujesz wszystkie wyniki mnożenia?**

# Część druga

Podczas skanowania uszkodzonej pamięci zauważasz, że niektóre instrukcje warunkowe są nadal nienaruszone. Jeśli obsłużysz niektóre z nieuszkodzonych instrukcji warunkowych w programie, możesz uzyskać jeszcze dokładniejszy wynik.

Są dwie nowe instrukcje, którymi będziesz musiał się zająć:

Instrukcja ```do()``` włącza przyszłe instrukcje mul.
Instrukcja ```don't()``` wyłącza przyszłe instrukcje mul.
Zastosowanie ma tylko najnowsza instrukcja ```do()``` lub ```don't()```. Na początku programu instrukcje mul są włączone.

Na przykład:

```xmul(2,4)&mul[3,7]!^don't()_mul(5,5)+mul(32,64](mul(11,8)undo()?mul(8,5))```

Ta uszkodzona pamięć jest podobna do poprzedniego przykładu, ale tym razem instrukcje ```mul(5,5)``` i ```mul(11,8)``` są wyłączone, ponieważ przed nimi znajduje się instrukcja ```don't()```. Pozostałe instrukcje mul działają normalnie, w tym ta na końcu, która jest ponownie włączana przez instrukcję ```do()```.

Tym razem suma wyników wynosi **```48```** (```2*4 + 8*5```).

Obsługuj nowe instrukcje; **co otrzymasz, jeśli zsumujesz wszystkie wyniki tylko włączonych mnożeń?**