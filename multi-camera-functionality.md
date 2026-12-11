# Multi‑Camera Imaging Feature

## Overview

The **Multi‑Camera** feature adds a new *slot* that allows a user (or a sequence) to trigger an exposure on **several independent physical cameras simultaneously**.  The shot is taken with the same exposure time and dithering (if enabled).  The resulting frames are stored as individual frames in a *multi‑camera* collection.

Key goals:

1. **Same trigger for all cameras** – a single sequence item or API call starts all cameras at once.
2. **Independent physical devices** – each camera can be any supported device (SDK/INDI/Alpaca) and may have its own driver, but they are grouped under the same *multi‑camera* slot.
3. **Preserve existing behaviour** – imaging, guide and secondary slots continue to work unchanged; the new slot is orthogonal.
4. **Headless friendly** – no WPF views required; UI can be provided by Touch‑N‑Stars via API routes.
5. **Graceful fall‑back** – if a camera cannot be started or times out, the whole multi‑camera capture fails (or can be configured to ignore a subset).  The design supports both modes but defaults to fail‑fast for safety.

## Existing Architecture Snapshot

| Component | Where it lives | What it does |
|-----------|-----------------|--------------|
| `ICamera` / `CameraMediator` | `NINA.Equipment` | Low‑level device wrapper; exposes `Connect`, `Disconnect`, `Capture`, `Info`, etc.
| `CameraClaims` | `NINA.Equipment.Utility` | Ensures a physical camera is not opened by two slots simultaneously.
| `ICameraMediator.TryRegisterCaptureBlock(object)` | `IGuideCameraMediator` (and `CameraMediator`) | Prevents concurrent exposures on the same device.
| Sequence items (`Exposure`, `TakeImage`) | `NINA.Sequencer.Entities` | Trigger camera exposure; may be reused for any slot via `ICameraMediator`.
| API routes (`/equipment/camera/...`) | `ninaAPI` plugin | Exposes camera operations over HTTP/WebSocket.

The Multi‑Camera feature will sit parallel to these components, introducing a new mediator that aggregates several `ICamera` instances and exposes the same surface as a single camera.

## Proposed Design Components

### 1. Profile Settings

* **Profile type** – `MultiCameraSettings` (one per slot instance).  Stored under `IProfile.MultiCameraSettings`.  Contains an ordered list of *camera definitions*: each has
  - `DeviceId` (string) – unique identifier used by the underlying provider.
  - `DriverType` – SDK/INDI/Alpaca etc.
  - `ConnectionParams` – driver‑specific parameters (e.g. serial port, INDI device name).
  - Per‑camera settings for gain, offset, binning and cooler settings.  These are stored under `IProfile.MultiCameraSettings` as well, but each camera has its own set of values. – each camera defines its own values; there is no shared default at the slot level.

* **Profile service** – `MultiCameraProfileService : IProfileService`.  Works like `GuideCameraProfileService` but returns a *list* of camera settings for the slot while delegating everything else to the real profile.

### 2. Mediator

* **Interface** – `IMultiCameraMediator : ICameraMediator`.  Adds:
  - `Task<IList<ICamera>> GetCamerasAsync()` – returns all active physical cameras.
  - `Task<bool> TryRegisterCaptureBlock(object consumer)` – ensures no other consumer is capturing any of the grouped cameras.

* **Implementation** – `MultiCameraMediator : CameraMediator, IMultiCameraMediator`.  Internally holds a list of `ICamera` instances created from the profile service.  Delegates all `ICamera` methods to each camera but aggregates results:
  - `Capture()` triggers an exposure on *all* cameras and waits for all to finish.
  - `Info()` returns aggregated metadata (e.g., a list of `CameraInfo`).

### 3. Provider Layer

* **Provider wrapper** – `MultiCameraEquipmentProvider : IEquipmentProvider<ICamera>`.  When the plugin system composes providers, this wrapper creates one `ICamera` per defined device in the profile and exposes them as a *single* provider for the slot.

* **Claim coordination** – Uses `CameraClaims` to ensure each physical camera is claimed only once.  If any camera fails to claim, the whole initialization aborts.

### 4. Sequence Integration

