# Animation Composer for Premiere — Public ExtendScript API

This API lets scripts and AI agents running ExtendScript inside **Adobe Premiere Pro** list Animation Composer content
(motion graphics templates, sequences, animated fonts, sounds and footage) and add it to the sequence open in the
Timeline.

Animation Composer for After Effects has an object with the same name, `MisterHorseAnimationComposer`, but different
methods and asynchronous calls. It is documented in
[animation-composer-for-after-effects-api](https://github.com/MisterHorse/animation-composer-for-after-effects-api).

| Method | Purpose |
| --- | --- |
| [`Content.getMogrts`](#contentgetmogrts) | List motion graphics templates (titles, lower thirds, transitions, overlays …). |
| [`Content.getSequences`](#contentgetsequences) | List ready-made sequences. |
| [`Content.getAnimatedFonts`](#contentgetanimatedfonts) | List animated fonts. |
| [`Content.getSounds`](#contentgetsounds) | List sounds. |
| [`Content.getFootage`](#contentgetfootage) | List footage: videos, images and image sequences. |
| [`Editor.addMogrt`](#editoraddmogrt) | Add a motion graphics template to the Timeline, or replace the selected one. |
| [`Editor.addSequence`](#editoraddsequence) | Add a sequence to the Timeline. |
| [`Editor.addAnimatedFont`](#editoraddanimatedfont) | Add text in an animated font to the Timeline. |
| [`Editor.addSound`](#editoraddsound) | Add a sound to the Timeline, or replace the selected audio clips. |
| [`Editor.addFootage`](#editoraddfootage) | Add footage to the Timeline. |
| [`App.openTestPanel`](#appopentestpanel) | Open the Public API Test Panel, for trying calls by hand. |

## Requirements

- Animation Composer for Premiere 2.3.0 or newer is installed. The public API is available since version 2.3.0.
- The user is logged in to Animation Composer. If not, every method returns the error `User is not logged in.`

Check that the API is available before you use it:

```js
typeof MisterHorseAnimationComposer !== "undefined"   // true when Animation Composer is installed
MisterHorseAnimationComposer.apiVersion                // currently 1
MisterHorseAnimationComposer.docsPath                  // full path to this document, shipped with the installed extension
```

`MisterHorseAnimationComposer` appears shortly after Premiere Pro starts, or when the Animation Composer panel opens.
The panel doesn't need to stay open.

## How calls work

There is a single entry point:

```js
var response = MisterHorseAnimationComposer.call(method, paramsJson);
```

| Argument | Type | Description |
| --- | --- | --- |
| `method` | string | Method name, e.g. `"Content.getMogrts"`. |
| `paramsJson` | string | Method params as a **JSON string**, e.g. `'{"id": "…"}'`. Use `"{}"` or leave it out for none. |
| `callback` | function | Optional, see below. |

**Calls are synchronous.** `call` runs the method right away and returns an object:

```js
{ error: null, result: … }               // success
{ error: { type, message }, result: null }   // failure
```

So a single script can call a method and use its result:

```js
(function () {
    if (typeof MisterHorseAnimationComposer === "undefined") return "ERROR: Animation Composer is not installed";
    var response = MisterHorseAnimationComposer.call("Content.getMogrts", '{"path": ["Titles"]}');
    if (response.error) return "ERROR: " + response.error.message;
    return response.result.toSource();
})();
```

`call` throws only for invalid arguments (`MisterHorseAnimationComposer.call: …`). All other errors are returned as
`error`.

For scripts written for the [After Effects API](https://github.com/MisterHorse/animation-composer-for-after-effects-api),
`call` also accepts a third argument, `callback(error, result)`. It runs before `call` returns, with the same values.

### ExtendScript notes

- ExtendScript is ES3. **There may be no `JSON` object**: don't rely on `JSON.stringify` / `JSON.parse` in scripts you
  generate. Write `paramsJson` as a string literal. To return results as text, use `value.toSource()`.
- Results are already plain objects and arrays, so no parsing is needed.

## Results of editor methods

Every `Editor.*` method adds clips to the sequence open in the Timeline, and returns an object describing the clips it
added:

```js
{
    sequenceId: "…",   // Sequence.sequenceID of that sequence
    clips: [
        {
            id: "…",            // TrackItem.nodeId
            name: "Title 01",   // clip name at the time the call finished
            mediaType: "video", // "video" or "audio"
            trackIndex: 2,      // 0-based: sequence.videoTracks[trackIndex] or sequence.audioTracks[trackIndex]
            start: 12.5,        // seconds
            end: 17.5           // seconds
        }
        // ...
    ]
}
```

`clips` lists video clips first, then audio clips, each from the lowest track and the earliest clip. A method may add
more than one clip, e.g. a template and its sound, or a template split into parts. Use the clips to work with what was
added, instead of relying on the selection:

```js
function findClip(sequence, clipRef) {
    var tracks = clipRef.mediaType === "audio" ? sequence.audioTracks : sequence.videoTracks;
    var clips = tracks[clipRef.trackIndex].clips;
    for (var i = 0; i < clips.numItems; i++)
        if (clips[i].nodeId === clipRef.id) return clips[i];
    return null;
}
```

Each editor call is one step in Premiere's undo history, like the same action in the Animation Composer panel.

## Methods

### Listing content

All `Content.get*` methods work the same way: each lists the items of one type available to the user in Animation
Composer, searching the whole library or one folder of it, including its subfolders.

**Params:**

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `path` | array of strings | `[]` (whole library) | Folder to list from: folder names from the top level down, in the same form as the `path` field of the results, e.g. `["Titles", "Simple"]`. Names must match exactly. |
| `onlyFavorites` | boolean | `false` | List only items the user marked as favorite in Animation Composer. |

**Result:** array of items:

```js
[
    {
        id: "…",
        type: "mogrt",
        name: "Title 01 - Bold",
        path: ["Titles", "Simple"]
    }
    // ...
]
```

| Field | Description |
| --- | --- |
| `id` | Item ID. Pass it as the `id` param of the matching `Editor` method. It stays the same across Premiere Pro sessions. |
| `type` | Item type: `"mogrt"`, `"sequence"`, `"animatedFont"`, `"sound"` or `"footage"`. |
| `name` | Display name, as shown in Animation Composer. For an item variant, the variant name is appended after `" - "` (e.g. `"Title 01 - Bold"`). Names aren't unique across packs. |
| `path` | Folder that contains the item in the Animation Composer library: folder names from the top level down, without the item's own name. Variants of one item share the same `path`. Use it to tell apart items with the same name, or to search by category. |

The lists can contain hundreds of items. To find what the user asked for, filter by `name` and `path` instead of
showing everything, pass `path` to list only one folder, or pass `onlyFavorites` when the user asks for their
favorites. Items the user's plan doesn't unlock aren't listed.

**Example params:**

```js
'{}'                                   // whole library
'{"path": ["Titles", "Simple"]}'       // only the "Titles > Simple" folder and its subfolders
'{"onlyFavorites": true}'              // only the user's favorite items, from the whole library
```

**Errors:** `Path not found in tree: …` when `path` doesn't match a folder in the library.

### `Content.getMogrts`

Lists motion graphics templates (`type` `"mogrt"`): Animation Composer's titles, lower thirds, transitions, overlays and
other templates, and the templates in the user's own library. Add them with `Editor.addMogrt`.

### `Content.getSequences`

Lists ready-made sequences (`type` `"sequence"`). Add them with `Editor.addSequence`.

### `Content.getAnimatedFonts`

Lists animated fonts (`type` `"animatedFont"`). Add them with `Editor.addAnimatedFont`.

### `Content.getSounds`

Lists sounds (`type` `"sound"`). Add them with `Editor.addSound`.

### `Content.getFootage`

Lists footage (`type` `"footage"`): videos, images and image sequences. Add them with `Editor.addFootage`.

### `Editor.addMogrt`

Adds a motion graphics template to the **sequence open in the Timeline**, at the playhead, on a video track that's free
for the template's duration. With `replaceSelected`, it replaces the selected clip instead. It works exactly like adding
the template from the Animation Composer panel.

**Params:**

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | string | — (required) | Template `id` from `Content.getMogrts`. |
| `sound` | bool | `true` | Include the template's sound effects. |
| `replaceSelected` | bool | `false` | Replace the selected clip instead of adding a new one. |
| `keepTexts` | bool | `false` | With `replaceSelected`: copy the texts from the replaced template. |
| `keepTextProperties` | bool | `false` | With `replaceSelected`: copy text properties from the replaced template. |
| `keepTransform` | bool | `false` | With `replaceSelected`: copy the transform from the replaced clip. |
| `keepOtherProperties` | bool | `false` | With `replaceSelected`: copy the remaining editable properties from the replaced template. |
| `unsafeReplace` | bool | `false` | With `replaceSelected`: replace even when the new template is longer and would overwrite clips after it. See [Errors that need a decision](#errors-that-need-a-decision-retry-with-a-permission-param). |

**Result:** the [added clips](#results-of-editor-methods).

**Example params:**

```js
'{"id": "…"}'                                              // add at the playhead
'{"id": "…", "sound": false}'                              // without sound effects
'{"id": "…", "replaceSelected": true, "keepTexts": true}'  // swap the selected template, keep its texts
```

### `Editor.addSequence`

Adds a ready-made sequence to the **sequence open in the Timeline**, at the playhead, like adding it from the Animation
Composer panel.

**Params:**

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | string | — (required) | Sequence `id` from `Content.getSequences`. |
| `sound` | bool | `true` | Include the sequence's audio. |

**Result:** the [added clips](#results-of-editor-methods).

### `Editor.addAnimatedFont`

Adds text written in an animated font to the **sequence open in the Timeline**, at the playhead.

**Params:**

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | string | — (required) | Animated font `id` from `Content.getAnimatedFonts`. |
| `text` | string | — (required) | Text to write. Only characters the font contains. |

**Result:** the [added clips](#results-of-editor-methods).

**Example params:**

```js
'{"id": "…", "text": "Hello World"}'
```

### `Editor.addSound`

Adds a sound to the **sequence open in the Timeline**, at the playhead, on an audio track that's free for the sound's
duration. With `replaceSelected`, it replaces the selected audio clips instead, starting where the first of them
starts.

**Params:**

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | string | — (required) | Sound `id` from `Content.getSounds`. |
| `replaceSelected` | bool | `false` | Replace the selected audio clips instead of adding a new one. Fails when no audio clip is selected. |
| `reverse` | bool | `false` | Play the sound in reverse. |
| `pitchShift` | integer | `0` | Pitch shift, in semitones. Must be between `-79` and `79`. It changes the sound's speed, and so its duration. |

**Result:** the [added clips](#results-of-editor-methods).

**Example params:**

```js
'{"id": "…"}'                                        // add at the playhead
'{"id": "…", "reverse": true, "pitchShift": -5}'     // reversed, pitched down
'{"id": "…", "replaceSelected": true}'               // swap the selected sound
```

### `Editor.addFootage`

Adds a video, image or image sequence to the **sequence open in the Timeline**, at the playhead.

**Params:**

| Param | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | string | — (required) | Footage `id` from `Content.getFootage`. |

**Result:** the [added clips](#results-of-editor-methods).

### `App.openTestPanel`

Opens the Public API Test Panel: a Premiere Pro window where you pick a method, edit its params, call it and see the
results. It's meant for people writing scripts against this API, to try calls by hand. It isn't listed in
**Window → Extensions**. Besides this method, you can open it from the Animation Composer panel: click the menu button
(≡) in the panel's tab, then choose **Public API Test Panel**.

The panel calls `MisterHorseAnimationComposer.call` from its own ExtendScript, exactly like a script does.

**Params:** none.

**Result:** `{}`.

## Errors

`error` is an object:

| Field | Description |
| --- | --- |
| `type` | Error category, e.g. `"Error"`, `"RetryableError"`, `"ApiError"`, `"UnhandledException"`. |
| `message` | Human-readable description. Messages from Animation Composer are written for end users. |
| `eventId` | Present only for some unexpected internal errors (crash-report ID). |

### Errors that need a decision: retry with a permission param

Some operations are blocked until the caller explicitly allows a side effect. These errors have the type
`RetryableError`. **Ask the user, or follow the user's instructions, then call again with the matching param set to
`true`.**

| Message starts with | Retry with |
| --- | --- |
| "The new clip is longer than the clip you are replacing…" (`Editor.addMogrt` with `replaceSelected`) | `"unsafeReplace": true` |

### Common errors

| Message | Meaning / what to do |
| --- | --- |
| `User is not logged in.` | Ask the user to log in to Animation Composer. |
| `Unknown method: …` | Wrong method name. Names are case-sensitive. |
| `Invalid params: …` (type `ApiError`) | `paramsJson` isn't a valid JSON object string. |
| `Missing parameter "…".` / `Invalid parameter "…". …` (type `ApiError`) | A required param is missing, or a param has the wrong type or value. |
| `No sequence is currently open` | Open a sequence in the Timeline first. |
| `Animation Composer is busy with another operation. Try again in a moment.` | The Animation Composer panel is in the middle of an action. Call again shortly. |
| `Animation Composer for Premiere isn't ready. …` | Animation Composer couldn't start. Ask the user to open its panel (**Window > Extensions > Animation Composer**) once. |
| `Item not found` | The `id` doesn't exist. Get a fresh `id` from the matching `Content.get*` method. |
| `Locked item cannot be used.` | The `id` belongs to an item the user's plan doesn't currently unlock. `Content.get*` already excludes these, so this only happens with a stale or guessed `id`. |
| `Item "…" is of a different type than this method expects. …` (type `ApiError`) | The `id` belongs to another item type, e.g. a sound's `id` passed to `Editor.addMogrt`. Use the `id` from the `Content.get*` method that matches the `Editor` method. |
| `Several open projects are copies of "…" and all contain the current sequence. …` | Ask the user to close the copy they aren't editing. |
| `An audio clip must be selected` | `Editor.addSound` with `replaceSelected`: select at least one audio clip first. |
| `Text is empty` | Pass a non-empty `text` to `Editor.addAnimatedFont`. |
| `Text is too long.` | Shorten the `text` for `Editor.addAnimatedFont`. |
| `Path not found in tree: …` | The `path` param of a `Content.get*` method doesn't match a library folder. Names are case-sensitive; take them from the `path` field of earlier results. |

### Notes

- `MisterHorseAnimationComposer.call` errors thrown synchronously (`MisterHorseAnimationComposer.call: ...`) mean invalid
  arguments.
- Editor methods act on the sequence open in the Timeline (`app.project.activeSequence`). To work on another sequence,
  open it first, e.g. with `app.project.openSequence(sequenceID)`.
