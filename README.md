# CYBORG// — IIT Bombay Tech Summit Landing Page

A single-file, responsive landing page for a cyborg-themed IIT Bombay tech summit, built for the Campus Ambassador program task.

## Design concept
- **Theme**: human augmentation / man-machine fusion, styled as a clinical HUD rather than generic neon-cyberpunk.
- **Palette**: near-black graphite base, warning-red vitals accent, muted bio-teal readout accent, warm bone-white text.
- **Type**: Space Grotesk (display), IBM Plex Sans (body), IBM Plex Mono (data/labels).
- **Signature element**: a vertical "nerve line" running down the left edge of the page — an EKG pulse at the top that settles into a circuit trace, with synapse nodes that light up as each section scrolls into view. It doubles as a scroll-progress indicator (collapses to a top progress bar on mobile).

## Tech
Plain HTML/CSS/JS — no build step, no dependencies beyond Google Fonts. Open `index.html` directly in a browser or serve it statically.

## Structure
- Hero with animated canvas EKG/waveform
- Manifesto + animated "vitals" stat counters
- Role broken into 3 protocols (Recruit / Broadcast / Command)
- Activation timeline (real dates)
- Perks grid
- Apply CTA + footer

Accessibility: visible focus states, `prefers-reduced-motion` respected throughout.
