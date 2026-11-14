# Controls

|        | Player 1 | Player 2 | Controller |
|---|---|---|---|
| Move | `W` `A` `S` `D` | Arrow keys | Left stick / d-pad |
| Kick (hold to charge) | `B` or `E` | `L` | X / Square, or RT / R2 |
| Jump (press again in mid-air) | `V` or `Space` | `;` | A / Cross |
| Dash (dive when airborne) | `N` or `Left Shift` | `K` | B / Circle, or RB / R1 |
| Tail Slap | `C` or `Q` | `J` | Y / Triangle, or LB / L1 |
| Pause | `Esc` or `P` | | Start / Options |

**With no controllers connected**, the keyboard works like this: WASD (and in VS ROBO-TROUT and the Training Room, the arrow keys too) controls P1.

**With any controller connected**, only controllers play by default: the first controller is P1, the next is P2, and so on. To play on the keyboard alongside controllers, choose **CONTROLLERS** on the title screen and push left/right on the keyboard (`A`/`D` for WASD, `←`/`→` for the arrows) to give it to a player. Push left/right on a controller to move it between players the same way. Your choices stick until you reset them (`R`, or hold Select).

- **Couch 1v1:** a player with nothing assigned falls back to their keyboard layout (WASD for P1, arrows for P2).
- **2v2:** P1 + P2 are red, P3 + P4 are blue, and any player with nothing assigned is played by the CPU.

Holding kick draws an aim arrow on the ground. Tap it for a quick, low pass, or hold until the arrow glows for a lofted, full-power shot.

## Controllers on macOS

On macOS, Xbox, PlayStation and Switch-style controllers are read through Apple's GameController framework, which needs no special permissions. Pair them in **System Settings → Bluetooth**. If a controller isn't working, run the built-in diagnostics:

```bash
just controllers   # or: dotnet run -- --controllers
```

It shows each controller the game sees, with live stick, trigger and button readouts, and what macOS itself reports, plus a plain-English verdict for each device.

Rumble isn't supported yet for controllers read through the GameController framework (it needs Apple's CoreHaptics). That would make a good first contribution.

