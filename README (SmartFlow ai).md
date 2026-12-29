# SmartFlow AI

**Adaptive traffic signals, emergency green corridor and incident detection, with security built in.**

Built by **Team Diamond**, Thapar Institute of Engineering and Technology, for the Cyber AI Hackathon 2026 (University of Derby, UK).
Theme: *AI for Smart Urban Mobility and Road Safety*.

---

## The problem

Cities still rely on fixed-time signals, manual emergency clearance and late incident reports.

1. **Static signals.** Every approach gets the same green time whatever the demand, so green is wasted on empty roads while busy roads queue up.
2. **Slow emergency response.** Nothing automatically clears a path for an ambulance or fire engine.
3. **Late incident detection.** Accidents are noticed only after queues have formed, which causes secondary crashes and long jams.

All three share one root cause: signals do not respond to what is actually happening on the road. Because signals are critical infrastructure, any fix must also be secure against spoofed requests and tampered sensor data.

## The solution

One platform with three modules and a security layer.

```
Camera / sensor feed -> AI perception (vehicle counts) -> Signal Optimizer
                                                       -> Emergency Green Corridor
                                                       -> Incident Detector
                                                       -> Control dashboard + alerts
```

| Module | What it does |
|---|---|
| **Signal Optimizer** | Sizes each green from 15 to 55 s using the current queue plus expected arrivals. Picks the next approach by pressure and waiting time, and ends a green early once the road is empty. |
| **Emergency Green Corridor** | Verifies a signed ambulance request, then turns signals green in sequence ahead of the vehicle. Normal control resumes after it passes. |
| **Incident Detector** | Flags a sudden speed drop (more than 40% against recent history) together with unusual queue length, for three readings in a row. Also detects a blocked junction approach when a green moves no vehicles. |
| **Security layer** | HMAC-signed emergency requests, sensor sanity checks and a fail-safe fallback to fixed-time. |

## Live demo (interactive prototype)

The prototype is a single self-contained HTML page. Open `SmartFlow_AI_v2.html` in a modern browser. No install or server is needed.

**What you can do in the demo**

- **Scenario builder.** Choose any of eight cases to see a fixed-time junction and a SmartFlow junction side by side under identical traffic:
  Normal, Rush hour, Accident, Ambulance, Rush + Accident, Rush + Ambulance, Accident + Ambulance, All three.
- **Comparison table.** Average wait, vehicles waiting and vehicles cleared for both junctions.
- **Panels.** Vehicles waiting per approach, AI green time, a 10-minute congestion forecast and the signal state.
- **Emergency corridor.** The same ambulance route replayed with and without the corridor, with time saved.
- **Incident detector.** A speed chart for road segment S4 with the alert card.
- **Security by design.** Send a valid, forged or replayed request, or tamper with a sensor feed, and watch the junction flag it and fall back to fixed-time.
- **Run full demo** plays everything in order. **Play 5-min video** plays a narrated tour that you can screen-record.

## Security by design

**Signed emergency requests**

Each request has the form `vehicle|route|timestamp|nonce` signed with HMAC-SHA256. The control centre accepts it only if all three checks pass:

1. the signature matches,
2. the timestamp is within 5 seconds,
3. the nonce has not been used before.

A forged request fails check 1. A replayed request fails check 3.

**Sensor sanity checks and fail-safe**

A reading is flagged if it exceeds 150 vehicles or jumps by more than 25 in one step. A flag makes the junction fall back to fixed-time and logs the event. Adaptive control returns after 10 seconds of sane readings.

## Backend logic

The prototype runs the same logic in JavaScript inside the page. A Python version of the core pieces (HMAC verification, sensor guard, adaptive green time, incident detector and a FastAPI endpoint) is provided for the backend design.

Suggested layout:

```
.
|-- SmartFlow_AI_v2.html     # interactive prototype
|-- backend/
|   |-- security.py          # HMAC signing and verification, SensorGuard
|   |-- optimizer.py         # green_time()
|   |-- incident.py          # IncidentDetector
|   `-- main.py              # FastAPI app
`-- README.md
```

Run the API:

```bash
pip install fastapi uvicorn pydantic
uvicorn backend.main:app --reload
```

Set the signing key through an environment variable. Never commit a real key.

## Honest scope: what is real and what is simulated

| Part | Status |
|---|---|
| Signal timing logic, waiting and queue statistics | Real logic, running on simulated traffic |
| HMAC verification, sanity checks, fallback | Real logic |
| Incident detection rule | Real logic |
| Traffic itself | **Simulated.** No real camera or road data is used |
| Vehicle detection | **Simulated.** The green boxes illustrate what a YOLO model would output. No model is running in the prototype |
| Congestion forecast | A lightweight damped-trend model, not a trained neural network |
| HMAC key in the demo | A throwaway demo key |

Results are indicative because they come from a simulation. Exact figures vary from run to run, and the numbers on the project slides are illustrative.

Modelling assumptions in the combined scenarios: the ambulance always arrives on the North approach, starts with at most 8 cars ahead of it, and reaches the junction 14 s after its request.

## Planned technology stack

Vision: OpenCV, YOLO (Ultralytics). AI and backend: Python, PyTorch, scikit-learn, FastAPI. Simulation: SUMO with TraCI. Frontend: React dashboard. Alerts: WebSocket. Security: HMAC.
Estimated prototype budget: about 130 GBP, mostly cloud credits and a Raspberry Pi demo camera.

## Roadmap

- Run real YOLO detection on recorded traffic video.
- Replace the trend forecast with a trained model such as an LSTM.
- Connect to SUMO through TraCI for validated simulation runs.
- Add a green wave across neighbouring junctions and an allowlist of authorised emergency vehicle IDs.
- Pilot at a real junction.

## Team

Team Diamond: Hitpriya Mangla (team leader), Diya Singla, Piyush Singh, Vimarsh Shukla.

## References

1. P. A. Lopez et al., "Microscopic Traffic Simulation using SUMO," IEEE ITSC, 2018.
2. Eclipse SUMO documentation: https://sumo.dlr.de/docs/
3. J. Redmon et al., "You Only Look Once: Unified, Real-Time Object Detection," CVPR, 2016.
4. Ultralytics YOLO documentation: https://docs.ultralytics.com
5. H. Wei et al., "A Survey on Traffic Signal Control Methods," arXiv:1904.08117, 2019.
6. F. V. Webster, "Traffic Signal Settings," Road Research Technical Paper No. 39, HMSO, 1958.
7. P. B. Hunt et al., "SCOOT: A Traffic Responsive Method of Coordinating Signals," TRRL Laboratory Report 1014, 1982.
8. H. Krawczyk, M. Bellare, R. Canetti, "HMAC: Keyed-Hashing for Message Authentication," RFC 2104, IETF, 1997.
