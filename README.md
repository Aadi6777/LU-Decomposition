# LU Decomposition 

## AIM:
To write a program to find the LU Decomposition of a matrix.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Moodle-Code Runner

## Algorithm
1. **Configure** the system environment variable (`OPENBLAS_NUM_THREADS = "1"`) to limit thread execution.
2. **Import** the `numpy` library along with the `lu`, `lu_factor`, and `lu_solve` functions from `scipy.linalg`.
3. **Read** the coefficient matrix `A` from the user and store it as a NumPy array.
4. **Decompose** matrix `A` into permutation matrix `P`, lower triangular matrix `L`, and upper triangular matrix `U` using `lu(A)`.
5. **Display** the `L` and `U` matrices.
6. **Read** the constant vector `b` from the user as a NumPy array.
7. **Factorize** matrix `A` to obtain the combined LU matrix and pivot indices (`piv`) using `lu_factor(A)`.
8. **Solve** the system of equations `AX = b` for the unknown vector `X` using `lu_solve((lu, piv), b)`.
9. **Display** the final solution matrix `X`.
10. **End** the program.

## Program:
(i) To find the L and U matrix
```
'''Program to find L and U matrix using LU decomposition.
Developed by: Aadipranav S
RegisterNumber: 212224230001
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu
A = np.array(eval(input()))
P,L,U=lu(A)
print(L)
print(U)
```
(ii) To find the LU Decomposition of a matrix
```
'''Program to solve a matrix using LU decomposition.
Developed by: Aadipranav S
RegisterNumber: 212224230001
'''
import os
os.environ["OPENBLAS_NUM_THREADS"]="1"
import numpy as np
from scipy.linalg import lu_factor, lu_solve
A = np.array(eval(input()))
b = np.array(eval(input()))
lu, piv = lu_factor(A)
X = lu_solve((lu , piv),b)
print(X)

```

## Output:
<img width="1470" height="956" alt="Screenshot 2026-12-07 at 9 15 31 AM" src="https://github.com/user-attachments/assets/7d0a13ef-38b2-4529-ad90-b9680ca1289d" />
<img width="917" height="388" alt="image" src="https://github.com/user-attachments/assets/75741ec6-5eff-4d55-af7d-6cb30646b242" />
<img width="792" height="294" alt="image" src="https://github.com/user-attachments/assets/5481f753-9d32-4f87-bbe4-5e645996865f" />



## Result:
Thus the program to find the LU Decomposition of a matrix is written and verified using python programming.
