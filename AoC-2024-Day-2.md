# Raporty Czerwono-Nosego

Na szczęście pierwsze miejsce, które chcą przeszukać Historycy, nie znajduje się daleko od biura Głównego Historyka.

Podczas gdy w elektrowni jądrowej Czerwono-Nosy Renifer nie widać śladu Głównego Historyka, inżynierowie biegną do ciebie, gdy tylko cię zobaczą. Najwyraźniej wciąż mówią o tym, jak Rudolf został uratowany dzięki syntezie molekularnej z pojedynczego elektronu.

Szybko dodają, że - skoro już tu jesteś - bardzo doceniliby twoją pomoc w przeanalizowaniu niektórych niezwykłych danych z reaktora Czerwono-Nosego. Odwracasz się, żeby sprawdzić, czy Historycy na ciebie czekają, ale najwyraźniej podzielili się już na grupy, które obecnie przeszukują każdy zakątek obiektu. Oferujesz pomoc z niezwykłymi danymi.

Niezwykłe dane (twoje dane wejściowe do układanki) składają się z wielu raportów, po jednym raporcie w każdym wierszu. Każdy raport to lista liczb zwanych poziomami, które są oddzielone spacjami. Na przykład:
```
7 6 4 2 1
1 2 7 8 9
9 7 6 2 1
1 3 2 4 5
8 6 4 4 1
1 3 6 7 9
```
Te przykładowe dane zawierają sześć raportów, z których każdy zawiera pięć poziomów.

Inżynierowie próbują ustalić, które raporty są bezpieczne. Systemy bezpieczeństwa reaktora Czerwono-Nosego mogą tolerować tylko poziomy, które stopniowo rosną lub stopniowo maleją. Tak więc raport uznaje się za bezpieczny tylko wtedy, gdy spełnione są oba z poniższych warunków:

Wszystkie poziomy rosną lub maleją.
Dwa sąsiednie poziomy różnią się o co najmniej jeden i co najwyżej trzy.
W powyższym przykładzie raporty można uznać za bezpieczne lub niebezpieczne, sprawdzając następujące reguły:

 * ```7 6 4 2 1```: Bezpieczne, ponieważ wszystkie poziomy maleją o `1` lub `2`.

 * ```1 2 7 8 9```: Niebezpieczne, ponieważ `2` `7` to wzrost o `5`.

 * ```9 7 6 2 1```: Niebezpieczne, ponieważ `6` `2` to spadek o `4`.

 * ```1 3 2 4 5```: Niebezpieczne, ponieważ `1` `3` rośnie, ale `3` `2` maleje.

 * ```8 6 4 4 1```: Niebezpieczne, ponieważ `4` `4` nie jest ani wzrostem, ani spadkiem.

 * ```1 3 6 7 9```: Bezpieczne, ponieważ wszystkie poziomy rosną o `1`, `2` lub `3`.

W tym przykładzie **`2`** raporty są bezpieczne.

Przeanalizuj nietypowe dane od inżynierów. **Ile raportów jest bezpiecznych?**

# Część druga

Inżynierowie są zaskoczeni małą liczbą bezpiecznych raportów, dopóki nie zdają sobie sprawy, że zapomnieli powiedzieć o Tłumiku Problemów.

Tłumik Problemów to moduł montowany na reaktorze, który pozwala systemom bezpieczeństwa reaktora tolerować pojedynczy zły poziom w raporcie, który w innym przypadku byłby bezpieczny. To tak, jakby zły poziom nigdy nie wystąpił!

Teraz obowiązują te same zasady, co wcześniej, z tą różnicą, że jeśli usunięcie pojedynczego poziomu z niebezpiecznego raportu uczyniłoby go bezpiecznym, raport jest uznawany za bezpieczny.

Więcej raportów z powyższego przykładu jest teraz bezpiecznych:

 * ```7 6 4 2 1```: Bezpieczny bez usuwania żadnego poziomu.

 * ```1 2 7 8 9```: Niebezpieczny niezależnie od tego, który poziom został usunięty.

 * ```9 7 6 2 1```: Niebezpieczny niezależnie od tego, który poziom został usunięty.

 * ```1 3 2 4 5```: Bezpieczne po usunięciu drugiego poziomu, `3`.

 * ```8 6 4 4 1```: Bezpieczne po usunięciu trzeciego poziomu, `4`.

 * ```1 3 6 7 9```: Bezpieczne bez usuwania żadnego poziomu.

Dzięki Tłumikowi Problemów **`4`** raporty są faktycznie bezpieczne!

Zaktualizuj swoją analizę, obsługując sytuacje, w których Tłumik Problemów może usunąć pojedynczy poziom z niebezpiecznych raportów. **Ile raportów jest teraz bezpiecznych?**