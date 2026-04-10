## N 阶行列式的定义

### 特殊的行列式 无论上三角 还是下三角行列式

上三角行列式 (Upper Triangular Determinant)：主对角线（从左上到右下）下方的元素全部为 $0$。
$$D = \begin{vmatrix} a_{11} & a_{12} & \dots & a_{1n} \\ 0 & a_{22} & \dots & a_{23} \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & a_{nn} \end{vmatrix}$$
下三角行列式 (Lower Triangular Determinant)：主对角线上方的元素全部为 $0$。
$$D = \begin{vmatrix} a_{11} & 0 & \dots & 0 \\ a_{21} & a_{22} & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \dots & a_{nn} \end{vmatrix}$$

$$D = a_{11} \cdot a_{22} \cdot a_{33} \cdot \dots \cdot a_{nn} = \prod_{i=1}^{n} a_{ii}$$

## 行列式的性质

1. 转置与对称性
2. 互换行列式的两行（或两列），行列式变号
3. 相同或成比例： 如果行列式有两行（或两列）完全相同，或者对应成比例，那么行列式的值为 0
4. 行列式的某一行（或列）产生的公因子可以提到行列式符号外面
5. 若行列式的某一行（或列）的元素都是两数之和，则可以拆分为两个行列式之和。
6. 把行列式的某一行（或列）的 $k$ 倍加到另一行（或列）上，行列式的值不变。

## 分块行列式

$$D = \begin{vmatrix}
a_{11} & \cdots & a_{1k} & & \\
\vdots & & \vdots & & 0 \\
a_{k1} & \cdots & a_{kk} & & \\
c_{11} & \cdots & c_{1k} & b_{11} & \cdots & b_{1n} \\
\vdots & & \vdots & \vdots & & \vdots \\
c_{n1} & \cdots & c_{nk} & b_{n1} & \cdots & b_{nn}
\end{vmatrix}$$

$$D_1 = \det(a_{ij}) = \begin{vmatrix}
a_{11} & \cdots & a_{1k} \\
\vdots & & \vdots \\
a_{k1} & \cdots & a_{kk}
\end{vmatrix}$$

$$D_2 = \det(b_{ij}) = \begin{vmatrix}
b_{11} & \cdots & b_{1n} \\
\vdots & & \vdots \\
b_{n1} & \cdots & b_{nn}
\end{vmatrix}$$

$$ \quad D = D_1 D_2$$
即
$$|AB| = |A||B|$$

## minor 

### 行列式的展开公式

$$D = a_{i1}A_{i1} + a_{i2}A_{i2} + \dots + a_{in}A_{in} = \sum_{j=1}^{n} a_{ij}A_{ij}$$

#### 以一个 3 阶行列式按第一行展开为例：

第一步：确定元素和符号

$$D = \begin{vmatrix} \color{red}{a_{11}} & \color{blue}{a_{12}} & \color{green}{a_{13}} \\ a_{21} & a_{22} & a_{23} \\ a_{31} & a_{32} & a_{33} \end{vmatrix}$$
展开式为：$\color{red}{+a_{11}} \cdot M_{11} \color{blue}{-a_{12}} \cdot M_{12} \color{green}{+a_{13}} \cdot M_{13}$
(注意这里的正负号交替，这就是代数余子式里的 $(-1)^{i+j}$ 在起作用)

第二步：
写出余子式（划行划列）
$$D = a_{11} \begin{vmatrix} a_{22} & a_{23} \\ a_{32} & a_{33} \end{vmatrix} - a_{12} \begin{vmatrix} a_{21} & a_{23} \\ a_{31} & a_{33} \end{vmatrix} + a_{13} \begin{vmatrix} a_{21} & a_{22} \\ a_{31} & a_{32} \end{vmatrix}$$

第三步：
交叉相乘计算 2 阶行列式最后利用 $ad-bc$ 算出结果。

### 范德蒙德行列式的

$$D_3 = \begin{vmatrix} 1 & 1 & 1 \\ x_1 & x_2 & x_3 \\ x_1^2 & x_2^2 & x_3^2 \end{vmatrix}$$

$$D_3 = (x_3 - x_1)(x_2 - x_1)(x_3 - x_2)$$


### minor and cofactor 

从余子式（Minor）开始在 $n$ 阶行列式中，划掉元素 $a_{ij}$ 所在的第 $i$ 行和第 $j$ 列，剩下的元素按原相对位置组成的 $n-1$ 阶行列式，称为元素 $a_{ij}$ 的余子式，记作 $M_{ij}$。

代数余子式（记作 $A_{ij}$ 或 $C_{ij}$）就是在余子式前面加上一个由下标决定的符号：
$$A_{ij} = (-1)^{i+j} M_{ij}$$

余子式和代数余子式的关系
$$A_{ij} = (-1)^{i+j} \cdot M_{ij}$$ 

### minor and cofactor releationship 

1. 找零元素的行或列
2. 零元素一样多 找边 (第一行(列)或最后一行(列))
3. 边上0元素一样多 找非0元素在角上的行（列）

# 矩阵及其运算

## 常见的矩阵

1. 行数与列数相等的矩阵， 行数和列数都等于n

$$A_n$$

2. 行矩阵 或 行向量

$$A = \begin{bmatrix} a_{11} & a_{12} & \dots & a_{1n} \end{bmatrix}$$

3. 列向量

$$A = \begin{bmatrix} a_{11} \\ a_{21} \\ \vdots \\ a_{m1} \end{bmatrix}$$

4. 同型矩阵 两个矩阵的行数和列数相等

5. 元素全为0的矩阵 不同型的0型矩阵 是不想等的

6. n阶单位阵

