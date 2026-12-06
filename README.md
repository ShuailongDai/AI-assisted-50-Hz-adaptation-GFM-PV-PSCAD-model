# AI-assisted-50-Hz-adaptation-GFM-PV-PSCAD-model


50 Hz Grid-Forming PV Switching Model for PSCAD

This project adapts the 60 Hz PSCAD model Generic_GFM_switching.pscx for a 50 Hz grid. AI assisted with the parameter changes and documentation. The 50 Hz project passed static file checks. Compilation and electromagnetic transient (EMT) simulation have not yet been verified.

Model origin

The original project credits the Electric Power Research Institute (EPRI) and identifies the University of Illinois Urbana-Champaign, the University of Washington and the University of Minnesota as collaborators on the underlying concepts. This repository documents an independent frequency conversion.

What changed

The English conversion report lists all 35 edits, including the original and revised values and the relevant PSCAD IDs.

Area

Change

Network and measurements

Updated nominal frequency settings for lines, transformers, fixed loads and meters from 60 Hz to 50 Hz.

Controls and PLL

Updated frequency references, angular-frequency defaults and the PLL feedforward term. The nominal angular frequency is now 100π rad/s (approximately 314.16 rad/s).

Frequency monitoring

Adjusted the load-frequency measurement gain and shifted two frequency plots down by 10 Hz.

The 14 low-pass filters retain their original 120 Hz bandwidth. The model retains the original 10 s simulation duration, 5 µs time step and 250 µs output interval.

Running and checking the model

Open Generic_GFM_switching_50Hz.pscx in PSCAD with a configured EMTDC compiler.

Build the project, review the build messages and run the case.

Measure the settled AC voltage period over several cycles. The nominal 50 Hz target is 20 ms.

For a comparison, run the original 60 Hz project at the same operating point with the same disturbance. Compare steady-state active and reactive power, DC voltage, and recovery after the disturbance.

The static checks covered XML structure, project-local component references and preservation of the original file. A Windows DLL relocation error prevented PSCAD from starting during validation. No simulated waveforms or measured performance results are available for this conversion.

Reports

English report (PDF)


Feedback

Questions, corrections and independent simulation results are welcome. Please open a GitHub issue and include your PSCAD and compiler versions, the operating point, and steps to reproduce the result. For waveform differences, please identify the signal, units and event time, and attach a plot if available.
