# UVLEP-0001: Global Attributes

| Field | Value |
|-------|--------|
| **UVLEP Number** | 0001 |
| **Title** | Global Attributes |
| **Author(s)** | @71MW |
| **Status** | Draft |
| **Created** | 2026-12-03 |
| **Updated** | 2026-12-05 |
| **UVL Version(s)** | TBD |
| **Supersedes** | - |
| **Superseded by** | - |
| **Discussion Link** | https://github.com/Universal-Variability-Language/UVLEP/discussions/3 |

---

## Summary

A global attribute declares the type of all feature attributes with a given name. Optionally, it contains constraints that these attributes must satisfy. Global attributes are declared in a new optional `attributes` section. Inconsistent attributes are reported when parsing.

---

## Motivation

Currently, attributes with the same name can have different types in different features:

```uvl
features
    Bike
        optional
            Bell {Price 3}
            Motor {Price 'expensive'}
            Lock {Price -1}
```

The intended meaning of `Price` cannot be expressed. `Price` should be a positive integer, which is not the case for `Motor` and `Lock`. In particular, aggregate functions such as `sum(Price)` rely on a consistent use of `Price`.

Existing mechanisms do not solve this:
- A constraint such as `Lock.Price > 0` must be added for every feature with the attribute `Price`, including features added later. If `Lock` has an invalid price, the model has no valid configuration instead of being rejected.
- There is no mechanism to enforce that every `Price` is an integer.

---

## Specification

### Syntax

The optional `attributes` section is located between `imports` and `features`. Each line declares a type, a name, and optionally a list of constraints:

```uvl
attributes
    Integer Price {Price > 0, Price < 1000}
    Real Weight
    Boolean Available

features
    Bike
        optional
            Bell {Price 3, Weight 1, Available true}
            Motor {Price 500, Weight 2.5}
```

Grammar changes:

```antlr
featureModel:
	namespace? NEWLINE? includes? NEWLINE? imports? NEWLINE? globalAttributes? NEWLINE? features? NEWLINE? constraints? EOF;

globalAttributes: GLOBAL_ATTRIBUTES_KEY NEWLINE INDENT globalAttribute* DEDENT;
globalAttribute: featureType id globalAttributeConstraints? NEWLINE;
globalAttributeConstraints: OPEN_BRACE (constraint (COMMA constraint)*)? CLOSE_BRACE;

key: reference;    // previously: id
```

### Semantics

1. If a feature attribute has the name of a global attribute, its value must have the declared type and satisfy all constraints. Otherwise, a parse error is reported.
2. Attributes without a global attribute behave as before.
3. An integer value is valid for `Real`.
4. Constraints may only reference the global attribute itself, whose name refers to the value of the respective feature attribute, and must not contain the aggregate functions `sum` and `avg`. Otherwise, a parse error is reported.
5. If two global attributes in one file have the same name, a parse error is reported.

The following model conforms to the grammar, but two parse errors are reported:

```uvl
attributes
    Integer Price {Price > 0}

features
    Bike
        optional
            Bell {Price 1}
            Lock {Price 'expensive'}    // error: not an integer
            Motor {Price -1}            // error: violates Price > 0
```

### Imports

A feature attribute refers to a global attribute of an imported model via `<import>.<name>`, where `<import>` is the alias or namespace of the import:

```uvl
imports
    Engine as eng                // Engine declares Real Price

attributes
    Integer Price {Price > 0}

features
    Bike
        optional
            Bell {Price 1}          // Integer Price of this file
            Motor {eng.Price 2.5}   // Real Price of Engine
            Lock {Price 5}
```

The prefix must be an import, and the imported model must declare the global attribute. Otherwise, a parse error is reported.

### Language Level

Global attributes form the new minor level `Arithmetic.global-attributes`.

### Conversion

How global attributes are converted to a lower level is still open. The following options are considered:
1. *Drop:* The `attributes` section is removed. This is simple, but types and constraints are lost.
2. *Expand:* For each feature with the attribute, the constraints are added to the `constraints` section, e.g., `Bell => Bell.Price > 0`. The constraints are preserved, but types are lost and many constraints are added.

Since violations are reported when parsing, neither option changes the configurations of a successfully parsed model. In both cases, attributes with an import prefix must be renamed (e.g., `eng.Price` to `eng_Price`), since the prefix can no longer be resolved.

---

## Alternatives

**Position of constraints.** Constraints of global attributes could be part of the `constraints` section. However, they would be hard to distinguish from the remaining constraints, although they restrict the model rather than its configurations.

**Global types.** Named types with constraints (e.g., a type `Mail`) would avoid copying constraints between global attributes. They would complement this proposal and can be added later.

---

## Rationale

- Type and constraints are defined in one place, and the section precedes `features`, so attributes can be checked as they are read.
- The explicit import prefix allows different models to use the same attribute name with different types.

---

## Reference Implementation

A prototype is in progress. The [discussion](https://github.com/Universal-Variability-Language/UVLEP/discussions/3) contains a diagram of the proposed metamodel.

---

## Backwards Compatibility

- `attributes` becomes a keyword. Models using it as an unquoted identifier no longer parse and must quote it (`"attributes"`).
- Attribute names may contain dots, which was previously a syntax error.

Every [UVLHub](https://www.uvlhub.io/) model that could be parsed with version 0.5.0 of the Java parser can still be parsed with the extended grammar.

---

## Impact and Risks

**Automated reasoning.** Global attributes do not change the set of configurations of a successfully parsed model.

**Open question.** Should global attributes be dropped or expanded into constraints when converting to a lower level?

---

## References

- [UVLEP discussion #3: Reserved Attribute Names](https://github.com/Universal-Variability-Language/UVLEP/discussions/3)

---

*End of UVLEP-0001.*
