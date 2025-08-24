# 抽象代数——环

## 环

### 环的定义

1. 环的定义：

   设 $ R $ 是非空集合，如果在 $ R $ 上定义了两个二元运算“+”（称为加法）和“·”（称为乘法），且满足：

   1. $ R $ 关于加法 $ + $ 构成交换群（即加群）；

   2. $ R $ 关于乘法 $ \cdot $ 构成半群，即乘法满足结合律：$ \forall a, b, c \in R, a \cdot (b \cdot c) = (a \cdot b) \cdot c $；

   3. 乘法对加法有左右分配律：$ \forall a, b, c \in R $
      $$
      a \cdot (b + c) = a \cdot b + a \cdot c \\
      (b + c) \cdot a = b \cdot a + c \cdot a
      $$

   则称代数 $ (R, +, \cdot) $ 是环。

2. 对环 $(R, +, \cdot)$，$(R, +)$ 是交换群，称为环 $R$ 的加法群，其单位元通常用 $0$ 表示，称为环 $R$ 的**零元**，元素 $a$ 的加法逆元记为 $-a$，称为 $a$ 的**负元**。

3. 对于环 $(R, +, \cdot)$：

   1. 环 $R$ 的加法群单位元 $0$ 是其乘法的零元，即有：$\forall a \in R$，$a \cdot 0 = 0$，$0 \cdot a = 0$

   2. 环 $R$ 元素的负元有以下性质：$\forall a, b \in R$ ：
      $$
      -(-a) = a \\
      a \cdot (-b) = (-a) \cdot b = -(a \cdot b) \\
      (-a) \cdot (-b) = a \cdot b
      $$

   > 证明：
   >
   > 1) 因为：$\forall a \in \mathbb{R}$，$a \cdot 0 + a \cdot 0 = a \cdot (0 + 0) = a \cdot 0 = a \cdot 0 + 0$，由加法满足消去律得 $a \cdot 0 = 0$。
   >
   > 2) 显然由加法群逆元的性质有 $-(-a) = a$，而 $a \cdot (-b) + a \cdot b = a \cdot (-b + b) = 0$，因此 $a \cdot (-b)$ 是 $a \cdot b$ 的加法逆元，即 $a \cdot (-b) = -(a \cdot b)$，同理可得 $(-a) \cdot b$ 也是 $ab$ 的加法逆元，即 $(-a) \cdot b = -(a \cdot b)$，由群逆元的唯一性得这三者相等。

4. 交换环：若环 $R$ 的乘法也满足交换律，则称为交换环

5. 单位元：若环 $R$ 的乘法有单位元，则称为有单位元环，环乘法的单位元通常记为 $e$ 或 1，并称为环 $R$ 的单位元

6. 单位\可逆元：若对 $a \in R$，存在 $b \in R$，使得 $ab = ba = e$，则称 $a$ 是可逆元，或称为环 $R$ 的**单位**，并称 $b$ 是 $a$ 的逆元。当然这时 $b$ 也是可逆元，且 $a$ 是 $b$ 的逆元

   单位群：所有可逆元关于环乘法构成群，称为 $R$ 的单位群，记为 $U(R)$

7. 零因子：

   - 对环 $R$ 的两个非零元素 $a, b$，若 $a \cdot b = 0$，则称 $a$ 是**左零因子**，$b$ 是**右零因子**。左零因子和右零因子统称为**零因子**。
   - 若环 $R$ 的所有非零元素都不是左零因子或右零因子，则称 $R$ 为**无零因子环**。

8. 零环：当集合 $R$ 只有一个元素 $0$，定义 $R$ 的加法运算和乘法运算：$0 + 0 = 0$, $0 \cdot 0 = 0$，$(\{0\}, +, \cdot)$ 构成环，这个环称为**零环**。在这个环中，零元也是单位元，而且零元也是可逆元。
   
   > 零环过于简单，通常在对环进行讨论时都将零环排除在外。因此在提到环时，总是默认环至少有两个元素，这时零元不可能是单位元，也不可能是可逆元。

9. 整环：有单位元、无零因子的交换环称为**整环**

   除环：至少有两个元素、有单位元、每个非零元都可逆的环称为**除环**

   域：交换除环称为**域**，非交换除环也称为**体**

### 环的例子

1. 整数环：整数集 $\mathbb{Z}$ 关于普通加法 $+$ 和普通乘法 $\cdot$ 构成环，称为**整数环**

   零元：0

   单位元：1

   整环

2. 固定整数 $d$，集合 $d\mathbb{Z} = \{kd \mid k \in \mathbb{Z}\}$ 关于普通加法 $+$ 和普通乘法 $\cdot$ 也构成交换环

     - 当 $d \neq 1$ 时，环 $d\mathbb{Z}$ 没有单位元。
     - 环 $d\mathbb{Z}$ 也是无零因子环
     - 具体来说，所有偶数构成的集合 $2\mathbb{Z}$ 关于普通加法和普通乘法构成无单位元、无零因子的交换环。

3. 模 $m$ 剩余类环：固定整数 $m \geq 2$，模 $m$ 剩余类 $\mathbb{Z}_m = \{0, 1, \cdots, m-1\}$ 关于模 $m$ 加 $\oplus_m$ 和模 $m$ 乘 $\otimes_m$ 构成环，称为模 $m$ 剩余类环

   - 模 $m$ 剩余类环 $\mathbb{Z}$ 是有单位元交换环
   - 零元： $0$
   - 单位元： $1$
   - 单位群：对于 $a \in \mathbb{Z}_m$，如果 $a$ 与 $m$ 互质，则 $a$ 关于模 $m$ 乘有逆元，因此单位群是 $U(m)$ 群
   - 当 $m$ 是质数 $p$ 时，$\mathbb{Z}_p = \{0\} \cup U(p)$，关于 $\oplus_p$ 和 $\otimes_p$ 构成有单位元、每个非零元都可逆的交换环，也即这时 $\mathbb{Z}_p$ 是域
   - 当 $m$ 不是质数时，若 $m = kd (2 \leq k \leq m, 2 \leq k \leq m)$，则 $k$ 和 $d$ 都是模 $m$ 剩余类环的零因子，这时就不是无零因子环，当然也不是整环

4. 有理数集 $\mathbb{Q}$ 关于普通加法 $+$ 和普通乘法 $\cdot$ 构成环

   - 单位元： $1$
   - 交换环
   - 而且每个非零有理数 $r$ 都有逆 $1/r$
   - 单位群：所有非零有理数集 $\mathbb{Q}^*$ 关于普通乘法构成的群 $(\mathbb{Q}^*, \cdot)$
   - 因此通常直接称有理数集 $\mathbb{Q}$ 为有理数域

5. 实数集 $\mathbb{R}$ 和复数集 $\mathbb{C}$ 关于普通加法 $+$ 和普通乘法 $\cdot$ 也都构成域，分别称为实数域 $\mathbb{R}$ 和复数域 $\mathbb{C}$

   - 单位群分别是所有非零实数集 $\mathbb{R}^*$ 和非零复数集 $\mathbb{C}^*$ 关于普通乘法构成的群

   - 复数域 $\mathbb{C}$ 的零元是实数 $0$，单位元是实数 $1$，而复数的乘法和逆如下
     $$
     (a + bi)(c + di) = (ac - bd) + (ad + bc)i \\
     (a + bi)^{-1} = \frac{a - bi}{a^2 + b^2}
     $$
   
