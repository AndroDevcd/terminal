# terminal

Everything for the terminal, for [Sharp](https://github.com/AndroDevcd/Sharp). Two layers: **apps** that own the
screen - widgets, layouts, style sheets, keys and the mouse, in the manner of Python's
[Textual](https://github.com/Textualize/textual) - and under them the **renderers**: tables, progress bars, spinners,
trees, panels, rules, columns and styled text, Python's [rich](https://github.com/Textualize/rich) (MIT) ported line
for line, with rich's own tests. Widths are measured in terminal cells (an East Asian wide
character is two, a combining mark none, with rich's Unicode 17 table), text wraps and is justified the way rich does
it, and a table that is wider than the terminal gives its width out the way rich does. Everything renders to a string
first; printing is the last step. Written entirely in Sharp.

ANSI colour codes are written only when the output is a terminal, never when the environment variable `NO_COLOR` is
set, and never after `terminal.plain()`. The width is the terminal's own (asked from the system: `GetConsoleScreenBufferInfo`
on Windows, `ioctl TIOCGWINSZ` on Linux), or `COLUMNS` when that is set, or 80; `terminal.width(n)` fixes it.

## Install

```
hone install github.com/androdevcd/terminal
```

```
import ( terminal )
```

Needs Sharp 0.8.6 or newer.

## Apps

An app owns the terminal: it shows widgets, takes keys and the mouse, and draws again only what changed. This part
of the package follows Python's [Textual](https://github.com/Textualize/textual) in what it can do, and Sharp in how
it is written.

```
import ( terminal )

class counter base app {
    count := state(0);

    override def compose() {
        header("Counter");
        label { "count: " + count.value }.id("total");
        horizontal {
            button("-") { count.value -= 1; }.id("less");
            button("+") { count.value += 1; }.id("more").primary();
        }.height(3);
        footer();
        bind("q", "Quit") { quit(); };
    }
}

def main() {
    new counter().run();
}
```

`compose()` builds the screen with the widget words; a `state` holds a value the screen follows; `bind` ties a key
to an action and the footer lists it. Tab and Shift+Tab move the keyboard between widgets, the mouse clicks and
scrolls, Ctrl+P opens the command palette, Ctrl+Q (or Ctrl+C) leaves. `examples/` has this app, a to-do list
(`tasks.sharp`) and every widget on one screen (`gallery.sharp`):

```
sharpc examples/gallery.sharp -L src -o build/gallery
sharp build/gallery
```

### The widgets

Every widget is a word that makes it and puts it into the widget being composed; every setting chains.

| word | what it is |
|---|---|
| `label("words")`, `label { "n: " + n.value }` | text (with markup: `"[bold]Done[/] in [green]3 s[/]"`); the block form follows the states it reads |
| `show(thing)` | anything this package renders - a `table`, a `tree`, a `panel` - as a widget |
| `button("Save") { save(); }` | `.primary() .success() .warning() .error() .flat()` |
| `input("hint")` | one line: `.password() .whole_numbers() .numbers() .max_length(n) .check { } .suggest(...)`, `value()` |
| `masked_input("9999-99-99")` | a line with a fixed shape |
| `text_area("hint")` | many lines: selection, clipboard, undo, `.line_numbers() .read_only() .tab_indents() .language("sharp")` |
| `checkbox("words")`, `toggle()` | a tick box, an on / off switch |
| `radio_set { radio("A"); radio("B"); }` | one of several |
| `select("prompt").options("A", "B")` | one of several, in one line: opens a list over the screen |
| `option_list { option("Open"); separator(); }` | a list to pick from; `selection_list { }` ticks any number |
| `list_view { list_item { ... }; }` | a list whose entries are widgets |
| `data_table()` | headings that stay, rows that scroll, a cursor, sorting: `columns(...) add_row(...) sort(n) zebra() fixed_columns(n) cell_cursor()` |
| `tree_view("root") { node("a") { node("b"); }; }` | entries that open and close; `directory_tree("src")` reads a folder |
| `tabs { tab("One") { ... }; }` | pages with a row of titles; `switcher { }` shows one child; `collapsible("More") { }` folds |
| `loading_bar(total)`, `loading()` | a bar that fills, something that moves while the app waits |
| `log_view()` | lines that keep coming: `write(words)`, `write(renderable)`, `max_lines(n)` |
| `markdown(source)` | a markdown document |
| `sparkline(values)`, `digits("12:45")`, `divider()`, `link(words, address)`, `placeholder()` | the small ones |
| `header()`, `footer()` | the title line, the line of keys |
| `vertical { }`, `horizontal { }`, `grid(3) { }`, `scroll { }`, `center { }`, `container { }` | the containers |

On every widget: `id("name")`, `classes("a b")`, `width(...)`, `height(...)`, `grow()`, `margin(...)`, `padding(...)`,
`border("round", "primary")`, `title("words")`, `color(...)`, `background(...)`, `bold()`, `align(...)`,
`dock("top")`, `hide()`, `disable()`, `loading(true)`, `tooltip("words")`, `bind(keys, words) { }`,
`when_clicked { }`, `animate("offset-x", 40, 0, 0.3)`, and `style("any-property: value")`. `app.find("id")`, `app.one<input>("id")` and `app.query("button.primary")` find them.

A widget of your own is a class below `widget`: `compose()` when it is made of other widgets, `paint(c: canvas)`
when it draws itself, and the `on_` functions (`on_key`, `on_click`, `on_mount` ...) for what it does.

### How it looks

A style sheet says how the kinds of widget look; an app gives its own in `css()` (or `css_file("app.css")`, read
again while the app runs after `watch_css()`):

```
override def css() : string {
    return `
        #sidebar { dock: left; width: 30; border-right: solid surface-lighten-2; }
        button.primary:hover { background: primary-lighten-1; }
        dialog_box { border: round accent; }
    `;
}
```

Selectors name a kind (`button`), an id (`#save`), a class (`.primary`), a state (`:hover :focus :disabled
:first-child ...`), nested with a space or `>`; rules may be written inside rules (`&` is the outer selector).
A value marked `!important` wins over everything else. The properties are those of Textual's sheets: `width height min-width max-width margin padding border color
background text-style text-align content-align align layout grid-size grid-columns grid-gutter column-span dock
display visibility overflow offset layer opacity tint` and the rest (the list is at class `styling`). Sizes are
cells, `50%`, `1fr`, `auto`, `50vw`. Colours are names, `#rrggbb`, or a colour of the theme by its name: `primary`,
`surface-lighten-1`, `text-muted` (in a file also `$primary`). `app.theme("nord")` changes them all; `theme.names()`
lists the ten that come with the package, `theme.dark("mine").primary("#ff8800")` makes another.

### What an app can do

- **States**: `count := state(0)` is a value the screen follows; `total := derived { price.value * count.value }`
  is worked out from others; `volume.keep { v -> ... }` holds a state inside a rule.
- **Screens**: `push(new settings())` shows a screen over the current one, `dismiss(result)` leaves it and hands a
  result to the block given to `push`. A `dialog` leaves the screen under it visible; `alert("...")`,
  `confirm("...") { yes -> }` and `ask("...") { answer -> }` are ready made.
- **Notes**: `notify("Saved")`, `notify("No network", "error", 6)`.
- **Messages**: a widget tells the widgets around it what happened (`"button.pressed"`, `"input.changed"`);
  `on("button.pressed", "#save") { m -> ... }` and `override def on_message(m: message)` hear it.
- **Time**: `after(seconds) { }`, `every(seconds) { }`, `animate(seconds) { t -> ... }` run on the app's thread.
- **Background work** is the standard library's (`launch { }`, `task.run { }`); it changes what the screen shows
  inside `on_main { ... }`.
- **Commands**: `command("Export", "write the list to a file") { ... }` adds to the command palette;
  `commands_from { typed -> ... }` offers commands made from what is typed. `show_keys()` lists the keys that work.
- **The clipboard**: `copy(words)`, `clipboard()`. Dragging the mouse over the screen selects text and Ctrl+C
  copies it (`selected_text()`).

### Testing an app

A `pilot` runs an app without a terminal, presses keys and clicks like a person, and reads the screen back:

```
tests "counter" {
    test "plus adds one" {
        p := pilot.run(new counter());                  // 80 by 24; pilot.run(app, wide, tall)
        p.click("more").click("more").press("tab", "enter");
        expect(p.text_of("total")).should_be("count: 2");
        expect_true(p.shows("count: 2"));
        p.stop();
    }
}
```

`press(keys...)`, `type(words)`, `paste(words)`, `click(name)`, `hover(name)`, `wheel(name, notches)`,
`drag(...)`, `resize(wide, tall)`; `screen()`, `line(n)`, `text_of(name)`, `shows(words)`, `style_at(column, row)`,
`focused()`. `expect(p.snapshot("start")).should_be("")` keeps the screen in `tests/snapshots/start.txt` the first
time and says which lines differ afterwards (set `SHARP_UPDATE_SNAPSHOTS` to keep the new screen).
Time is the standard library's: with `clock := test_time()`, `clock.advance_seconds(1); p.pause();` runs the timers
that became due.

### What is not here (apps)

Of Textual: the inline (not full screen) mode, serving an app to a browser, syntax highlighting by a parser (code is
coloured line by line: keywords, texts, numbers, comments), soft wrapping in a `text_area`, several stacks of
screens (modes), and the kitty keyboard protocol beyond its plain keys. macOS is untested (the terminal is switched with
Linux's termios layout).

## Printing: tables, trees, progress

```
import ( std.io, terminal )

def main() {
    terminal.table {
        title("Packages");
        column("name"); column("version").centre(); column("size").right();
        row("yaml", "0.1.3", "12 kB"); row("markdown", "0.1.0", "80 kB");
    }.print();                                                   // or .render() : string, or .render(60)

    terminal.tree("src") {
        branch("index") { leaf("index_host.sharp"); leaf("index_store.sharp"); };
        leaf("cli.sharp");
    }.print();

    terminal.panel("Hello").title("greeting").print();
    terminal.rule("Section").print();
    println(terminal.text("error").red().bold() + " " + terminal.text("ok").green());

    names := new list<string>();
    names.add("yaml"); names.add("markdown"); names.add("terminal"); names.add("qrcode");
    terminal.columns(names).print();

    p := terminal.progress("Downloading", 3);                     // one bar, shown at once
    for(i : long = 0; i < 3; i++) { p.advance(1); }
    p.done();

    terminal.progress { task("fetch", 10); task("build", 3); }.run { it ->
        it.advance("fetch", 10);
        it.advance("build", 3);
    };

    s := terminal.spinner("Compiling").start();
    s.stop("done");
}
```

```
           Packages
┏━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━┓
┃ name     ┃ version ┃  size ┃
┡━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━┩
│ yaml     │  0.1.3  │ 12 kB │
│ markdown │  0.1.0  │ 80 kB │
└──────────┴─────────┴───────┘
src
├── index
│   ├── index_host.sharp
│   └── index_store.sharp
└── cli.sharp
╭────────────────────────────────── greeting ──────────────────────────────────╮
│ Hello                                                                        │
╰──────────────────────────────────────────────────────────────────────────────╯
─────────────────────────────────── Section ────────────────────────────────────
error ok
yaml markdown terminal qrcode
Downloading ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
fetch ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
build ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 0:00:00
done
```

(this is what the program wrote into a file: no colours, and the progress displays and the spinner in their finished
state; on a terminal they are redrawn in place.)

Every setting chains and returns the thing itself. The things and their words:

- **`style`** - `style.of().red().bold()`, `.color("grey23")`, `.on("blue")`, `.rgb(249, 38, 114)`, `.color256(237)`,
  `.dim() .italic() .underline() .strike() .reverse()`, or rich's words: `style.parse("bold red on black")`.
  A style is a value: every setting gives a new one. `s.render("text")` is the text with its codes.
- **`terminal.text("...")`** - styled text: `.red().bold()`, `.stylize(style, from, to)`, `.append("more", style)`,
  `+`, `.wrap(width)`, `.truncate(width, "ellipsis", pad)`, `.align("center", width)`, `.pad(n)`, `.expand_tabs()`,
  `.plain()`, `.cell_len()`. Printed, it carries its codes while colours are on.
- **`terminal.table { }`** - inside the block: `title()`, `caption()`, `column(header)`, `row(cells...)`, `row_of(renderables)`,
  `section()`. On the table: `.box(box.rounded())`, `.no_box()`, `.width(n)`, `.min_width(n)`, `.expand()`,
  `.show_lines()`, `.show_footer()`, `.no_header()`, `.no_edge()`, `.padding(top, right, bottom, left)`, `.leading(n)`,
  `.style()`, `.row_styles("dim", "none")`, `.border_style()`, `.title_style()`, `.caption_style()`. On a column:
  `.left() .centre() .right() .full()`, `.top() .middle() .bottom()`, `.ellipsis() .crop() .fold()`, `.width(n)`,
  `.min_width(n)`, `.max_width(n)`, `.ratio(n)`, `.no_wrap()`, `.footer(text)`, `.style()`. `table.grid()` is a table
  without lines. The box styles: `box.rounded() square() heavy() heavy_head() heavy_edge() double_line() double_edge()
  simple() simple_head() simple_heavy() minimal() minimal_heavy_head() minimal_double_head() ascii() ascii2()
  ascii_double_head() square_double_head() horizontals() markdown()`.
- **`terminal.panel(content)`** - `.title() .subtitle()`, `.title_aligned("left")`, `.box()`, `.fit()`, `.width(n)`,
  `.height(n)`, `.padding()`, `.style()`, `.border_style()`.
- **`terminal.rule(title)`** - `.characters("=")`, `.left() .centre() .right()`, `.style()`.
- **`terminal.tree(label) { }`** - inside: `branch(label) { }`, `leaf(label)`; by hand `t.add(label)` returns the child.
  `.style()`, `.guide_style("bold red")` (bold guides are heavy lines), `.hide_root()`.
- **`terminal.columns(items)`** or `terminal.columns { item("...") }` - `.width(n)`, `.expand()`, `.equal()`,
  `.column_first()`, `.right_to_left()`, `.aligned("center")`, `.padding()`.
- **`terminal.progress(description, total)`** - one bar, shown at once; `.advance(n)`, `.done()`.
  **`terminal.progress { task(name, total); open_task(name) }`** - several; `.run { it -> ... }`, or `.start()` ...
  `.advance("fetch", 1)`, `.update("fetch", done)`, `.set_total()`, `.describe()`, `.show()`, `.reset()`, `.log("line")`
  (printed above the display), `.stop()`. `.columns { description(); bar(); percentage(); remaining(); elapsed(); file_size();
  total_file_size(); download(); transfer_speed(); m_of_n(); spinning(); words("{task.description} {task.completed}") }`
  picks the columns (the default is description, bar, percentage, time remaining, as in rich); `.refresh_rate(n)`,
  `.auto_refresh(false)` with `.on_advance()` or `.refresh()`, `.transient()`, `.expand()`, `.disable(true)`.
  A class that implements `progress_column` is a column of your own.
- **`terminal.spinner(label)`** - `.kind("dots2")` (73 animations, `spinners.names()`), `.style()`, `.speed(2)`,
  `.start()`, `.stop("message")`.
- **`terminal`** - `width()`, `width(n)`, `height()`, `is_interactive()`, `colors(true)`, `plain()`, `render(thing)`,
  `render(thing, width)`, `print(thing)`.

Behind the words are rich's classes, in Sharp: `cells` (widths), `color`, `style`, `segment` / `segments`,
`render_options`, `measurement`, the interface `renderable` and the `renderer`, `padding`, `align`, `constrain`,
`styled`, `group`. Anything that implements `renderable` can be a cell of a table or the content of a panel.

The block words `column`, `row`, `title`, `item`, `task`, `branch`, `leaf` are plain functions of the module
`terminal`; a program that also imports `std.guikit` (which has `column` and `row` too) names the one it means with
`terminal#column(...)`.

## Tests

```
sharpc -P <this folder> -tests -run
```

The tests of the renderers are in the groups `terminal.cells`, `terminal.style`, `terminal.text`, `terminal.segment`, `terminal.box`,
`terminal.table`, `terminal.panel`, `terminal.rule`, `terminal.tree`, `terminal.columns`, `terminal.progress` and
`terminal.spinner`. They are rich's own tests - `test_cells`, `test_style` (and the colours of `test_color`), `test_text`
(the rendering parts), `test_segment`, `test_box`, `test_table`, `test_rule_in_table`, `test_panel`, `test_rule`,
`test_tree`, `test_columns`, `test_columns_align`, `test_progress` - as named rows; the expected texts are copied from
rich's test files by a script into `tests/expected.sharp`, nothing there is written by hand. The rows about markup,
highlighting, links, meta data, HTML export, the `console.log` time stamp, files wrapped in a progress and Windows
legacy consoles are not ported (see below).

## What is not here

Of rich, only the renderers are ported. Left out, on purpose:

- **Markup** (`"[bold]text[/bold]"`), **highlighting** of numbers and strings, and **emoji names** (`:+1:`): a style is a
  value here (`style.of().bold()`, `style.parse("bold red")`), text is styled with `stylize()`, `append(text, style)` and the
  colour words.
- **Live layouts** (rich's `Live` and `Layout`: an app does this now, see Apps), **logging** (`console.log`, `RichHandler`), **traceback rendering**, **pretty printing** of objects, **syntax**
  and **markdown** rendering, **export** to HTML and SVG, **links** in styles (OSC 8 is written, nothing reads it back).
- **Colour downgrading**: a true colour is written as a true colour; terminals that cannot show it are not detected
  (rich's `color_system` detection).
- **Windows legacy console** substitutions are there (`render_options.legacy_windows`) but nothing switches them on.
- **Progress over files** (`rich.progress.open`, `wrap_file`, `track()` over a list): advance the task yourself.
- The terminal size on **macOS and BSD** is not asked from the system (only Linux and Windows are; the others use
  `COLUMNS` or 80).
- The **width table** is rich's for Unicode 17; rich can pick an older table by the terminal's Unicode version, this
  package cannot.

## License

Apache 2.0, see LICENSE. The port carries the notice of its source in NOTICE: rich, copyright (c) 2020 Will McGugan,
MIT license; and the spinner animations of cli-spinners, copyright (c) Sindre Sorhus, MIT license.
