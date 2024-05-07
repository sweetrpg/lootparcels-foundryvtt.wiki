# How to Create a Parcel

1. Create a Journal entry and page
2. At the top of the page, on a line by itself, enter:
```
$parcel
```
3. Add more lines, one line per item in the parcel:
```
$cypher @UUID[...]{Detonation} l=1d6
$armor @UUID[...]{Leather jerkin} q=4
```
4. Drag the journal page onto an actor to give them the loot!

## Example

```
$parcel
$currency shins 1d6
$armor @UUID[]{Leather jerkin}
$weapon @UUID[]{Light sword} q=1d3
$cypher @UUID[Compendium.world.cyphers.abc123]{A really cool cypher} l=1d6
$parts 1d10
```