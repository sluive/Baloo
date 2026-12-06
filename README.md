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
- Structures from atoms alone: given only a list of atoms (and optionally rough positions, as one
  would draw them), Baloo approximates how each atom settles among its neighbours and proposes a
  molecular structure. The lowest-energy arrangement is preferred. The search can also work on
  larger building blocks, either chemical fragments or *quantum cubi*.

  *Quantum cubi* are groups of atoms that are treated as one unit, such as a ligand, a metal
  centre with its closest neighbours, or a solvent molecule. Each cubus keeps its own internal
  structure and charge. Between cubi, Baloo tracks only how strongly they are in contact and how
  much charge flows from one to another. Working with cubi instead of single atoms makes the
  search smaller, and the result easier to read chemically.

  *Why "quantum"?* Each cubus carries its own quantum-mechanical electronic state. Two cubi that
  are far apart are independent, so the state of the whole is just the two states side by side.
  As they approach, they first become dependent: they polarise each other but exchange no net
  charge. Then they interact: charge is transferred and bonds may form. The name refers to this
  picture of subsystems that start out separate and become coupled. It does not mean qubits, and
  Baloo's descriptive shares of "independent / dependent / interacting" are not quantum
  amplitudes or probabilities.

  *How atom pairs are defined:*
  - **Inside a cubus**, two atoms are paired when they are bonded: covalently, or through a
    metal–ligand hapto interaction (η²–η⁶), which is read from the graph, not from a single
    distance. A cubus is a connected piece of that bond graph at a reference structure. It
    keeps its identity even when bonds to other cubi form later.
  - **Between two cubi**, every atom pair *i* ∈ A, *j* ∈ B gets a smooth contact value from its
    distance relative to the two van der Waals radii, ρ = d / (R<sub>i</sub> + R<sub>j</sub>),
    mapped through a sigmoid from 0 (far apart) to 1 (touching). The strongest pair sets how
    strongly the two cubi are linked. A bond that forms between cubi counts as a full
    connection.

## Licence

MIT. See [LICENSE](LICENSE).
