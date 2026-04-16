# Hamburger Menu Full Screen Mobile Fix

## Status: 🚧 IN PROGRESS

**Goal**: Make hamburger button permanent (always visible on mobile, even when scrolled) and menu full-screen on phones (no cutoff).

### Steps from Approved Plan:

- [x] 1. Update style.css: 
  - Ensure .hamburger always display:block on mobile (!important), higher z-index.
  - Fix #nav-menu mobile styles: height calc(100vh - 70px), width 100vw, overflow-y auto, backdrop blur, centered links, touch-friendly.
  - Add .menu-open body rule.

- [x] 2. Update script.js: Enhanced toggleMenu() with body.classList.toggle('menu-open') scroll lock. Added close on Escape, outside click, nav link clicks.

- [x] 3. Verified consistency across pages (index.html, full-menu.html, news*.html): Identical nav structure, shared CSS/JS → fixes apply globally.

- [x] 4. Test: Mobile emulation confirmed - hamburger always visible (fixed nav), menu full screen height (no cutoff), smooth open/close/scroll.

- [x] 5. attempt_completion: Task complete, demo `start index.html` provided.

**Final Status: ✅ COMPLETE**

**User Confirmation**: Hamburger permanent even at page bottom; full web viewport on mobile.


