# iOS Implementation Patterns

Load this reference when you need concrete SwiftUI or UIKit directions for adding game feel to an app.

## SwiftUI Patterns

### Pressable controls

Use for primary buttons, cards, chips, and tappable cells.

Typical stack:
- pressed-state scale
- subtle brightness or shadow change
- spring return on release
- optional light impact haptic on successful trigger

Common building blocks:
- `ButtonStyle`
- `configuration.isPressed`
- `.scaleEffect`
- `.animation(.spring(...), value: isPressed)`
- `.sensoryFeedback`

### Count-ups and streaks

Use for scores, completed tasks, streaks, XP, wallet changes, and badge counts.

Typical stack:
- numeric text transition
- brief scale or glow pulse
- optional symbol bounce on milestone boundaries

Common building blocks:
- `contentTransition(.numericText())`
- `symbolEffect(.bounce)`
- `phaseAnimator`

### Celebration moments

Use sparingly for onboarding completion, achievement unlocks, successful saves, and meaningful wins.

Typical stack:
- scale pulse
- ring or glow expansion
- symbol bounce or confetti accent
- success haptic aligned to the peak

Common building blocks:
- `overlay`
- `Canvas`
- `TimelineView`
- lightweight custom particle views

### Rejection and error feel

Use for invalid forms, denied actions, or destructive confirmations that fail.

Typical stack:
- short lateral shake
- red or warning tint flash
- warning or error notification haptic

Common building blocks:
- transient offset state
- `keyframeAnimator` or repeated offset animation
- `UINotificationFeedbackGenerator` bridge when needed

### Camera shake / impact accent

Use for milestone hits, lock-ins, collision-like moments, or dramatic completion states in playful apps.

Typical stack:
- shake the relevant container, not the whole app, in most cases
- keep amplitude low and duration short
- pair with one well-timed haptic at the first impact peak
- optionally add a focal scale pulse, glow, or particle accent

Common building blocks:
- parent container `.offset`
- `keyframeAnimator`
- `phaseAnimator`
- one-shot trigger state

Good defaults:
- duration: `120-220ms`
- amplitude: `4-12pt`
- decaying pattern such as `0, 8, -6, 4, -2, 0`

Avoid:
- repeated shake loops
- strong shake on reading-heavy layouts
- using shake on every ordinary button press

## UIKit Patterns

### Tactile button confirmation

Use:
- `UIViewPropertyAnimator`
- `CGAffineTransform(scaleX:y:)`
- impact feedback generator

Sequence:
1. shrink slightly on touch down
2. trigger action
3. spring back on completion
4. fire haptic on action confirmation

### Snap and settle

Use for cards, draggable views, picker wheels, or panels.

Use:
- spring animator or `CASpringAnimation`
- final position overshoot kept subtle

### Emphasis shake

Use for invalid action or blocked interaction.

Use:
- `CAKeyframeAnimation` on `transform.translation.x`
- keep duration short and amplitude modest

### Container impact shake

Use for stronger impact accents when a panel, card stack, or major success/failure moment should feel tactile.

Use:
- `CAKeyframeAnimation` on the container's `transform.translation.x`
- optional paired scale pulse on the focal subview
- one impact haptic at animation start or first peak

Default pattern:
- values like `0, 8, -6, 4, -2, 0`
- duration around `0.16-0.22`
- remove on completion and return to identity cleanly

### Particle accents

Use for meaningful celebrations only.

Use:
- `CAEmitterLayer`
- short lifetime
- limited particle count

## Haptics Decision Guide

### Prefer feedback generators first

Use:
- `UISelectionFeedbackGenerator` for picker-like state changes
- `UIImpactFeedbackGenerator` for taps, snaps, and locks
- `UINotificationFeedbackGenerator` for success, warning, and error states

### Pairing for camera shake

Use:
- `.light` or `.soft` impact for subtle impact accents
- `.medium` or `.rigid` for lock-in and slam moments
- notification success/warning/error for emotionally clear outcomes

Rules:
- align the haptic with the first shake peak
- keep it to one haptic per shake event
- let the visual and tactile intensity rise together

### Escalate to Core Haptics when:
- the brand explicitly wants a richer tactile signature
- the app has a flagship moment worth custom feel
- a simple generator cannot match the intended rhythm

Do not default to Core Haptics for ordinary button taps.

## Review Heuristics

When auditing a project, mark something as a strong game-feel candidate if:
- the user completed an important action but receives weak feedback
- a state change happens abruptly with no continuity
- a success/error outcome is visible but not felt
- repeated interactions feel flat and identical
- a milestone exists but lands with no payoff

Mark something as a weak candidate if:
- it happens extremely often and stronger feedback would become noisy
- the flow is serious, medical, legal, or finance-critical and delight could feel tone-deaf
- it risks harming comprehension for Reduce Motion users

## Effort Bands

- Low: modifiers, haptics, spring tuning, symbol effects, counter transitions
- Medium: reusable button styles, card transitions, custom feedback wrappers, simple particles
- High: coordinated multi-step sequences, advanced Core Haptics, cross-screen continuity systems

## Accessibility Checks

Before shipping game-feel additions, verify:
- Reduce Motion behavior
- VoiceOver flow is still clear
- haptics are additive, not required
- animations do not hide status text or buttons
- repeated effects do not drain attention from the task
