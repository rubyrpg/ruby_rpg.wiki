# Installation

## Dependencies

### macOS

```bash
brew install imagemagick
```

### Linux (Debian/Ubuntu)

```bash
sudo apt-get install libglfw3 libmagickwand-dev
```

### Linux (Fedora)

```bash
sudo dnf install glfw ImageMagick-devel
```

### Linux (Arch)

```bash
sudo pacman -S glfw imagemagick
```

### Windows

Install ImageMagick from [imagemagick.org](https://imagemagick.org/script/download.php#windows).

**Important:** During installation, check the box for "Install development headers and libraries for C and C++".

## Installing the gem

Add `ruby_rpg` to your Gemfile:

```ruby
gem "ruby_rpg"
```

Then run:

```bash
bundle install
```

Or install directly:

```bash
gem install ruby_rpg
```

## Troubleshooting

### RMagick fails to install

Make sure ImageMagick is installed with development headers. See the [rmagick gem](https://github.com/rmagick/rmagick) for detailed instructions.

### GLFW not found (Linux)

Make sure libglfw3 is installed:

```bash
# Debian/Ubuntu
sudo apt-get install libglfw3

# Fedora
sudo dnf install glfw

# Arch
sudo pacman -S glfw
```

If you find any issues please get in touch!
