# Backing audio is the master clock

Game tics are derived from the backing audio's playback position, not from the system timer, so the picture can never drift from the sound. Each hit is rounded to the nearest 35 Hz tic from its absolute song time (never accumulated), which bounds the error to about ±14 ms; if that proves too loose, the fix is offline video rendering, not a faster tic rate.
