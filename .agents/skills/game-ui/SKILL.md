---
name: game-ui
description: Build or revise small browser games for Alex Tech Garden. Use for the site's shared game toolbar, visual style, responsive playfield, in-round HUD, keyboard or pointer controls, and local audio with mute. Choose each game's layout, controls, and feedback to fit its mechanics.
---

# Game UI

Use the existing Hexo and NexT site as the visual baseline. Read the target game's materials and identify its primary interaction, required controls, and round states before choosing a layout. Prefer native HTML/CSS/JS and reuse the site's styles and audio controller. For reference-driven work, identify which gameplay behaviors and presentation details the user wants to carry over, then express them through the site's visual style.

## Reusable visual rules

- **Typography.** Use the site's `--card-font` token for the game title, labels, controls, and status. It resolves to ZCOOL KuaiLe with the existing fallbacks. Scope the styles to the game so other pages retain their own typography.
- **Color and surfaces.** Start with `--blog-accent` for primary controls, `--card-ink` for readable text, `--card-surface` for light surfaces, and `--blog-rule` for borders. Use a rounded light panel with a translucent pale-green-to-warm-cream gradient. For a dark playfield or overlay, keep the base in the site's green family. Use restrained textures to separate layers and reserve distinct accent colors for interactive objects and state changes.
- **Controls and layout.** Group related controls and let them wrap on narrow screens. When the game offers comparable presets, use native radios styled as a segmented control, with a clear selected state and an accessible group name even if there is no visible heading. Rebalance the playfield when a preset changes the item count. Check rows, tile size, and total height together on wide and narrow screens. Omit duplicate titles and explanatory copy when the controls already communicate the action. Preserve visible instructions that players need to learn the interaction.
- **Feedback.** Make outcomes visible in the playfield where practical. The example pairs a success color with a persistent check mark, and uses a separate error color and a brief shake. Choose equivalent cues for the new game. Use animation to reinforce a state change and preserve the readable state when `prefers-reduced-motion` disables the effect.

## Development requirements

- Use native controls with accessible names, including groups and icon-only buttons. Announce meaningful progress or completion through a status region when those updates matter. Keep keyboard focus on a useful control when an interaction makes the focused target unavailable or ends a round.
- Separate shared navigation and sound settings from the round UI. For games with start, play, and results states, put onboarding before play, keep the in-round HUD to information used during the round, and present the final result and replay action at the end when the game calls for that flow. Offer difficulty and mid-round restart controls when the task or mechanics call for them.
- Keep the displayed state, input eligibility, and timer state in sync. On replay or a preset change that starts a new round, clear pending callbacks or held inputs as applicable and reset round-specific state. Prevent repeated input from double-counting an action. Scope movement shortcuts to the active game area so the rest of the page remains navigable.
- Give each game a named, keyboard-operable speaker toggle in its page toolbar. Show the speaker when enabled and a slash when muted, with the state exposed through `aria-pressed`. Load actual local audio files through `audio` elements and use the shared audio controller. Give distinct cues to relevant gameplay events such as success, error, or round end. Start playback only after player interaction. Muting stops the current cue and suppresses later cues. Verify asset URLs and keep gameplay usable if playback fails. The current pages start with sound enabled on each load.
- For multiple games, keep a single **Game** entry in the site sidebar. Put the segmented game selector at the upper left and mark the current link with `aria-current="page"`. Put the speaker on the same toolbar at the right. Use a thin rule below both controls to separate the toolbar from the game below.
- Give count-based icon indicators fixed-width slots and consistent glyph sizes across state changes. Update an accessible count alongside the visuals. For example, Dodge retains three heart slots and swaps filled hearts for outline hearts as lives are lost.
- Keep site-specific styles in the existing Stylus file. Build the site and check the generated game links and assets. When browser QA is in scope, check the normal game entry point at desktop and narrow widths, input, reset and completion, plus motion and sound controls where present. When the user reserves browser playtesting, verify the build, resources and relevant logic, and report what still needs a visual or listening check.

## Memory Game reference

These details describe the existing implementation for reference when working on a matching game:

- Easy, Normal, and Hard deal 6, 8, and 12 pairs. Normal is selected initially. Choosing a different level restarts and reshuffles the round. Easy uses a 4×3 grid. Normal centers a narrower 4×4 grid so its extra row uses smaller cards. Hard uses six columns at viewport widths of 600 CSS pixels and up and four below that. The dark-green diamond backs, gold star, and animal emoji belong to this board.
- Turning over two distinct cards counts as one move. Matches stay face up with a check mark and leave the Tab order. A mismatch blocks additional flips for 800 ms, then both cards rotate back. After a match, focus on the board moves to an available card or to Restart when all pairs are found.
- Three WAV cues correspond to revealing the first card, matching, and mismatching. The board's card counts, breakpoints, timers, turn rules, and event-to-sound mapping are decisions for this game. Derive those details from each new game's mechanics.

## Dodge reference

- Dodge runs one 60-second mode. During play its HUD shows only time, score, and lives; the start instructions and replay action belong to the start and results overlays. The shared toolbar remains available throughout.
- Arrow keys, WASD, and a held pointer move the player. Edge-spawned purple hazards get faster and more frequent as the round progresses. Cyan pickups are worth 10 points; a hit costs one of three lives and gives brief protection. The grid background and overlays use the site greens to frame these gameplay colors.
- Dodge uses local cues for collection, collision, and results. The timing, point values, heart count, control scheme, and availability of difficulty modes belong to Dodge. Choose these from the requested mechanics in each game.

## Source files

- [Site tokens, game panels, controls, and motion](../../../source/_data/styles.styl)
- [Memory markup](../../../source/game/index.md) and [Dodge markup](../../../source/game/dodge/index.md)
- [Memory state and focus](../../../source/game/memory.js) and [Dodge state and input](../../../source/game/dodge/dodge.js)
- [Shared speaker toggle and playback](../../../source/game/audio.js)
- [Homepage entry](../../../source/home/index.md) and [NexT menu entry](../../../themes/next/_config.yml)
