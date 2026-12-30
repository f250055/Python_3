# PAI Assignment 3 — NumPy, Pandas & Matplotlib

**Programming for AI (Assignment 3)** coursework notebook covering **NumPy**, **Pandas**, and **Matplotlib** — from array tracing and debugging through multi-dimensional sensor analysis, tabular EDA, multi-panel dashboards, and animated wave plotting.

---

## Notebook Overview

| Section | Topic | Focus |
|---|---|---|
| **Question 1** | Code Tracing | Predicting shapes, broadcasting, views vs. copies, and indexing outcomes |
| **Question 2** | Debugging | Diagnosing and fixing common NumPy & Pandas bugs |
| **Question 3** | Sensor Cube | Analyzing 3D array data from `data/sensor_cube.npy` & `data/sensor_meta.npz` |
| **Question 4** | Weather Stations | Cleaning, grouping, and analyzing `data/weather_stations.csv` with Pandas |
| **Question 5** | Student Performance | Exploring and summarizing `data/student_performance.csv` |
| **Question 6** | Dashboard | Multi-panel Matplotlib figure saved to `outputs/dashboard.png` and `outputs/dashboard.pdf` |
| **Question 7** | Surfaces & Animation | 3D/surface plotting and animated wave GIF (`wave.gif`) |

---

## Repository Structure

```text
Python_3/
├── Assignment3_Programming_for_AI.ipynb   # Main Jupyter notebook
├── data/
│   ├── sensor_cube.npy                    # 3D NumPy sensor array
│   ├── sensor_meta.npz                    # Sensor metadata archive
│   ├── student_performance.csv            # Student dataset
│   └── weather_stations.csv               # Weather station dataset
├── outputs/
│   ├── dashboard.png                      # Generated Matplotlib dashboard (PNG)
│   └── dashboard.pdf                      # Generated Matplotlib dashboard (PDF)
├── wave.gif                               # Generated wave animation
└── README.md
```

---

## Generated Visuals

![Dashboard](outputs/dashboard.png)

![Wave Animation](wave.gif)

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/f250055/Python_3.git
   cd Python_3
   ```
2. Install the required Python libraries:
   ```bash
   pip install numpy pandas matplotlib
   ```
3. Keep the folder layout intact so the notebook sits next to `data/` and `outputs/`.
4. Open `Assignment3_Programming_for_AI.ipynb` in **Jupyter** or **VS Code** and choose **Restart and Run All**.
5. Outputs are saved to `outputs/dashboard.png`, `outputs/dashboard.pdf`, and `wave.gif`.

---

## Key Lesson Learned

> **One thing that was hard:** Telling **views** from **copies** in NumPy. Slicing returns a view, so writing into a slice silently changed the original array (Q1 and Q2d). I fixed it by using `.copy()` explicitly and printing the original array after each change.

---

## Author

**Mohammad Ali Abdullah** (`25F-0055`) — BS Artificial Intelligence, FAST-NUCES (Chiniot-Faisalabad Campus)  
GitHub: [github.com/f250055](https://github.com/f250055)
