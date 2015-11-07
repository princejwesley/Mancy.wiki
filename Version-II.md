### Features & Enhancements

#### Features
<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Download npm modules on demand

Mancy will try to install unavailable(in module path) npm modules to default user data directory.

- Windows : `C:\Users\%USERNAME%\AppData\Local\mancy\User Data\node_modules`
- Mac OS X: `~/Library/Application Support/mancy/node_modules`
- Linux: `~/.config/mancy/Default/node_modules`


<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Babel support

- babel compilation is turned off by default.
- To turn on/off, use `babel transform` property from preference window(Use `Preference…` from menu or `gear` icon in status bar)

![babel](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/babel.png)

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;await with auto async wrapper

- `async` auto wrapping is enabled by default
-  Auto wrapping is applicable for the below forms
   - ```await expression```
   - ```let value = await expression```
-  Wrapping process transforms the input to below form 
```js
(async function(){ let result = (await expression); return result; }())
let value = (async function(){ let result = (await expression); return result; }())
```

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Data visualization support
   -  Integer representation (bin/oct/dec/hex + signed/unsigned)
![integer-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/integer-viz.png)
   -  Regular expression live editor
![regex-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/regex-viz.png)
   -  Buffer explorer
![buffer-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/buffer-viz.png)
   -  HTML view
![html-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/html-viz.png)
   -  CSS color view
![color-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/color-viz.png)
   -  base64 detection
![base64-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/base64-viz.png)
   -  Basic chart(c3) representation of data
![chart-bar-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-bar.png)
![chart-flip-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-flip.png)
![chart-rotate-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-rotate.png)
![chart-line-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-line.png)
![chart-line-spline-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-spline.png)
![chart-pie-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-pie.png)
![chart-area-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-area.png)
![chart-area-spline-viz](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/chart-area-spline.png)

   -  Image detection / display
   -  Download buffers support

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Support to break long lasting commands

- Set timeout in preference window for long lasting command like this:
```js
while(true) {}
```
![timeout-in-progress](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/timeout-in-progress.png)
![timeout](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/timeout.png)

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Preference window

Use `Preference…` from menu or `gear` icon in status bar to access preference window.

- **Theme** - Toggle theme preference(default `dark`).
- **REPL Mode** - Change node REPL mode(default `magic`).
- **Babel Transform** - Toggle babel transcompilation(default `false`).
- **Auto async wrapper** - Toggle on/off the auto async wrapping feature for bare await(default `true`).
- **Execution timeout(ms)** - timeout in milliseconds for long lasting commands(default: `1 minute`). `0` means no timeout set.
- **Disable automatic auto complete** - Disable automatic auto complete(default `false`). Use <kbd>Ctrl</kbd> + <kbd>space</kbd> or <kbd>tab</kbd> (v2.0.1)
- **Auto complete popup delay(ms)** - trigger delay for auto command completion in milliseconds(default `250ms`).
- **Toggle run mode (⇧ + ↲) / ↲** - toggle support for run command mode(default `false`).
- **Auto suggest selection on ↲** - if turned off, auto suggest selection will be ignored on enter.

![preference-light](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/preference-light.png)
![preference-dark](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/preference-dark.png)

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Promise output tracking

Promise output keeps track of promise state like `pending`, `rejected` or `resolved` and updates the resolved `output` or rejected `reason`.

![promise-pending](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/promise-pending.png)
![promise-resolved](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/promise-resolved.png)

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Source file open support for node modules(`.source name`)

- `.source name` try to resolve the module or file name(just like require) and shares the link to open the file in default application.
- native modules will be marked and displayed as 'native' module.
- source resolving feature is available in exceptions(stack trace) too.

![source track](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/source-track.png)

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;No special meaning for `_`

In node repl's context, `_(underscore)` is a special variable that contains the result of the last expression.<br>
In this version, there is no special meaning for `_` and therefore, the below code runs as expected.

![_](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/underscore.png)

<a href="/princejwesley/Mancy/blob/master/icons/mancy.png" target="_blank"><img src="/princejwesley/Mancy/raw/master/icons/mancy.png" width="20" style="max-width:100%;"></a>
&nbsp;Syntax highlight as we type

Syntax highlight is supported for active prompt area

![live-highlight](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/live-highlight.png)

#### Enhancements

- Better output display (constructor name, function arguments, prototype etc...).
![live-highlight](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/object-output.png)

- Console duplicate messages handled with counter.
![console-dups](https://raw.githubusercontent.com/princejwesley/Mancy/master/images/console-dups.png)

- few minor enhancements and bug fixes…