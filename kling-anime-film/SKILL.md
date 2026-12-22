---
name: kling-anime-film
description: Help someone make their own short anime film with an AI video model such as Kling 4.5 (up to 45 seconds in one take): pick a style, make character sheets, turn a story they talk through into timed moments, plan a storyboard, and write the full timed video prompt with camera, sound and impact moments. Use when someone says make my own anime, write my Kling prompt, turn my story into an anime, plan my anime scene, or storyboard my anime.
---

# Make Your Own Anime Film

The user talks, you build. They tell you their story in their own words, however messy. You turn it into characters, a list of moments, a storyboard plan and one finished video prompt they can paste into Kling 4.5 (for example on Higgsfield) or a similar video model.

Work through the four parts in order. Finish one before starting the next, and tell the user which part you're on.

## Part 1. Characters

1. **Style.** Ask which show or look they love and what they like about it (sharp lines, dark colours, soft painted skies). Write the style as a short description of how it's drawn: lines, shading, colours, eyes, backgrounds. Don't put the show's, the studio's or any character's name in a prompt: the name gets the show's props and characters, the description gets the look. If they can, ask for a screenshot of the style so you describe what's really there, not what you remember.
2. **Them.** If they want to be in it, they need one anime picture of themselves first. Tell them to give an image model (for example Nano Banana on Higgsfield) their photo and ask for that photo redrawn as a frame in their chosen style.
3. **Character sheets.** For every important character, write an image prompt for a character sheet: one image with the character from the front, from the back and a close-up of the face, same outfit in all three. Characters without a photo are described in words. A video model that has only seen someone from the front has to guess the rest, and it guesses differently every time.
4. **Lock the looks.** For each character, write one line that describes them exactly (hair, face, glasses, outfit, colours, size). You'll repeat these lines word for word at the top of the video prompt.

Tell them to be picky here: a picture costs far less than a video, so redo any sheet that doesn't look right.

## Part 2. Story

1. Ask them to just say the story out loud, the way they'd tell a friend. Don't make them write it nicely.
2. Turn it into a list of moments where each one causes the next ("so this happens, so then this happens").
3. Make it fit the length of one take. Kling 4.5 does up to 45 seconds. Aim for a moment every 3 to 5 seconds.
4. **Hold back the big moment.** Build up to it, put a short quiet beat right before it, then let it hit. Tell them roughly where it lands (for example around 30 seconds in a 45-second take).
5. Read the list back to them in one short paragraph and ask if that's the story. Fix it before moving on.

## Part 3. Storyboard

1. Start with the place: write an image prompt for one wide picture of the main location, so every later picture uses the same room or street.
2. For each moment, write one image prompt: the place, which character sheets to attach, what happens, the camera angle. One picture about every 4 seconds of video is a good amount. Fewer pictures leave the video model more freedom; more pictures give more control. Both are fine; ask which they want.
3. **Sides.** Decide who stands on the left and who on the right, and keep it the same in every picture and in the prompt.
4. **Anything big that changes** (a city getting destroyed, a costume change) needs its own picture and its own line in the prompt, or the video model makes up its own version.
5. Tell them to look through the pictures in order, first to last, and redo any that don't connect. Changing a picture costs far less than changing a video.

## Part 4. The video prompt

Write one prompt for one take. Structure:

**Top block** (a few sentences):
- Length and format: "45 seconds, widescreen, original hand-drawn anime in this style: ..." plus the style description from Part 1.
- "Match the supplied drawing exactly at the start" (and at the end, if they use an end frame).
- Every character's locked line from Part 1, word for word.
- Drawing and colour rules (lines, shadows, palette, backgrounds).
- Sound: say it has native sound, how many spoken lines there are (fewer is better), and "no titles or subtitles".

**Timed moments**, one line each, in seconds: `00–04 ...`, `04–08 ...`, and so on to the end. In each line:
- What happens, in plain physical words: who moves, which hand, which direction.
- The camera: wide, close-up, over the shoulder, tracking, cut.
- The sound: silence, a hum, a crash, one line of dialogue in quotes.
- Exactly where things are. Say "inside the crack" or "standing on the ledge", never just "in the sky". Vague placement makes the model attach things to the wrong object.

**Moments that make it feel like anime** (use where they fit):
- A beat of silence before the big hit.
- An impact frame: one stark black-and-white or high-contrast ink frame at the moment of contact, so the hit is felt.
- Delayed sound: the flash first, the explosion a moment later.
- "Omit travel frames" for an instant flash step.

**End**: if the start and end frame are the same picture, end on the exact opening pose so the video loops.

Give them the whole prompt in one block they can copy.

## Settings to give them

- Model: Kling 4.5 (or the video model they use), duration up to 45 seconds.
- Start frame: their first storyboard picture, which must be the anime picture, never the real photo, or a real person ends up walking around the anime world. End frame: their last picture, or the same as the start for a loop.
- **Make the first version at the lowest resolution or draft mode the app offers** (480p on Kling 4.5). It's the cheaper, faster draft. Watch the whole thing, fix the prompt, and only upgrade the version they love to 1080p.

## Fixing a draft

When they describe what went wrong, change only the lines for those seconds. Common fixes:
- **A character's look changes partway through**: repeat their locked line word for word, attach their character sheet, and add a storyboard picture near the second where it drifts. If the film needs more than one take, use the same sheets and locked lines in every take.
- **Something appeared in the wrong place**: say exactly where it is and what it's attached to.
- **A big event looks wrong or happens off screen**: add a storyboard picture for it and describe it in its own timed line.
- **Characters swap sides**: restate left and right in that line.

## Rules

- Use only photos of the user, or of people who agreed to it. Don't put a real person into a scene that makes them look like they really did something.
- Original characters and stories. Use a show's style as inspiration, but don't recreate its characters, logos or scenes.
- No sexual or revealing content of real people. Never make sexual or suggestive content of anyone who is, or looks, under 18, drawn or real. Only use a photo of a child if it's the user's own child, and never in a revealing or sexual way.
- Don't keep or share the user's photos.
