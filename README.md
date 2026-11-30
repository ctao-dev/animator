# Animator

A browser app for drawings written as code. The page has an editor on the left and a canvas on the right. `draw` returns a list of strokes, and the canvas reveals those strokes over time. The same strokes can be cut, revolved into a solid, colored, and played with music. A video or a picture can be traced into the same kind of drawing.

## Run

The program can be accessed through [https://ctao-dev.github.io/animator/](https://ctao-dev.github.io/animator/).

From this directory:

```
gleam dev
```

Open the address it prints. This copy is usually [http://localhost:8000](http://localhost:8000).

```
gleam test
```

runs the tests.

## A drawing

Every drawing is a Gleam program whose main function is

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  [Path(Line(Point(0, 0), Point(100, 100)), 0, 10, 2)]
}
```

The canvas is a square 1000 units across, centred on the origin, so coordinates run from about -500 to 500. `x` grows to the right and `y` grows upward.

`Path` is one stroke:

```gleam
Path(shape, start, end, thickness)
```

`start` and `end` are times in tenths of a second. The stroke is drawn from nothing at `start` to the finished shape at `end`. If `end` is not after `start`, the stroke appears all at once. `thickness` is in the same units as the canvas.

A shape is a straight line or a quadratic curve. The curve's middle point is a handle, not a point the stroke passes through: the stroke leaves `start` toward `control` and arrives at `end`.

```gleam
Line(Point(0, 0), Point(200, 0))
Curve(Point(0, 0), Point(100, 80), Point(200, 0))
```

The language has whole numbers only. `Point` and `Path` store those numbers as coordinates and times.

## The language

The editor accepts a small part of Gleam.

- `let` names a value. `case` chooses a branch. Functions can call themselves and each other.
- Lists are written `[1, 2, 3]`. `[first, ..rest]` adds one element to the front of a list.
- `.x` and `.y` read a point. `.start` and `.end` read a line. A field can be read off the value of another field.
- Arithmetic is `+`, `-`, `*`, `/`, and `%` on whole numbers. Division truncates toward zero. Dividing by zero yields 0.
- Comparisons are `<`, `>`, `<=`, `>=`, `==`, and `!=`. `&&` and `||` skip the right side when the left side already decides the result.
- `abs` takes one number. `random(low, high)` picks a whole number in that range.
- `list.map`, `list.filter`, `list.append`, `list.length`, and `list.flatten` work as they do in Gleam.

`shape_slider` is the number from the **shape** control, from 0 to 100. A drawing can use it to change a count, a length, or a depth. Moving the slider keeps the current time, so a finished drawing stays finished while its shape changes.

An error names the line it is on. A drawing that runs too long stops instead of hanging.

The first drawings in an empty browser are `fan`, `square_spiral`, `string_art`, and `tree`. Each one is built by a small recursive function.

## The page

The code column can be hidden. The **settings** button opens the controls. They start open.

**drawing** chooses a saved drawing, or starts a new one. The choice and the source are kept in this browser.

**speed** is a multiple of normal speed, from -2 to 2. It starts at 1. 0 pauses. A negative speed plays backward.

**color** paints every stroke. **rainbow** replaces that color with a moving spectrum: the strokes are spread around the hue wheel, and the colors advance at 48 degrees per second. Turning rainbow off restores the color that was picked.

**dim** runs from 1D to 8D.

- At 1D a horizontal line cuts the drawing. **cut** moves that line. The strokes stay faint, and the bright marks are where the drawing meets the line.
- At 2D the canvas is the timed drawing. The rotation controls stay hidden.
- From 3D up, each point of a stroke is revolved around the vertical axis. The radius is that point's horizontal distance from the axis. A circle centred on the axis becomes a sphere. Any other profile becomes the matching surface. Drag the canvas, or use the arrow keys, to change yaw and pitch. **auto** keeps the yaw turning. **turn**, shown only while auto is on, sets the rate in radians per second. A negative rate spins the other way.
- Above 3D the solid is sliced by fixing the extra coordinates. **slice** runs from 0 to 1. At 0 the picture matches the 3D view. As the slider increases, the visible radius shrinks, and once the cut has left the solid the shape disappears. A higher dimension uses that radius on more axes, so it vanishes at a smaller slice. While auto is on, the same spin rocks the slice back and forth.

## Music

**music** offers Off, Shuffle, Lanterns, Drift, Clockwork, and Harbor. The four pieces are synthesized in the browser. A chosen piece loops. Shuffle plays them in a random order. Off is silence.

**sound** sets the volume from 0 to 100 and starts at 55.

Paste a YouTube or audio link and press play, or choose an audio file. While that upload or link is playing, the menu shows **Your track**.

## Video

**video** uploads a file and redraws it as outlines. **fps** is 15, 30, or 60 and starts at 30. **seconds** chooses how much of the file to sample and starts at 120. **entire video** ignores that number and samples the whole file. Each frame keeps up to 2000 outlines. A bend is stored as a curve, and a straight run stays a line. Color, rainbow, dimension, spin, and slice still apply.

The result is saved as its own drawing and plays as a clip: one frame of outlines at a time. At the end of the sampled length the outlines and the audio start again from the beginning. Speed 0 pauses the clip and its audio. Raising the speed starts both, and **Video** is already in the music menu if the clip was opened while paused. A negative speed plays the outlines backward and pauses the audio. Rewinding past the start continues from the end. While the video plays forward, the drawing clock follows the video, so the outlines stay with the picture.

**background** starts on. It lays a dimmed copy of the video behind the outlines. Turning it off hides that picture and leaves the outlines and the sound.

If the file has a soundtrack, **Video** is added to the music menu for that drawing only and is selected when the clip starts. Another song, Your track, or Off mutes the file but keeps the dimmed picture. Choosing Video again brings the soundtrack back. Opening a different drawing stops the previous soundtrack.

The video file is saved in this browser with the drawing, so opening it again restores the outlines, the picture, and the Video choice. A drawing saved before the file itself was kept has the outlines only, until the video is traced once more.

Editing the generated code leaves the video and its audio playing, and starts both the drawing and the video again from the beginning. The edited drawing is drawn on top of the picture, even when the two no longer match. A reload keeps that picture, that audio, and the edited drawing.

A YouTube link cannot be traced, because the page cannot read its frames. It can only be used as music.

## Pictures

**picture** uploads an image and traces it once, the same way a video frame is traced. The outlines stay on screen instead of playing as frames. The dimmed picture sits behind them when background is on, and the picture is saved with the drawing, so opening it again restores both. A picture has no soundtrack, so Video is not added.
