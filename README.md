# VOLUTA PHerc. 842: a first pass, 105 turns with ink, 30% of the papyrus still missing

[![105 turns side by side](figures/strip.jpg)](https://andreashad04.github.io/voluta-pherc0842/)

**[Here's the strip](https://andreashad04.github.io/voluta-pherc0842/)**, down to the single fibre and without installing anything. [This page](https://andreashad04.github.io/voluta-pherc0842/unroll/) rolls the closed scroll open under a slider.

https://github.com/user-attachments/assets/56ef8d29-4b12-445e-a922-6b0c8eb3b31d

Nobody can download a volume of PHerc. 842 yet. I rebuilt one at 7.9 µm from the raw projections, with [scrollrebuild](https://github.com/passhatk/scrollrebuild) by passhatk, and unrolled the scroll in it. You get 105 turns, 7.4 m in a row, 4,907 cm² by grid points and 4,682 by full squares. It's not finished, and some turns change to the wrong sheet on the way.

## What's special here

**There's no outside test.** Nobody has traced lines or counted turns in this scroll, so I can't say how many of my numbers are right.

**The meshes will move.** They lie in my own volume. The organisers will make an official one, and then I put the sheets onto that.

**The holder was in the way.** The scan shows the tube and the printed parts that hold the scroll, and my outer turns had climbed onto them. 49.3 cm² went out again for that.

## Where it's bad

- The lower third is broken and pressed, only 52% of its papyrus has a turn.
- Turns 135 and up are scraps.
- In 20 random windows 47 faults came out on 240 cm, 44 jumps and 3 folds cut short. Each line was checked two times, the second time without the list of the first. With the ones both missed I think it's 75 (50 to 150).
- Turns 101, 102 and 118 have large dark patches from the ink model that don't look like writing.
- [known_places.csv](known_places.csv) has one place so far: turn 56 is empty on 42% of its round, so a sheet may be missing there, or there's one number too many.

Take the ink as a hint from a model and not as text. A papyrologist still has to look at it.

## More

- [NOTES.md](NOTES.md) is the long version of this page. [METHOD.md](https://github.com/AndreasHad04/voluta/blob/main/METHOD.md) tells how I make these.

Scripts are MIT, everything else is CC BY-NC 4.0 like the scans it comes from. Thanks to the Vesuvius Challenge for the projections, to Sean Johnson for the winding model v3 and to Priyank Aranke for the Studio ink model.
