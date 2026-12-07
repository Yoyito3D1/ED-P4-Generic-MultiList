# Generic Multi-List: a Two-Way Index of Relations

A generic Java structure that stores a many-to-many relation between two sets, A and B, and answers both "which Bs
is this A related to?" and "which As is this B related to?" without scanning everything. Each relation is **one node
linked into two lists at once**, a row for its A and a column for its B, like a sparse matrix. The rows and columns
are found through the hash map from the previous practice.

University project for Data Structures (Estructures de Dades), Universitat Rovira i Virgili.

Part 4 of 5 of the Data Structures practice series. Previous:
[ED-P3-HashMap-Implementation](https://github.com/Yoyito3D1/ED-P3-HashMap-Implementation). Next:
[ED-P5-Movie-Recommender-System](https://github.com/Yoyito3D1/ED-P5-Movie-Recommender-System).

## Features

- `MultiLlista<A, B>` implements `IMultiLlistaGenerica<A, B>`:
  - `inserir(a, b)` adds a relation and throws `ElementRepetit` if it already exists.
  - `esborrar(a, b)` removes a relation and throws `ElementNoTrobat` if it doesn't exist.
  - `existeix(a, b)` checks whether a relation exists.
  - `fila(a)` returns every B related to `a`; `columna(b)` returns every A related to `b`.
- Rows and columns are created on first use and a row is dropped from its map when it becomes empty.
- Works with any two `Comparable` types.
- JUnit 5 tests (`MultiLlistaTest`) on random relations between ids up to 10,000: insert, duplicate insert, delete,
  delete of a missing relation, and full rows and columns.

## How it works

```
                    b1            b2            b3
                    │             │             │
 a1 ────────────►(a1,b1)────────────────────►(a1,b3)
                    │             │             │
 a2 ────────────►(a2,b1)──────►(a2,b2)          │
                                  │             │
 a3 ──────────────────────────►(a3,b2)──────►(a3,b3)

 a1, a2, a3: rows, found through conjuntA     b1, b2, b3: columns, found through conjuntB
 horizontal: X links (row of an A)            vertical: Y links (column of a B)
```

1. Two `HashMapIndirecte` maps: `conjuntA` maps each `a` to its row and `conjuntB` maps each `b` to its column.
   Both are `LlistaNode4Camins` headers with head and tail pointers.
2. A relation `(a, b)` is a single `Node` with four links (`anteriorX`, `seguentX`, `anteriorY`, `seguentY`):
   the X pair chains it into the row of `a`, the Y pair into the column of `b`.
3. `inserir` finds or creates the row and the column through the maps, then appends the same node to both.
4. `fila(a)` is one map lookup plus a walk along the X links; `columna(b)` is one lookup plus a walk along the Y
   links. Neither touches relations of other elements.

## Design decisions and what I learned

- **One node, two lists.** Sharing the node means a relation is stored once and both directions stay consistent on
  insert. The cost is four pointers per node and more care on delete, since the node has to be unlinked twice.
- **Reusing my own hash map.** The map from the previous practice now starts at 16 buckets, and `element` returns
  `null` for a missing key instead of throwing, so `inserir` can test "row exists?" without a try/catch.
- **Generics and type erasure.** The column header is typed `LlistaNode4Camins<B, A>`, but it holds the same
  `Node<A, B>` objects as the row, passed through unchecked casts. It works because generic types are erased at
  runtime, but the compiler can no longer check it. Separate typed fields for the Y links would be cleaner.
- **Known issue.** `LlistaNode4Camins.esborrarNode` only walks X links, so on a column it finds nothing: after
  `esborrar(a, b)` the relation leaves the row of `a` but stays in the column of `b`, and `columna(b)` still
  returns `a`. The tests only check `existeix`, which reads the row, so they pass.

## Run it locally

You need a JDK 10 or later (the tests use `var`) and Gradle; the repo has no Gradle wrapper. From the repository
root:

```bash
gradle test
```

`Main.main` only prints a message pointing to the tests.

## Project structure

```
build.gradle                               Java plugin + JUnit 5
src/main/java/cat/urv/deim/
  models/IMultiLlistaGenerica.java         Multi-list interface
  models/MultiLlista.java                  Two hash maps + shared nodes
  models/LlistaNode4Camins.java            Row / column header (head and tail per direction)
  models/Node.java                         Relation node with X and Y links
  models/HashMapIndirecte.java             Hash map from the previous practice
  models/NodeHash.java, HashMapIterator.java, IHashMap.java
  exceptions/ElementNoTrobat.java          "Element not found"
  exceptions/ElementRepetit.java           "Element already exists"
src/test/java/cat/urv/deim/MultiLlistaTest.java
```
