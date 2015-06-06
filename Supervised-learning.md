# Uczenie z nadzorem

Niniejsza strona zawiera podsumowanie wyników uzyskanych dla agenta grającego w grę "kowboje" z wykorzystaniem sieci neuronowej wytrenowanej na przygotowanym wcześniej zbiorze treningowym.

## Dane treningowe

Dane treningowe dla sieci neuronowej zostały wygenerowane poprzez rozgrywanie gier pomiędzy botami wykorzystującymi różne algorytmy. W trakcie rozgrywki zapisywany był stan gry i strategia wybierana przez gracza 0, oraz wartość funkcji oceniającej dla tego ruchu.

### Opis stanu gry

W skład zapisywanego opisu stanu gry wchodziły informacje na temat tego, czy przeciwnicy żyją, ile kto ma nabojów oraz kto bronił się w poprzedniej rundzie. Dokładny format opisu był następujący

pole | możliwe wartości
-----|-----------------
czy przeciwnik1 żyje | True/False
czy przeciwnik2 żyje | True/False
ile nabojów ma agent | 0, 1, 2, 3
ile nabojów ma przeciwnik1 | -1, 0, 1, 2, 3
ile nabojów ma przeciwnik2 | -1, 0, 1, 2, 3
czy agent bronił się poprzednio | True/False 
czy przeciwnik1 bronił się poprzednio | True/False
czy przeciwnik1 bronił się poprzednio | True/False

### Wybrana strategia

Dla uproszczenia przedstawiania stanu gry i procesu nauki sieci ustalone zostało, że agent używający sieci będzie zawsze graczem 0. Decyzja ta wynika z faktu, ze łatwiej wtedy nauczyć się agentowi przykładowo żeby nie strzelać do siebie, wystarczy, że nauczy się, że nie należy wykonywać ruchu STRZEL0. Można by włączyć numer gracza jako zmienną do całej procedury uczenia, jednak zdecydowaliśmy, że byłoby to niepotrzebne skomplikowanie nie dodające wartości.

W związku z tym, że agent jest zawsze graczem 0, uczy się on także tylko na strategiach gracza 0. 

### Mapowanie wartości

Dla użytku sieci neuronowej wartości na jej wejściu muszą być typu float. Wartości nieliczbowe zostały więc zmapowane następującą funkcją:
    wartość | mapowanie
    --------|----------
    'True'  | 0.,
    'False' | 1.,
    'DODGE' | 0.,
    'LOAD'  | 1.,
    'SHOOT0'| 2.,
    'SHOOT1'| 3.,
    'SHOOT2'| 4.


### Funkcja nagrody
