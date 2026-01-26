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

## Example

```ruby
def start
  @audio = game_object.component(Engine::Components::AudioSource)
end

def update(delta_time)
  @audio.play if Input.key_down?(Engine::Input::KEY_SPACE)
end
```

## Notes

- Sound pans based on position relative to camera
- Volume decreases with distance up to `radius`
