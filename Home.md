
Business Requirement

> This software will provide a CLI to help with event planning by providing a central place to keep track of all the information the user may need for the event.

```mermaid
flowchart
    direction RL
    subgraph E[Event Management]
        direction TB
        E_M([Manage Guests]) ~~~
        E_E([Manage Expenses]) ~~~
        E_N([Manage Notes])
    end

    subgraph S[Event Selection]
        direction TB
        S_P([Select Event]) ~~~
        S_C([Create Event])
    end

    Start[Start application] --> S
    S_P --> E
    S_C ~~~ E_E
```
<!-- Using Mermaid instead of excalidraw so it is more easily modified in the future
without the use of third party tools. Plus it is semi-interactive.
Though it admittedly does not look as nice. -->
Prototype GUI for individual event management

## Use Cases

### [UC1: Guest Management](https://github.com/MystiriodisLykos/CS-690/issues/1)

- [FR1: The User can add a Guest to the Event](https://github.com/MystiriodisLykos/CS-690/issues/6)
- [FR2: The User can mark a Guest as Attending or Not Attending](https://github.com/MystiriodisLykos/CS-690/issues/7)
- [FR3: The User should be able to get a list of all Guests](https://github.com/MystiriodisLykos/CS-690/issues/8)

### [UC2: Manage Dietary Requirements](https://github.com/MystiriodisLykos/CS-690/issues/2)

- [FR6: The user can add Dietary Requirements to the Event or Guests](https://github.com/MystiriodisLykos/CS-690/issues/11)
- [FR7: The user can see all Dietary Requirements for the Event](https://github.com/MystiriodisLykos/CS-690/issues/12)
- [FR12: The user can remove Dietary Requirements from the Event or Guests](https://github.com/MystiriodisLykos/CS-690/issues/19)

### [UC3: Expense Management](https://github.com/MystiriodisLykos/CS-690/issues/3)

- [FR7: The user can add Expenses to the Event](https://github.com/MystiriodisLykos/CS-690/issues/13)
- [FR8: The user can view the total Expenses to the Event](https://github.com/MystiriodisLykos/CS-690/issues/14)

### [UC4: Note Management](https://github.com/MystiriodisLykos/CS-690/issues/4)

- [FR4: The user can add Notes the Event and Guests](https://github.com/MystiriodisLykos/CS-690/issues/9)
- [FR5: The user can see all Notes for the Event](https://github.com/MystiriodisLykos/CS-690/issues/10)
- [FR14: The user can edit Notes](https://github.com/MystiriodisLykos/CS-690/issues/21)

### [UC5: Multi-Event System](https://github.com/MystiriodisLykos/CS-690/issues/5)

- [FR9: The user can create a new Event](https://github.com/MystiriodisLykos/CS-690/issues/15)
- [FR10: The user can create choose which Event to work on](https://github.com/MystiriodisLykos/CS-690/issues/16)
- [FR11: The User can delete an Event](https://github.com/MystiriodisLykos/CS-690/issues/17)

### [UC6: Todo Notes](https://github.com/MystiriodisLykos/CS-690/issues/22)

- [FR15: The User can optional mark/unmark a Note as Todo](https://github.com/MystiriodisLykos/CS-690/issues/23)
- [FR16: The User can list all Notes marked as a Todo](https://github.com/MystiriodisLykos/CS-690/issues/24)

### Non-Functional Requirements

- [NFR1: The Notes, Expense, and Dietary Requirements systems should use a common underlying system](https://github.com/MystiriodisLykos/CS-690/issues/18)
- [NFR2: The System should provide data backups](https://github.com/MystiriodisLykos/CS-690/issues/25)

## Prioritization of Requirements

The following is an overview of the prioritization of the high level use cases.
For more in depth prioritization on the use cases and features see the [Priority Reasoning](https://github.com/users/MystiriodisLykos/projects/3/views/7?filterQuery=&sortedBy%5Bdirection%5D=asc&sortedBy%5BcolumnId%5D=Title) in the project page.

### High
[UC1: Guest Management](https://github.com/MystiriodisLykos/CS-690/issues/1), Several of the other use cases depend on there being guests to add so we need its functionality.

[UC4: Note Management](https://github.com/MystiriodisLykos/CS-690/issues/4), much of the other use cases can be done through this system with additional manual work.
e.g. Expenses can be notes the end user just has to add them together themselves.

If we only get these two requirements done then the software still provides some use to the user

[NFR2: The System should provide data backups](https://github.com/MystiriodisLykos/CS-690/issues/25).
Given that the data could be critical to the users plans and the planning is causing them lots of stress we need to make sure in the event of data corruption or them wanted to do a major revert they have backups available.

### Medium

[UC2: Manage Dietary Requirements](https://github.com/MystiriodisLykos/CS-690/issues/2) and [UC3: Expense Management](https://github.com/MystiriodisLykos/CS-690/issues/3)

As stated, both of these could be addressed through UC5 though not in the ideal way.
These are refinements of the existing system.

### Low

[UC6: Todo Notes](https://github.com/MystiriodisLykos/CS-690/issues/22).
Like UC2 and UC3 this seems like a refinement of the notes system.
However, it is lower priority because it seems like dietary requirements and expenses are more important/urgent for the client then a more general todo list.

[UC5: Multi-Event System](https://github.com/MystiriodisLykos/CS-690/issues/5), the scenario didn't specify this needs to be reusable for other events.
However, having this will more easily let the user plan additional events in the future.
Without it they would need to re-install or manually remove everything from the existing event.

## Constraints

The software must meet the following technical constraints:
- The UI will be console-based
- Created using the latest dotnet version

## Assigned Scenario

> **Scenario: A Day in the Life of Emma**
> 
> **Morning**
> 
> Emma sits at her kitchen table with a notebook, trying to plan a family reunion. She jots down some ideas: “Food, venue, activities.” After a few minutes, she realizes she doesn’t even know how many people are coming yet. “Did Aunt Sophie say she’s bringing her kids?” she wonders.
> 
> **Late Morning**
> 
> At work, Emma gets a text from her brother, Ben. “Hey, did you decide on the menu yet? I can help with drinks,” he writes. Emma realizes she hasn’t even started on the menu and feels overwhelmed by all the tasks left to do.
> 
> **Lunch**
> 
> During lunch, Emma remembers a cousin mentioning dietary restrictions at the last family dinner. “Was it no dairy or no gluten?”she thinks. She jots down a reminder to check, but it quickly gets buried under other sticky notes.
> 
> **Afternoon**
> 
> On the way home, Emma stops by a party store to look at decorations. She wonders if her budget will stretch to cover everything she needs. “Do I even have enough saved for the food and venue?”she mutters, realizing she hasn’t tracked her expenses yet.
> 
> **Evening**
> 
> Back home, Emma spreads her notes across the table. There are half-written guest lists, a rough budget, and ideas for activities scattered everywhere. “If only I had a single place to organize all of this,” she sighs, setting the notebook aside.
