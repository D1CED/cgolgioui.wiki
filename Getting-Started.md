# Setup

1. We create a new module with `go mod init $name`.
2. We create a new file `main.go`.
3. Verify that Gio works by adding this to your file:

```
package main

import "gioui.org/app"

func main() {
    go eventLoop(app.NewWindow()) // run our code in a new goroutine
    app.Main()                    // and let the main one to gio
}

func eventLoop(w *app.Window) {
    for range w.Events() { // you receive all events over this channel
    }
}
```

Run it with `go run main.go`. You should see an empty (white) window popping up somewhere.

## Creating a Button

The next thing we do is adding a button to our empty window.

## Setting up the Button State

The button needs some state (for clicks) and since gio is an immediate mode gui library
it is the users job to provide it.

You find state for buttons in the widget package.
Since the button will not be the only state in our game lets create a struct.

```
type State struct {
    startBtn widget.Button
}
```

We setup this state in our eventLoop function.
To draw this we need to listen to the system.FrameEvent and draw it with the Layout method.
But wtf is this layout.Context?

Just as a quick status update we now have:


```
package main

import (
    "gioui.org/app"
    "gioui.org/widget"    // abstract widget state
    "gioui.org/io/system" // system events
)

type State struct {
    startBtn widget.Button
}

func main() { ... } // no change

func eventLoop(w *app.Window) {
    var state State // setup our state

    for e := range w.Events() {
        if evt, ok := e.(system.FrameEvent); ok {
            state.startBtn.Layout(???) // layout the button
            evt.Frame(???)             // draw the frame
        }
    }
}
```

## op.Ops and layout.Context a quick excourse

The innocent little Ops struct is what keeps track of all the operations to draw the frame the way specified.
It saves all the operations we do to it in the process of layouting our frame.

In that framework of mind if you want to draw a red rectangle you would do

- set color red
- draw rectangle x1 y1 x2 y2

and in gio

```
paint.ColorOp{color.RGBA{0xFF, 0, 0, 0xFF}}.Add(ops)
paint.PaintOp{Rect: f32.Rectangle{f32.Point{x1, y1}, f32.Point{x2, y2}}}.Add(ops)
```

A layout.Context contains an Ops and stores additional state to keep track of constrains and scales.

## Setup the Layout

We create a layout.Context before our event loop and need to reset it on every iteration.

