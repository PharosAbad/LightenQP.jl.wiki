Welcome to the LightenQP.jl wiki!


Following closely the the implementation of the C/C++ solver [OOQP](https://github.com/emgertz/OOQP), **LightenQP.jl** solves the following convex quadratic programming (QP) problems:

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{z}^{\prime}\mathbf{Vz}+\mathbf{z}^{\prime}%
\mathbf{q}\\
s.t. & \mathbf{Az}=\mathbf{b}\in\mathbb{R}^{M}\\
& \mathbf{Cz}\leq\mathbf{g}\in\mathbb{R}^{L}
\end{array}
$$

with positive semi-definite symmetric matrix $\mathbf{V}\in\mathbb{R}^{N\times N}$.
