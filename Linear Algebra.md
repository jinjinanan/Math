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

### minor and cofactor releationship 

$$A_{ij} = (-1)^{i+j} \cdot M_{ij}$$ 

### 按行展开就行列式的规则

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
