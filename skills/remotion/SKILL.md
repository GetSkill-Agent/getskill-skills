---
name: Remotion Best Practices
description: Domain knowledge for creating videos with Remotion (React video framework)
version: 1.0.0
author: anthropic-howard
tags:
  - remotion
  - video
  - react
  - animation
  - media
---

# Remotion Best Practices

> Domain-specific knowledge for creating videos with Remotion (React-based video framework).

## Trigger

When to use this skill:
- User is working with Remotion code
- User asks about video composition, animation, or rendering in React
- User needs help with Remotion-specific APIs

## Prerequisites

- Remotion project set up (`npx create-video@latest`)
- Node.js and React knowledge

## Instructions

### Core Concepts

**Compositions** define videos with fixed duration, dimensions, and fps:
```tsx
<Composition
  id="MyVideo"
  component={MyComponent}
  durationInFrames={300}
  fps={30}
  width={1920}
  height={1080}
/>
```

**useCurrentFrame()** is the primary hook - returns the current frame number. All animations derive from this.

**useVideoConfig()** returns `{ fps, durationInFrames, width, height }`.

### Animation Patterns

Use `interpolate()` for value mapping:
```tsx
const frame = useCurrentFrame();
const opacity = interpolate(frame, [0, 30], [0, 1], {
  extrapolateRight: "clamp",
});
```

**Spring animations** for natural motion:
```tsx
const scale = spring({ frame, fps, config: { damping: 200 } });
```

**Easing curves**: `import { Easing } from "remotion"` - same API as React Native.

### Sequencing

Use `<Sequence>` to delay and trim:
```tsx
<Sequence from={30} durationInFrames={60}>
  <MyScene />
</Sequence>
```

Multiple sequences create a timeline. `useCurrentFrame()` inside a Sequence is relative to the sequence start.

### Assets

- **Images**: `<Img src={staticFile("image.png")} />` - use `staticFile()` for files in `public/`
- **Videos**: `<Video src={staticFile("clip.mp4")} />` - auto-syncs with timeline
- **Audio**: `<Audio src={staticFile("music.mp3")} volume={0.5} />`
- **Fonts**: Use `@remotion/google-fonts` or `staticFile()` for local fonts

### Transitions

Use `@remotion/transitions` for scene transitions:
```tsx
import { TransitionSeries, linearTiming } from "@remotion/transitions";
import { fade } from "@remotion/transitions/fade";

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={60}>
    <SceneA />
  </TransitionSeries.Sequence>
  <TransitionSeries.Transition
    presentation={fade()}
    timing={linearTiming({ durationInFrames: 15 })}
  />
  <TransitionSeries.Sequence durationInFrames={60}>
    <SceneB />
  </TransitionSeries.Sequence>
</TransitionSeries>
```

### Dynamic Metadata

Use `calculateMetadata()` to set duration/dimensions based on props:
```tsx
export const MyComp = {
  component: Video,
  calculateMetadata: async ({ props }) => {
    const duration = await getVideoDuration(props.src);
    return { durationInFrames: Math.ceil(duration * 30) };
  },
};
```

### Rendering

- **Preview**: `npx remotion studio` (opens browser preview)
- **Render**: `npx remotion render MyVideo out.mp4`
- **Lambda**: `@remotion/lambda` for cloud rendering
- **Still**: `npx remotion still MyStill out.png`

### Performance Tips

- Use `delayRender()` / `continueRender()` for async data loading
- Avoid re-creating objects every frame - memoize with `useMemo()`
- Use `<OffthreadVideo>` instead of `<Video>` for better rendering performance
- Preload heavy assets with `preloadVideo()` / `preloadAudio()`

### Captions

Use `@remotion/captions` for subtitle support:
- Import SRT: `parseSrt(srtContent)`
- Transcribe audio: `@remotion/install-whisper-cpp`
- Display TikTok-style captions with word highlighting

### Common Patterns

**Fade in text**:
```tsx
const frame = useCurrentFrame();
const opacity = interpolate(frame, [0, 20], [0, 1], { extrapolateRight: "clamp" });
const y = interpolate(frame, [0, 20], [20, 0], { extrapolateRight: "clamp" });
return <div style={{ opacity, transform: `translateY(${y}px)` }}>Hello</div>;
```

**Staggered list items**:
```tsx
{items.map((item, i) => (
  <Sequence key={i} from={i * 10}>
    <FadeIn>{item}</FadeIn>
  </Sequence>
))}
```

## Success Criteria

- [ ] Compositions have explicit duration, fps, and dimensions
- [ ] Animations use interpolate() or spring(), not CSS transitions
- [ ] Assets loaded via staticFile() or remote URLs
- [ ] Heavy async work uses delayRender/continueRender

## Common Pitfalls

- Don't use CSS animations or setTimeout - everything must be frame-based
- Don't forget `extrapolateRight: "clamp"` to prevent values overshooting
- Don't use `<video>` HTML tag - use Remotion's `<Video>` or `<OffthreadVideo>`
- useCurrentFrame() is relative inside a Sequence - not absolute
- Don't render at higher resolution than needed - it dramatically increases render time
