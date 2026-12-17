# Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `docker: command not found` or cannot connect to the daemon | Docker Desktop is not running | start Docker Desktop, wait until it says it is running |
| First `start.sh` takes several minutes | the image is built from scratch (compiler, libpqxx) | wait; later runs reuse the cache |
| `start.sh` says "image changed" on every run | BuildKit attestation changes the image id | fixed with `BUILDX_NO_DEFAULT_ATTESTATIONS=1` |
| Ctrl+C during a build | script was interrupted | the trap cleans only what this run created; run `start.sh` again |
| `git push`: "Password authentication is not supported" | no token | use Git Credential Manager (`git config --global credential.helper manager`) and sign in in the browser |
| Many commands pasted at once freeze Git Bash | terminal input buffer | paste one command at a time |
| Weak password warning | `.env` still has the example password | set a real `DB_PASSWORD` in `.env` |
