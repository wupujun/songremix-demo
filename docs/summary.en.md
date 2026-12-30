[中文](summary.zh.md) | [Introduction](intro.en.md) | [v0](v0.en.md) | [v1](v1.en.md) | [v2](v2.en.md) | [v3](v3.en.md) | [v3.1](v3.1.en.md) | **Summary**

# Summary: where the difference was

After four versions, my ranking by ear is: the first version, SDD, FreeChat.

## Why SDD beat FreeChat

Both sides used the same model. The most direct reason is that in v3.1 SDD switched to the right singing tool. It got there because it had me listen to samples along the way.

| | SDD | FreeChat |
| --- | --- | --- |
| Tool for singing new lyrics | Switched to YingMusic-Singer-Plus | Stayed with SoulX-Singer |
| How it was chosen | Two rounds of samples. Going by scores it wanted C; I picked B | Decided by its own scores, without having me listen |
| Before writing code | I reviewed the spec and found it compared by line, not by character | Went straight to code |

Without those two rounds of samples, SDD would have chosen C.

Some things were not fair:

- SDD had the lessons and FreeChat did not. I cannot separate what came from the lessons and what came from the process.
- Only SDD made samples.
- SDD used more time and more tokens.
- Each version was run only once.

## Why the first version still beat SDD

The last problem in v3.1 was phrase breaks, and neither side had asked how new and old lyrics correspond. While making the demo, I simply told them: the lyrics match one to one. Each side made one fix:

| Characters starting more than 0.3 s off the original, of 169 | Before | After |
| --- | --- | --- |
| SDD | 21 | 8 |
| FreeChat | 28 | 20 |
| First version | 5 | unchanged |

Had I said it earlier, or had they asked earlier, it would not have taken until then.

SDD's timing is now close to the first version's. The first version still sounds better. What remains is the approach:

| | First version | SDD |
| --- | --- | --- |
| How it sings | ACE-Step sings a lead first, which is then converted to the target voice | One tool sings directly |
| How much at a time | The lead is sung as a whole song, 9 times, picking one take per line | One short phrase at a time, then joined |
| Lines with problems | Checked by character and re-sung individually | Checked more coarsely; an extra sung syllable slipped through |

I think the biggest advantage is the ACE lead. It sings the whole song in one go, so it works out by itself how words connect and where to breathe. There was no controlled test of this; SDD would need the same lead to confirm it.

## The scoring program

The lesson of v3 was that machine scores and ears disagreed. Later I tried another way: compare each character with the character at the same position in the original. Tested against 23 pairs from my earlier blind listening:

| What is compared | Right, out of 23 pairs |
| --- | --- |
| How long each character is held | 20 |
| When it starts | 19 |
| The loudness curve | 14 |

Then SDD picked takes by length and start time, and I compared that blind with the old way of picking, on 6 clips: 2 better, 4 about the same. In both of the better ones, the old way had picked a take with an extra syllable.

So however well it picks, picking only removes mistakes. It does not make the voice better. All 23 pairs come from one song, so this is only a hint.

## Not done yet

- Give SDD an ACE lead and see whether the gap remains.
- Have FreeChat give me two rounds of samples too, and see whether its gap shrinks.
- Turn my blind choices into a test set and keep half of it unseen. Only let the machine experiment on its own once a score has passed on the unseen half.
