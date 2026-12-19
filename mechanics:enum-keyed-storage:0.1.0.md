---
type: mechanics
name: enum-keyed-storage
version: 0.1.0
status: integrated
topic: ethos
description: How Rust stores a map or a set whose keys are the variants of one enum, and what Ethos zero does with such a map today. Checked by the Exchange against ethos-zero 42.0.0, enum-map 3.1.0 and enumset 1.1.15, in `/home/li/primary/flows/db86a7/enum-keyed-storage-check-0.1.0.md`.
---

### The pattern, in Ethos: a key that is a variant

```types sketch
StructuralVariant.[ Articulated Orderly Formal Ceremonial Yielding Directional Echoing Faceted Shielded Nested Glancing Enveloping Named ]
StructuralEnum.⦃ StructuralVariant Type ⦄
```

```datom sketch
⦃ Articulated.Struct Orderly.Enum Named.Name ⦄
```

### Ethos zero refuses it today

```datom
MapKey.StructuralVariant
```

| what Ethos zero does | |
|---|---|
| a map is generated as | a newtype over `BTreeMap<Key, Value>` |
| a key must come down to | a `String`, through newtypes, or a name it cannot see through |
| a key that is refused | an `Integer`, a vector, a map, a struct, an enum, an open enum, a type given another |
| a generated enum derives | no ordering, which a `BTreeMap` needs of its key |

### A set

```mermaid
flowchart LR
    v["a vector"] -- "holds" --> v1["values in order, and the same one twice"]
    m["a map"] -- "holds" --> m1["each key once, with a value"]
    s["a set"] -- "holds" --> s1["each value once, and nothing with it"]
    s -- "is" --> s2["a map whose keys carry nothing"]
```

### What a vector lets through and a set does not

```datom sketch
[ Articulated Articulated ]
```

### Three ways to store it

| | `BTreeMap<K, V>` | `EnumMap<K, Option<V>>` | `EnumSet<K>` |
|---|---|---|---|
| holds | a value for each key that is present | a place for every variant, filled or not | which variants are present, and no values |
| stored as | nodes of a tree, on the heap | an array inside the value, one place for each variant | bits, one for each variant: thirteen variants in two bytes, as the derive stands, though the crate promises no width |
| to find a key | compares keys, node by node | goes to the place of the variant's position | tests one bit |
| a key not taken | is absent | is `None` in its place | is a bit that is off |
| its order | sorted by key | the order the variants are declared in | the order of the bits: declaration order, unless a variant is given a number |
| allocates | yes, once it holds anything | no | no |
| archived by rkyv | yes | no: the crate has no rkyv support | no: the crate has no rkyv support |

### In Rust

```rust
// enum-map: an array with one place for each variant
#[derive(Enum)]
pub enum StructuralVariant { Articulated, Orderly, /* … */ Named }

pub struct StructuralEnum(pub EnumMap<StructuralVariant, Option<Type>>);
```

```rust
// enumset: one bit for each variant; its derive brings Copy, Clone and Eq itself,
// which clash with the Clone, PartialEq, Eq that Ethos zero already derives
#[derive(EnumSetType)]
pub enum StructuralVariant { Articulated, Orderly, /* … */ Named }

let taken: EnumSet<StructuralVariant> = StructuralVariant::Articulated | StructuralVariant::Orderly;
```

```rust
// what rkyv archives as it stands: a plain array of options, or a struct of them
pub struct StructuralEnum(pub [Option<Type>; 13]);
```

### Written and stored are two things

```mermaid
flowchart TB
    w["written: the map"] --> w1["only the keys taken; no None"]
    s["stored: the array"] --> s1["a place for every variant; None where not taken"]
    s1 -- "is" --> c["his first clue: a struct with one optional place for each structure"]
```

### How much it matters for thirteen keys

| |
|---|
| a `BTreeMap` leaf holds up to eleven entries, so thirteen keys are likely three nodes, a root and two leaves; not read from the standard library's source |
| the array saves the allocation and the comparisons; where a reader asks «which type does this structure read as» at every position of a file, that is asked often |
| the array also says in its type that the keys are exactly the variants, which the tree does not |