6. 高斯整环：记集合 $\mathbb{Z}[i] = \{a + bi \mid a, b \in \mathbb{Z}\}$，这里 $i$ 是虚数单位，即 $i^2 = -1$，则 $\mathbb{Z}[i]$ 关于普通复数加法和普通复数乘法构成环：$\forall a, b, c, d \in \mathbb{Z}$，
     $$
     (a + bi) + (c + di) = (a + c) + (b + d)i \qquad \quad (a + bi)(c + di) = (ac - bd) + (ad + bc)i
     $$
     交换环：显然 $\mathbb{Z}[i]$ 是交换环

     零元： $0$

     单位元： $1$

     零因子：由于复数域没有零因子，因此 $\mathbb{Z}[i]$ 也是无零因子环，所以 $\mathbb{Z}[i]$ 是整环。

     逆元：$1, -1, i$ 和 $-i$。

     > 对于 $a + bi$，若存在 $x + yi$ 使得 $(a + bi)(x + yi) = (ax - by) + (ay + bx)i = 1$，则有 $ax - by = 1$ 且 $ay + bx = 0$，从而：
     >
     > $$
     > (a^2 + b^2)(x^2 + y^2) = (a + bi)(a - bi)(x + yi)(x - yi) = (a + bi)(x + yi)(a - bi)(x - yi) \\
     > = ((ax - by) + (ay + bx)i)((ax - by) - (ay + bx)i) = 1 \cdot 1 = 1
     > $$
     > 由于 $a, b, x, y$ 是整数，所以必有 $a^2 + b^2 = 1$，所以必有 $a = \pm 1, b = 0$ 或 $a = 0, b = \pm 1$。因此 $\mathbb{Z}[i]$ 的可逆元只能是 $1, -1, i$ 和 $-i$。

7. 全矩阵环：将有理数域、实数域或复数域统称为数域。数域 $F$ 上全体 $n(n > 1)$ 阶方阵 $M_n(F)$ 的集合关于矩阵的加法与乘法构成环，称为数域 $F$ 上的 $n$ 阶全矩阵环。

     零元：全 $0$ 矩阵

     非交换环：这个环是非交换环

     单位元： $E_n$（单位矩阵）

     单位群：$n$ 阶可逆矩阵是其中的可逆元，因此这个环的单位群是所有 $n$ 可逆矩阵构成的群 $GL_n(F)$。

     零因子：这个环显然有零因子，例如：设 $a, b, c, d$ 是实数，
     $$
     \begin{pmatrix}
     a & 0 \\
     b & 0
     \end{pmatrix}
     \begin{pmatrix}
     0 & 0 \\
     c & d
     \end{pmatrix}
     =
     \begin{pmatrix}
     0 & 0 \\
     0 & 0
     \end{pmatrix}
     $$
     因此，形如 $\begin{pmatrix} a & 0 \\ b & 0 \end{pmatrix}$ 的矩阵都是实数域上 2 阶全矩阵环的左零因子，而形如 $\begin{pmatrix} 0 & 0 \\ c & d \end{pmatrix}$ 的矩阵则都是右零因子。但前者不是右零因子，后者不是左零因子。

8. 多项式环：设 $R$ 是有单位元的交换环，$x$ 是 $R$ 上的一个未定元 （也可理解为形式变量）。系数在 $R$ 上的一元多项式
     $$
     f(x) = \sum_{i=0}^{n} a_i x^i = a_0 + a_1 x + a_2 x^2 + \cdots + a_n x^n
     $$
     构成的集合记为 $R[x]$。$R[x]$ 关于多项式加法与乘法构成环，称为 $R$ 上的（一元）多项式环

     > 注意：对于多项式 $f(x) = a_0 + a_1 x + \cdots + a_n x^n$ 和 $g(x) = b_0 + b_1 x + \cdots + b_m x^m$，总可假定 $m = n$，因为当 $m < n$ 时，总可令 $b_{m+1} = \cdots = b_n = 0$，从而将 $g(x)$ 写成 $b_0 + b_1 x + \cdots + b_n x^n$。简单地，将多项式 $f(x)$ 写成 $\sum_{i \geq 0} a_i x^i$，并总假定其中只有有限个 $a_i (i = 0, 1, \cdots, n, \cdots)$$ 不为 0。
     >
     > 两个多项式 $f(x) = \sum_{i \geq 0} a_i x^i$ 和 $g(x) = \sum_{i \geq 0} b_i x^i$ 相等当且仅当 $a_i = b_i (i = 0, 1, \cdots)$。而多项式加法与乘法为：
     > $$
     > f(x) + g(x) = (a_0 + b_0) + (a_1 + b_1)x + \cdots = \sum_{i=0} (a_i + b_i) x^i \\
     > f(x) \cdot g(x) = a_0 b_0 + (a_0 b_1 + a_1 b_0)x + (a_0 b_2 + a_1 b_1 + a_2 b_0)x^2 + \cdots = \sum_{i \geq 0} (\sum_{k=0}^i a_k b_{k-i}) x^i
     > $$
     > 对于多项式 $f(x) = \sum_{i \geq 0} a_i x^i$，将使得 $a_i \neq 0$ 的最大整数 $i$ 称为 $f(x)$ 的次数，记为 $\deg(f(x))$。注意，零多项式的次数没有定义（也有教材认为零多项式的次数为 $-\infty$），单位元是 0 次多项式，所有 0 次多项式，以及零多项式统称为常数，实际上，常数也就是环 $R$ 本身的元素。

     零元：多项式环 $R[x]$ 的零元就是 $R$ 的零元，也是系数为全 0 的多项式，这个也称为零多项式。0 指的是 $R$ 的零元

     单位元：是 $R$ 的单位元 1，或更准确地说是多项式 $1 + 0x^1 + 0x^2 + \cdots$

9. 多项式环 $\mathbb{Z}_3[x]$：

     零元：零多项式 0

     单位元：1

     常数还包括 2，多项式的系数来自 $\mathbb{Z}_3$

     不同的一次多项式只有如下 $2 \times 3 = 6$ 个：
     $$
     x \quad x + 1 \quad x + 2 \quad 2x \quad 2x + 1 \quad 2x + 2
     $$
     而不同的二次多项式总共有 $2 \times 3 \times 3 = 18$ 个，例如下面是其中的一些二次多项式：

     $$
     x^2 + 1 \quad x^2 + 2 \quad x^2 + x + 1 \quad x^2 + x + 2 \quad x^2 + 2x + 1 \quad x^2 + 2x + 2
     $$
     下面是其中的一些多项式的运算：
     $$
     (2x + 2) + (x^2 + x + 1) = x^2 \\
     (2x + 2)(x^2 + x + 1) = 2x^3 + 2x^2 + 2x + 2x^2 + 2x + 2 = 2x^3 + x^2 + x + 2
     $$
     零因子：多项式环 $\mathbb{Z}_3[x]$ 是无零因子环，因为 $\mathbb{Z}_3$ 是无零因子环，所以任意两个非 0 常数相乘不等于 0

     整环、可逆元：任意两个非 0 次多项式相乘，最高次系数也总是不为 0，因此多项式环 $\mathbb{Z}_3[x]$ 也是整环。因为任意两个多项式，只有有一个的次数大于等于 1，则相乘的结果必然是次数大于等于 1 的多项式，不可能等于单位元，因此在多项式环 $\mathbb{Z}_3[x]$ 中只有单位元 1 和常数 2 是可逆元。

10. 哈密顿四元数体：

     记：
     $$
     H = \{a + bi + cj + dk \mid a, b, c, d \in \mathbb{R}\}
     $$
     其中 $i, j, k$ 是四元数体的三个基（也可理解为三个形式符号），且满足：
     $$
     i^2 = j^2 = k^2 = -1 \quad ij = -ji = k \quad jk = -kj = i \quad ki = -ik = j
     $$
     也可将 $H$ 的元素 $A = a + bi + cj + dk$ 理解为二阶复数矩阵：
     $$
     A = \begin{pmatrix} a + bi & c + di \\ -c + di & a - bi \end{pmatrix} = \begin{pmatrix} \alpha & \beta \\ -\overline{\beta} & \overline{\alpha} \end{pmatrix}
     $$
     这里 $i$ 是虚数单位，$\alpha = a + bi, \beta = c + di, \overline{\alpha}$ 和 $\overline{\beta}$ 分别是 $\alpha$ 和 $\beta$ 的共轭复数，即分别等于 $a - bi$ 和 $c - di$。这样四元数体 $H$ 的加法和乘法可按照复数矩阵加法和乘法进行。

     零元：0

     单位元：1

     乘法不满足交换律，但每个非零元素都可逆，因此是体，但不是域。


### 环的性质

