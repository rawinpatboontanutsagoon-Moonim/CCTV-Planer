# W District – CCTV Planner

Web-based tool for planning CCTV camera and Footfall counter placement on floor plans.

## Live Demo

Open: `https://<your-username>.github.io/<repo-name>/`

## Features

- Import floor plan from PDF or image (PNG/JPG)
- Place CCTV cameras and Footfall counters with adjustable FOV cone
- Per-camera customization: name, color, model, lens, height, notes
- ON/OFF status with visual indicator
- Per-camera icon size scaling
- Scale calibration (pixel-to-meter conversion)
- Multi-page projects
- Export to PNG, PDF, Excel
- Save / Open project as `.json`
- Local autosave via browser storage

## Tech

Single-file HTML — no build step, no server. Uses CDN for:

- PDF.js (PDF rendering)
- jsPDF + html2canvas (PDF export)
- SheetJS (Excel export)

## License

Private project.