```
// add "gioui.org/layout" to your imports

func eventLoop(w *app.Window) {
    var state State
    var gtx = layout.NewContext(w.Queue()) // create

    for e := range w.Events() {
        if evt, ok := e.(system.FrameEvent); ok {
            gtx.Reset(evt.Config, evt.Size) // reset and init on every iteration
            state.startBtn.Layout(gtx)      // layout the button
            evt.Frame(gtx.Ops)              // draw the frame
        }
    }
}
```
And our frame remains empty... :(

## Setup Theme and Fonts

Above we created an abstract button which does not have any styles associated with it.
So is there there a themed button available? Yes of course. Take a look at the widget/material package.

```
func eventLoop(w *app.Window) {
    var state State
    gtx := layout.NewContext(w.Queue())
    th := material.NewTheme()

    for e := range w.Events() {
        if evt, ok := e.(system.FrameEvent); ok {
            gtx.Reset(evt.Config, evt.Size)
            th.Button("Start").Layout(gtx, &state.startBtn)
            evt.Frame(gtx.Ops)
        }
    }
}
```

Ah finally. Your frame should appear blue and clicks should create a wave effect. But why does it not show our button label? Well we have not registered a font yet. Just import "gioui.org/font/gofont" and register it with `gofont.Register()` right at the start of our eventLoop function.

You can find the code up until now under the setup tag in this repo.

# Main Part

Lets add some more parts to our state.

```
const FieldDimensions = 25

type board [FieldDimensions][FieldDimensions]bool

type State struct {
	board     board
	running   bool
	startBtn  widget.Button
	randomBtn widget.Button
	clearBtn  widget.Button
}
```

Maybe we need to store more state but lets keep it first to the obvious parts.

## Button Input Handling

Lets create a new function for inputhandling called `processInputs`. We need access to our state and ofc the Ops struct here in the form of layout.Context.

```
func processInputs(gtx *layout.Context, state *State) {
    if state.startBtn.Clicked(gtx) {
        state.running = !state.running
    }

    if state.randomBtn.Clicked(gtx) && !state.Running {
        for x := 0; x < FieldDimensions; x++ {
            for y := 0; y < FieldDimensions; y++ {
                tint := false
                if rand.Float32() < 0.2 {
                    tint = true
                }
                state.Board[x][y] = tint
            }
        }
    }

    if state.clearBtn.Clicked(gtx) && !state.Running {
        state.Board = board{}
    }
}
```

## Layouting

We split our layouting in two parts. First we draw the grid and then we draw the control buttons.
The Flex layout will place widgets on a line either vertical or horizontal with fixed width using Ridgit
or flexible based on a percentage using Flexed.

```
layout.NW.Layout(gtx, func() {
    layout.Flex{Axis: layout.Vertical}.Layout(gtx,
        layout.Rigid(func() {
            drawPlayground(gtx, state)
        }),
        layout.Rigid(func() {
            drawControls(gtx, th, state)
        }),
    )
})
```

Drawing the controls is rather easy. We simply use the flex layout and alter the buttons based on if the game is running or not.

```
func drawControls(gtx *layout.Context, th *material.Theme, state *State) {
    layout.Flex{Axis: layout.Horizontal}.Layout(gtx,
        layout.Flexed(1./3, func() {
            txt := "Stopped"
            if state.running {
                txt = "Running"
            }
            th.Button(txt).Layout(gtx, &state.startBtn)
        }),
        layout.Flexed(1./3, func() {
            b := th.Button("Random")
            if state.running {
                b.Background = color.RGBA{0x88, 0x88, 0x88, 0xFF}
            }
            b.Layout(gtx, &state.randomBtn)
        }),
        layout.Flexed(1./3, func() {
            b := th.Button("Clear")
            if state.running {
                b.Background = color.RGBA{0x88, 0x88, 0x88, 0xFF}
            }
            b.Layout(gtx, &state.clearBtn)
        }),
    )
}
```

Drawing the playground is actually straight forward.
To keep track of when we need to update the game we add the time of the last update to our state.

```
func drawPlayground(gtx *layout.Context, state *State) {

    // check if need to do a game cycle
    if state.running && gtx.Now().After(state.lastUpdate.Add(200*time.Millisecond)) {
        gameLoop(state)
        state.lastUpdate = gtx.Now()
    }
    // force an update on time
    op.InvalidateOp{state.lastUpdate.Add(200 * time.Millisecond)}.Add(gtx.Ops)

    // draw gray background
    paint.ColorOp{color.RGBA{0xF0, 0xF0, 0xF0, 0xFF}}.Add(gtx.Ops)
    paint.PaintOp{
        Rect: f32.Rectangle{
            Max: f32.Point{FieldDimensions * TileSize, FieldDimensions * TileSize},
        },
    }.Add(gtx.Ops)

    // draw tiles
    paint.ColorOp{color.RGBA{0, 0, 0, 0xFF}}.Add(gtx.Ops)
    for y := 0; y < FieldDimensions; y++ {
        for x := 0; x < FieldDimensions; x++ {
            if state.board[x][y] {
                paint.PaintOp{
                    Rect: f32.Rectangle{
                        Min: f32.Point{float32(x * TileSize), float32(y * TileSize)},
                        Max: f32.Point{float32((x + 1) * TileSize), float32((y + 1) * TileSize)},
                    },
                }.Add(gtx.Ops)
            }
        }
    }

    // set size
    gtx.Dimensions = layout.Dimensions{
        image.Point{FieldDimensions * TileSize, FieldDimensions * TileSize}, 0,
    }
}
```

## Playground Input Handling

A key handler is just something unique.

```
    var boardHandler event.Key = new(int) // a unique key
```
To process inputs use the key.
```
for _, bEvt := range gtx.Events(boardHandler) {
    evt := bEvt.(pointer.Event)

    if !(evt.Buttons == pointer.ButtonLeft && evt.Type == pointer.Press) {
        continue
    }

    x := int(evt.Position.X) / TileSize
    y := int(evt.Position.Y) / TileSize
    state.board[x][y] = !state.board[x][y]
}
```
Registering an input handler is simple.
```
    pointer.Rect(image.Rectangle{
        Max: image.Point{FieldDimensions * TileSize, FieldDimensions * TileSize},
    }).Add(gtx.Ops)
    pointer.InputOp{Key: boardHandler}.Add(gtx.Ops)
```

## Set field on release

To do this we need to store the pressed on tile and compare it to the tile where the click was released.

```
for _, bEvt := range gtx.Events(boardHandler) {
    evt := bEvt.(pointer.Event)

    if !((evt.Buttons == pointer.ButtonLeft && evt.Type == pointer.Press) ||
        evt.Type == pointer.Release) {

        if evt.Type == pointer.Press {
             state.pressedOn = image.Point{-1, -1}
        }
	break
    }

    x := int(evt.Position.X) / TileSize
    y := int(evt.Position.Y) / TileSize
    if evt.Type == pointer.Press {
        state.pressedOn = image.Point{x, y}
    } else if evt.Type == pointer.Release && (image.Point{x, y}) == state.pressedOn {
        state.board[x][y] = !state.board[x][y]
    }
}
```