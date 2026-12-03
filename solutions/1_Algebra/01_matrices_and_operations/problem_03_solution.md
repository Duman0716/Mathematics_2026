# Exercise 3 — When Can Matrices Be Multiplied?

## 1. Problem Statement

The matrix dimensions are
\[
A_{2\times3},\quad B_{3\times4},\quad C_{4\times2},\quad D_{2\times2}.
\]
For \(AB, BA, BC, CB, AC, CA, AD, DA\), determine whether each product is defined. If it is defined, state its resulting size and justify the decision.

## 2. Theoretical Background

If the first matrix \(X\) has size \(m\times n\) and the second matrix \(Y\) has size \(p\times q\), then \(XY\) is defined precisely when the inner dimensions agree:
\[
n=p.
\]
When defined, the product has the outer dimensions:
\[
XY\text{ has size }m\times q.
\]
The order matters: \(XY\) and \(YX\) have different compatibility tests.

## 3. Detailed Step-by-Step Solution

Apply the inner-dimension rule separately to each ordered product.

1. \(AB\): \(A\) is \(2\times3\), \(B\) is \(3\times4\). The inner dimensions are \(3\) and \(3\), so the product is defined and has size \(2\times4\).

2. \(BA\): \(B\) is \(3\times4\), \(A\) is \(2\times3\). The inner dimensions are \(4\) and \(2\), which differ. Therefore \(BA\) is not defined.

3. \(BC\): \(B\) is \(3\times4\), \(C\) is \(4\times2\). The inner dimensions are \(4\) and \(4\), so \(BC\) is defined and has size \(3\times2\).

4. \(CB\): \(C\) is \(4\times2\), \(B\) is \(3\times4\). The inner dimensions are \(2\) and \(3\), which differ. Therefore \(CB\) is not defined.

5. \(AC\): \(A\) is \(2\times3\), \(C\) is \(4\times2\). The inner dimensions \(3\) and \(4\) differ, so \(AC\) is not defined.

6. \(CA\): \(C\) is \(4\times2\), \(A\) is \(2\times3\). The inner dimensions are both \(2\), so \(CA\) is defined and has size \(4\times3\).

7. \(AD\): \(A\) is \(2\times3\), \(D\) is \(2\times2\). The inner dimensions \(3\) and \(2\) differ, so \(AD\) is not defined.

8. \(DA\): \(D\) is \(2\times2\), \(A\) is \(2\times3\). The inner dimensions are both \(2\), so \(DA\) is defined and has size \(2\times3\).

## 4. Verification and Consistency Checks

For each defined product, the number of columns of the first factor equals the number of rows of the second factor. The resulting dimensions preserve the first factor's row count and the second factor's column count. For each undefined product, the inner dimensions do not match, so the row-by-column dot products required for multiplication cannot be formed.

## 5. Final Answer

| Product | Inner dimensions | Defined? | Result size |
|---|---:|---|---:|
| \(AB\) | \(3=3\) | Yes | \(2\times4\) |
| \(BA\) | \(4\ne2\) | No | — |
| \(BC\) | \(4=4\) | Yes | \(3\times2\) |
| \(CB\) | \(2\ne3\) | No | — |
| \(AC\) | \(3\ne4\) | No | — |
| \(CA\) | \(2=2\) | Yes | \(4\times3\) |
| \(AD\) | \(3\ne2\) | No | — |
| \(DA\) | \(2=2\) | Yes | \(2\times3\) |
