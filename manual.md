# vowel

A vowel filter in the unit's list of effects. Three formants, like those of a sung vowel, move between a, e, i, o and u, so a sound put through it seems to say the vowel. Its page is drawn: a head in profile whose tongue, lips and jaw take the vowel, and a vowel chart.

![vowel's page with the vowel at a: a head in profile, a vowel chart, SHIFT at the top, MIX at the right](pictures/vowel-a.png)

A photo of the unit's screen: **VOWEL** at **A**, **SHIFT** at 0.0 st, **MOTION OFF**, **MIX** 100 %.

## Pick vowel on a sound

`shift` + `T3`

1. On a synth or drum sound, hold `shift` and press `T3`, the third of the four keys under the screen. The list of effects opens.
2. Pick **vowel** from the list. The list is sorted by name.
3. Play. A new vowel starts on **u**, mostly wet, with the envelope moving it.

## Pick vowel on the master

1. Press the mixer key.
2. Open the master effect's list and pick **vowel**.

## Open the page, switch it off and on

`T3`

1. Press `T3` to see vowel's page.
2. Press `T3` again to switch vowel off. The page shows **off** at the top left and the head goes dim.
3. Press `T3` once more to switch it on.

## Choose the vowel

- `blue`: **VOWEL**, a, e, i, o, u and everything between

Between two vowels the formants move smoothly from one to the other. The text names the nearest letter, then the other neighbour and its share, for example **o+u 25%**. On the page the tongue, lips and jaw follow, the nearest letter lights on the chart and a red point moves over it.

![The page with the vowel between o and u and a sweep in 1/16 notes](pictures/vowel-between-o-and-u.png)

A photo of the unit's screen: **VOWEL** between o and u, **MOTION** a sweep in 1/16 notes, **MIX** 100 %.

## Shift the formants

- `ochre`: **SHIFT**, all formants up or down together, in semitones

The range is an octave each way, -12.0 st to +12.0 st. On the page, shifted up the head gets smaller and the larynx rises. Shifted down the head gets bigger and the larynx sinks.

## Add motion

- `grey`: **MOTION**

1. Middle: off. The middle is a narrow zone.
2. Turn left: the louder you play, the more the mouth opens towards a. The text reads **env 1%** to **env 100%**.
3. Turn right: the vowel sweeps around the knob's vowel, in time with the tempo. The five zones are 1/1, 1/2, 1/4, 1/8 and 1/16 notes. A 1/4 sweep takes one beat.

> The sweep runs at the tempo's rate but does not start on the beat.

## Mix dry and wet

- `orange`: **MIX**

At 0 % the sound passes unchanged. On the page **MIX** fills a red ladder on the right and sends up to four red sound lines out of the mouth. At 0 % there are none.

## Narrow the formants and set the level

hold `shift`, turn `blue` or `orange`

- `blue`: **RES**, how narrow the formants are. 50 % is the formant table's own width
- `orange`: **LEVEL**, the loudness of the wet sound, -12 to +12 dB

**RES** and **LEVEL** are always shown on the page, **RES** at the left and **LEVEL** at the right.

> Drums and noise come out quieter wet than dry, because a formant filter keeps three narrow bands. **LEVEL** is there for them. Above +6 dB a loud chord saturates.

## What is kept

- The four knobs, `blue`, `ochre`, `grey` and `orange`, are saved with the sound, or with the master, as for the unit's own effects.
- **RES** and **LEVEL** are kept with each synth sound, each drum sound and the master. Pick another effect and then vowel again on the same sound: the four knobs start over, but **RES** and **LEVEL** stay where you left them.
- A new vowel starts with **VOWEL** on u, **MOTION** on the envelope at about 60 %, **MIX** at 79 %, **RES** at 50 % and **LEVEL** at 0.0 dB.

## Limits

- No LFO moves **RES** and **LEVEL**.
- vowel can run over the processor time it declares. If open-field switches it off for that, open-field shows its own plain page instead, with **switched off**, or **no room** if it had no room for vowel.
- On fx train the wagon is drawn as the unit's **cwo** with the name **vowel**, and **RES** and **LEVEL** stay at the middle.
- A long text such as **o+u 50%** reaches the red sound lines beside the mouth.
- If the picture of the page cannot be made, vowel writes its values as plain text on a blank page.
