TermCL is a library meant for TUIs (terminal user interfaces). TermCL targets modern terminals and modern machines the same way Odin targets modern hardware. I've made sure to test the library on a bunch of terminals such as Windows Terminal, Kitty, Alacritty, GNOME Terminal, Konsole (KDE) and the Linux TTY. In principle any terminal that supports ANSI escape codes should work.

## Getting started
We recommend using the tagged releases instead of following the main branch, this is because the main branch might break from time to time.
You can vendor the library in your own projects in however way you please.

We follow the latest Odin tagged releases. If you try to use Odin and it doesn't work, see if your version is up to date.

## Hello World
To get started you need to choose your backend and initialize the terminal screen. For this tutorial I'm going to be using the terminal backend, which uses terminal escape codes to draw in the terminal.

```odin
import "termcl"
import "termcl/term" // this is the terminal backend

term.set_backend() // you need to set the backend so that the library works properly
s := init_screen() // saves terminal state
defer destroy_screen(&s) // restores terminal state
```

Once you've initialized everything, you need to choose what mode you want to use. These are "standard" modes in terminals.
- Raw mode: disables terminal preprocessing of inputs allows you to fully handle user input
- Cooked or Cbreak mode: partially disables preprocessing but still allows signals to be handled by the terminal, this lets users use `ctrl + c` and other standard shorts to kill, cancel and stop processes.

You can do this in TermCL with the `set_term_mode` function.

Now you're ready to draw whatever you want to the screen. You can use the `write` functions for that:
- `write`: an overloaded function with `write_rune` and `write_string`
- `writef`: this allows you to use formatted strings
You might have noticed that the function signature for these receive a `win: $T/Window` as their first argument. 
The `Screen` is a special `Window` so you can pass it around to these functions. We'll talk about `Window`s later on. 

When you write to the screen, whatever you write will be written in the position that your cursor is, you can change the cursor position with `move_cursor`.

After you're done writing everything you wanted, you can make it be displayed on screen by calling `blit`.

Putting all this together we can write a simple hello world:
```odin
package main

import t "TermCL"

main :: proc() {
	s := t.init_screen()
	defer t.destroy_screen(&s)
	t.set_term_mode(&s, .Cbreak)

	// we clear whatever is on screen before writing
	t.clear(&s, .Everything)
	t.move_cursor(&s, 10, 10)
	t.write(&s, "Hello World")
	t.blit(&s)

	// we're blocking so that the program doesn't exit and we lose 
	// whatever we wrote to the screen
	t.read_blocking(&s)
}
```

## Changing styles
You can easily change the color and text styles with the `set_color_style` and `set_text_style`.

### Colors
The `set_color_style` receives a `Any_Color` argument, this argument is a union that allows you to use any color format. 
- `Color_8`: Is the 8 color palette supported by terminals
- `Color_RGB`: Is any RGB color

### Text styles
A text style is bold, italic, underline, etc. This is a `bit_set`, so you can create one with a combination of all of these.
For example you can do this: 
```odin
set_text_style(&s, {.Bold, .Italic, .Underline})
```
For more information on bitsets you can check the [here](https://odin-lang.org/docs/overview/#bit-sets).

## Windows
A window is a self-contained region in the terminal. This prevents you from drawing outside of the window area. 
Windows are a nice way of creating widgets and maintaining a bunch of separate areas without overriding each other. 

A window can be created with `init_window`, when creating it you specify where in the screen it's going to be located and it's length and height. Then you can pass it around to the termcl functions just like you do with `Screen`. They don't share a drawing buffer with screen, so make sure that you blit them as well. Once you're done with the window you should clean it up with `destroy_window`.

Example of drawing a red rectangle by using a window:
```odin
package main

import t "TermCL"

main :: proc() {
	s := t.init_screen()
	defer t.destroy_screen(&s)
	t.set_term_mode(&s, .Cbreak)

	w := t.init_window(10, 10, 4, 15)
	defer t.destroy_window(&w)

	t.clear(&s, .Everything)
	t.blit(&s)

	t.set_color_style(&w, .Red, .Red)
	t.clear(&w, .Everything)
	t.blit(&w)

	t.read_blocking(&s)
}
```

# Advanced
## Working with cursor coordinates
If for some reason you need to work with cursor coodinates like modifying the window offsets or checking if windows overlap, you'll have to convert between window and global coordinates. Windows only store coordinates for their own buffer and not for the terminal itself. 

- You can convert a window coordinate to a global with the `global_coord_from_window`.
- To convert from global to a window you can use `window_coord_from_global`. 

### Checking if windows overlap
Because `window_coord_from_global` returns a `in_window` value, you can try to convert any global coordinate to a window. The second return value will only be true if a coordinate is inside of the window. Which means they overlap.

## Using cell buffers
A cell buffer is the internal representation of the terminal used by every termcl window. They contain cells which store every information about them, there's a few `cellbuf_*` functions that work with it, you should avoid directly accessing it, use these functions.

The library uses it in a way that's intuitive for terminals, but nothing stops you from just drawing directly to it.

Also since a cell buffer contains everything that will be displayed by the window and escape sequences are only generated on the `blit` function, you can actually just sidestep the terminal completely and generate your own backend, you could render this cell buffer in whatever way you want, you can add support for another escape code standard, or create a GUI with it, the sky is the limit.


