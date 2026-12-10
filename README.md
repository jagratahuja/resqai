# ResQAI

ResQAI is an educational emergency-response simulator. It combines a model trained on synthetic incidents with a constrained allocation solver so users can explore how limited response resources might be assigned across simulated incidents.

[Open the hosted frontend](https://resqai-jagrat.vercel.app/)

## How it works

```mermaid
flowchart LR
    A["React simulator"] --> B["Local Flask API"]
    B --> C["Random forest impact estimate"]
    C --> D["Resource demand estimate"]
    D --> E["PuLP allocation solver"]
    E --> A
    A --> F["Browser fallback when API is unavailable"]
```

- [`src/`](src/) contains the landing page and simulator, charts, request handling and browser fallback. It uses React, TypeScript, Vite, Tailwind CSS and Recharts.
- [`backend/app.py`](backend/app.py) provides Flask routes for status, model information, impact prediction and single- or multi-incident simulation.
- [`backend/ml/`](backend/ml/) contains the scikit-learn training code, serialized pipeline and evaluation metadata. The training code uses a held-out split of the synthetic input data.
- [`backend/optimization/`](backend/optimization/) estimates resource demand and uses PuLP to prioritize allocations under resource constraints.

## Run locally

Use Node.js 18 or later, npm and a Python 3.10+ environment compatible with the backend dependencies. In one terminal, start the Flask backend.

```bash
cd backend
python -m pip install -r requirements.txt
python app.py
```

Leave it listening at `http://127.0.0.1:5000`. In a second terminal at the repository root, start the frontend.

```bash
npm ci
npm run dev
```

Open the Vite address and choose **Simulator**. The frontend calls the loopback API from [`simulationApi.ts`](src/api/simulationApi.ts). If you need to regenerate the model, run `python ml/train_model.py` from `backend/`. To run the existing backend tests from that directory, install pytest with `python -m pip install pytest` and run `python -m pytest tests`.

## Status and limitations

ResQAI is an alpha-stage simulation. The hosted frontend is reachable and can show browser-generated results when the loopback API is unavailable. The model's measurements describe held-out synthetic data. Keep the Flask development server local, and use this project for exploration only. Useful next steps include labelling fallback results in the UI, pinning Python dependencies and wiring a configurable API endpoint for hosted evaluation.

See the [technical summary](documentation/app_summary.md) and [roadmap](documentation/roadmap.md) for project background.

## Attribution and license

The Optimizers 2026 project. The repository history credits [Jagrat Ahuja](https://github.com/jagratahuja) for integrating the backend and multi-incident flow and [`Matahari13`](https://github.com/Matahari13) for alpha release and deployment work.

MIT License, as declared in the project documentation.
