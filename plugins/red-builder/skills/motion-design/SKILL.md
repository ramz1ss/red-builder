---
name: motion-design
description: "Plan and build general website animation: hover and focus states, entrance transitions, micro-interactions, loading states, and page transitions, with reduced-motion support and smooth performance. For scroll-driven effects use scroll-motion. Use when a site needs animation."
---

# Motion design

## Steps

1. Ask what the motion should achieve: feedback, guidance, delight, or brand feel. Skip motion with no purpose.
2. Choose the effects: hover and focus feedback, entrance transitions, button and form feedback, loading indicators, menu and modal transitions.
3. Set timing: short durations for feedback (about 100 to 200 ms), longer for larger transitions (about 250 to 500 ms), with easing that starts quickly and settles gently.
4. Animate `transform` and `opacity` where possible to keep motion smooth.
5. Respect `prefers-reduced-motion: reduce` by removing or simplifying non-essential motion.
6. Keep focus states visible, and never hide content permanently behind an animation that might not run.
7. Test on desktop and mobile, and check for jank with the browser performance tools.
8. Show a preview or recording for approval before publishing.
