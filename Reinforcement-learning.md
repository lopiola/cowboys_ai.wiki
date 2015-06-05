# Uczenie ze wzmocnieniem

Niniejsza strona zawiera podsumowanie wyników uczenia agenta grania w grę "kowboje" przy użyciu uczenia ze wzmocnieniem.

### Środowisko:

Zidentyfikowano 9 **parametrów opisujących środowisko**, z których każdy mógł przyjmować **wartość true/false**:

1. Czy przeciwnik1 żyje
2. Czy przeciwnik2 żyje
3. Czy agent ma naboje
4. Czy przeciwnik1 ma naboje
5. Czy przeciwnik2 ma naboje
6. Czy agent może się bronić
7. Czy przeciwnik1 może się bronić
8. Czy przeciwnik2 może się bronić
9. Czy agent ma pełny magazynek

Zakodowano je binarnie na 9 bitach, uzyskując **512 możliwych stanów środowiska**.

Agent miał do dyspozycji **5 różnych akcji**:

1. **SHOOT0** (w siebie)
2. **SHOOT1** (w przeciwnik1)
3. **SHOOT2** (w przeciwnik2)
4. **LOAD**
5. **DODGE**

Jak widać, zastosowano podejście, które miało na celu po pierwsze nauczenie agenta zasad gry na błędach a w drugiej kolejności nauczenie go grania tak, aby wygrywać.

# Proces uczenia

Agent uczony był poprzez rozgrywanie **określonej ilości gier z wybranymi botami**, które potrafią grać w kowboje. **Po każdym zagraniu otrzymywał nagrodę**, która mogła mieć następujące wartości:

`REWARD_KILL = 5`  
`REWARD_LOAD = 3`  
`REWARD_DODGE_SUCCESSFUL = 2`  
`REWARD_NEGATE_SHOTS = 1`  
`REWARD_DODGE_UNSUCCESSFUL = 0`  
`REWARD_SHOOT_DODGER = 0`  
`REWARD_SHOOT_A_CORPSE = -1`  
`REWARD_DIE = -3` (sumowana z nagrodą za konkretny ruch)  
`REWARD_SUICIDE = -3`

Przy każdej konfiguracji przeciwników, uruchamiane były **wielokrotne testy** w celu sprawdzenia całej przestrzeni **parametrów alfa, gamma i epsilon** i wyłonienia **optymalnej ich kombinacji**.

# Proces testowania

Nauczony agent następnie rozgrywał **określoną ilość gier z wybranymi botami**, w których **liczone były punkty**. Wynik ostateczny agenta to **procent maksymalnej liczby punktów** które mógł teoretycznie zdobyć wygrywając wszystkie gry.

# Wyniki testów

### Test 1

```
learn: thinking_bot  
test: thinking_bot  
test_rounds: 500  
alpha: 0.7  
gamma: 0.85  
epsilon: 0.025  
```

![](https://github.com/lopiola/cowboys_ai/blob/master/src/wiki/reinf_learning/thinking_thinking.png)

### Test 2

```
learn: thinking_bot  
test: random_bot  
test_rounds: 500  
alpha: 0.3  
gamma: 0.6  
epsilon: 0.06  
```

![](https://github.com/lopiola/cowboys_ai/blob/master/src/wiki/reinf_learning/thinking_rnd.png)

### Test 3

```
learn: good_random_bot  
test: random_bot  
test_rounds: 500  
alpha: 0.96  
gamma: 0.66  
epsilon: 0.06  
```

![](https://github.com/lopiola/cowboys_ai/blob/master/src/wiki/reinf_learning/good_rnd_rnd.png)

### Test 4

```
learn: best_avg_bot  
test: best_avg_bot  
test_rounds: 500  
alpha: 0.92  
gamma: 0.86  
epsilon: 0.09  
```

![](https://github.com/lopiola/cowboys_ai/blob/master/src/wiki/reinf_learning/best_avg_best_avg.png)