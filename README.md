# Battery Safety Engineer: Note 7 Thermal Runaway Lab

An interactive browser-based educational simulation demonstrating lithium-ion battery thermal runaway, pouch swelling, display separation, and the real-world design tolerances behind the 2016 Samsung Galaxy Note 7 recall.

## Features
- **Dual-View Hardware Simulation:** Inspect both an internal PCB/battery cutaway and a side-profile view (with Solid and X-Ray toggles) showing gas expansion lifting the OLED display assembly.
- **Interactive Controls:** Adjust CPU stress load and ambient temperature, drag-and-drop the USB-C charging cable, toggle active cooling fans, switch on an IR thermal overlay, and scrub forward/backward through a Play/Pause telemetry timeline.
- **Playable Safety Challenges:** Three timed engineering scenarios with pre-mission briefings, including a near-miss heavy smoke venting challenge.
- **Engineering Breakdown Modal:** Built-in educational guide explaining separator short circuits, electrolyte gas venting, and the two distinct manufacturing defects (pouch corner pinching and ultrasonic welding burrs).

## Quick Setup for GitHub Pages
1. Create a new repository on GitHub (e.g., `battery-safety-engineer`).
2. Upload `index.html` and `README.md` to the root of the `main` branch.
3. Open **Settings -> Pages** in your repository.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. Your playable web game will go live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.
