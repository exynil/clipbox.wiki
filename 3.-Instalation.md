#### Dependencies

- `wayland`
- `wl-clipboard`
- `rofi` (optional, for rofi integration)

#### From AUR (Arch Linux)

~~~~bash
yay -S clipbox
~~~~

#### Build from Source

~~~~bash
git clone https://github.com/exynil/clipbox.git
cd clipbox
go build -o clipbox
sudo mv clipbox /usr/local/bin/
~~~~