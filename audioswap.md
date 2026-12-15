# AudioSwap

**macOS utility** · Video editing prototype

I built AudioSwap around a small editing job. Replace the music in a video while keeping the picture unchanged. The interesting case is when a moment in the original recording, such as a few seconds of speech, still matters.

## Editing workflow

The prototype focuses on replacing or modifying a video’s soundtrack. The next interaction I’m refining is how to mark a time range where the original recording should remain audible, then return to the replacement track.

## Two different editing problems

| Task | Approach |
| --- | --- |
| Keep the original recording during a selected interval | Use explicit start and end times to control which track plays |
| Keep speech and ambient sounds while replacing music in the same interval | Explore source separation to isolate overlapping sounds |

AI-assisted source separation is a research direction. It is not currently a verified feature of the prototype.

## Export checks

I’m focusing on synchronization, transitions at the edges of a selected range and consistency between preview and exported audio.
