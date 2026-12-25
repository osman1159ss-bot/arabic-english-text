# arabic-english-text

Fix Arabic, Persian or Hebrew mixed with English and code. **[Use it in your browser](https://osman1159ss-bot.github.io/rtl/)**

<p dir="rtl">يرتب النص العربي المخلوط بالإنجليزي والكود في قتهب والمحادثات والتيرمنال. <a href="https://osman1159ss-bot.github.io/rtl/">جرّبها في المتصفح</a>.</p>

A sentence like `لغة C++ أسرع من C#` shows its symbols on the wrong side, and one that opens with an English name reads in the wrong order. This adds the invisible direction marks that apps need, without breaking Markdown links, code or formulas. For terminals with no right-to-left support, it joins and reorders the letters itself.

One JavaScript file with no dependencies. It works in Node and in browsers.

## In code

```js
const Bidi = require('./bidi.js');

Bidi.isolate('React أفضل من C++');      // for GitHub, chats and editors
Bidi.terminal('مرحبا React');           // for terminals with no right-to-left support
Bidi.strip(text);                       // removes the marks again
```

In a page, load `bidi.js` with a script tag and use `window.Bidi`.

## On the command line

```sh
cat comment.md | node bidi.js isolate
cat notes.md | node bidi.js terminal --width 80
```

## Limits

- The fix uses invisible Unicode marks. They are for prose: don't paste them into source files. Fenced code blocks are left alone for that reason.
- Someone copying a command out of your fixed sentence may pick up an invisible mark, and the command can fail. Put commands meant for copying in their own code block.
- Terminal output is for display only, because its letters are stored in reverse. Don't save it or send it.

## Background

Public reports of this problem:

- https://github.com/xtermjs/xterm.js/issues/701
- https://github.com/ghostty-org/ghostty/discussions/9774

## Tests

```sh
npm test
```

## License

[MIT](LICENSE)
