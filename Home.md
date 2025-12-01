# Electron-Simulation Wiki

Welcome to the **Electron-Simulation** wiki! 👋
I’m Harsh, the author behind this project.

If you peek into **main.py**, you’ll notice the code is largely self-explanatory. While I could have implemented this simulation without **SimPy**, I chose to use it because the main focus of this project is **simulation** itself.

Whether you love it or hate it, this is the approach I went with.

> Note: If your goal is just to have precise and easy control over the simulation physics, you could implement it without **SimPy** and still get the same results.

---

## How the Simulation Works

The simulation models **electrons moving under Coulomb forces** in a 2D space. Here's a breakdown:

1. **Electron Initialization**

   * Each electron has a **position** and **velocity**.
   * Positions are randomly assigned inside the canvas, and velocities are randomly initialized within a maximum speed (`V0`).

2. **Physics Calculation**

   * Every simulation step, the program calculates **pairwise Coulomb forces** between all electrons using Coulomb's law:
     [
     F = k \frac{q_1 q_2}{r^2}
     ]
   * These forces are converted to **accelerations**, which update each electron’s **velocity** and **position**.

3. **Boundary Collisions**

   * Electrons reflect off the edges of the canvas, ensuring they stay within the visible area.

4. **Drawing**

   * Each electron is drawn as a small circle on the canvas.
   * The canvas updates every frame at a fixed **FPS**, giving smooth motion.

5. **Controls**

   * Press **K** to add an electron.
   * Press **L** to remove an electron.
   * The simulation dynamically adjusts without restarting.

6. **Async Execution**

   * Python runs the simulation loop **asynchronously** using `asyncio` so the browser can handle interactions without freezing.

---

This approach makes it easy to **experiment with physics** while keeping everything visible and interactive.

