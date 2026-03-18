
High level conceptual info for developers about *Why* the system is the way it is.

The documentation follows the [Diátaxis](https://diataxis.fr/) model with an additional high-level split between "Developer Docs" and "User Docs".

This document should be the home page for all all Conceptual/Explanation documentation.
It should contain links to all Conceptual documentation and contain other conceptual documentation that may not be significant enough to have its own page.

- [Architecture](Architecture)
- [Domain Model](Domain-Model)
- [Activity Diagrams](Activity-Diagrams)

# Why mermaid.js diagrams

The main reason diagrams are made in [mermaid.js](https://mermaid.js.org/) is so that they are tracked in the wiki's git repo and we can edit it without needing a third party account.
i.e. we don't need to have an account on another service to save/edit the diagram.

GitHub renders the diagram in a vector based interactive window, allowing us to zoom in or move around complex diagrams with high visual fidelity.
If we instead had pictures of another tool's rendered diagram we would need a very high resolution image for the same fidelity.
Taking up more storage space then the mermaid diagram.

It also has the following small advantages:
- It plays nice with all of GitHub's themes.
- It scales appropriately to screens with different aspect ratios.
- Text can be copied from it.

## Why not use mermaid.js

Its worth talking a little about the downsides of mermaid.js as well.
If diagraming alternative comes out in the future that has the advantages of mermaid.js and addresses these issues it may be worth switching.

Unfortunately, positioning elements is pretty difficult and a skill in its own right, especially for non-flowchart diagrams.
Typically, passable results can be achieved by changing the order elements are defined in and/or adding invisible links (`~~~`, only for flowcharts) but it's not ideal.

Having arrows that flow "backwards" in relation to rest of the diagram is mostly impossible, for most diagram types.

In most diagram types there is no good way to add notes directly on the diagram.

# Why are names just a string

Basically because of this article, [Falsehoods Programmers Believe About Names](https://www.kalzumeus.com/2010/06/17/falsehoods-programmers-believe-about-names/).
Using a plain string lets the user use any naming convention that may be appropriate for them.
