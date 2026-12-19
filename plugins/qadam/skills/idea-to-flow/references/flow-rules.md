# Screen flowchart in FigJam

Draw with `generate_diagram`, type `flowchart LR`. Before the call, load the
`figma-generate-diagram` skill from the Figma plugin. Board name:
"Qadam — <Feature> flow".

## Shapes

| Shape | Means | Mermaid |
|---|---|---|
| Frame (subgraph) | one flow = one lane | `subgraph laneA ["A · Start practice"]` |
| Rectangle | a screen, always with its code | `a1["A1 · Choose practice"]` |
| Diamond | a system check, **no code**: it is not a screen | `ok{"Set loaded?"}` |
| Oval | start or end | `start(["Opened Practice"])` |
| Parallelogram | outside event: push, email | `push[/"Push: streak at risk"/]` |
| Labelled arrow | the user's action | `a1 -->\|"tapped Start practice"\| a2` |

## Rules

1. **One frame is one flow.** Lane = `subgraph` with id `laneA`, `laneB`…
   and title "A · Name". Lanes go in the order of the user's path.
2. **Every screen is a rectangle** `a1["A1 · Name"]`. Code and name are
   exactly as in the brief's screen table.
3. **Every system check is a diamond without a code** ("Set loaded?",
   "Answer correct?"). Only rectangles get codes.
4. **Every arrow is labelled.**
   - From a screen or the start oval: the user's action in their words,
     past tense ("tapped Check answer").
   - From a diamond: the answer of the check ("yes" / "no", "loaded" / "failed").
   - From a screen that changes by itself (loading): the user's action is
     "waited", into the diamond that decides what comes next.
5. Branches and states (error, empty) come after the main path of the same lane.
6. No back arrows (loops). Describe the loop in the brief.
7. Node ids: Latin camelCase (`a1`, `okLoad`). Never `end`, `graph`, `subgraph`.
8. Labels: no emoji, no HTML, no `\n`. Every label in double quotes.

## Example

```mermaid
flowchart LR
  start(["Opened Practice"])
  subgraph laneA ["A · Start practice"]
    a1["A1 · Choose practice"]
    a2["A2 · Loading set"]
    okLoad{"Set loaded?"}
    a3["A3 · Set failed to load"]
  end
  subgraph laneB ["B · Answer questions"]
    b1["B1 · Question"]
  end
  start -->|"opened Practice"| a1
  a1 -->|"tapped Start practice"| a2
  a2 -->|"waited"| okLoad
  okLoad -->|"loaded"| b1
  okLoad -->|"failed"| a3
```

## After generating

Check every rectangle against the screen table in brief.md (same codes, same
names, nothing extra, nothing missing), put the board link in "Flowchart" and
fill the "Cross-check" table.
