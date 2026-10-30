# Official naming and compression

Each official stage denotes another application of `F(x) = 100,000 × 10^x`.

| Stage | Official name |
| ---: | --- |
| 0 | Ogletron |
| 1 | Ogleplex |
| 2 | Ogleplexian |
| 3 | Ogleplexiantron |
| 4 | Ogleplexianplex |
| 5 | Ogleplexianplexian |
| 6 | Ogleplexianplexiantron |
| 7 | Ogleplexianplexianplex |
| 8 | Ogleplexianplexianplexian |

Official names begin with `Ogle`. `tron` and `plex` are terminal suffixes only; `plexian` may repeat.

```text
VALID:   Ogleplexianplexiantron
INVALID: Ogleplexiantronplexian
```

## Compressed names

```text
Ogleplexian+371(tron)
```

Begin with `Ogleplexian`, append **371 additional** `plexian` blocks, and end with `tron`.

General form: `Ogleplexian+N(ENDING)` where `N` is a nonnegative integer and `ENDING` is `tron`, `plex`, or `plexian`.

**Important:** This is compressed *naming*, not numerical addition to the resulting Ogle-number.

## Nested repetition counts

```text
Ogleplexian+(Ogleplexian+725(tron))(plexian)
```

The inner expression evaluates to an Ogle-number. Its **numerical value** becomes the count of additional `plexian` blocks for the outer expression, which ends in `plexian`. Finite nesting is permitted if all counts resolve to nonnegative integers.
