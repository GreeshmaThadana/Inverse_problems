# Inverse_problems

This project addresses the reconstruction of an unknown function X(s) from observed data
Y(t) governed by a Volterra integral equation of the first kind—an ill-posed inverse problem.
The continuous problem is discretized into a finite-dimensional system Ax=y using selected
basis functions, enabling numerical treatment. Two solution bases were explored: the Fourier
cosine basis, effective for smooth signals, and the piecewise linear hat basis, suitable for
localized features.

For underdetermined systems (n<m), a minimum G-norm approach was implemented,
leveraging the Gram matrix of the basis to obtain physically plausible and smooth solutions.
For overdetermined systems (n>m), a preconditioned least-squares formulation was
employed, integrating the solution basis to enhance stability. Both methods advance beyond
standard pseudoinverse techniques, improving robustness and reconstruction fidelity.

The framework was implemented in Python using NumPy, validated on noise-free test cases
including ramp and hat functions. Results demonstrated that the advanced optimization
techniques yielded more stable and accurate reconstructions, with reduced oscillations
compared to standard methods. Minor boundary artifacts were observed, attributable to
discretization and basis limitations.
