# Jet model

PLUTO fork used for [Maragkakis et al. (2026)](https://doi.org/10.1093/mnras/stag368). The solver is
upstream PLUTO; what is new is a jet particle type and the problem setup around it.

## Branches

| Branch | Contents |
|---|---|
| `jets` | the jet model as run in the paper, the default branch |
| `jets1` | variant |
| `jets_single` | single-jet version |

## How it works

`PARTICLES_JETS` adds Lagrangian particles carrying the jet budget. They are injected at the centre
of the domain and deposit mass, momentum and energy onto the cells they occupy, reproducing on a
static mesh the injection the SPH and moving-mesh versions do directly. Deposition is weighted to a
target neighbour mass, so each particle couples to a comparable amount of gas whatever the local
resolution.

## Where it lives

| Path | Contents |
|---|---|
| `Src/Particles/particles_jets_update.c` | injection and update of the jet particles |
| `Src/Particles/particles_jets_feedback.c` | deposition onto the grid |
| `Src/Particles/makefile_jets` | build rules for the particle type |
| `init.c` | ambient medium, 2.5e-26 g/cm^3 at 1e7 K, and the jet boundary |
| `definitions.h` | `PARTICLES PARTICLES_JETS`, HD, 3D Cartesian, ideal EOS, one tracer |

## Parameters

Set in `pluto.ini`:

| Parameter | Paper value | Meaning |
|---|---|---|
| `PJET` | 5e45 | jet power, erg/s |
| `MJET` | 0.04 | mass per jet particle |
| `VJET` | 4e4 | jet velocity, km/s |
| `BH_DES_NGB_MASS` | 10 | target neighbour mass for deposition |
| `BH_MAX_NGB_MASS_DEVIATION` | 2 | tolerance on it |