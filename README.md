# Stack_and_Subplot_visualization

This code visualizes how time is spent across multiple days using **two views in one figure**:
- A **stack plot** to show total hours split into activities
- A **line plot subplot** to compare each activity trend day-by-day

It’s a neat example of how the same data can tell different stories depending on the chart type.

---

## What the Visualization Shows

### 1) Stack Plot (Left)
Shows the combined daily hours broken into:
- Sleeping
- Working
- Playing

This helps answer: **“How is the total day divided?”**

### 2) Line Plot Subplot (Right)
Shows separate lines for each activity across days.

This helps answer: **“Which activity increases/decreases over time?”**

---

## Data Used
- `days`: 1 to 5  
- Activities (hours/day):
  - Sleeping: `[7, 8, 6, 7, 8]`
  - Working: `[6, 9, 8, 7, 6]`
  - Playing: `[2, 3, 4, 3, 2]`

---

## Library Used
- `matplotlib.pyplot`  
  Used for creating subplots, stack plot, line plots, titles, labels, legends, and layout:
  - `plt.subplots()`, `ax.stackplot()`, `ax.plot()`, `plt.tight_layout()`

---

## Output
- A single figure with **two side-by-side plots**:
  1. Daily Activity Stack Plot
  2. Subplot: Activity Lines

---

## Developer
Grishma C.D
