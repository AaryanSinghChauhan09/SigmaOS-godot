# SigmaOS-godot

SigmaOS integration component for **Godot game engine**.

## Commands

```bash
sigmaos-godot install   # install package + deploy defaults
sigmaos-godot deploy    # copy config templates to $HOME
sigmaos-godot status    # binary/package/config report
sigmaos-godot reset     # remove deployed config
sigmaos-godot open      # launch the application
```

## Design

- Shell-based component manager (Omarchy-style per-app repos)
- Secure defaults; no secrets stored
- Deterministic `test.sh` with isolated `$HOME`
