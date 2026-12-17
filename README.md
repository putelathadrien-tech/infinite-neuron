# Infinite Neuron

A neuron that starts growing when you open the page and doesn't stop until you close it.

It spins slowly, sprouts dendrites and spines, sends out axons that turn into new neurons, and drifts through colours from the middle outwards. The bigger it gets, the further the view pulls back.

## Controls

| Action | What it does |
| --- | --- |
| Drag | Turn it by hand |
| Scroll | Zoom in or out |
| Double-click | Full screen |

Add `#t=300` to the address to start five minutes in.

## How it works

Everything is in `index.html`, with no libraries and no build step. It needs a browser with WebGL 2.

New neurons are sized relative to the whole network, so old ones shrink to specks as the view pulls back. Their memory is then reused, which keeps the page running at the same speed however long it is open.

The speed settings (`SPIN_SECONDS`, `COLOUR_SECONDS` and so on) are near the top of the script.
