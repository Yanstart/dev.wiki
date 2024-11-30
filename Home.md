## Tableau détaillé des [tests](https://github.com/Yanstart/dev/blob/main/test/test_fraction.py) pour chaque méthode de la classe [Fraction](https://github.com/Yanstart/dev/blob/main/fraction.py).

# Variables de test initialisées dans setUp
| Variable | Valeur | Description |
|----------|---------|-------------|
| f1 | Fraction(1, 2) | Fraction simple 1/2 |
| f2 | Fraction(2, 3) | Fraction simple 2/3 |
| f3 | Fraction(-1, 2) | Fraction négative |
| f4 | Fraction(2, 4) | Fraction non réduite (= 1/2) |
| f5 | Fraction(0, 1) | Fraction nulle |
| f6 | Fraction(5, 1) | Fraction entière |

# Tests par méthode

## Constructor (__init__)
| Test | Input | Expected Output |
|------|-------|----------------|
| Base | Fraction(1, 2) | num=1, den=2 |
| Réduction | Fraction(2, 4) | "1/2" |
| Négatif (denom) | Fraction(1, -2) | "-1/2" |
| Double négatif | Fraction(-1, -2) | "1/2" |
| Entier | Fraction(3) | "3" |
| Erreur | Fraction(1, 0) | ZeroDenominatorError |

## Conversion string (__str__)
| Input | Expected Output |
|-------|----------------|
| f1 (1/2) | "1/2" |
| f6 (5/1) | "5" |
| f5 (0/1) | "0" |
| f3 (-1/2) | "-1/2" |

## as_mixed_number
| Input | Expected Output |
|-------|----------------|
| Fraction(5, 2) | "2 + 1/2" |
| f1 (1/2) | "1/2" |
| f6 (5) | "5" |
| f5 (0) | "0" |
| Fraction(-7, 2) | "-3 + 1/2" |

## Opérations arithmétiques

### Addition (__add__)
| Operation | Expected Output |
|-----------|----------------|
| f1 + f2 | "7/6" |
| f1 + 1 | "3/2" |
| f1 + f5 | "1/2" |

### Soustraction (__sub__)
| Operation | Expected Output |
|-----------|----------------|
| f2 - f1 | "1/6" |
| f1 - 1 | "-1/2" |
| f1 - f1 | "0" |

### Multiplication (__mul__)
| Operation | Expected Output |
|-----------|----------------|
| f1 * f2 | "1/3" |
| f1 * 2 | "1" |
| f1 * f5 | "0" |

### Division (__truediv__)
| Operation | Expected Output |
|-----------|----------------|
| f1 / f2 | "3/4" |
| f1 / 2 | "1/4" |
| f1 / 0 | ZeroDenominatorError |
| f1 / f5 | ZeroDenominatorError |

### Puissance (__pow__)
| Operation | Expected Output |
|-----------|----------------|
| f1 ** 0 | "1" |
| f1 ** 1 | "1/2" |
| f1 ** 2 | "1/4" |
| f1 ** -1 | ValueError |
| f1 ** 1.5 | ValueError |

## Méthodes de test

### is_zero
| Input | Expected Output |
|-------|----------------|
| f5 (0) | True |
| f1 (1/2) | False |
| f3 (-1/2) | False |

### is_integer
| Input | Expected Output |
|-------|----------------|
| f6 (5) | True |
| f1 (1/2) | False |
| Fraction(0) | True |

### is_proper
| Input | Expected Output |
|-------|----------------|
| f1 (1/2) | True |
| f6 (5) | False |
| f3 (-1/2) | True |
| f5 (0) | True |

### is_unit
| Input | Expected Output |
|-------|----------------|
| f1 (1/2) | True |
| Fraction(1, 5) | True |
| Fraction(-1, 5) | True |
| f2 (2/3) | False |
| f5 (0) | False |
| Fraction(1, 1) | False |

## Opérateurs de comparaison

### Comparaisons (<, <=, >, >=)
| Operation | Expected Output |
|-----------|----------------|
| f1 < f6 | True |
| f6 < f1 | False |
| f1 < 1 | True |
| f1 <= f6 | True |
| f1 <= f4 | True |
| f6 <= f1 | False |
| f6 > f1 | True |
| f1 > f6 | False |
| f6 > 4 | True |
| f6 >= f1 | True |
| f1 >= f4 | True |
| f1 >= f6 | False |
| Fraction(0) > f1 | False |
| Fraction(0) < f1 | True |
| f5 <= 0 | True |
| f5 >= 0 | True |

### Conversion float (__float__)
| Input | Expected Output |
|-------|----------------|
| f1 (1/2) | 0.5 |
| f5 (0) | 0.0 |
| f6 (5) | 5.0 |
| f3 (-1/2) | -0.5 |

### Valeur absolue (__abs__)
| Input | Expected Output |
|-------|----------------|
| Fraction(-1, 2) | Fraction(1, 2) |
| Fraction(1, 2) | Fraction(1, 2) |
| Fraction(0) | Fraction(0) |
