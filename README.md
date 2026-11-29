# Interpolation

Swing desktop program that builds an interpolation polynomial through a table of points and plots it. Written as a numerical methods exercise in 2018.

## What it does

The window has a points table with X and Y columns, two input fields, a log pane and a graph panel.

The `Add point` button appends the x and y from the fields to the table. `Build` reads the table, sorts the points by x, constructs the polynomial and redraws the graph. `Calculate` takes an x value and appends `Value at x = 1.5 is 2.25` to the log. `Clear` resets the table.

The graph samples the polynomial at every pixel column across the plot area, marks the points as 5 px yellow circles, and draws grey grid lines labelled with the lower and upper x and y values. Both axes get 20% of empty padding around the data range, so the curve never touches the panel border.

## How it works

`math/NewtonBackInterpolator` is the only factory implementation. `makeInterpolator()` copies and sorts the list, rejects an empty list, computes the step `h = x1 - x0` and throws `InterpolationException("Distance between points on X axis must be equal")` when any neighbouring gap differs from `h` by more than `h/10000`. The result is an anonymous subclass of `AbstractInterpolator`, which holds the defensively copied, sorted point list and implements `lower()` and `upper()`.

`evaluate()` is the Newton backward-difference formula with `q = (x - x_n) / h`, summing `difference(n - 1 - i, points, i) * q(q+1)...(q+i-1) / i!`:

```java
result += difference(n - 1 - i, points, i) * qMulti / fact;   // qMulti = q(q+1)...(q+i-1), fact = i!
```

`difference(value, points, order)` builds the finite differences recursively from the y values. Checked against y = x² on x = 0, 1, 2, 3: the interpolant returns 2.25 at x = 1.5 and 6.25 at x = 2.5.

`graphics/GraphDisplay` paints the curve one pixel column at a time, converting the column back to a data x with `graphToValue()` and calling `evaluate()`, then connecting the pixel to the previous one. The `InterpolationException` the signature allows is caught per column and ignored.

## Build

`pom.xml` carries only coordinates: no dependencies, no `<build>` section, no jar plugin. All sources compile with `javac` (checked with JDK 21), but the result does not start, because every Swing field in `core/MainWindow` (`rootPanel`, `points`, `log`, the buttons) is created by IntelliJ's GUI Designer from `core/MainWindow.form`. A plain `javac` build throws `NullPointerException` in `initTableModel`.

Open the project in IntelliJ IDEA (project files are committed) and run `core.MainWindow`. `src/main/resources/META-INF/MANIFEST.MF` sets `Main-Class: core.MainWindow` for the jar artifact configured in `.idea/artifacts/Interpolation_jar.xml`.

## Limits

Only the backward form exists: no Lagrange, no forward differences, no splines.

Equal spacing is mandatory, so uneven point sets are rejected with an error message.

`evaluate()` never checks that the argument lies inside `[lower(), upper()]`, so the polynomial is extrapolated silently outside the data range.

`interpolateValue()` logs "Error: Interpolator is null" and then dereferences the null interpolator anyway, so pressing Calculate before Build ends in a `NullPointerException` rather than in the message. No tests.

Course work, 2018.
