```text
                              ..:---===-                        
                         .::--======-::. .::-------====---:     
                      .:-======--:...::-===================-    
                     -======-:.   :-=====---============-:.     
                     ----:.     .====---===============-:.      
                           ...   -----====-=======---======     
                  .     :-=====   .++-:---=============-::      
               .:-=-  :-=====-.   -#*     :-----:::..           
             .-==-:   =====-:    =#*.         .....::           
              ..       ...    .=##=      .::--=====-:           
                           .-*#*=.   .:--======-:.              
                        :=*#*=:    .--====---:.   ..:::.        
                    .-+*#*=:   .::=+**+=-.    .:-=======.       
                 .=*#*********##**+=-:      -=======--:.        
               -*#*=.   .......              ......             
             -*#+:                                              
           :*#+.                                                
          -#*:               ..:-==++++++++==-:.                
         :#*=:==+++++++++++++*******************+=-:.           
      .:-*#*+*****************++++++******+++++******++=:.      
 .:=++***##*+++++********+++*********************++++******+=-. 
 -=++++++******+********************************+******++++++== 
 -=======++++*******+**********************+*******++++======== 
  .:-=========+++++******+************+*******++++=========--:. 
       .:-=========+++++*******+*+******+++++=========-:..      
            .:-==========++++******+++++=========-:.            
                 .:--=========++++==========-:.                 
                      .::-=============-:.                      
                           ..:-==--:.                           
                                                                
                                                                
                                                                
   ......                         .        ..        .          
 ..     ...    ...               ..       ....       ..      .. 
 ..             ..      ..      ...       ....        ...  ...  
  .....          ..    ....    ...       ..  ..         ....    
       ....       ..   .. ..   ..       ...  ...         ..     
          ..       .. ..   .. ..       ..........        ..     
...      ..        ....    ....        ..      ..        ..     
  .......           ..      ..        ..        ..       ..     
----------------------------------------------------------------
  ____                       ____            _    _
 / ___|_      ____ _ _   _  |  _ \  ___  ___| | _| |_ ___  _ __
 \___ \ \ /\ / / _` | | | | | | | |/ _ \/ __| |/ / __/ _ \| '_ \
  ___) \ V  V / (_| | |_| | | |_| |  __/\__ \   <| || (_) | |_) |
 |____/ \_/\_/ \__,_|\__, | |____/ \___||___/_|\_\\__\___/| .__/
                     |___/                                |_|
```

# Sway — Window Manager Configuration

> **Summary:** Sway is an i3-compatible Wayland tiling window manager. This page covers installing it, its configuration file syntax, key bindings, inputs/outputs, and the extras that turn a bare compositor into a desktop (status bar, launcher, lock screen, autostart).

---

## What Sway is

**Sway** ("SirCmpwn's Wayland compositor", nowadays just *sway*) is a tiling Wayland compositor and a drop-in replacement for the X11 window manager **i3**. It:

- Tiles windows into a tree of containers (workspaces → containers → windows).
- Uses nearly the same config file syntax as i3 — most i3 configs work after swapping X-specific bits.
- Runs native Wayland clients and X11 clients through **XWayland**.
- Is configured at runtime with `swaymsg`, or statically with `$HOME/.config/sway/config` (no reload button needed — it reloads on `config` save, or via `$mod+Shift+c`).

Sway is popular for its low footprint, keyboard-driven workflow, and full support of modern display protocol features (fractional scaling, mixed-DPI multi-monitor setups).

## Installation

| Distro | Package |
|---|---|
| Debian/Ubuntu | `apt install sway swaylock swayidle waybar wofi` |
| Fedora | `dnf install sway` |
| Arch | `pacman -S sway swaylock swayidle waybar wofi` |
| Void | `xbps-install sway` |
| FreeBSD | `pkg install sway` |

Log in from a TTY by typing `sway`, or select the "Sway" session in your display manager. It refuses to start inside an X session unless forced (`WLR_RENDERER` caveats apply on unusual GPUs).

## The config file

Location: `~/.config/sway/config` (fallback `/etc/sway/config` is a working default). Lines are `command arg arg ...`, `#`-comments, and braces/blocks like i3:

