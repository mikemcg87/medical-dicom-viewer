# Medical DICOM Viewer

A full-stack demo for browsing DICOM studies. The [FastAPI backend](backend/main.py) uses pydicom to read study and series metadata. The [React viewer](frontend/src/components/Viewer.jsx) uses Cornerstone.js to display a stack of images one slice at a time.

## What works

- Upload one or more DICOM files and choose a series to view.
- Move between slices with the mouse wheel or the previous and next controls.
- Adjust window width and level, pan and zoom.

[Multi-planar reconstruction](MPR_ROADMAP.md) is planned. The current viewer displays images in the acquired plane.

Use synthetic or anonymised demonstration files. This is a portfolio project for exploring imaging workflows.

## Tech Stack

### Backend
- **FastAPI** - Modern Python web framework
- **pydicom** - DICOM file parsing and manipulation
- **NumPy** - Numerical operations for image processing

### Frontend
- **React** - UI framework
- **Vite** - Build tool and dev server
- **Cornerstone.js** - Medical imaging display library
- **Cornerstone Tools** - Interactive tools for image manipulation

## Getting Started

### Prerequisites
- Python 3.8+
- Node.js 16+
- npm or yarn

### Backend Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

The backend will run on `http://localhost:8000`

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will run on `http://localhost:5173`

## Usage

1. Start both backend and frontend servers
2. Open your browser to `http://localhost:5173`
3. Upload DICOM files using the upload interface
4. Use the viewer controls to adjust window/level, zoom, and pan
5. Use the mouse wheel or the Prev and Next buttons to move through the stack.

## License

MIT License
