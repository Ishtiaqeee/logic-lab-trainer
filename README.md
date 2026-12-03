<p align="center">
  <img src="icons/icon-192.png" width="96" alt="Logic Lab Trainer icon" />
</p>

<h1 align="center">Logic Lab Trainer</h1>

<p align="center">
  <b>Practise your Digital Logic Design lab on a virtual trainer board: in the browser, on any device, even offline.</b><br/>
  Breadboard · 74xx ICs · data switches · LEDs · logic probe · automatic truth-table checking
</p>

<p align="center">
  <a href="https://ishtiaqeee.github.io/logic-lab-trainer/"><b>▶ Open online</b></a> &nbsp;·&nbsp;
  <a href="download/logic-lab-trainer-offline-v1.0.1.html"><b>⤓ Download offline version</b></a> &nbsp;·&nbsp;
  <a href="USER_MANUAL.md"><b>📘 Quick guide</b></a>
</p>

<p align="center">
  <img src="docs/manual/step-02.png" width="420" alt="Screen tour" />
  <img src="docs/manual/step-07.png" width="420" alt="Auto-check" />
</p>

---

## Why students like it

- **Feels like the real trainer.** Power switch, +5 V/GND, 8 data switches, 8-bit LED display, pulse switches, TTL clock, 3-state logic probe and short-circuit indicators.
- **Real chip behaviour.** 7400, 7402, 7404, 7408, 7410, 7411, 7432, 7486, 7474, 7476, 7483, 74138, 74151 and 74153 follow their datasheet pinouts. A chip works only when pin 14 = +5 V and pin 7 = GND, unconnected inputs read as 1, and shorts are flagged.
- **Checks your work.** Pick an experiment (gates, De Morgan, K-map, adders, MUX/DEMUX, latch, flip-flop) or type your own function, e.g. `AB' + C` or `m(1,3,6,7)`. Auto-check tests every row of the truth table.
- **Explains mistakes.** It shows unpowered chips, floating inputs, output conflicts and reversed ICs. Hover any hole to see everything connected to it.
- **Two editions.**

  | | Online | Offline |
  |---|---|---|
  | Use without installing | ✓ | ✓ |
  | Works with no internet | ✓ (after first visit) | ✓ |
  | Install as an app | ✓ | — |
  | Share circuits as links | ✓ | as a file / text |
  | Always the newest version | ✓ | download again |

## How to use it (60 seconds)

1. **ICs** tab → click an IC → click the breadboard **across the middle gap**.
2. Wire **+5 V → red rail → pin 14** and **GND → blue rail → pin 7**.
3. Drag wires from the **switches** to the inputs and from the output to an **LED**.
4. **Power ON**, flip the switches, then **Practice → Auto-check**.

Full illustrated guide: **[USER_MANUAL.md](USER_MANUAL.md)**. To share it with your class, send the **[PDF guide](docs/manual/Logic-Lab-Trainer-Quick-Guide.pdf)**.

## Privacy

The simulator runs entirely in your browser. It has **no accounts, no tracking, no ads and no analytics**, and it sends no data anywhere. Your circuits are saved only in your own browser and in files you choose to download.

## Verify the offline file

Only download the offline version from this repository. Its SHA-256 for v1.0.1 is:

```
bc2a395711ca837024990d206cc1cae2504b06448b73d53cd35d6ff318846b30
```

On Windows run `certutil -hashfile <file> SHA256`; on macOS or Linux run `shasum -a 256 <file>`. The About box inside the app shows build `77ad57d6f9-mx7vlpx0`.

## Support the project

If it helped you, please **⭐ star this repository** and share the **link** (not a copy) with your classmates. It helps other students find it and supports the author.

## Author

**Ishtiaq Ahmed**, Department of Electrical and Electronic Engineering, Metropolitan University, Sylhet, Bangladesh.
[linkedin.com/in/ishtiaqeee](https://www.linkedin.com/in/ishtiaqeee)

## How to cite this work

If this tool helped your study, teaching or research, please cite it. On GitHub you can also use the **"Cite this repository"** button (top right of the repository page), which reads [`CITATION.cff`](CITATION.cff).

**IEEE**

> I. Ahmed, *Logic Lab Trainer: a virtual digital-logic trainer board for DLD lab practice*, version 1.0.1, 2026. [Online]. Available: https://ishtiaqeee.github.io/logic-lab-trainer/

**APA (7th edition)**

> Ahmed, I. (2026). *Logic Lab Trainer: a virtual digital-logic trainer board for DLD lab practice* (Version 1.0.1) [Computer software]. https://ishtiaqeee.github.io/logic-lab-trainer/

**Plain text / print**

> Ishtiaq Ahmed, "Logic Lab Trainer: a virtual digital-logic trainer board for DLD lab practice," version 1.0.1, Department of Electrical and Electronic Engineering, Metropolitan University, Sylhet, Bangladesh, 2026. Available: https://ishtiaqeee.github.io/logic-lab-trainer/

**BibTeX**

```bibtex
@software{ahmed_logic_lab_trainer_2026,
  author  = {Ahmed, Ishtiaq},
  title   = {Logic Lab Trainer: a virtual digital-logic trainer board for DLD lab practice},
  year    = {2026},
  version = {1.0.1},
  url     = {https://ishtiaqeee.github.io/logic-lab-trainer/},
  note    = {Department of Electrical and Electronic Engineering, Metropolitan University, Sylhet, Bangladesh}
}
```

Please cite the official link above rather than copying any files into your own work.

## What is in this repository

This repository holds only the **ready-to-run application** (a single compiled page), its offline download, the icons and the user guide, so that GitHub Pages can serve it. It **does not** contain the original source code, which is kept privately by the author. The compiled app is minified and obfuscated; it is published so you can *use* the tool, not reuse its code.

## Licence and terms

**Copyright © 2026 Ishtiaq Ahmed. All rights reserved. This is not open-source software.**

You **may**, free of charge: use the official online and offline versions for study and teaching, and share the official link or the unmodified official offline file, keeping all credits intact.

You **may not**, without the author's prior written permission: copy, modify, translate or create derivative works; re-host, mirror, republish or sell it; remove credits or build identifiers; or decompile, de-minify or reverse-engineer it.

Viewing or forking the public repository, as GitHub's Terms of Service allow, grants no further rights. The full terms are in [LICENSE](LICENSE). To request permission for any other use, contact the author on [LinkedIn](https://www.linkedin.com/in/ishtiaqeee).
