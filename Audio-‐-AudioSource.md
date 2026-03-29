# [Engine::Components::AudioSource](https://github.com/rubyrpg/ruby_rpg/blob/master/lib/engine/components/audio_source.rb)

Plays positional audio from a location in the scene.

```ruby
Engine::Components::AudioSource.create(
  clip_path: "assets/sounds/explosion.wav",
  radius: 1000
)
```

## Attributes

| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `clip_path` | String | - | Path to audio file |
| `radius` | Float | `1000` | Distance at which sound is silent |

## Methods

### `play`
Start playing the sound.

### `stop`
Stop playing.

### `pause`
Pause playback.

### `resume`
Resume after pause.

### `volume=(value)`
Set volume (0.0 to 1.0).

### `pitch=(value)`
Set playback pitch (1.0 = normal, 2.0 = octave up, 0.5 = octave down).

### `looping=(bool)`
Enable or disable looping.

### `duration`
Returns the clip length in seconds.

### `set_reverb(enabled: true, room_size: 0.5, damping: 0.3, wet: 0.3, dry: 1.0)`
Configure reverb effect.

| Parameter | Description |
|-----------|-------------|
| `enabled` | Toggle reverb on/off |
| `room_size` | Size of simulated room (0.0 - 1.0) |
| `damping` | High frequency absorption (0.0 - 1.0) |
| `wet` | Reverb signal volume |
| `dry` | Original signal volume |

### `add_delay_tap(time_ms:, volume:)`
Add an echo/delay effect. Returns a `DelayTap` object.

```ruby
tap = audio.add_delay_tap(time_ms: 200, volume: 0.7)
tap.time_ms = 300   # adjust delay
tap.volume = 0.5    # adjust volume
tap.remove          # remove the tap
```

## Example

```ruby
def start
  @audio = game_object.component(Engine::Components::AudioSource)
end

def update(delta_time)
  if Input.key_down?(Engine::Input::KEY_SPACE)
    @audio.play
    @audio.looping = true
    @audio.set_reverb(room_size: 0.8, wet: 0.5)
  end
end
```

## Notes

- Sound pans based on position relative to camera
- Volume decreases with distance up to `radius`
- Effects (reverb, looping, pitch) must be set **after** calling `play`

## Headless / CI Environments

For running tests or in environments without audio hardware, two environment variables are available:

### `NATIVE_AUDIO_DRIVER=null`

Uses miniaudio's null backend. The audio engine initializes normally but outputs no sound. Useful for CI/testing on systems without audio hardware.

```bash
NATIVE_AUDIO_DRIVER=null bundle exec rspec
```

### `DUMMY_AUDIO_BACKEND=true`

Bypasses miniaudio entirely and uses a pure Ruby dummy backend. The C extension still loads (validating it compiles correctly), but no audio engine is initialized and all audio calls become no-ops.

```bash
DUMMY_AUDIO_BACKEND=true bundle exec rspec
```

> **Note:** On Windows Server (e.g., GitHub Actions runners), miniaudio's null backend crashes due to threading issues in headless environments. Use `DUMMY_AUDIO_BACKEND=true` instead. macOS and Linux work fine with either option.
