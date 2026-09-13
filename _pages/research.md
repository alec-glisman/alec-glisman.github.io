---
layout: single
title: "Research"
permalink: /research/
author_profile: true
excerpt: "Research by Alec Glisman combining physics-based simulation, machine learning, and theoretical mechanics. Generative AI for drug discovery, polyelectrolyte complexation, microhydrodynamics, and lipid membrane mechanics."
---

My work sits at the intersection of physics-based simulation, machine learning, and molecular design. I came to drug discovery through soft matter physics, first studying how lipid membranes deform, then how charged polymers and multivalent ions interact in aqueous solution. That grounding in molecular-scale physics shapes how I approach generative AI and property prediction for drug candidates. I care about more than predictive accuracy. I want to understand <em>why</em> molecules behave as they do and use that understanding to guide design.

<div class="research-card">
<i class="fas fa-brain card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### Generative AI & Molecular Design
<span class="research-badge research-badge--ai">AI/ML</span><span class="research-badge research-badge--drug">Drug Discovery</span>

A drug candidate must be potent, selective, safe, metabolically stable, and possible to synthesize. Optimizing all of these properties at once is the central challenge of molecular design. I develop generative models that tackle this multi-parameter optimization through R-group optimization, core-hopping, and knowledge-based molecular design, working directly with medicinal chemistry teams to accelerate design-make-test-analyze cycles. Early SMILES-based RNN approaches generated chemically valid but often practically inaccessible molecules. I transitioned to GFlowNet-based architectures that generate molecules exclusively over validated reaction templates using commercially available building blocks, ensuring every proposed compound carries a reviewable synthetic route. Predictive property models serve as reward functions that teach the generative models which regions of chemical space to explore, and multi-stage curriculum learning guides training from broad chemical validity toward the full multi-parameter objective.

</div>
<figure class="pub-card-figure pub-card-figure--schematic">
  {% include schematic-rgroup-design.svg %}
  <figcaption>Synthesis-constrained R-group design</figcaption>
</figure>
</div>
</div>

<div class="research-card">
<i class="fas fa-chart-line card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### Molecular Property Prediction
<span class="research-badge research-badge--ai">AI/ML</span><span class="research-badge research-badge--drug">Cheminformatics</span>

