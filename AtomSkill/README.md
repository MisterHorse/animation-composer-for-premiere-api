# Animation Composer for Premiere skill for Atom AI

This is an [Atom](https://tryatom.ai) skill that teaches Atom to use Animation Composer in Premiere Pro: list motion
graphics templates, sequences, animated fonts, sounds and footage, and add them to the sequence open in the Timeline.
It uses the Animation Composer for Premiere public ExtendScript API (`MisterHorseAnimationComposer`).

The skill itself is short. On first use it runs `1.jsx` to read the full API reference that ships with the installed
Animation Composer extension (`MisterHorseAnimationComposer.docsPath`). That way the instructions always match the
version the user has, and the skill doesn't need updating when the API grows. `1.jsx` also checks that it runs in
Premiere Pro.

For After Effects, use the `animation-composer-ae` skill from
[animation-composer-for-after-effects-api](https://github.com/MisterHorse/animation-composer-for-after-effects-api)
instead.

## Requirements

- Animation Composer for Premiere 2.3.0 or newer, installed.
- The user is logged in to Animation Composer.

## Install

Copy the `animation-composer-premiere` folder into Atom's global skills folder, then restart Atom:

- macOS: `~/Library/Application Support/atom/skills/`

Check that it's installed under **Settings > Skills** in Atom.

## Use

- `/animation-composer-premiere add a lower third at the playhead`
- `/animation-composer-premiere list my favorite sounds`
- Or ask in plain words, e.g. "Use Animation Composer to add a title to this sequence".
