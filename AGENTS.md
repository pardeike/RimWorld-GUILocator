# Project workflow

- Run `env -u RIMWORLD_MOD_DIR ./scripts/build-quiet.sh` for the local Release build and all checks. It never deploys.
- Set `RIMWORLD_MOD_DIR` to the RimWorld 1.7 `Mods` directory to also deploy and create the ZIP. A running game stops the deployment.
- The command prints `ok`, or the failed step and the log path.
- `.steam-mods.json` repeats the mod version, the package versions and the image sizes for `modctl validate` in steam-mods. Update it when they change.
- Keep the released 1.6 and older payloads unchanged. Put new resources under `1.7/`.

- Deployment preserves existing older-version DLLs and shared resources. A missing, changed or additional frozen file stops deployment.

- `Directory.Build.props` owns the mod version. Bump it for a port.
- Every normal build syncs `About/About.xml` and `About/Manifest.xml` from that version owner.
- Installation must preserve matching frozen payload files in place, including their inodes and modification times.
- If an existing installation has missing, changed or additional frozen payload files, fail before changing installed files.
