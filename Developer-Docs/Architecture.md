
This project will use a small Model-View-Controller Architecture.

The current diagram is made in [mermaid.js](https://mermaid.js.org/) ([Why Mermaid.js](Concepts#why-mermaidjs-diagrams))
The original *excaladraw* model is [below](#original)

```mermaid
flowchart LR
    U([User])

    subgraph D[Domain Model]
        C(Controller)
        V(View)
        M(Model)
    end

    S[(Storage)]

    C -->|Show<br/>Domain Data| V
    C <-->|Get/Put<br/>Domain Data| M
    V -->|Response<br/>Text| U
    U -->|Request| C
    C -->|Specification| U

    M <-->|Store/Retrieve| S
```

The *Model*, *View*, and *Controller* all speak the [Domain Model](Domain-Model) language to each other.

The *Model* loads and saves Domain Data to storage.
And the *View* shows the Domain Data in the user interface.

The *Controller* is a little more complicated.
It is responsible for the direct user interaction.
It translates the interactions into requests for some piece of domain data consistent with the [Use Cases](Dev-Home.md#use-case) and passes the domain data the *Viewer*.
And it can go can back and forth with the user to control the user interface requesting *Specification*.
i.e. The controller might not have enough information currently to form a coherent piece of Domain Data, so it can ask the User to *Specify* something or add additional information.

# Original 

This is the original Architecture Diagram created in *Excalidraw*.

![Architecture Diagram](assets/architecture-vis.png)

# Rubric

> - A proper architecture is designed that matches the project (3 pts)
> - It is designed with excalidraw and final pictures put on a wiki page (3 pts)