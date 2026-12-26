# rraval's nix config

> [!WARNING]
> This repo has been superceded by https://github.com/rraval/nix-dendrites.

# Migrating to nix-dendrites

- Copy the host's block from the old `flake.nix` into its own flake. Turn
  each `box.disks.<name>` into `boot.initrd.luks.devices.<name>`: `encryptedDevice`
  becomes `device`, `isSolidState` becomes `allowDiscards`. If it
  was true, also set `fileSystems."/".options = [ "noatime" "nodiratime" "discard" ]`,
  which the old module did for you.
- Replace `box.user` with a `users.users.<name>` entry and
  `programs.git.settings.user`, as in the README example. The old module also fixed
  the ids, so keep them to preserve file ownership: `uid = 1000` and
  `group = "<name>"` on the user, plus `users.groups.<name>.gid = 1000`.
- The password store moves from `~/pass` to `~/.password-store`. Run
  `mv ~/pass ~/.password-store`.
- Keep both state versions at `20.09`.
- Copy the files from `workaround/` that the host uses.
- Bring along any flake inputs if the host needs them.
