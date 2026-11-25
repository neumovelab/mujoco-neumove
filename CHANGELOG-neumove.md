# mujoco-neumove changelog

Changes made by this fork, on top of upstream MuJoCo. Upstream's own changelog is
[doc/changelog.rst](doc/changelog.rst) and is left untouched so it stays mergeable.

The `diffneusim-elastic` branch is upstream MuJoCo 3.16.0 with compliant-tendon (elastic tendon)
muscles that reproduce DiffNeuSim's. Versions are the upstream version with a `+neumove` label.

## v3.16.0+neumove1.0

Two muscle actuators with an elastic tendon, as proposed upstream in google-deepmind/mujoco#3943:

- `<millard2012>`: OpenSim's `Millard2012EquilibriumMuscle`, with OpenSim's parameters and curves.
- `<geyer2010>`: the muscle of Geyer and Herr (2010) as DiffNeuSim implements it (jinsimul-cuda
  `core/mtu`); force within 3.7e-6 F_max of DiffNeuSim's on all 356 muscles of its body.
- `act = [fiber, activation]` per muscle, with fiber = l_ce/l_opt - 1; `mj_muscleEquilibrium` sets
  every fiber to its isometric equilibrium after a pose is set rather than integrated.

On top of the upstream proposal, the activation of DiffNeuSim's muscles can be written on the
shortcuts. DiffNeuSim runs MuJoCo's `mju_muscleDynamics` with a smooth switch between the time
constants (`tausmooth`, 0.1 by default there), no excitation floor, and the fiber solved with the next
activation, for every muscle model:

- `<millard2012 tausmooth>`: width of the smooth switch between the activation and deactivation
  time constants, as on `<muscle>` and `<geyer2010>`. The default of 0 is OpenSim's abrupt switch.
  It is stored in `gainprm[9]` (`mjMILLARD_TAUSMOOTH`), the free slot, because dynprm is full.
- `actearly` is accepted on `<millard2012>` (default false, as OpenSim integrates activation and
  fiber together) and `<geyer2010>` (default true, Song's order).
- `mjs_setToMillard2012` and `set_to_millard2012` take `tausmooth` after `timeconst`, as
  `mjs_setToGeyer2010` does.

For DiffNeuSim's activation on a Millard2012 muscle: `tausmooth="0.1" minactivation="0"
actearly="true"`. For DiffNeuSim's `<geyer2010>` force: `c = exp(C)` for the active curve's residual,
`tausmooth="0.1"`, `rigidtendon="true"` where l_slack < 0.05 l_opt, and `fiberdamping="0"` on rigid
muscles.

There is no MJX wheel: MJX is upstream's, which has no compliant-tendon muscles. Wheels are built for
CPython 3.11 and 3.12 on Linux x86-64, macOS arm64 and Windows x86-64. The C suite passes (2011
tests).
