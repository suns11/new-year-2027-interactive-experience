NEW YEAR 2027 — SHAMS 3D REDESIGN
================================

This update is based on the original uploaded New Year 2027 project. It keeps the existing scene sequence, background tune, 365-day monthly messages, greeting-card flow, and video/share features while upgrading the requested visual scenes.

WHAT CHANGED
(v3: all original 3D scenes kept. Bangladesh map, names, countdown, month timing and replay button fixed; personal link and wish lantern added.)
------------
1. Earth → Bangladesh
   - The Earth scene now displays the line: “তারার দেশ থেকে তোমার কাছে চিঠি”.
   - After the Earth reveal, the camera moves in toward a raised, extruded 3D Bangladesh relief on the globe.
   - The Earth uses surface, normal/relief, and cloud textures when the external texture files load.

2. Floating letter
   - The letter flies in from the star-field, turns gently, and settles in front of the viewer.
   - Bengali handwriting-style Atma font, word-by-word reveal, parchment grain, warm candle glow, and flickering 3D candles.
   - The message is newly written in Bengali and addressed to the visitor's entered name.

3. Twelve month worlds
   - Replaced the previous small floating shapes with twelve distinct 3D planets.
   - Each world has its own procedural surface, atmosphere/cloud shell, orbiting moons, and spiral galaxy dust.
   - Flying birds are hidden during the twelve-month galaxy sequence.
   - Existing month names, messages, and automatic month progression are retained.

4. 365-day journey
   - Added a more detailed 3D Earth with cloud layer and atmosphere.
   - Rebuilt the train, double-decker bus, and rocket with additional 3D geometry and details.
   - Updated the scene wording to “ঘুরে দেখো পৃথিবী”.

5. Interface
   - Previous/Next, sound, and fullscreen controls are grouped at the bottom-right corner.
   - Creator credit is a small “SHAMS” signature in the bottom-left corner.
   - The visitor name field on the first scene remains blank and is used for personalization.

PRESERVED
---------
- Existing scene order and automatic transitions.
- Existing background music implementation (unchanged).
- Existing twelve month messages and month progression logic.
- Existing greeting-card, export, sharing, and video-recording logic.

RUN / DEPLOY
------------
- Keep index.html, textures.js and this README in the same folder.
- Open index.html in a modern browser, or deploy the folder to your existing static hosting service.
- Internet is needed for Three.js/GSAP CDN scripts, Google Fonts, and external Earth textures.
- A browser with WebGL enabled is required for the 3D experience.

TESTING NOTE
------------
- The inline JavaScript passed Node.js syntax validation.
- The existing music code, month message data, and showMonth progression block were compared with the uploaded source and remain unchanged.
- A complete interactive WebGL browser visual test was not available in this environment. Please test the deployed version in Chrome or Edge before replacing the currently live site.


AUDIO FIX (v4)
--------------
- Fixed the mute toggle so other clicks cannot unexpectedly turn audio back on.
- The sound button now controls the single master audio output, including firework effects.
- The page attempts autoplay, but Chrome/Edge/Safari may block sound until the visitor taps or clicks once. This is a browser security rule; no website can reliably force audible autoplay.
