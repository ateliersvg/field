<h1 align="center">
  <img src=".github/atelier-field.svg" alt="Atelier Field">
</h1>

<p align="center">Generate procedural SVG backgrounds in PHP.</p>

<p align="center">
  <img alt="PHP Version" src="https://img.shields.io/badge/PHP-8.3%2B-cf4d9b?labelColor=14141c">
  <img alt="Version" src="https://img.shields.io/packagist/v/atelier/field?label=Version&labelColor=14141c&color=cf4d9b">
  <img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/ateliersvg/field/CI.yml?branch=main&label=Tests&labelColor=14141c&color=cf4d9b">
  <img alt="PHPUnit" src="https://img.shields.io/badge/PHPUnit-12%20%7C%2013-cf4d9b?labelColor=14141c">
  <img alt="PHPStan" src="https://img.shields.io/badge/PHPStan-max-cf4d9b?labelColor=14141c">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-cf4d9b?labelColor=14141c">
</p>

```php
use Atelier\Field\Field;

$field = Field::mountains(360, 240, seed: 1)
    ->withColor('#cf4d9b');

echo $field->toSvg();
```

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/mountains.svg" width="220" alt="Four overlapping mountain ranges with an open sky"><br>
      <a href="docs/fields/mountains.md">Mountains</a>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/halftone.svg" width="220" alt="Dots shrink with distance from the focal point"><br>
      <a href="docs/fields/halftone.md">Halftone</a>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/low-poly.svg" width="220" alt="A mesh of triangles with different shades of pink"><br>
      <a href="docs/fields/low-poly.md">Low poly</a>
    </td>
  </tr>
</table>

**[Themes](#themes) · [Colors](#colors) · [Fields](#fields) ·
[Examples](#examples) · [Documentation](#documentation)**

## Installation

```bash
composer require atelier/field
```

Requires PHP 8.3 or later with the bundled `ext-random` extension. Composer installs `atelier/svg`.

## Styling

### Themes

Keep the seed fixed to reproduce the same ridges. Change the palette to redraw
the mountains at night or at sunset.

<table>
  <tr>
    <td align="center" width="50%">
      <img src=".github/mountains-blueprint.svg" width="330" alt="Blue ridges against a navy sky"><br>
      <code>Theme::blueprint()</code>
    </td>
    <td align="center" width="50%">
      <img src=".github/mountains-sunset.svg" width="330" alt="Peach, coral, plum and purple ridges against a pale sky"><br>
      <code>$sunset</code>
    </td>
  </tr>
</table>

```php
use Atelier\Field\Theme;

$night = $field->withTheme(Theme::blueprint());

$sunset = Theme::neutral()
    ->with(
        backgroundColor: '#fff1db',
        palette: ['#ffb088', '#e67364', '#944667', '#43254e'],
    );

echo $field
    ->withTheme($sunset)
    ->toSvg();
```

The palette paints the ranges from back to front. Without a palette, the ranges
share one foreground color and vary in opacity. The other presets are
`Theme::default()`, `Theme::dark()` and `Theme::mono()`.

### Colors

Use `toCss()` to generate a CSS background in PHP. Each style change returns a new field.

```php
echo $field
    ->withColor('#0067a0')
    ->withBackground('#f6f5f1')
    ->withOpacity(0.6)
    ->toCss();
```

Inline SVG inherits `currentColor` from the page. A CSS background loads as a
separate document, so set a color before calling `toCss()` or `toDataUri()`.

## Fields

Each field draws one scene at the requested size. For a repeating tile, use
[Atelier Pattern](https://ateliersvg.com/pattern/).

<table>
  <tr>
    <td align="center" width="33%">
      <a href="docs/fields/waves.md"><img src="docs/images/waves.svg" width="180" alt="Layered sine bands closed to the bottom of the frame"><br>Waves</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/dunes.md"><img src="docs/images/dunes.svg" width="180" alt="Ridges of sand, smooth on the rise and long in the hollow"><br>Dunes</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/strata.md"><img src="docs/images/strata.svg" width="180" alt="Sedimentary beds of unequal thickness"><br>Strata</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="docs/fields/mountains.md"><img src="docs/images/mountains.svg" width="180" alt="Ranges of straight segments, crests alternating with saddles"><br>Mountains</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/skyline.md"><img src="docs/images/skyline.svg" width="180" alt="A city in silhouette, blocks of unequal width and height"><br>Skyline</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/cloud.md"><img src="docs/images/cloud.svg" width="180" alt="A flat underside and a row of puffs above it"><br>Cloud</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="docs/fields/blob.md"><img src="docs/images/blob.svg" width="180" alt="One closed curve with no straight edge"><br>Blob</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/contours.md"><img src="docs/images/contours.svg" width="180" alt="Isolines read off a height field"><br>Contours</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/archipelago.md"><img src="docs/images/archipelago.svg" width="180" alt="Islands drawn as filled level sets"><br>Archipelago</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="docs/fields/low-poly.md"><img src="docs/images/low-poly.svg" width="180" alt="A frame cut into triangles, each one flat and shaded"><br>Low poly</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/voronoi.md"><img src="docs/images/voronoi.svg" width="180" alt="The cells of a Voronoi partition"><br>Voronoi</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/foam.md"><img src="docs/images/foam.svg" width="180" alt="Packed circles of different sizes"><br>Foam</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="docs/fields/flow-field.md"><img src="docs/images/flow-field.svg" width="180" alt="Lines traced through a field of directions"><br>Flow field</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/terrain.md"><img src="docs/images/terrain.svg" width="180" alt="A lattice laid in perspective over a relief"><br>Terrain</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/halftone.md"><img src="docs/images/halftone.svg" width="180" alt="A lattice of dots whose radius falls away from one point"><br>Halftone</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <a href="docs/fields/moire.md"><img src="docs/images/moire.svg" width="180" alt="Two rulings crossing at a small angle"><br>Moire</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/wave-interference.md"><img src="docs/images/wave-interference.svg" width="180" alt="Concentric rings spreading from several sources"><br>Wave interference</a>
    </td>
    <td align="center" width="33%">
      <a href="docs/fields/rays.md"><img src="docs/images/rays.svg" width="180" alt="Wedges spreading from a point"><br>Rays</a>
    </td>
  </tr>
</table>

## Examples

Run the gallery from a checkout with the dependencies installed.

```bash
composer gallery
```

Open `examples/output/index.html` to compare the drawings.

## Documentation

- [Create a standalone SVG](docs/getting-started.md#cover-an-area)
- [Add a field to an SVG document](docs/getting-started.md#put-it-in-a-document-you-already-hold)
- [Use a field as a CSS background](docs/getting-started.md#take-it-as-a-css-background)
- [Browse fields and their options](docs/fields/index.md)

[Full documentation](https://ateliersvg.com/field/)

## Contributing

[Report a bug or suggest a feature](https://github.com/ateliersvg/field/issues/new)
or [open a pull request](https://github.com/ateliersvg/field/pulls).

Run the checks before submitting a change.

```bash
composer qa
```

Please add tests for your changes and update the documentation where needed.

## License

Atelier Field is released under the [MIT License](LICENSE).
