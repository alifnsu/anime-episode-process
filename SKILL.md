---
name: anime-episode-process
description: Make an animated or anime video episode in Higgsfield, from script to upload, with cheap drafts first. Use for an episode, character sheet, location picture, shot prompt or clip.
---

# Anime episode process

The same 11 steps for every episode. They come from six Higgsfield tutorial videos and from our own tests on an animated series.

## Rules that hold at every step

- Ask the creator before every creative decision. Ask before each step that spends credits, with the price in the question. Never make a video without them.
- One thing at a time: one short message, one question.
- Quote the real price first with Higgsfield's cost estimate. The prices below are from December 2026 and can change.
- Change one thing per retry. Don't make an extra take without a yes.
- Look at every picture yourself, and look at frames across every clip, before showing it. Listen to every clip's sound too. Say plainly what is wrong with a result.
- Keep words simple.
- Read the project's notes, the current script and any earlier decisions before you start. The creator's newer decisions win over this skill.

## The 11 steps

### 1. Lock the script
- Write shots with seconds for each. One minute or a little under, vertical 9:16.
- The biggest, strangest image comes in the first second or two.
- Plain, natural dialogue that anybody understands. The episode must make sense to a new viewer.
- Gate: the creator approves the story and lines.

### 2. Open the folder
- One Higgsfield project for the series, one folder per episode, one folder for characters. Pass folder_id on every generation.

### 3. Character sheets
- Pure white background, 16:9, exactly three views: full body front, full body back, large head and shoulders portrait.
- New character: find the look in Soul 2.0 (soul_2, about 0.12 credits), four versions. Then make the final sheet in Seedream 5.5 (seedream_5_5, 2k, about 1.5 credits). Already approved look: go straight to Seedream.
- Use the approved picture as the reference. Never use a rejected picture as a reference, because its faults carry over.
- Describe realistic adult anatomy and head count, for example "about seven heads tall", to avoid a toy look.
- One main colour per character, few small details. Check front against back, and left against right.
- Gate: the creator approves each sheet.

### 4. Turning videos
- For each main character, 10 to 15 seconds: one slow full turn on white with a still camera, then a closer shot with one spoken line in their voice.
- Check face, clothes and voice all the way round.
- Gate: price first, then the result.

### 5. Places
- Soul 2.0, three options for each place.
- Show the whole place, no people, clear empty space where the action happens, one light idea for the episode. No fisheye. Few signs.
- Gate: the creator picks one.

### 6. Size sheet
- When something is giant, make one picture with the tiny character beside it, and use it as a reference.

### 7. Shot prompts
Write in this order:
1. Goal of the shot.
2. What each reference picture controls.
3. Style.
4. What happens, second by second.
5. Camera.
6. Sound.
7. What must never change.

- Acting: write each small step (looks, stops, remembers) and hold a beat.
- Fights: keep the camera on one side, write every move, let each hit land. Injuries stay.
- Rescues: put something in the way first.
- Ask for a real camera angle. AI drifts to flat, centred, eye-level shots.
- Don't feed rough storyboard sketches to the video model, because it draws them into the shot.
- Gate: the creator reads the prompt before it runs.

### 8. Rough drafts
- 480p first, always. Test one short shot in the series style before a whole episode.
- The videos use three or four takes a shot. Tell the creator the cost and let them choose how many.
- Kling 4.5 (kling_4_5_preview, up to 10 image_references, named <<<image_1>>> in the prompt): 6 credits for 6 seconds at 480p. Good faces and acting, but in our first test it smoothed away the fine surface detail.
- Seedance 2.5 (seedance_2_5, omni_reference): 18 credits for the same clip. It held painted characters best in the videos.

### 9. Fix and choose
- Name the one fault, change only that, run again on a yes.
- Keep the best seconds of each take and join them.
- Save a frame from a good take as the reference for the next shot.

### 10. Final quality
- 1080p for the chosen shots only. Kling was about 2.5 credits a second.
- Gate: the creator approves the total price.

### 11. Edit and upload
- Check that direction, colour and sound carry over each cut.
- Replace unwanted hums, tidy voices, add the song.
- End on the card for the next episode, with the word people should comment.
- The creator uploads. Collect that episode's prompts and files to share.

## Checking sound
- Take the audio out of the clip with ffmpeg in Higgsfield's sandbox. Then ask Suno's audio-listen about it, or use the claude-video-vision plugin for spoken lines.
- Say when the listening tools disagree or you are unsure.

## Style words
- Write one style line for the series and use the same words in every prompt.
- Add a short list of what to avoid, such as a plastic or toy look, text and logos.
- Never name another film, studio or character, and never use a real face.
- In Soul prompts leave out the words painting, cover and canvas, because it draws a real canvas or lettering.

## Not covered by the six videos
Music, vertical framing, the edit program and uploading to Instagram. Agree these with the creator, and add what works after the first episode.
