# Summary: A Physics-Grounded, Multi-Ligand Generative Model for Predicting Unbinding Work Distributions

We want to build a single, integrated machine-learning model that learns from all ligand–protein unbinding simulations across a project, instead of treating each ligand or each simulation speed as an isolated dataset. The goal is a model that becomes more accurate and more general the more ligands, mutants, or systems we process.

## What the model learns

During a steered molecular dynamics (sMD) simulation, we pull a ligand out of its binding pocket. For each position along the unbinding path, we record the Force required to pull the ligand from x-1 to x. Integrating the Force over the distance x, we obtain the Work required to move the ligand from x=0 to x. This work distribution reflects the underlying physical free-energy landscape and friction, which determine binding strength and kinetics.

Normally, each ligand and each pulling speed must be analyzed separately. But this wastes information and does not generalize across chemical series, mutations, or related proteins.

Instead, we propose a conditional normalizing flow (or similar generative model) that learns the full statistical distribution of the work values rather than just averages.

The model takes as input a vector describing:

- the ligand (e.g., 3D/2D chemical descriptors or learned embeddings (e.g., Chemprop)),
- the protein pocket or mutant (sequence or structure embedding). This might not be required initially, but it's a nice thing to keep in mind.
- the pulling speed,
- the current position along the unbinding path (a coordinate x),
- optional "path cluster" labels describing different mechanistic routes. This is done outside the model, after clustering steered MD trajectories.

It outputs a probability distribution:

p(W ∣ x, ligand, protein, v, path)

## Why this matters

The work distributions contain the necessary information to estimate:

- the free-energy profile for unbinding (related to affinity),
- the dissipation/friction profile (related to kinetics),
- and ultimately koff (dissociation rate).

Traditionally, each ligand is pulled many times (N=30-100) at a single speed. However, speed affects the Work measured and also the path separation (recrossing events). Therefore, pulling at different speeds can be used to model/isolate the effect of speed.

Additionally, the shape and physicochemical properties of the ligand's exposed surface will affect friction along the pulling coordinate.

## What the integrative model buys you

### 1. Parameter sharing across ligands and speeds

The model learns general physical patterns:

- how work scales with pulling speed,
- how chemical features of ligands affect unbinding forces,
- how mutations or protein variants shift the landscape.

This lets it reuse information across the entire dataset.

### 2. Interpolation and extrapolation

Because the model understands the relationships among:

- ligands,
- proteins,
- speeds,
- and unbinding positions,

it can:

- predict work distributions at intermediate pulling speeds without running new simulations. Particularly interested in predicting quantities at speed=0.
- make reasonable predictions for new ligands with limited data, leveraging similarity in the learned embedding space,
- transfer what it learned on one protein variant to another. For example, another isoform of the protein that is an off-target for a given project.

This dramatically reduces the need for expensive MD simulations.

### 3. Physically grounded—still respects the underlying thermodynamics

Even though it is a deep generative model, it is trained to satisfy known physical constraints, such as:

- the nonequilibrium work relation (Jarzynski),
- expected scaling of dissipation with pulling speed,
- smoothness and continuity along the reaction coordinate.

This ensures that the model is not just a black-box smoother, but a physics-consistent surrogate that can meaningfully replace many simulations.

### 4. A meta-model for an entire research program

Over time, as more ligands are tested, the model becomes:

- more accurate,
- more general,
- and more predictive.

A foundation model can be trained with in-house sMD data and then fine-tuned for specific projects.

It evolves into a shared representation of the unbinding physics of a whole protein family, allowing:

- rapid prediction of free-energy and kinetics for new ligands,
- guiding smarter simulation strategies,
- and enabling downstream tasks like metadynamics CV learning.

## One-sentence version

We propose a conditional normalizing-flow model that learns the full statistical distribution of unbinding work across ligands, proteins, and pulling speeds—allowing it to generalize physical behavior, reduce simulation cost, and become more accurate as more systems are added, effectively acting as a physics-grounded meta-model for ligand unbinding.