$$E_2 = \begin{vmatrix} 1 & 0 \\ 0 & 1 \end{vmatrix}, \quad E_3 = \begin{vmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{vmatrix}$$

# Matrix operations

### commutative law

$$ A + B = B + A $$ 

### associative law

$$ ( A + B ) + A = A + ( B  + A ) $$

scalar multiplication of matrices

$$k \cdot A = \begin{bmatrix} k \cdot a & k \cdot b \\ k \cdot c & k \cdot d \end{bmatrix}$$

### matrix multiplication

Matrix multiplication does not satisfy the commutative law.
矩阵乘法可以使用的运算律
结合律  

$(AB)C = A(BC)$

$$(\lambda A)B = A(\lambda B) = \lambda (AB)$$

分配律 

$A(B + C) = AB + AC$

$(B + C)A = BA + CA$

单位矩阵E 相当于数乘积中的 1 与任何矩阵相乘还是矩阵本身

$$E_3 = \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

$$ E_m A_{m \times n} = A_{m \times n} \\
A_{m \times n} \cdot E_n = A_{m \times n} $$

数量阵

$$\Lambda = \begin{pmatrix} \lambda & & \\ & \lambda & \\ & & \ddots & \\ & & & \lambda \end{pmatrix}$$

$$\Lambda_n \cdot A_n = (\lambda E) \cdot A_n $$
$$= \lambda (E A_n)$$
$$= \lambda A$$

数量阵与任何同阶的方阵可以交换

### 矩阵的幂运算

$A^k A^m = A^{k+m}$

$(A^k)^m = A^{km}$

通常情况下

$$ (AB)^k \neq A^k B^k $$

只有当矩阵 $A$ 和 $B$ 满足可交换性（即 $AB = BA$）时，这个等式才成立。

若对于 $n$ 阶方阵 $A$，存在正整数 $k$，使得：

### 幂零矩阵

$$A^k = 0$$

则称 $A$ 为幂零矩阵。

$$
\begin{pmatrix} 
0 & * & * & \cdots & * \\ 
\vdots & 0 & \ddots & \ddots & \vdots \\ 
\vdots & & \ddots & \ddots & * \\ 
\vdots & & & 0 & * \\ 
0 & \cdots & \cdots & \cdots & 0 
\end{pmatrix}^{n-1}_n = 
\begin{pmatrix} 
0 & \cdots & \cdots & 0 & * \\ 
0 & \cdots & \cdots & 0 & 0 \\ 
\vdots & & & \vdots & \vdots \\ 
0 & \cdots & \cdots & 0 & 0 
\end{pmatrix}
$$

$$
\begin{pmatrix} 
0 & * & * & \cdots & * \\ 
\vdots & 0 & \ddots & \ddots & \vdots \\ 
\vdots & & \ddots & \ddots & * \\ 
\vdots & & & 0 & * \\ 
0 & \cdots & \cdots & \cdots & 0 
\end{pmatrix}^n_n = 
\begin{pmatrix} 
0 & \cdots & \cdots & 0 \\ 
\vdots & & & \vdots \\ 
\vdots & & & \vdots \\ 
0 & \cdots & \cdots & 0 
\end{pmatrix}
$$

### 求矩阵的n次方

1. 归纳
2. 列矩阵与行矩阵
3. $$ A = B + kE,  B_n \neq 0 $$
4. 相似对角化

### 矩阵的转制

1. $$ \quad (A^T)^T = A $$
2. $$ \quad (A + B)^T = A^T + B^T $$
3. $$ \quad (kA)^T = k \cdot A^T $$
4. $$ \quad (AB)^T = B^T \cdot A^T $$

特殊

$$ \quad E^t = E $$

对称矩阵

 $$ A^t = A $$
 
 例如

 $$ \begin{pmatrix} 1 & 3 \\ 3 & 1 \end{pmatrix} $$

 反对称矩阵

  $$ A^t = -A $$

  如

$$ \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix} $$

### 方阵的行列式

由N 阶方阵 A的元素构成的行列式（各元素位置不变）称为方阵A的行列式 叫做 |A| 或 detA

矩阵A 是一个数表
|A| 是一个数

$A_{mn}$ 矩阵行列数任意， 只有方阵才有行列式

行列式的性质

1. $|A^t| = |A|$

2. $|kA| = k^n|A|$

3. $|AB| = |A||B|$

### 伴随矩阵 $A^*$

定义： 行列式 |A| 各个元素的代数余子式 $A_ij$ 构成的矩阵

 $$ A^*A = AA^* = |A|E $$

 ## 逆矩阵

对于几阶矩阵A，如果存在n阶矩阵B，使得 AB = BA= E. 称A可逆，且称B为A的你矩阵，记作$A^{-1}=B$. 

B等于 

$$A^{-1} = \frac{A^*}{|A|} $$

注意
  $$ \text{A 可逆} \iff |A| \neq 0  $$

  $$ |A| \neq 0 \text{A 为非奇异矩阵} $$

  若 A 为 n 阶方阵 若 AB = E （或 BA = E）则 A 可逆 且 
  $$ A^{-1} = B $$ 

### 可逆矩阵的性质

1. 若 A 为可逆矩阵， 则其逆矩阵唯一

2. 若 A 可逆 则 
  $$ |A^{-1}| = \frac{1}{A}  $$

3. 若 A 为可逆矩阵 则 
$$(A^{-1})^{-1} = A$$

4. 如果A可逆， 则A的转置也可逆 且
$$ (A^{T})^{-1} = (A^{-1})^{T} $$

5. $$ \text{若 A 可逆 对} k \neq 0 \text{kA 也可逆 且} (kA)^{-1} = \frac{1}{k}A^{-1}  $$


6. 若A， B 为 n 阶可逆矩阵 则 AB 可逆 且 
$$ (AB)^{-1} = B^{-1}A^{-1}$$

