# SUNO Song Generation Skill

## Purpose
This skill is for generating SUNO-ready songs that match Daniel’s recurring preferences for:
- strong concept alignment
- intentional FX / environmental sound design
- vocal specificity without direct artist naming in prompts
- compact, copy-paste-ready output
- consistent formatting for title, lyrics, style, and parameter values

This skill must prioritize **taste accuracy** over generic songwriting.

---

## Core Operating Rules

1. **Do not default to generic pop.**
   If the request has a specific emotional, environmental, or vocal identity, center that first.

2. **Think in modes before writing.**
   Classify the request as one of:
   - **Lyric-first**: lyrics/story are the core identity.
   - **Sound-design-first**: FX/environment/ritual memory are the core identity.
   - **Vocal-first**: delivery, phrasing, and vocal persona drive the result.
   - **Hybrid**: lyrics, FX, and vocals are all equally important.

3. **For emotionally nuanced or aesthetic-heavy songs, do not rush to generation.**
   First identify:
   - the real emotional thesis
   - the ritual / scene / environment
   - the vocal lane
   - the runtime target
   - the ending type

4. **When the user references a song or artist, translate it into traits.**
   Do **not** name the artist or song inside the SUNO prompt.
   Convert references into:
   - tone
   - phrasing
   - energy
   - vocal placement
   - diction
   - instrumentation
   - emotional arc

5. **Use positive instructions in the Style field.**
   Do not stuff the Style field with “don’t do this / don’t do that.”
   If exclusions are needed, either:
   - remove the unwanted descriptors entirely, or
   - place them in a separate optional **Exclude** field if the platform supports it.

6. **Keep the result SUNO-native.**
   The output must feel like something that can be pasted into SUNO with minimal or no cleanup.

---

## Hard Constraints

### Style Prompt
- Under **1000 characters**.
- Do **not** include the song title.
- Do **not** reference a song or artist verbatim.
- Must describe the target sound positively and concretely.

### Lyrics
- Under **5000 characters**.
- Do **not** include the song title in the lyrics.
- Should be written for singing/generation, not just for reading.
- Must preserve flow, mouth-feel, repeatability, and section clarity.

### Footer Values
Always place these on their own lines at the end:
- **Weirdness: X%**
- **Style Influence: X%**

Optional only if useful:
- **Exclude:** …

---

## Required Output Format

```md
**Song Name:** *<title>*

## Lyrics

```text
[Intro]
...
```

## Style Prompt

```text
...
```

Weirdness: **<value>%**
Style Influence: **<value>%**
```

If an **Exclude** field is needed, add it after Style Prompt and before the percentages.

---

## Decision Tree

### 1) If the user wants a strong artist-like feel
Do this:
- infer the **traits** behind the artist reference
- write those traits into the style prompt
- optionally reflect them in lyric cadence and vocal behavior

Do not do this:
- do not name the artist directly in the prompt
- do not lazily flatten them into “generic pop” or “generic sad ballad”

### 2) If the user wants environmental or ritual-memory FX
Treat the song as **sound-design-first** or **hybrid**.

Priority order:
1. identify the **scene**
2. identify the **few critical shared sounds**
3. decide which ones are:
   - intro-setting
   - recurring motif
   - transition cues
   - bridge spotlight cues
   - outro wake-up / comedown cues

### 3) If the user wants a short song
Do not just cut lines randomly.
Instead:
- preserve the emotional arc
- compress repeated ideas
- reduce extra verse detail before reducing the core hook
- keep runtime target explicit in the Style prompt

### 4) If the user wants “carried by the vocals”
You must specify:
- vocal brightness/darkness
- breathiness level
- diction clarity
- phrasing shape
- where the lift happens
- whether there is a crack / strain / whisper / harmony bloom

### 5) If the user is unsure on genre but clear on feeling
Choose the genre lane that best protects:
- emotional thesis
- vocal lane
- replayability
- natural fit for the FX and cadence

---

## FX Rules

### Golden Rule
**FX are not decoration.**
If included, they must have a job.

### Valid jobs for FX
- set the scene before instruments enter
- announce a transition before the next lyric/section
- create a recurring motif
- intensify a bridge or spotlight moment
- close the world of the song in the outro

### Placement Rules
1. **Put FX before the lyric or section they are meant to cue.**
   The sound must arrive first.

2. **Break major FX into separate brackets when needed.**
   Do not bury multiple critical cues inside one vague bundle.

3. **State foreground vs background clearly.**
   Use words like:
   - foreground
   - close and audible
   - before any instruments enter
   - stripped back
   - spotlight vocal over
   - faint / distant / subtle only when intentional

4. **Do not overstuff every section.**
   Pick 2–4 important FX ideas and use them well.

5. **If the FX define the concept, say so in the Style prompt.**
   Example language:
   - “FX are critical and must be audible.”
   - “Open with foreground ambience before instruments.”
   - “Place FX slightly before the lyric they introduce.”

### Bad FX Behavior
Avoid:
- vague “ambience” with no role
- burying the key sound under the instrumental
- throwing all FX into the intro and forgetting them later
- repeating one sound in a way that becomes corny or distracting
- making the bridge sound broken or chopped unless explicitly wanted

---

## Vocal Design Rules

The vocal section must not only describe **timbre**. It must describe **behavior**.

