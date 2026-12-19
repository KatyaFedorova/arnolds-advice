# Benny Workout Monster

A native iOS strength-training logger built with SwiftUI. Logs left and right sides
separately, reads body composition from Apple Health, and works fully offline in the gym.

- Saves every set to the phone first, then pushes each session as a JSON file to a
  private GitHub repo (`workout-log`). The token lives in the iOS Keychain.
- The training program and daily targets are read from that repo on launch, so a
  routine change is a file edit, not an app release.
- The same data feeds a separate Python RAG coach.

Build and install: [`SETUP.md`](SETUP.md).
