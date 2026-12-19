# iOS, Android and presentation guides

Read this for native phone apps and slide decks.

## iOS guide

Follow Apple's Human Interface Guidelines and check current docs.

- Structure: tab bar for top-level areas, navigation stack for depth, sheets
  for focused tasks; large titles where they help.
- Touch targets at least 44×44 pt; respect safe areas and the home indicator.
- System fonts with **Dynamic Type**, system colours, SF Symbols, light and
  dark mode.
- Keep standard gestures (swipe back); motion should be interruptible.
- Verify in the simulator on a small and a large iPhone, largest text size,
  dark mode, and with VoiceOver labels.

## Android guide

Follow Material Design 3 and check current docs.

- Structure: bottom navigation bar (3–5 destinations) on phones, navigation
  rail or drawer on larger screens; top app bar; one floating action button
  only for the main action.
- Theme with colour roles (primary, surface, on-surface…), dynamic colour
  where it suits the brand, the Material type scale, an 8 dp spacing grid.
- Touch targets at least 48×48 dp; draw edge to edge and handle system bar
  and keyboard insets; support the back gesture.
- In Jetpack Compose use `MaterialTheme` and Material 3 components rather
  than hand-drawn ones; don't copy iOS patterns.
- Verify in an emulator at two screen sizes, large font scale, dark theme and
  with TalkBack labels.

## Presentation guide

- Ask who is in the room, how long, and the one thing they should decide.
- Write the storyline before any slide: problem → what you do → proof → plan →
  ask. One idea per slide; each headline is a full claim, not a topic.
- Few words, large type (nothing under 24 pt), one grid, two fonts at most,
  one accent colour, real images and honest charts with labelled axes.
- Build in what the user needs: `.pptx` (python-pptx), web slides (reveal.js)
  or Figma / Canva if connected.
- Verify by rendering every slide and viewing it small: if the headlines alone
  don't tell the story, rewrite them. Never invent numbers, customers or logos.
