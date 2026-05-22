# Host Render Update: Internal Host Bus Plan

This document captures the current host-embedding direction for the `spatialroot-embedding` fork.

Repository:

```text
https://github.com/lucianpar/spatialroot-embedding
```

Working branch target:

```text
devel -> feature/host-render-backend
```

## Purpose

The goal is to make Spatial Root usable inside external host applications such as Unreal Engine, TouchDesigner, Unity, Max/MSP, and other immersive media environments.

The core requirement is simple:

> Separate Spatial Root's spatial rendering output from Spatial Root's system/hardware audio-device output.

Spatial Root should be able to render to an internal layout-sized bus, then expose that bus to a host application without opening a hardware audio device itself.

This allows a host application to own the final audio output path.

## Current Motivation

The `ue-root` Unreal integration needs Spatial Root-rendered audio to enter Unreal's audio system.

The desired Unreal path is:

```text
Spatial Root rendered PCM
    ↓
Unreal procedural source / generator
    ↓
Unreal Audio Bus or Submix
    ↓
Unreal Mixer
    ↓
Unreal-selected output device
```

The desired TouchDesigner path is:

```text
Spatial Root rendered PCM
    ↓
TouchDesigner CPlusPlus CHOP
    ↓
CHOP output channels
    ↓
Audio Device Out CHOP
```

Both paths require the same Spatial Root-side abstraction:

```text
host-readable rendered PCM
```

Therefore, the host-render work should be host-neutral. It should not add Unreal-specific or TouchDesigner-specific code to Spatial Root.

## Architectural Rule

Spatial Root should distinguish between:

```text
Spatial Root internal render bus
```

and:

```text
system / hardware audio device output
```

These are not the same thing.

The internal render bus is the layout-sized audio produced by Spatial Root's renderer. The system output layer is only one possible destination for that bus.

Conceptual model:

```text
ADM/LUSID scene
    ↓
Spatial Root renderer / DBAP
    ↓
internal render bus, layout-sized
    ↓
output sink
        ├── Hardware Device Output
        └── Internal Host Bus
```

This matches the broader Spatial Root design principle already needed for robust device/channel handling:

> The engine should render to a layout-sized internal bus regardless of hardware channel count. The output/device layer should map, truncate, ignore, or route channels according to the actual destination.

## Proposed Output Modes

Add the smallest possible output-mode concept.

Suggested names:

```cpp
enum class AudioOutputMode
{
    HardwareDevice,
    InternalHostBus
};
```

or:

```cpp
enum class OutputSinkType
{
    Device,
    InternalHostBus
};
```

Default behavior should remain `HardwareDevice`.

The new mode should be explicitly experimental.

## Internal Host Bus Meaning

`InternalHostBus` should not pretend to be a hardware device.

It means:

```text
Spatial Root renders audio internally.
Spatial Root does not open CoreAudio / WASAPI / JACK / ASIO.
A host application pulls rendered PCM blocks from Spatial Root.
The host application owns final audio output.
```

Avoid misleading terms such as:

- Unreal device
- virtual device
- fake device
- internal driver
- UE output

Preferred terms:

- Internal Host Bus
- Host Render Backend
- Host Audio Mode
- Host Buffer Output
- Output Sink
- Render Sink

## Preferred API Shape

Keep the API additive and small.

Suggested minimal API:

```cpp
struct HostBusConfig
{
    double sampleRate = 48000.0;
    int blockSize = 512;
    int outputChannels = 2;
    bool interleaved = true;
};

bool EngineSession::setAudioOutputMode(AudioOutputMode mode);

bool EngineSession::prepareInternalHostBus(const HostBusConfig& config);

int EngineSession::renderHostBlock(float* interleavedOutput,
                                   int numFrames,
                                   int numChannels);

void EngineSession::shutdownInternalHostBus();

int EngineSession::getRequiredOutputChannelCount() const;
```

If adding these methods directly to `EngineSession` is too invasive, create a small adapter such as:

```cpp
class HostRenderSession
{
public:
    bool prepare(EngineSession& session, const HostBusConfig& config);
    int render(float* interleavedOutput, int numFrames, int numChannels);
    void shutdown();
};
```

However, direct additive `EngineSession` methods are preferred if practical because the host integrations are meant to demonstrate the existing engine session API as the embedding boundary.

## Expected Host Flow

A host should be able to do:

```cpp
EngineSession session;

session.configureEngine(options);
session.loadScene(input);
session.applyLayout(layout);
session.configureRuntime(params);

session.setAudioOutputMode(AudioOutputMode::InternalHostBus);
session.prepareInternalHostBus({48000.0, 512, outputChannels});

while (hostAudioIsRunning)
{
    session.renderHostBlock(outputBuffer, frames, channels);
}

session.shutdownInternalHostBus();
session.shutdown();
```

The exact function names may differ depending on the current `EngineSession` API. The important point is the lifecycle:

