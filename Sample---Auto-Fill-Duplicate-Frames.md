## Duplicate Frames Auto-Filled With Interpolated Replacements

<a href="https://www.youtube.com/shorts/s07ZEUyEV_U"><img src="https://github.com/jhogsett/EMA-VFI-WebUI/assets/825994/725786bf-3817-46df-9c3b-bf74e10d3b19" width="225"></a>

https://www.youtube.com/shorts/s07ZEUyEV_U (YouTube)

## What To See
* TOP - Duplicate frames cause jerky slow motion when using [[Video Inflation]] 
* BOTTOM - [[Auto-Fill Duplicate Frames]] feature replaces duplicates with interpolated frames

## Why this works
* [[Video Inflation]] inserts new frames between each pair of frames to create _artificial slow-motion_
* When a pair of _duplicate_ frames are inflated, more duplicates of the frame pair are produced
* The series of duplicate frames causes the motion to freeze and appear _jerky_
* [[Auto-Fill Duplicate Frames]] replaces duplicate frames with interpolated properly-timed replacements
* When the deduplicated frameset is inflated, the jerky motion is gone

