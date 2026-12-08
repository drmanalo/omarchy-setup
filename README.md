# Omarchy Applications Setup using Ansible

Playbook for minimum software and tools required for a software developer.

![Omarchy desktop](omarchy.png)

## Dependencies

- **[Ansible](https://docs.ansible.com/ansible/latest/installation_guide/intro_installation.html)**: `sudo pacman -S ansible`
- **Ansible community.general collection**: `ansible-galaxy collection install -r requirements.yml`
- **yay**: ships with Omarchy by default

## How to run

```bash
❯ ansible-playbook -K developer.yml
BECOME password:

PLAY [AWS CLI] ****************************************************************

TASK [Gathering Facts] ********************************************************
ok: [localhost]

TASK [Install aws-cli-v2] ******************************************************
ok: [localhost]

PLAY RECAP *********************************************************************
localhost   : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
```

## Windows dual-boot

Added manually via `limine-entry-tool`, not automatic. A Windows Boot Manager on a separate disk, will never appear on `limine` by default so it has to be manually added.

```
❯ limine-scan
Available EFI Boot Entries:
#  │ Name                                            │ EFI Path                        
───┼─────────────────────────────────────────────────┼──────────────────────────────────────
1  │ UEFI RST PVC10 SK hynix 1024GB MF2N000210702704 │ /EFI/Boot/BootX64.efi           
2  │ UEFI RST WD_BLACK SN850X 1000GB 23433M800574    │ /EFI/Boot/BootX64.efi           
3  │ Zorin OS                                        │ /EFI/ubuntu/shimx64.efi         
4  │ Windows Boot Manager                            │ /EFI/Microsoft/Boot/bootmgfw.efi
5  │ Limine                                          │ /EFI/limine/limine_x64.efi      

 [↑/↓] select | type [1-5] | [c] cancel
```

This lists every EFI boot entry it can find across all disks and lets you pick which ones to register in `/boot/limine.conf`. Pick the **Windows Boot Manager** entry to add.

## Customisation

**for iframe issues**

```
❯ cat ~/.config/chrome-flags.conf 
# Chrome's VA-API hardware video decode misbehaving with NVIDIA + Wayland.
# Falls back to software video decode; GPU compositing/rendering stays on.
--disable-accelerated-video-decode

```

**bindings.lua**

```
-- Rebind close window
hl.unbind("SUPER + W")
o.bind("CTRL + Q", "Close window", hl.dsp.window.close())
```

**input.lua**

`ctrl:swap_lalt_lctl:` left Alt (Cmd position) becomes Ctrl and left Ctrl becomes Alt, for Mac-style Cmd shortcuts across all apps.

```
hl.config({
    input = {
    kb_layout = "us,eu",
    kb_options = "compose:caps,shift:both_capslock_cancel,grp:alts_toggle,ctrl:swap_lalt_lctl",
    natural_scroll = true,
    numlock_by_default = true,
    scroll_factor = 1.5,

    touchpad = {
      clickfinger_behavior = true,
      disable_while_typing = true,
      natural_scroll = true,
      scroll_factor = 0.9,
    },
  },
})
```

**monitors.lua**


```
-- Left (main): Dell U3824DW, landscape
hl.monitor({ output = "HDMI-A-2", mode = "3840x1600@60", position = "0x0", scale = 1 })
-- Right: Acer S271HL, portrait (transform 1 = 90°, use 3 if upside down)
hl.monitor({ output = "HDMI-A-1", mode = "1920x1080@60", position = "3840x0", scale = 1, transform = 1 })
```

**foot.ini**

```
[main]
include=~/.local/state/omarchy/current/theme/foot.ini
term=xterm-256color
font=JetBrainsMono Nerd Font:size=13

pad=14x14
initial-window-mode=windowed
workers=0
selection-target=clipboard
```


## Steam machine (Minisforum UM790 Pro)

`steam.yml` turns an Omarchy install into a dual-purpose dev box and Steam console. Run it **only on a machine with AMD GPU**.

Manual steps first (not automated):

- Update the BIOS and set the UMA frame buffer to 4-8 GB.
- Install Omarchy, then run `ansible-playbook -K bootstrap.yml -e target=<host>` once.
- Pair the controller and pick the TV input.

```bash
❯ ansible-playbook -K steam.yml                          # installs Steam, gamescope, Radeon Vulkan, session
❯ ansible-playbook -K steam.yml -e steam_autologin=true  # also autologin into the Steam session
❯ ansible-playbook -K steam.yml -e steam_cec=true        # also install libcec for HDMI-CEC
```

Pick **Hyprland** or **Steam (gamescope)** from the SDDM session list. With autologin on, log out of the Steam session to reach the login screen and choose Hyprland for development.
