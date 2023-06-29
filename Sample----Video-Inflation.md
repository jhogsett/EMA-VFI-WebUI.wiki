## Video Inflated 32X for Artificial Slow Motion

<a href="https://youtu.be/rOiALIN805w"><img src="https://github.com/jhogsett/EMA-VFI-WebUI/assets/825994/c2111724-f906-4e1f-aca3-98ad2f788d5f" width="450"></a>

https://youtu.be/rOiALIN805w (YouTube)

_Note: This demo was created with the predecessor application [VFIFormer-WebUI](https://github.com/jhogsett/VFIformer-WebUI)_ 

## What To See
* TOP - Duplicate frames cause jerky slow motion when using [[Video Inflation]] 
* BOTTOM - [[Auto-Fill Duplicate Frames]] feature replaces duplicates with interpolated frames

## Why this works
* [[Video Inflation]] inserts new frames between each pair of frames to create _artificial slow-motion_
* When a pair of _duplicate_ frames are inflated, more duplicates of the frame pair are produced
* The series of duplicate frames causes the motion to freeze and appear _jerky_
* [[Auto-Fill Duplicate Frames]] replaces duplicate frames with interpolated properly-timed replacements
* When the deduplicated frameset is inflated, the jerky motion is gone








| [Demo of 32X Video Inflation with marked original frames]() |
|:--:|
| Example - Video Inflation (YouTube) |
