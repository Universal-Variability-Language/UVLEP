# UVLEP-0002: Modulo Operator

| Field | Value |
|-------|--------|
| **UVLEP Number** | 0002 |
| **Title** | Modulo Operator |
| **Author(s)** | @71MW |
| **Status** | Draft |
| **Created** | 2026-12-15 |
| **Updated** | 2026-12-15 |
| **UVL Version(s)** | TBD |
| **Supersedes** | - |
| **Superseded by** | - |
| **Discussion Link** | https://github.com/Universal-Variability-Language/UVLEP/discussions/3 |

---

## Summary

The modulo operator `%` returns the remainder of a division. It allows, e.g., checking whether a number is even.

---

## Motivation

In industry, the need arose to check whether a number is even or odd, e.g.:

```uvl
features
    Bike
        optional
            Bell {Weight 3}
            Lock {Weight 3}
            Light {Weight 3}

constraints
    sum(Weight) % 2 == 1
    (Bell.Weight + Lock.Weight) % 3 == 0
```

Without `%`, the valid values must be enumerated, e.g., `sum(Weight) == 3 | sum(Weight) == 9`. For typed features, this is not possible at all.

---

## Specification

### Syntax

```antlr
MOD: '%';
ID_STRICT: [a-zA-Z]([a-zA-Z0-9_#§?\\'äüöß;])*;    // previously including %

multiplicativeExpression
    : ...
    | multiplicativeExpression MOD primaryExpression    # ModExpression
    ;
```

### Semantics

1. `%` has the same precedence as `*` and `/`.
2. `%` is evaluated as in Java, e.g., `-7 % 3` is `-1` and `7.5 % 2` is `1.5`.
3. Modulo by zero evaluates to `NaN`, and every comparison with `NaN` is false. This is analogous to division by zero.

### Language Level

It is still open which language level the modulo operator belongs to:
1. *Arithmetic:* No new level is needed, but every tool supporting this level must support `%`.
2. *New minor level* `Arithmetic.modulo-operator`: The Arithmetic level remains unchanged, and support for `%` is optional.

### Conversion

1. *Arithmetic:* The existing conversion to the Boolean level also covers `%`. It replaces each comparison by the disjunction of the partial configurations that satisfy it:
   ```uvl
   constraints
       (Bell & !Lock & !Light) | (!Bell & Lock & !Light) | (!Bell & !Lock & Light) | (Bell & Lock & Light)
       (Bell & Lock) | (Bell & !Lock) | (!Bell & Lock) | (!Bell & !Lock)
   ```
2. *New minor level:* Converting to the Arithmetic level replaces each comparison containing `x % y` by the disjunction of all values of `x` and `y` that satisfy it. Since attribute values are fixed, there are only finitely many:
   ```uvl
   constraints
       sum(Weight) == 3 | sum(Weight) == 9
       Bell.Weight + Lock.Weight == 0 | Bell.Weight + Lock.Weight == 3 | Bell.Weight + Lock.Weight == 6
   ```
   Comparisons applying `%` to typed features are dropped, since their values are unbounded.

---

## Alternatives

**Integer operands only.** Some reasoning engines might not support modulo on decimal numbers. Restricting the operands to integers would simplify the encoding.

**Non-negative operands only.** There is no common definition of modulo for negative numbers: in Java, `-7 % 3` is `-1`, in Python, it is `2`.

---

## Rationale

The syntax and semantics are consistent with the other arithmetic operators. Decimal and negative operands are allowed, since the other arithmetic operators allow them as well.

---

## Reference Implementation

The modulo operator is implemented in [uvl-parser#93](https://github.com/Universal-Variability-Language/uvl-parser/pull/93) and [java-fm-metamodel#38](https://github.com/Universal-Variability-Language/java-fm-metamodel/pull/38) as part of the Arithmetic level. The conversion of option 1 works without changes. Option 2 is not implemented yet.

---

## Backwards Compatibility

`%` is only allowed in quoted identifiers (e.g., `"A%"`). No model downloaded from [UVLHub](https://www.uvlhub.io/) on November 26, 2026 is affected.

---

## Impact and Risks

**Automated reasoning.** Some reasoning engines might support `%` only for integers or evaluate it differently, e.g., for negative numbers. These engines would then need extra encoding for `%`. Alternatively, `%` could be removed by the conversion, but constraints using `%` on typed features would be lost.

**Open question.** Should `%` belong to the Arithmetic level or form a new minor level?

---

## References

- [UVLEP discussion #3: Reserved Attribute Names](https://github.com/Universal-Variability-Language/UVLEP/discussions/3)

---

*End of UVLEP-0002.*
