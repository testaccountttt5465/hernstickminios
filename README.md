# Stickmin iOS proof of concept (personal use, own licensed copy)

Status: **nothing here has been run yet.** Only tools/inspect_game.py has been tested, on synthetic SWFs.

1. Create a PRIVATE GitHub repo, upload this folder.
2. Actions -> inspect-game -> Run workflow (enter your Steam account name).
   - qr mode needs a second device with the Steam mobile app to scan the QR in the live log.
   - password mode: first add repo secret STEAM_PASSWORD (stored encrypted by GitHub; approve the login in the Steam mobile app).
3. Download the `inspection-report` artifact and send it back. The build workflow gets written from it.