1. Configure engine.
2. Load input.
3. Apply layout.
4. Configure runtime.
5. Select Internal Host Bus mode.
6. Prepare host bus.
7. Host repeatedly pulls audio blocks.
8. Shut down safely.

## Minimal Implementation Strategy

The goal is minimal functional change, not an engine rewrite.

### Step 1: Audit the Current Audio Path

Find the current device-owned audio callback path.

Document:

- where the audio callback starts;
- where rendered PCM is produced;
- whether output is interleaved or planar;
- where channel count is known;
- where sample rate and block size are configured;
- where pause/runtime params affect rendering;
- where streaming/file-reader buffers advance;
- where hardware-device mapping occurs.

Write findings to:

```text
docs/HOST_RENDER_BACKEND.md
```

### Step 2: Extract the Shared Render Function

Find the current function or callback body that fills the hardware output buffer.

Extract the inner render logic into a reusable internal function, for example:

```cpp
bool renderIntoBuffer(float* interleavedOutput,
                      int numFrames,
                      int numChannels);
```

or:

```cpp
bool renderIntoInternalBus(int numFrames);
bool copyInternalBusToInterleaved(float* output,
                                  int numFrames,
                                  int numChannels);
```

The existing hardware callback should then call this shared function.

Existing behavior should remain:

```text
Spatial Root renderer
    ↓
existing audio callback
    ↓
system hardware device
```

New behavior should become:

```text
Spatial Root renderer
    ↓
renderHostBlock(...)
    ↓
host-provided output buffer
```

### Step 3: Add Internal Host Bus Mode

Add the smallest output-mode switch needed to prevent conflicting behavior.

Rules:

- Default remains hardware/device output.
- `InternalHostBus` must not open a hardware audio device.
- Do not allow device-owned output and host-bus output to run at the same time.
- The mode should be visible in diagnostics/status if available.

Suggested guard:

```cpp
if (deviceOutputRunning && requestedMode == AudioOutputMode::InternalHostBus)
{
    setLastError("Cannot enable InternalHostBus while hardware device output is active.");
    return false;
}
```

### Step 4: Add Host Pull API

Expose a host-pull method:

```cpp
int renderHostBlock(float* output, int frames, int channels);
```

This method should:

- render the next block of audio;
- write interleaved float samples into the host buffer;
- return the number of frames rendered;
- zero-fill on error;
- zero-fill when paused, unless current engine semantics require otherwise;
- avoid disk I/O;
- avoid heavy allocation;
- avoid long locks;
- avoid logging from the audio thread except for guarded/debug-only paths.

### Step 5: Add a Smoke Test Before Unreal

Before wiring to `ue-root`, prove the host bus works in plain C++.

Suggested test:

```text
host_render_smoke_test
    load known ADM/LUSID input and layout
    prepare Internal Host Bus
    call renderHostBlock repeatedly
    verify no NaNs
    verify nonzero output when audio should be present
    optionally write output_host_render.wav
```

This test is more important than an Unreal test at first. If this cannot work, Unreal will not work.

### Step 6: Keep Existing Playback Working

The existing standalone Spatial Root build must still compile and run.

No changes should break:

- existing device-owned playback;
- existing GUI behavior;
- existing OSC behavior;
- existing ADM/LUSID ingest;
- existing layout format;
- existing DBAP behavior.

## Channel Count Behavior

Channel mismatch should be diagnostic, not fatal, in the first version.

Suggested behavior:

### Host Channels < Required Layout Channels

Render only the first `hostChannels`.

Set warning:

```text
Spatial Root layout requires N channels, host requested M. Rendering first M channels only.
```

### Host Channels > Required Layout Channels

Render all required layout channels.

Zero-fill extra host channels.

Set warning or diagnostic:

```text
Host requested M channels, Spatial Root layout produces N. Channels N..M are zero-filled.
```

### Diagnostics to Expose

Expose if possible:

- required layout channel count;
- host requested channel count;
- rendered channel count;
- truncated channel count;
- zero-filled channel count;
- output mode;
- sample rate;
- block size;
- last warning;
- last error.

## Threading and Realtime Rules

`renderHostBlock()` may be called by a host audio thread.

It should not:

- read from disk synchronously;
- allocate large buffers every call;
- block on UI or main-thread work;
- take long locks;
- throw exceptions;
- print/log continuously;
- mutate global state unnecessarily.

If the current Spatial Root callback already consumes prefilled streaming buffers, preserve that model.

The host-render function should act like the existing realtime callback as much as possible.

## What Not to Change

Do not change:

- ADM/BW64 ingest behavior;
- LUSID schema;
- layout JSON format;
- DBAP math;
- runtime parameter ranges;
- GUI behavior;
- OSC behavior;
- standalone playback semantics;
- Windows device-output fixes;
- existing hardware output behavior.

Only change what is necessary to:

