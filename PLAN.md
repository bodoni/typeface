# Plan: serialization via an object graph

## Goal

Writing tables with offsets, such as `GDEF`, `GPOS`, `GSUB`, and `COLR` in
`opentype`, currently relies on hand-written code per structure that computes
offsets and lays out children. Identical subtables are shared only among the
children of one parent (`offset::arrange` in `opentype`, marked as a temporary
solution), whereas compilers share coverages, class definitions, mark arrays,
anchors, and the like across subtables and lookups. Consequently:

- written tables are larger than the original ones, between 12 percent smaller
  and 24 percent larger for `GPOS` and `GSUB` of the fonts measured;
- some tables do not fit into 16-bit offsets at all, such as `GPOS` of Noto
  Serif Bengali, which is 62,682 bytes in the original and exceeds 64 KiB when
  written;
- every new table requires a writer of its own, with offsets, counts, and
  layout handled by hand.

The goal is twofold:

1. Serialize tables as graphs of objects, with identical objects shared across
   the whole table and the placement of objects decided for the table as a
   whole, so that written tables are about as compact as the original ones and
   fit into their offsets whenever the original ones do.
2. Derive the writing of most structures from their declarations via `table!`,
   the same way reading is derived now, so that table-specific code is limited
   to what cannot be declared.

## Background

Both reference implementations work this way:

- HarfBuzz serializes via a context with a stack of objects (`push`, `pop`, and
  `add_link`), where popping an object shares it with an identical one if
  present, and resolves overflows in a separate repacker by ordering objects,
  duplicating shared ones, and promoting lookups to extensions.
- googlefonts/fontations (`write-fonts`), as far as known, generates both
  reading and writing from one set of definitions, with typed offsets that hold
  the referenced object, and packs the resulting graph in a similar way.

In `bytewise` (formerly `typeface`), `table!` derives reading from
declarations, with offsets declared as integer fields and the referenced
objects as separate fields read via closures (`jump_take!(tape, position,
this.coverage_offset)`). Writing via `@write` emits fields as they are, which
suffices for structures without offsets only.

## Design

### Typed offsets

Implemented in `bytewise::offset`. Offsets are types that hold the referenced
object:

```rust
pub struct Offset16<T>(pub T);
pub struct Offset24<T>(pub T);
pub struct Offset32<T>(pub T);
```

A nullable offset is `Option<Offset16<T>>` and so on. A structure then has one
field per field of the specification, typed accordingly:

```rust
table! {
    /// A single adjustment in format 1.
    pub Single1 { // SinglePosFormat1
        format      (u16                       ), // posFormat
        coverage    (Offset16<coverage::Record>), // coverageOffset
        value_flags (value::Flags              ), // valueFormat
        value       (value::Record             ), // valueRecord
    }
}
```

instead of `coverage_offset (u16)` together with `coverage (coverage::Record)`
read via a closure. The offset types dereference to the object. Reading an
offset via `graph::Read`, given the base of the object holding it, reads the
integer, jumps relative to the base, reads the object, and jumps back; a null
offset is an error unless the offset is optional, in which case it is `None`.
Writing an offset writes the object into a graph as a separate object and links
it; `None` is written as zero. Objects that need a
parameter to be read, such as value records, are to be supported when the
conversion of `opentype` requires them.

Offsets relative to something other than the start of the structure holding
them are modeled by choosing objects accordingly: for instance, the device
tables of the value records of a pair set are relative to the pair set, which
is the object, and the value records are written inline into it.

### Graph

Implemented in `bytewise::graph`. A graph keeps a stack of objects under
construction and a list of closed objects:

```rust
#[derive(Default)]
pub struct Graph { .. }

impl Graph {
    pub fn open(&mut self);
    pub fn give<T: value::Write + ?Sized>(&mut self, value: &T) -> Result<()>;
    pub fn put<T: graph::Write + ?Sized>(&mut self, value: &T) -> Result<()>;
    pub fn link(&mut self, size: Size, target: Index) -> Result<()>;
    pub fn close(&mut self) -> Result<Index>;
    pub fn build(self, root: Index) -> Result<Vec<u8>>;
}

pub enum Size {
    Two,
    Three,
    Four,
}
```

