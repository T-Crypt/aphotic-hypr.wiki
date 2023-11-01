### Yay

```
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
```

### Dependencies

```
yay -S hyprland-bin kitty waybar-hyprland \
    swaybg swaylock-effects sddm-git wlogout mako thunar \
    ttf-jetbrains-mono-nerd thunar-archive-plugin file-roller noto-fonts-emoji \
    polkit-gnome python-requests swww starship \
    swappy grim slurp pamixer brightnessctl gvfs \
    bluez bluez-utils neofetch lxappearance xfce4-settings \
    dracula-gtk-theme dracula-icons-git xdg-desktop-portal-hyprland-git \
    python python-pyamdgpuinfo jq network-manager-applet blueman \
    oh-my-zsh-git zsh-autosuggestions zsh-synxtax-highlighting \
    zsh-theme-powerlevel10k-git eza rofi-lbonn-wayland-git \
    nwg-look sddm-sugar-candy-git
```

### Install
```
git clone https://github.com/T-Crypt/dots && cd dots
cp -R .configs/* ~/.config/
cd .configs
cp .zshrc $HOME
cp .pk10k.zsh $HOME
sudo systemctl enable sddm.service
sudo systemctl start sddm.service
```

### Theming Packages
```
yay -S pywal-git python-pywalfox python-pywayland
```

### Additional Packages

```
yay -S firefox visual-studio-code-bin 
```

### Changes to Make

1. You need to edit the wttr-in.py script to change city location

Current Location: Denver, CO

`.config/waybar/scripts/waybar-wttr.py`

2. Copy the icomoon-feather.ttf to .local fonts from src folder

`cp iconmoon-feather.ttf ~/.local/share/fonts/`
or
`mkdir ~/.local/share/fonts && cp icomoon-feather.ttf ~/.local/share/fonts`

3. Change the pywall script username - Line 5 on wallswitcher.py 

`wallpath = r"/home/CHANGEME/.config/swww"`
