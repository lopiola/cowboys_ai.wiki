# Uczenie z nadzorem

Niniejsza strona zawiera podsumowanie wyników uzyskanych dla agenta grającego w grę "kowboje" z wykorzystaniem sieci neuronowej wytrenowanej na przygotowanym wcześniej zbiorze treningowym.

## Dane treningowe

Dane treningowe dla sieci neuronowej zostały wygenerowane poprzez rozgrywanie gier pomiędzy botami wykorzystującymi różne algorytmy. W trakcie rozgrywki zapisywany był stan gry i strategia wybierana przez gracza 0, oraz wartość funkcji oceniającej dla tego ruchu.

# Opis stanu gry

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


