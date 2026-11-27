# Build on a GZDoom fork rather than porting id's original source

MIDI-DOOM is a `midi-doom` branch of zdoom/gzdoom, using its macOS build and the Ultimate DOOM IWAD for assets. An earlier plan ported id's 1997 `linuxdoom-1.10` to SDL2 so the timing loop stayed small and ours. GZDoom replaces that plan: it already runs on macOS/arm64, has ZScript for gameplay logic, builds nodes for UDMF maps, and streams WAV music, so we only have to change the engine where a hook is missing.

## Considered Options

- **Port linuxdoom-1.10 to SDL2**: tiny, fully owned timing loop, but X11/32-bit/sndserv porting work before any MIDI-DOOM feature exists.
