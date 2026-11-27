# Choreography is compiled by a separate Python tool, not by the engine

A Python compiler turns the Drum Track, Tempo and Mapping File (TOML) into one pk3 holding the Stage (a UDMF map) and the Choreography; the GZDoom fork only plays that back, with a ZScript runtime and a minimal C++ patch for the audio clock. One wrapper command compiles and launches so it still feels like a single step, and the Mapping Editor's local server calls the same compiler for previews. This keeps MIDI parsing and level generation out of the engine, and the outputs can be opened in a map editor, diffed between runs, and snapshot-tested.

## Considered Options

- **Compile in ZScript at map load**: no external tool, but MIDI parsing over `String.ByteAt`, and ZScript cannot create level geometry, so the Stage would still need generating elsewhere.
- **TypeScript compiler shared with the Mapping Editor**: live previews in the browser for free, at the cost of a Node dependency for the command line.
