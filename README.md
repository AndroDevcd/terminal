# terminal

Tables, progress bars, spinners, trees, panels, rules, columns and styled text for the terminal, for
[Sharp](https://github.com/AndroDevcd/Sharp): the renderers of Python's [rich](https://github.com/Textualize/rich)
(MIT) ported line for line, with rich's own tests. Widths are measured in terminal cells (an East Asian wide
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

Needs Sharp 0.7.6 or newer.

## Use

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
    for(i : _int64 = 0; i < 3; i++) { p.advance(1); }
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

136 tests in the groups `terminal.cells`, `terminal.style`, `terminal.text`, `terminal.segment`, `terminal.box`,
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
- **Live layouts** (rich's `Live` beyond what the progress display and the spinner need, `Layout`, the alternate screen),
  **logging** (`console.log`, `RichHandler`), **traceback rendering**, **pretty printing** of objects, **syntax**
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
