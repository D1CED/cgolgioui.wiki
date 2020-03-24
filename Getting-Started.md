# Setup

1. Create a new module `go mod init $name`.
2. Create a new file `main.go`.
3. Verify that Gio works on your system by adding this to your file:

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

And running it with `go run main.go`. You should see an empty (white) window popping up somewhere.

# Creating a Button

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
    "gioui.org/widget"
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

## op.Ops

This innocent little struct is what keeps track of all the operations to draw the frame the way we specified.