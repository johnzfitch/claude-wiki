---
title: "Cross-species Samosa — file viewer"
source_url: https://assets.claude.ai/brand/artifacts/product/science/artifact-hero-samosa-viewer.html
description: "Demo shown on “Claude Science (beta)”"
updated: 2026-12-28
---

# Cross-species Samosa — file viewer

Claude Science  
Beta  
Cross-species Samosa  
New  
Customize  
Files  
Today  
Samosa Manuscript  
Samosa Editorial Review  
Samosa Model Training  
Samosa Benchmarking  
samosa_fig1a.png  
samosa_fig1a.png  
1  
1  
these labels are hard to see  
Send  
samosa_fig1a.png  
v2  
Code  
Execution Log  
Messages  
Environment  
Review  
Download script  
Inputs  
fig4_atlas_callouts.csv  
fig4_atlas_centroids_m138ea.csv  
54  
55  
56  
57  
58  
59  
60  
61  
62  
63  
64  
65  
66  
67  
68  
69  
70  
71  
72  
73  
74  
75  
76  
77  
78  
79  
80  
81  
82  
83  
84

```
apply_nature_style()
mpl.rcParams['savefig.bbox'] = None
mpl.rcParams['font.sans-serif'] = ['Arial']
mpl.rcParams['font.family'] = 'sans-serif'
​
centroids = pd.read_csv(" fig4_atlas_centroids_m138ea.csv ")
boxes_df  = pd.read_csv(" fig4_atlas_inset_boxes.csv ")
callouts  = pd.read_csv(" fig4_atlas_callouts.csv ")
​
HERO = {"neuron":"#5b9bd5","muscle":"#bcbd22","immune":"#2ca02c",
        "ciliated":"#17becf","germline":"#e377c2","stem/progenitor":"#ff7f0e"}
PHYL_PAL2 = {"Ctenophora":"#7f3b08","Porifera":"#b15928","Placozoa":"#e08214","Cnidaria":
             "Xenacoelomorpha":"#b2abd2","Chaetognatha":"#8073ac","Spiralia":"#542788","E
             "Ambulacraria":"#35978f","Cephalochordata":"#4ac0b3","Tunicata":"#01665e","V
TAG_ROMAN={'a':'i','b':'ii','c':'iii'}
INSET_NAMES={'a':'ciliated cells','b':'striated muscle','c':'phagocytic immune'}
ITALIC_SPLIT={'Xenoturbella ciliated':('Xenoturbella',' ciliated'),
              'C. elegans body-wall muscle':('C. elegans',' body-wall muscle')}
TAG_COL='#2B2B2B'
halo=[pe.withStroke(linewidth=2.2,foreground='white')]
halo_thin=[pe.withStroke(linewidth=2.0,foreground='white')]
​
inset_info={}
for _,row in boxes_df.iterrows():
    tag=row.tag; fam=row.family; x0,y0,w,h=row.x0,row.y0,row.w,row.h
    inbox=centroids[(centroids.umap_x>=x0)&(centroids.umap_x<=x0+w)&(centroids.umap_y>=y0
    target=inbox[inbox.family==fam]
    tx0,tx1=target.umap_x.min(),target.umap_x.max(); ty0,ty1=target.umap_y.min(),target.u
    mx,my=0.05*(tx1-tx0),0.05*(ty1-ty0)
    inset_info[tag]=dict(fam=fam,xlim=(tx0-mx,tx1+mx),ylim=(ty0-my,ty1+my),inbox=inbox,ta
                         n_types=row.n_types,n_species=row.n_species,n_phyla=row.n_phyla)
```

## Execution Log · v2

```
10:42:07.118INFOLoading environment · python 3.11.8, matplotlib 3.9.2
10:42:07.669INFOread_csv fig4_atlas_centroids_m138ea.csv → 5,672 rows
10:42:07.902INFOread_csv fig4_atlas_callouts.csv → 16 rows
10:42:08.331INFOapply_nature_style() · font.family = sans-serif
10:42:09.774WARN3 callout labels overlap in the “muscle” inset — nudging
10:42:11.205INFORendering 3 inset panels (i, ii, iii)
10:42:12.840DONESaved samosa_fig1a.png (2161×2244, 300 dpi) in 5.72s
```

## Messages

S  
You · 10:41

Rebuild Fig 1a as a single shared UMAP across all 138 species. Colour by cell-type family and box the three insets.

C  
Claude · 10:42

Done — one embedding, 5,672 cell types coloured by family (neuron, muscle, immune, ciliated, germline, stem/progenitor). Added callout insets i–iii and a phylum palette. Rendered to samosa_fig1a.png.

S  
You · 10:44

The family labels on the scatter are hard to read against the dense points. Can you add a white halo?

## Environment

python 3.11.8  
matplotlib 3.9.2  
pandas 2.2.2  
numpy 1.26.4  
scanpy 1.10.1  
umap-learn 0.5.6

## Review checklist

Single shared embedding across all 138 species  
Colour mapping matches HERO family palette  
Inset boxes i–iii aligned to centroid callouts  
Legend order & phylum palette (PHYL_PAL2) verified

Approved — 4 of 4 checks passing. Ready to place in the manuscript.
