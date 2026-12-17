# Starter template

One blank tool page and the notes I work from. Use it to build your own tool without writing code: give the file to Claude, describe what you want, and test what comes back.

[index.html](index.html) is a complete, working page. As it stands it works out profit and margin from a price and a cost, so you can see every part doing its job before you change anything.

## Make your own in four steps

1. **Open `index.html` in a browser.** Try it. Type numbers, load the sample, clear it, reload the page.
2. **Give the file to Claude with a brief.** Something like:

   ```text
   Here is my tool template. Turn it into a {what the tool is}.
   The person enters: {the inputs, one per line}.
   It should show: {the results you want}.
   The math is: {how each result is worked out, in plain words}.
   Keep every rule in the comments of the file.
   ```

3. **Check it yourself.** Use the list below. Do not take "it works" on trust.
4. **Publish it.** In Claude, save it as an artifact and share the link. Or put the file on any web host, since it is one self-contained page.

## The seven places to edit

The file marks each one with a numbered comment.

| # | What | Where |
|---|---|---|
| 1 | Name and search description | `<title>` and the description tag |
| 2 | Colors | `--accent` and `--soft` at the top of the styles |
| 3 | The promise | The sentence under the heading |
| 4 | Inputs | One field per thing the person enters |
| 5 | The math | The `calculate` function |
| 6 | The display | The `render` function, if you want more than tiles |
| 7 | Your name | The footer |

## Rules every tool here follows

- **Nothing is filled in on load.** Fields start empty with a placeholder that shows the format. Sample data loads only when someone asks for it.
- **No real businesses, places or people in examples.** Sample data is made up and generic.
- **It answers as you type.** No submit button between the person and the result.
- **It says what is missing.** An empty or impossible input gets a plain sentence, never a blank panel or "NaN".
- **It works on a phone.** One column under 880 pixels, buttons at least 44 pixels tall, inputs at 16 pixels so phones do not zoom.
- **It is one file.** Styles and script live in the page. No outside libraries needed.
- **Saving is a convenience.** Entries are kept in the browser so a reload does not lose them, and the page still works where storage is unavailable.
- **Light and dark.** Colors come from variables, so both follow from one palette.

## Check before you publish

- [ ] Open it fresh: every field is empty.
- [ ] Load sample data: results appear and the numbers are right when you work them by hand.
- [ ] Type nonsense, zero and a negative number: you get a sentence, not an error.
- [ ] Reload: your entries are still there. Clear: they are gone.
- [ ] Narrow the window to phone width: nothing scrolls sideways.
- [ ] Tab through with the keyboard: you can reach and see every control.
- [ ] Switch your device to dark mode: everything is still readable.
