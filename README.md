<p align="center"><a href="https://asciiverse.sh"><img src="https://asciiverse.sh/img/logo.png" alt="Asciiverse: where text comes alive" width="396"></a></p>

> Part of [Asciiverse](https://asciiverse.sh), a free collection of over 400 terminal games and programs, old and new, installed and launched by one small client, [av](https://asciiverse.sh/get-av.html). To play this one: `av install wizards-castle`

# Wizard's Castle, ncurses version

This is a full-screen terminal front end on the [Wizard's Castle
backend](https://github.com/beejjorgensen/Wizards-Castle-Rust). (The backend
also comes with a non-curses classic version of the game.)

It started out on ncurses and now draws with
[Ratatui](https://ratatui.rs/) and crossterm, so it runs on Linux, macOS,
and Windows, in any terminal of 80x24 or more, and follows the terminal
when it is resized. But it's still full of curses goodness:

![Screenshot](img/wizcas-screen1.png)

* [More Wizard's Castle general info](https://github.com/beejjorgensen/Wizards-Castle-Info)

## TODO

* Bold on all key prompts? Or on none?