- `open` starts an object, which becomes the current one; objects nest.
- `give` appends the bytes of a value to the current object.
- `put` writes a value together with the objects it refers to, so that inline
  structures (value records, pair records, and the like) are written into their
  enclosing object and their offsets land in it.
- `link` reserves an offset of the given size at the current position of the
  current object and records a link to an object closed earlier. Null offsets
  are written as zeros via `give`.
- `close` compares the closed object with the ones closed before, by its bytes
  and its links, and returns the index of an identical one if present. Since
  children are closed before their parents, identical subgraphs are shared
  anywhere in the table.
- `build` orders the objects reachable from the root, resolves overflows, and
  writes the bytes with the offsets filled in.

A trait for values written into graphs connects graphs to the types, in line
with `value::Write` and `walue::Write`, and `put` accepts any such value:

```rust
pub trait Write {
    fn write(&self, graph: &mut Graph) -> Result<()>;
}
```

It is implemented explicitly, rather than for all `value::Write` types, which
would rule out arrays of values with offsets: for numbers and byte arrays by
writing their bytes, for slices and vectors by writing their elements, and for
the offset types by opening an object, giving the value, closing it, and
linking it. The `value::Write` implementations of tables become building a
graph, giving the root, and writing the result, so callers see no change.

### Ordering

Every offset is unsigned and relative to the start of the object holding it, so
the objects have to be ordered so that each parent precedes its children. Among
such orders, children should be close to their parents to keep 16-bit offsets
within reach. The objects are placed via Kahn's algorithm with a priority
queue: among the objects whose parents are all placed, the one with the
smallest distance from the root goes next, with ties broken by the order of
closing. Distances are computed via Dijkstra's algorithm, where following a
link adds the size of its target and a penalty for its width: 0 for 16 bits,
2^16 for 24 bits, and 2^24 for 32 bits, which is the reach of the narrower
offsets. Unlike in HarfBuzz, which adds 2^16 also for 16-bit links and thereby
ranks objects by depth before size, closeness among 16-bit links is measured in
bytes alone, while objects behind wider offsets still go after those behind
narrower ones, which places the subtables of extensions at the end by itself.

### Overflow resolution

Overflows are resolved by a single rule applied one offset at a time: the
target of the first offset in the order of placement that does not fit is
attached to the object holding it, which means that it is placed right after
that object, together with the other objects attached to it. A target that is
attached elsewhere or referred to by other objects is copied first, and the
copy takes its place in all the links of the object. Ordering then works on
blocks, each being an object not attached to any other followed by the objects
attached to it, recursively. The loop ends with the bytes, or with an error
when the offending target is attached to the object holding the offset
already, in which case no reordering can bring it closer. It is guaranteed to
end, since each link causes at most one attachment, and copying at most
unfolds the graph into a finite tree.

The remedies beyond reordering, which change the structure of tables, are:

1. Promoting lookups of `GSUB` and `GPOS` to extensions, which moves their
   subtables to the end behind 32-bit offsets. This is specific to those tables
   and is to be provided by them via a hook rather than by graphs.
2. Splitting subtables that are too large on their own.

They are added only if real fonts require them.

### Macro support

Implemented in `bytewise`. Reading mirrors writing via `graph::Read`, which
reads a value as part of an object given its base, the position offsets are
relative to: values held inline share the base of the object holding them,
whereas values behind offsets are objects of their own, as in OpenType, where
records such as `ScriptRecord` hold offsets relative to the enclosing table.
`table!` derives everything from declarations:

1. A plain `table!` defines, reads, and writes a structure; `@read` limits it to
   defining and reading, and `@define` to defining. `@position`, `@write`, and
   `jump_take!` with its variants are gone.
