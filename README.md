# kicad-analyzer

Run scripted analysis of KiCad schematics, PCBs and Gerbers (net tracing, ERC/DRC/DFM, power tree, regulator checks, BOM extraction, schematic-to-PCB cross-check) and PDF schematics, with evidence-labelled findings. Use for .kicad_sch/.kicad_pcb review, "check my board before fab", "what is wrong wi

Part of [agent-skills](https://github.com/alinvarat/agent-skills). Install: copy or symlink this folder into `~/.claude/skills/kicad-analyzer`. The three skills kicad-analyzer, emc-precompliance and spice-simulation expect to sit side by side in the same skills folder.

Based on [aklofas/kicad-happy](https://github.com/aklofas/kicad-happy) by Andrew Klofas (MIT). See `references/NOTICE.md`.
