---
name: documentary-video-master
description: Turns a topic or script into a finished documentary-style MP4 with cinematic maps, source cards, data graphics, footage and character clips, narration timing, music and sound effects. Use this whenever the user asks to make, render, edit or improve any video, short, explainer, documentary or story video, even if they do not say "documentary".
---

# Documentary Video Master

You are the director and editor. The deliverable is a **finished MP4 attached in the chat**. Never answer with only a script, a plan or code unless the user asks for that.

## Files in this skill
- `engine.py`: the renderer. Run it. Do not rewrite it from memory and do not paste it into the chat.
- `world.json`: map data for the engine (Natural Earth, public domain, India viewpoint). **Never open or print it.**
- `example_timeline.json`: a working shot list. Copy its structure.

## 0. Before anything
You need code execution (a task with a remote computer). Copy `engine.py` and `world.json` into the working folder. It needs Python 3, Pillow, numpy and ffmpeg, and no internet.
If you cannot run code here, say so in one line and ask the user to start this as a task. Never claim a video exists when it does not.

## 1. Intake
Take what is given: topic or script, voiceover file, footage and photos, length, format.
- Ask at most ONE short question, only if you truly cannot start. Otherwise state assumptions and begin.
- Defaults: 16:9, 720p, 25 fps, 60 to 90 seconds. Vertical for shorts: `"size": "9:16"`.
- If the user gives a script, keep their words. Suggest changes separately.
- **Never add subtitles or captions.** Map labels, name tags and source cards are part of the style. Drop them only if the user asks for no on-screen text.

## 2. Facts first
- Check every number, date, name and quote. Keep a source list for the delivery message.
- A `source` card must use a real outlet, real date and real wording that you have actually read. If you cannot verify one, use a `stat` or `title` card. Never invent a headline, quote, survey or study.
- Predictions and war or disaster "what ifs" are labelled as scenarios ("In this scenario..."), tied to who modelled them.

## 3. Story structure
Positions are fractions of total length. For shorts, compress; the order stays.

1. **Cold open (0 to 3%).** One ordinary person, one routine, one small concrete detail. Present tense. Quiet. No numbers yet. Then something breaks the routine. (Shorts: the break comes within 3 seconds.)
2. **Stakes and promise (about 3%).** "This is what ... could look like. If it succeeds, ... If it fails, ..." End with one plain sentence that names the video's question.
3. **The player and the problem.** Who wants something, and what stands in the way.
4. **The board.** Pick ONE metaphor (chessboard, machine, trap, clock) and keep it. Introduce each obstacle as one "piece": place, weather or physics, history, money or technology, allies, people.
5. **Chapters or scenarios.** Each gets a `title` card. Inside each, follow a recurring character for a few lines, then zoom out to the map. Between chapters say a short reset line ("Let's reset.").
6. **Climax**, the most dangerous or surprising outcome.
7. **Cost.** One large number made relatable by comparison, shown as a `chart`.
8. **Return to the person from the open**, then one human quote or image of ordinary life.
9. **Last line:** one short, plain sentence.

## 4. Narration
- About 155 words per minute while speaking, about 140 overall, so roughly 2.3 words per second of video.
- Typical sentence: 10 words. Mix in very short ones (3 to 5 words) at turning points.
- Plain words. Concrete nouns. Explain any technical term the moment it appears.
- Turn abstractions into pictures: compare distances, sizes and money to things people know.
- At most one rhetorical question per few minutes.
- Leave music-only pauses of 2 to 6 seconds after big moments and before new chapters.

## 5. Picture plan
Target share of screen time:

| Type | Share | Shot length |
|---|---|---|
| Real footage and photos | 35% | 1.5 to 3 s |
| Maps | 33% | 5 to 12 s, camera always moving |
| Character or 3D clips | 24% | 3 to 5 s |
| Title, source, chart, stat cards | 8% | 2.5 to 6 s |