1. 倍数法则：设 $R$ 是环，$a, b \in R$，$m, n$ 是整数

   * $ma + na = (m + n)a$
   * $m(a + b) = ma + mb$
   * $m(na) = (mn)a = n(ma)$
   * $m(ab) = a(mb) = (ma)b$

   > 加法群的倍数法则就是乘法群的幂法则。(1) 和 (3) 都对任意群成立，在乘群中分别是 $a^m a^n = a^{m+n}$ 和 $(a^n)^m = a^{mn} = (a^m)^n$。(2) 只在交换群中成立，在一般的乘群中 $(ab)^m$ 不等于 $a^m b^m$。(4) 的证明需要用到环中乘法对加法的分配律，即：
   > $$
   > m(ab) = ab + \cdots + ab \quad a(mb) = a(b + \cdots + b) \quad (ma)b = (a + \cdots + a)b
   > $$
   > (4) 的证明并不需要加法的交换性。

2. 指数法则：设 $R$ 是环，$a, b \in R$，$m, n$ 是正整数。

   1. $(a^m)^n = a^{mn}$;
2. $a^m \cdot a^n = a^{m+n}$。
   
   > 实际上，这两个公式对任意满足结合律的二元运算上定义的幂运算都成立。当该二元运算没有单位元时，$a^0$ 没有定义，当 $a$ 没有逆元时 $a^{-n} (n > 0)$ 也没有定义。

3. 广义分配律：$R$ 是环，则：

   1. 设 $a \in R$，则对 $b_i \in R (i = 1, \cdots, n)$，有：
      $$
      a \left( \sum_{i=1}^{n} b_i \right) = \sum_{i=1}^{n} ab_i \quad \left( \sum_{i=1}^{n} b_i \right) a = \sum_{i=1}^{n} b_i a
      $$

   2. 设 $a_i, b_j \in R (i = 1, \cdots, n, j = 1, \cdots, m)$，则：
      $$
      \left( \sum_{i=1}^{n} a_i \right) \left( \sum_{j=1}^{m} b_j \right) = \sum_{i=1}^{n} \sum_{j=1}^{m} a_i b_j
      $$

4. 环 $R$ 是无零因子环当且仅当它的乘法运算满足左消去律或右消去律

   - 即对任意非零元素 $a$ 和任意元素 $b, c$，$ab = ac$ 蕴涵 $b = c$，或者 $ba = ca$ 蕴涵 $b = c$
   
   > 证明：
   >
   > 1) 设 $R$ 是无零因子环。对任意非零元素 $a$ 和任意元素 $b, c$，若 $ab = ac$，则 $ab - ac = 0$，即 $a(b - c) = 0$，但 $a \neq 0$，且 $R$ 没有零因子，因此 $b - c = 0$，从而 $b = c$。同理有 $ba = ca$ 蕴涵 $b = c$。
   > 2) 如果环 $R$ 满足对任意非零元素 $a$ 和任意元素 $b, c$ 有，$ab = ac$ 蕴涵 $b = c$，则对任意元素 $a, b$，若 $ab = 0$ 且 $a \neq 0$，则有 $ab = a0 = 0$，从而由消去律有 $b = 0$，因此 $R$ 无零因子。类似地，若环 $R$ 满足对任意非零元素 $a$ 和任意元素 $b, c$ 有，$ba = ca$ 蕴涵 $b = c$，则对任意元素 $a, b$，若 $ab = 0$ 且 $b \neq 0$，则 $ab = 0 = 0b$，从而由消去律有 $a = 0$，因此 $R$ 无零因子。

## 子环

### 子环的定义

1. 设 $R$ 是环，$S$ 是 $R$ 的非空子集。

   - 若 $S$ 关于 $R$ 的加法与乘法运算也构成环，则称 $S$ 为 $R$ 的一个**子环**，相应地，称 $R$ 是 $S$ 的**扩环**，记为 $S \subseteq R$。
   - 若 $R$ 是域，$S$ 关于 $R$ 的加法与乘法运算也构成域，则称 $S$ 为 $R$ 的一个**子域**，相应地，称 $R$ 是 $S$ 的**扩域**。
2. 设 $(R, +, \cdot)$ 是环，则环 $R$ 本身，以及 $R$ 的单独一个零元构成的集合 $\{0\}$ 都关于 $R$ 的运算构成 $R$ 的子环，这两个子环称为 $R$ 的平凡子环。

### 子环判定定理

1. 子环判定定理：设 $(R, +, \cdot)$ 是环，$S$ 是 $R$ 的非空子集。$S \le R$ 的充分必要条件是：$S$ 关于 $R$ 的减法与乘法封闭，即 $\forall a, b \in S$，$a - b \in S$ 且 $ab \in S$。

   子域判定定理：设 $(R, +, \cdot)$ 是域，$S$ 是 $R$ 的非空子集。$S$ 是 $R$ 的子域的充分必要条件是：$\forall a, b \in S$，$a - b \in S$ 且 $ab^{-1} \in S (b \neq 0)$。

### 子环基本性质

1. 环 $R$ 的任意多个子环的交仍是 $R$ 的子环。
2. 设 $R$ 是环，$S$ 是 $R$ 的子环：
   - 若 $R$ 是交换环，则 $S$ 也是交换环；
   - 若 $R$ 是无零因子环，则 $S$ 也是无零因子环

### 环与子环的异同

1. 若 $ S $ 是交换环，$ R $ 不一定也是交换环。

   > 例如：
   >
   > 对于实数域 $ \mathbb{R} $ 上的 2 阶全矩阵环 $ M_2(\mathbb{R}) $ 不是交换环，但令：
   > $$
   > S = \left\{ \begin{pmatrix} a & 0 \\ 0 & b \end{pmatrix} \mid a, b \in \mathbb{R} \right\}
   > $$
   > 则显然 $ S $ 是 $ M_2(\mathbb{R}) $ 的子环，且：
   >
   > $$
   > \begin{pmatrix} a & 0 \\ 0 & b \end{pmatrix} \begin{pmatrix} c & 0 \\ 0 & d \end{pmatrix} = \begin{pmatrix} ac & 0 \\ 0 & bd \end{pmatrix} = \begin{pmatrix} c & 0 \\ 0 & d \end{pmatrix} \begin{pmatrix} a & 0 \\ 0 & b \end{pmatrix}
   > $$
   > 所以 **$ S $ 是交换环**

2. 设 $ R $ 是环，$ S $ 是 $ R $ 的子环。若 $ S $ 无零因子，$ R $ 不一定也无零因子。

   >  例如：
   >
   > 模 12 剩余类环 $ \mathbb{Z}_{12} $ 有零因子 6 和 2 等，不难看到模 3 剩余类环 $ \mathbb{Z}_3 $ 是它的子环，但 $ \mathbb{Z}_3 $ 是无零因子环。

3. 设 $ R $ 是环，$ S $ 是 $ R $ 的子环

   - 若 $ R $ 有单位元，$ S $ 不一定有单位元，而 $ S $ 有单位元，$ R $ 也不一定有单位元。当 $ R $ 和 $ S $ 都有单位元时，它们的单位元也可以不相同。

     > 例如，对于实数域 $ \mathbb{R} $ 上的 2 阶全矩阵环 $ M_2(\mathbb{R}) $，令：
     >
     > $$
     > S_1 = \left\{ \begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix} \mid a, b \in \mathbb{R} \right\} \quad \quad
     > S_2 = \left\{ \begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix} \mid a \in \mathbb{R} \right\}
     > $$
     > 注意到：
     >
     > $$
     > \begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix} \begin{pmatrix} c & d \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} ac & ad \\ 0 & 0 \end{pmatrix} \quad \quad 
     > \begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} c & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} ac & 0 \\ 0 & 0 \end{pmatrix}
     > $$
     >
     > $$
     > \begin{pmatrix} a & b \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix} \quad \quad \begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} a & 0 \\ 0 & 0 \end{pmatrix}
     > $$
     >
     > **$ S_1, S_2 $ 是 $ M_2(\mathbb{R}) $ 的子环，同时 $ S_2 $ 是 $ S_1 $ 的子环。$ M_2(\mathbb{R}) $ 有单位元（单位矩阵），$ S_1 $ 没有单位元，而 $ S_2 $ 有单位元，但与 $ M_2(\mathbb{R}) $ 不同。**

