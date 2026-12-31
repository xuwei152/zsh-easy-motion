# Vim's easy-motion for zsh

## Demo

![zsh-easy-motion demo](https://raw.githubusercontent.com/IngoMeyer441/zsh-easy-motion/master/demo.svg)

## Introduction

This plugin brings Vim's [easy-motion](https://github.com/easymotion/vim-easymotion) plugin to zsh. It is inspired by
[zce.zsh](https://github.com/hchbaw/zce.zsh). Unfortunately, zce.zsh only supports the seek operation of easy-motion so
I have started my own implementation that adds much more easy-motion movements. Currently, the following motions are
supported: `b`, `B`, `w`, `W`, `e`, `E`, `ge`, `gE`, `j`, `J`, `k`, `K` `f`, `F`, `t`, `T`, `s` (combination of `f` and
`F`), `c` (camelCase).

## Requirements

This plugin needs Python 2.7 or 3.3+. You can check your installed Python version with

```bash
python --version
```

If you are running a recent Linux distribution or macOS, an appropriate Python version should already be installed.

## Installation

### Using zplug

1. Add `zplug "IngoMeyer441/zsh-easy-motion"` to your `.zshrc`.

2. Bind a prefix key for easy-motion in `vicmd` mode, for example the `space` key:

   ```zsh
   bindkey -M vicmd ' ' vi-easy-motion
   ```

### Manual

1. Clone this repository and source `easy_motion.plugin.zsh` in your `.zshrc`

2. Bind a prefix key for easy-motion in `vicmd` mode, for example the `space` key:

   ```zsh
   bindkey -M vicmd ' ' vi-easy-motion
   ```

## Usage

Press the configured prefix key (for example `space`) in vi command mode and enter a vi motion command. Possible jump
targets are highlighted by red letters. Press one of the highlighted letters to jump to the corresponding position
directly.

This plugin also works in operator-pending mode.

### Grouping

If more jump targets exist than configured target keys, targets will be grouped and a second key press is needed to
determine the jump target (see the [demo](#demo) for an example). Groups always contain a preview of the next key which
is needed to reach the target position. The grouping works exactly like the grouping mechanism in Vim's easymotion
plugin.

The grouping algorithm works recursively, so grouping is repeated if necessary. However, that case should only occur if
a small set of target keys was configured.

## Configuration

### Target keys

The target keys can be configured with the `EASY_MOTION_TARGET_KEYS` environment variable. The default is taken from the
Vim default configuration value:

```zsh
EASY_MOTION_TARGET_KEYS="asdghklqwertyuiopzxcvbnmfj;"
```

You can configure as many keys as you want (minimum two keys).

### Colors

The color of dimmed and highlighted text can be configured by setting four environment variables. These are the default
settings:

```zsh
EASY_MOTION_DIM="fg=242"
EASY_MOTION_HIGHLIGHT="fg=196,bold"
EASY_MOTION_HIGHLIGHT_2_FIRST="fg=11,bold"
EASY_MOTION_HIGHLIGHT_2_SECOND="fg=3,bold"
```

These settings were used in the demo:

```zsh
EASY_MOTION_DIM="fg=242"
EASY_MOTION_HIGHLIGHT="fg=196,bold"
EASY_MOTION_HIGHLIGHT_2_FIRST="fg=#ffb400,bold"
EASY_MOTION_HIGHLIGHT_2_SECOND="fg=#b98300,bold"
```

Visit the [zsh docs](http://zsh.sourceforge.net/Doc/Release/Zsh-Line-Editor.html#Character-Highlighting) for a
description of possible highlights and http://www.calmar.ws/vim/256-xterm-24bit-rgb-color-chart.html for a listing
of possible color codes.

### Behavior

Set `EASY_MOTION_SMART_CASE=true` to enable smart case matching for *forward* and *till* motions (`f`, `F`, `t`, `T` and
`s`). In this mode, the motion argument `a` matches both `a` and `A` but `A` only matches `A`.

```zsh
export EASY_MOTION_SMART_CASE=true
```

### Zsh Configuration Notes

#### `zsh-autosuggestions`

Load both plugins before the first prompt, in either order. Easy Motion registers `vi-easy-motion` in
`ZSH_AUTOSUGGEST_PARTIAL_ACCEPT_WIDGETS` so visible suggestions are searchable in vi command mode.

For example, with the direct `f` binding below, type `echo` and suppose the suggestion is ` beta end`. Press
`Esc`, then `fa` to jump to the `a` in `beta`. The command becomes `echo beta` and ` end` remains a suggestion.
If several characters match, select a highlighted letter. Pressing `Esc` at that point or jumping within the
text you already typed leaves the suggestion untouched.

#### `zsh-vi-mode`

If you use `zsh-vi-mode`, bindings applied before it initializes will be overwritten. Set `ZVM_INIT_MODE=sourcing` and
register your easy-motion bindings in `zvm_after_init_commands`:

```zsh
ZVM_INIT_MODE=sourcing
zvm_after_init_commands=(
  'bindkey -M vicmd " " _vi-easy-motion-wrapped'
  'bindkey -M vicmd "f" _vi-easy-motion-f'
)
```

#### `zsh-syntax-highlighting` (zsh 5.9+)

On zsh 5.9+, `zsh-syntax-highlighting` attaches `_zsh_highlight__zle-line-pre-redraw` to `zle-line-pre-redraw`, which
overwrites `region_highlight` on every `zle -R` redraw and erases easy-motion's candidate highlights. Wrap
`vi-easy-motion` to temporarily remove that hook while it runs:

```zsh
function _vi-easy-motion-wrapped() {
  if (( ${+functions[add-zle-hook-widget]} )); then
    add-zle-hook-widget -d zle-line-pre-redraw _zsh_highlight__zle-line-pre-redraw 2>/dev/null
  fi

  zle vi-easy-motion

  if (( ${+functions[add-zle-hook-widget]} )); then
    add-zle-hook-widget zle-line-pre-redraw _zsh_highlight__zle-line-pre-redraw 2>/dev/null
  fi
}
zle -N _vi-easy-motion-wrapped
```

#### Binding a Key Directly to a Motion (e.g. `f` as Bidirectional Jump)

Use `EASY_MOTION_INITIAL_MOTION` (scoped with `local -x` so it does not leak into your shell environment) to trigger a
specific motion immediately without pressing a separate prefix key:

```zsh
function _vi-easy-motion-f() {
  local -x EASY_MOTION_INITIAL_MOTION=s  # s = bidirectional (f + F); use f for forward-only
  zle _vi-easy-motion-wrapped
}
zle -N _vi-easy-motion-f
```

Note:
- `f` only searches **after** the cursor; use `s` to search both before and after.
- When there is `0` match, easy-motion exits silently; when there is only `1` match, it jumps directly without showing
  candidate letters.
- Check `bindkey -M vicmd f` if another plugin (such as `zce.zsh`) overrides the key binding.
- `easy_motion.plugin.zsh` runs `easy_motion.py` with `2>/dev/null`, so errors (e.g., `EASY_MOTION_TARGET_KEYS` having
  fewer than 2 characters or a broken `python` binary) are suppressed silently.

## Other plugins

If you like this plugin and use tmux, please also try my tmux easy-motion port:
[tmux-easy-motion](https://github.com/IngoMeyer441/tmux-easy-motion).
