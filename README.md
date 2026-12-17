# Sprint timer

Phone web app that times a sprint live from the phone camera, or from a video file.

Open: https://bipinkumaryadav.github.io/sprint-timer/ (Chrome on Android or Safari on iPhone), then
"Add to Home screen" so it opens like an app.

## Setup at the track
1. Put the phone on a stand (or a bag) at the finish line, facing back up the track toward the start. Landscape or portrait both work.
2. Tap **Start camera** and allow the camera and microphone.
3. **Draw finish line**: tap the two ends of the finish line across your lane only.
4. Pick how the clock starts:
   - **Gun or clap sound**: enter the distance from the phone to the start; the sound delay (distance / 343 m/s) is removed.
   - **My first movement**: draw a tight box around yourself in the set position.
   - **Sound + reaction time**: starts on the gun and also shows your reaction time (needs the start box).
   - **Tap GO**: someone taps GO on the phone.
5. Tap **Arm**, go to the start, run. The clock stops when you cross the line.
6. Check the start and finish frames under **Check the frames**; step a frame and tap **Use this frame** if needed.
7. **Save video with timer** saves the run with the running clock, GO, FINISH and your time drawn in. **Share / save to gallery** appears on phones that support it. **Save raw video** saves the plain camera recording.

Zoom: pinch the camera view or use + and −, drag with one finger to move. Zoom only changes what you see.

## Distance and the 100 m mark (optional)
Tap 2 points on the left lane line and 2 on the right lane line, then enter the distance from the phone to the finish line.
The camera view then shows 20 m marks and a yellow **100 m** line, and the result shows your estimated distance and speed.
With the phone this low and this far, the far end is only a few pixels tall, so this is rough. For a much better estimate,
place a cone or bag at a known distance (for example 30 or 50 m) before the finish, tap **Tap marker**, and enter that distance.

## Accuracy
- Frame rate limits the finish: 30 fps = about 0.03 s per frame, 60 fps = 0.017 s.
- Sound start: about 0.05 s.
- Strong shadows are filtered out, but check the finish frame.

All processing runs on the phone. Settings and the list of runs are stored in the browser only.

## Third-party
`mediabunny.min.mjs` is [Mediabunny](https://github.com/Vanilagy/mediabunny) 1.66.2 (MPL-2.0), used to turn the phone recording into a normal MP4 before saving.
