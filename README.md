# Elementary Row Operations Matrix Solver

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1mAv01fbzETux3s-VOa380QXGRUzFR0R7?usp=sharing)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Library](https://img.shields.io/badge/Library-Gradio%20%7C%20SymPy%20%7C%20Pandas-orange)

A web-based interactive tool to perform **Gauss-Jordan Elimination** (Elementary Row Operations(ERO)) with detailed, step-by-step logging. Designed for students, educators, and engineers to visualize matrix transformations, calculate inverses, and solve Systems of Linear Equations (SPL).

## Key Features

* **Step-by-Step Logging:** Records every elementary row operation (Swap, Scale, Eliminate) with a formatted matrix view.
* **Exact Arithmetic:** Uses **SymPy** to handle fractions (e.g., `1/3`, `5/7`) precisely, avoiding floating-point errors common in standard calculators.
* **Solution Analysis:** Automatically interprets the final RREF matrix to determine if the system has:
  * Unique Solution
  * Infinite Solutions (identifies Free Variables)
  * No Solution (Inconsistent System)

* **Professional UI:** Built with **Gradio**, featuring an auto-resizing grid and monospace logs for perfect alignment.
* **Multiple Modes:**
  1. **RREF:** Converts any matrix to Reduced Row Echelon Form.
  2. **Inverse Matrix:** Calculates A inverse using the augmented matrix method [A|I].
  3. **Linear System (SPL):** Solves for variables x1, x2, ..., xn.

## Tech Stack

* **Language:** Python
* **Frontend:** Gradio (Web Interface)
* **Math Engine:** SymPy (Symbolic Mathematics)
* **Data Handling:** Pandas & NumPy

## How to Use

### Option 1: Run on Google Colab (Recommended)

Click the "Open in Colab" badge at the top of this README. It will launch the notebook in a cloud environment.

1. In Colab, Click `File`->`Save a Copy ...`
2. Run **Cell 1** to install dependencies (`gradio`, `sympy`).
3. Run **Cells 2, 3, and 4** to load the logic and UI.
4. Click the **Public URL** generated at the bottom of Cell 4 to open the app.

### Option 2: Run Locally

If you prefer running it on your local machine:

1. **Clone the repository:**
```
git clone https://github.com/salsilsulselsol/ERO-Matrix-Solver.git
```
```
cd ERO-Matrix-Solver
```
2. **Install dependencies:**
```
pip install gradio sympy pandas numpy
```
3. **Run the script:**

*(Note: You need to export the code from the .ipynb file to a .py file first)*
```
python app.py
```

## Screenshots

### 1. Matrix Input & Setup
_The main interface allows for easy setup and data entry (supporting fractions)._

<img src="https://github.com/user-attachments/assets/d7f74daa-7f1e-42bd-8b24-07fab6b8b4c7" width="750" alt="Main Interface" />

<br><br>

_Close-up view of selecting the operation mode (e.g., Step-by-Step SPL)._

<img src="https://github.com/user-attachments/assets/fbaa04d4-25b8-4199-b8c8-d5195579fa3b" width="350" alt="Mode Selection Dropdown" />

<br><hr><br>

### 2. Execution & Analysis View
_Side-by-side comparison of the detailed logging process and the final automated conclusion._

| Step-by-Step Execution Log | Final Conclusion Summary |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/f6acdc9c-d559-4079-b9b3-2a33e9855283" width="100%" alt="Step-by-step Log" /> | <img src="https://github.com/user-attachments/assets/f8e0ed36-b47c-48a8-b285-0882389ba57b" width="100%" alt="Final Conclusion" /> |

---

## Author

**Faisal Nur Qolbi**
[LinkedIn Profile](https://www.google.com/search?q=https://www.linkedin.com/in/YOUR_LINKEDIN_USERNAME)

---