```conf
# variables
set $mod Mod4                  # super key
set $term alacritty
set $menu wofi --show drun
set $lock swaylock -f -c 000000

font pango:JetBrains Mono 10

# mouse/keyboard focus behaviour
focus_follows_mouse no
default_orientation auto

### Key bindings ################################################
bindsym $mod+Return exec $term
bindsym $mod+d exec $menu
bindsym $mod+Shift+q kill

# focus
bindsym $mod+h focus left
bindsym $mod+j focus down
bindsym $mod+k focus up
bindsym $mod+l focus right
bindsym $mod+Left focus left
bindsym $mod+Down focus down
bindsym $mod+Up focus up
bindsym $mod+Right focus right

# move focused container
bindsym $mod+Shift+h move left
bindsym $mod+Shift+j move down
bindsym $mod+Shift+k move up
bindsym $mod+Shift+l move right

# workspaces
bindsym $mod+1 workspace number 1
bindsym $mod+2 workspace number 2
bindsym $mod+3 workspace number 3
bindsym $mod+4 workspace number 4
bindsym $mod+Shift+1 move container to workspace number 1
set $ws1 "1:web"
workspace $ws1 output DP-1     # pin workspace to an output

# layout
bindsym $mod+b splith           # i3: layout stacking
bindsym $mod+v splitv
bindsym $mod+s layout stacking
bindsym $mod+w layout tabbed
bindsym $mod+e layout toggle split
bindsym $mod+f fullscreen toggle
bindsym $mod+space floating toggle
bindsym $mod+a focus parent

# sway-specific extras
bindsym $mod+Shift+c reload           # reload config
bindsym $mod+Shift+e exec swaymsg exit
bindsym XF86MonBrightnessUp exec brightnessctl s +5%
bindsym --locked $mod+Escape exec $lock

floating_modifier $mod                # drag tiled→floating with $mod

# appearance
gaps inner 8
gaps outer 4
smart_gaps on
default_border pixel 2
client.focused #3b4252 #3b4252 #eceff4 #a3be8c
seat seat0 hide_cursor 3000

### Autostart ####################################################
exec waybar
exec pipewire                     # audio, or start the session service
exec swayidle -w \
    timeout 300 'swaylock -f' \
    timeout 600 'swaymsg "output * dpms off"' \
    resume 'swaymsg "output * dpms on"' \
    before-sleep 'swaylock -f'
```

Validate syntax without applying: `swaymsg -p` / `sway --config file -v`. Use `include` to split config (e.g. `include /etc/sway/config.d/*.conf` for machine-specific output/input sections).

### Common binding groups explained

| Binding family | Effect |
|---|---|
| `focus`, `move` | Navigation in the container tree |
| `split`, `layout` | Choose tiling geometry (splith/splitv/tabbed/stacking) |
| `fullscreen`, `floating`, `resize` | Mode switching; `resize shrink|grow width|height <px>` |
| `workspace`, `move container to workspace` | Workspace model, output assignment |
| `bindswitch`, `bindgesture` | Laptop lid/tablet events, touch gestures |
| `mode "…"` blocks | Modal keymaps (classic example: a `$mod+r` resize mode) |

## Inputs and outputs

Sway config is also where hardware quirks get fixed.

```
# keyboards
input type:keyboard {
    xkb_layout us,intl
    xkb_variant ,altgr-intl
    xkb_options ctrl:nocaps
}
input "1739:0:Synaptics_TM3282-011" {
    dwt enabled          # disable-while-typing for the touchpad
    tap enabled
    natural_scroll enabled
    accel_profile adaptive
}

# displays
output eDP-1 scale 1.5          # fractional scaling works natively
output DP-1 {
    mode 2560x1440@165Hz
    position 1920,0
    adaptive_sync on
    bg ~/pictures/wall.png fill
}
output * bg #1a1b26 solid_color
```

Discover device names with `swaymsg -t get_seats`, `-t get_inputs`, `-t get_outputs`. Note the classic trap: config **device names** use the `1395:0` style identifier; `swaymsg` shows full libinput paths.

### Multi-head and HiDPI

Because Wayland knows per-output scale, mixed DPI "just works": `output eDP-1 scale 2`, `output HDMI-A-1 scale 1`. XWayland apps obey `GDK_SCALE`/`QT_AUTO_SCREEN_SCALE_FACTOR` heuristics; some may look blurry on the wrong scale output — that's an X client limitation, not sway's.

## The desktop stack around sway

| Component | Typical choice | Notes |
|---|---|---|
| Status bar | waybar (or swaybar) | swaybar is built in; waybar is the community favorite |
| Launcher | wofi, fuzzel, bemenu | rofi's Wayland successors |
| Notifications | mako | `notify-send` works |
| Lock/idle | swaylock + swayidle | PAM-aware, part of the sway ecosystem |
| Screenshot | grim + slurp, sway-audio… | `grim -g "$(slurp)" out.png` |
| Clipboard | wl-clipboard | `wl-copy` / `wl-paste` |
| Screen recording | wf-recorder, OBS (wayland) | |
| Authentication agent | polkit-gnome / hyprpolkitagent-style agents | Needed for GUI privileged prompts |
| X apps | xorg-server-xwayland | Most proprietary apps still need this |

Recommended setup order: sway → waybar + wofi → swaylock/swayidle → notifications/screenshots → per-display config polish.

## Troubleshooting quick hits

- **Config error at launch:** run `sway -d` from a TTY, or `swaymsg reload` after edits; errors print to your journal.
- **Missing keyboard layout on VT switch:** set `input type:keyboard xkb_layout` (per-device, not session-wide).
- **Screenshare doesn't work:** install `xdg-desktop-portal-wlr` and use pipewire; browsers need `MOZ_ENABLE_WAYLAND`.
- **App won't start under XWayland:** try forcing Wayland via `--ozone-platform=wayland` (Chromium/Electron) or fall back to XWayland.

## References

- Sway homepage & wiki: <https://swaywm.org> — FAQ, troubleshooting
- `man 5 sway` (config), `man 1 sway`, `man 1 swaymsg`, `man 1 swaylock`, `sway-input(5)`
- i3 user guide (most concepts carry over verbatim): <https://i3wm.org/docs/userguide.html>
- Wayland utilities index: <https://arewewaylandyet.com/>

