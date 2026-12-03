---
title: "ParticleSplat: Interactive 3D Instance Segmentation of Particles in Micro-CT via Gaussian Splatting"
collection: publications
permalink: /publication/2026-12-03-particlesplat
excerpt: 'Interactive 3D particle segmentation in micro-CT at an order of magnitude lower per-query cost than volumetric methods, trained without any 3D annotation'
date: 2026-12-03
venue: 'International Conference on 3D Vision (3DV)'
year: 2027
author: '<b>Huibin Li</b>, Chul Min Yeum'
---

**3DV 2027**

*TL;DR:* Interactive 3D particle segmentation in micro-CT at an order of magnitude lower per-query cost than volumetric methods, trained without any 3D annotation.

## Abstract

Segmenting individual particles in Micro-CT volumes is a core step in mineral processing and materials characterization, yet voxel-level 3D annotation remains prohibitively expensive to obtain. Existing solutions operate directly on the voxel grid. Supervised pipelines such as ParticleSeg3D require dense 3D labels for training, and interactive methods such as nnInteractive remove that requirement at inference time but resolve every click through a volumetric network forward pass whose cost scales with the number of voxels. We instead formulate CT instance segmentation in a Gaussian Splatting representation, which describes the same volume with orders of magnitude fewer primitives than voxels and therefore decouples query cost from grid resolution. We augment each Gaussian with a learned embedding trained by contrastive learning, supervised entirely by pseudo-labels from off-the-shelf 2D segmentation models applied to slices along three orthogonal axes. Because slices are segmented independently, their instance indices are inconsistent across views. We therefore construct a composite global identity across axes and resolve cross-axis correspondence through contrastive supervision rather than explicit matching. A periodically refreshed prototype bank scales this to hundreds of instances spanning several orders of magnitude in size, and a max-margin background loss counteracts the dominance of background voxels. At interaction time, a single click retrieves the full 3D instance through a cosine similarity lookup against precomputed embeddings. Because no network forward pass is involved, our per-query latency is more than an order of magnitude lower than the volumetric interactive methods trained on this dataset, once the representation has been fitted for a scene. On the ParticleSeg3D dataset, our method achieves the best accuracy among methods without in-domain supervision and remains comparable to fully supervised voxel-based methods, without any manual 3D annotation.