I built an automated benchmarking and deployment pipeline for predicting absorption, distribution, metabolism, excretion, and toxicity (ADMET) endpoints across multiple therapeutic programs. The pipeline spans gradient-boosted trees, message-passing neural networks, and foundation models. In my experience, careful data curation and splitting drive model quality more than architecture selection. I use clustering-based scaffold splits and temporal splits to approximate the out-of-distribution challenges of real drug discovery, and statistical hypothesis testing to provide grounded architecture selection for each endpoint. These models are deployed directly to medicinal chemists for real-time property predictions and serve as reward functions for generative molecular design. As independent external validation, I applied similar pipelines to the [OpenADMET-ExpansionRx Blind Challenge](https://huggingface.co/spaces/openadmet/OpenADMET-ExpansionRx-Challenge) and ranked **25th among 100 finalists** across 9 ADMET endpoints.

<a id="chemeleon-rxn"></a>In a related collaboration with Merck colleagues, we developed **CheMeleon-Rxn**, a pre-trained foundation model for reaction property prediction that adapts descriptor-regression pre-training to condensed graphs of reaction. Pre-training on ~2 million reactions and fine-tuning on small property datasets gave best-or-tied-best performance on seven of eight low-data reaction property benchmarks, spanning activation energies, reaction enthalpies, yields, and rate coefficients.

**Key paper:** [ChemRxiv 2026](/publications/2026-chemeleon-rxn-pretraining) | **Code:** [alec-glisman/chemeleon-rxn](https://github.com/alec-glisman/chemeleon-rxn)

**Leaderboard:** [OpenADMET-ExpansionRx Challenge](https://huggingface.co/spaces/openadmet/OpenADMET-ExpansionRx-Challenge) | **Code:** [OpenADMET-ExpansionRx-Blind-Challenge](https://github.com/alec-glisman/OpenADMET-ExpansionRx-Blind-Challenge)

</div>
<figure class="pub-card-figure pub-card-figure--schematic">
  {% include schematic-multi-arch-benchmarking.svg %}
  <figcaption>Multi-architecture benchmarking</figcaption>
  <img src="/assets/images/2026-chemeleon-rxn-toc-graphic.png" alt="CheMeleon-Rxn: pre-training a reaction graph neural network on 2 million reactions via descriptor regression, then fine-tuning for reaction property prediction" style="margin-top: 0.6em;">
  <figcaption>CheMeleon-Rxn pre-training</figcaption>
</figure>
</div>
</div>

<div class="research-card">
<i class="fas fa-atom card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### Polyelectrolyte Complexation & Ion Binding
<span class="research-badge research-badge--physics">Physics</span><span class="research-badge research-badge--sim">Simulation</span>

Charged polymers (polyelectrolytes) in water bind multivalent ions like Ca²⁺, a property exploited in water softening, drug delivery, and scale inhibition. Yet the molecular mechanisms underlying ion-mediated chain-chain attraction remained elusive. Using well-tempered metadynamics and Hamiltonian replica exchange, I calculated binding isotherms and free-energy landscapes for Ca²⁺ on poly(acrylic acid). Increasing Ca²⁺ concentrations induced attraction between chains, but the binding energy was not contingent on the number of ion bridges formed; instead, correlations between chelated ions were the primary driver. At high ionic strengths, electrostatic screening significantly reduced ion bridging. Surface adsorption studies showed that water-mediated hydrogen bonds and ion bridges through interfacial water, not direct polymer-surface contacts, govern binding on CaCO₃. This toolkit was extended to copolymers of acrylic acid with vinyl acetate and vinyl alcohol, and to polypeptides of aspartate and glutamate. This work was conducted in collaboration with Dow Chemical.

**Key papers:** [Langmuir 2025](/publications/2025-langmuir-binding-modes) | [Macromolecules 2024](/publications/2024-macromolecules-polyelectrolyte) | [Langmuir 2024](/publications/2024-langmuir-adsorption-isotherm)

</div>
<figure class="pub-card-figure">
  <img src="/assets/images/2024-langmuir-adsorption-isotherm.jpeg" alt="Ca²⁺ adsorption isotherm and binding free-energy landscape on poly(acrylic acid)">
  <figcaption>Ca²⁺ binding free energy</figcaption>
</figure>
</div>
</div>

<div class="research-card">
<i class="fas fa-project-diagram card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### AI/ML Methods in Soft Matter
<span class="research-badge research-badge--ai">AI/ML</span><span class="research-badge research-badge--sim">Deep Learning</span>

Polyelectrolyte simulations produce high-dimensional free-energy landscapes where interpretable structure-property relationships are hard to extract directly. I trained an autoencoder neural network to analyze ion-polyelectrolyte complex structures; the learned latent space effectively differentiated dominant polymer conformations and distinguished ions bridging across chains from those adsorbed on single chains, revealing distinct contributions of each binding mode. I also developed denoising diffusion probabilistic models (DDPMs) to generate polymer conformational ensembles consistent with Boltzmann statistics, accelerating conformational exploration that would otherwise require substantially more simulation time.

**Code:** [DDPM-Enhanced-Sampling](https://github.com/alec-glisman/DDPM-Enhanced-Sampling)

</div>
<figure class="pub-card-figure">
  <img src="/assets/images/2024-macromolecules-polyelectrolyte-association.jpeg" alt="Ca²⁺-mediated polyelectrolyte chain association phase diagram">
  <figcaption>Ion-mediated chain association</figcaption>
</figure>
</div>
</div>

<div class="research-card">
<i class="fas fa-water card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### Microhydrodynamics & Active Matter
<span class="research-badge research-badge--physics">Physics</span><span class="research-badge research-badge--sim">Fluid Dynamics</span>

Schools of fish, flocks of birds, and bacterial colonies all display spontaneous collective ordering. I set out to understand how much of this behavior emerges from fluid mechanics alone, without phenomenological interaction rules. Using a multipole expansion technique, I derived an analytical framework for self-propulsion in potential flow showing that a deformable body achieves net displacement by exploiting its configuration-dependent added mass, without performing net work on the fluid. Self-propulsion had previously been thought to require viscous dissipation, which is absent in potential flow. I then developed C++/CUDA many-body simulations parallelized via OpenMP, demonstrating that purely hydrodynamic interactions are sufficient to produce emergent collective structures. The fluid medium establishes a natural length scale, dependent on body configuration and velocity, that governs the system dynamics.

**Key paper:** [J. Fluid Mechanics 2022](/publications/2022-potential-flow-2)

</div>
<figure class="pub-card-figure">
  <img src="/assets/images/2022-jfm-swimmer-schematic.svg" alt="Schematic of N connected spherical particles forming a deformable swimmer body">
  <figcaption>Deformable body swimmer model</figcaption>
</figure>
</div>
</div>

<div class="research-card">
<i class="fas fa-dna card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### Lipid Membrane Mechanics
<span class="research-badge research-badge--physics">Physics</span><span class="research-badge research-badge--sim">Theory</span>

Lipid membranes are unusual materials. Lipids flow in-plane as a two-dimensional viscous fluid while the membrane bends out-of-plane as an elastic shell. The coupling between these two behaviors had been largely overlooked. Using differential geometry and linear irreversible thermodynamics, I developed a continuum theory for membrane dynamics across planar, spherical, and cylindrical geometries. A scaling analysis identified two governing dimensionless numbers: the Föppl-von Kármán number, comparing tension to bending forces, and the Scriven-Love number, a novel ratio comparing out-of-plane forces from intramembrane viscous stresses to elastic bending forces. Evaluating these numbers across physiological processes and *in vitro* experiments showed that in-plane viscosity cannot generally be neglected.

**Key paper:** [Physical Review E 2020](/publications/2020-scriven-love-1)

</div>
<figure class="pub-card-figure">
  <img src="/assets/images/2020-pre-scriven-love-figure-1.png" alt="Surface tension and viscous forces on a perturbed lipid membrane">
  <figcaption>Membrane force schematics</figcaption>
</figure>
</div>
</div>

<div class="research-card reveal" style="transition-delay: 0.3s">
<i class="fas fa-graduation-cap card-icon"></i>
<div class="pub-card-inner">
<div class="pub-card-body" markdown="1">

### Mentoring &amp; Student Research
<span class="research-badge research-badge--ai">AI/ML</span><span class="research-badge research-badge--drug">Drug Discovery</span>

Alongside my own research, I co-mentor student teams in UC Berkeley's Data Science Discovery program on AI/ML projects relevant to drug discovery, an ongoing collaboration that has now involved close to 20 students across five projects over three semesters. One project, *Agents in the Loop for Small Molecule Drug Design*, won a Research and Storytelling Award at the CDSS Data Discovery spring symposium (Spring 2026). The award recognizes the student team's work and presentation, alongside its five-person mentoring team from Merck.

**Poster:** [Agents in the Loop for Small Molecule Drug Design](https://cdss.berkeley.edu/project/agents-loop-small-molecule-drug-design) | **More:** [Mentoring](/mentoring/)

</div>
<figure class="pub-card-figure">
  <img src="/assets/images/2026-cds-agents-in-the-loop-poster.jpg" alt="Agents in the Loop for Small Molecule Drug Design: award-winning student poster from UC Berkeley's Data Science Discovery program">
  <figcaption>Award-winning student poster</figcaption>
</figure>
</div>
</div>
