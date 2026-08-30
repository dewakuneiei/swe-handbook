# Intra-Frame vs Inter-Frame Video Codecs: Why File Size Changes So Much

> Topic: video encoding · ffmpeg · codecs
> Level: every developer who touches video should know this

## The problem

You convert (transcode) a video for editing. The source file is small —
maybe 800–900 MB. The new file is huge — 8 to 10 GB, or even more. The
resolution did not change. The frame rate did not change. So why is the
file so big?

## The reason: two kinds of video codec

**Inter-frame codecs** (H.264, H.265, AV1) save space by comparing each
frame to the frames before and after it. Most of a frame does not change
much from one moment to the next, so the codec only stores the *difference*.
This makes files small. Almost every video you download or stream uses
one of these.

**Intra-frame codecs** (DNxHR, ProRes, Ut Video, FFV1) do not compare
frames at all. Every single frame is saved as a full, complete image, on
its own. Nothing is shared between frames. This makes files much bigger —
often 8 to 15 times bigger than an inter-frame file of the same video.

Audio adds to this too. **Lossy audio** (AAC, MP3) is compressed and small.
**Lossless audio** (PCM, FLAC) is not compressed and can be several times
bigger — even when the video codec does not change at all.

## Why editing software prefers intra-frame codecs

This size difference is not a mistake. It is a trade-off, made on purpose.

- **Instant scrubbing.** With intra-frame video, an editor can jump to any
  frame instantly, because that frame does not need any other frame to be
  decoded first. With inter-frame video, the software often has to decode
  a whole group of frames (called a GOP) just to show you one frame in the
  middle of it. That makes moving through the timeline feel slow or jumpy.
- **Decoder compatibility.** Some professional tools do not include
  decoders for every codec, usually for licensing reasons. For example,
  the free version of DaVinci Resolve on Linux has no H.264/H.265 decoder
  and no AAC decoder built in. Converting footage to an intra-frame format
  like DNxHR or ProRes is a common way around that.

In short: intra-frame formats trade **file size** for **editing speed**.
They are made to be edited, not to be the final file you share with
someone else.

## Choosing the right codec for the job

| Your goal | Codec family to use | Result |
| --- | --- | --- |
| Edit smoothly, but you don't want a huge file | Inter-frame at high quality (e.g. H.265, "High" or "Balanced" quality) | Bigger than a normal delivery file, but far smaller than intra-frame. Scrubbing is a bit slower. |
| Share, upload, or stream the video — no editing | H.264, H.265, or AV1 at normal quality | Smallest file, good compatibility |
| Fast, smooth editing, but a smaller file than full intra-frame | Intra-frame at a lower quality tier (e.g. DNxHR "SQ" instead of "HQ") | About 30–40% smaller, still edits smoothly |

## How to check what a tool is actually doing

Many conversion tools let you see the real command they run underneath
(often ffmpeg), sometimes under a setting called "Advanced" or "Show
command". Reading that command tells you exactly which codec, profile, and
audio format is being used — and instantly explains why the output file is
the size it is.

## The general rule to remember

- **Intra-frame** (DNxHR, ProRes, Ut Video, FFV1) = big files, fast editing.
  This is called a *mezzanine* or *editing* format.
- **Inter-frame** (H.264, H.265, AV1) = small files, slower to scrub. This
  is called a *delivery* format.
- The **audio codec** matters too. Lossless audio alone can multiply the
  file size, even with the same video codec.

## Further reading

- [FFmpeg codec documentation](https://ffmpeg.org/ffmpeg-codecs.html)
- [Wikipedia: Intra-frame coding](https://en.wikipedia.org/wiki/Intra-frame_coding)
- [Wikipedia: Group of pictures (GOP)](https://en.wikipedia.org/wiki/Group_of_pictures)
