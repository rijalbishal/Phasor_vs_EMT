# RL transients: differential equations vs. steady-state phasors

A short Python demo comparing a time-domain RL circuit solution with a sequence of steady-state phasor solutions. The resistance increases and then returns to its original value. The plots show instantaneous current, the transient difference, and one-cycle RMS current.

## Circuit

![Per-phase series RL circuit](circuit.svg)

The system is balanced, star-connected, and supplied by an ideal three-phase voltage source. All phase resistances switch together. The script solves phase A as a representative phase. Phases B and C use source angles of -120° and +120°, respectively; their transient offsets depend on their own switching angles.

| Parameter | Value |
|---|---:|
| Phase-to-neutral supply | 120 V RMS |
| Frequency | 60 Hz |
| Inductance per phase | 0.10 H |
| Resistance before 0.30 s | 1 Ω |
| Resistance from 0.30 to 0.65 s | 6 Ω |
| Resistance after 0.65 s | 1 Ω |
| Simulation duration | 1.20 s |
| Initial condition | Initial sinusoidal steady state |

These illustrative values make the transient decay easy to observe. Edit the parameters at the top of `rl_demo.py`. Set `i0 = 0.0` to include startup from zero current for phase A.

## Run

Requires Python 3 with NumPy, SciPy, and Matplotlib.

```bash
pip install -r requirements.txt
python rl_demo.py
```

The script displays the plots and saves `comparison.png` in the current working directory. Upload all files from this folder to the same GitHub repository directory to display the images in this README.

## Equations

For phase A, the instantaneous source voltage is

$$v(t)=\sqrt{2}V_{\mathrm{rms}}\cos(\omega t),\qquad \omega=2\pi f.$$

The differential equation is

$$L\frac{di}{dt}+R(t)i=v(t).$$

The solver stops at each resistance change and restarts with the same inductor current. The current therefore remains continuous.

The steady-state phasor prediction is recalculated for the active resistance:

$$\underline I(t)=\frac{V_{\mathrm{rms}}}{R(t)+j\omega L},\qquad i_{\mathrm{phasor}}(t)=\sqrt{2}\operatorname{Re}\!\left\{\underline I(t)e^{j\omega t}\right\}.$$

This prediction can jump at a resistance change because it omits the transient term. It represents successive steady states, not a dynamic phasor simulation.

Within each interval of constant resistance after a switch at time $t_s$:

$$i(t)-i_{\mathrm{phasor}}(t)=\left[i(t_s)-i_{\mathrm{phasor}}(t_s)\right]e^{-(t-t_s)/\tau},\qquad \tau=\frac{L}{R}.$$

At 6 Ω, five time constants take about **83 ms (5 cycles)**. After the return to 1 Ω, they take **500 ms (30 cycles)**. After five time constants, about 0.67% of the initial transient remains. Duration and amplitude are separate: switching angle and resistance change also determine the initial mismatch.

## RMS comparison

Both instantaneous waveforms use the same trailing one-cycle RMS calculation:

$$I_{\mathrm{RMS}}(t)=\sqrt{\frac{1}{T}\int_{t-T}^{t}i^2(s)\,ds},\qquad T=\frac{1}{f}.$$

The code integrates squared current numerically. The first cycle is left blank because a full window is not yet available. This RMS includes the decaying offset in the ODE waveform.

The dotted **phasor magnitude** curve is the ideal steady-state RMS value, $V_{\mathrm{rms}}/\sqrt{R^2+(\omega L)^2}$. It updates immediately at each switch. The RMS calculated from the reconstructed phasor waveform takes a full cycle to replace the samples from the previous interval.

## Results

![Instantaneous and RMS current comparison](comparison.png)

- The ODE current remains continuous at each resistance change.
- The difference plot isolates the exponential transient; it is not numerical solver error.
- The return to 1 Ω produces the longer decay.
- Both methods approach the same sinusoidal steady state and RMS current.
- RMS smooths the waveform, so its differences can be less prominent than instantaneous differences.

The example illustrates a passive RL load. It does not imply that every phasor-based simulator omits all dynamics; dynamic phasor models can retain transient states.
