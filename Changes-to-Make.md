### Changes to Make

1. You need to edit the wttr-in.py script to change city location

Current Location: Denver, CO

`.config/waybar/scripts/waybar-wttr.py`

2. Copy the icomoon-feather.ttf to .local fonts from src folder

`cp iconmoon-feather.ttf ~/.local/share/fonts/`
or
`mkdir ~/.local/share/fonts && cp icomoon-feather.ttf ~/.local/share/fonts`

3. Change the pywall script username - Line 5 on wallswticher.py 

`wallpath = r"/home/CHANGEME/.config/swww"`