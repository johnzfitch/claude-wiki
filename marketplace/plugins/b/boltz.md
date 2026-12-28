---
title: "Boltz"
source_url: https://claude.com/marketplace/plugins/boltz
description: "Predict structures, screen molecules and proteins, and design binders with Boltz from Claude Code."
updated: 2026-12-28
---

# Boltz

Predict structures, screen molecules and proteins, and design binders with Boltz from Claude Code.

[Add to Claude](https://claude.ai/plugins/id/498442fb-b6dc-44fc-a383-40e149533e93%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install boltz@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Data, Health and life sciences, AI models and agents, Science
- **Source:** [GitHub](https://github.com/boltz-bio/boltz-api-skills/tree/HEAD/plugins/boltz)
- **Listed:** June 2026
- **More info:** [Developer website](https://boltz.bio/)

Predict structures, screen molecules and proteins, and design binders with Boltz from Claude Code.

## What’s included

### Skills

- **boltz-check-status**: Boltz job status and result recovery. Use when listing jobs, checking progress, resuming downloads, recovering results, or downloading an existing job ID. Not for starting new jobs.
- **boltz-cli-setup**: Boltz CLI setup, auth, and runtime notes. Use when installing, updating, verifying, or authenticating \`boltz-api\`, fixing missing CLI, PATH, sandbox, browser login, or auth errors, or when unsure how…
- **boltz-protein-design**: Design new protein binders with Boltz. Use when generating protein, peptide, antibody, nanobody, or custom binder candidates for a target. Not for screening existing proteins or small molecules.
- **boltz-protein-screen**: Screen existing protein binders with Boltz. Use when ranking a supplied protein, peptide, antibody, nanobody, or binder library against a target. Not for designing new proteins or screening small mole…
- **boltz-small-molecule-adme**: Predict Tier-1 ADME/ADMET for small molecules with Boltz from bare SMILES — no target, no docking. Use when the user wants solubility, permeability, or lipophilicity/logD for a molecule or list of mol…
- **boltz-small-molecule-design**: Design new small-molecule binders with Boltz. Use when generating novel ligands or hits for a target without a fixed compound library. Not for screening existing molecules or one-off docking.
- **boltz-small-molecule-screen**: Screen existing small-molecule libraries with Boltz. Use when docking, scoring, or ranking a supplied SMILES or compound library against a target; also returns free Tier-1 ADME/ADMET (solubility, perm…
- **boltz-structure-and-binding**: Predict structures and binding for one defined complex with Boltz. Use when folding a protein, RNA, DNA, or ligand complex, docking one ligand, predicting an interface, or scoring binding. Not for scr…
