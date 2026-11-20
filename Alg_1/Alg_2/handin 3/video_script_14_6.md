# Video script: Exercise 14.6

Roughly 9–10 minutes. Parts 1 and 2 are bullet points to talk from. Part 3 is written out in full, with every formula on its own line. *[Brackets]* are cues, not lines to read.

---

## Intro (≈ 0:45)

Hi, my name is Søren, and in this video I'll go through my solution to Exercise 14.6 from *Tal og polynomier*.

We look at the quotient ring L = ℚ[X]/(X² − 2). The exercise has three parts. First, we show that L is a field. Second, we show that every element of L can be written uniquely as a + b√2 with a and b rational. And third, we find the multiplicative inverse of a non-zero element a + b√2.

The idea behind all of it is that L is the rational numbers with an extra element whose square is 2.

---

## Part 1: L is a field (≈ 2:00)

*[Show part 1]*

- **Tool: Corollary 14.6.** If K is a field and f(X) ∈ K[X] is irreducible of degree > 1, then K[X]/(f(X)) is a field containing K.
- **Our case:** ℚ is a field and X² − 2 has degree 2, so we only need to show that X² − 2 is irreducible over ℚ.
- **Exercise 13.14 (shown in class):** a degree-2 polynomial over a field has two distinct roots, a double root, or is irreducible. So for degree 2, **no roots means irreducible**.
- **Roots:** X² − 2 = 0 gives X = ±√2. By Proposition 2.14, √2 is irrational, so −√2 is too. So there are no roots in ℚ.
- **Conclusion:** X² − 2 is irreducible, so L is a field by Corollary 14.6.

---

## Part 2: The unique form a + b√2 (≈ 2:30)

*[Show part 2]*

- **Notation:** √2 means [X]. This is fair, since [X]² = [X²] = [2], because X² − 2 is divisible by X² − 2. So a + b√2 means [a + bX].
- **Existence:**
  - X² − 2 ≠ 0, so we can use division with remainder, Theorem 13.4. For any [g(X)] in L:

    ```
    g(X) = (X² − 2)·q(X) + r(X),   deg r(X) < 2
    ```

  - The multiple of X² − 2 is zero in L, so [g(X)] = [r(X)].
  - r has degree at most 1, so r(X) = a + bX, and [g(X)] = a + b√2.
- **Uniqueness:**
  - Suppose [g(X)] = a + b√2 = c + d√2. Same class means X² − 2 divides the difference, so

    ```
    g(X) = (X² − 2)·k₁(X) + (a + bX)
    g(X) = (X² − 2)·k₂(X) + (c + dX)
    ```

  - These are two divisions of the same g(X), both with a remainder of degree < 2.
  - Theorem 13.4 says the remainder is unique, so a + bX = c + dX. That means a = c and b = d.
- **Analogy:** in ℤₙ, every class has exactly one representative between 0 and n − 1. Here the representatives are the polynomials of degree < 2.

---

## Part 3: The inverse (≈ 4:30)

*[Show part 3]*

### What we're looking for

We want the inverse of a + b√2, which isn't zero. Theorem 14.5 says the inverse of [a + bX] is [s(X)], where s(X) and t(X) satisfy Bezout's identity:

```
(a + bX)·s(X) + (X² − 2)·t(X) = 1
```

The reason is that X² − 2 is zero in L. So if we have this equation, the second term disappears in L, and we're left with [a + bX]·[s(X)] = [1]. That's exactly what an inverse is.

So the whole job is to find s(X). We do that with the extended Euclidean algorithm. Along the way we'll divide by a few things, and we have to make sure each one is non-zero. That's why we split into two cases.

### Case b = 0

If b = 0, the element is just the rational number a. The element is non-zero, so a ≠ 0, and the inverse is simply

```
1/a
```

### Case b ≠ 0: Step 1, the division

Since b ≠ 0, a + bX isn't the zero polynomial, so we can divide X² − 2 by it. Let me do it as ordinary long division.

*[Write this on screen, one line at a time]*