## 理想

### 理想的定义

1. 设 $R$ 是环，$I$ 是 $R$ 的非空子集。若 $I$ 满足：

   1. 对任意 $r_1, r_2 \in I$，有 $r_1 - r_2 \in I$;
   2. 对任意 $r \in I, s \in R$，$rs, sr \in I$,

   则称 $I$ 为环 $R$ 的**理想**，记为 $I \triangleleft R$，若 $I$ 是 $R$ 的真子集，则称 $I$ 是 $R$ 的**真理想**。

2. **理想是子环**：显然如果 $I$ 是 $R$ 的理想，则 $I$ 必定是 $R$ 的子环

3. $R$ 的单个零元构成的集合 $\{0\}$（称为**零理想**）和 $R$ 本身都是 $R$ 的理想，这两个理想称为 $R$ 的**平凡理想**。因此 $R$ 的非平凡理想就是**非零真理想**

### 理想的例子

1. 整数环 $\mathbb{Z}$ 的所有理想是 $d\mathbb{Z} = \{dz \mid z \in \mathbb{Z}\}, d = 0, 1, \cdots$
   
   >  理想是子环，而 $\mathbb{Z}$ 的每个子环都具有形式 $d\mathbb{Z}$，而且对任意子环 $d\mathbb{Z}$，对任意 $dz \in d\mathbb{Z}$，以及 $s \in \mathbb{Z}$，显然有 $dzs, sdz \in d\mathbb{Z}$，因此每个子环 $d\mathbb{Z}$ 都是 $\mathbb{Z}$ 的理想
   
2. 模 $m$ 剩余类环 $\mathbb{Z}_m$ 的所有理想是 $d\mathbb{Z}_m, d = 0, 1, \cdots, m-1$。

   * 模 6 剩余类环 $ \mathbb{Z}_6 $ 的所有理想：

     $ \mathbb{Z}_6 = \{0, 1, 2, 3, 4, 5\} $，而：

     $$
     0\mathbb{Z}_6 = \{0\} \\
     1\mathbb{Z}_6 = \mathbb{Z}_6 = 5\mathbb{Z} \\
     2\mathbb{Z}_6 = \{0, 2, 4\} = 4\mathbb{Z}_6 \\
     3\mathbb{Z}_6 = \{0, 3\}
     $$
     因此 $ \mathbb{Z}_6 $ 的所有理想是 $ \{0\}, \mathbb{Z}, \{0, 2, 4\} $ 和 $ \{0, 3\} $，后两者是 $ \mathbb{Z}_6 $ 的真理想。

### 理想的性质

1. 设 $R$ 是环，$I, J$ 都是 $R$ 的理想，$I + J = \{a + b \mid a \in I, b \in J\}$ 称为理想 $I$ 和 $J$ 的**和**，而 $I \cap J$ 称为 $I$ 和 $J$ 的**交**。

   若 $I$ 和 $J$ 都是环 $R$ 的理想，则 $I + J$ 和 $I \cap J$ 也是环 $R$ 的理想。
   
   > 证明：对任意 $ a, b \in I + J $，即存在 $ a_1, b_1 \in I, a_2, b_2 \in J $，使得 $ a = a_1 + a_2, b = b_1 + b_2 $，从而对任意 $ x \in R $ 有：
   > $$
   > a - b = (a_1 + a_2) - (b_1 + b_2) = (a_1 - b_1) + (a_2 - b_2) \in I + J \\
   > xa = x(a_1 + a_2) = xa_1 + xa_2 \in I + J \\
   > ax = (a_1 + a_2)x = a_1x + a_2x \in I + J
   > $$
   > 因此 $ I + J $ 是 $ R $ 的理想。类似易证 $ I \cap J $ 也是理想。
   
   环的任意有限多个理想的和仍是理想，而任意有限或无限多个理想的交仍是理想

### 主理想

1. 设 $R$ 是环，$a$ 是 $R$ 的元素，记所有包含 $a$ 的理想构成的集合为 $\Sigma = \{I \triangleleft R \mid a \in I\}$，显然 $R \in \Sigma$，所以 $\Sigma$ 非空，令
   $$
   \langle a \rangle = \bigcap_{I \in \Sigma} I
   $$
   则 $\langle a \rangle$ 是理想，而且是包含 $a$ 的最小理想。这个理想称为由 $a$ 生成的**主理想**

2. 设 $R$ 是环，$a \in R$，则：

   1. $\langle a \rangle = \left\{ \left( \sum_{i=1}^{n} x_i a y_i \right) + x a + a y + m a \mid x_i, y_i, x, y \in R, n \in \mathbb{Z}^+, m \in \mathbb{Z} \right\}$

   2. 若 $R$ 有单位元，则：
   $$
     \langle a \rangle = \left\{ \sum_{i=1}^{n} x_i a y_i \mid x_i, y_i \in R \right\}
   $$

   3. 若 $R$ 是交换环，则：
   $$
     \langle a \rangle = \{ x a + m a \mid x \in R, m \in \mathbb{Z} \}
   $$

   4. 若 $R$ 是有单位元的交换环，则：
   $$
   \langle a \rangle = a R = \{ a r \mid r \in R \}
   $$
   
3. 主理想的例子：整数环 $ \mathbb{Z} $ 的每个理想 $ d\mathbb{Z} $ 都是主理想，即是 $ \langle d \rangle $，而模 $ m $ 剩余类环 $ \mathbb{Z}_m $ 的每个理想 $ d\mathbb{Z}_m $ 也都是主理想，即也是 $ \langle d \rangle $。

4. 多个元素生成的理想：设 $ R $ 是环，$ a_1, a_2, \cdots, a_n \in R $，则 $ \langle a_1 \rangle, \langle a_2 \rangle, \cdots, \langle a_n \rangle $ 都是理想，令：
   $$
   \langle a_1, a_2, \cdots, a_n \rangle = \langle a_1 \rangle + \langle a_2 \rangle + \cdots + \langle a_n \rangle
   $$
   则 $ \langle a_1, a_2, \cdots, a_n \rangle $ 也是 $ R $ 的理想，且是包含 $ a_1, \cdots, a_n $ 的最小的理想，称为由 $ a_1, \cdots, a_n $ 生成的理想。

## 商环

### 商环的定义

1. 商环中的陪集：设 $ R $ 是环，$ I $ 是 $ (R, +, \cdot) $ 的一个理想，则 $ (I, +) $ 是 $ (R, +) $ 的正规子群，它所有（关于加群）的陪集构成集合 $ R/I = \{x + I \mid x \in R\} $，记陪集 $ x + I $ 为 $ \overline{x} $。

2. 商环中的加法：在集合 $ R/I $ 上可定义加法 $ + $：
   $$
   \forall \overline{x}, \overline{y} \in R/I, \quad \overline{x} + \overline{y} = \overline{x + y}, \quad \text{即} \ (x + I) + (y + I) = (x + y) + I
   $$

   > 由于这定义在等价类（陪集）上，因此需要证明该定义是合适的，即与选择的代表无关，即若 $ \overline{x_1} = \overline{x_2} $ 且 $ \overline{y_1} = \overline{y_2} $，需要有 $ \overline{x_1} + \overline{y_1} = \overline{x_2} +  \overline{y_2} $。
   >
   > 证明：
   >
   > $ \overline{x_1} + \overline{y_1} = \overline{x_1 + y_1} = (x_1 + y_1) + I = (x_1 + I) + y_1 = (x_2 + I) + y_1 = x_2 + (y_1 + I) = (x_2 + y_2) + I = \overline{x_2 + y_2} = \overline{x_2} + \overline{y_2}$。

   > 这里 $ \overline{x} + \overline{y} $ 中的 $ + $ 是要定义的加法，即后面所说商环中的加法，而 $ \overline{x + y} $ 中的 $ + $ 是环 $ R $ 中的加法

