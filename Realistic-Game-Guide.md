# How to make a game feel real

**A practical guide for any genre, engine or coding assistant**

Pick an action the player repeats. Make the world respond to it in a way the player can predict. A pixel-art character can feel heavy through a planted foot and a bent knee. A detailed 3D character can feel weightless if the same foot slides through the floor.

## Start with one playable moment

Try this request in your coding assistant. Replace the words in brackets.

> Build or improve [game] for [device and controls]. Keep [style and constraints]. Focus on [one action] in [one location]. I want the player to feel [specific quality]. Show that through [visible cause and effect]. Test [normal action], [interruption] and [retry]. Preserve [features]. Implement the changes and tell me what you verified.

**Example**

> Improve pushing crates in my side-scrolling puzzle game. Keep the pixel art and keyboard controls. The player should lean into a heavy crate immediately, then move it slowly. Stop it at walls. If I release the key halfway through a push, the hands should detach cleanly and the crate should settle. Check that restarting restores the puzzle and that every solution still works.

## Use the skill

| Tool | Example request |
|---|---|
| Codex | `$realistic-game Improve the feel of jumping and landing. Keep the current jump distance.` |
| Claude Code | `/realistic-game Inspect why my town feels empty. Improve one market street and test it at two times of day.` |
| Any assistant that accepts text | Paste the contents of `Universal-Game-Prompt.txt` followed by your brief. Attach the relevant files or open the project if the tool supports it. |

For another computer, unpack the ZIP. Keep the whole `realistic-game` folder together. For a single project, put it inside [Codex’s project skills folder](https://developers.openai.com/codex/skills/) at `.agents/skills/` or [Claude Code’s project skills folder](https://code.claude.com/docs/en/skills) at `.claude/skills/`. The file directly inside the skill folder should be `SKILL.md`. Start a fresh session if the skill does not appear.

## 1. Decide which kind of realism matters

| Goal | What the player notices | First test |
|---|---|---|
| Photographic detail | Size, lighting and surface response | Compare one gameplay view with a reference shot from a similar height. |
| Physical weight | Momentum, contact and recovery | Start, stop and reverse direction. Watch the feet or wheels. |
| Living characters | What people see, remember and do | Leave an NPC’s sight. Check what they could reasonably know. |
| Believable systems | Consistent causes and consequences | Follow a resource through a complete transaction and a reload. |
| Emotional credibility | A motive expressed through action | Remove the dialogue. Does the player still understand what changed? |

Choose a primary goal for each pass. A strategy game may benefit most from a visible supply chain. A sports game may benefit most from the instant a foot meets the ball.

## 2. Build a small complete example

For a new game, make one short sequence with a goal, a choice, a consequence and a way to try again. For an existing game, use a saved position you can return to. Keep the camera, starting state, lighting and input sequence consistent when comparing versions.

For a stealth game, one room, a guard, a noisy floor and an exit are enough to test whether sound, sight and cover make sense. Expand the level once players can tell why they were spotted.

## 3. Fix what the player sees most

**Scale and composition.** Pick a familiar object as a ruler. Compare a character’s hand with a handle or a chair with a table. View the scene at normal gameplay size. Check that the player can find the exit and distinguish usable objects from scenery.

**Lighting.** Identify the main light source. Check which surfaces face it, where shadows fall and whether objects touch the ground. Temporarily disable glow, fog and blur to isolate problems. Bring effects back individually when they help the scene.

**Materials.** Move the camera or a light. Painted wood, rubber and polished metal should catch the light differently. In 3D, roughness controls how sharp a reflection looks. Check texture scale and seams before increasing resolution. In 2D, use consistent highlight placement, shadow shapes and pixel density.

**Local detail.** Place wear where something happens. A shop entrance might have scuffed flooring near the door, a dry patch under the awning and boxes stacked beside the delivery entrance. Leave quiet areas so the player can read the scene.

## 4. Make actions convincing in motion

Watch the same action slowly, then play it at normal speed.

1. **Input** — What changes as soon as the button is pressed?
2. **Contact** — Does the visible impact happen when the game registers it?
3. **Consequence** — Does the target react in the expected direction and amount?
4. **Recovery** — When can the player act again? What happens if they interrupt?

For a tennis serve, compare the racket position, ball direction and impact feedback at the exact hit. For a card game, follow the selected card through payment, resolution and discard. In both cases, double input must produce only the allowed number of outcomes.

## 5. Tell a little story through the rules

Give someone a goal, put an obstacle in the way, then let the player change something visible.

**Example — a village after a storm.** A baker needs flour. The mill has stopped because debris blocks the waterwheel. The player clears the channel, the wheel turns and the bakery opens the following morning. A fresh loaf appears on the player’s doorstep.

The wheel, the shop hours and the loaf tell the story. A single line of dialogue can add personality. Check what happens if the player returns early or reloads after clearing the channel.

## 6. Compare versions fairly

Capture the same view twice and replay the same movement. A still image reveals scale and light. A moving sequence reveals sliding, flicker, input delay and camera problems. If the assistant cannot run the game, provide a screenshot and a short clip for review. Keep untested changes labeled.

| Check | What to record |
|---|---|
| Visuals | One matched view, one close interaction and one view at normal play distance |
| Controls | Normal action, rapid repeat, interruption and recovery |
| World state | Success, failure, retry and save/load where supported |
| Performance | Device, resolution, quality level and frame times during the same busy sequence |
| Accessibility | Whether key feedback survives mute, reduced motion and loss of color cues |

At 60 frames per second, each frame has about 16.7 milliseconds. At 30, it has about 33.3. Watch for individual slow frames. A smooth average can hide a hitch when the player enters a new area.

## Follow-up prompts

**For a critique**

> Review this scene from the player’s viewpoint. Rank the three most distracting inconsistencies. For each, separate what you observed from what you suspect. Give me one quick test. Leave the files unchanged.

**For a focused repair**

> Implement the highest-impact fix in the existing project. Keep the art style, controls and save format. Compare the same sequence before and after. Check for regressions and explain any tradeoff.

**For the next level**

> Apply the proven improvements to the remaining locations. Keep each place distinct through its purpose, layout and signs of use. Recheck performance in the busiest area.

**Finish a pass when** the intended action reads clearly, the player can predict its outcome, and the game still runs well on the target device. Keep a short record of the change, the evidence and any remaining uncertainty.
