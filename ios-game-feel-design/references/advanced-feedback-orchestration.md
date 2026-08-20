# Advanced Feedback Orchestration

Load this reference for repeated game actions, multimodal feedback, staged result screens, tutorial demonstrations, or SwiftUI screens backed by SpriteKit or SceneKit.

## Model Occurrences, Not Just Values

A durable value such as score, combo, selected item, or phase does not always identify a feedback occurrence. Two consecutive misses may produce the same payload, a correct action may not change score, and a reset may reuse an earlier value.

Represent a one-shot occurrence with:
- a semantic payload that explains what happened
- an occurrence token that changes every time it happens

```swift
enum PlayFeedback: Equatable, Sendable {
    case none
    case released
    case resolved(Resolution)
}

@Observable
final class GameSession {
    private(set) var lastFeedback = PlayFeedback.none
    private(set) var feedbackSequence = 0

    private func emit(_ feedback: PlayFeedback) {
        lastFeedback = feedback
        feedbackSequence += 1
    }
}
```

The session owns the meaning. Presentation layers independently map it to sound, haptics, SwiftUI animation, or renderer effects. This avoids pushing view-specific flags into game rules and lets several consumers respond to the same occurrence.

Use a UUID when identity is naturally tied to a result or presentation. Use an integer sequence for frequent events. Consumers should ignore stale or already-applied tokens.

## Map One Event Across Channels

Build a small feedback matrix before implementation:

| Outcome | Visual | Haptic | Sound | Timing |
|---|---|---|---|---|
| selection | highlight or press | selection | quiet tick | immediate |
| correct | snap, pulse, or green reveal | light/medium impact | short rise | at resolution |
| perfect | larger focal pulse or burst | heavy/rigid impact | distinct bright cue | at contact peak |
| recoverable miss | localized shake or rejected item | warning | short fall | immediate |
| milestone/recovery | flourish or expanding ring | success | reward cue | after a small setup beat |
| terminal failure | collapse/fade, then overlay | error | failure cue | after causal impact |

Choose a single lead channel for the moment. The other channels support it; they should not each run an unrelated flourish.

## Align Feedback to the Causal Peak

Input time and impact time are often different. If an object travels, a projectile fires, a card flips, or a gate resolves, split the response:

1. acknowledge input immediately with press/selection feedback
2. animate travel or anticipation
3. fire impact sound and haptic at visual contact
4. update the resolved state or reward
5. show the result overlay after the scene has had time to land

Derive the delay from the same travel duration or resolution model used by the animation when possible. Avoid unrelated magic delays in several layers. A modest fixed delay is reasonable when the visual duration is fixed and colocated with the handler.

Use cancellable tasks for delayed work:

```swift
.task(id: session.result?.id) {
    guard session.result != nil else { return }
    do {
        try await Task.sleep(for: .milliseconds(500))
    } catch {
        return
    }
    withAnimation(.spring(duration: 0.5, bounce: 0.15)) {
        isShowingResult = true
    }
}
```

Do not let delayed feedback from an old round leak into a restart, navigation change, or backgrounded scene.

## Build an Intensity Ladder

Map domain quality to a deliberately limited set of tiers. For example:

```text
release < valid landing < perfect landing < milestone < terminal success
recoverable miss < final miss < terminal failure
```

Increase only a few dimensions at each tier:
- motion amplitude or focal scale
- haptic weight/category
- sound brightness, pitch movement, or note count
- particle count, glow radius, or effect duration

Do not increase every dimension simultaneously for common events. Keep routine actions fast enough for expert play and save the strongest combination for rare outcomes.

## Centralize Semantic Sound

Route short sounds through a shared service or environment dependency rather than calling low-level audio APIs from every view.

The service should usually:
- expose semantic effects instead of filenames
- prepare frequently used players before the first critical interaction
- restart short one-shot sounds from the beginning
- apply per-effect minimum intervals; frequent selections need a shorter interval than victory or reward cues
- support cancellable delayed playback or let the orchestration task own the delay
- choose an audio-session category and mixing policy intentionally

Avoid generating or shipping procedural tones by default. The reusable lesson is the semantic library, timing, preparation, and cooldown architecture; asset creation depends on the product's audio direction.

## Stage Rewards Without Trapping the User

A strong result sequence often follows this rhythm:

1. dim or settle gameplay
2. reveal hero/title
3. reveal quality indicators or stats
4. count the reward with a numeric transition
5. punctuate the final number with one success haptic and reward sound
6. reveal or enable actions

Disable hit testing only while an early tap would corrupt the sequence. Keep the total blocking interval short, make task cancellation exit safely, and expose actions immediately for Reduce Motion when the staging is not essential to comprehension.

For count-ups, bound the total duration. Compute the step interval from the reward size and clamp it so large values do not produce excessively long or impossibly fast loops. The final value should get more emphasis than every intermediate tick.

## Separate Ambient Motion from Feedback

Ambient motion creates energy but must not compete with task feedback.

Use ambient layers for low-contrast particles, scan lines, glow drift, or parallax. Keep them:
- non-interactive
- visually quieter than event effects
- independent from game-rule state
- paused or reduced when the scene is inactive
- replaceable with a static composition under Reduce Motion or constrained performance

Event feedback should be short, local, and causally attached to the user's action or game outcome.

## Teach Through a Cancellable Demonstration

For a novel drag, tilt, hold, or spatial gesture, a short self-demonstration can communicate the affordance better than text.

The demonstration should:
- run once or only while the user has not interacted
- use the actual interaction geometry
- stop immediately when touch or drag begins
- hand control to the user's gesture without snapping back through their input
- settle with the same spring used by the real interaction
- avoid looping attention motion at a distracting cadence

When gesture and device-motion input coexist, freeze the current tilt at gesture start, disable sensor-driven changes during the drag, recenter after release, and resume sensor input only after the spring settles.

## Synchronize Hybrid Renderers

For a SwiftUI shell with SpriteKit or SceneKit content:

1. send a durable snapshot containing board/scene state and presentation identity
2. send the last semantic event plus occurrence token
3. rebuild nodes only when layout, trial, or presentation identity changes
4. otherwise apply the new one-shot event when the token advances
5. replay transient effects with action keys so an older shake or pulse is replaced cleanly
6. remove temporary rings, particles, labels, and nodes after their lifetime

Let the renderer own dense node animation and collision choreography. Let SwiftUI own navigation, HUD, dialogs, accessibility-level alternatives, and result presentation unless there is a strong reason not to.

## Lifecycle and Accessibility

Every long-running or delayed effect needs a stopping condition:
- pause when the app or scene is inactive
- stop on completion, dismissal, retry, or phase change
- check task cancellation after sleeps
- prevent an old event from applying to a rebuilt scene

Reduce Motion should produce a coherent alternate timeline. Prefer immediate final state, opacity, color, and concise haptic/sound confirmation over large travel, repeated pulses, parallax, or staged scanning. Never make haptics, sound, or particles the only way to distinguish success from failure.
