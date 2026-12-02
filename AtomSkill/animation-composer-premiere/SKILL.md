---
name: animation-composer-premiere
description: In Premiere Pro, list Animation Composer content (motion graphics templates, sequences, animated fonts, sounds, footage) and add it to the Timeline via its ExtendScript API
attachments:
  1: 'Read the Animation Composer for Premiere API docs shipped with the installed extension'
---

# Animation Composer for Premiere

Animation Composer for Premiere (by Mister Horse) is a Premiere Pro extension with a large library of motion graphics
templates (titles, lower thirds, transitions, overlays), ready-made sequences, animated fonts, sounds and footage. It
exposes the `MisterHorseAnimationComposer` object to ExtendScript, which you can use to list that content and add it to
the sequence open in the Timeline.

## Before your first MisterHorseAnimationComposer call

1. Run attachment 1. It returns the full API reference that ships with the installed extension (the file at
   `MisterHorseAnimationComposer.docsPath`), or a line starting with `ERROR:`.
2. Read the whole reference and follow it exactly. It's the source of truth for method names, params, results and
   errors, and it matches the installed version. Don't rely on memory or older copies, and don't use what you know
   about Animation Composer for After Effects: its API has the same object name but different methods.
3. If attachment 1 says Animation Composer isn't installed, ask the user to install it
   (https://misterhorse.com/animation-composer), version 2.3.0 or newer, and stop.

## Rules that are easy to get wrong

- **Calls are synchronous.** `MisterHorseAnimationComposer.call(method, paramsJson)` returns `{ error, result }` right
  away. Check `error` before you use `result`.
- **ExtendScript is ES3, and there may be no `JSON` object.** Write params as a JSON string literal, and use
  `toSource()` to return results.
- **Editor methods add clips to the sequence open in the Timeline, at the playhead.** Open the target sequence and set
  the playhead first, in the same script that makes the call.
- **Use what editor methods return.** They return the clips they added (`TrackItem.nodeId`, track and times), so don't
  rely on the selection to find them.
- **Find items by filtering.** The content lists can be long. Filter them by `name` and `path`, or pass a folder
  `path` (or `onlyFavorites` for the user's favorites), instead of printing everything, and use `id` values exactly as
  returned.
- **Ask before you retry a `RetryableError`.** It means the operation needs permission for a side effect, such as a
  replacement overwriting clips after it. Ask the user, unless they already told you what to allow. Then retry with the
  matching flag from the reference.
