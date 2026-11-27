# Precomputed choreography with forced outcomes, not simulated gameplay

Sync must be exact, but DOOM's monster AI, hitscan and random number generator decide on their own when things die. So the whole timeline of actions is computed before playback and each action is forced at its scheduled tic; the simulation still runs, but only for looks (aiming at the victim, blood, sounds). A future reader shouldn't "fix" this by letting real shots do the killing.
