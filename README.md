# MathCam

MathCam is a PhotoMath-style iOS app (SwiftUI) with a Python back end. It has two solvers for the same `/solve/text` endpoint: a symbolic solver built on SymPy (`main` branch) and a local LLM served by Ollama that answers with step-by-step reasoning (`cyprien` branch).

Write-up on Medium: https://medium.com/@cypoudart

## Goal

A symbolic solver returns exact answers, but only for input it can parse: equations and inequalities in `x`, arithmetic expressions. A math-tuned LLM accepts free-form problems (word problems, derivatives, "solve this system") and explains its steps, at the cost of running a 7B model on your machine. The project builds both so you can try them on the same input.

## Repository layout

The `main` branch holds the app and the SymPy solver. The LLM solver lives on the `cyprien` branch (see below).

```
frontend/PhotoMath.xcodeproj    iOS app (target iOS 18.4)
frontend/PhotoMath/             SwiftUI views and on-device solvers
backend/api/main.py             FastAPI: POST /solve (image), POST /solve/text (form field "equation")
backend/ml_models/math_solver/  SymPy solver used by the API
backend/ml_models/ocr/          image preprocessing for the camera path
backend/math_engine/            standalone copy of the SymPy solver with a terminal loop
docs/ARCHITECTURE.md            architecture notes (French)
```

### iOS app

- `ContentView` is the camera screen (frame guides, capture button) and opens the calculator, history and menu. `CameraView` wraps an AVFoundation capture session, but the main screen does not use it yet and the capture button has no action.
- `CalculatorView` is a custom math keyboard with tabs for basic operations, functions, trigonometry and calculus, plus a letter pad. It re-solves on every key press: on iOS through `SwiftMathSolver` (on device), on macOS through `PythonBridge`, which calls the Python solver.

### SymPy solver

`backend/ml_models/math_solver/math_solver.py` splits the input on `=`, `<`, `>`, `<=`, `>=`, `≤`, `≥`, parses both sides with SymPy and then:

- solves equations in `x` with `sympy.solve` (fractions kept exact),
- solves single-variable inequalities with `solve_univariate_inequality`,
- checks equations and inequalities without `x` for truth,
- evaluates plain expressions numerically.

It returns an empty string while the input is incomplete, so a caller can solve as the user types. SymPy needs explicit multiplication: `2*x + 3 = 7` solves to `x = 2`, `2x + 3 = 7` returns nothing.

### Camera path: not finished on `main`

`backend/ml_models/ocr/image_processor.py` preprocesses the photo with OpenCV (grayscale, Gaussian blur, adaptive threshold, dilation). The recognition step is a placeholder that returns the fixed string `2x + 3 = 7`, so `POST /solve` does not read the image yet. The `timothe` branch replaces it with pix2tex (LaTeX OCR).

## Branch `cyprien`: local LLM solver

- `backend/solver/` sends the problem to an Ollama model with a system prompt that requires a `STEPS:` / `ANSWER:` format, then parses the reply into a list of steps and a final answer. If the model ignores the format, the parser falls back to a `\boxed{...}` answer (the Qwen2-Math habit) and to numbered or paragraph steps.
- Configuration comes from environment variables: `MATHCAM_MODEL` (default `mathcam`), `MATHCAM_OLLAMA_HOST`, `MATHCAM_TEMPERATURE` (default 0.1), `MATHCAM_MAX_TOKENS` (default 2048).
- `backend/Modelfile` builds the `mathcam` model on top of `qwen2-math:7b` with a longer math system prompt.
- `backend/benchmark.py` runs 32 problems across 12 domains (arithmetic, algebra, logarithms, derivatives, integrals, inequalities, word problems, ...) and checks each answer by keyword match. The repository does not store benchmark results.
- `backend/cli.py` is an interactive terminal front end; `backend/api/main.py` adds a `/health` endpoint and returns `steps` and `answer`.
- `backend/tests/test_solver.py` has 15 tests. The config, prompt and parsing tests run without Ollama; the health check and end-to-end tests need a running Ollama server with the model pulled.

## How to run

SymPy solver in the terminal:

```bash
cd backend
pip install sympy
python math_engine/math_solver.py
```

API (`requirements.txt` pins TensorFlow 2.12, which needs Python 3.8 to 3.11):

```bash
cd backend
pip install -r requirements.txt
python -m api.main                       # http://localhost:8000
curl -X POST -F 'equation=2*x + 3 = 7' http://localhost:8000/solve/text
```

LLM solver, on the `cyprien` branch:

```bash
git checkout cyprien
cd backend
pip install -r requirements.txt
ollama pull qwen2-math:7b
ollama create mathcam -f Modelfile
python cli.py                            # or: python benchmark.py
pytest tests                             # parsing tests run offline
```

iOS app: open `frontend/PhotoMath.xcodeproj` in Xcode (iOS 18.4 SDK) and run on a device or simulator.

## Credits

Cyprien Oudart. pix2tex OCR on the `timothe` branch by O-ConnorV.
