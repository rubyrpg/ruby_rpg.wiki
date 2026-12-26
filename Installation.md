# Installation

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

## Platform-specific dependencies

### Linux

You need GLFW installed:

```bash
# Debian/Ubuntu
sudo apt-get install libglfw3

# Fedora
sudo dnf install glfw

# Arch
sudo pacman -S glfw
```

### macOS / Windows

No additional dependencies required beyond a C17 compiler and `make` for the
`box3d_bindings` physics native extension (included with RubyInstaller's MSYS2
toolchain on Windows, and Xcode command line tools on macOS).

### Physics build tools

`ruby_rpg` depends on the `box3d_bindings` gem, which compiles Box3D from source
when installed. Make sure a C17 compiler and `make` are available:

```bash
# Debian/Ubuntu
sudo apt-get install build-essential

# Fedora
sudo dnf install gcc make

# Arch
sudo pacman -S base-devel
```

## Optional: Font importing

If you want to import `.ttf` fonts using `bundle exec import`, you'll need ImageMagick and rmagick.

### macOS

```bash
brew install imagemagick-full
```

Note: The regular `imagemagick` formula lacks freetype support needed for TTF fonts. Since `imagemagick-full` is keg-only, install rmagick with:

```bash
PKG_CONFIG_PATH="/opt/homebrew/opt/imagemagick-full/lib/pkgconfig" bundle install
```

### Linux

```bash
# Debian/Ubuntu
sudo apt-get install libmagickwand-dev

# Fedora
sudo dnf install ImageMagick-devel

# Arch
sudo pacman -S imagemagick
```

### Windows

Install ImageMagick from [imagemagick.org](https://imagemagick.org/script/download.php#windows).

**Important:** During installation, check the box for "Install development headers and libraries for C and C++".

### Then add rmagick to your Gemfile

```ruby
gem "rmagick"
```

## Troubleshooting

### GLFW not found (Linux)

Make sure libglfw3 is installed (see above).

### RMagick fails to install

Make sure ImageMagick is installed with development headers. See the [rmagick gem](https://github.com/rmagick/rmagick) for detailed instructions.

If you find any issues please get in touch!