2. Every field is read via `graph::Read` with the base passed on, so fields of
   offset types need no closures, and `value::Read` reads with the current
   position as the base.
3. Counts are tied to the arrays they count:

   ```rust
   count   (u16        ),         // featureCount
   records (Vec<Header>) [count], // featureRecords
   ```

   Reading uses the count to size the array, and writing writes the length of
   the array in place of the count, so that modifying arrays, as pruning does,
   keeps counts consistent.
4. Constant fields, such as formats and versions, keep their syntax
   (`format (u16) = { 1 }`) and are validated when read.
5. `graph::Write` writes the fields in order via `put`, writing offsets as
   objects, and `value::Write` builds a graph from the value.
6. Types read and written on their own get the graph traits via `graph! {
   Type }`, which `flags!` and `choices!` use.

A graph has two verbs in line with tapes: `give` writes the bytes of a
`value::Write` value, and `put` writes a `graph::Write` value together with the
objects it refers to. Closures remain available for fields whose reading
cannot be declared, receiving the table read so far, the tape, and optionally
the base, and such fields are written as they are, so tables whose closures do
not mirror writing are to be marked `@read`. Structures whose layout depends on
context, such as value records, whose fields depend on flags held by their
parents, and the paints of `COLR`, keep hand-written implementations of the
graph traits that use the same calls.

## Steps

1. `bytewise`: graphs with sharing, ordering, and overflow resolution, the
   offset types, and `graph::Write`, with unit tests (done).
2. `bytewise`: the extensions of `table!` (offset fields, tied counts, and the
   graph traits), with unit tests on small structures read and written back
   (done).
3. `opentype`: conversion of the shared layout structures (coverage, class,
   correction, contexts, and rules), then `GDEF`, `GPOS`, `GSUB`, and `COLR`,
   one at a time, keeping the round-trip tests passing at every step. The
   special handling of the lookup list (headers before tables and extensions at
   the end) becomes a matter of ordering and of the extension hook. The goal
   for each table is a size at most that of the original one, and `GPOS` of
   Noto Serif Bengali is to be written successfully.
4. `opentype`: removal of `offset::arrange` and the remaining hand-written
   writers.
5. `truetype`: conversion of `cmap`, whose writer shares identical encodings by
   hand, and of other structures with offsets as they are written.
6. Downstream (`webtype`, `font`, and `inctype`): updates for the changed
   fields, and conversion of the patch formats of `inctype`.

## Compatibility

Merging offset fields with the fields of the objects they refer to changes the
public structures of `truetype` and `opentype`: `coverage_offset` and `coverage`
become a single `coverage` of type `Offset16<coverage::Record>`, accessed via
dereferencing. This requires minor versions of all crates involved, which are
below 1.0, and updates downstream.

## Risks and open questions

- The ordering heuristic might produce tables larger than those of compilers
  even with sharing, which the measurements against the original tables are to
  show.
- Comparing objects when closing them requires hashing their bytes and links,
  which costs time for large tables such as `COLR` of Noto Color Emoji, with
  over 80,000 paints.
- Overflow resolution repeats the ordering after each attachment and finds
  sharing by scanning all links, which might be slow for large tables; if so,
  every overflowing offset can be attached in one round.
- Whether `build` should return a result with the positions of objects, which
  table-keyed patches in `inctype` might use, is to be decided when needed.
- Whether tied counts should be validated when read, rejecting arrays whose
  counts disagree with other information, is to be decided per case.

## Testing

- Unit tests of graphs and the macro in `bytewise`.
- Round-trip tests in `opentype` and `truetype` (read, write, read, and compare
  ignoring offsets, and write again to check stability), which exist for
  `GDEF`, `GPOS`, `GSUB`, and `COLR` and are to be kept passing throughout.
- Sizes of written tables compared with the original ones on the fixtures and
  on larger fonts, recorded here.
