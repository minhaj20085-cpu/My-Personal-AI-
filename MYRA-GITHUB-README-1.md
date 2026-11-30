# Myra AI — Project Backup

This repository is a backup and development workspace for Myra AI.

## Current goals
- Keep the existing Myra site and features intact.
- Build a Bengali-friendly female-voice assistant.
- Use free tools and services where possible.
- Avoid exposing API keys or secrets in frontend code or GitHub.
- Make changes in small, testable steps.

## Voice module
The `myra-voice.js` module uses the browser's built-in Speech Synthesis API.
It prefers Bengali voices when available, but the browser/device voice list
varies and cannot guarantee a feminine voice.

## Add the voice module to the app
1. Copy `myra-voice.js` into the project's source folder.
2. Import it from the appropriate app module.
3. Create an instance: `const myraVoice = new MyraVoice();`
4. Call `myraVoice.speak('হ্যালো! আমি মায়রা।');` from a user action or
   after the app's response, as appropriate.
5. Test on the target computer/browser and choose a voice from available
   voices if needed.

## GitHub safety
Do not commit `.env`, API keys, passwords, access tokens, or private user data.
Use environment variables and provider-side settings for secrets.
