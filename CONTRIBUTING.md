# How to suggest a change

Found a wrong shape, or do you have a better one? Great. There are two ways.

## The easy way: open an issue

You don't need to know Git. Open an [issue](../../issues) and write:

- which shape or group (for example `Wiggly CW`)
- which song and time (for example Opalite, 0:57)
- what you see and what you expected
- your xLights version

You can attach a screenshot. To attach your changed `.xmodel`, put it in a zip first.

## With Git: open a pull request

1. Fork this repository and change the file in a text editor. Every shape is one line, so you can copy just that line from your own xLights export. Please don't replace the whole file with an export: it can contain groups from your own layout.
2. Make **one** change per pull request, for example one shape. The files are large, and small changes are much easier to check.
3. Change the left **and** the right file. The shapes are the same in both; only the arch name and the aliases differ.
4. Write what you changed, why, and which song you tested it with.

## Please don't

- **Don't rename or delete shapes or groups.** The names must match the vendors' sequences exactly, even where the spelling looks odd (`WIggly`, double spaces).
- **Don't change the LED numbers of the arch itself.** They follow the wiring.
- **Don't upload vendor sequences**, music or other files you bought.

I check every change before it goes in: nothing missing, groups still complete, and only the parts changed that you described.
