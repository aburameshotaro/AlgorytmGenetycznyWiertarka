# Algorytm Genetyczny - Problem Wiertarki

## Opis projektu

Projekt przedstawia implementację **algorytmu genetycznego** służącego do optymalizacji kolejności odwiedzania punktów na tablicy. Problem ten można porównać do zagadnienia wiercenia otworów na płytce drukowanej lub klasycznego **Problemu Komiwojażera (TSP - Traveling Salesman Problem)**.

Celem algorytmu jest znalezienie takiej kolejności odwiedzenia wszystkich punktów na planszy, aby:

- odwiedzić każdy punkt dokładnie jeden raz,
- wrócić do punktu początkowego,
- zminimalizować całkowitą długość przebytej trasy.

Rozwiązanie wykorzystuje mechanizmy inspirowane procesami ewolucji biologicznej:

- selekcję najlepszych osobników,
- krzyżowanie (crossover),
- mutację,
- elitizm.

---

## Założenia

Plansza posiada rozmiar **20 × 20**, co daje:

```text
20 × 20 = 400 punktów
```

Każdy punkt reprezentowany jest przez unikalny numer:

```python
0, 1, 2, ..., 399
```

Osobnik (chromosom) jest permutacją wszystkich punktów i określa kolejność ich odwiedzania.

Przykład chromosomu:

```python
[15, 7, 123, 256, ..., 32]
```

---

## Parametry algorytmu

```python
POPULATION_SIZE = 400
BOARD_SIZE = (20, 20)
GENES = [i for i in range(BOARD_SIZE[0] * BOARD_SIZE[1])]
ITERATIONS = 500
```

| Parametr | Opis |
|-----------|------|
| `POPULATION_SIZE` | Liczba osobników w populacji |
| `BOARD_SIZE` | Rozmiar planszy |
| `GENES` | Lista wszystkich punktów |
| `ITERATIONS` | Liczba generacji algorytmu |

---

## Reprezentacja osobnika

Każdy osobnik przechowuje:

```python
class Individual:
    chromosome
    fitness
```

### chromosome

Permutacja wszystkich punktów planszy.

### fitness

Wartość określająca jakość rozwiązania.

Im mniejsza wartość fitness, tym lepsza trasa.

---

## Funkcja fitness

Funkcja fitness oblicza całkowitą długość cyklu przechodzącego przez wszystkie punkty.

Dla każdej pary kolejnych punktów wyznaczana jest odległość euklidesowa:

```python
distance = sqrt(
    (x1 - x2)^2 +
    (y1 - y2)^2
)
```

Następnie sumowane są wszystkie odległości oraz odległość powrotu do punktu początkowego.

Przykład:

```text
A → B → C → D → A
```

Wartość fitness:

```text
AB + BC + CD + DA
```

Mniejsza wartość oznacza krótszą trasę.

---

## Generowanie populacji początkowej

Populacja składa się z:

- 2 osobników bazowych,
- 398 losowych permutacji punktów.

```python
population = []
population.append(Individual(GENES))
population.append(Individual(GENES))

for _ in range(POPULATION_SIZE - 2):
    gnome = Individual.create_gnome()
    population.append(Individual(gnome))
```

Losowe populacje zwiększają różnorodność genetyczną i pozwalają na eksplorację większego obszaru przestrzeni rozwiązań.

---

## Krzyżowanie (Crossover)

Krzyżowanie polega na utworzeniu nowego chromosomu na podstawie dwóch rodziców.

### Etapy działania

1. Wybranie fragmentu chromosomu pierwszego rodzica.
2. Skopiowanie go do potomka.
3. Uzupełnienie pozostałych pozycji genami drugiego rodzica.
4. Zachowanie poprawnej permutacji bez duplikatów.

Przykład:

```text
Rodzic 1:
[1,2,3,4,5,6]

Rodzic 2:
[4,6,2,1,5,3]

Potomek:
[4,2,3,1,5,6]
```

---

## Mutacja

Mutacja zwiększa różnorodność populacji i pomaga uniknąć przedwczesnej zbieżności do lokalnego optimum.

W implementacji wykonywana jest zamiana dwóch losowo wybranych genów:

```python
gene1 = random.choice(range(len(GENES)))
gene2 = random.choice(range(len(GENES)))

new_chromosome[gene1], new_chromosome[gene2] = \
    new_chromosome[gene2], new_chromosome[gene1]
```

