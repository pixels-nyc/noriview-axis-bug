# nori-view axis_discrete timestamp bug — scroll dead in terminal/tmux on viewed Z-axis slot

## Symptom
- Viewing Z-axis slot 1 via `nori-view` (nested-full, fullscreen on host).
- Wheel-scroll works in Chromium inside the slot.
- Wheel-scroll does NOT work in terminal panes (Alacritty over tmux, `mouse on` confirmed) in the same slot.
- Host-side (slot 0) scroll unaffected.

## Root cause
`nori-view` replays discrete wheel-clicks into the slot with a hardcoded Wayland timestamp `0`:

```rust
// nori-view/src/main.rs, pointer replay loop (~line 2821)
PointerEvent::AxisDiscrete { axis, value, discrete } => {
    vp.axis_discrete(0, axis, value, discrete);   // <-- BUG: time = 0
}
```

Slot side (`nori/src/protocols/virtual_pointer.rs`):

```rust
zwlr_virtual_pointer_v1::Request::AxisDiscrete { time, axis, value, discrete } => {
    ...
    pointer.mutate_axis_frame(Some(time), |frame| {
        frame.value(axis, value).v120(axis, discrete.saturating_mul(120))
    });
}
```

`mutate_axis_frame` stamps the whole axis frame with the request time:

```rust
fn mutate_axis_frame(&self, time: Option<u32>, f: impl FnOnce(AxisFrame) -> AxisFrame) {
    let mut frame = self.data().axis_frame.lock().unwrap();
    *frame = frame
        .or(time.map(InputTime::from_millis).map(AxisFrame::new))
        .map(f);
}
```

So every discrete scroll frame arrives with time = 0 (session boot), while the
companion `Axis` request carries the real host timestamp. Terminals that
validate event freshness against the discrete timestamp drop the stale click;
Chromium tolerates it and scrolls. Net effect: Chromium scrolls, tmux panes don't.

Contributing detail: the viewer captures the axis *value* alongside the
discrete click (`last_axis_value[idx]`) but drops the axis *time*; only the
time is lost. Host `wl_pointer::AxisDiscrete` genuinely has no time field, so
the viewer must carry over the time from its paired `Axis` event.

## Fix (nori-view/src/main.rs)
1. Add `time` to the queued event (~line 539):

```rust
AxisDiscrete { time: u32, axis: wl_pointer::Axis, value: f64, discrete: i32 },
```

2. Track last axis time per axis (next to `last_axis_value`, lines ~302 / ~2421 / ~3215):

```rust
last_axis_time: [u32; 2],
```

init `last_axis_time: [0; 2],` in both state constructors; set in the `Axis`
handler (~line 1317) and pass through in the `AxisDiscrete` handler (~line 1330):

```rust
state.last_axis_time[idx] = time;
...
let time = state.last_axis_time[idx];
state.pointer_events.push(PointerEvent::AxisDiscrete { time, axis, value, discrete });
```

3. Replay with the real stamp (~line 2821):

```rust
PointerEvent::AxisDiscrete { time, axis, value, discrete } => {
    vp.axis_discrete(time, axis, value, discrete);
}
```

Then: `cargo build --release -p nori-view`, install to `~/.local/bin/nori-view`,
re-attach the slot view, wheel-scroll tmux panes to verify.

## References
- Viewer capture: `nori-view/src/main.rs` `wl_pointer::Event::Axis` / `AxisDiscrete` handlers (~lines 1314-1336)
- Viewer replay: `nori-view/src/main.rs` pointer replay loop (~lines 2794-2831)
- Slot protocol: `nori/src/protocols/virtual_pointer.rs` `AxisDiscrete` arm (~line 500), `mutate_axis_frame` (~line 69)
- Slot consumer: `nori/src/handlers/mod.rs` `on_virtual_pointer_axis` (~line 706) -> `nori/src/input/mod.rs` `on_pointer_axis` (~line 3396), wheel path uses `amount_v120` from discrete clicks
- Protocol: `zwlr_virtual_pointer_v1::axis_discrete(time, axis, value, discrete)`