- **First term of the quotient:** what do we multiply bX by to get X²? We need (1/b)·X. This is fine since b ≠ 0.

  ```
  (1/b)·X · (bX + a)  =  X² + (a/b)·X
  ```

  Subtract that from X² − 2:

  ```
  (X² − 2) − (X² + (a/b)·X)  =  −(a/b)·X − 2
  ```

- **Second term of the quotient:** what do we multiply bX by to get −(a/b)·X? We need −a/b².

  ```
  −(a/b²) · (bX + a)  =  −(a/b)·X − a²/b²
  ```

  Subtract again:

  ```
  (−(a/b)·X − 2) − (−(a/b)·X − a²/b²)  =  a²/b² − 2
  ```

  This is a constant, with degree 0 < 1, so we stop.

So the quotient and remainder are

```
q(X) = (1/b)·X − a/b²
r    = a²/b² − 2  =  (a² − 2b²)/b²
```

In the last step I just put everything over the common denominator b².

### Step 2: the remainder is never zero

To keep things readable, let me call the top of that fraction N:

```
N = a² − 2b²
```

So the remainder is N/b². We need N ≠ 0, both to know the remainder isn't zero and because we'll divide by N in a moment.

Suppose N = 0. Then a² = 2b². Since b ≠ 0 we can divide by b², which gives

```
(a/b)² = 2
```

So a/b would be a rational square root of 2, which contradicts Proposition 2.14. So N ≠ 0.

That also means the algorithm is done. The remainder is a non-zero constant, and a non-zero constant divides a + bX with nothing left over. So the next remainder is 0, and the last non-zero remainder is N/b².

### Step 3: Bezout's identity

Now we read off Bezout's identity. The division from step 1 says

```
X² − 2  =  (a + bX)·q(X) + N/b²
```

Move the q term to the other side:

```
(a + bX)·(−q(X)) + (X² − 2)·1  =  N/b²
```

*[Show the table]*

This is exactly row 2 of the table. The table is just bookkeeping for this step: s₂ = s₀ − q·s₁ = 0 − q(X) = −q(X), and t₂ = t₀ − q·t₁ = 1 − 0 = 1.

Writing out −q(X):

```
−q(X)  =  −(1/b)·X + a/b²
```

### Step 4: scale to get 1

We want 1 on the right, not N/b². So we multiply the whole equation by b²/N. That's allowed, since N ≠ 0. The right-hand side becomes 1, and on the left, s(X) is −q(X) times b²/N.

Multiply each coefficient by b²/N separately. That way the fractions stay in the coefficients:

```
−(1/b) · b²/N  =  −b/N
  (a/b²) · b²/N  =   a/N
```

So

```
s(X)  =  a/N − (b/N)·X
```

### The result

By Theorem 14.5, the inverse is [s(X)]. Replacing [X] with √2 gives the unique form from part 2:

```
(a + b√2)⁻¹  =  a/N − (b/N)·√2,     where N = a² − 2b²
```

Both coefficients are rational, so this really is of the form a + b√2. And if we plug in b = 0, we get a/a², which is 1/a, so it matches the first case too.

### Quick check

Multiply it back:

```
(a + b√2)·(a − b√2)  =  a² − 2b²  =  N
```

since (√2)² = 2. So multiplying a + b√2 by (a − b√2)/N gives N/N = 1. For example, with a = b = 1 we get N = −1, so

```
(1 + √2)⁻¹  =  −1 + √2
```

---

## Summary (≈ 0:45)

To sum up: X² − 2 has no rational roots, so it's irreducible, and L is a field by Corollary 14.6. Division with remainder gives every element a unique form a + b√2. And one step of the extended Euclidean algorithm gives the inverse, a/N − (b/N)·√2 with N = a² − 2b². Along the way we made sure everything we divided by was non-zero: b in the second case, and N, which can never be zero because √2 is irrational.

Thanks for watching.

---

**Tips for recording**

- In part 3, write the long division line by line on screen while you talk. It's much easier to follow than showing the finished result.
- Say "N" out loud as "a squared minus two b squared" the first time, then just "N".
- If you run long, cut the quick check. That saves about half a minute.
- Don't cut any of the "this is allowed because … is non-zero" sentences. That's what the feedback asks for.
