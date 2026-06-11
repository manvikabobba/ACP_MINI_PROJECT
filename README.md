# 2D Graphics Editor

## Project Details
* **Name:** Bobba Manvika
* **Subject:** Advanced C Programming
* **Date:** June 2026

---

### Program Overview
This program is a terminal-based **2D Graphics Editor** in C. It renders shapes (lines, rectangles, triangles, and circles) onto an $80 \times 24$ character canvas using `_` for empty space and `*` for pixels.

---

### How It Works

| Function | Algorithm / Mechanism | Logic |
| :--- | :--- | :--- |
| **Line** | Bresenham's Algorithm | Uses integer math to efficiently plot the closest pixels between two points. |
| **Rectangle** | 4x Line Render | Draws four connected lines using the top-left and bottom-right coordinates. |
| **Triangle** | 3x Line Render | Draws three connected lines between three distinct coordinate points. |
| **Circle** | Distance Formula | Scans the canvas and plots pixels where the distance from the center matches the radius ($r^2 \pm r$). Y-axis is scaled by 2 to fix terminal stretching. |

---

### Core System Functions
* `clearPicture()`: Fills the entire 2D array with `_`.
* `setPixel(int x, int y)`: Validates bounds ($0 \le x < 80$, $0 \le y < 24$) and plots a `*`.
* `displayPicture()`: Prints the current 2D canvas to the terminal.
* `main()`: Runs a continuous loop menu (`0` to `5`) to capture user coordinate inputs and update the graphics canvas dynamically.