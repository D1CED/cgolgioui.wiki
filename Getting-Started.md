# Setup

1. Create a new module `go mod init $name`.
2. Create a new file `main.go`.
3. Verify that Gio works on your system by adding this to your file:

    package main

    import (
        "gioui.org/app"
    )

    func main() {
        go eventLoop(app.NewWindow())
        app.Main()
    }

    func eventLoop(w *app.Window) {
        for e := range <-w.Events() {
        }
    }

And running it with `go run main.go`.