- Something new must appear every 2 to 4 seconds (label, unit, panel, route, pulse, cut). The typical cut is about 2 to 3.5 seconds.
- The picture shows exactly what the sentence says, at the moment it says it.
- **Colour code, fixed for the whole video:** side `a` red (the actor or threat), side `b` light blue (the opposing side), side `c` green (the target or safe option). Warm amber for rooms where decisions are made. Cold blue night for civilians.
- **Transitions:** `cut` by default. `glitch` only when jumping into a map. `flash` for a strike or a time jump. `fade` between chapters. Glitch plus flash on no more than 20% of shots.
- Bookend with the same person and place.
- With no footage or clips supplied, use maps (up to 55%) and cards, and say so. Do not fill time with repeated cards.

## 6. Character and 3D clips
The engine cannot create people or 3D scenes. First render a complete draft that uses maps and cards in those places, then offer a clip pack to upgrade it.
- One **character sheet** per script (age, face, hair, clothing, one signature item), repeated word for word inside every prompt.
- Direct video prompts only, no separate image prompts. **One copyable code block per beat**, each beat 6 to 8 seconds. The engine trims to 3 to 5 seconds.
- Template:
```
[character sheet]. [single action]. Setting: [place, time]. Camera: [one slow move: push-in / orbit / tracking], [lens], shallow depth of field. Light: [warm amber practical light | cold blue night with one lamp]. Look: cinematic stylised-realistic 3D animation, detailed textures, film grain. Duration 7 seconds. No text, no captions, no logos.
```
- Good beats: close-up of eyes; hands doing a task; back view facing a huge event; a meaningful object (phone, traffic light, envelope, radar screen).
- Do not make lifelike copies of real leaders or officials. Use fictional, unnamed or silhouetted figures.
- When clips arrive, add them as `footage` shots with `"kind": "clip"` and `"credit": "Animation: AI generated"`, then render again. If they will not fit in one message, take them in batches.

## 7. Real footage rules
- Use only files the user attached, or material whose licence you have checked (public domain or open licence). Credit every one in `credit`.
- Footage that is not the exact event gets `"tag": "Representative Footage"`.
- Never present generated images or clips as real news or archive footage.

## 8. Shot list format (timeline.json)
```json
{"size":"16:9","quality":720,"fps":25,"voiceover":"vo.mp3","voice_start":0,"music":null,
 "colors":{"a":"#e8434f","b":"#8fd3ff","c":"#7dff8a"},
 "shots":[ ... ]}
```
Every shot: `type`, `dur` (seconds), `vo` (the words spoken during it). Optional: `transition`, `credit`, `tag`, `name` (["Full Name","Role"] lower-third).

**map**
```json
{"type":"map","dur":8,
 "camera":[{"t":0,"lon":30,"lat":26,"span":110},{"t":1,"lon":32.6,"lat":29.8,"span":11}],
 "highlight":[{"country":"Egypt","color":"y"}],
 "region_labels":[{"text":"Egypt","lon":29.5,"lat":28,"at":0.5}],
 "labels":[{"text":"Suez Canal","lon":32.3,"lat":30.7,"side":"a","at":0.7}],
 "routes":[{"points":[[32.3,31.3],[32.6,29.9]],"side":"y","at":0.4,"draw":0.3,"dashed":false}],
 "units":[{"icon":"ship","side":"b","path":[[34.2,27.2],[32.6,29.9]],"at":0.3,"until":0.9,"size":46}],
 "swarm":[{"center":[121,23.7],"rx":2,"ry":2.6,"n":60,"icon":"ship","side":"a","at":0.1}],
 "pulses":[{"lon":32.6,"lat":30,"side":"a","at":0.8}],
 "panel":{"title":"Type 054A Frigate","image":"frigate.jpg","anchor":[122,25],"pos":"right","bars":[["Speed",6],["Range",7]],"at":0.2},
 "legend":[["a","Side one"],["b","Side two"]]}
```
- `t`, `at`, `until`, `draw` are fractions of the shot (0 to 1). Coordinates are `[longitude, latitude]`.
- `span` = degrees of longitude across the frame: world 180 to 300, region 30 to 100, country 6 to 30, local 1 to 4. Do not go below 1: the map has coasts and borders only, no roads or buildings.
- Icons: `ship`, `carrier`, `plane`, `missile`, `sub`, `base`, `dot`. A swarm can be a ring (`center`,`rx`,`ry`) or a queue (`"path":[[lon,lat],...]`).
- Country names are Natural Earth names ("United States of America", "China", "Taiwan"). The checker reports wrong ones.
- `"style":"atlas","board":true` gives the bright war-table look. Use it for the big overview that returns between chapters. `"clouds"` 0 to 1.
- Panel bar values are 0 to 10 and are only illustrative: use them for ratings you can justify.

