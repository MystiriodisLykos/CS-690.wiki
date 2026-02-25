
## [UC1: Guest Management](https://github.com/MystiriodisLykos/CS-690/issues/1)

```mermaid
stateDiagram-v2
    state manage <<choice>>
    state option <<choice>>
    other : Other Use Cases
    menu : Guest Menu

    option --> manage : Quit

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

    state FR2 {
        update : Guest Attendance
        state update_choice <<choice>>
        attend : Set new Attendance

        [*] --> update
        update --> update_choice
        update_choice --> attend : Attending
        update_choice --> attend : Not Attending

        update_choice --> [*] : Quit
        attend --> [*]
    }

    state FR3 {
        show : Show All Guests

        [*] --> show
        show --> [*]
    }

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> menu : Guests
    menu --> option : Action?

    option --> FR1 : Invite Guest
    option --> FR2 : Change Guest Attendance
    option --> FR3 : Show Guests
    FR1 --> FR2

    FR2 --> menu
    FR3 --> menu
```

## [UC2: Manage Dietary Requirements](https://github.com/MystiriodisLykos/CS-690/issues/2)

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
        exists : Select Existing Restriction or new
        enter : Enter New Restriction
        store6 : Save Restriction
        state choice6 <<choice>>

        [*] --> select6 : In Guest Menu
        [*] --> exists : In Event Menu
        select6 --> exists
        exists --> choice6
        choice6 --> enter : new
        enter --> store6
    }

    state FR7 {
        guests : Get all Guest Restrictions
        events : Get Event Restrictions
        show : Show all found Restrictions

        [*] --> guests
        guests --> events
        events --> show
        show --> [*]
    }

    state FR13 {
        select13 : Select Guest
        remove : Select Restriction to Remove
        store13 : Update saved data

        [*] --> select13
        select13 --> remove
        remove --> store13
        store13 --> [*]
    }

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> gmenu : Guests
    gmenu --> goption : Action?

    manage --> emenu : Event
    emenu --> eoption : Action?

    goption --> FR13 : Remove Dietary Requirment
    FR13 --> goption

    goption --> FR6 : Add Dietary Requirment
    eoption --> FR6 : Add Dietary Requirment

    eoption --> FR7 : Show All Dietary Requirments
    FR7 --> eoption
```

## [UC3: Expense Management](https://github.com/MystiriodisLykos/CS-690/issues/3)



## [UC4: Note Management](https://github.com/MystiriodisLykos/CS-690/issues/4)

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

    state FR4 {
        select4 : Select Guest
        enter : Enter New Note
        store4 : Save Note

        [*] --> select4 : In Guest Menu
        [*] --> enter : In Event Menu
        select4 --> enter
        enter --> store4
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
        select15 : Select Guest
        edit : Select Note to Edit
        doEdit : Make Content Changes to Note
        store15 : Update Data
        remove15 : Remove Note
        state choice15 <<choice>>

        [*] --> select15
        select15 --> edit
        edit --> doEdit
        doEdit --> choice15
        choice15 --> remove15 : All Content Removed
        choice15 --> store15 : Otherwise
        remove15 --> store15
        store15 --> [*]
    }

    [*] --> manage : Select What to Manage

    manage --> other : ...
    manage --> gmenu : Guests
    gmenu --> goption : Action?

    manage --> emenu : Event
    emenu --> eoption : Action?

    goption --> FR15 : edit Note
    FR15 --> goption

    goption --> FR4 : Add Note
    eoption --> FR4 : Add Note

    eoption --> FR5 : Show All Notes
    FR5 --> eoption
```

## [UC5: Multi-Event System](https://github.com/MystiriodisLykos/CS-690/issues/5)



## [UC6: Todo Notes](https://github.com/MystiriodisLykos/CS-690/issues/22)



# Rubric

> - Activity diagrams per each use case (5 pts) designed in Visual Paradigm Online and the final pictures put on a wiki page (3 pts)
> - That means there should be at least 5 activity diagrams