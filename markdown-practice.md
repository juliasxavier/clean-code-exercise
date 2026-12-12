# The dice example

## What it does
Dice is a program that provides the sum of five dice per roll. Each time the user run the program, five dice are rolled and the program displays the results: the five dice values and their sum.

- `Die`: The die class is responsible for representing a die, generating and storing its random value. I has the function `roll()` that generates the random value.
- `Hand`: The hand class is resposible for rolling five dice together by default. It contains the function `total()` that calculates the sum of all 5 dice values.

## The code
``` 
def __init__(self, sides: int = 6, rng: random.Random | None = None) -> None:
    if sides < 2:
        raise ValueError(f"a die needs at least 2 sides, got {sides}")
    self.sides = sides
    self._rng = rng or random.Random()
    self.value: int | None = None
 ```

In this method, the constructor prepares the object by setting the default number of sides to 6 (in case no side is specified), setting also the random generator and validating the number of sides. If the number of sides inferior as 2 will raise a  `ValueError`. About the random generator, as is being passed as parameter, it also helps the code to be tested in the `FixedRandom` class. This class inherits from random.Random and overrides `randint()` in order to return predefined numbers. With that, we can test the behaviour of the method `roll()` because we know what values to expect.

## Measurements
| Method | Cyclomatic complexity| Cognitive complexity |
|---|---:|---:|
|`Die.__init__()` | 3 |2|
|`Die.roll()` | 1 |0|
|`Hand.__init__()` | 3 |1|
|`Hand.roll()` | 2 |0|
|`Hand.total()` | 3 |1|

Command to provide the metrics:
``` 
uv run poe metrics
```
I can conclude from this results that method `Die.__init__()` has the highest cyclomatic and cognitive complexity, which makes sense since it contains several conditions (or, if statements). `Die.roll()` has the lowest since it only generate a random number and store it in a variable.

## Test coverage

![Coverage report for dice.py](img/coverage.png)
*Figure 1. dice.py test coverage*

This tests shows an 100% coverage, meaning that all lines of the code was executed.

## Diagrams

Flowchart of the dice game:
```mermaid
flowchart TD
A[Start]-->B[Roll dice]
B-->C[End]
```
Class diagram:
```mermaid
classDiagram
    class Die {
        + int sides
        - Random _rng
        + int value

        +roll() int
    }

    class Hand {
        + list dice

        +roll() list
        +total() int

    }

    Hand "1" *-- "0..*" Die

```

