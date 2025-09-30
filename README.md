Student ID: 672515
OLAP DEMO (Python + pandas + SQLite)

This project is a **simple demonstration of OLAP operations** in Python using:
- **ROLAP** (Relational OLAP) – queries run on relational tables with SQL
- **MOLAP** (Multidimensional OLAP) – pivot-table style cubes in memory
- **HOLAP** (Hybrid OLAP) – combining relational detail with in-memory summaries
- Classic OLAP interactions: **slice, dice, drill-down, roll-up**

---

## How It Works
1. Creates two tables in SQLite:
   - `employees` with sample staff (name, age, salary, dept_id)
   - `departments` with 3 departments (HR, Engineering, Sales)
2. Loads them into a database (`olap_demo.db`) via pandas.
3. Runs **ROLAP**: SQL aggregation to compute average salary by department.
4. Runs **MOLAP**: pivot table (Department × Age) as a small cube.
5. Runs **HOLAP**: fetch details with SQL, then summarize with pandas.
6. Demonstrates:
   - **Slice**: filter by one department (e.g., Engineering).
   - **Dice**: filter by multiple conditions (e.g., HR & salary > 60k).
   - **Drill-down**: go from summary to employee-level detail.
   - **Roll-up**: aggregate to total salary by department.
7. Plots bar charts & heatmaps with **Seaborn/Matplotlib** to visualize results.
8. Installation & Usage

### Requirements
- Python 3.9+  
- Libraries: `pandas`, `numpy`, `sqlite3`, `seaborn`, `matplotlib`

---

## Run the Script
```bash
pip install pandas numpy seaborn matplotlib
python olap_demo.py


```bash
pip install pandas numpy seaborn matplotlib
python olap_demo.py
