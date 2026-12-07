---
title: "Topology-Aware 4D Gaussian Splatting for Egocentric Videos"
shortTitle: "TopoEgo"
hook: "Objects get cut, opened, and put together. Most 4D methods assume they never change."
oneLiner: >
  Topo-4DGS reconstructs objects from egocentric video through cutting,
  assembly, opening, and closing, by giving each part its own rigid motion and
  switching surfaces on and off as they appear or disappear. It comes with
  TopoEgo, a benchmark of topological changes from EPIC-KITCHENS and Ego4D.
abstract: >
  4D Gaussian Splatting methods deform a fixed representation, so everyday
  interactions that split, merge, or reveal surfaces produce severe artifacts.
  This paper introduces TopoEgo, the first benchmark of topological changes in
  egocentric video, covering fission, fusion, open, and close, and Topo-4DGS,
  a topology-aware reconstruction method that assigns independent rigid
  transformations to interacting parts and activates or deactivates Gaussians
  as surfaces appear, disappear, or separate.
tags:
  - 4D Gaussian Splatting
  - egocentric vision
  - dynamic scene reconstruction
  - benchmark
role: "First author."
collaborators: "With Stefano Gasperini (TUM), Federico Tombari (TUM and Google), and Chiara Plizzari (Bocconi University)."
status: accepted
venue: "3DV 2027"
period: "2026"
links:
  - label: "Project page"
    url: "https://topoego.github.io"
  - label: "Paper (arXiv)"
    url: "https://arxiv.org/abs/2611.16012"
  - label: "Benchmark (Hugging Face)"
    url: "https://huggingface.co/datasets/LeonardoVanni/TopoEgo-Benchmark"
figure:
  src: "../../assets/topoego/teaser.png"
  alt: "Figure from the paper. An egocentric kitchen clip in which a potato is sliced, shown before the cut (top row) and after it (bottom row). Columns: the ground-truth input, ground-truth crops, EgoGaussian, Def-3DGS without hands, and Topo-4DGS. EgoGaussian shows ghosting and a slice that appears before the cut, Def-3DGS loses the knife and recovers only one slice, and Topo-4DGS recovers the whole potato, the knife, and all three slices."
  caption: "Slicing a potato breaks the fixed-topology assumption of existing 4D methods: EgoGaussian ghosts and shows a slice before the cut has happened, and Def-3DGS loses the knife and recovers one slice of three. Topo-4DGS reconstructs the object on both sides of the event. Example from the TopoEgo benchmark."
featured: true
order: 1
---

**Problem.** Egocentric video is full of interactions that change an object's
topology: cutting, cracking, assembling, opening, and closing. The paper finds
them in over two thirds of annotated Ego4D videos and four in five
EPIC-KITCHENS ones. 4D Gaussian Splatting methods deform or track a fixed set
of primitives, so when an object splits or a surface appears they smear it,
ghost it, or drop parts of it. No existing benchmark measured this on
in-the-wild egocentric video.

**Idea.** Model the two things a topological event changes. *Motion
bifurcation* lets parts that moved together follow independent rigid motions
after the event. *Topological boundary resolution* changes the surface
support: Gaussians are activated for surfaces that are created or exposed,
and deactivated for surfaces that are concealed. The TopoEgo benchmark makes
the problem measurable: 24 sequences from EPIC-KITCHENS and Ego4D with 36
dynamic objects and 34 annotated events, each with event times, topology
configurations, camera poses, and hand-object masks.

**Why it matters.** Topo-4DGS ranks first in all eight event-type and dataset
groups. The largest gain comes after the event, where fixed-topology methods
fail most: +4.47 dB PSNR over the strongest baseline on post-event frames of
the changing object. It also reconstructs the static background and the other
rigid objects better, so resolving the changing object improves the whole
scene.