* The existing `Exposure` entity already accepts an `ICameraMediator`.  By importing `IMultiCameraMediator`, a sequence can use the same `TakeImage` item for all cameras in the slot.

* A new optional **Multi‑Camera Exposure** entity (`MultiExposure`) could be added to expose more advanced options (e.g., per‑camera overrides, staggered starts).  For now, the generic `Exposure` suffices because the mediator handles the grouping.

### 5. API Surface (optional)

* New route prefix: `/equipment/multicam/...`
  - `connect`, `disconnect`, `info`, `capture` (returns array of frames).
  - WebSocket events: `MULTICAM-CONNECTED`, `MULTICAM-DISCONNECTED`, `MULTICAM-CAPTURE-STARTED`, `MULTICAM-CAPTURE-ENDED`.

* The API will simply call the mediator’s methods; no additional logic is required on the backend.

### 6. UI / Touch‑N‑Stars Integration

* Touch‑N‑Stars can expose a *Multi‑Camera* tab with a device chooser that lists all devices configured in the profile.
* A simple toggle (e.g., “Synchronise exposures”) determines whether to use fail‑fast or ignore failed cameras.

## Implementation Steps and Code Skeletons

Below is a practical guide that can be followed when turning the design into code.  The snippets are simplified; refer to existing components for patterns.

### 1. Profile Service

Create `MultiCameraProfileService.cs` in `NINA.Profile`:
```csharp
public class MultiCameraProfileService : IProfileService {
    private readonly IProfileService _inner;
    public MultiCameraProfileService(IProfileService inner) => _inner = inner;

    public IProfile ActiveProfile => new MultiCameraProfileView(() => _inner.ActiveProfile);
    // delegate all other members to _inner ...
}
```
`MultiCameraProfileView` implements `IProfile`, overriding only the `CameraSettings` property to return a per‑camera collection.

### 2. Mediator

**Interface** in `NINA.Equipment.Interfaces.Mediator`:
```csharp
public interface IMultiCameraMediator : ICameraMediator {
    Task<IList<ICamera>> GetCamerasAsync();
}
```
**Implementation** in `NINA.WPF.Base/Mediator/`:
```csharp
public class MultiCameraMediator : CameraMediator, IMultiCameraMediator {
    private readonly IList<ICamera> _cameras;

    public MultiCameraMediator(IEnumerable<ICamera> cameras) => _cameras = cameras.ToList();

    public Task<IList<ICamera>> GetCamerasAsync() => Task.FromResult(_cameras);

    public override async Task<CameraInfo[]> InfoAsync() {
        var infos = await Task.WhenAll(_cameras.Select(c => c.InfoAsync()));
        return infos;
    }

    public override async Task<Frame> CaptureAsync(CaptureSettings settings) {
        // trigger all in parallel, aggregate frames
        var captures = _cameras.Select(cam => cam.CaptureAsync(settings));
        var results = await Task.WhenAll(captures);
        return new MultiCameraFrame(results); // custom frame type holding array
    }
}
```
Implement `MultiCameraFrame` to expose an array of frames.

### 3. Provider Wrapper

Create `MultiCameraEquipmentProvider.cs` in `NINA.WPF.Base/Providers`:
```csharp
public class MultiCameraEquipmentProvider : IEquipmentProvider<ICamera> {
    private readonly IEnumerable<CameraDefinition> _defs;
    public string Name => "Multi‑Camera Slot";

    public IList<ICamera> GetEquipment() {
        var list = new List<ICamera>();
        foreach (var d in _defs) {
            var cam = CameraFactory.Create(d); // build using existing SDK/INDI logic
            if (!CameraClaims.TryClaim(cam)) throw new InvalidOperationException("Camera already claimed");
            list.Add(cam);
        }
        return list;
    }
}
```
`CameraFactory.Create` is a helper that uses the device id, driver type and connection params to instantiate an `ICamera`.

### 4. DI Registration

In `NINA/Utility/IoCBindings.cs` add:
```csharp
services.AddSingleton<IMultiCameraMediator>(provider => {
    var defs = provider.GetRequiredService<MultiCameraProfileService>().ActiveProfile.MultiCameraSettings;
    var cameras = defs.Select(d => CameraFactory.Create(d)).ToList();
    return new MultiCameraMediator(cameras);
});
```
Also register `MultiCameraEquipmentProvider` in the same container.

