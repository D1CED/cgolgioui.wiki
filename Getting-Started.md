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
    for range <-w.Events() { // you receive all events over this channel
    }
}
```

And running it with `go run main.go`.