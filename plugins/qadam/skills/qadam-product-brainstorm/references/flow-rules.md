# Screen flowchart in FigJam

Draw with generate_diagram, type flowchart LR. Before the call,
load the figma-generate-diagram skill from the Figma plugin.

1. Lane = subgraph: id laneA, laneB; title "A · Name".
   Lanes go in the order of the user's path.
2. Screen = rectangle a1["A1 · Name"]. Code and name match brief.md.
3. Condition or system decision = diamond, no code: it's not a screen.
4. Start and end = oval. Push, SMS, email = parallelogram.
5. Every arrow between screens is labeled with the user's action
   in their words. A transition with no action (the system does it)
   has no label.
6. Branches and exceptions come after the main path of the same lane.
7. Node ids in Latin camelCase. Not end, graph, subgraph.
8. No emoji, HTML or \n in labels. Labels with symbols go in quotes.
9. No back arrows (loops): they would cross screens in the Figma section.
10. After generating, check the nodes against the screens table in
    brief.md and put the board link in the "Flowchart" section.