3. 商环中的乘法：在 $ R/I $ 上也可定义乘法 $ \cdot $：
   $$
   \forall \overline{x}, \overline{y} \in R/I, \quad \overline{x} \cdot \overline{y} = \overline{x \cdot y}, \quad \text{即} \ (x + I) \cdot (y + I) = (xy) + I
   $$

   > 由于这定义在等价类（陪集）上，因此需要证明该定义是合适的，即与选择的代表无关，即若 $ \overline{x_1} = \overline{x_2} $ 且 $ \overline{y_1} = \overline{y_2} $，需要有 $ \overline{x_1} \cdot \overline{y_1} = \overline{x_2} \cdot \overline{y_2} $。
   >
   > 证明：
   >
   > 根据陪集的性质，这只要证明 $ x_1 \cdot y_1 - x_2 \cdot y_2 \in I $ 即可，这可从下面得到验证：
   >
   > $$
   > x_1 \cdot y_1 - x_2 \cdot y_2 = x_1 \cdot y_1 - x_1 \cdot y_2 + x_1 \cdot y_2 - x_2 \cdot y_2 \\
   > = x_1(y_1 - y_2) + (x_1 - x_2)y_2
   > $$
   > 因为 $ \overline{x_1} = \overline{x_2} $，所以 $ x_1 - x_2 \in I $（这相当于乘群的 $ x_1x_2^{-1} $），同样由 $ \overline{y_1} = \overline{y_2} $ 有 $ y_1 - y_2 \in I $，从而根据理想的性质有 $ x_1(y_1 - y_2) \in I $ 且 $ (x_1 - x_2)y_2 \in I $，因此 $ x_1 \cdot y_1 - x_2 \cdot y_2 \in I $。
   >
   > * 实际上，环 $ R $ 的理想 $ I $ 的定义中要求当 $ a \in I, r \in R $ 有 $ ar, ra \in I $ 保证了这里乘法的定义是合适的
   >
   > * 注意，这里 $ x_1, x_2, y_1, y_2 $ 属于环 $ R $，不一定是理想 $ I $ 的元素

   > 这里 $ \overline{x} \cdot \overline{y} $ 中的 $ \cdot $ 是要定义的乘法，即后面所说商环中的乘法，而 $ x \cdot y $ 中的 $ \cdot $ 是环 $ R $ 中的乘法

4. 商群的定义：设 $ R $ 是环，$ I $ 是理想，则环的加群关于理想的商群 $ R/I $ 也构成环（基于上面定义的加法和乘法），称为环 $ R $ 关于理想 $ I $ 的商环，仍记为 $ R/I $。

   > 证明：
   >
   > 1. 易得加法有交换律
   >
   > 2. 下证乘法的结合律：$ \forall \overline{x}, \overline{y}, \overline{z} \in R/I $，
   >    $$
   >    \overline{x} \cdot (\overline{y} \cdot \overline{z}) = \overline{x} \cdot \overline{y \cdot z} = \overline{x \cdot (y \cdot z)} = \overline{x \cdot y \cdot z} \\
   >    (\overline{x} \cdot \overline{y}) \cdot \overline{z} = \overline{x \cdot y} \cdot \overline{z} = \overline{(x \cdot y) \cdot z} = \overline{x \cdot y \cdot z}
   >    $$
   >    因此该乘法满足结合律。
   >
   > 3. 最后证乘法关于加法的左右分配律：$ \forall \overline{x}, \overline{y}, \overline{z} \in R/I $，
   >    $$
   >    \overline{x} \cdot (\overline{y} + \overline{z}) = \overline{x} \cdot \overline{y + z} = \overline{x \cdot (y + z)} \\
   >    = \overline{x \cdot y + x \cdot z} = \overline{x \cdot y} + \overline{x \cdot z} \\
   >    = \overline{x} \cdot \overline{y} + \overline{x} \cdot \overline{z}
   >    $$
   >
   >    $$
   >    (\overline{y} + \overline{z}) \cdot \overline{x} = \overline{y + z} \cdot \overline{x} = \overline{(y + z) \cdot x} \\
   >    = \overline{y \cdot x + z \cdot x} = \overline{y \cdot x} + \overline{z \cdot x} \\
   >    = \overline{y} \cdot \overline{x} + \overline{z} \cdot \overline{x}
   >    $$

### 商环的性质

1. $ R $ 是环，$ I $ 是 $ R $ 的理想，则：
   1) $ \overline{0} = I $ 是商环 $ R/I $ 的零元；
   2) 如果 $ R $ 有单位元 $ e $，且 $ e \notin I $，则 $ \overline{e} = e + I $ 是 $ R/I $ 的单位元；
   3) 如果 $ R $ 是交换环，则 $ R/I $ 也是交换环。

### 商环的例子

1. 对于整数环 $ \mathbb{Z} $，它的每个理想都形如 $ m\mathbb{Z} = \langle m \rangle $，则：
   $$
   \mathbb{Z}/\langle m \rangle = \{\overline{a} = a + \langle m \rangle \mid a = 0, 1, \cdots, m - 1\}
   $$
   因此 $ \mathbb{Z}/\langle m \rangle $ 就是模 $ m $ 剩余类环。

## 环同态

### 环同态的定义

1. 设 $(R, +, \cdot)$ 和 $(R', \oplus, \otimes)$ 是环，$\varphi : R \rightarrow R'$ 是集合 $R$ 到集合 $R'$ 的函数，若对任意 $a, b \in R$ 有：
   $$
   \varphi(a + b) = \varphi(a) \oplus \varphi(b) \quad \varphi(a \cdot b) = \varphi(a) \otimes \varphi(b)
   $$
   则称 $\varphi$ 是环 $R$ 到 $R'$ 的**同态**。

   - 如果环同态 $\varphi : R \rightarrow R'$ 是单函数，则称为**单同态**；如果 $\varphi$ 是满函数，则称为**满同态**，这时也称环 $R$ 与 $R'$ 同态，记为 $\varphi : R \sim R'$；如果 $\varphi$ 是双函数，则称为**同构**，并称环 $R$ 与 $R'$ 同构，记为 $\varphi : R \cong R'$。在上下文明确的情况下，也直接写成 $R \sim R'$ 或 $R \cong R'$。
   
2. 零同态：设 $ R $ 和 $ R' $ 是两个环，定义函数 $ \varphi: R \rightarrow R' $：$ \forall a \in R $，$ \varphi(a) = 0 $，这里 0 是 $ R' $ 的零元，则容易验证 $ \varphi $ 是同态，这个同态称为零同态

### 环同态的例子

1. 整数环 $ \mathbb{Z} $ 到模 $ m $ 剩余类环 $ \mathbb{Z}_m $ 有很自然的满同态 $ \varphi: \mathbb{Z} \rightarrow \mathbb{Z}_m $，$ \forall z \in \mathbb{Z}, \varphi(z) = z \mod m $
2. 设 $ R $ 是环，$ I $ 是 $ R $ 的理想，则很自然地有同态 $ \rho: R \rightarrow R/I $，$ \forall a \in R $，$ \rho(a) = \overline{a} $，这里 $ \overline{a} $ 是 $ a $ 所在的等价类，即 $ a + I $。这个同态称为商环 $ R/I $ 的自然同态


### 环同态的性质

1. 环同态保持倍数与幂：设 $\varphi$ 是环 $R$ 到 $R'$ 的环同态，则对任意 $a \in R$，

   1. $\varphi(0_R) = 0_{R'}$;
   2. $\varphi(na) = n\varphi(a), \forall n \in \mathbb{Z}$;
   3. $\varphi(a^n) = (\varphi(a))^n, \forall n \in \mathbb{Z}^+$。
   
   > 证明：
   >
   > 1) 由环同态的定义得到 $ \varphi $ 是环加群之间的群同态，群同态保持单位元，因此 $ \varphi(0_R) = 0_{R'} $。
   >
   > 2) 使用数学归纳法容易证明当 $ n \geq 0 $ 时有 $ \varphi(na) = n\varphi(a) $，再利用 $ \varphi $ 是加群同态，保持加群逆元，即 $ \varphi(-a) = -\varphi(a) $ 可得到等式对于 $ n < 0 $ 时也成立。
   >
   > 3) 使用数学归纳法容易证明对 $ n \geq 1 $ 有 $ \varphi(a^n) = (\varphi(a))^n $。
   
