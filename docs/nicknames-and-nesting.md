# Unofficial nicknames and nesting

Nicknames identify members of the **existing** Ogle sequence, not a separate number family.

- **Duogletron:** First Ogle-number whose fully expanded official name contains at least as many letters as the **numerical value** of Ogletron.
- **Trogletron:** First Ogle-number whose fully expanded official name contains at least as many letters as the **numerical value** of Duogletron.
- **Later tiers:** Repeat the same threshold principle using the preceding nickname reference.

The first qualifying official name may exceed the threshold. Letter counts always refer to **fully expanded, uncompressed official names**.

Duogleplex and Duogleplexian denote the next two stages after Duogletron; similarly for Trogleplex and Trogleplexian.

## Quaogle (later extrapolation)

`Quaogletron`, `Quaogleplex`, and `Quaogleplexian` are proposed names for the next nickname tier after Trogle. They were introduced in a later stress test and are not explicitly defined in the original specification.

## Nested nickname example

```text
Duogleplexian+(Trogleplexian+15396(plex))(tron)
```

Evaluate the inner Trogle-based name, use its value as the repetition count for the Duogle-based name, and end the outer name in `tron`.

## Quaogle stress test (experimental)

```text
Quaogleplexian+(duogleplexian-4B-256T+((trogleplexian-32B-12T)+479371(tron))(plexian))(plex))-8B-4T
```

The author's intended interpretation uses three nested nickname layers with different configurations. In the innermost construction, `479371` counts **additional `plexian` repetitions**, rather than being ordinary addition to the finished Trogle-number's value. The resulting inner number determines a repetition count in the next layer.

The full grammar for nested nickname, parameter, and repetition syntax has not yet been finalized; this example is retained as an author-supplied test case.

**Consistency note:** As supplied, the stress-test string has an unmatched closing parenthesis before `-8B-4T`. Its lowercase inner nickname spellings also have no documented case-sensitivity rule. The string is preserved verbatim as experimental input, not presented as validated syntax; its grouping and suffix scope require author clarification.
