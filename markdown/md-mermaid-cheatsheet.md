# Mermaid Cheatsheet

A quick reference for creating diagrams in Markdown with Mermaid.

## Diagram Block

Mermaid diagrams are fenced code blocks with the `mermaid` language identifier:

````markdown
```mermaid
flowchart LR
    A[Start] --> B[Finish]
```
````

## Flowchart

```mermaid
flowchart LR
    A[Start] --> B{Continue?}
    B -->|Yes| C[Process]
    B -->|No| D[Stop]
```

````markdown
```mermaid
flowchart LR
    A[Start] --> B{Continue?}
    B -->|Yes| C[Process]
    B -->|No| D[Stop]
```
````

### Direction

| Direction | Meaning |
| --- | --- |
| `TB` or `TD` | Top to bottom |
| `BT` | Bottom to top |
| `LR` | Left to right |
| `RL` | Right to left |

## Nodes and Shapes

```mermaid
flowchart LR
    A[Rectangle]
    B(Rounded)
    C([Stadium])
    D[(Database)]
    E((Circle))
    F{Diamond}
    G{{Hexagon}}
    H[/Parallelogram/]
    I[\Trapezoid\]
```

````markdown
```mermaid
flowchart LR
    A[Rectangle]
    B(Rounded)
    C([Stadium])
    D[(Database)]
    E((Circle))
    F{Diamond}
    G{{Hexagon}}
    H[/Parallelogram/]
    I[\Trapezoid\]
```
````

## Links

```mermaid
flowchart LR
    A --> B
    C --- D
    E -- Label --> F
    G -->|Label| H
    I -.-> J
    K ==> L
```

| Syntax | Appearance |
| --- | --- |
| `A --> B` | Arrow |
| `C --- D` | Line |
| `E -- Label --> F` | Arrow with label |
| `G -->|Label| H` | Arrow with label |
| `I -.-> J` | Dotted arrow |
| `K ==> L` | Thick arrow |

## Subgraphs

```mermaid
flowchart TB
    subgraph Frontend
        UI[User Interface]
        API[API Client]
    end

    subgraph Backend
        Server[Server]
        Database[(Database)]
    end

    UI --> API --> Server --> Database
```

````markdown
```mermaid
flowchart TB
    subgraph Frontend
        UI[User Interface]
        API[API Client]
    end

    subgraph Backend
        Server[Server]
        Database[(Database)]
    end

    UI --> API --> Server --> Database
```
````

## Organization Chart

Use a top-to-bottom flowchart to show reporting relationships. Connect each manager to their direct reports:

```mermaid
flowchart TB
    CEO[Chief Executive Officer] --> CTO[Chief Technology Officer]
    CEO --> CFO[Chief Financial Officer]
    CTO --> ENG[Engineering]
    CTO --> IT[IT]
    CFO --> FIN[Finance]
```

````markdown
```mermaid
flowchart TB
    CEO[Chief Executive Officer] --> CTO[Chief Technology Officer]
    CEO --> CFO[Chief Financial Officer]
    CTO --> ENG[Engineering]
    CTO --> IT[IT]
    CFO --> FIN[Finance]
```
````

## Sequence Diagram

```mermaid
sequenceDiagram
    actor User
    participant API
    participant DB

    User->>API: Send request
    API->>DB: Query data
    DB-->>API: Return result
    API-->>User: Send response
```

````markdown
```mermaid
sequenceDiagram
    actor User
    participant API
    participant DB

    User->>API: Send request
    API->>DB: Query data
    DB-->>API: Return result
    API-->>User: Send response
```
````

### Sequence Activations and Notes

```mermaid
sequenceDiagram
    participant Client
    participant Server

    Client->>+Server: Request
    Note right of Server: Process the request
    Server-->>-Client: Response
```

## State Diagram

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review
    Review --> Published
    Review --> Draft
    Published --> [*]
```

````markdown
```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Review
    Review --> Published
    Review --> Draft
    Published --> [*]
```
````

## Class Diagram

```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish

    class Animal {
        +String name
        +makeSound()
    }

    class Duck {
        +swim()
        +makeSound()
    }
```

````markdown
```mermaid
classDiagram
    Animal <|-- Duck
    Animal <|-- Fish

    class Animal {
        +String name
        +makeSound()
    }

    class Duck {
        +swim()
        +makeSound()
    }
```
````

## Entity Relationship Diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    CUSTOMER {
        int id
        string name
    }
    ORDER {
        int id
        date createdAt
    }
```

````markdown
```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    CUSTOMER {
        int id
        string name
    }
    ORDER {
        int id
        date createdAt
    }
```
````

## Gantt Chart

```mermaid
gantt
    title Project Schedule
    dateFormat YYYY-MM-DD

    section Planning
    Requirements :a1, 2026-01-01, 5d
    Design       :a2, after a1, 4d

    section Development
    Implementation :a3, after a2, 10d
    Testing        :a4, after a3, 5d
```

````markdown
```mermaid
gantt
    title Project Schedule
    dateFormat YYYY-MM-DD

    section Planning
    Requirements :a1, 2026-01-01, 5d
    Design       :a2, after a1, 4d

    section Development
    Implementation :a3, after a2, 10d
    Testing        :a4, after a3, 5d
```
````

## Pie Chart

```mermaid
pie title Programming Languages
    "JavaScript" : 40
    "Python" : 35
    "Go" : 25
```

````markdown
```mermaid
pie title Programming Languages
    "JavaScript" : 40
    "Python" : 35
    "Go" : 25
```
````

## Styling

```mermaid
flowchart LR
    A[Start] --> B[Important]
    B --> C[Finish]

    style A fill:#d4edda,stroke:#155724
    style B fill:#fff3cd,stroke:#856404
    style C fill:#d1ecf1,stroke:#0c5460
```

Apply styles to individual nodes:

````markdown
```mermaid
flowchart LR
    A[Start] --> B[Important]
    style A fill:#d4edda,stroke:#155724
    style B fill:#fff3cd,stroke:#856404
```
````

## Useful Practices

- Keep node IDs short and readable.
- Use descriptive labels inside node brackets.
- Use subgraphs to group related components.
- Use a consistent flow direction throughout a diagram.
- Put the source block in an ordinary Markdown fenced code block.
- Preview diagrams because GitHub, VS Code, and Mermaid versions may differ.
- Add comments with `%%` when maintaining complex diagrams.

```mermaid
flowchart LR
    %% This comment is not rendered.
    A[Start] --> B[Finish]
```
