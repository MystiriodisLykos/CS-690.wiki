
The current domain model is made in [mermaid.js](https://mermaid.js.org/) ([[Concepts#Why mermaid.js diagrams|Why Mermaid.js?]])
The original *Visual Paradigm Online* model is [[#Original|below]]

## Domain Model
```mermaid
classDiagram
    direction RL
    class X["Expense"] {
        item : String
        amount : Number
    }
    class E["Event"] {
        name : String

        inviteGuest(Guest)
        getGuestList() List~Guest~

        addExpense(Expense)
        removeExpense(Expense)
        getExpenseTotal() Number
        getExpenseList() List~Expense~

        addDietaryRequirement(DietaryRequirement)
        removeDietaryRequirement(DietaryRequirement)
        getAllDietaryRequirements() List~DietaryRequirement~

        addNote(Note)
        removeNote(Note)
        getAllNotes() List~Note~
        addTodoNote(TodoNote)
        removeTodoNote(TodoNote)
        getAllTodoNotes() List~TodoNote~
    }
    class D["DietaryRequirement"] {
        requirement : String
    }
    class N["Note"] {
        note : String
    }
    class T["TodoNote"] {

    }
    class A["InvitationStatus"] {
        <<enumeration>>
        Pending
        Accepted
        Rejected
    }
    class G["Guest"] {
        name : String

        addDietaryRequirement(DietaryRequirement)
        removeDietaryRequirement(DietaryRequirement)
        getDietaryRequirements() List~DietaryRequirement~
    }
    class I["Invitation"] {
        acceptInvitation()
        rejectInvitation()

        addNote(Note)
        removeNote(Note)
        getNotes() List~Note~
        addTodoNote(TodoNote)
        removeTodoNote(TodoNote)
        getTodoNotes() List~TodoNote~
    }

    I "*" o-- "1" G
    I "*" o-- "1" A

    X "*" --* "1" E
    E "*" o-- "*" D

    E "1" *-- "*" T
    N "1" --o "1" T

    D "*" --o "*" G
    N "*" --* "1" I
    E "1" *-- "*" N

    T "*" --* "1" I
    E "1" *-- "*" I
```

Some things to note about the model.

`TodoNotes` are composed of a `Note` instead of inheriting it so we favor composition over inheritance.
It is simply a wrapper containing a regular Note, but the wrapper marks it as being a Todo item.

`DietaryRequirement` is many to many because several Guests or Events could have the same Dietary Requirements.
e.g. The same "Vegan" requirement instance is shared between all vegan Guests and Events instead of creating multiple instances for each Guest/Event.

The `Guest` to `Invitation` relation is 1 Guest can have many Invitations, each for a different event.
Letting us keep track of the Invitation Status separately from the Guests themselves.

`Note` and `TodoNote` are then attached to Invitations instead of Guests directly for the same reason as Invitation Statuses.
The user likely does not need to share a Todo Note for a particular Guest across Events, and in fact may want to have different Notes on a Guest per Event.
e.g. "Larry is bringing the plates to the picnic" and "Larry still owes me $20 for the theme park entrance fee" should likely be stored per Event and not all directly on the "Larry" Guest.

`DietaryRequirement` is attached directly to a Guest because their Dietary Requirements are intrinsic to the Guest.
It doesn't seem like there can be an instance where a Guest is lactose intolerant at one Event and not at another.

# Original

This is the original domain model created in *Visual Paradigm Online*.

![Domain Model](assets/domain_model-vis.png)

# Rubric

> - Domain model is designed in Visual Paradigm Online and the final pictures put on a wiki page (3 pts)
> - Domain model has at least 5 elements (class) (3 pts) corresponding to the domain (5pts) [it makes sense for the domain]
