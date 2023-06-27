## Frame Cleansing and Image Stabilization through Video Frame Interpolation

<a href="https://www.youtube.com/shorts/lKtY2CHqA98"><img src="https://github.com/jhogsett/EMA-VFI-WebUI/assets/825994/6d2c8b95-187f-46c1-bbe9-b2fd1ded9c33" width="225"></a>

https://www.youtube.com/shorts/lKtY2CHqA98 (YouTube)

#### What To See
* 

30 seconds of heavily soiled, massively reduplicated and badly mishandled 8mm film from the 1970s

Top Image: Original Frames
Bottom Image: Resynthesized Frames

Notice how:
- The original image has lots of dust from years of mishandling and reduplication, along with a very shaky picture
- The resynthesized frames are much cleaner and appear image-stabilized

Resynthesis is the process of creating all new frames from a video by using Video Frame Interpolation to reconstruct them from adjacent images. For example, given three frames, to create frame #2, the content of frames #1 and #3 are fed to the VFI engine, which creates a likely middle frame. Then the same process is repeated for all frames.

Why this works:
- VFI ignores small features that don't exist in both frames
- The video appears more stable because the VFI process dampens the  positional noise present in the discarded original frame (handheld camera and reduplication shakiness)