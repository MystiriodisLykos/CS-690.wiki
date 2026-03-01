
The diagrams are primarily made in [mermaid.js](https://mermaid.js.org/) ([Why Mermaid.js](Concepts#why-mermaidjs-diagrams)).
*Visual Paradigm Online* images included as well.

## [UC1: Guest Management](https://github.com/MystiriodisLykos/CS-690/issues/1)

Once UC5 has been implemented this diagram assumes an event has already been selected.

```mermaid
stateDiagram-v2
    state manage <<choice>>
    state option <<choice>>
    other : Other Use Cases
    menu : Guest Menu

    option --> manage : Quit

    state FR3 {
        show : Show All Guests

        [*] --> show
        show --> [*]
    }

    state FR1 {
        new : Enter Guest's Name
        state exists <<choice>>
        state create <<choice>>
        reuse : Guest Already in the System, use them?
        store : Store new Guest Data
        add : Add Guest to Event

        [*] --> new

        new --> exists : Known Guest?
        exists --> store : No
        store --> add
        exists --> reuse : Yes
        reuse --> create
        create --> add : Yes
        create --> store : No

        add --> [*]
    }

    pick : Pick Guest

    state FR2 {
        update : Pick Guest Attendance
        state update_choice <<choice>>
        attend : Set new Attendance

        [*] --> update
        update --> update_choice
        update_choice --> attend : Attending
        update_choice --> attend : Not Attending

        update_choice --> [*] : Quit
        attend --> [*]
    }

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> menu : Guests
    menu --> option : Action?

    option --> FR1 : Invite Guest
    option --> pick : Change Guest Attendance
    pick --> FR2
    option --> FR3 : Show Guests
    FR1 --> FR2

```

#### Visual Paradigm Online

![UC1 Visual Paradigm Model](assets/UC1-Activity-vis.png)

## [UC2: Manage Dietary Requirements](https://github.com/MystiriodisLykos/CS-690/issues/2)

Once UC5 has been implemented this diagram assumes an event has already been selected.

```mermaid
stateDiagram-v2
    state manage <<choice>>
    state goption <<choice>>
    state eoption <<choice>>
    other : Other Use Cases
    gmenu : Guest Menu
    emenu : Event Menu

    goption --> manage : Quit
    eoption --> manage : Quit

    state FR6 {
        select6 : Select Guest
        exists : Select Existing Requirement or new
        enter : Enter New Requirement
        store6 : Save Requirement
        state choice6 <<choice>>

        [*] --> select6 : In Guest Menu
        [*] --> exists : In Event Menu
        select6 --> exists
        exists --> choice6
        choice6 --> enter : new
        choice6 --> store6 : existing
        enter --> store6
    }

    state FR7 {
        guests : Get all Guest Requirements
        events : Get Event Requirements
        show : Show all found Requirements

        [*] --> guests
        guests --> events
        events --> show
        show --> [*]
    }

    state FR13 {
        select13 : Select Guest
        remove : Select Requirement to Remove
        store13 : Update saved data

        [*] --> select13 : In User Menu
        [*] --> remove : In Event Menu
        select13 --> remove
        remove --> store13
        store13 --> [*]
    }

    %% Join nodes used to align the sub FRs
    state joinR <<join>>
    state joinA <<join>>
    state join_ <<join>>

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> gmenu : Guests
    gmenu --> goption : Action?

    manage --> emenu : Event
    emenu --> eoption : Action?

    goption --> joinR
    eoption --> joinR
    joinR --> FR13 : Remove Dietary Requirement

    eoption --> join_
    join_ --> FR7 : Show All Dietary Requirements

    goption --> joinA
    eoption --> joinA
    joinA --> FR6 : Add Dietary Requirement


```

#### Visual Paradigm Online

![UC2 Visual Paradigm Model](assets/UC2-Activity-vis.png)

## [UC3: Expense Management](https://github.com/MystiriodisLykos/CS-690/issues/3)

Once UC5 has been implemented this diagram assumes an event has already been selected.

```mermaid
stateDiagram-v2
    state manage <<choice>>
    state eoption <<choice>>
    other : Other Use Cases
    emenu : Event Menu

    eoption --> manage : Quit

    state FR8 {
        enter : Enter Expense info
        store8 : Save Expense

        [*] --> enter
        enter --> store8
        store8 --> [*]
    }

    state FR9 {
        events : Get Event Expenses
        show : Show Sum of Expenses

        [*] --> events
        events --> show
        show --> [*]
    }

    state FR14 {
        select14 : Select Expense to remove
        store14 : Update Expense Data

        [*] --> select14
        select14 --> store14
        store14 --> [*]
    }

    [*] --> manage : Select What to Manage

    manage --> other : ...

    manage --> emenu : Event
    emenu --> eoption : Action?

    eoption --> FR8 : Add Expense
    eoption --> FR9 : Total Expenses
    eoption --> FR14 : Remove Expense
    %% FR7 --> eoption
```

#### Visual Paradigm Online

![UC3 Visual Paradigm Model](assets/UC3-Activity-vis.png)

## [UC4: Note Management](https://github.com/MystiriodisLykos/CS-690/issues/4)

Once UC5 has been implemented this diagram assumes an event has already been selected.

```mermaid
stateDiagram-v2
    state manage <<choice>>
    state goption <<choice>>
    state eoption <<choice>>
    state noption <<choice>>
    other : Other Use Cases
    gmenu : Guest Menu
    emenu : Event Menu
    nmenu : Note Menu

    goption --> manage : Quit
    eoption --> manage : Quit
    noption --> manage : Quit

    state FR4 {
        select4 : Select Guest
        enter : Enter New Note
        store4 : Save Note

        UC6_FR16 : UC6-FR16
        state UC6_FR16 {
            todo : Mark Todo or Not
        }

        [*] --> select4 : In Guest Menu
        [*] --> enter : In Event Menu
        select4 --> enter
        enter --> UC6_FR16
        UC6_FR16 --> store4
        store4 --> [*]
    }

    state FR5 {
        guests : Get all Guest Notes
        events : Get Event Notes
        show : Show all found Notes

        [*] --> guests
        guests --> events
        events --> show
        show --> [*]
    }

    state FR15 {
        edit : Select Note to Edit
        doEdit : Make Content Changes
        store15 : Update Data
        remove15 : Remove Note
        state choice15 <<choice>>

        [*] --> edit
        edit --> doEdit
        doEdit --> choice15
        choice15 --> remove15 : All Content Removed
        choice15 --> store15 : Otherwise
        remove15 --> store15
        store15 --> [*]
    }

    %% Join nodes used to align the sub FRs
    state joinA <<join>>
    state joinE <<join>>
    state joinS <<join>>

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> gmenu : Guests
    gmenu --> goption : Action?

    manage --> emenu : Event
    emenu --> eoption : Action?

    manage --> nmenu : Notes
    nmenu --> noption : Action?

    noption --> joinE
    joinE --> FR15 : Edit Note

    goption --> joinA
    eoption --> joinA
    joinA --> FR4 : Add Note

    noption --> joinS
    joinS --> FR5 : Show All Notes
```

#### Visual Paradigm Online

![UC4 Visual Paradigm Model](assets/UC4-Activity-vis.png)

## [UC5: Multi-Event System](https://github.com/MystiriodisLykos/CS-690/issues/5)

```mermaid
stateDiagram-v2
    state pickE <<choice>>
    pick : Pick Existing Event or Create

    [*] --> pick
    pick --> pickE

    pickE --> FR10 : Create New
    pickE --> FR11 : Existing

    pickE --> [*] : Quit

    state FR10 {
        enter : Enter Event Name
        create : Create New Event

        [*] --> enter
        enter --> create
        create --> [*]
    }

    state FR11 {
        state manage <<choice>>
        other : Other Use Cases

        state FR12 {
            state confirmC <<choice>>
            del : Delete Event

            [*] --> confirmC : Confirm Deletion
            confirmC --> del : Yes
            confirmC --> [*] : No
            del --> [*]
        }

        [*] --> manage : Select What to manage
        manage --> other : ...
        manage --> FR12 : Delete Event
    }
```

#### Visual Paradigm Online

![UC5 Visual Paradigm Model](assets/UC5-Activity-vis.png)

## [UC6: Todo Notes](https://github.com/MystiriodisLykos/CS-690/issues/22)

Once UC5 has been implemented this diagram assumes an event has already been selected.
```mermaid
stateDiagram-v2
    state manage <<choice>>
    state option <<choice>>
    other : Other Use Cases
    menu : Note Menu

    option --> manage : Quit

    state FR16 {
        select16 : Select Note
        enter : Mark Todo or Not
        store16 : Save Note

        [*] --> select16
        select16 --> enter
        enter --> store16
        store16 --> [*]
    }

    state FR17 {
        guests : Get all Guest Notes
        events : Get Event Notes
        filter : Filter to only Todos
        show : Show all found Todo Notes

        [*] --> guests
        guests --> events
        events --> filter
        filter --> show
        show --> [*]
    }

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> menu : Notes
    menu --> option : Action?

    option --> FR16 : Manage Todos
    option --> FR17 : List Todos
```

#### Visual Paradigm Online

![UC6 Visual Paradigm Model](assets/UC6-Activity-vis.png)

# UI

#### Event Management

```
1) Guests
2) Event
3) Delete Event
4) Notes
5) Quit

Select What to Manage:
```

##### Guest Menu

```
1) Invite Guest
2) Show Guests
3) Change Guest Attendance
4) Add Dietary Requirement
5) Remove Dietary Requirement
6) Add Note
7) Quit

Action?:
```

##### Event Menu

```
1) Add Dietary Requirement
2) Remove Dietary Requirement
3) Show All Dietary Requirement
4) Add Expense
5) Remove Expense
6) Total Expenses
7) Add Note
8) Quit

Action?:
```

##### Note Menu

```
1) Manage Todos
2) List Todos
3) Remove Note
4) Show All Notes
5) Quit

Action?:
```

##### Event Selection Menu

```
1) Event 1
2) Event 2
C) Create New

Pick Existing Event or Create New (C):
```

# Rubric

> - Activity diagrams per each use case (5 pts) designed in Visual Paradigm Online and the final pictures put on a wiki page (3 pts)
> - That means there should be at least 5 activity diagrams