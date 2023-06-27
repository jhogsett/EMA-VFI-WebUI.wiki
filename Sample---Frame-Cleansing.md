## Frame Cleansing and Image Stabilization through Video Frame Interpolation

30 seconds of heavily soiled, massively reduplicated and badly mishandled 8mm film from the 1970s

<a href="https://www.youtube.com/shorts/lKtY2CHqA98"><img src="https://github.com/jhogsett/EMA-VFI-WebUI/assets/825994/6d2c8b95-187f-46c1-bbe9-b2fd1ded9c33" width="225"></a>

https://www.youtube.com/shorts/lKtY2CHqA98 (YouTube)

## What To See
* TOP - Original image has lots of dust from years of mishandling and reduplication, along with a very shaky picture from the duplication process
* BOTTOM - Cleansed image is much cleaner and image-stabilized after using [[Resynthesize Video]]

Top Image: Original Frames
Bottom Image: Resynthesized Frames

_Resynthesis_ is the process of creating all new frames from a video by using _Video Frame Interpolation_ to reconstruct them from adjacent images. For example, given three frames, to create frame #2, the content of frames #1 and #3 are fed to the VFI engine, which creates a _likely_ middle frame. Then the same process is repeated for all frames.

## Why this works:
- VFI ignores small features that don't exist in both frames
- The video appears more stable because the VFI process dampens the positional noise present in the discarded original frame (handheld camera and reduplication shakiness)