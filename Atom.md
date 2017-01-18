In this class, we are going to move out of the [p5 Web Editor](http://alpha.editor.p5js.org/). I will continue to share simple examples via the web editor, but you should set yourself up with a desktop editor in preparation for more complex projects.

1. Get the Atom editor. | [Download](https://atom.io/)
2. Install the following packages (add-ons that give you additional functionality). | [Instructions](http://flight-manual.atom.io/using-atom/sections/atom-packages/)
   * atom-live-server (runs an http server)
   * atom-beautify (auto-formats your code)
3. To open projects in atom, launch the app and go to *File>>Open...*
4. To run your project, go to *Packages>>Live Server* and pick a port.

***

We're going to customize the keyboard shortcut for auto-formatting your code so that it is the same as Processing.

1. Go to *Atom>>Keymap...*
2. At the bottom of the keymap.cson file that pops open, change the keymap for 'atom-beautify:beautify-editor' to *cmd-t*.