2. 设 $ R $ 和 $ R' $ 都是有单位元的环，$ e $ 和 $ e' $ 分别是 $ R $ 和 $ R' $ 的单位元，$ \varphi $ 是环 $ R $ 到 $ R' $ 的环同态。

   1) 若 $ \varphi $ 是满同态，则 $ \varphi(e) = e' $;
   2) 若 $ R' $ 是无零因子环，且 $ \varphi(e) \neq 0 $，则 $ \varphi(e) = e' $;
   3) 若 $ \varphi(e) = e' $，则对 $ R $ 的任意可逆元 $ u $，$ \varphi(u) $ 也是 $ R' $ 的可逆元，且 $ (\varphi(u))^{-1} = \varphi(u^{-1}) $

   > 证明：
   >
   > 1) 对任意 $ a' \in R' $，由于 $ \varphi $ 是满同态，因此存在 $ a \in R $ 使得 $ \varphi(a) = a' $，从而：
   >    $$
   >    \varphi(e)a' = \varphi(e)\varphi(a) = \varphi(ea) = \varphi(a) = a' \\
   >    a'\varphi(e) = \varphi(a)\varphi(e) = \varphi(ae) = \varphi(a) = a'
   >    $$
   >    因此 $ \varphi(e) $ 是环 $ R' $ 的单位元，由环单位元的唯一性有 $ \varphi(e) = e' $。
   >
   > 2) 设 $ r' = \varphi(e) \neq 0 $，从而：
   >    $$
   >    r'e' = r' = \varphi(e) = \varphi(ee) = \varphi(e)\varphi(e) = r'r'
   >    $$
   >    由于 $ R' $ 是无零因子环，因此消去律成立，从而上式两边消去 $ r' $ 有 $ r' = e $。
   >
   > 3) 设 $ u $ 为 $ R $ 的任意可逆元，则：
   >
   >    $$
   >    e' = \varphi(e) = \varphi(uu^{-1}) = \varphi(u)\varphi(u^{-1}) \\
   >    e' = \varphi(e) = \varphi(u^{-1}u) = \varphi(u^{-1})\varphi(u)
   >    $$
   >    因此 $ \varphi(u) $ 是可逆元，且 $ (\varphi(u))^{-1} = \varphi(u^{-1}) $。

3. 设 $ \varphi $ 是环 $ R $ 到 $ R' $ 的环同态。证明：

   1) 若 $ S $ 是 $ R $ 的子环，则 $ \varphi(S) $ 是 $ R' $ 的子环；

   2) 若 $ S' $ 是 $ R' $ 的子环，则 $ \varphi^{-1}(S') $ 是 $ R $ 的子环；

   3) 若 $ I $ 是 $ R $ 的理想，且 $ \varphi $ 是满同态，则 $ \varphi(I) $ 是 $ R' $ 的理想；

   4) 若 $ I' $ 是 $ R' $ 的理想，则 $ \varphi^{-1}(I) $ 是 $ R $ 的理想。

   > 证明：
   >
   > 1) 对 $ a, b \in \varphi(S) $，即存在 $ x, y \in S $ 使得 $ a = \varphi(x), b = \varphi(y) $，由于 $ S $ 是 $ R $ 的子环，所以 $ x - y \in S $，且 $ xy \in S $，从而：
   >    $$
   >    a - b = \varphi(x) - \varphi(y) = \varphi(x - y) \in \varphi(S) \\
   >    ab = \varphi(x)\varphi(y) = \varphi(xy) \in \varphi(S)
   >    $$
   >    根据子环判定定理，这表明 $ \varphi(S) $ 是 $ R' $ 的子环。
   >
   > 2) 对 $ a, b \in \varphi^{-1}(S') $，即有 $ \varphi(a) \in S $ 且 $ \varphi(b) \in S' $，由于 $ S' $ 是 $ R' $ 的子环，所以
   >    $$
   >    \varphi(a) - \varphi(b) = \varphi(a - b) \in S'
   >    $$
   >    所以 $ a - b \in \varphi^{-1}(S') $。类似地，
   >
   >    $$
   >    \varphi(a)\varphi(b) = \varphi(ab) \in S'
   >    $$
   >    所以 $ ab \in \varphi^{-1}(S') $，于是 $ \varphi^{-1}(S') $ 是 $ R $ 的子环。
   >
   > 3) 对 $ a, b \in \varphi(I) $，即存在 $ x, y \in I $ 使得 $ a = \varphi(x), b = \varphi(y) $，仿照 (1) 可证明 $ a - b \in \varphi(I) $
   >
   >    而对于任意 $ r' \in R' $，由于 $ \varphi $ 是满同态，所以存在 $ s \in R $ 使得 $ \varphi(s) = r' $。而 $ I $ 是 $ R $ 的理想，因此 $ xs, sx \in I $，从而：
   >    $$
   >    ar' = \varphi(x)\varphi(s) = \varphi(xs) \in \varphi(I) \quad r'a = \varphi(s)\varphi(x) = \varphi(sx) \in \varphi(I)
   >    $$
   >    根据理想的定义，这表明 $ \varphi(I) $ 是 $ R' $ 的理想。
   >
   > 4) 对 $ a, b \in \varphi^{-1}(I') $，即有 $ \varphi(a) \in I' $ 且 $ \varphi(b) \in I' $，参考 (2) 可以证明 $ a - b \in \varphi^{-1}(I') $，而对于任意的 $ r \in R $，由于 $ I' $ 是 $ R' $ 的理想，所以
   >    $$
   >    \varphi(r)\varphi(a) = \varphi(ra) \in I' \quad \varphi(a)\varphi(r) = \varphi(ar) \in I'
   >    $$
   >    因此 $ a, ra \in \varphi^{-1}(I') $，于是 $ \varphi^{-1}(I') $ 是 $ R $ 的理想。

### 模 $m$ 剩余类环之间的环同态

1. **==（模 $ m $ 剩余类环之间的同态 $ \varphi $ 由 $ \varphi(\overline{1}) $ 决定）==**

   下面研究模 $ m $ 剩余类环 $ \mathbb{Z}_m $ 到模 $ n $ 剩余类环 $ \mathbb{Z}_n $ 的环同态，为避免混淆使用不同的记号表示这两个剩余类环中的元素：
   $$
   \mathbb{Z}_m = \{\overline{x} \mid x = 0, 1, \cdots, m - 1\}, \quad \text{即 } \overline{x} = \{km + x \mid k \in \mathbb{Z}\} \\
   \mathbb{Z}_n = \{[y] \mid y = 0, 1, \cdots, n - 1\}, \quad \text{即 } [y] = \{kn + y \mid k \in \mathbb{Z}\}
   $$
   对任意非零整数 $ a $，作为模 $ n $ 剩余类，在 $ \mathbb{Z}_n $ 中有：

   $$
   [a] = \underbrace{[1] + \cdots + [1]}_{a \uparrow 1} = \underbrace{[1] + \cdots + [1]}_{a \uparrow [1]} = a[1]
   $$

   > 注意：
   >
   > 1. 其中若 $ n \mid a $（包括 $ a = 0 $），则有 $ a[1] = [0] $。从而对任意整数 $ a, y \in \mathbb{Z} $，在 $ \mathbb{Z}_n $ 中有：
   >    $$
   >    a[y] = ay[1] = [ay] = ya[1] = y[a]
   >    $$
   >
   > 2. 这里若 $ n \mid ay $ 则 $ a[y] = y[a] = [0] $。类似地，在 $ \mathbb{Z}_m $ 中有，对任意整数 $ a, x \in \mathbb{Z} $，
   >    $$
   >    \overline{a} = a\overline{1}, \quad \text{若 } m \mid a \text{ 则 } a\overline{1} = \overline{0} \\
   >    a\overline{x} = ax\overline{1} = \overline{ax} = x\overline{a}, \quad \text{若 } m \mid ax \text{ 则 } a\overline{x} = x\overline{a} = \overline{0}
   >    $$

   从而对任意环同态 $ \varphi: \mathbb{Z}_m \rightarrow \mathbb{Z}_n $，若 $ \varphi(\overline{1}) = [a] $，则对任意 $ \overline{x} \in \mathbb{Z}_m $ 有：

   $$
   \varphi(\overline{x}) = \varphi(\underbrace{\overline{1} + \cdots + \overline{1}}_{x \text{ 个 } \overline{1}}) = \varphi(\overline{1}) + \cdots + \varphi(\overline{1}) = [a] + \cdots + [a] = x[a]
   $$
   也即环同态 $ \varphi $ 由 $ \varphi(\overline{1}) $ 的值唯一确定。

