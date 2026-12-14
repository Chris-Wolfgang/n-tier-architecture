# Views and diagram sources

[Back to the index](README.md)

## Views

The current diagram is an overview **poster**: it mixes several kinds of view on one sheet. It stays
as the at-a-glance picture, and C4 views are added as further pages of the same Visio file
([#39](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/39)). Each view uses one notation,
has its own legend, and is written for a named reader.

| View | Notation | For |
|---|---|---|
| Poster (page 1) | Mixed overview; regions link to the detailed pages | Everyone, at a glance |
| Repository catalog (page 2) | UML classes and interfaces, with one DI choice box (linked to page 8) ([data-access.md](data-access.md#the-repository-catalog)) | Developers: the repository implementations and the databases each one talks to |
| Offline sync (page 3) | A numbered flow across the client and Web Service, with a key to the steps | Developers: how a local save is pushed, how conflicts come back, and how pulled pages are applied |
| System context (page 4, C4 level 1) | C4 ([C4 views](c4.md#level-1-system-context)) | Stakeholders and new readers |
| Containers (page 5, C4 level 2) | C4, with protocol-labelled lines ([C4 views](c4.md#level-2-containers)) | Architects and operations: deliverables, data stores, Redis, the identity provider, one stamp per customer |
| Components (page 6, C4 level 3) | C4 ([C4 views](c4.md#level-3-web-service-components)) | Developers: the `IService` chain and the DAL, drawn once |
| Code (page 7, C4 level 4) | UML class ([C4 views](c4.md#level-4-code-the-order-slice)) | Developers: interfaces, `ServiceResult<T>`, `Page<T>`, realization lines |
| Composition root (page 8) | Table, mirroring [composition-root.md](composition-root.md#the-choices-per-host); page 1 marks each choice with a DI choice box | Developers: the DI choices made once at startup |
| Object chains (page 9) | One stack per host and setting, outermost on top, with the legend's colours and lines ([composition-root.md](composition-root.md#what-each-host-ends-up-with)) | Developers: what a caller resolving `IService` or a repository interface actually gets |
| Sequences | UML sequence, in these pages | [Offline sync](offline-sync.md#the-sync-cycle), [sign-in and token refresh](remote-proxies.md#sign-in-sequences) (one per client type), [a request across the wire that fails](errors.md#a-request-across-the-wire-that-fails) |

Rules:

- **One notation per view.** Flowchart diamonds appear only in a flowchart, never in a structural view.
- **Each view says what it is and links to the others.** These pages introduce each view in a sentence
  before showing it.
- **The C4 pages use the standard C4 colours** (people dark blue, the system in focus blue, external
  systems grey). The other pages use the repository's own legend (see [Legend](legend.md)). Whether
  pages 1 to 3 change colour so the two don't clash is
  [#93](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/93).

## Diagram sources

- **Visio is the source of truth for now**, for the poster and for the C4 pages. The SVGs are exported
  with `scripts/Export-DiagramSvg.ps1`.
- **Every view also gets a Mermaid version**, written inline in these pages so it renders on GitHub
  with no tooling. The C4 views live in [C4 views](c4.md), one section per level, each next to the
  Visio page's SVG:
  - C4 context, containers and components: Mermaid C4;
  - code: `classDiagram`;
  - sequences: `sequenceDiagram`;
  - composition root and object chains: Markdown tables.
- **Trial:** [#40](https://github.com/Chris-Wolfgang/n-tier-architecture/issues/40) defines what
  "fits the bill" means. If Mermaid passes, it becomes the source of truth and the Visio file is
  archived or kept for the poster only. If not, Visio stays, and Structurizr DSL is the fallback for
  the C4 views.

While both exist:

- **Visio wins** when the two disagree.
- A PR that changes a view updates the Visio file, its exported SVG **and** the matching Mermaid block
  together.
- The Visio file is binary, so diagram changes go in one Visio pass at a time, never in parallel PRs.
