# Generative architecture

Three p5.js studies in procedurally generated architecture. Every click makes a new
building or skyline, and you can save any result as a PNG.

## The studies

### 1. Blueprint studies: `generative_architecture_p5/`
A skyline drawn as a technical blueprint sheet: wireframe buildings, dimension lines,
survey marks and a title block.

![Blueprint study](generative_architecture_p5/blueprint-0544.png)

### 2. Procedural facades: `generative_architecture_2_p5/`
A quiet skyline of building elevations made by repeatedly dividing each facade into floors
and bays, drawn as minimal line-and-fill architectural drawings in stone and other palettes.

![Facades study](generative_architecture_2_p5/facades_790976.png)

### 3. Megastructure at dusk: `generative_architecture_3_p5/`
A sprawling isometric megastructure stacked from modular blocks, in the tradition of
Habitat 67 and Kowloon Walled City. Columns vary in height, levels are offset from each
other, and lit windows glow against a dusk sky.

![Megastructure study](generative_architecture_3_p5/megastructure_261726.png)

More saved outputs are in each folder.

## Running them

Each study is a standalone page that loads p5.js from a CDN. Open a folder's `index.html`
in a browser, or serve the repo locally:

```bash
npx serve .          # or: python3 -m http.server
```

## Controls

| Input | Blueprint | Facades | Megastructure |
|---|---|---|---|
| Click | New sheet | New skyline | New structure |
| Space | | New skyline | New structure |
| **R** | New sheet | | |
| **S** | Save PNG | Save PNG | Save PNG |