2. 对函数 $ \varphi: \mathbb{Z}_m \rightarrow \mathbb{Z}_n $，设 $ \varphi(\overline{1}) = [a] $，且对任意 $ \overline{x} \in \mathbb{Z}_m $，令 $ \varphi(\overline{x}) = x[a] $，则 $ \varphi $ 是模 $ m $ 剩余类环 $ \mathbb{Z}_m $ 到模 $ n $ 剩余类环 $ \mathbb{Z}_n $ 的环同态，当且仅当 $ m[a] = [0] $ 且 $ [a]^2 = [a] $（即 $ [a] $ 是 $ \mathbb{Z}_n $ 的幂等元）。

   > 注意 $ [a]^2 = [a \cdot a] = a^2[1] $，$ [a]^2 = [a] $ 意味着 $ a^2 $ 与 $ a $ 模 $ n $ 同余。

   > 证明：
   >
   > 1. 充分性：
   >
   >    若 $ m[a] = [0] $ 且 $ [a]^2 = [a] $，则对任意 $ \overline{x_1}, \overline{x_2} \in \mathbb{Z}_m $，首先，若 $ \overline{x_1} = \overline{x_2} $，则 $ m \mid (x_2 - x_1) $，即存在 $ k $ 使得 $ x_2 - x_1 = km $，从而 $ (x_2 - x_1)[a] = (km)[a] = k(m[a]) = k[0] = [0] $：
   >    $$
   >    \begin{aligned}
   >    \varphi(\overline{x_1}) &= x_1[a] &// \varphi \text{的值由} \varphi(1) \text{决定} \\
   >    &= x_1[a] + [0] &// [0] \text{是加法的单位元} \\
   >    &= x_1[a] + (x_2 - x_1)[a] &// (x_2 - x_1)[a] = [0] \\
   >    &= (x_1 + (x_2 - x_1))[a] &// \text{环的倍数法则，} ma + na = (m + n)a \\
   >    &= x_2[a] \\
   >    &= \varphi(\overline{x_2})
   >    \end{aligned}
   >    $$
   >    这表明 $ \varphi $ 的定义（即对任意 $ \overline{x} \in \mathbb{Z}_m $，令 $ \varphi(\overline{x}) = x[a] $）是合适的，因为上面表明这时 $ \varphi(\overline{x}) $ 的值与 $ \overline{x} $ 中所选的代表 $ x $ 无关。
   >
   >    进一步，对任意 $ \overline{x_1}, \overline{x_2} \in \mathbb{Z}_m $，由 $ [a]^2 = [a] $，及模 $ n $ 剩余类乘法的交换性有：
   >
   >    $$
   >    \varphi(\overline{x_1} + \overline{x_2}) = \varphi(\overline{x_1 + x_2}) = (x_1 + x_2)[a] = x_1[a] + x_2[a] = \varphi(\overline{x_1}) + \varphi(\overline{x_2}) \\
   >    \varphi(\overline{x_1} \cdot \overline{x_2}) = \varphi(\overline{x_1 x_2}) = (x_1 x_2)[a] = x_1 x_2[a]^2 = (x_1[a])(x_2[a]) = \varphi(\overline{x_1})\varphi(\overline{x_2})
   >    $$
   >    因此 $ \varphi $ 是同态。
   >
   > 2. 必要性：
   >
   >    若 $ \varphi $ 是模 $ m $ 剩余类环 $ \mathbb{Z}_m $ 到模 $ n $ 剩余类环 $ \mathbb{Z}_n $ 的环同态，则根据环同态与加法和乘法的交换性有：
   >    $$
   >    m[a] = m\varphi(\overline{1}) = \underbrace{\varphi(\overline{1}) + \cdots + \varphi(\overline{1})}_{m \uparrow} = \varphi(\underbrace{\overline{1} + \cdots + \overline{1}}_{m \uparrow 1}) = \varphi(m\overline{1}) = \varphi(\overline{0}) = [0] \\
   >    [a]^2 = (\varphi(\overline{1}))^2 = \varphi(\overline{1}) \cdot \varphi(\overline{1}) = \varphi(\overline{1} \cdot \overline{1}) = \varphi(\overline{1}) = [a]
   >    $$

3. 例题：

   ![image-20250824091204966](RingNote_img/image-20250824091204966.png)

   ![image-20250824091223073](RingNote_img/image-20250824091223073.png)

### 环同态基本定理

1. 环同态的同态核：设 $\varphi$ 是环 $R$ 到 $R'$ 的环同态。称集合
   $$
   K = \{a \in R \mid \varphi(a) = 0\}
   $$
   为环同态 $\varphi$ 的**同态核**，记为 $\text{Ker} \varphi$。

2. 设 $\varphi$ 是环 $R$ 到 $R'$ 的环同态，则同态核 $\text{Ker} \varphi$ 是 $R$ 的理想。

   > 证明：
   >
   > 对任意 $ a, b \in \text{Ker}\varphi $ 和 $ r \in R $ 有：
   > $$
   > \varphi(a - b) = \varphi(a) - \varphi(b) = 0 - 0 = 0 \quad \Longrightarrow a - b \in \text{Ker}\varphi \\
   > \varphi(rb) = \varphi(r)\varphi(b) = \varphi(r)0 = 0 \quad \Longrightarrow rb \in \text{Ker}\varphi \\
   > \varphi(br) = \varphi(b)\varphi(r) = 0\varphi(r) = 0 \quad \Longrightarrow br \in \text{Ker}\varphi
   > $$
   > 根据理想的定义，这些表明 $ \text{Ker}\varphi $ 是 $ R $ 的理想。

3. 环同态基本定理：设 $ \varphi $ 是环 $ R $ 到 $ R' $ 的满同态，则有环同构：
   $$
   \tilde{\varphi} : R/\text{Ker}\varphi \cong R'
   $$
   
   > 证明：
   >
   > 当 $ \varphi $ 是环同态时，它也是环的加群之间的群同态，根据群同态基本定理，就有环加群之间的同构：$ \tilde{\varphi} : R/\text{Ker}\varphi \cong R' $，将 $ R/\text{Ker} $ 中的等价类 $ \overline{a} $ 映射为 $ \varphi(a) $
   >
   > 不难验证，这时 $ \tilde{\varphi} $ 也与环的乘法交换：$ \forall a, b \in R $
   > $$
   > \tilde{\varphi}(\overline{a} \cdot \overline{b}) = \tilde{\varphi}(\overline{ab}) = \varphi(ab) = \varphi(a)\varphi(b) = \tilde{\varphi}(\overline{a}) \cdot \tilde{\varphi}(\overline{b})
   > $$
   > 因此 $ \tilde{\varphi} $ 是环同构。
   
4. 环的扩张定理（挖补定理）：设 $ R $ 和 $ S' $ 是两个没有公共元素（即 $ R \cap S' = \varnothing $）的环，$ \psi : R \rightarrow S' $ 是环 $ R $ 到 $ S' $ 的单同态，则存在一个与环 $ S' $ 同构的环 $ R' $，使得 $ \varphi : R' \cong S' $，且 $ R $ 是 $ R' $ 子环，$ \psi $ 是 $ \varphi $ 在 $ R $ 的限制，即对任意 $ x \in R $ 有 $ \varphi(x) = \psi(x) $

### 环的特征与素域

1. 特征的定义：设 $ R $ 是环。若存在最小正整数 $ n $ 使得对所有 $ a \in R $ 有 $ na = 0 $，则称 $ n $ 为环 $ R $ 的特征。如果不存在这样的正整数，则称 $ R $ 的特征为 0。环 $ R $ 的特征记为 $ \text{Char } R $。

