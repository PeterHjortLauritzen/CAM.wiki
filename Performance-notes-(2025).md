# Testing on 5400 cores (exactly 1 element per core)

Code specifiers:

- baseline: cam_development out-of-the-box
- OptDennis: John Dennis's optimizations in fvm_reconstruction_mod.F90

Compsets used:

- MTso: 93 levels, 41 tracers (specified oxidants)
- MTt4s: 93 levels, 139 tracers (full chemistry)

## Profile barrier effects on optimized code performance comparison

Below we compare OptDennis code with the baseline with and without profile barrier:

<img width="1553" height="682" alt="Screenshot 2025-10-22 at 1 20 57 PM" src="https://github.com/user-attachments/assets/654cc8e1-aee6-433b-a73b-f4b9e44b261a" />

The only change in OptDennis is optimizations in "FVM:tracers_reconstruct", however, execution without profile barrier leads to speed-ups in other parts of the code. Somewhat so with provide barrier on. Not sure what to make of this?

Same plot but for MTt4s:

[waiting in queue]

## Profile barrier effects on comparing MTso and MTt4s

<img width="1554" height="685" alt="Screenshot 2025-10-22 at 2 54 54 PM" src="https://github.com/user-attachments/assets/6188d062-0e80-42b7-94ae-d84a2f2af3e6" />

With approximately 3x more tracers the timing seems reasonabel (fvm_reconstruction_mod timing goes from ~2s to about ~8s).


