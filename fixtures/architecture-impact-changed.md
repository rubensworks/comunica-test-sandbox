<!-- architecture-impact -->

# Architecture impact

Base 0e6f9d5329, head f551df387e. The counts and graphs show the engine `@comunica/query-sparql`.

|  | Base | Head | Change |
|-|-|-|-|
| Buses | 35 | 36 | +1 |
| Actors | 260 | 261 | +1 |
| Mediators | 40 | 41 | +1 |
| Bus dependencies | 66 | 67 | +1 |

## Changed buses and the buses they exchange actions with

An arrow from bus A to bus B means that at least one actor on A calls a mediator over B. Marked are added (`+`, green) and removed (`−`, red) buses, actors and dependencies, and actors with changed parameters (`~`, blue). Dependencies of a bus on itself are not drawn.

```mermaid
flowchart LR
  b0["context-preprocess<br/>3 actors"]
  b1["http-invalidate<br/>0 actors"]
  b2["init<br/>1 actor, ~1"]:::changed
  b3["query-process<br/>5 actors"]
  b4["query-result-serialize<br/>10 actors"]
  b5["rdf-parse<br/>6 actors"]
  b6["rdf-update-quads<br/>2 actors"]
  b7["+ warmup<br/>1 actor, +1"]:::added
  b2 --> b0
  b2 --> b1
  b2 --> b3
  b2 --> b4
  b2 --> b5
  b2 --> b6
  b2 -- "+" --> b7
  classDef added stroke:#1a7f37,stroke-width:3px
  classDef removed stroke:#cf222e,stroke-width:3px,stroke-dasharray:6 4
  classDef changed stroke:#0969da,stroke-width:3px
  linkStyle 6 stroke:#1a7f37,stroke-width:3px
```

<details>
<summary>Show all 36 buses</summary>

```mermaid
flowchart LR
  b0["bindings-aggregator-factory<br/>8 actors"]
  b1["context-preprocess<br/>3 actors"]
  b2["dereference<br/>2 actors"]
  b3["dereference-rdf<br/>1 actor"]
  b4["expression-evaluator-factory<br/>1 actor"]
  b5["function-factory<br/>89 actors"]
  b6["hash-bindings<br/>1 actor"]
  b7["hash-quads<br/>1 actor"]
  b8["http<br/>6 actors"]
  b9["http-invalidate<br/>0 actors"]
  b10["init<br/>1 actor, ~1"]:::changed
  b11["merge-bindings-context<br/>0 actors"]
  b12["optimize-query-operation<br/>21 actors"]
  b13["query-operation<br/>36 actors"]
  b14["query-parse<br/>2 actors"]
  b15["query-process<br/>5 actors"]
  b16["query-result-serialize<br/>10 actors"]
  b17["query-serialize<br/>1 actor"]
  b18["query-source-dereference-link<br/>2 actors"]
  b19["query-source-identify<br/>4 actors"]
  b20["query-source-identify-hypermedia<br/>3 actors"]
  b21["rdf-join<br/>23 actors"]
  b22["rdf-join-entries-sort<br/>2 actors"]
  b23["rdf-join-selectivity<br/>1 actor"]
  b24["rdf-metadata<br/>2 actors"]
  b25["rdf-metadata-accumulate<br/>3 actors"]
  b26["rdf-metadata-extract<br/>12 actors"]
  b27["rdf-parse<br/>6 actors"]
  b28["rdf-parse-html<br/>3 actors"]
  b29["rdf-resolve-hypermedia-links<br/>1 actor"]
  b30["rdf-resolve-hypermedia-links-queue<br/>1 actor"]
  b31["rdf-serialize<br/>3 actors"]
  b32["rdf-update-hypermedia<br/>3 actors"]
  b33["rdf-update-quads<br/>2 actors"]
  b34["term-comparator-factory<br/>1 actor"]
  b35["+ warmup<br/>1 actor, +1"]:::added
  b0 --> b4
  b0 --> b5
  b0 --> b34
  b2 --> b8
  b3 --> b2
  b3 --> b27
  b4 --> b5
  b4 --> b11
  b4 --> b13
  b10 --> b1
  b10 --> b9
  b10 --> b15
  b10 --> b16
  b10 --> b27
  b10 --> b33
  b10 -- "+" --> b35
  b12 --> b1
  b12 --> b19
  b13 --> b0
  b13 --> b4
  b13 --> b6
  b13 --> b11
  b13 --> b19
  b13 --> b21
  b13 --> b25
  b13 --> b33
  b13 --> b34
  b15 --> b1
  b15 --> b11
  b15 --> b12
  b15 --> b13
  b15 --> b14
  b15 --> b17
  b16 --> b31
  b18 --> b3
  b18 --> b20
  b18 --> b24
  b18 --> b25
  b18 --> b26
  b20 --> b3
  b20 --> b8
  b20 --> b11
  b20 --> b17
  b20 --> b24
  b20 --> b26
  b21 --> b4
  b21 --> b6
  b21 --> b11
  b21 --> b13
  b21 --> b22
  b21 --> b23
  b22 --> b23
  b27 --> b8
  b28 --> b27
  b32 --> b8
  b32 --> b31
  b33 --> b3
  b33 --> b24
  b33 --> b26
  b33 --> b32
  b34 --> b5
  b34 --> b11
  b34 --> b13
  classDef added stroke:#1a7f37,stroke-width:3px
  classDef removed stroke:#cf222e,stroke-width:3px,stroke-dasharray:6 4
  classDef changed stroke:#0969da,stroke-width:3px
  linkStyle 15 stroke:#1a7f37,stroke-width:3px
```

</details>

## Bus dependencies

| Dependency | Caused by | Engines |
|-|-|-|
| **+** `init → warmup` | `init/actors#query` | query-sparql, query-sparql-file, query-sparql-file (browser), query-sparql-rdfjs |

## Added actors

An actor that is added to one engine but absent from another is worth a second look.

| Actor | Calls buses | query-sparql | query-sparql-file | query-sparql-file (browser) | query-sparql-rdfjs | query-sparql-rdfjs-lite |
|-|-|-|-|-|-|-|
| [`@comunica/actor-warmup-queries-sampled`](https://github.com/comunica/comunica/tree/f551df387e/packages/actor-warmup-queries-sampled)<br>`warmup/actors#queries-sampled` | none | **+ added** | **+ added** | **+ added** | **+ added** | absent |

## Changed parameters of existing actors and mediators

Configs outside this repository that override these components may need the same change.

| Component | Parameter | Base | Head | Engines |
|-|-|-|-|-|
| [`@comunica/actor-init-query`](https://github.com/comunica/comunica/tree/f551df387e/packages/actor-init-query)<br>`init/actors#query` | `mediatorWarmup` | not set | **+** `warmup/mediators#main` | query-sparql, query-sparql-file, query-sparql-file (browser), query-sparql-rdfjs |

Derived from the config files of the engine packages. Not covered are parameters that only have a default value in TypeScript, such as a `@default` annotation, and components of which the id does not start with `urn:comunica:default:`.