### 5. Sequence Integration

No changes to existing `Exposure` are required: import `IMultiCameraMediator` via constructor injection in a plugin or view model, then pass it to `Exposure`. The mediator’s overridden `CaptureAsync` will handle all cameras.

### 6. API Routes (optional)

Add a new route group in the `ninaAPI` plugin:
```csharp
[Route("/equipment/multicam")] public class MultiCamController : ControllerBase {
    private readonly IMultiCameraMediator _mediator;
    public MultiCamController(IMultiCameraMediator mediator) => _mediator = mediator;

    [HttpPost("capture")]
    public async Task<IActionResult> Capture([FromBody]CaptureSettings s){
        var frame = await _mediator.CaptureAsync(s);
        return Ok(frame.ToJson()); // serialize array of frames
    }
}
```
Emit WebSocket events `MULTICAM-CAPTURE-STARTED/ENDED` from the mediator.

### 7. Error Handling & Unit Tests

* **Claim failures** – throw a descriptive exception; unit test that two mediators cannot claim the same device.
* **Capture timeouts** – wrap each capture in `Task.WhenAny(timeout)` and fail the whole operation if any fails.
* Write tests under `NINA.Test` to verify:
  - Mediator aggregates frames correctly.
  - Claim logic blocks duplicate connections.
  - API route returns array of frames.

## Summary

Implementing a multi‑camera slot follows the same patterns used for the existing guide camera: per‑slot profile view, mediator that aggregates `ICamera` instances, provider wrapper to expose them as one device, DI registration, and optional API routes.  The added code keeps the rest of the system untouched and preserves the headless nature of pins.

---
```

1. **Configuration** – User adds a Multi‑Camera slot via settings; selects physical devices and optional overrides.
2. **Startup** – `MultiCameraMediator` is instantiated by DI (`NINA/Utility/IoCBindings.cs`).  It creates each `ICamera`, claims them, and registers the mediator as an exported value for plugins.
3. **Sequence Trigger** – Sequence item `TakeImage` imports `IMultiCameraMediator`.  When executed:
   * `TryRegisterCaptureBlock` is called to lock all cameras.
   * `Capture()` is invoked on each camera in parallel.
   * The mediator waits until all tasks finish or a timeout occurs.
   * Frames are returned as an array; the sequence can then process them (e.g., save, analyze).
4. **Disconnect** – On shutdown or manual disconnect, each physical camera is released and claims are freed.

## Edge Cases & Error Handling

| Scenario | Behavior |
|----------|----------|
| One camera fails to connect | Initialization aborts; user notified via UI/WebSocket.
| Capture timeout on one camera | Entire capture fails (fail‑fast).  Optional config can allow partial success.
| Two Multi‑Camera slots claim the same physical device | `CameraClaims` prevents this; second slot cannot initialise.
| Guide or Imaging camera tries to use a camera already in a Multi‑Camera slot | Same claim mechanism blocks; user must reconfigure.

## Future Extensions

- **Hardware sync** – If cameras support external trigger lines, the mediator could generate a single hardware pulse to all devices.  The design is agnostic to this and can fall back to software triggers.
- **Per‑camera exposure parameters** – A future `MultiExposure` entity may expose per‑camera overrides while still using the same trigger.
- **Dynamic slot creation** – Users could add/remove multi‑camera slots at runtime via API; profile service would persist changes.

## References

* `NINA.Equipment.Interfaces.Mediator.ICameraMediator`
* `NINA.Equipment.Utility.CameraClaims`
* `NINA.Profile/GuideCameraProfileService.cs` (pattern for per‑slot profile view)
* `NINA.Sequencer.Entities.Exposure`
* `NINA.WPF.Base/ViewModel/Equipment/Camera/CameraVM.cs`
* `ninaAPI` plugin – existing `/equipment/camera/...` routes

---

This document is a design specification.  The next steps would be to:
1. Prototype the mediator and provider wrapper.
2. Add unit tests for capture aggregation and claim handling.
3. Integrate with the sequence engine and API routes.
4. Update UI (Touch‑N‑Stars) to expose configuration.