2. 特征的例子：数域 $ \mathbb{Z}, \mathbb{Q}, \mathbb{R}, \mathbb{C} $ 的特征都是 0，而模 $ m $ 剩余类环 $ \mathbb{Z}_m $ 的特征是 $ m $。

3. 特征的性质：设 $ R $ 是有单位元 $ e $ 的环。若 $ e $ 关于加法的阶为无穷大，则 $ \text{Char } R = 0 $，否则 $ \text{Char } R = |e| $，这里 $ |e| $ 在环的加群中的阶。

   > 证明：若 $ e $ 的加法的阶为无穷大，则不存在正整数 $ n $ 使得 $ ne = 0 $，从而 $ \text{Char } R = 0 $，否则，若 $ |e| = n $，则 $ ne = 0 $，从而对任意 $ a \in R $，$ na = n(ea) = (ne)a = 0 $。

4. 整环的特征：整环的特征是 0 或是一个素数，进而域的特征也只能是 0 或是素数。

   > 证明：
   >
   > 只需证明若整环的单位元 $ e $ 关于加法的阶 $ |e| $ 有限，则 $ |e| $ 必是素数即可。设 $ |e| = n $，显然 $ n > 1 $，假设 $ n = st $，$ 1 \leq s, t \leq n $，则有：
   > $$
   > 0 = ne = (st)e = s(te) = s(e \cdot te) = (se) \cdot (te)
   > $$
   > 而整环无零因子，因此 $ se = 0 $ 或 $ te = 0 $，因为 $ n $ 是使得 $ ne = 0 $ 的最小正整数，因此 $ s = n $ 或 $ t = n $，因此 $ n $ 是素数。

5. 设 $ R $ 是有单位元 $ e $ 的环，定义函数 $ \varphi: \mathbb{Z} \rightarrow R $，$ \forall n \in \mathbb{Z}, \varphi(n) = ne $，则 $ \varphi $ 是环 $ \mathbb{Z} $ 到 $ R $ 的同态。

6. 设 $ R $ 是有单位元 $ e $ 的环。
   1. 如果 $ R $ 的特征为 $ n > 0 $，则 $ R $ 包含一个与 $ \mathbb{Z}_n $ 同构的子环；
   2. 如果 $ R $ 的特征为 0，则 $ R $ 包含一个与 $ \mathbb{Z} $ 同构的子环。

7. 设 $ F $ 是域。

   1. 如果 $ F $ 的特征为 0，则 $ F $ 包含一个与有理数域同构的子域；
   2. 如果 $ F $ 的特征是素数 $ p $，则 $ F $ 包含一个与模 $ p $ 剩余类环 $ \mathbb{Z}_p $ 同构的子域。

8. 素域：若域 $ F $ 不包含任何真子域，则称 $ F $ 是素域

## 素理想

### 素理想的定义

1. 素理想定义：设 $ R $ 是交换环，$ P $ 是 $ R $ 的真理想。若对任意 $ a, b \in R $，$ ab \in P $ 蕴涵 $ a \in P $ 或 $ b \in P $，则称 $ P $ 为 $ R $ 的素理想

### 素理想的例子

1. 设 $ n $ 是正整数，$ \langle n \rangle $ 是整数环 $ \mathbb{Z} $ 的素理想当且仅当 $ n $ 是素数。

   > 证明：
   >
   > 必要性：如果 $ n $ 不是素数，则 $ n $ 是 1 或是合数。若 $ n = 1 $，则 $ \langle n \rangle = \mathbb{Z} $，从而不是素理想。若 $ n $ 是合数，则存在 $ a, b \in \mathbb{Z}, 1 < a < n, 1 < b < n $ 使得 $ n = ab $，从而 $ a \notin \langle n \rangle $ 且 $ b \notin \langle n \rangle $，但 $ ab = n \in \langle n \rangle $，则 $ \langle n \rangle $ 也不是素理想。
   >
   > 充分性：如果 $ n $ 是素数，则对任意 $ ab \in \langle n \rangle $，有 $ n \mid ab $，由于 $ n $ 是素数，根据数论知识有 $ n \mid a $ 或 $ n \mid b $，从而 $ a \in \langle n \rangle $，或 $ b \in \langle n \rangle $，从而 $ \langle n \rangle $ 是素理想。

### 素理想的性质

1. 设 $ R $ 是有单位元 $ e \neq 0 $ 的交换环，$ I $ 是 $ R $ 的理想，则 $ I $ 是 $ R $ 的素理想当且仅当 $ R/I $ 是整环。

   > 证明：
   >
   > 必要性：设 $ I $ 是 $ R $ 的素理想，则 $ I $ 是 $ R $ 的真理想，即 $ I \neq R $，从而 $ R/I \neq \{\overline{0}\} $，即 $ R/I $ 中不只是一个等价类 $ \overline{0} $。因为 $ R $ 是有单位元的交换环，因此 $ R/I $ 也是有单位元的交换环。设 $ \overline{a}, \overline{b} \in R/I $ 使得 $ \overline{ab} = \overline{a} \cdot \overline{b} = \overline{0} = I $，则 $ ab \in I $，而 $ I $ 是素理想，所以 $ a \in I $ 或 $ b \in I $，从而 $ \overline{a} = \overline{0} $ 或 $ \overline{b} = \overline{0} $，这说明 $ R/I $ 无零因子，所以 $ R/I $ 是整环。
   >
   > 充分性：若 $ R/I $ 是整环，则 $ R/I \neq \{\overline{0}\} $，从而 $ I \neq R $ 是 $ R $ 的真理想。又设 $ a, b \in R $ 且 $ ab \in I $，则 $ \overline{a} \cdot \overline{b} = \overline{ab} = \overline{0} = I \in R/I $，$ R/I $ 无零因子，因此 $ \overline{a} = \overline{0} $ 或 $ \overline{b} = \overline{0} $，因此 $ a \in I $ 或 $ b \in I $，所以 $ I $ 是 $ R $ 的素理想。

## 极大理想

### 极大理想的定义

1. 设 $ R $ 是交换环，$ M $ 是 $ R $ 的真理想。若对 $ R $ 的任意包含 $ M $ 的理想 $ N $，必有 $ N = M $ 或 $ N = R $，则称 $ M $ 是 $ R $ 的极大理想

### 极大理想的例子

1. 设 $ p $ 是正整数，$ \langle p \rangle $ 是整数环 $ \mathbb{Z} $ 的极大理想当且仅当 $ p $ 是素数。

   > 证明：
   >
   > 必要性：如果 $ n $ 不是素数，则 $ n $ 是 1 或是合数。若 $ n = 1 $，则 $ \langle n \rangle = \mathbb{Z} $，从而不是素理想。若 $ n $ 是合数，则存在 $ a, b \in \mathbb{Z}, 1 < a < p, 1 < b < p $ 使得 $ p = ab $，从而 $ \langle p \rangle \subseteq \langle a \rangle $，但 $ a < p $，因此 $ a \notin \langle p \rangle $，从而 $ \langle p \rangle \subsetneq \langle a \rangle $。又因为 $ a > 1 $，所以 $ \langle a \rangle \neq \mathbb{Z} $，所以 $ \langle p \rangle $ 不是 $ \mathbb{Z} $ 的极大理想。
   >
   > 充分性：如果 $ p $ 是素数，$ I $ 是 $ \mathbb{Z} $ 的任意理想且 $ \langle p \rangle \subseteq I $。若 $ \langle p \rangle \subsetneq I $，则存在 $ a \in I $ 使得 $ a \notin \langle p \rangle $，从而 $ p \nmid a $，$ p $ 是素数，因此 $ \langle p, a \rangle = 1 $，根据贝祖定理，存在整数 $ u, v $ 使得 $ pu + av = 1 $，由于 $ p, a \in I $，所以 $ pu + av = 1 \in I $，所以对任意整数 $ z \in \mathbb{Z}, z = z \cdot 1 \in I $，从而 $ I = \mathbb{Z} $，于是根据定义有 $ \langle p \rangle $ 是极大理想。

2. 极大理想不一定是素理想

### 极大理想的例题