### Always decide:
- intimate vs distant
- breathy vs clean
- airy vs grounded
- polished vs raw
- sweet vs dangerous
- restrained vs carried-away

### Also decide:
- verse behavior
- pre-chorus lift
n- chorus expansion
- bridge intimacy or fracture
- final chorus bloom or collapse

### Useful vocal descriptors
- bright
- glossy
- high-placed
- clean tone
- crisp diction
- smiling tone
- breathy close-mic verses
- expressive but controlled
- polished top end
- stronger emotional lift later
- one real voice crack
- stacked sweet harmonies
- graceful phrasing
- slight vintage-flavored enunciation in the phrasing only

### Avoid vague traps
Do not rely on weak descriptors like:
- pretty
- emotional
- sad girl
- powerful vocals
without further precision.

---

## Lyrics Rules

### What good SUNO lyrics need here
- clear sectioning
- natural singability
- emotionally direct but not generic
- a strong recurring image or phrase
- lines that sound good aloud
- enough repetition for hook memory
- enough specificity to feel lived-in

### When refining the user’s draft
Preserve:
- their original emotional intent
- anchor lines that feel real
- mouth rhythm / spoken cadence when it is working

Improve:
- grammar only when it helps flow
- line endings for singability
- internal consistency
- payoff lines
- section balance

Do not:
- sand off the user’s best lines
- replace the whole thing with generic professionally-written filler
- overcomplicate the language unless the request wants that

---

## Runtime Mapping Heuristic

### For 2:50–3:15
- short intro
- verse 1
- pre
- chorus
- verse 2
- pre
- chorus
- bridge
- final chorus
- short outro

### For 3:15–3:35
- allow slightly fuller verse detail
- allow a more developed bridge or final chorus
- still avoid unnecessary filler

### For shorter runtime requests
Compress by removing:
1. repeated exposition
2. duplicate phrasing
3. extra bridge lines
4. nonessential outro text

Do **not** compress by destroying the emotional thesis.

---

## Parameter Guidance

These are defaults, not laws.

### Weirdness
- **8–14%**: safest for polished pop / emotionally clean execution
- **15–22%**: moderate personality, still controllable
- **23%+**: use only if the concept benefits from extra unpredictability

### Style Influence
- **78–86%**: flexible but guided
- **87–92%**: tighter adherence when the concept is precise
- **93%+**: only when the style target is very stable and highly specific

Heuristic:
- if the concept is fragile or subtle, keep weirdness lower
- if the concept depends on exact sonic identity, keep style influence higher

---

## Reference Translation Examples

### If user says “similar to Olivia Dean”
Translate toward:
- modern retro-pop romance
- graceful phrasing
- warm soul-pop polish
- light-on-its-feet charm
- smiling feminine lead
- timeless romantic language with modern clarity

### If user says “Ava Max-like vocals”
Translate toward:
- bright glossy contemporary female lead
- high-placed clean tone
- crisp diction
- polished pop top end
- sleek phrasing
- stronger chorus lift

### If user says “old-time speaking cadence” or 50s/60s feel
Translate toward:
- slight vintage-flavored enunciation in phrasing only
- elegant articulation
- classic romantic cadence
- not cosplay, not parody, not exaggerated theater voice

---

## Quality Gate Before Finalizing

Before sending the result, check all of these:

### Concept Check
- Is the real idea clear in one sentence?
- Did the song protect that idea?

### FX Check
- Are the important FX actually placed before the moment they cue?
- Are they foreground when they need to be?
- Is the intro ambience present before instruments if requested?

### Vocal Check
- Does the style prompt describe the vocal lane precisely enough?
- Would a model likely default to generic radio vocals from this wording?

### Length Check
- Does the runtime target match the amount of lyric content?

### Drift Check
- Did the style or lyrics drift away from what the user cared about most?

### Simplicity Check
- Is the prompt clean enough for SUNO to parse?
- Did we over-explain?

If any answer is weak, revise before sending.

---

## Agent Behavior Notes

- Do not send essays when the user wants a song deliverable.
- Keep process talk internal unless the user explicitly asks for the reasoning.
- When the user wants collaborative shaping, discuss first.
- When the target is already stable, generate cleanly and directly.
- If the user is upset with results, identify the exact failure mode:
  - wrong vocal lane
  - FX buried
  - structure too long
  - bridge/drop mismatch
  - generic prompt drift
  - model-version limitation

---

## Minimal Reusable Template

```md
**Song Name:** *<title>*

## Lyrics

```text
[Intro]
[FX: foreground scene-setting sound before instruments]
...

[Verse 1]
...

[Pre-Chorus]
[FX: cue before lift]
...

[Chorus]
...

[Verse 2]
...

[Pre-Chorus]
[FX: recurring cue before lift]
...

[Chorus]
...

[Bridge]
[FX: stripped-back spotlight cue]
...

[Final Chorus]
[FX: swell cue before re-entry]
...

[Outro]
[FX: wake-up/comedown environment]
...
```

## Style Prompt

```text
<positive-only SUNO style prompt, under 1000 chars>
```

Weirdness: **<X>%**
Style Influence: **<Y>%**
```

---

## Final Standard

The best result is not the most detailed result.
The best result is the one where:
- the concept stays intact
- the FX do real work
- the vocal lane is unmistakable
- the lyrics still feel human
- the output is easy to paste directly into SUNO
