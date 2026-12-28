# VOLUTA PHerc. 842: an automatic unrolling, 105 turns with ink, first pass

**This is a first automatic pass, not a finished scroll.** 30 % of the papyrus is on none of the turns (27 % when the smaller
second layers count too). A turn jumps onto the neighbouring sheet about once on every 3 cm of line, 5.6 % of the surface runs over holes where
no sheet was found, 2.7 % is stretched, and on 16 % the number of the turn is in doubt. The last three are marked,
node by node. Look at the spot in the scan before you build on it.

![Turn 83 of PHerc. 842, left the papyrus in the scan, right the same place with the output of the ink model](figures/rows.jpg)

*Turn 83, 2.8 cm of it: left the papyrus as the scan shows it, right the same place with what the ink model sees. It is the output of a model, not a reading, and nobody has edited it.*

[![The unrolled strip of PHerc. 842, doubtful places in colour](figures/strip.jpg)](https://andreashad04.github.io/voluta-pherc0842/)

*The whole strip in 7 rows, 7.4 m from the outermost turn (top left) to the core (bottom right), with the numbers of the turns.
Below, the framed piece from near, 7.6 cm wide. In colour what this set doubts itself: violet lies over a hole, yellow is stretched, orange is
where the number is in doubt. A place without colour can be wrong too. The dark strokes are the output of an ink model. Of the outermost turns (135 and up) only pieces are left. On turns 101 and 102 and at the lower right of turn 118 the ink model lays large dark patches that do not look like writing.*

The strip in the browser, nothing to install: <https://andreashad04.github.io/voluta-pherc0842/>

https://github.com/user-attachments/assets/56ef8d29-4b12-445e-a922-6b0c8eb3b31d

*The closed scroll rolls open, in 44 seconds ([film page](https://andreashad04.github.io/voluta-pherc0842/film/), [in 4K](https://github.com/AndreasHad04/voluta-pherc0842/releases/latest/download/pherc0842_film_4k.mp4)). The shape, the papyrus and the ink come
from the scan and the models, faults included. The colours, the light and the table are added. At 8 seconds the circles show three places where a turn jumps onto the next sheet.*

## Why

PHerc. 842 is a carbonised papyrus scroll from Herculaneum, and it is still rolled up. I know of no other unrolling of it. A voluta is one turn of a rolled papyrus.
Sheets are usually traced by hand or from a hand set seed, piece by piece. I wanted to know what happens when a computer counts all sheets of a whole scroll at
once, without a traced surface, a seed or a point set by hand, and where that breaks.

## What I tried

1. **Winding phase.** The public winding surface model v3 runs on the whole scan at 7.9 um in tiles of 192 voxels, one every 96. In
   every tile its phase is a whole number on each sheet, but each tile starts counting anywhere.
2. **One number for every sheet.** All steps from sheet to sheet that the tiles see are solved together for the whole scroll. A number
   that no sheet carries costs something, and so does moving a point away from the first count.
3. **Laying flat.** The points of one turn are laid into the plane as rigidly as possible, then every node is set onto its own sheet
   again. Where two layers carry one number (folds, crushed places) the smaller one goes into `second_layers`.
4. **Holes and air.** A turn runs on over a hole when the papyrus on both sides carries its number, and the place is marked. Surface
   that runs through air is cut out, so the turns have ragged edges and gaps where the scroll is torn.
5. **Cutting jumps.** The way from every point of a turn to the next one is measured across the layers of the scan. A sheet with its gap is about 12 voxels thick
   at 7.9 um, so a way of 12 voxels or more across the layers (11 where a point between them is missing) means that the surface has left its sheet. There it is cut, and
   what lies beside the cut is marked as doubtful. This asks only the scan, not the winding model that made the count. What lay on the tube and the printed parts that hold the scroll went out
   too (49.3 cm2). Parts of a turn that ran back on themselves went out (199 cm2), and so did surface in the noise at the edge of my volume (47 cm2). The turns went from 5,364 to 4,907 cm2, counted on the flat grid. Measured in space the loss is 1,947 cm2, 28.8 %, a good part of
   it steep steps between two sheets.
6. **Ink.** The public Studio ink model reads the layers around every turn. Nobody has edited what it found.

What goes in besides the scan are the winding model and the centre line of the scroll, which a program found too. There is no public volume of this scroll yet. I rebuilt one from the X-ray projections the Vesuvius Challenge published in December, with [scrollrebuild](https://github.com/passhatk/scrollrebuild) by passhatk. The organisers have seen it and said it may be shown. They will make an official volume, and then I move the sheets onto it. The code follows under MIT in January.

## What came out

105 flat meshes, one a turn, 4,907 cm2 over 8.2 cm of the height (planes 610 to 11,030 of the 7.91 um scan). Every grid point counts there for a square of 0.13 mm. When only squares with all four corners count it is 4,682 cm2. Side by side they are a strip of 7.4 m. Where the torn edges of two neighbours
overlap (0.6 % of the area) the strip shows one of them, the single pictures show both.
For the most part the lines follow the sheets. These are the places where they do not:

![A plane of the scan with the turns drawn in, jumps circled](figures/plane.jpg)

*Plane 6,406 of the scan, left as it is, right with the turns drawn in (blue and green in turn, marked places in the colours of the strip above).
Below, the framed 4.4 mm, there the turns are thin dots so that the scan under them stays visible. Every line in this piece was gone through one by one, enlarged.
The 10 circles are places where a line steps sideways, mostly onto the neighbouring sheet, or stays off the papyrus for 0.3 mm or more. 7 of them carry a mark of the set, 3 do not. The piece was not picked: it lies halfway out, right of the centre, on the
plane in the middle of the scroll. In much of this piece the sheets are pressed so hard that no border between them can be seen, and there I cannot tell whether a line is right.*

- **Jumps.** Where the sheets are pressed or fan out, a turn can change its sheet, and the marks catch only a part of it. How many are left stands
  [below](#how-i-measured).
- **What is missing.** 30 % of the papyrus has no turn within 77 um, 27 % no second layer either. That was measured on 16 planes over the
  whole height, papyrus is every voxel above the Otsu level of the scan, without what holds the scroll. It is uneven: in the lower third of the scroll, where the sheets are broken and pressed, only 52 % of the papyrus has a turn, above it 82 %.
- **Marks.** `mark.tif` in every mesh folder: 1 found on papyrus (75 % of the area), 2 over a hole (5.6 %), 3 stretched more than
  1.5 times (2.7 %), 4 the number is in doubt (16 %): the winding model contradicts it, or the place lies beside a cut
  or where the surface slants across the layers.
- **The numbers of the turns** grow outwards by one and start at 45. The first one is only the innermost sheet I found, so they are names and not a count from the centre.
- **Ink.** The ink is what a model sees. It is not a reading, it also marks some fibres and cracks.

## The volume

The meshes lie in a volume that I rebuilt from the raw projections of the scan 20250329125042: 11,008 x 8,192 x 8,192 voxels (z, y, x) of 7.91 um. It is not online. The organisers will make an official one, and
then I move the sheets onto it. Until then [scrollrebuild](https://github.com/passhatk/scrollrebuild) by passhatk (version 0.2.0, commit d5e36225) makes a block in the same coordinates. It needs numpy, scipy and torch:

```
python -m scrollrebuild block PHerc0842 --at 6490 2837 3619 --size 64 512 512 --recipe published --out blk.npy
```

`--at` is the middle of the block and `--size` its edges, both as z, y, x. These are the numbers that stand in `z.tif`, `y.tif` and `x.tif` of every mesh. I ran this line: it read 9 GB of raw frames and took ten minutes on one
graphics card. The public tool gives the same block at the same place (correlation 0.96 with the volume I used, no shift). The two are not equal voxel by voxel.

## How I measured

**No outside test yet.** There are no hand traced fibres and no counted windings of this scroll. What I can say comes
from the scan itself and from the model that made the count. If you know a place in this scroll by hand, `locate.py` tells you what I made of it.

**Places by lot, gone through one by one, twice.** The seed was written down first, then 20 windows of 5 x 5 mm across the scroll were drawn by lot over all turns and heights. In each
window every line was followed enlarged, about 33 of them, and the list was closed before the marks of the set were opened. Then every line was pulled
straight and gone through again without the first list, and where the two lists differ I looked a third time. The last two rows are measured by a program in the
same windows: where does a line stay 16 um or more away from all papyrus for 0.3 mm or more?

| 20 windows, after the cut | |
|---|---|
| line followed | 240 cm |
| jumps onto a neighbouring sheet | 44 |
| folds cut short | 3 |
| both kinds without a mark | 9 |
| runs off the papyrus, measured | 128 |
| line in these runs | 6.0 cm |

So the list has a jump or a fold cut short about every 5 cm. At 34 more places the papyrus is pressed so hard that no border between the sheets can be seen, those are not counted.
One look does not find them all: the first had 37 of the 47 on its list, the second 20, and only 10 are on both lists. 8 of the 47 stood on the lists only as unclear, there the third look decided.
If each look misses by chance, that makes about 74, but with so few in common this number is rough.
On 26 December two programs that do not know the list searched the same lines, one by the scan and the winding model, one by the direction of the fibres. At 6 places both pointed at something that no look had marked. I mixed these 6 with 35 others and went through all of them twice more without names. At 2 of the 6 both looks saw a jump, at 1 more one of them did. Of 20 places drawn by lot none was a jump or a cut fold for either look. The two programs together had found only 4 of the 47 on the list, so most of what they do not find is missing on the list as well. That makes about 75 jumps and cut folds on the 240 cm, one every 3 cm or so. The margin is wide (50 to 150), because only 4 places were found both ways. `by_lot_search.csv` has the 6 places with both answers.
This test is weaker here than on my other scrolls. Of 9 places that both first looks had called a jump the new looks called only one a jump again: at most of them the straightened strip shows one compact mass without layers, or the turn ends right there.
`by_lot.csv` has every place on the list with its coordinates in the scan. Somebody else may count a few more or less.

**My own tests.** They are quick and they are mine, so read them with care.

| | | what it cannot see |
|---|---|---|
| papyrus that has a turn within 77 um | 70 % | whether it is the right turn |

**The ink by a second model.** On the 12 turns where the rows are clearest a second public ink model, Reader V5 by KLAVIS, read the same surfaces. Of the marks of the first model (the strongest 2 % of the area) 71 to 89 % lie within 0.2 mm
of marks of the second. When one of the maps is moved by 3 to 9 mm it is 7 % in the middle and 25 % at most. Both models look at the same papyrus and can light up at the same crack, so this says that the marks are in the scan and not only in one model.

**Pictures on their meshes.** I compared every picture with the scan read at the nodes of its mesh. The correlation is 0.73 in the
middle and 0.48 at the lowest, and none fits better anywhere else.

## What did not work

- **Staying off the sample holder.** The scan still holds the tube and the printed parts around the scroll, and the outer turns had run onto them. 49.3 cm2 of that went out, 41.6 because the holder is brighter
  and 7.7 because it has no fibres. The second part I found only when I looked at the outermost turns without ink.
- **Cutting every jump.** The cut wants a way of 12 voxels across the layers. Softer steps get past it, and so do sharp folds that a turn cuts off in a straight line. That is why so many jumps and cut folds are left.
- **The outermost turns.** From turn 135 on only pieces hold together, and along the lower edge the sheets are broken into small bits.
- **Judging it by the winding model.** The model that made the count finds few of its own mistakes. The circles above were found by going through
  the lines one by one, and the cuts ask the scan alone.

## What you can do with it

- **Look around.** The [page](https://andreashad04.github.io/voluta-pherc0842/) goes from the whole strip down to single fibres. Lay the second layers over it, switch the
  doubtful places on, click a spot to get its turn, its place in the scan and a link to that view, or type a scan coordinate
  and land on the sheet there. The [second page](https://andreashad04.github.io/voluta-pherc0842/unroll/) opens the closed scroll with a slider, turn by turn.
  Until 28 December 2026 that second page gave places with z and y counted from the other end. If you noted a place there, take z = 13,000 - z
  and y = 9,000 - y. The first page, the meshes and the tables were right.
- **Open a turn in VC3D**, or in any tool that takes a published segment. Every folder in `turns/` is a plain tifxyz on
  my own 7.91 um reconstruction of the scan 20250329125042 (coordinates of scrollrebuild), in full resolution coordinates. That volume is not online. The organisers will make an official one, and then I move the sheets onto it. `mark.tif` beside it says for every node what stands behind it.
- **Find out where your own segment lies.** `python locate.py turns my_segment` lists the turns it lies on, so you see if it changes
  sheet on the way. `python locate.py turns 6490 2837 3619` does the same for one point, and `--csv numbers.csv` writes a winding number for every
  node. Two pieces of one sheet fit together, two sheets on top of each other differ by one.
- **Tell me where it jumps.** Open an issue with the place, and I will mend it in the next version.

The meshes alone are in the [release](https://github.com/AndreasHad04/voluta-pherc0842/releases/latest) as two zips, the film in 4K beside them.

## Files

| path | content |
|---|---|
| `turns/PHerc0842_t045` to `t149` | one tifxyz a turn, a node every 16 voxels of the 7.91 um scan, and `mark.tif` |
| `second_layers/` | 190 smaller pieces (296 cm2) where a second layer carries the number of a turn. On the page they lie about 1.0 mm beside their place |
| `pictures/` | every turn and second layer as a picture, 32 um a pixel, papyrus with the ink over it. Row r, column c of the mesh is pixel (4c, 4r) |
| `ink/` | the ink map alone, same size |
| `turns.csv` | area, first and last plane, marks and second layers of every turn |
| `by_lot.csv` | the 47 jumps and cut folds in the 20 windows drawn by lot: place in the scan, which look found it, whether it is still in this version and whether the set marks it (the nearest grid point is marked, or one within 0.15 mm) |
| `by_lot_search.csv` | the 6 places of a later search in the same windows: window, turn, place in the scan, what each of the two looks saw |
| `locate.py`, `centre.csv` | which turns a point or a segment lies on, and the centre line it uses for the winding number |

All sheets lie upright (high z is the top of the scroll) and are seen from the inner side.

## Changes

- **26 December 2026, a third search.** Two programs searched the same 20 windows. I expect about 75 jumps and cut folds there, as before, and the margin is told now (50 to 150). `by_lot_search.csv` is new. The meshes are the same.

## Licence and credits

Scripts: MIT. Meshes and pictures: CC BY-NC 4.0, because they come from the scans of the Vesuvius Challenge.
X-ray projections: Vesuvius Challenge and EduceLab. Geometry of the scan: [scrollrebuild](https://github.com/passhatk/scrollrebuild) by passhatk. Winding surface model v3: Sean Johnson and the Vesuvius Challenge team. Ink model: Priyank Aranke (Studio). The page uses OpenSeadragon.
