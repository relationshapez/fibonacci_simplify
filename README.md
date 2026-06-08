# Relationshapez: Fibonacci Simplify

This project is a single-page practice tool for simplifying expressions involving Fibonacci numbers. It randomly selects a category of identity combinations, generates a new example in that category, and asks the user to identify the single Fibonacci number that the expression simplifies to.

The remote version is intended to be available at:

https://relationshapez.github.io/fibonacci_simplify/

## Files

- `index.html` — the single-file HTML app.
- `README.md` — this documentation file.

## How to Use

Each problem ends with `= F_?`. Enter the missing index in the `? =` box and select **Check**.

Open `index.html` in a browser, or visit the remote URL once deployed.

Each problem displays:

1. A category of identities.
2. A Fibonacci expression to simplify.
3. An answer box of the form `F_?`.

Enter only the index. For example, if the expression simplifies to `F_49`, enter:

```text
49
```

Select **Check** to see whether the answer is correct and to display the solution steps.

Select **Refresh** to generate a new random problem from a randomly selected category.

The interface is intentionally minimal so it works well on small screens and mobile devices.

## Fibonacci Identities Used

The app uses the following Fibonacci identities.

### Addition Identity

```text
F_n + F_{n+1} = F_{n+2}
```

This identity moves forward in the Fibonacci sequence.

Example:

```text
F_8 + F_9 = F_10
```

### Difference Identity

```text
F_{n+2} - F_{n+1} = F_n
```

This identity moves backward in the Fibonacci sequence.

Example:

```text
F_10 - F_9 = F_8
```

### All-Term Sum Identity

```text
1 + F_1 + F_2 + F_3 + ... + F_n = F_{n+2}
```

This identity turns a long sum of consecutive Fibonacci numbers into one Fibonacci number.

Example:

```text
1 + F_1 + F_2 + ... + F_8 = F_10
```

### Odd Sum Identity

```text
F_1 + F_3 + F_5 + ... + F_{2n-1} = F_{2n}
```

This identity turns a sum of odd-indexed Fibonacci numbers into one Fibonacci number.

Example:

```text
F_1 + F_3 + F_5 + F_7 = F_8
```

### Even Sum Identity

```text
1 + F_2 + F_4 + F_6 + ... + F_{2n} = F_{2n+1}
```

This identity turns a sum of even-indexed Fibonacci numbers, together with the extra `1`, into one Fibonacci number.

Example:

```text
1 + F_2 + F_4 + F_6 = F_7
```

### Squares Identity

```text
(F_1)^2 + (F_2)^2 + ... + (F_n)^2 = F_n F_{n+1}
```

This identity turns a sum of squares into a product of consecutive Fibonacci numbers. In the app, this product is often divided by one factor so that the expression simplifies to a single Fibonacci number.

Example:

```text
((F_1)^2 + (F_2)^2 + ... + (F_n)^2) / F_{n+1} = F_n
```

### Cassini Identity

```text
F_{n-1}F_{n+1} - (F_n)^2 = (-1)^n
```

A rearranged version is often used in the app:

```text
F_{n-1}F_{n+1} - (-1)^n = (F_n)^2
```

After that, division by `F_n` gives:

```text
(F_{n-1}F_{n+1} - (-1)^n) / F_n = F_n
```

## Problem Categories

Each generated problem belongs to one of the categories below. The category name tells which identities appear in the solution path.

### 1. Cassini + Addition + Addition

A Cassini-style expression simplifies to one Fibonacci number. Then the result is combined twice using the addition identity.

Typical path:

```text
Cassini expression -> F_n
F_n + F_{n+1} -> F_{n+2}
F_{n+2} + F_{n+1} -> F_{n+3}
```

### 2. Cassini + Addition + Difference

A Cassini-style expression simplifies first. Then an addition step creates a larger Fibonacci number, and a difference step moves backward.

Typical path:

```text
Cassini expression -> F_{n+1}
F_{n+1} + F_{n+1} -> larger expression
larger expression - smaller Fibonacci number -> one Fibonacci number
```

### 3. Cassini + Difference + Addition

A difference is used first, a Cassini expression is simplified, and then the addition identity is used to combine terms.

Typical path:

```text
F_{n+2} - F_{n+1} -> F_n
Cassini expression -> F_{n+2}
Then addition identities finish the simplification.
```

