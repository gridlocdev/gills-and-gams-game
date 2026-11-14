# Features

Gills & Gams is a 3D soccer game where two large fish, standing on hairy human legs, try to kick a ball into a net. The pitch is small on purpose, so matches are about positioning, movement tech and timing rather than chasing the ball. After every goal both fish mutate, so no two matches play the same way.

## At a glance

- **Two fish, four legs, no dignity.** The Codfather vs. Bass Ackwards, with googly eyes, pectoral-fin arms, lips, striped socks, sneakers and individually rendered leg hairs.
- **Movement tech.** Wavedashes, belly-flop dives, belly slides, Flop Hops, wall kicks, double jumps and overhead Scissor Shins volleys that chain together.
- **Physical combat.** Kick your opponent's shins, flop-tackle them, or spin into a tail slap.
- **Mutations between goals.** Both fish pick one of 19 upgrades after every goal, like *Thunder Thighs*, *Banana Fins* (curving shots), *Unwashed Socks* or *Seaweed Curtain*. The fish that got scored on gets an extra option.
- **1 player vs. ROBO-TROUT** (a CPU opponent), **2-player couch**, or **2v2 School Rumble** for 1-4 players on a slightly bigger pitch, where any player slot without a controller is filled by a CPU.
- **Training Room.** Practise with a live input display, input history with millisecond timings, a 13-move tech checklist, wavedash timing feedback and a practice dummy.
- **Controllers screen**, console style: see which device controls which player, move them between players, and watch live readouts of every button being pressed or held.
- **Controller support** for Xbox, PlayStation and Switch-style pads, with matching button prompts ([Kenney](https://kenney.nl) icons) and hot-plugging. Rumble goes through raylib and isn't supported on macOS yet.
- **Barry Barracuda**, a commentator with 31 years' experience and zero payslips.
- **No asset files for art or sound.** Everything is drawn from raylib primitives and every sound effect is synthesised at startup.

## Screenshots

| | |
|---|---|
| ![Title screen with menu over a live CPU-vs-CPU demo match](images/title.webp) | ![Goal celebration with confetti and commentary](images/goal.webp) |
| **Title screen**: a CPU match plays in the background | **GOOOOAL!**: slow-mo, confetti, and a commentator who has opinions |
| ![Mutation draft with upgrade cards for both players](images/mutations.webp) | ![Training Room with grid floor, input display and tech checklist](images/training-room.webp) |
| **Locker Room Mutations**: pick an upgrade after every goal | **Training Room**: grid room, input display and tech checklist |

## How a match works

First to **5 goals** wins. After each goal, every fish picks a mutation, then play resumes from kickoff.

Holding kick draws an aim arrow on the ground. Tap it for a quick, low pass, or hold until the arrow glows for a lofted, full-power shot. See [Controls](controls.md) for every key and button.

## Movement tech

| Tech | How |
|---|---|
| **Wavedash** | Dash within 150 ms of landing from a jump. Faster dash, cheaper cooldown. |
| **Dive** | Dash while airborne to belly flop forward. |
| **Belly Slide** | Land a dive. You slide along the grass. |
| **Flop Hop** | Jump during a belly slide to launch with bonus speed. Chain it: jump, dive, hop, dive... |
| **Wall Kick** | Jump while touching a wall in mid-air. Refreshes your air jumps. |
| **Scissor Shins** | Kick in mid-air for an overhead volley. |
| **Flop Shot / Flop Tackle** | Slide or dive belly-first into the ball or the other fish. |
| **Shin Kick** | Kick the other fish when the ball isn't in range. Stuns them. |
| **Tail Slap** | Spin attack: knocks the ball away and flattens anyone nearby. |

The **Training Room** (on the title screen) is the best place to learn these. It ticks off each move as you land it and tells you exactly how many milliseconds you missed a wavedash by.

## Mutations

After each goal, both fish pick one of these. The fish that got scored on gets an extra option. A fish can have each mutation marked *(unique)* only once; the others can be picked again.

<details>
<summary><strong>All 19 mutations</strong></summary>

| Mutation | Effect |
|---|---|
| Calf Implants | +12% run speed |
| Extra Leg Hair | +8% run speed, much hairier legs |
| Thunder Thighs | +22% kick power, visibly thicc |
| Spring-Loaded Shins | +18% jump height |
| Bonus Knee | +1 mid-air jump |
| Espresso Gills | Dash cooldown -30% |
| Mucus Coat | Belly slides go further, Flop Hops launch harder |
| Big Boned | +15% size, harder to knock around |
| Sticky Toes | Ball clings to your feet while dribbling *(unique)* |
| Banana Fins | Kicks curve toward your held sideways input *(unique)* |
| Slap Deluxe | Tail Slap: +30% range, +50% stun, faster cooldown |
| Parkour Training | Wall Kicks go higher and refresh your dash *(unique)* |
| Fish Oil | Charge kicks 40% faster |
| Scissor Shins | Mid-air kicks +45% power |
| Unwashed Socks | Opponents near you move 15% slower *(unique)* |
| Seaweed Curtain | Your goal shrinks 12% |
| Cannonball Belly | Dives & slides hit the ball and fish 40% harder |
| Stilts (Organic) | Legs 18% longer: taller, bigger strides |
| Home Waters | +25% speed in your own half *(unique)* |

</details>
