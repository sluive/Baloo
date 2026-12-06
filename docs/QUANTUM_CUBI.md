# Quantum cubi

Quantum cubi let Baloo build and read a molecule in larger units instead of single atoms. This
page explains the idea. Back to the [README](../README.md).

## What a cubus is

A quantum cubus is a group of atoms that is treated as one unit, such as a ligand, a metal centre
with its closest neighbours, or a solvent molecule. Each cubus keeps its own internal structure
and charge. Between cubi, Baloo tracks only how strongly they are in contact and how much charge
flows from one to another. Working with cubi instead of single atoms makes the search smaller,
and the result easier to read chemically.

## Why "quantum"

Each cubus carries its own quantum-mechanical electronic state. Two cubi that are far apart are
independent, so the state of the whole is just the two states side by side. As they approach,
they first become dependent: they polarise each other but exchange no net charge. Then they
interact: charge is transferred and bonds may form.

The name refers to this picture of subsystems that start out separate and become coupled. It
does not mean qubits, and Baloo's descriptive shares of "independent / dependent / interacting"
are not quantum amplitudes or probabilities.

## How atom pairs are defined

- **Inside a cubus**, two atoms are paired when they are bonded. The bond is either covalent or
  a metal–ligand hapto interaction (η²–η⁶), which is read from the graph, not from a single
  distance. A cubus is a connected piece of that bond graph at a reference structure. It keeps
  its identity even when bonds to other cubi form later.
- **Between two cubi**, every atom pair *i* ∈ A, *j* ∈ B gets a smooth contact value. It is
  computed from the pair's distance relative to the two van der Waals radii,
  ρ = d / (R<sub>i</sub> + R<sub>j</sub>), and passed through a sigmoid that runs from 0 (far
  apart) to 1 (touching). The strongest pair sets how strongly the two cubi are linked. A bond
  that forms between cubi counts as a full connection.
