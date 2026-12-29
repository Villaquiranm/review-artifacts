# Background effects that cannot run: startEffect

[suitenumerique/meet#2013](https://github.com/suitenumerique/meet/pull/2013)

## TLDR

Before this change, a blur or a background that MediaPipe could load but not
run left Meet believing the effect was on: the others saw a frozen or
unblurred picture and the user was told nothing, as reported in
[#2005](https://github.com/suitenumerique/meet/issues/2005). Now every effect
start segments
[one blank image](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L20-L29)
before LiveKit uses it, and a failure
[rejects the start](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L45),
so LiveKit never sends a picture from that effect. The user is told on the
join screen by
[a message under the preview](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/components/Join.tsx#L382-L395),
and in a meeting by
[a notification](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/hooks/useWatchMediaDeviceErrors.ts#L119).
Nothing travels to the server: the check runs in the browser, and the others
only see what the camera sends.

## What the check is

A user who picked blur or a background either gets it, or gets "Couldn't apply
the effect". On the join screen the camera turns off and a **Disable effect**
button appears under the preview. In a meeting a notification shows, and the
**Backgrounds and Effects** panel offers **Disable effect** whenever the camera
is off and an effect is saved. The saved effect is kept, so it is tried again
the next time the camera starts.

## How it works, in 5 steps

1. LiveKit starts an effect on a camera, either a new camera or one coming
   back after a mute or a camera switch. Both effect classes route that start
   through
   [`startEffect`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/UnifiedBackgroundTrackProcessor.ts#L68-L76).
2. Once MediaPipe has loaded,
   [`startEffect`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L22-L29)
   segments a 16 by 16 blank image and fails when MediaPipe throws or returns
   no mask.
3. On a failure, a camera coming back
   [is muted](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L34-L38)
   so the others see it off, and a camera opened only for the effect
   [is stopped](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L39-L42).
   A camera already on and sent is left as it is.
4. `startEffect` then
   [announces the failure](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L44)
   and throws `BackgroundEffectError`.
5. The join screen
   [turns the camera off](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/hooks/useJoinTracks.ts#L218-L221)
   and shows the message. In a meeting the notification shows, deduplicated
   against
   [one already visible](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/notifications/utils.ts#L19-L24).

## The parts, at a glance

| Part | File | Job |
| --- | --- | --- |
| The check | [`startEffect.ts`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/startEffect.ts#L14-L47) | Segments one image, cleans up the camera, throws |
| Effect classes | [`UnifiedBackgroundTrackProcessor.ts`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/UnifiedBackgroundTrackProcessor.ts#L51-L66), [`BackgroundCustomProcessor.ts`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/blur/BackgroundCustomProcessor.ts#L81-L86) | Route every start through the check |
| Join screen | [`useJoinTracks.ts`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/hooks/useJoinTracks.ts#L260-L272), [`Join.tsx`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/components/Join.tsx#L382-L395) | Camera off, message, Disable effect |
| Effects panel | [`EffectsConfiguration.tsx`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/components/effects/EffectsConfiguration.tsx#L660-L676) | Disable effect while the camera is off |
| Meeting notice | [`useWatchMediaDeviceErrors.ts`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/rooms/livekit/hooks/useWatchMediaDeviceErrors.ts#L119), [`utils.ts`](https://github.com/suitenumerique/meet/blob/c04f95e71ee154985fff3d29298bc46eb4954528/src/frontend/src/features/notifications/utils.ts#L19-L34) | "Couldn't apply the effect" notification |
