```text
#  ____        _               _             _ _
# |  _ \ _   _| |___  ___     / \  _   _  __| (_) ___
# | |_) | | | | / __|/ _ \   / _ \| | | |/ _` | |/ _ \
# |  __/| |_| | \__ \  __/  / ___ \ |_| | (_| | | (_) |
# |_|    \__,_|_|___/\___| /_/   \_\__,_|\__,_|_|\___/
#
```

# Pulse Audio Server

PulseAudio is a general purpose sound server intended to run as a middleware between your applications and
your hardware devices, either using Alsa or Oss (but probably alsa). Designed to easy audio
configuration on computer systems, but due to the highly customizable nature of the server, allows advanced
users to create a configuration that best suits their needs. 

It is easy to confuse Alsa and PulseAudio, and the two appear intertangled in our minds as well. It is
best to come to an understanding that pulse does what pulse does, and alsa does what alsa does. (Whatever than means..)

## SunSetting Pulse

Pipewire Audio Server was specifically written to replace both PulseAudio and Jack (another audio server). It
is stable, and quickly has become the new default. 

(It should be interesting what this horizontal line becomes below.)

# --------------------------------------------------------------------------------------------------------

## Configuring Pulse as a network sound server.

This wiki page covers using PulseAudio as a network sound server to allow a remote and headless system
to stream audio to a user's computer. 

[PulseAudio Network Setup](https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Network/)

### Remote configuration

First we begin by configuring the server on the remote host.

#### Configuration files

__If you plan to run pulseaudio as a regular user,__ It is advised to not make changes to the system's 
configuration files at first, but to copy the configuration files from `/etc/pulse/*` to the user's configuration 
directory `~/.config/pulse`, and make needed changes there first.

```bash
sudo cp -r /etc/pulse/* ~/.config/pulse/
```

__For our purposes of running pulseaudio as a system service, we will ignore this advice.__ 

All values of the configuration file are at their default settings and commented out.

##### daemon.conf

File to edit: `/etc/pulse/daemon.conf`

__The required values for configuarion are below.__

```conf
daemonize = yes
resample-method = speex-float-2
```

##### Load the appropriate modules

If you plan on running pulse audio as a normal user, you edit: `~/.config/pulse/default.pa`

If you plan on running pulse audio as a system service, you edit: `/etc/pulse/system.pa`

Which ever file you edit, add the following line to the bottom of the configuration.

```conf
load-module module-native-protocol-tcp auth-anonymous=1
```

If you plan on using avahi, then you will need to add:

```conf
# On the Server: 
load-module module-zeroconf-publish

# On the Client:
load-module module-zeroconf-discover
```

##### Establishing the Server in vnc

To startup vnc, we use a simple script that establishes an ssh tunnel with the remote client, and then opens
the vnc viewer. To establish the server to connect to, we will simply add it as an environmental variable to
this file.

```bash
export PULSE_SERVER=$YOUR_SERVER_IP_OR_NAME
```

## PipeWire's PulseAudio Implementation (pipewire-pulse) on OpenBSD

### Background: the OpenBSD audio stack

OpenBSD's native sound system is **sndio** (the `sndiod` daemon plus `aucat`/`sndioctl`/`sndio_*` tools). It is small, simple, and the default — most OpenBSD-native software speaks sndio directly, and it supports network audio out of the box. There is no PulseAudio or ALSA in the base system.

The catch: a lot of ported desktop software — Firefox and Chromium, Electron apps (Signal, VS Code), Steam-era games, media players built on GStreamer's pulsesink, apps using SDL's or PortAudio's PulseAudio backends — expects a **PulseAudio server** to exist. On Linux distros that role is now filled by PipeWire; on OpenBSD, the same holds: the ported PulseAudio server is **PipeWire's**, and the package that provides it is **`pipewire-pulse`**.

So on OpenBSD the typical arrangement is *layered*: `sndiod` owns the hardware, and `pipewire-pulse` (with the PipeWire daemon and WirePlumber session manager) runs on top purely to give PulseAudio-speaking applications a socket to talk to. Whether PipeWire talks to the hardware directly or routes through sndiod depends on the backend support in the ported version — if audio through a PipeWire-only app misbehaves while native sndio apps work fine, that boundary is the first place to look.

### What `pipewire-pulse` is

`pipewire-pulse` is a daemon providing **PulseAudio protocol compatibility for PipeWire**. It listens on the socket a real PulseAudio daemon would use — `$XDG_RUNTIME_DIR/pulse/native` — and translates PulseAudio protocol messages into native PipeWire operations. Applications linked against `libpulse` (and PulseAudio's client tools) connect, handshake, and operate as though PulseAudio were running; in reality they talk to PipeWire.

Key properties:

- **Same socket, same protocol** as PulseAudio, so existing binaries work unmodified.
- **Not standalone**: it requires the main `pipewire` daemon to be running. It is an adapter, not a server.
- **Session-manager dependent**: WirePlumber (the session manager) creates the devices, profiles, and default sinks/sources. Without WirePlumber running, the socket exists but no devices appear.
- **Latency**: benefits from PipeWire's lower-latency architecture while remaining compatible with PulseAudio's buffering model. `PULSE_LATENCY_MSEC` adds extra buffering for `libpulse` clients that need it.

### Installing on OpenBSD

The relevant packages:

```sh
pkg_add pipewire pipewire-pulse wireplumber
```

| Package | Purpose |
|---|---|
| `pipewire` | Core daemon (graph, streams) |
| `pipewire-pulse` | The PulseAudio-compatible socket/protocol |
| `wireplumber` | Session manager: devices, defaults, routing policy |

(Tools like `pactl`/`paplay` come from the `pulseaudio-utils`-equivalent package/ports where available; `pavucontrol` is in ports and works through the compat layer.)

### Starting the daemons

OpenBSD has **no systemd**; there are no user services to enable, and these are per-login daemons, not `rc.d` system daemons — so `rcctl` does not apply. They are started as part of your X session. Under xenodm, add them to `~/.xsession`:

```sh
pipewire &
wireplumber &
pipewire-pulse &
```

(Order matters: start `pipewire` before `pipewire-pulse`, and WirePlumber as early as reasonable so devices are up when applications launch. With a full desktop environment that honors XDG autostart, `.desktop` autostart entries under `~/.config/autostart/` are an alternative.)

**Set `XDG_RUNTIME_DIR`.** PipeWire places its sockets (including the PulseAudio-compatible one) under `$XDG_RUNTIME_DIR`, which OpenBSD does not define for you. Export it in `~/.xsession` or your shell profile before starting the daemons, pointing at a per-user runtime directory you create, e.g.:

```sh
export XDG_RUNTIME_DIR="$HOME/.cache/xdg-runtime"
mkdir -p "$XDG_RUNTIME_DIR"
```

Without it, the daemons may fail to create their sockets, and PulseAudio clients will have nothing to connect to.

Note that a session started this way keeps running until logout; if sound dies after you restart the daemons, restart the affected applications too — they hold connections to the old server instance.

### Configuration

`pipewire-pulse` reads selected PulseAudio client/server configuration files for compatibility (`~/.config/pulse/` and the system-wide equivalents, such as `client.conf` and `daemon.conf`), but support is **partial**: `load-module` directives from `default.pa` are generally ignored — port such customization to WirePlumber's config tree instead (`~/.config/wireplumber/`, overriding `/usr/share/wireplumber/`). PipeWire's own tuning lives under `~/.config/pipewire/` (overriding `/usr/share/pipewire/`), e.g. `pipewire-pulse.conf`.

### Compatibility surface

Through the compatibility layer, these work as on Linux:

- `pactl`, `paplay`, `parecord`, and `pavucontrol`
- Applications using `libpulse` directly or via wrappers (browsers, Electron apps, SDL/PortAudio/GStreamer-based software)
- Per-app volume and routing; applications appear as nodes in `pw-top` / `pw-dump`

Caveats:

- **Partial feature parity**: some advanced or obscure PulseAudio modules are not implemented.
- **`pasuspender` / suspend semantics** differ — PipeWire's graph powers down ports automatically. Since `sndiod` also manages the device, exclusive-access interplay between the two servers can surprise you; if a native sndio app and a PulseAudio app fight over the device, that is usually why.
- Old `~/.config/pulse/` leftovers from a previous PulseAudio install can produce modules the compat layer ignores or settings it disregards — move them aside when migrating.

### Troubleshooting/migration notes

1. **Daemons not running.** No systemd here to auto-start anything: if `pactl info` fails, check `pgrep -a pipewire; pgrep -a wireplumber; pgrep -a pipewire-pulse` and look at the `~/.xsession` startup order.
2. **`XDG_RUNTIME_DIR` unset or changed.** If you re-point the runtime dir, applications and daemons must agree; a stale `PULSE_SERVER` environment variable pointing at a dead socket path produces confusing per-app failures.
3. **Stale PulseAudio configuration** from an old real-PulseAudio setup — see Configuration above.
4. **Both a real PulseAudio and pipewire-pulse installed.** They cannot share the socket; whichever binds `$XDG_RUNTIME_DIR/pulse/native` first wins. Prefer the PipeWire one and remove/disable the old server.
5. **Hardware unreachable while sndio apps work.** If native sndio applications have sound but PulseAudio-speaking ones do not, the problem is between PipeWire and the audio device (backend/device selection), not the compat layer itself — check `pactl list short sinks` and WirePlumber's chosen default.

### Quick verification

```sh
# Are the daemons running?
pgrep -a pipewire; pgrep -a wireplumber; pgrep -a pipewire-pulse

# Is the PulseAudio socket there?
ls "${XDG_RUNTIME_DIR:-?}/pulse/"

# Which server is answering?
pactl info
```

`pactl info` should identify the server as PipeWire's PulseAudio implementation rather than a real PulseAudio daemon.

### References

- [pipewire-pulse(1) man page — official PipeWire docs](https://docs.pipewire.org/page_man_pipewire-pulse_1.html)
- [sndio(7) / OpenBSD FAQ — audio](https://www.openbsd.org/faq/13.html) (the native stack this runs alongside)
- [Arch Wiki — PipeWire](https://wiki.archlinux.org/title/PipeWire) (general PipeWire configuration; the *systemd-specific* parts do not apply on OpenBSD)
- OpenBSD ports documentation for `audio/pipewire*` (package READMEs and the ports mailing list cover OpenBSD-specific backend status)
