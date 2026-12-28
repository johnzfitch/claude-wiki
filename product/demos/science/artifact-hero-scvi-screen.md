---
title: "SCVI Hyperparameter Screen — Claude Science"
source_url: https://assets.claude.ai/brand/artifacts/product/science/artifact-hero-scvi-screen.html
description: "Demo shown on “Claude Science (beta)”"
updated: 2026-12-28
---

# SCVI Hyperparameter Screen — Claude Science

SCVI Hyperparameter Screen  
Claude Science  
Beta  
scRNA-seq  
New  
Customize  
Files  
Active  
SCVI Hyperparameter Screen  
8

Dispatching the 8-arm scVI sweep to lab_cluster A100s — n_latent ∈ {10, 20, 30, 50} × n_layers ∈ {1, 2} , 40k cells × 2,000 HVGs, batch_key="sample_id" , 50 epochs, seed 0.

arm  
n_latent  
n_layers  
label  
1  
10  
1  
d=10 L=1 · scVI COVID-PBMC (1/8)  
2  
10  
2  
d=10 L=2 · scVI COVID-PBMC (2/8)  
3  
20  
1  
d=20 L=1 · scVI COVID-PBMC (3/8)  
4  
20  
2  
d=20 L=2 · scVI COVID-PBMC (4/8)  
5  
30  
1  
d=30 L=1 · scVI COVID-PBMC (5/8)  
6  
30  
2  
d=30 L=2 · scVI COVID-PBMC (6/8)  
7  
50  
1  
d=50 L=1 · scVI COVID-PBMC (7/8)  
8  
50  
2  
d=50 L=2 · scVI COVID-PBMC (8/8)  
Remote · 8

lab_cluster · d=10 L=1 · scVI COVI...

16m 2s

lab_cluster · d=10 L=2 · scVI COV...

15m 42s

lab_cluster · d=20 L=1 · scVI COV...

15m 19s

lab_cluster · d=20 L=2 · scVI CO...

14m 58s

lab_cluster · d=30 L=1 · scVI COV...

14m 36s

lab_cluster · d=30 L=2 · scVI CO...

14m 16s  
8 running · 16m 2s  
Notebook  
pbmc-pipeline  
Shared with the agent  
Live  
Live  
Idle  
[28]  
python

```
import pandas as pd
pd.set_option('mode.string_storage', 'python')
import numpy as np, scanpy as sc, anndata as ad, scipy.sparse as sp, os
```

```
a = sc.read_h5ad("covid_pbmc_40k_hvg.h5ad")
print("loaded:", a.shape, "uns keys:", list(a.uns.keys()))
```

```
# minimal, version-portable object: counts + obs + var only
keep_obs = ["sample_id", "donor_id", "Site", "initial_clustering",
 "author_cell_type", "disease", "Status",
 "Status_on_day_collection_summary", "cell_type"]
keep_obs = [c for c in keep_obs if c in a.obs.columns]
obs = a.obs[keep_obs].copy()
for c in obs.columns:
    obs[c] = pd.Index(np.asarray(obs[c], dtype=object))
obs.index = pd.Index(np.asarray(obs.index, dtype=object))
var = pd.DataFrame(index=pd.Index(np.asarray(a.var_names, dtype=object)))
```

```
clean = ad.AnnData(
    X=sp.csr_matrix(a.layers["counts"]),
    obs=obs, var=var,
)
clean.layers["counts"] = clean.X.copy()
clean.write_h5ad("covid_pbmc_40k_hvg.h5ad")
print(f"rewritten: {os.path.getsize('covid_pbmc_40k_hvg.h5ad')/1e6:.1f} MB | uns
```

**Note to the agent.** This kernel is the working **pbmc-pipeline** session. The reduced object covid_pbmc_40k_hvg.h5ad (counts + obs + var only) is on disk and loaded as a. All 8 scVI arms read from it; nothing else is mutated. Inspect a.obs and the HVG panel before adding a step.

Shared variables  
a AnnData · 40,000 × 2,000  
clean AnnData · counts + obs + var  
keep_obs list[str] · 8 columns  
batch_key str · "sample_id"  
arms list · 8 scVI configs  
output  
wrote covid_pbmc_40k_hvg.h5ad  
Python — pbmc-pipeline kernel

Connected to the agent’s live kernel — variables and state are shared. Type an expression and press Enter.