### 4. Squares + Addition + Addition

The squares identity simplifies a sum of squares. Then two addition substitutions finish the expression.

Typical path:

```text
sum of squares -> F_n F_{n+1}
(F_n F_{n+1}) / F_{n+1} -> F_n
Then addition identities finish the simplification.
```

### 5. Squares + Addition + Difference

The squares identity simplifies a sum of squares. Then the expression uses both a forward addition and a backward difference.

Typical path:

```text
sum of squares -> F_n
addition step -> larger Fibonacci number
difference step -> final Fibonacci number
```

### 6. Squares + Difference + Addition

A difference step is combined with a squares-identity simplification. Then the addition identity finishes the expression.

Typical path:

```text
difference step -> smaller Fibonacci number
sum of squares -> product -> single Fibonacci number
addition step -> final Fibonacci number
```

### 7. All-Term Sum + Addition + Addition

The all-term sum identity simplifies the long sum. Then two addition substitutions finish the expression.

Typical path:

```text
1 + F_1 + F_2 + ... + F_k -> F_{k+2}
Then addition identities finish the simplification.
```

### 8. All-Term Sum + Addition + Difference

The all-term sum identity simplifies the long sum. Then the expression uses an addition step and a difference step.

Typical path:

```text
long sum -> one Fibonacci number
addition step -> larger Fibonacci number
difference step -> final Fibonacci number
```

### 9. Odd Sum + Addition + Addition

The odd sum identity simplifies the sum of odd-indexed Fibonacci numbers. Then two addition substitutions finish the expression.

Typical path:

```text
F_1 + F_3 + ... + F_{2n-1} -> F_{2n}
Then addition identities finish the simplification.
```

### 10. Even Sum + Addition + Addition

The even sum identity simplifies the sum of even-indexed Fibonacci numbers, including the starting `1`. Then two addition substitutions finish the expression.

Typical path:

```text
1 + F_2 + F_4 + ... + F_{2n} -> F_{2n+1}
Then addition identities finish the simplification.
```

### 11. Cassini + Squares + Addition

Both Cassini and the squares identity simplify parts of the expression. Then addition identities combine the remaining Fibonacci numbers.

Typical path:

```text
Cassini expression -> F_n
squares expression -> F_n
Then addition identities finish the simplification.
```

### 12. Cassini + All-Term Sum + Addition

A Cassini expression and an all-term sum both simplify to Fibonacci numbers. Then addition identities combine the result.

Typical path:

```text
Cassini expression -> F_n
long sum -> F_n
Then addition identities finish the simplification.
```

### 13. Squares + All-Term Sum + Addition

A squares expression and an all-term sum both simplify to Fibonacci numbers. Then addition identities combine the result.

Typical path:

```text
squares expression -> F_n
long sum -> F_n
Then addition identities finish the simplification.
```

### 14. Cassini + Squares + Difference

Cassini and the squares identity simplify parts of the expression. Then a difference identity is used near the end.

Typical path:

```text
Cassini expression -> F_n
squares expression -> F_n
addition step -> larger Fibonacci number
difference step -> final Fibonacci number
```

### 15. Cassini + All-Term Sum + Difference

Cassini and an all-term sum simplify parts of the expression. Then a difference identity finishes the expression.

Typical path:

```text
Cassini expression -> F_n
long sum -> F_n
addition step -> larger Fibonacci number
difference step -> final Fibonacci number
```

### 16. Squares + All-Term Sum + Difference

The squares identity and an all-term sum simplify parts of the expression. Then a difference identity finishes the expression.

Typical path:

```text
squares expression -> F_n
long sum -> F_n
addition step -> larger Fibonacci number
difference step -> final Fibonacci number
```

## Randomization

Each time **Refresh** is selected, the app randomly chooses one category and generates a random example from that category.

If the same category appears again, the app attempts to choose a different example by varying the Fibonacci indices.

## Design Notes

The app uses the George Washington University blue and buff color scheme:

- GW Blue: `#033C5A`
- GW Buff: `#D6BF91`

The page is designed to be compact, readable, and usable on mobile devices.

## License

Copyright (c) 2026 Alan Miller.

This project is released under the **MIT License**.

See the [`LICENSE`](LICENSE) file for the full license text.
