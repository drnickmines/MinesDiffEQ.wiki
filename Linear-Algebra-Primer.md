The final portion of this course involves systems of DEs. To deal with these, we will need just a bit of linear algebra. We wholly recommend MATH332, Linear Algebra, as a course. It's a rich and useful topic. Here in MATH225, we only have time to learn a little. 

Linear algebra is a field of mathematics involving <ins>matrices</ins>, which are boxes of numbers. Here's an example of a matrix:

$$
\large A = \begin{bmatrix}
3 & -1 & 4\\
-5 & 0 & 2\\
\end{bmatrix}
$$

We typically use capital letters to denote matrices. The matrix $\large A$ in the example above is a $\large 2\times 3$ matrix, which means it has 2 rows and 3 columns. To pick out an individual element of a matrix (one number in the box), we use a subscript notation. In the example above, we could write $\large A_{1,2}=-1$ because the element in the first row and second column is a $\large -1$.

# Basic Definitions and Calculations

This is a list of some basic matrix operations with examples:

* Addition/subtraction works by corresponding components: 

$$\large \begin{bmatrix}
2 & 3 \\
4 & -1 \\
\end{bmatrix} + 
\begin{bmatrix}
1 & 0 \\
-2 & 6 \\
\end{bmatrix} = 
\begin{bmatrix} 
3 & 3\\
2 & 5 \\
\end{bmatrix}$$

* Scalar multiplication also works by component:

$$\large 3\begin{bmatrix}
6 & -4 \\
2 & 0 \\
3 & 1 \\
\end{bmatrix} = 
\begin{bmatrix} 
18 & -12\\
6 & 0 \\
9 & 3\\
\end{bmatrix}$$

* The <ins>transpose</ins> of a matrix, denoted $\large A^T$, is the matrix we get if we turn the rows of $\large A$ into columnns (or, equivalently, the columns into rows):

$$\large \begin{bmatrix}
6 & -4 \\
2 & 0 \\
3 & 1 \\
\end{bmatrix}^T = 
\begin{bmatrix} 
6 & 2 & 3\\
-4 & 0 & 1 \\
\end{bmatrix}$$

* A <ins>square matrix</ins> is a matrix that has the same number of rows and columns (a $\large 2\times 2$, a $\large 3\times 3$, etc.)

* The identity matrix $\large I$  is a *square* matrix with this form:

$$\large I = \begin{bmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1 \\
\end{bmatrix}
$$

* A zero matrix can be any size and consists only of 0's.

* Vectors can be considered 1-dimensional matrices. So, 

$$\large x = \begin{bmatrix}
3 \\
-2 \\
1\\
\end{bmatrix} \text{, a column vector is a  } 3\times 1 \text{  matrix  }
$$

$$\large x = \begin{bmatrix}
4 & 1 & -1 & 5\\
\end{bmatrix} \text{, a row vector is a  } 1\times 4 \text{  matrix  }
$$

# Determinants

# Matrix Multiplication

VIDEO

# Linear Systems of Equations

# Eigenvalues and Eigenvectors


