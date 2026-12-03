# Logic Lab Trainer: Quick Guide

Nine pictures, one minute each. **To share in WhatsApp:** send the [PDF](docs/manual/Logic-Lab-Trainer-Quick-Guide.pdf) or the images in [docs/manual](docs/manual).

**Open online:** https://ishtiaqeee.github.io/logic-lab-trainer/ · **Offline file:** [download/logic-lab-trainer-offline-v1.0.1.html](download/logic-lab-trainer-offline-v1.0.1.html)

---

### 1 · Open the simulator
Online → tap the link. Offline → download the file → double-click it.
<img src="docs/manual/step-01.png" width="540" alt="Step 1: open online or offline" />

### 2 · Know the screen
Power → breadboard → switches (inputs) → LEDs (outputs) → tabs on the right.
<img src="docs/manual/step-02.png" width="540" alt="Step 2: screen tour" />

### 3 · Put an IC on the board
ICs tab → click **7408** → click **across the middle gap**.
<img src="docs/manual/step-03.png" width="540" alt="Step 3: place an IC" />

### 4 · Power the IC
+5 V → red rail → **pin 14**. GND → blue rail → **pin 7**.
<img src="docs/manual/step-04.png" width="540" alt="Step 4: power the IC" />

### 5 · Make wires
Press on a hole → drag → release. Hover to see what is connected.
<img src="docs/manual/step-05.png" width="540" alt="Step 5: make wires" />

### 6 · Switches in, LEDs out
Power ON → flip a switch → watch the LED.
<img src="docs/manual/step-06.png" width="540" alt="Step 6: switches and LEDs" />

### 7 · Let it check your answer
Practice → choose experiment → **Auto-check** → Passed ✓
<img src="docs/manual/step-07.png" width="540" alt="Step 7: auto-check" />

### 8 · Find and fix mistakes
Status box → Checks tab → Show levels.
<img src="docs/manual/step-08.png" width="540" alt="Step 8: fix mistakes" />

### 9 · Save, share and shortcuts
Save / Share → Open → `Ctrl+Z` undo · `Del` delete · `P` power · `L` levels.
<img src="docs/manual/step-09.png" width="540" alt="Step 9: save and share" />

---

## Common questions

| Problem | Fix |
|---|---|
| LED never lights | Is **Power ON**? Are **pin 14 → +5 V** and **pin 7 → GND** wired? |
| Output is always 1 | An input has **no wire**: an unconnected TTL input reads as 1. |
| "Cannot place here" | Put the chip **across the middle gap** and clear of other chips and wires. |
| "That hole already holds a wire" | Use another hole in the **same column** (5 holes are connected). |
| NOR gate looks wrong | The **7402** is different: pin 1 = output, pins 2 and 3 = inputs. |
| Short-circuit LEDs on | Two outputs, or an output and a switch, are wired together. Check the **Checks** tab. |
| My work disappeared | Press **Ctrl+Z**. Work is also autosaved in the same browser. If you opened a share link, use **Open → Restore my previous work**. |

© 2026 Ishtiaq Ahmed. All rights reserved. · [linkedin.com/in/ishtiaqeee](https://www.linkedin.com/in/ishtiaqeee)
