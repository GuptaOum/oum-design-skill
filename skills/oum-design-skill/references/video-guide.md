# Video guide: motion graphics

Read this for launch videos, showreels and animated explainers.

## Video guide: motion graphics

Two tools make a video from code. Pick one and say why.

| The video is… | Use |
|---|---|
| React-based, edited in a live preview, built from the project's own fonts and components, or one that will be re-rendered with new text | **Remotion** (below) |
| A product reel or showreel with a synthesized score and sound effects, a lyric video, or a quick one-off with no React project | `motion-reel` skill (canvas film, needs ffmpeg, Playwright and `uv`) |

**Remotion** is the tool for motion graphics: every frame is a React component
driven by `useCurrentFrame()`, and `npx remotion render` writes an MP4. It is
not a skill; the skills below come from Remotion itself.

1. **Check:** Node 20.19+ or 22.13+, npm and Git. Look in the folder first,
   hidden files included. If it already holds a Remotion project, use it and
   keep its compositions. If the folder has other work in it (a website, say),
   make the video project in its own new folder, never inside that project.
2. **Create:** `npx --yes create-video@latest --yes --blank --skills my-video`
   scaffolds the blank template and installs Remotion's skills into the project
   under `.agents/skills/` (`remotion-create`, `remotion-studio`,
   `remotion-render`, `remotion-markup`, `remotion-interactivity`, and others).
   If they are missing, run `npx remotion skills add` in the project. They come
   from `remotion-dev/skills` on GitHub and run with full agent permissions, so
   read each `SKILL.md` before following it.
3. **Preview first:** run `npx remotion studio` and keep it running so the user
   watches every edit. In an in-app browser use `--no-open` and open the printed
   URL.
4. **Build:** follow `remotion-create` and `remotion-markup`. Animate only with
   `useCurrentFrame()` and `interpolate()`; CSS `transition`, CSS `animation` and
   Tailwind animation classes don't render. Use `translate`, `scale` and
   `rotate` properties, `Sequence` for scenes, and `fps` from `useVideoConfig()`
   for seconds. Load fonts with `npx remotion add @remotion/google-fonts`. Give
   each composition its own `<Composition>` with an inline `defaultProps`
   object.
5. **Design the frame, not a webpage:** one thing to notice per scene; keep key
   text 80 px from the sides and 100 px from the top and bottom at 1080 wide;
   headline 84 px or larger and supporting text 44 px or larger at 1920 wide.
   Use the project's own colours and fonts.
6. **Render and check:** `npx remotion compositions` lists IDs, then
   `npx remotion render <CompositionId> out/video.mp4`. Always pass the ID.
   Check real frames with `npx remotion render <Id> out/frames --frames=0,60,120
   --image-format=png` and view them. Confirm the MP4 exists, with `ffprobe` for
   size and length. Run `npm run lint`, which also type-checks.
7. **Licence:** Remotion is free for individuals and organizations of up to 3
   people. Anyone else needs a paid licence (`remotion.dev/docs/license/pricing`).
   Tell the user before delivering a commercial video and check, don't assume.

Other Remotion skills load only when the job needs them: captions and subtitles,
maps and routes, audio visualization, transitions, 3D, Lottie, Elements
(reusable video components), and `remotion-upgrade` for version changes.

### Directing a motion-graphics video (any tool)

For a web designer this is how to make a hero loop, a product demo, a launch
video, a case-study reel or a social cut. Work in four steps: **ingredients,
storyboard, build, sound.** Three levels, each adds to the one before:

1. **Prompt only:** the agent builds the whole film from your assets.
2. **Add outside tools:** AI voice-over, generated music, your own cut-out
   images animated with a puppet or parallax effect.
3. **Add 3D:** a free 3D program such as Blender, driven by the agent in the
   background (`blender --background --python scene.py`), gives real lighting,
   materials and camera moves for a product shot. Shapes-only scenes look flat.

Rules that raise quality (from a practitioner's walkthrough; they are one
author's tested opinions, so keep what the user's eye agrees with):

1. **Real, high-resolution references.** Give the logo as a clean high-res file
   and real screenshots of the interface. Without them the agent redraws a fake
   logo or app, and a logo cropped from a screenshot looks bad.
2. **Storyboard first, numbered, and approved** before any animation is built.
   It costs far less to change a storyboard than a render.
3. **Every shot becomes the next one.** Say "no cross-dissolves": a shape turns
   into the next shape, an object morphs into the next object, so the film is
   one continuous motion, not shots stacked.
4. **Keep the action in the dead centre** so the eye never has to jump; effects
   happen around it.
5. **Always something moving**, even a slow camera drift, or the film goes stale.
6. **Visuals first, sound last.** Changing the animation later breaks the sound
   timing.
7. **Shallow depth of field** (ask for it by name) blurs the background and gives
   a shot-on-camera look.
8. **Text:** each word slides up into place, one after another. No bouncing, no
   letter-by-letter fades.
9. **Voice-over after the cut.** Finish the animation at its exact length, then
   write words that fit those shots and generate the voice (an ElevenLabs
   connector works; it needs an account). For music, have the agent write the
   prompt for the exact length (Suno is one option; account needed).
10. **Sound effects:** use a licensed pack placed at the right moments; check
    the licence before commercial use.
11. **3D: light it like a studio,** not from one point, and compare the render to
    the real product, checking every detail (the walkthrough's first AirPods
    render had parts cutting through each other).
12. **Direct it.** A short generic prompt gives a generic film. Describe the
    idea, each transition, the camera and the end frame. To land on a real
    photo, give that photo as the exact last frame.

For the web: export a short loop, compress it, add a poster frame, mute it, and
pause it off screen (see "Before you ship").