1. separate render bus from hardware device output;
2. add an internal host bus mode;
3. let a host pull rendered blocks.

## Why This Helps Unreal

`ue-root` can then do:

```text
Unreal procedural source / generator
    calls EngineSession::renderHostBlock(...)
        ↓
receives Spatial Root interleaved PCM
        ↓
routes to UE Audio Bus or Submix
        ↓
UE Mixer
        ↓
UE-selected device output
```

This makes Unreal responsible for the final output path without requiring Spatial Root to know anything about Unreal.

## Why This Helps TouchDesigner

`td-root` can then do:

```text
TouchDesigner CPlusPlus CHOP
    calls EngineSession::renderHostBlock(...)
        ↓
outputs one CHOP channel per Spatial Root channel
        ↓
Audio Device Out CHOP
```

This makes the same host-render API usable in a visual programming environment.

## Why This Matters for the AES Paper

The host integration work reveals a core architecture requirement:

> Embedding a spatial audio runtime in immersive media hosts requires separating layout-aware rendering from hardware-device ownership.

This is a useful paper finding because it distinguishes:

```text
standalone playback
```

from:

```text
host-native immersive media integration
```

Suggested paper language:

> The Unreal integration study showed that process-level embedding is not sufficient for host-native deployment. A host must be able to own the final audio device while Spatial Root supplies rendered multichannel PCM. This motivated an experimental Internal Host Bus mode that separates Spatial Root's layout-aware render bus from its hardware output layer. The same abstraction supports game-engine integration through Unreal procedural sources and visual-programming integration through TouchDesigner CHOP channels.

## Minimal Agent Prompt

Use this prompt for the implementation agent:

```text
We are working in https://github.com/lucianpar/spatialroot-embedding.

Start from branch devel and create:

feature/host-render-backend

Goal:
Make the smallest functional change that allows external hosts to pull rendered PCM blocks from Spatial Root without Spatial Root opening a hardware audio device.

Do not redesign Spatial Root.

Do not add Unreal or TouchDesigner dependencies.

Core architecture:
Spatial Root should render to an internal layout-sized render bus. The output layer should choose whether that bus goes to a hardware device or to an Internal Host Bus.

Tasks:
1. Audit the current realtime audio callback and output path.
2. Identify where final rendered PCM exists before hardware device output.
3. Document findings in docs/HOST_RENDER_BACKEND.md.
4. Add a minimal output mode concept:
   - HardwareDevice
   - InternalHostBus
5. Keep HardwareDevice as the default.
6. Ensure InternalHostBus does not open a hardware device.
7. Prevent simultaneous hardware-device output and host-bus output.
8. Extract the current render-to-output-buffer logic into a shared function if possible.
9. Add a minimal host-pull API:
   - HostBusConfig
   - prepareInternalHostBus(...)
   - renderHostBlock(float* output, int frames, int channels)
   - shutdownInternalHostBus()
   - getRequiredOutputChannelCount()
10. Add a C++ smoke test if practical:
    - load known input/layout
    - prepare host bus
    - render repeated blocks
    - verify no NaNs
    - verify nonzero output when expected
    - optionally write a WAV
11. Confirm existing standalone playback still builds.

Constraints:
- Do not change ADM/BW64 ingest.
- Do not change LUSID.
- Do not change layout format.
- Do not change DBAP math.
- Do not change runtime parameter ranges.
- Do not break GUI/OSC/standalone playback.
- Do not add host-specific code.

Behavior:
- renderHostBlock should zero-fill on error.
- renderHostBlock should zero-fill extra host channels.
- renderHostBlock should truncate extra Spatial Root channels if host requested fewer channels, with warning.
- renderHostBlock should avoid disk I/O, heavy allocation, and long locks.

End state:
Minimum success is a clear audit and API proposal.
Useful success is a compiling Internal Host Bus API.
Strong success is a host-render smoke test producing valid PCM without opening a hardware device.
```

## Open Questions for the Implementation Agent

The agent should answer:

- Where is the current audio callback?
- Where does the rendered bus exist?
- Is the rendered output currently interleaved or planar?
- Is the internal bus layout-sized already?
- Is hardware-device mapping already separated from render-bus generation?
- Can the existing streaming code advance without a hardware callback?
- What starts/stops the loader thread?
- What should pause render: silence or hold last transport position?
- What is the safest shutdown order?
- Does the current API already expose output channel count?
- What minimal addition gives hosts enough information?

## Summary

The right minimal path is:

```text
1. Formalize the existing internal render bus vs system output split.
2. Add Internal Host Bus as an output mode.
3. Let hosts pull rendered blocks from that bus.
4. Keep hardware-device playback as the default path.
5. Avoid host-specific dependencies.
6. Preserve existing Spatial Root behavior.
```

This gives `ue-root`, future `td-root`, and future Unity/Max integrations the same underlying embedding surface.