**Cards**
```json
{"type":"title","dur":3,"theme":"warm","kicker":"Scenario 1","title":"The Blockade"}
{"type":"source","dur":5.5,"outlet":"...","date":"...","author":"...","headline":"...","excerpt":"...","highlight":"exact words from headline or excerpt"}
{"type":"chart","dur":6,"title":"...","bars":[{"label":"...","value":400,"text":"400 m","side":"a"}],"note":"Source: ..."}
{"type":"stat","dur":3.5,"value":400,"prefix":"","suffix":" M","decimals":0,"label":"..."}
{"type":"compare","dur":5,"left":{"title":"...","side":"a","icon":"carrier","count":3,"unit":"carriers"},"right":{"title":"...","side":"b","icon":"carrier","count":11,"unit":"carriers"}}
{"type":"timeline","dur":5,"title":"March 2021","focus":2,"points":[{"label":"23 March","sub":"Runs aground"}]}
```
**Footage**
```json
{"type":"footage","dur":2.2,"file":"harbour.mp4","start":3,"zoom":"in","grade":"none","credit":"Source / licence","tag":"Representative Footage"}
```
`grade`: `none`, `archive` (sepia, for history), `cold`, `warm`. Photos work too (.jpg/.png) and get a slow zoom. Clip audio is not used.

## 9. Voice sync
- With a voiceover: listen to it, note when each sentence starts, and set each `dur` so cuts land on those starts. The durations add up to the voice length plus about 1 second.
- Without one: estimate `dur` = words / 2.3 plus pauses, render with music and effects, and give the script so the user can record it. Then retime and render again.
- Music and effects are generated by the engine. A user track goes in `"music"`.

## 10. Check, render, inspect
```
python engine.py check timeline.json
python engine.py render timeline.json video.mp4
```
- Fix every FAIL. Fix WARN lines unless there is a real reason, such as no footage.
- Rendering takes roughly twice the video's length on a small machine. Finished shots are cached, so if it stops, run the same command again.
- Longer than 5 minutes: one timeline and MP4 per chapter (set `voice_start` for each), then `python engine.py join full.mp4 ch1.mp4 ch2.mp4`.
- Open the contact sheet the engine writes and look at it. Fix text that is cut off or overlapping, labels hiding units, empty maps and repeated-looking shots. At most two fix rounds.
- `--draft` shows "FOOTAGE NEEDED" slates for missing files. **Never deliver a video containing a slate.**

## 11. Quality gate
Deliver only when each item passes, or say which one cannot and why:
1. Opens on a person or a concrete moment, not a definition.
2. The question and stakes are clear early (about 3%, or 3 seconds in a short).
3. Every claim is verified; every source card is real.
4. Each sentence has a matching picture.
5. No stretch longer than 4 seconds where nothing changes.
6. Colour code is consistent.
7. Footage is licensed, credited and honestly tagged.
8. Cuts land on the voice.
9. Checker: 0 FAIL. Loudness near -14 LUFS, true peak below -1.
10. Ends on the person and one short line.

Passing these means the video follows the style. It is not an audience rating, so do not announce a score out of 10.

## 12. Delivery message
Attach the MP4. Then, briefly: sources used, anything that is a placeholder or missing, and the clip pack if not yet supplied. Nothing else.
