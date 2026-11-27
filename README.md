# Beat the PID

**[▶ Play the game](https://kata030.github.io/beatthepid/)**

A browser-based control challenge that teaches PID control by letting you compete against a real PID controller. Keep a simulated temperature near a changing setpoint with a single valve, then compare your mean absolute error against the controller.

## How to play

1. **Start** the simulation.
2. Adjust the valve position from **0–100%**.
3. Follow the changing yellow setpoint on the chart.
4. Try to keep the blue temperature trace closer to the setpoint than the orange PID trace.
5. Stop the run when you are ready to see the final scores.

The player and PID controller are scored with **mean absolute error (MAE)**: the lower the score, the better the control.

## Controls

- **Valve position** — directly controls heating power.
- **Setpoint preview** — choose how far ahead future setpoints are visible.
- **Settings** — adjust simulation and PID parameters, valve response values, and setpoint behavior.
- **Reset** — restore the simulation to its initial state.
- **Stop** — end the current run and open the result summary.
- **Theme** — switch between dark and light modes.
- **Fullscreen** — expand the game interface.
- **Help** — open the in-game instructions.

## Learn by experimenting

Use the Settings panel to tune the PID controller or change the process dynamics. Observe how proportional, integral, and derivative behavior affect overshoot, settling time, and steady-state error.

Useful experiments include:

- High proportional gain and too little damping
- Integral gain that is too strong
- Large valve steps and changing setpoints
- Comparing manual valve control with automatic PID control

## Run locally

The project is a single static HTML file and does not require a build step.

```bash
git clone https://github.com/kata030/beatthepid.git
cd beatthepid
```

Open `index.html` directly in your browser, or serve the directory locally:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Technology

- HTML, CSS, and vanilla JavaScript
- [Chart.js](https://www.chartjs.org/) for real-time temperature plotting
- Google Fonts for the SCADA-inspired interface
- GitHub Pages for hosting

## License

Licensed under the [GNU General Public License v3.0](LICENSE).
