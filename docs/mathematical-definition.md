# Mathematical definition

## Original Ogletron

```text
Ogletron = 100,000 × 10^(256^(256^(256^256)))
```

The exponent tower contains four copies of 256, evaluated right-to-left. Because `256 = 2^8`, the default configuration is `Ogletron-8B-4T`.

## Fundamental operation

```text
F(x) = 100,000 × 10^x
O₀ = Ogletron
Oₙ₊₁ = F(Oₙ)
```

Thus Ogleplex is `F(Ogletron)`, Ogleplexian is `F(Ogleplex)`, and so forth.

## Configurable exponent tower

For positive integer width `W` and height `H`:

```text
BASE = 2^W
TOWER(b,1) = b
TOWER(b,H+1) = b^TOWER(b,H)
Ogletron-WB-HT = 100,000 × 10^TOWER(2^W,H)
```

| Width | Base |
| --- | --- |
| 1B | 2 |
| 2B | 4 |
| 4B | 16 |
| 8B | 256 |
| 16B | 65,536 |
| 32B | 4,294,967,296 |
| 64B | 2^64 |
| 128B | 2^128 |

Example: `Ogletron-4B-3T = 100,000 × 10^(16^(16^16))`.

Bit width chooses the tower base, **not** the storage size of the resulting integer.

An omitted configuration uses `8B-4T`. The original specification also permits the width-only form `Ogletron-WB`, retaining height four; for example, `Ogletron-4B = 100,000 × 10^(16^(16^(16^16)))`.

Each configuration establishes its own starting value and recursive sequence. The official name selects a stage in that configured sequence; the same `F` applies at every stage.

## Recursive parameters

```text
Ogletron-(Ogletron-4B-8T)B-(Ogleplexian+(Duogleplexian-8B-2T+256(plexian))(plex))T
```

The inner Ogletron defines the outer width `W`; the other nested expression defines height `H`. Every parameter must resolve to a positive integer without circular dependencies.

## Properties

Every valid Ogle-number is finite, positive, and theoretically expressible in binary. There is no maximum Ogle-number, since another can always be produced by applying `F`. Compact expressions may denote values too large to store in expanded form.
