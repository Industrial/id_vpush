# id_vpush

Crate `id_vpush`, binary `vpush` (formerly `rust/tools/vpush` in Industrial/nixos-dotfiles).

Push locally built Nix store paths to the fleet's vcache host over the nix-daemon worker protocol (post-build-hook + spool daemon).

Its NixOS module is in nixos-dotfiles; this repository is the program.
