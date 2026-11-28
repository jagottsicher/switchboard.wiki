When an agent asks for permission or offers choices, you can answer from the overview or the
command line without attaching. This works for the dialogs of Claude Code, which switchboard
recognizes on the screen.

## In the overview

The key line shows `1-N answer` when the selected session waits in a dialog whose choices could be
read.

1. Press the digit of the choice. switchboard reads the dialog again and asks, for example:
   `Answer 41207.billing-api with y, t adds text (other key cancels): 3 "No"`
2. `y` sends the choice. `t` asks for a text that goes with it. Any other key sends nothing.
3. Right before sending, the screen is read once more. If it no longer shows the same dialog,
   nothing is sent and you are told so.

The digit is sent without Enter, as you would press it yourself.

### Adding a text

- **After "No" in a permission dialog**, the text tells the agent what to do instead.
  switchboard sends the choice, waits until the agent shows its empty input line, and then types
  the text as the next prompt. If text you left unsent stands in the input line, switchboard
  does not type its text, so that the two do not go out as one prompt; it says that the choice was
  sent and the text was not. The grey suggestion of an empty input line (`Try "…"`) does not
  count.
- **"Type something."** in a question opens a text field. switchboard types the text only when
  the screen shows the same question with the selection on that choice, and presses Enter only
  when the field shows the text exactly as typed. For this choice, `y` asks for the text too.

Text is never typed while a dialog could take it as a choice. If the agent does not get ready in
time, or the field shows something else, switchboard stops and says so; attach to check.

## On the command line

```sh
switchboard answer api                                   # show the question and the choices
switchboard answer api No                                # pick the choice labelled "No"
switchboard answer api No --text "Run the tests first"   # and say what to do instead
switchboard answer api "Type something." --text "green tea"
```

`answer` picks the choice with exactly that label, regardless of case. **Numbers are not
accepted**: the agent acts on a digit at once, and the numbers differ between dialogs ("No" is 3
when creating a file but 4 for a shell command). A label that is not offered sends nothing. The
choice goes to the dialog that is open at that moment, which may be newer than the one you
listed; the output names its question.

## What cannot be answered from switchboard

- The **trust dialog** has no numbers and preselects "No, exit", so a bare Enter would quit the
  agent. Attach to answer it.
- Dialogs whose choices a very narrow window wraps so that they cannot be read.
- Choices beyond 9.
- Dialogs of other agents than Claude Code; attach or use `send`.

## Why it is careful

A digit typed into the agent picks a choice at once, without a confirmation of its own, and the
same digit means different things in different dialogs. switchboard therefore always goes by the
label, compares a fingerprint of the whole visible screen before sending, and never answers by a
fixed number. Approving a request from the overview still approves what the agent asked for, so
read the request first.
