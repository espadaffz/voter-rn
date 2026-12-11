# Registration liveness in React Native

Checks that someone registering online is physically in front of the camera. I put this together in TypeScript for React Native.

A short live capture, then a liveness verdict. Printed photos and screen replays should fail.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Things to know

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

Fixes and questions are welcome. Open an issue if something breaks.
