# Animation Composer for Premiere: Public API

[Animation Composer](https://misterhorse.com/animation-composer) by Mister Horse has a large library of motion graphics
templates, ready-made sequences, animated fonts, sounds and footage. Animation Composer for Premiere has a public
ExtendScript API that lets scripts and AI agents use it in Premiere Pro:

- list motion graphics templates, sequences, animated fonts, sounds and footage
- add them to the sequence open in the Timeline, and replace the selected template or sound

This repo covers Premiere Pro only. Animation Composer for After Effects has its own public API, documented in
[animation-composer-for-after-effects-api](https://github.com/MisterHorse/animation-composer-for-after-effects-api).
Both use a global object with the same name, `MisterHorseAnimationComposer`, but their methods and the way calls work
differ.

## What's here

| File | For |
| --- | --- |
| [AnimationComposerForPremierePublicApi.md](AnimationComposerForPremierePublicApi.md) | The full API reference: methods, params, results and errors. |
| [AgentInstructions.md](AgentInstructions.md) | Instructions for AI agents that drive Premiere Pro, e.g. through a Premiere Pro MCP server. |
| [AtomSkill/](AtomSkill/) | A ready-made skill for [Atom](https://tryatom.ai). |

The same API reference ships with Animation Composer. In Premiere Pro, `MisterHorseAnimationComposer.docsPath` gives
its location, and that copy always matches the version you have installed.

## Requirements

- Animation Composer for Premiere 2.3.0 or newer, installed. The public API is available since version 2.3.0.
- You're logged in to Animation Composer.

## Quick start

Check that the API is available:

```js
typeof MisterHorseAnimationComposer !== "undefined"   // true when Animation Composer is installed
```

List motion graphics templates. Calls are synchronous: `call` returns `{ error, result }` right away.

```js
var response = MisterHorseAnimationComposer.call("Content.getMogrts", "{}");
if (response.error) alert(response.error.message);
else alert(response.result.length + " motion graphics templates");
```

See [How calls work](AnimationComposerForPremierePublicApi.md#how-calls-work) for the details.

To try calls by hand, open the Public API Test Panel: in the Animation Composer panel, open the panel's menu (next to
its name in the tab) and choose **Public API Test Panel**.

## License

[MIT](LICENSE)
