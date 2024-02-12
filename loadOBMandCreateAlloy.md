```mermaid
flowchart TD
  A((Start)) --> B(Create HashSet)
  B --> C(Try Creating ResourceSet,\nCatch File not Found Exception)
  C --> D(Load Resource with Dependencies)
  D --> E(Try Creating SysMLUtil and SysML Adapter,\nCatch UML Model Error and File Not Found)
  E --> F(Wait for Resource to finish loading)
  F --> G(Get Named Element)

```