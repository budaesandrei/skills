# Reactive form characters

Proper names: form mascots, reactive illustration, eye-tracking avatars, "polite peek" password toggle.

A small cast of drawn characters beside a sign-up or sign-in form. They watch the cursor as you type, look puzzled at an address that is not one, cheer up as the password gets stronger, and look away when you show the password. Each looks away in its own way.

- **Why it works:** it turns the dullest screen in a product into a moment of character, and the joke is about privacy, the very thing the toggle is for.
- **Seen on:** no single source. Login screens with a watching animal are a known genre; this cast and its states are original.
- **Demo:** [../demos/reactive-form-characters.html](../demos/reactive-form-characters.html)

## Use when

- A sign-up, sign-in or short onboarding form for a consumer product with a playful brand.
- The page has room beside or above the form for an illustration.

## Avoid when

- Banking, health, legal, government, or any form where people are anxious. Mascots there read as flippant.
- Long forms. The joke wears thin after two fields.
- Forms people fill in many times a day.

## How it works

The cast is one inline SVG. Each character is nested groups, so state poses and pointer tracking never fight over one transform:

`pose` (sitting up, hopping) > `body` (breathing) > `head` (tilt towards the cursor) > `face` (swivels inside a clip of the head) > `look` (pupils).

**Eyes follow the caret.** Measure the text before the caret with a canvas `measureText` in the input's font, add the input's left padding and subtract its scroll. Turn the direction from each head to that point into a pupil offset of 3 to 6 px and a head tilt of up to 5 degrees. Away from the form, they follow the pointer.

**States**, set as classes on the scene:

| State | Trigger | What they do |
|---|---|---|
| Idle | Nothing focused | Breathe out of step, blink at random every 2.6 to 6.5 s, follow the pointer |
| Watching | Typing | Eyes follow the caret |
| Puzzled | Email field left with an invalid address | Heads tilt, a question mark appears |
| Mood | Password strength | Worried mouths when weak, flat when fair, smiles and sitting up when good or strong |
| Looking away | Password shown | The owl swivels its head right round, the bear covers its eyes, the tortoise pulls its head in, the cat turns its back |
| Peeking | Every 3.5 to 6.5 s while shown | The cat turns half back with one eye open, for about a second. Typing catches it: it snaps away with a shake |
| Refused | Submit with a weak or common password | A gentle shake of the heads |
| Done | Account made | A hop each, in turn, eyes closed with joy |
| Asleep | 30 s with no input and no field focused | Eyes closed, heads droop, "z" floats up. Any input wakes them |

**Turning away is a slide, not a flip.** The face slides sideways inside a clip of the head, revealing a plain back with a few strokes. That reads as a 3D turn with no 3D.

| Setting | Value |
|---|---|
| Pupil reach | 3 to 6 px by character |
| Head tilt | up to 5 degrees |
| Pose transitions | 450 ms, slight overshoot |
| Blink | 90 ms closing, held 140 ms |
| Sleep after | 30 s |

## Requirements

- **The form must stand alone.** Every message the characters act out is also written: the invalid email, the strength, the error. The characters are `aria-hidden`.
- **The toggle:** a real button with `aria-pressed` and a label that says "Show password" or "Hide password".
- **Never slow the form.** No layout work while typing beyond one caret measurement per key; pointer tracking is batched to one frame.
- **Reduced motion:** poses change instantly; no breathing, blinking, peeking or floating. The states still read.
- **Pause:** a small "Pause animation" button, as breathing and blinking run on their own.
- **Narrow screens:** the cast becomes a strip above the form.
- **Privacy:** reactions follow strength, never content. Do not react to whether an account exists.
- **Originality:** draw your own cast. A familiar character on a login page is someone else's brand.
