---
aliases:
  - Working Note Operations on a Net of Acts
type:
  - "[Type Design](01M5HP91XPHJJ32VJFRR9BP9E1.md)"
subject:
  - "[Premise Optimizing a net](01M6ABZSPEATJ18ZSBCV29TN0M.md)"
  - "[Software Acts](01M3A6328V1FZSP45F54HD1TS6.md)"
comment: The operations that improve a net of acts, the candidates a script finds for each, and the test the agent makes before it changes anything.
vetting: unread
---

`just candidates <note>` finds the candidates of each operation in the Factor of that note, from the net alone.
The agent applies an operation to a candidate only when the candidate meets the operation's criterion, and previews every change.

An open act is an act not succeeded, failed or canceled, and without members.
A link is a `follows` or `precedes` entry between two open acts.
A cycle is an error, not a candidate: the script reports it and stops, since no act may precede itself. [^tarjan]

## Operations

| Operation                 | Candidate                       | Criterion                       |
| ------------------------- | ------------------------------- | ------------------------------- |
| Dissolve a Factor         | fewer than 2 members            | not Wider intent                |
| Drop an implied follows   | implied by a longer chain       | none                            |
| Group a chain             | chain, one entry, one exit      | Joint intent                    |
| Merge a chain             | A only before B, B only after A | One intent, No decision between |
| Merge duplicate acts      | same neighbours                 | Same intent                     |
| Move a line to its act    | line links another act          | Line of the act                 |
| Put an act in a Factor    | no Factor, most links outside   | Part of the intent              |
| Set follows on a decision | links an act it does not follow | Depends on the decision         |
| Set follows on an output  | reads an unordered act's output | Needs the output                |
| Split a Factor            | members in unlinked parts       | Joint intent                    |
| Split an act              | none                            | not One intent                  |

- The candidates of Merge a chain and Merge duplicate acts are the fusions of series and of parallel transitions. [^murata]
- The candidates of Group a chain and Dissolve a Factor are the parts with one entry and one exit and the lazy models of process modeling. [^7pmg] [^rpst] [^weber]
- The candidate of Split a Factor is a Factor whose members fall into parts no link joins.
- The script compares no text: only the agent reads intents, so Split an act has no candidate.
- The candidate of Drop an implied follows is a link outside the transitive reduction. [^reduction]
- The candidate of Set follows on an output is a pair of acts no chain orders, where a note one writes is a note the other reads: `follows` is derived from the flow, and the writer stores it.

## Criteria

The criteria judge any act, so creating an act can check them too.

### Depends on the decision

An act meets it when its work depends on what the decision decides.

### Joint intent

Acts meet it when their intents together make up one state that no Factor's intent states yet. [^wbs]

### Line of the act

A line meets it when it states work of that act.

### Needs the output

An act meets it for another act when its work needs what that act writes, not only the same note.

### No decision between

Two acts of a chain meet it when the first decides nothing the second waits on, and no one reviews the first result before the second starts.

### One intent

Acts meet it when one intent states all their work as one state.
An order of acts alone does not meet it: it is sequential cohesion, which ranks below functional cohesion. [^cohesion]

### Part of the intent

An act meets it for a Factor when its intent states part of the state the Factor's intent states. [^wbs]

### Same intent

Two acts meet it when their intents state the same state.

### Wider intent

A Factor meets it when its intent states more than the intents of its members.

## Sources

[^murata]: Murata lists six reductions that keep liveness, safeness and boundedness, among them the fusion of series transitions and the fusion of parallel transitions, Fig. 22, p. 553.

    - Murata, "Petri Nets: Properties, Analysis and Applications", Proceedings of the IEEE 77(4):541–580, 1989, DOI 10.1109/5.24143

[^cohesion]: Stevens, Myers and Constantine rank sequential cohesion, where one part's output is the next part's input, below functional cohesion, where all parts serve one well-defined task.

    - Stevens, Myers, Constantine, "Structured design", IBM Systems Journal 13(2):115–139, 1974, DOI 10.1147/sj.132.0115

[^7pmg]: Mendling, Reijers and van der Aalst replace a large part with a single entry and a single exit by one activity that points to it as a model of its own, G7.

    - Mendling, Reijers, van der Aalst, "Seven process modeling guidelines (7PMG)", Information and Software Technology 52:127–136, 2010

[^rpst]: Vanhatalo, Völzer and Koehler decompose a workflow graph into a unique hierarchy of parts with a single entry and a single exit, in linear time.

    - Vanhatalo, Völzer, Koehler, "The refined process structure tree", Data & Knowledge Engineering 68(9):793–818, 2009, DOI 10.1016/j.datak.2009.02.015

[^weber]: Weber, Reichert, Mendling and Reijers name eight process model smells, among them the redundant fragment and the lazy model.
    They extract a fragment into a model of its own.

    - Weber, Reichert, Mendling, Reijers, "Refactoring large process model repositories", Computers in Industry 62(5):467–486, 2011, DOI 10.1016/j.compind.2010.12.012

[^reduction]: Aho, Garey and Ullman define the transitive reduction, the fewest links with the same reachability, unique for an acyclic graph.

    - Aho, Garey, Ullman, "The transitive reduction of a directed graph", SIAM Journal on Computing 1(2), 1972

[^tarjan]: Tarjan finds the strongly connected components of a directed graph in linear time by depth-first search.

    - Tarjan, "Depth-first search and linear graph algorithms", SIAM Journal on Computing 1(2), 1972, DOI 10.1137/0201010

[^wbs]: The 100% rule of a work breakdown structure lets the children of an element add up to exactly the work of that element, read through PMI's summary of its Practice Standard.

    - PMI, "Work Breakdown Structure", <https://www.pmi.org/blog/work-breakdown-structure>

<!-- vim: set conceallevel=1: -->
