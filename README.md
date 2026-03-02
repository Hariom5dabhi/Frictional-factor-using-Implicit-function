Determination of Friction Factor from an Implicit Function

1. Introduction

In internal pipe flow, the **Darcy friction factor (f)** is a dimensionless parameter used to calculate pressure losses due to friction. It appears in the **:contentReference[oaicite:0]{index=0}**, which relates pressure drop to flow properties.

For turbulent flow in pipes, the friction factor is commonly determined using the **:contentReference[oaicite:1]{index=1}**, which is an *implicit equation* in terms of the friction factor.


2. Governing Equations

2.1 Darcy–Weisbach Equation

\[
\Delta P = f \frac{L}{D} \frac{\rho V^2}{2}
\]

Where:

- \( f \) = Darcy friction factor  
- \( L \) = pipe length  
- \( D \) = pipe diameter  
- \( \rho \) = fluid density  
- \( V \) = average velocity  

2.2 Colebrook–White Equation (Implicit Form)

For turbulent flow:

\[
\frac{1}{\sqrt{f}} =
-2 \log_{10}
\left(
\frac{\varepsilon/D}{3.7}
+
\frac{2.51}{Re \sqrt{f}}
\right)
\]

Where:

- \( f \) = Darcy friction factor  
- \( Re \) = Reynolds number  
- \( \varepsilon \) = pipe roughness  
- \( D \) = pipe diameter  

This equation is **implicit** because \( f \) appears on both sides and cannot be isolated algebraically.

 3. Need for Numerical Methods

Since the Colebrook equation cannot be rearranged explicitly for \( f \), numerical methods are required, such as:

- Fixed-point iteration  
- Newton–Raphson method  
- Secant method  
- Bisection method  


4. Numerical Solution Methods

4.1 Fixed-Point Iteration

Rearranged form:

\[
f =
\left[
-2 \log_{10}
\left(
\frac{\varepsilon/D}{3.7}
+
\frac{2.51}{Re \sqrt{f}}
\right)
\right]^{-2}
\]

**Procedure:**

1. Choose initial guess \( f_0 \) (e.g., 0.02)  
2. Substitute into the right-hand side  
3. Repeat until convergence  

Convergence criterion:

\[
|f_{n+1} - f_n| < \text{tolerance}
\]


4.2 Newton–Raphson Method

Define:

\[
g(f) =
\frac{1}{\sqrt{f}}
+ 2 \log_{10}
\left(
\frac{\varepsilon/D}{3.7}
+
\frac{2.51}{Re \sqrt{f}}
\right)
\]

Iteration formula:

\[
f_{n+1} = f_n - \frac{g(f_n)}{g'(f_n)}
\]

**Advantages:**

- Rapid convergence  
- High accuracy  

**Disadvantages:**

- Requires derivative  
- Sensitive to initial guess  


 4.3 Bisection Method

1. Select interval \( [f_a, f_b] \)  
2. Ensure \( g(f_a) \cdot g(f_b) < 0 \)  
3. Repeatedly halve the interval  

**Advantages:** Guaranteed convergence  
**Disadvantages:** Slower than Newton–Raphson  


5. Laminar Flow Case

For laminar flow (\( Re < 2000 \)):

\[
f = \frac{64}{Re}
\]

This is an explicit expression and does not require iteration.

6. Explicit Approximations

To avoid solving the implicit equation, explicit correlations are often used, such as:

- **:contentReference[oaicite:2]{index=2}**  
- Swamee–Jain equation  

These provide close approximations with small error for engineering applications.


 7. Algorithm Summary

1. Input Reynolds number \( Re \)  
2. Input relative roughness \( \varepsilon/D \)  
3. Select numerical method  
4. Choose initial guess  
5. Iterate until convergence  
6. Output friction factor \( f \)  

## 8. Conclusion

The friction factor for turbulent pipe flow is obtained from the Colebrook–White equation, which is implicit in \( f \). Because it cannot be solved analytically, numerical methods such as Newton–Raphson, fixed-point iteration, or bisection are required. Explicit approximations like the Haaland equation provide convenient alternatives when approximate solutions are sufficient.
