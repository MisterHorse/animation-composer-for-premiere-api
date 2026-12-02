# Using Animation Composer for Premiere from AI agents

Animation Composer for Premiere has a public ExtendScript API for AI agents and scripts. Any agent that can run
ExtendScript in Premiere Pro can use it, for example through a third-party Premiere Pro MCP server or
[Atom](https://tryatom.ai). With it, an agent can:

- list Animation Composer's content: motion graphics templates, sequences, animated fonts, sounds and footage
- add them to the sequence open in the Timeline, and replace the selected template or sound

## Requirements

- Animation Composer for Premiere 2.3.0 or newer is installed.
- The user is logged in to Animation Composer.

## Instructions for the agent

Copy this into your agent's instructions or system prompt:

> Animation Composer (by Mister Horse) exposes the global `MisterHorseAnimationComposer` object to Premiere Pro's
> ExtendScript. Before your first call, run this script and read the whole reference it returns. It's the API
> reference for the installed version: follow it exactly, and don't rely on memory.
>
> ```js
> (function () {
>     if (typeof MisterHorseAnimationComposer === "undefined") return "ERROR: Animation Composer is not installed";
>     var f = new File(MisterHorseAnimationComposer.docsPath);
>     f.encoding = "UTF-8";
>     if (!f.open("r")) return "ERROR: cannot read " + MisterHorseAnimationComposer.docsPath;
>     var text = f.read();
>     f.close();
>     return text;
> })();
> ```
>
> Rules that are easy to get wrong:
>
> - Calls go through `MisterHorseAnimationComposer.call(method, paramsJson)`, which returns `{ error, result }` right
>   away. Check `error` before using `result`.
> - ExtendScript is ES3 and may have no `JSON` object. Write `paramsJson` as a string literal, and return results with
>   `toSource()`.
> - Editor methods add clips to the sequence open in the Timeline, at the playhead. Open the sequence and move the
>   playhead first, in the same script.
> - If an error has type `RetryableError`, ask the user before you retry with the permission flag the reference names.

## Notes

- Atom users can install our ready-made Atom skill instead:
  [Animation Composer for Premiere skill for Atom](AtomSkill/animation-composer-premiere/).
- To try API calls by hand, open the Public API Test Panel. In the Animation Composer panel, click the menu button (≡)
  in its tab, then choose **Public API Test Panel**.
- The full API reference also ships with the extension. In Premiere Pro, `MisterHorseAnimationComposer.docsPath` gives
  its location. Animation Composer for After Effects has an object with the same name but a different API, described
  in [animation-composer-for-after-effects-api](https://github.com/MisterHorse/animation-composer-for-after-effects-api).
