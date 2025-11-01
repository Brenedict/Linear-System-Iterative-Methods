## Simulation Overview

A simulation and analysis of the **Jacobi** and **Gauss-Seidel methods**, two classical iterative techniques used to **solve systems of linear equations**. The simulation allows users to observe how both algorithms perform under various conditions and **compare their efficiency and stability**.

___

#### The simulation uses the following Java libraries
- **Swing** - graphical interface.
- **JFreeChart** - visualizing convergence behavior and error trends.

___

### Simulation setup

Set the coefficients and constants of the linear equations in the [SystemEquations.java »](./src/SystemEquations.java) class.

**Sample Three Equations:**
```Java
    Equation 1: 5x - 2y + 3z = -1
    Equation 2: -3x + 9y + z = 2
    Equation 3: 2x - y - 7z = 3
```

**Coefficients and Constants Code Equivalent:**
```Java
// Equation coefficients
private static final double[][] matrix = {
        {5, -2, 3},
        {-3, 9, 1},
        {2, -1, -7}
};

// Equation constants
private static final double[] constants = {-1, 2, 3};
```

**Setting convergence criterion for iterations:**
```Java
if (error <= 1e-15) {
    break; // Convergence criterion
}
```
___

### Simulation Visualization

- **Jacobi Graphical Visualization**
![Jacobi-Tab](./system-screenshots/Jacobi-Tab.PNG)

- **Gauss-Seidel Visualization**
![Gauss-Seidel-Tab](./system-screenshots/Gauss-Seidel-Tab.PNG)

- **Jacobi and Gauss-Seidel Side-by-Side**
![Jacobi-Tab](./system-screenshots/Jacobi-Gauss-Tab.PNG)