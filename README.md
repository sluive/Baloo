# Baloo

**A molecular graph solver built on relativistic atoms.**

Baloo describes a molecule as a graph: atoms are nodes, bonds and contacts are edges. Each atom
is treated with the relativistic atomic solver
[dirac-slater](https://github.com/sluive/dirac-slater), and the graph decides how the atoms feel
their neighbours.

The aim is a fast, transparent model of how charge and electronic structure redistribute across
a molecule, including molecules with transition metals, where relativity matters. Baloo is
meant to complement, not replace, molecular quantum-chemistry codes.

Why the name? See [How Baloo got his job](STORY.md).

## Status

Early development. Nothing is released yet. Updates will appear here as occasional, limited
releases.

Part of the foundation already exists. Q-Vis, our separate tool for analysing reaction paths,
already contains and tests building the molecular graph from a structure (bonds, metal–ligand
hapticity, fragments) and the solver that distributes charge flow over that graph. Baloo builds
on that experience.

## Planned

- Molecular graphs from XYZ structures (bonds, metal–ligand hapticity, through-space contacts)
- Relativistic atomic data per element from dirac-slater (Dirac, ZORA, X2C, DKH)
- Atoms that respond to their neighbours in the graph
- Model charges and charge redistribution across a molecule, clearly labelled as model results
- Structures from atoms alone: from a list of atoms (optionally with rough, hand-drawn
  positions), Baloo approximates how each atom settles among its neighbours and proposes a
  structure, preferring the lowest-energy arrangement. For this, fragment approaches or the
  [Quantum Cubi](docs/QUANTUM_CUBI.md) approach from Q-Vis are used.

## Licence

MIT. See [LICENSE](LICENSE).