Przykład:

```text
Przed:
[1,2,3,4,5]

Po:
[1,5,3,4,2]
```

---

## Selekcja i elitizm

W każdej generacji populacja jest sortowana według wartości funkcji fitness:

```python
population = sorted(
    population,
    key=lambda x: x.fitness
)
```

Najlepsze 50% osobników przechodzi bezpośrednio do kolejnej generacji:

```python
s = int((50 * POPULATION_SIZE) / 100)
new_generation.extend(population[:s])
```

Takie podejście nosi nazwę **elitizmu**.

Korzyści:

- zachowanie najlepszych rozwiązań,
- szybsza konwergencja,
- ograniczenie utraty korzystnych cech genetycznych.

---

## Tworzenie kolejnych generacji

Dla każdej iteracji wykonywane są następujące operacje:

1. Sortowanie populacji.
2. Zachowanie najlepszych osobników.
3. Wybór rodziców spośród najlepszych rozwiązań.
4. Krzyżowanie rodziców.
5. Mutacja części potomstwa.
6. Utworzenie nowej populacji.

Schemat działania:

```text
Populacja początkowa
        │
        ▼
   Ocena fitness
        │
        ▼
     Selekcja
        │
        ▼
   Krzyżowanie
        │
        ▼
     Mutacja
        │
        ▼
 Nowa generacja
        │
        ▼
 Powtórz proces
```

---

## Złożoność obliczeniowa

Dla przyjętych parametrów:

```text
Liczba punktów:      400
Liczba osobników:    400
Liczba generacji:    500
```

Liczba ocen funkcji fitness:

```text
400 × 500 = 200 000
```

Każda ocena wymaga przejścia przez wszystkie punkty:

```text
O(400)
```

Całkowita złożoność czasowa:

```text
O(population × generations × genes)
```

czyli:

```text
O(400 × 500 × 400)
≈ 80 000 000 operacji
```

---

## Wizualizacja wyników

Po zakończeniu działania algorytmu generowany jest wykres przedstawiający najlepszą znalezioną trasę.

```python
plt.plot(
    x_values,
    y_values,
    'bo',
    linestyle="--"
)
plt.show()
```

Na wykresie:

- niebieskie punkty oznaczają odwiedzane pola,
- linie wskazują kolejność przejść,
- ostatni punkt jest połączony z pierwszym, tworząc zamknięty cykl.

---

## Uruchomienie projektu

### Wymagania

- Python 3.9+
- matplotlib

Instalacja zależności:

```bash
pip install matplotlib
```

### Uruchomienie

```bash
python main.py
```

Po uruchomieniu program wyświetli:

- najlepszy chromosom dla każdej generacji,
- aktualną wartość fitness,
- czas wykonania algorytmu,
- końcową wizualizację znalezionej ścieżki.

---

## Przykładowy wynik

```text
Generation: 493
Fitness: 1156.27

Generation: 494
Fitness: 1152.89

Generation: 495
Fitness: 1149.35
```

Ostatecznie algorytm znajduje trasę znacznie krótszą niż losowa kolejność odwiedzania punktów.

---

## Możliwe usprawnienia

Projekt można rozbudować o:

- Tournament Selection,
- Roulette Wheel Selection,
- adaptacyjny współczynnik mutacji,
- Operator Order Crossover (OX),
- Partially Mapped Crossover (PMX),
- Cycle Crossover (CX),
- równoległe wyznaczanie fitness,
- wcześniejsze zatrzymywanie algorytmu przy stagnacji,
- analizę zmian fitness w kolejnych generacjach,
- wizualizację procesu ewolucji.

---

## Podsumowanie

Projekt demonstruje praktyczne zastosowanie algorytmu genetycznego do rozwiązania problemu optymalizacji ścieżki odwiedzającej wszystkie punkty na planszy. Dzięki wykorzystaniu selekcji, elitizmu, krzyżowania i mutacji możliwe jest stopniowe odnajdywanie coraz lepszych rozwiązań bez konieczności przeszukiwania całej przestrzeni możliwych permutacji.

Rozwiązanie stanowi przykład wykorzystania technik sztucznej inteligencji i optymalizacji heurystycznej do problemów o bardzo dużej przestrzeni poszukiwań.
