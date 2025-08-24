# 抽象代数——群

[TOC]

## 群

### 群的定义

1. 代数运算的定义：设 A 是一个非空集合，若对 A 中的任意两个元素 a，b，通过某个法则 “ $·$ ”，有 **A 中唯一确定的元素** c 与之对应，则称法则 “ $·$ ” 为集合 A 上的一个代数运算，元素 c 是 a，b 通过运算 “ $·$ ” 作用的结果，将此结果记作 $a · b = c$ 

   > **==代数运算的核心是：运算的封闭性==**

2. 群的定义：如果集合 $G$ 及其二元运算 $\circ$ 满足以下性质，则称 $(G, \circ)$ 是群：

   1. 结合律：$\forall a, b, c \in G,\ (a \circ b) \circ c = a \circ (b \circ c)$
   2. 单位元：存在 $e \in G$，使得 $\forall a \in G,\ e \circ a = a \circ e = a$
   3. 逆元：$\forall a \in G$，存在 $b \in G$，使得 $a \circ b = b \circ a = e$，记 $b$ 为 $a^{-1}$

   > 从定义出发验证群就是验证：==**封闭性、结合律，单位元、逆元**==

3. 半群：若只有结合律，则称 $(G, \cdot)$ 是半群

   独异点：若有结合律和单位元，则称 $(G, \cdot, e)$ 为独异点

4. 交换群：满足交换律的群（也称阿贝尔群）

5. 群的阶：即群 $ G $ 的元素个数（基数），记作 $|G|$

### 群的例子

1. 整数加群：整数集 $\mathbb{Z}$ 及整数加法运算构成群，称为**整数加群**

   * 单位元：0

   * 每个元素 $z$ 的逆元：$-z$

2. 模 $m$ 剩余类加群：对整数 $m \geq 2$，记 $\mathbb{Z}_m = \{0, 1, \cdots, m-1\}$，$\mathbb{Z}_m$ 及模 $m$ 加 $\oplus_m$ 构成群，称为模 $m$ 剩余类加群

   * 单位元：0

   * 对每个整数 $z \in \mathbb{Z}_m$ 的逆元：$(m - z) \mod m$

3. 整数集 $\mathbb{Z}$ 关于整数乘法不构成群

   * 因为无逆元

4. 非零有理数集 $\mathbb{Q}^*$、非零实数集 $\mathbb{R}^*$、非零复数集 $\mathbb{C}^*$ 关于数的乘法运算构成群

   * 单位元：1
   * 每个元素 $z$ 的逆元：$\frac{1}{z}$
   * 不含 0 是因为 0 无逆元（无倒数）

5. 记实数域上的 $n$ 阶方阵构成的集合为 $M_n(\mathbb{R})$，则它关于矩阵加法构成群

   * 单位元：零矩阵
   * 每个元素 $z$ 的逆元：$-z$

6. 记实数域上的 $n$ 阶可逆方阵构成的集合为 $GL_n(\mathbb{R})$，则它关于矩阵乘法构成群

   * 单位元：单位矩阵
   * 每个元素 $z$ 的逆元：$z^{-1}$

7. 集合 $S$ 上的所有双函数 $f: S \rightarrow S$ 及复合构成群

   * 单位元：恒等函数
   * 逆元：逆函数

8. 模 $m$ 单位群：令 $U(m) = \{a \mid a \in \mathbb{Z}_m \text{ 且 } a \text{ 与 } m \text{ 互质}\}$，则 $U(m)$ 与 $\otimes_m$ 构成群，称为模 $m$ 单位群

   * 单位元：1

   * 对每个整数 $z \in U(m)$ 的逆元：同余方程 $xz \equiv 1 \pmod m$ 的解

     > 利用贝祖定理（即 $\forall a, b \in \mathbb{Z}^+$，存在 $s, t \in \mathbb{Z}$ 使得 $\gcd(a, b) = as + bt$）可证明 $U(m)$ 对 $\otimes_m$ 封闭，以及上述同余方程解的存在性，也即逆元的存在性
     >
     > 证明：
     >
     > 1. 封闭性：即证 $\forall a, b \in U(m),\ a \otimes_m b \in U(m)$
     >
     >    由 $a \in U(m)$ 得 $\gcd(a, m) = 1$
     >
     >    由 $b \in U(m)$ 得 $\gcd(b, m) = 1$
     >
     >    应用贝祖定理：
     >    $$
     >    \begin{cases}
     >    \exists s_1, t_1 \in \mathbb{Z} &\text{使得 } a s_1 + m t_1 = 1 \\
     >    \exists s_2, t_2 \in \mathbb{Z} &\text{使得 } b s_2 + m t_2 = 1
     >    \end{cases}   
     >    $$
     >    将两式相乘：
     >    $$
     >    (a s_1 + m t_1)(b s_2 + m t_2) = 1 \\
     >    \Rightarrow a b (s_1 s_2) + m (a s_1 t_2 + b s_2 t_1 + m t_1 t_2) = 1
     >    $$
     >    令 $S = s_1 s_2,\ T = a s_1 t_2 + b s_2 t_1 + m t_1 t_2 \in \mathbb{Z}$，得：$a b \cdot S + m \cdot T = 1$
     >
     >    由贝祖定理逆定理，$\gcd(ab, m) = 1$
     >
     >    故 $a \cdot b \in U(m)$，封闭性得证。
     >
     > 2. 存在性：即证 $\forall z \in U(m),\ \exists x \in U(m)$ 使得 $z \otimes_m x = 1$
     >
     >    由 $z \in U(m)$ 得 $\gcd(z, m) = 1$
     >
     >    应用贝祖定理：$\exists s, t \in \mathbb{Z}$ 使得 $z \cdot s + m \cdot t = 1$ 
     >
     >    整理得：$z \cdot s = 1 - m \cdot t \Rightarrow z \cdot s \equiv 1 \pmod{m}$，故 $z \otimes_m s = 1$
     >
     >    取 $x = s$ 即为逆元
     >
     >    需证 $s \in U(m)$：由 $z \cdot s \equiv 1 \pmod{m}$，得 $\gcd(s, m) = 1$
     >
     >    因为若 $d \mid s$ 则 $d \mid z s \equiv 1$
     >
     >    因为若 $d \mid m$，则 $d = 1$

   * $|U(m)| = \varphi(m)$，这里 $\varphi(m)$ 是欧拉函数，是与 $m$ 互质的数的个数

9. 克莱因四元群：$K_4 = \{e, a, b, c\}$，每个元素的逆元都是它自己，任意两个非单位元的不同元素运算结果都等于第三个元素

   <img src="GroupNote_img/image-20250821204053286.png" alt="image-20250821204053286" style="zoom:67%;float:left" />

### 群的性质

1. 设 $G$ 是群，则：

   1. $\forall a \in G$，$(a^{-1})^{-1} = a$
   2. $\forall a, b \in G$，$(ab)^{-1} = b^{-1}a^{-1}$

   > 证明：
   >
   > 1. $a$ 是 $a^{-1}$ 的逆元，自然成立
   > 2. $ab \cdot b^{-1}a^{-1} = e$ 且 $b^{-1}a^{-1} ab = e$

2. 消去律：设 $G$ 是群，对任意 $a, b, c \in G$，$ab = ac$ 蕴涵 $b = c$，同样 $ba = ca$ 蕴涵 $b = c$

   > 证明：若 $ab = ac$，则有 $a^{-1}(ab) = a^{-1}(ac)$，而群运算满足结合律，因此 $(a^{-1}a)b = (a^{-1}a)c$，而 $a^{-1}a = e$，$e$ 是单位元，从而有 $b = c$。同理可证 $ba = ca$ 蕴涵 $b = c$

### 群的判定定理

1. 给定非空集 $G$ 及其上的二元运算。$G$ 关于该二元运算构成群的充分必要条件是：
   1. $G$ 的二元运算满足结合律；
   2. $G$ 的二元运算有左单位元：即存在 $e \in G$ 使得对任意的 $a \in G$ 有 $ea = a$；
   3. $G$ 的每个元素相对左单位元有左逆元：即 $\forall a \in G$，存在 $a' \in G$ 使得 $a'a = e$。
2. 给定非空集 $G$ 及其二元运算，且该二元运算满足结合律。$G$ 构成群的充分必要是：对任意的 $a, b \in G$，方程 $ax = b$ 与 $ya = b$ 在 $G$ 中都有解。

## 群元素的阶

### 群元素阶的定义

1. 群的幂运算：$\forall a \in G, \forall n \in \mathbb{Z}$，定义 $a$ 的 $n$ 次幂，记为 $a^n$：
   $$
   a^n = 
   \begin{cases} 
   e & n = 0 \\
   a^{n-1} a & n > 0 \\
   (a^{-1})^m & n < 0, \ n = -m 
   \end{cases}
   $$

2. 幂运算的性质：设 $(G, \circ)$ 是群，对任意 $a \in G, m, n \in \mathbb{Z}$，有：$a^n \circ a^m = a^{n+m}$，$(a^n)^m = a^{nm}$

   > 证明：先对于 $m \geq 0$，对 $m$ 实施数学归纳法。再对于 $m < 0$，利用 $a^m = (a^{-1})^{-m}$。

   **==只有当 $G$ 是交换群的时候，$(ab)^{m} = a^m b^m$==**

3. 群 $(G, \circ)$ 元素 $a$ 的**阶**，记为 $|a|$，是指最小的正整数 $k$ 使得 $a^k = e$，若这样的正整数不存在，则称元素 $a$ 的阶**无穷**

### 群元素阶的性质

1. 设 $G$ 是群，$e$ 是其单位元，$a$ 是 $G$ 的任意元素，且 $|a| = n$

   - 对任意整数 $m$，$a^m = e$ 当且仅当 $n \mid m$
   - $|a^{-1}| = n$
   - 对任意整数 $m$，$|a^m| = \frac{n}{\gcd(n, m)}$，$gcd(n, m)$ 是最大公因数

   > 证明：
   >
   > 1. 充分性：由 $n \mid m$，存在 $k$ 使得 $m = nk$，从而 $a^m = a^{nk} = (a^n)^k = e^k = e$。
   >
   >    必要性：对任意整数 $m$，若 $a^m = e$。根据整数的带余数除法，存在 $k$ 和 $0 \leq r < n$ 使得 $m = nk + r$，从而有：
   >    $$
   >    e = a^m = a^{nk+r} = a^{nk}a^r = ea^r = a^r
   >    $$
   >    由于 $|a| = n$，即 $n$ 是使得 $a^n = e$ 的最小正整数，因此必有 $r = 0$，即 $n \mid m$。
   >
   > 2. 设 $|a| = n$。由 $(a^{-1})^n = (a^n)^{-1} = e^{-1} = e$ 得 $a^{-1}$ 不是无限阶元。令 $|a^{-1}| = m$，则由 $(a^{-1})^n = e$ 得 $m \mid n$，即 $a$ 的逆元的阶是 $a$ 的阶的因子，而 $a$ 又是 $a^{-1}$ 的逆元，从而也有 $n \mid m$，从而 $n = m$
   >
   > 3. 对任意的 $k \in \mathbb{Z}$，若 $(a^m)^k = a^{mk} = e$，则 $n \mid mk$，显然 $m \mid mk$，因此 $mk$ 是 $n, m$ 的公倍数。这表明若 $|a^m| = d$，则 $dm$ 是 $m, n$ 的最小公倍数，即 $dm = [n, m]$。
   >
   >    由于 $[n, m](n, m) = nm$
   >
   >    从而 $dm(n, m) = nm$，即 $d = \frac{n}{(n, m)}$。
   >
   >    （这里直接用 $[a, b]$ 表示 $a$ 和 $b$ 的最小公倍数，$(a, b)$ 表示 $a$ 和 $b$ 的最大公因数。）

2. 有限群的元素的阶是群的阶的因子：如果 $G$ 是有限群，且 $|G| = m$，则 $\forall a \in G, |a| \mid m$

## 子群

### 子群的定义

1. 设 $G$ 是群，$H$ 是 $G$ 的子集，如果 $H$ 关于 $G$ 的运算也构成群，则称 $H$ 是 $G$ 的子群，记为 $H \leq G$。

   若 $H$ 是 $G$ 的子群，且 $H \neq G$，则称 $H$ 是 $G$ 的真子群。

2. 给定 $G$ 是群，$H \subseteq G$ 关于 $G$ 的运算构成群当且仅当：

   - $H$ 对 $G$ 的运算封闭；
   - $G$ 的单位元应属于 $H$；
   - 对任意 $a \in H$，$a^{-1} \in H$。

3. 显然 $H = \{e\}$ 是 $G$ 的子群，这里 $e$ 是 $G$ 的单位元，将 $\{e\}$ 和 $G$ 自己称为群 $G$ 的平凡子群，其他子群称为非平凡子群。

### 子群判定定理

1. 子群判定定理一：群 $G$ 的非空子集 $H$ 是 $G$ 的子群当且仅当：
   1. $\forall a \in H, a^{-1} \in H$
   2. $\forall a, b \in H, ab \in H$
2. 子群判定定理二：群 $G$ 的非空子集 $H$ 是 $G$ 的子群当且仅当 $\forall a, b \in H, ab^{-1} \in H$。

## 生成子群

### 生成子群的定义

1. 子群的交：$ G $ 是群，且 $ H \leq G, K \leq G $，则有：

   1. $ H \cap K \leq G $；  
   2. $ H \cup K \leq G $ 当且仅当 $ H \subseteq K $ 或 $ K \subseteq H $。

   > 1. 由 $e \in H \cap K$，知 $H \cap K$ 非空。任取 $a, b \in H \cap K$，即 $a, b \in H$ 且 $a, b \in K$，从而 $ab^{-1} \in H \cap K$，于是由子群判定定理二，$H \cap K$ 是子群。
   >
   > 2. 充分性显然，因为当 $H \subseteq K$ 或 $K \subseteq H$ 时，$H \cup K = K$ 或 $H \cup K = H$。
   >
   >    对于必要性，使用反证证明。
   >
   >    假设 $H \nsubseteq K$ 且 $K \nsubseteq H$，那么存在 $h, k$ 使得
   >    $$
   >    h \in H \land h \notin K \quad \text{和} \quad k \in K \land k \notin H
   >    $$
   >    从而有 $hk \notin H$，因为若 $hk \in H$，则由 $h^{-1} \in H$ 就有 $k = h^{-1}(hk) \in H$，与假设矛盾。同理可证 $hk \notin K$，从而 $hk \notin H \cup K$，这与 $H \cup K$ 是子群矛盾。
   >
   >    因此 $H \cup K$ 是子群，必有 $H \subseteq K$ 或 $K \subseteq H$。

2. 生成子群：$$\langle S\rangle =\bigcap \{H|S\subseteq H\land H\leq G\}$$

   * **==简单地说，群 $G$ 的一个子集的生成子群就是包含这个子集的最小的子群==**
   * 当 $S$ 只包含一个元素 $a$ 时，$<a> = \{a^r | r \in Z\}$，称为循环群

3. 设 $ G $ 是群，$ S $ 是 $ G $ 的非空子集，则，
   $$
   \langle S \rangle = \{ a_1^{l_1} a_2^{l_2} \cdots a_k^{l_k} \mid a_i \in S, l_i = \pm 1, k \in \mathbb{N} \}
   $$
   即 $\langle S \rangle$ 的任意元素可表示成有限个 $ S $ 的元素或其逆的乘积。


## 循环群

### 循环群的定义

1. 定义：设 $ G $ 是群，如果存在 $ a \in G $ 使得
   $$
   G = \langle a \rangle = \{a^k \mid k \in \mathbb{Z}\}
   $$
   则称 $ G $ 是循环群，并称 $ a $ 为 $ G $ 的一个生成元。

   * 当 $ G $ 是无限集时称为无限循环群，当 $ G $ 有 $ n $ 个元素时，称为 $ n $ 阶循环群。

### 循环群的性质

1. 性质：设 $ G $ 是群，$ e $ 是它的单位元

   1. $ \langle a^{-1} \rangle = \langle a \rangle $
   2. 若 $ G $ 是有限群，则 $ G = \langle a \rangle \Leftrightarrow |G| = |a| $
   3. 若 $ G $ 是无限循环群，则 $ G = \{e, a, a^{-1}, a^2, a^{-2}, \ldots, a^n, a^{-n}, \ldots\} $，且对任意的 $ k, l \in \mathbb{Z} $，$ a^k = a^l \Leftrightarrow k = l $
   4. 若 $ G $ 是 $ n $ 阶循环群，则 $ G = \{e, a, a^2, a^3, \ldots, a^{n-1}\} $，且对任意的 $ k, l \in \mathbb{Z} $，$ a^k = a^l \Leftrightarrow n \mid (k - l) $

### 循环群的例子

1. 整数加群 $\mathbb{Z}$ 是无限循环群

   * 生成元：1，-1，即 $\mathbb{Z} = \langle 1 \rangle = \langle -1 \rangle$

   * 1 和 -1 是 $\mathbb{Z}$ 的仅有的两个生成元

     > 因为对任意 $d \in \mathbb{Z}$，若 $d \neq \pm 1$，显然有 $1 \notin \langle d \rangle$，因此 1 和 -1 是 $\mathbb{Z}$ 的仅有的两个生成元。

2. 模 $m$ 加群 $\mathbb{Z}_m$ 是 $m$ 阶循环群

   * 生成元：1；即 $\mathbb{Z}_m = \langle 1 \rangle$

3. $U(5)$ 是 5 阶循环群

   * 生成元：2，3；即：$U(5) = \langle 2 \rangle = \langle 3 \rangle$

4. 当 $m$ 是素数时，$U(m)$ 是 $m-1$ 阶循环群

   > 证明这个需要不少数论知识，证明略

5. 当 $m$ 不是素数时，$U(m)$ 可能是循环群（例如 $U(9) = \{1, 2, 4, 5, 7, 8\} = \langle 2 \rangle$），也可能不是循环群（例如 $U(15) = \{1, 2, 4, 7, 8, 11, 13, 14\}$）

### 生成元

1. 设 $G = \langle a \rangle$ 是循环群，则

   1. 如果 $G$ 是无限循环群，则 $a$ 与 $a^{-1}$ 是 $G$ 的两个仅有的生成元；
   2. 如果 $G$ 是 $n$ 阶循环群，则 $G$ 恰有 $\phi(n)$ 个生成元，**==且 $a^r$ 是 $G$ 的生成元当且仅当 $(n, r) = 1$==**，这里 $\phi$ 是欧拉函数，$\phi(n)$ 是小于或等于 $n$ 且与 $n$ 互素的正整数个数。==**（生成元判定方式）**==

   > 证明：
   >
   > 1. 显然，$a$ 与 $a^{-1}$ 都是 $G$ 的生成元。若 $b = a^k$ 也是 $G$ 的生成元，则存在 $n \in \mathbb{Z}$ 使得 $(a^k)^n = a^{kn} = a$，从而由 $G$ 是无限循环群有 $kn = 1$，于是 $k = \pm 1$，这表明 $a$ 与 $a^{-1}$ 是 $G$ 的两个仅有的生成元。
   >
   > 2. 由元素的阶的性质有，$|a^r| = \frac{n}{(n, r)}$，从而
   >    $$
   >    a^r \text{ 是 } G \text{ 的生成元 } \iff |a^r| = n \iff \frac{n}{(n, r)} = n \iff (n, r) = 1
   >    $$
   >    从而由欧拉函数的定义知 $G$ 的生成元个数恰好为 $\phi(n)$

### 循环群的子群

1. 循环群的任意子群都是循环群

   > 证明：
   >
   > 设 $G = \langle a \rangle$ 是循环群，$H$ 是 $G$ 的一个子群。如果 $H = \{e\}$，显然 $H = \langle e \rangle$ 是循环群。如果 $H \neq \{e\}$，则 $H$ 必含有某个 $a^k, k \neq 0$，进而 $H$ 也含有 $a^{-k}$。从而 $H$ 必含有 $a$ 的某些正整数幂。设 $m$ 是使得 $a^m \in H$ 的最小正整数，下面证明 $H = \langle a^m \rangle$。
   >
   > 对任意的 $a^l \in H, l \in \mathbb{Z}$，由带余除法知存在 $q, r \in \mathbb{Z}, 0 \leq r < m$ 使得 $l = qm + r$，于是
   > $$
   > a^r = a^{l - mq} = a^l (a^m)^{-q} \in H
   > $$
   > 因 $r < m$，从而由 $m$ 的选取知 $r = 0$，这就得到
   > $$
   > a^l = (a^m)^q \in \langle a^m \rangle
   > $$
   > 这表明 $H \subseteq \langle a^m \rangle$，又显然有 $\langle a^m \rangle = \{(a^m)^k \mid k \in \mathbb{Z}\} \subseteq H$，因此 $H = \langle a^m \rangle$。

2. 设 $ G = \langle a \rangle $ 是 $ n $ 阶循环群，$ r $ 是任意整数，若 $ (n, r) = d $，则 $ \langle a^r \rangle = \langle a^d \rangle $

   > 证明：由于 $G = \langle a \rangle$ 是 $n$ 阶循环群，则有 $|a| = n$。所以
   > $$
   > |a^r| = \frac{n}{(n, r)} = \frac{n}{d}, \ |a^d| = \frac{n}{(n, d)} = \frac{n}{d}
   > $$
   > 因此 $|\langle a^r \rangle| = |\langle a^d \rangle|$。
   >
   > 另一方面，对任意的 $k \in \mathbb{Z}$，由于 $d = (n, r)$，因此 $d$ 是 $kr$ 的因子，从而
   > $$
   > a^{kr} = a^{\frac{kr}{d}} \in \langle a^d \rangle
   > $$
   > 即有 $\langle a^r \rangle \subseteq \langle a^d \rangle$，综合 $|\langle a^r \rangle| = |\langle a^d \rangle|$ 就有 $\langle a^r \rangle = \langle a^d \rangle$。

3. **==（求子群）==**：设 $ G = \langle a \rangle $ 是循环群，则：

   1. 如果 $ G $ 是无限循环群，则 $ G $ 的全部子群是：$ \{ \langle a^d \rangle \mid d = 0, 1, 2, \ldots \} $，且除 $ H = \{ e \} = \langle a^0 \rangle $ 之外，$ G $ 的子群都是无限循环群。
   2. 如果 $ G $ 是 $ n $ 阶有限循环群，则 $ G $ 的全部子群是：$ \{ \langle a^d \rangle \mid d \text{ 是 } n \text{ 的正因子} \} $
   
   > 证明：
   >
   > 1) 若 $G$ 是无限循环群，则对 $G$ 的任意子群 $H$，若 $H \neq \{e\}$ 根据上述定理的证明，必存在 $m$ 使得 $H = \langle a^m \rangle$，其中 $a^m$ 是 $H$ 中包含的 $a$ 的最小正方幂元。若 $|H| = t$，则 $|a^m| = |H| = t$，从而 $a^{mt} = e$，这与 $|a| = |G|$ 是无限阶元矛盾。因此 $G$ 的任意子群都是无限循环群。
   >
   >    进一步，对于任意的自然数 $t \neq d$，不妨假设 $0 < t < d$，则
   >    $$
   >    a^t \notin \langle a^d \rangle = \{a^{kd} \mid k \in \mathbb{Z}\}
   >    $$
   >    因此对任意的 $t \neq d$，$\langle a^t \rangle \neq \langle a^d \rangle$，这表明 $G$ 的全部子群是
   >    $$
   >    \{\langle a^d \rangle \mid d = 0, 1, 2, \cdots \}
   >    $$
   >
   > 2) 若 $G$ 是 $n$ 阶循环群，若 $H$ 是 $G$ 的子群，根据上面定理的证明有 $H = \langle a^m \rangle$，其中 $a^m$ 是 $H$ 中包含的 $a$ 的最小正方幂元。根据上面的推论，总存在 $n$ 的正因子 $d = (n, m)$ 使得 $H = \langle a^m \rangle = \langle a^d \rangle$。
   >
   >    另一方面，对于 $n$ 的每个正因子 $d$，显然 $H = \langle a^{d} \rangle$ 是 $G$ 的 $\frac{n}{d}$ 阶子群。若 $H' = \langle a^m \rangle$ 也是 $G$ 的 $\frac{n}{d}$ 阶子群，其中 $a^m$ 是 $H'$ 中包含的 $a$ 的最小正方幂元。于是
   >    $$
   >    \frac{n}{d} = |H'| = |a^m| = \frac{n}{(n, m)}
   >    $$
   >    即 $(n, m) = d$，从而由上面的推论，有 $H' = \langle a^m \rangle = \langle a^{d} \rangle = H$，这表明 $G$ 恰好有一个 $\frac{n}{d}$ 阶子群。综合起来则表明 $G$ 的全部子群是
   >    $$
   >    \{\langle a^d \rangle \mid d \text{ 是 } n \text{ 的正因子}\}
   >    $$

## 置换群

### 置换群的定义

1. $n$​ 元置换：设 $ S = \{1, 2, \ldots, n\} $，$ S $ 上的任何双射函数 $ \sigma: S \to S $ 称为 $ S $ 上的一个 $ n $ 元置换。一般将 $ n $ 元置换 $ \sigma $ 记为：
   $$
   \sigma = \begin{pmatrix}
       1 & 2 & \cdots & n \\
       \sigma(1) & \sigma(2) & \cdots & \sigma(n)
   \end{pmatrix}
   $$

   * 置换的复合：设 $ \sigma, \tau $ 都是 $ S $ 上的 $ n $ 元置换，则 $ \sigma $ 和 $ \tau $ 作为函数的复合 $ \sigma \circ \tau $ 也是 $ n $ 元置换，称为 $ \sigma $ 与 $ \tau $ 的乘积，记为 $ \sigma \tau $。
     $$
     \sigma \tau(i)=\sigma(\tau(i))
     $$

2. 对称群：对 $ S = \{1, 2, \cdots, n\} $，$ S $ 上的==**所有**== $ n $ 元置换关于置换乘法构成群，这个群称为 $ n $ 元**对称群**，并记为 $ S_n $

   * 运算：置换乘法

   * 单位元：恒等置换
     $$
     e = \begin{pmatrix}
         1 & 2 & \cdots & n \\
         1 & 2 & \cdots & n
     \end{pmatrix}
     $$

   * 逆置换：
     $$
     \sigma^{-1} = \begin{pmatrix}
         \sigma(1) & \sigma(2) & \cdots & \sigma(n) \\
         1 & 2 & \cdots & n
     \end{pmatrix}
     $$
     

3. 置换群：$ S_n $ 的任意子群都称作 $ n $ 元**置换群**

### 轮换、对换

1. 轮换：设 $\sigma$ 是 $S = \{1, 2, \cdots, n\}$ 上的 $n$ 元置换。若：
   $$
   \sigma = \begin{pmatrix}
       i_1 & i_2 & \cdots & i_k \\
       i_2 & i_3 & \cdots & i_1
   \end{pmatrix}
   $$
   其中，==$k \le n$==，且其他元素不变，则称 $\sigma$ 为 $S$ 上的 $k$ 阶轮换，记作 $\sigma = (i_1 ~ i_2 ~ \cdots ~ i_k)$。

2. 对换：2阶轮换也称作对换。

   * 1阶轮换 $(1)$ 就是恒等置换

### 置换、轮换、对换之间的关系

1. 不相交的轮换：设 $\sigma = (i_1\; i_2 \;\cdots\; i_r)$ 和 $\tau = (j_1\; j_2 \;\cdots\; j_s)$ 是两个轮换，如果 $i_k \neq j_l$，则称 $\sigma$ 和 $\tau$ 是两个不相交的轮换。
2. 任意两个不相交轮换的乘积可交换
   * 符号语言：若 $\sigma$ 和 $\tau$ 是两个不相交的轮换，则 $\sigma \tau = \tau \sigma$

****

置换 $\leftrightarrow$ 不相交轮换 $\leftrightarrow$ 对换

1. 每个置换都可表示为一些不相交轮换的乘积。

   * 置换的轮换表示式是惟一的：是指在不考虑表示式中轮换的次序的情况下，该表示式惟一。

2. 任意轮换都可表示成对换的乘积：

   设 $ S = \{1, 2, \cdots, n\} $，$ \sigma = (i_1 \ i_2 \cdots \cdots \ i_k) $ 是 $ S $ 上的 $ k $ 阶轮换，则
   $$
   \sigma = (i_1 \ i_2)(i_2 \ i_3) \cdots (i_{k-1} \ i_k)
   $$

3. 注意：

   1. 置换 $\rightarrow$ 轮换：轮换不相交，表达式惟一（在不考虑次序的情况下）

      轮换 $\rightarrow$ 对换：对换允许相交，表达式不惟一

   2. ==$ (i_1 \ i_2 \ i_3 \ \cdots \ i_k) $ 也等于 $ (i_1 \ i_k)(i_1 \ i_{k-1}) \cdots (i_1 \ i_2) $==

### 置换 $\rightarrow$ 对换的奇偶性，交错群

1. 一个置换表为对换的乘积，所用的对换个数的奇偶性是惟一的。

2. 偶置换：可表示成偶数个对换的乘积的置换称为偶置换

   奇置换：可表示成奇数个对换的乘积的置换称为奇置换

3. 偶置换 $\times$ 偶置换 = 偶置换

   奇置换 $\times$ 奇置换 = 偶置换

   偶置换 $\times$ 奇置换 = 奇置换

4. 置换的逆不影响置换的奇偶性：

   偶置换的逆 = 偶置换

   奇置换的逆 = 奇置换

5. |奇置换| = |偶置换|：当 $n > 1$ 时，在全体 $n$ 元置换中，奇置换与偶置换各有 $\frac{n!}{2}$ 个

6. 交错群：在 $ n $ 元对称群 $ S_n $ 中，全体偶置换构成 $ S_n $ 的子群称这个子群称为 $ n $ 元交错群。

## 子群的陪集

### 群子集的运算

1. 子集的乘积：$ A $ 和 $ B $ 是群 $ G $ 的两个非空**子集**，称集合 $ AB = \{ab | a \in A, b \in B\} $ 为群的 $ A $ 与 $ B $ 的乘积

   * 如果 $ g \in G $ 为群 $ G $ 的一个元素，$ A = \{g\} $，则 $ AB $ 和 $ BA $ 分别简记为 $ gB = \{gb | b \in B\} $ 和 $ Bg = \{bg | b \in B\} $

   > - 当 $G$ 是交换群时，对 $G$ 的任意子集 $A, B$，有 $AB = BA$，但对于非交换群，一般没有 $AB = BA$。
   > - 注意，即使有 $AB = BA$，也不意味着对任意 $a \in A, b \in B$ 有 $ab = ba$，正确的结论应该是：对任意 $a \in A, b \in B$，存在 $a' \in A, b' \in B$ 使得 $ab = b'a'$。

2. 群子集运算的性质：

   设 $A, B, C$ 是群 $G$ 的非空子集，$g$ 是群 $G$ 的一个元素，则：

   - 群的子集运算满足结合律：$A(BC) = (AB)C$;
   - 若 $gA = gB$ 或 $Ag = Bg$，则 $A = B$;
   - 若 $H$ 是群 $G$ 的子群，则 $HH = H$。
   - 如果 $A, B$ 是群 $G$ 的两个子群，则 $AB$ 也是群 $G$ 的子群当且仅当 $AB = BA$。

   > 证明：
   >
   > 4. 必要性：
   >
   >    若 $AB$ 也是 $G$ 的子群，则对任意的 $ab \in AB$，其中 $a \in A, b \in B$，因为 $AB$ 是子群，从而 $(ab)^{-1} \in AB$，因而存在 $a_1 \in A, b_1 \in B$ 使得 $b_1 = (ab)^{-1}$，从而
   >    $$
   >    ab = (a_1b_1)^{-1} = b_1^{-1}a_1^{-1} \in BA
   >    $$
   >    其中 $b_1^{-1}a_1^{-1} \in BA$ 是由 $A, B$ 是子群，从而 $b^{-1} \in B, a^{-1} \in A$。这就得到了 $AB \subseteq BA$。
   >
   >    反之，对任意的 $ba \in BA$，其中 $b \in B, a \in A$，则 $(ba)^{-1} = a^{-1}b^{-1} \in AB$，于是
   >    $$
   >    ba = (a^{-1}b^{-1})^{-1} \in AB
   >    $$
   >    这就表明 $BA \subseteq AB$，综合起来就有 $AB = BA$。
   >
   >    充分性：
   >
   >    对任意的 $a_1b_1, a_2b_2 \in AB$，其中 $a_1, a_2 \in A, b_1, b_2 \in B$，由于 $AB = BA$，从而
   >    $$
   >    a_1b_1(a_2b_2)^{-1} = a_1b_1b_2^{-1}a_2^{-1} = a_1(b_1b_2^{-1})a_2^{-1} \in ABA = A(BA) = A(AB) = AB
   >    $$
   >    因而由子群判定定理二得到 $AB$ 是 $G$ 的子群。

### 子群陪集的定义

1. $G$ 是群，$H$ 是 $G$ 的子群：

   对任意 $a \in G$，群 $G$ 的子集 $aH = \{ah \mid h \in H\}$ 与 $Ha = \{ha \mid h \in H\}$，分别称为 $H$ 在 $G$ 中的**左陪集**和**右陪集**

### 子群陪集的性质

1. 设 $H$ 是群 $G$ 的子群，对任意的 $a \in G$:

   1. $a \in Ha$;
   2. $Ha = H$ 的充分必要条件是 $a \in H$;
   3. $Ha$ 是 $G$ 的子群的充分必要条件是 $a \in H$。

   > 证明：
   >
   > 1. 因为 $e \in H$，所以 $a = ea \in Ha$。
   >
   > 2. 若 $Ha = H$，则因为 $a \in Ha$，从而 $a \in H$。
   >
   >    反之，若 $a \in H$，则对任意 $ha \in Ha$，由于 $H$ 对群运算封闭，则也有 $ha \in H$，从而有 $Ha \subseteq H$；而这时对任意 $h \in H$，由 $a \in H$ 有 $a^{-1} \in H$，从而 $ha^{-1} \in H$，从而有 $h = ha^{-1}a \in Ha$，即有 $H \subseteq Ha$。综合起来就有 $Ha = H$。
   >
   > 3. 若 $Ha$ 为子群，所以 $e \in Ha$，从而存在 $h \in H$ 使得 $e = ha$，从而 $a = h^{-1}e = h^{-1} \in H$。另一方面，若 $a \in H$，则 $Ha = H$ 是子群。

2. 设 $H$ 是群 $G$ 的子群，则对任意的 $a, b \in G$ 有
   $$
   a \in Hb \iff ab^{-1} \in H \iff Ha = Hb
   $$

   > 证明
   >
   > 1. 对于 $a \in Hb \Longrightarrow ab^{-1} \in H$：
   >
   >    若 $a \in Hb$，即存在 $h \in H$ 使得 $a = hb$，从而 $ab^{-1} = hb \in H$。
   >
   > 2. 对于 $ab^{-1} \in H \Longrightarrow Ha = Hb$：
   >
   >    对于任意的 $ha \in Ha$，这里 $h \in H$。由于 $ab^{-1} \in H$，因此 $hab^{-1} \in H$，从而
   >    $$
   >    ha = hab^{-1}b \in Hb
   >    $$
   >    这表明 $Ha \subseteq Hb$。
   >
   >    类似地，对于任意的 $hb \in Hb$，这里 $h \in H$。由于 $ab^{-1} \in H$，由于 $H$ 是子群，则有
   >    $$
   >    ba^{-1} = (ab^{-1})^{-1} \in H
   >    $$
   >    因此 $ba^{-1} = hba^{-1}a \in Ha$，这表明 $Hb \subseteq Ha$。
   >
   >    综合起来就有 $Ha = Hb$。
   >
   > 3. 对于 $Ha = Hb \Longrightarrow a \in Hb$：
   >
   >    若 $Ha = Hb$，则由 $a \in Ha$ 可得 $a \in Hb$。

3. 设 $H$ 是群 $G$ 的子群，在 $G$ 上定义二元关系 $R \subseteq G \times G$：
   $$
   \forall a, b \in G, \quad a \ R \ b \iff ab^{-1} \in H
   $$
   则 $R$ 是 $G$ 上的等价关系，且 $[a]_R = Ha$。

   > 证明：
   >
   > 上面已经证明了 $ab^{-1} \in H \iff Ha = Hb$，因此 $a \ R \ b \iff Ha = Hb$。从而 $R$ 确实是自反、对称和传递的（详细过程略），即 $R$ 是等价关系。
   >
   > 对任意 $b \in G$，我们有：
   > $$
   > b \in Ha \iff Hb = Ha \iff b \ R \ a \iff b \in [a]_R
   > $$
   > 这就表明 $Ha = [a]_R$

4. 设 $H \leq G$，则

   1. $\forall a, b \in G$，$Ha = Hb$ 或 $Ha \cap Hb = \varnothing$；
   2. $\bigcup \{Ha \mid a \in G\} = G$。

5. 左陪集性质汇总：设 $H$ 是群 $G$ 的子群，则：

   1. $\forall a \in G$，$a \in aH$；
   2. $\forall a \in G$，$aH = H$ 的充分必要条件是 $a \in H$；
   3. $\forall a \in G$，$aH$ 是 $G$ 的子群的充分必要条件是 $a \in H$；
   4. $\forall a, b \in G$，$a \in bH \iff b^{-1}a \in H \iff aH = bH$；
   5. 定义关系 $R \subseteq G \times G$，$\forall a, b \in G$，$a \ R \ b \iff aH = bH$，则 $R$ 是等价关系，等价类 $[a]_R = aH$。

### 拉格朗日定理

1. 设 $H$ 是群 $G$ 的子群，则对任意的 $a \in G$，$|Ha| = |H| = |aH|$，即这三个集合等势。

   > 证明：定义 $\varphi: H \to Ha$ 为 $\forall h \in H$，$\varphi(h) = ha \in Ha$，
   >
   > 由群的消去律我们有：$\forall h_1, h_2 \in H$
   > $$
   > \varphi(h_1) = \varphi(h_2) \Rightarrow h_1a = h_2a \Rightarrow h_1 = h_2
   > $$
   > 因此 $\varphi$ 是单函数；
   >
   > 另一方面由 $Ha$ 的定义，任意 $b \in Ha$ 都必然存在 $h \in H$ 使得 $b = ha = \varphi(a)$，因此 $\varphi$ 也是满函数，从而 $h$ 是双函数，即 $|Ha| = |H|$。
   >
   > 类似定义 $\varphi': H \to aH$ 为 $\forall h \in H$，$\varphi'(h) = ah \in aH$，不难证明 $|aH| = |H|$。

2. 左/右陪集的集合：设 $G$ 是群，$H$ 是 $G$ 的子群，记 $G/H = \{gH \mid g \in G\}$ 和 $H\backslash G = \{Hg \mid g \in G\}$ 分别是 $H$ 的所有左陪集和所有右陪集构成的集合

3. 设 $H$ 是 $G$ 的子群，则函数 $\varphi: H\backslash G \rightarrow G/H, \forall a \in G, \varphi(Ha) = a^{-1}H$，是 $G/H$ 到 $H\backslash G$ 的双函数。

   > 证明：由于对 $a, b \in G, a \neq b$ 但可能 $Ha = Hb$，因此我们必须证明 $\varphi$ 的定义是合适的，即 $\forall a, b \in G, Ha = Hb$ 蕴含 $\varphi(Ha) = \varphi(Hb)$，这可验证如下：
   > $$
   > Ha = Hb \Leftrightarrow ab^{-1} \in H \Leftrightarrow (ab^{-1})^{-1} = (b^{-1})^{-1}a^{-1} \in H \Leftrightarrow b^{-1}H = a^{-1}H
   > $$
   > 上述也表明 $\varphi$ 是单函数。
   >
   > 而对于任意的 $Hb \in H\backslash G$，显然有 $b^{-1}H \in G/H$ 使得
   > $$
   > \varphi(b^{-1}H) = H(b^{-1})^{-1} = Hb
   > $$
   > 这表明 $\varphi$ 也是满函数，从而 $\varphi$ 是双函数。

4. 指标：设 $H$ 是群 $G$ 的子群。称子群 $H$ 在群 $G$ 中的左陪集或右陪集的个数（有限或无限）为 $H$ 在 $G$ 中的指标(index)，记为 $[G: H]$

5. 拉格朗日定理：设 $G$ 是有限群，$H$ 是 $G$ 的子群，则
   $$
   |G| = |H|[G: H]
   $$
   即有限群 $G$ 的阶$|G|$ 等于子群 $H$ 的阶$|H|$ 乘以群 $H$ 在 $G$ 中的指标 $[G: H]$。
   
   > 证明：设 $[G: H] = r$，则子群 $H$ 有 $r$ 个不同的右陪集，设为 $Ha_1, Ha_2, \cdots, Ha_r$。由于 $G = \bigcup \{Ha \mid a \in G\}$，且对任意的 $a, b \in G$，$Ha = Hb$ 或者 $Ha \cap Hb = \varnothing$，因此：
   > $$
   > G = Ha_1 \cup Ha_2 \cup \cdots \cup Ha_r \qquad |G| = |Ha_1| + |Ha_2| + \cdots + |Ha_r|
   > $$
   > 而对任意的 $a \in G$，$|Ha| = |H|$，因此 $|G| = r|H| = |H|[G: H]$。
   
6. 设 $G$ 是 $n$ 阶有限群，单位元是 $e$，则对 $G$ 的任意元素 $a$，$a$ 的阶 $|a|$ 是 $n$ 的因子，且 $a^n = e$。

   > 证明：对任意的 $a \in G$，$\langle a \rangle$ 是 $G$ 的子群，因此由拉格朗日定理 $|\langle a \rangle|$ 是 $n$ 的因子。但另一方面，若 $|a| = r$，则因 $\langle a \rangle$ 是 $a$ 生成的子群，于是
   > $$
   > \langle a \rangle = \{a^0 = e, a^1, \cdots, a^{r-1}\}
   > $$
   > 即 $|\langle a \rangle| = |a| = r$，从而 $|a|$ 是群 $G$ 的阶 $n$ 的因子，进而由定理 1.6 有 $a^n = e$，因为对任意的 $m \in \mathbb{Z}$，$a^m = e$ 当且仅当 $r \mid m$。

7. 费马小定理：设 $p$ 是素数，$a$ 是与 $p$ 互素的整数，则有 $a^{p-1} \equiv 1 (\mod p)$。

   > 证明：因为在群 $U(p)$，即群 $\mathbb{Z}_p^*$ 中，由于 $a$ 与 $p$ 互素，$a$（准确地说，$a$ 整除 $p$ 的余数）属于 $\mathbb{Z}_p^*$，而 $\mathbb{Z}_p^*$ 的阶是 $p-1$，因此 $a^{p-1}$ 等于单位元 1，对于 $U(p)$ 的模 $p$ 乘运算而言，就是 $a^{p-1} \equiv 1 (\mod p)$。

## 正规子群

### 正规子群的定义

1. 正规子群：设 $H$ 是群 $G$ 的子群，如果 $\forall a \in G$ 都有 $Ha = aH$，则称 $H$ 是 $G$ 的正规子群或不变子群，记作 $H \trianglelefteq G$

   > 条件 $Ha = aH$ 仅表示两个集合 $Ha$ 与 $aH$ 相等。不能错误地认为，由 $Ha = aH$ 可推出对 $H$ 的任意元素 $h$ 有 $ha = ah$。
   >
   > 正确的理解是：对任意 $h \in H$，存在 $h' \in H$ 使得 $ha = ah'$

2. 单群：群 $G$ 的单位元子群 $\{e\}$ 和群 $G$ 本身都是 $G$ 的正规子群。这两个正规子群称为 $G$ 的平凡正规子群。如果 $G$ 只有平凡正规子群，且 $G \neq \{e\}$，则称 $G$ 为单群。

### 正规子群的例子

1. 交换群 $G$ 的任意子群都是 $G$ 的正规子群
2. 设 $H, K$ 都是 $G$ 的子群，若 $H$ 是 $G$ 的正规子群，且 $H \subseteq K$，则 $H$ 也是 $K$ 的正规子群。  
3. 设 $G$ 是群，$H$ 是 $G$ 的正规子群，$K$ 是 $H$ 的正规子群，但 $K$ 不一定是 $G$ 的正规子群


### 正规子群的判定

1. 设 $G$ 是群，$N$ 是 $G$ 的子群，则下列四个条件等价：

   1) $N$ 是 $G$ 的正规子群，即 $\forall a \in G$，$aN = Na$;

   2) $\forall a \in G$，有 $aNa^{-1} = N$;

   3) $\forall a \in G$，有 $aNa^{-1} \subseteq N$;

   4) $\forall a \in G$，$\forall n \in N$，有 $ana^{-1} \in N$

   > 1. (1) ⇒ (2)：
   >
   >    因为 $N \trianglelefteq G$，所以对任意的 $a \in G$，有 $Na = aN$，从而
   >    $$
   >    aNa^{-1} = (Na)a^{-1} = N(aa^{-1}) = N
   >    $$
   >
   > 2. (2) ⇒ (3)：
   >
   >    显然 $aNa^{-1} = N$ 蕴含 $aNa^{-1} \subseteq N$。
   >
   > 3. (3) ⇒ (4)：
   >
   >    显然 $aNa^{-1} \subseteq N$ 蕴含 $\forall a \in G, n \in N$ 有 $ana^{-1} \in N$。
   >
   > 4. (4) ⇒ (1)：
   >
   >    若对任意的 $a \in G, n \in N$ 有 $ana^{-1} \in N$，从而
   >    $$
   >    an = (ana^{-1})a \in Na
   >    $$
   >    这表明 $aN \subseteq Na$，类似地，对任意的 $a \in G, n \in N$ 有 $a^{-1}n(a^{-1})^{-1} \in N$
   >
   >    从而
   >    $$
   >    na = a(a^{-1})na \in aN
   >    $$
   >    这表明 $Na \subseteq aN$，综合起来就有 $Na = aN$，即 $N$ 是正规子群。

### 正规子群的性质

1. 设 $G$ 是群，$H, K$ 是 $G$ 的正规子群，则 $H \cap K$ 和 $HK$ 也都是 $G$ 的正规子群

   > 证明：
   >
   > 1) 对于子群的交，首先由子群判定定理，不难得到当 $H$ 和 $K$ 是子群时，$H \cap K$ 也是子群。对任意 $a \in G, h \in H \cap K$，由 $H$ 和 $K$ 是正规子群有 $aha^{-1} \in H$ 且 $aha^{-1} \in K$，从而 $aha^{-1} \in H \cap K$，因此 $H \cap K$ 也是正规子群。
   >
   > 2) 对于 $HK$，首先对任意 $h_1k_1, h_2k_2 \in HK$，$h_1k_1(h_2k_2)^{-1} = h_1k_1k_2^{-1}h_2^{-1}$，由 $K$ 是子群，有 $k_1k_2^{-1} \in K$，即存在 $k \in K$ 使得 $k_1k_2^{-1} = k \in K$，而 $K$ 是正规子群，$h_1K = Kh_1$，所以存在 $k' \in K$ 使得 $h_1k = k'h_1$，因此 $h_1k_1(h_2k_2)^{-1} = k'h_1h_2^{-1}$，由于 $H$ 是子群，因此 $h_1h_2^{-1} \in H$，即存在 $h \in H$ 使得 $h = h_1h_2^{-1} \in H$，最后，由 $K$ 是正规子群，所以 $hK = Kh$，从而存在 $k''$ 使得 $k'h = hk'' \in HK$，总之有 $h_1k_1(h_2k_2)^{-1} \in HK$，因此 $HK$ 是 $G$ 的子群。
   >
   >    进一步，对任意 $a \in G$，$hk \in HK$，由 $H$ 是正规子群，存在 $h' \in H$，使得 $ah = h'a$，从而有 $ahka^{-1} = h'aka^{-1}$，而 $K$ 是正规子群，所以 $aka^{-1} \in K$，所以 $ahka^{-1} = h'aka^{-1} \in HK$，从而 $HK$ 也是正规子群。

## 商群

### 商群的定义

对群 $G$ 的正规子群 $N$，不必区分左陪集 $aN$ 和右陪集 $Na$，直接称 $aN$ 或 $Na$ 为陪集。

1. 商群的运算：用 $G/N$ 表示它的所有陪集组成的集合，即 $G/N = \{Na | a \in G\}$，可在 $G/N$ 上定义运算 $\circ$ 使得 $G/N$ 也构成群：
   $$
   \forall Na, Nb, Na \circ Nb = Nab
   $$

   > 证明：由于运算 $\circ$ 是根据陪集的代表（例如陪集 $Na$ 的代表是 $a$）定义的，因此也要验证运算 $\circ$ 的定义是合适的，即：若 $Na = Na'$，$Nb = Nb'$ 时，需要有 $Nab = Na'b'$
   >
   > $Na'b' = (Na')b' = (aN)b' = a(Nb') = a(Nb) = (aN)b = (Na)b = Nab$

2. 商群的定义：设 $G$ 为群，$H$ 是 $G$ 的正规子群。$H$ 的所有陪集 $G/H$ 关于上述运算 $\circ$ 构成的群称为群 $G$ 关于子群 $H$ 的商群，仍记作 $G/H$。

   > 证明：我们验证 $\circ$ 满足结合律，有单位元及每个陪集有逆元
   >
   > 1) $\circ$ 满足结合律：
   >
   >    对任意的 $a, b, c \in G$，有：
   >    $$
   >    (Ha \circ Hb) \circ Hc = (Hab) \circ Hc = H(ab)c = Ha(bc) = Ha \circ Hbc = Ha \circ (Hb \circ Hc)
   >    $$
   >    所以结合律成立。
   >
   > 2) 对每个 $a \in G$，有：
   >    $$
   >    He \circ Ha = H(ea) = Ha \qquad Ha \circ He = H(ae) = Ha
   >    $$
   >    所以 $He = H$ 是 $G/H$ 的单位元。
   >
   > 3) 对任意的 $Ha \in G/H$，有 $Ha^{-1} \in G/H$，且
   >    $$
   >    Ha^{-1} \circ Ha = H(a^{-1}a) = He = H(aa^{-1}) = Ha \circ Ha^{-1}
   >    $$
   >    因此 $G/H$ 的每个元素 $Ha$ 都有逆元 $Ha^{-1} \in G$。

### 商群的性质

1. 设 $G$ 是交换群，$H$ 是 $G$ 的子群，则商群 $G/H$ 也是交换群。

   >  显然，因为对任意 $a, b \in G$，$Ha \circ Hb = Hab = Hba = Hb \circ Ha$。

2. 有限群 $G$ 的商群的阶是群 $G$ 的阶的因子。

   >  显然，因为群 $G$ 的商群的阶就是群 $G$ 的正规子群的陪集个数，根据拉格朗日定理，有限群子群陪集个数是群的阶的因子。

## 群同态和同构

### 同态和同构的定义

1. 设 $G$ 与 $G'$ 是两个群，函数 $\varphi: G \rightarrow G'$ 如果满足：
   $$
   \forall a, b \in G, \varphi(ab) = \varphi(a)\varphi(b)
   $$
   则 $\varphi$ 是群 $G$ 到 $G'$ 的**同态**。如果 $G = G'$，则称 $\varphi$ 为**自同态**

   - 如果同态 $\varphi: G \rightarrow G'$ 是满函数，则称为**满同态**，并称 $G$ 与 $G'$ 同态，记为 $\varphi: G \sim G'$。
   - 如果同态 $\varphi: G \rightarrow G'$ 是单函数，则称为**单同态**。
   - 如果同态 $\varphi: G \rightarrow G'$ 是双函数，则称为**同构**，并称群 $G$ 与 $G'$ 同构，记为 $\varphi: G \cong G'$。

   > $\varphi(a)\varphi(b)$ 是 $G'$ 中的运算，而 $ab$ 是 $G$ 中的运算

2. 给定群同态 $\varphi: G \rightarrow G'$，则

   1. 群同态保持单位元：若 $e$ 是 $G$ 的单位元，则 $\varphi(e)$ 是 $G'$ 的单位元；
   2. 群同态与求逆元操作交换；$\forall a \in G$，$(\varphi(a))^{-1} = \varphi(a^{-1})$。
   
   >   证明：
   >
   > 1) 设 $G'$ 的单位元 $e'$，则
   >   $$
   >      \varphi(e)\varphi(e) = \varphi(ee) = \varphi(e) = \varphi(e)e'
   >   $$
   >      从而由群的运算满足消去律得 $\varphi(e) = e'$。
   >
   > 2) 对任意的 $a \in G$，
   >   $$
   >    \varphi(a^{-1})\varphi(a) = \varphi(a^{-1}a) = \varphi(e) = e' \\
   >    \varphi(a)\varphi(a^{-1}) = \varphi(aa^{-1}) = \varphi(e) = e'
   >   $$
   >      这就表明在群 $G'$ 中，$\varphi(a)$ 的逆元是 $\varphi(a^{-1})$，即 $(\varphi(a))^{-1} = \varphi(a^{-1})$。

### 群同态的例子

1. 设 $G, G'$ 是群，$e'$ 是 $G'$ 的单位元，函数 $\varphi: G \rightarrow G'$，$\forall a \in G, \varphi(a) = e'$，是同态，称为 $G$ 到 $G'$ 的零同态。

2. 对于整数加群 $(\mathbb{Z},+)$ 和模 $n$ 加群 $(\mathbb{Z}_n, \oplus_n)$，函数 $\varphi: \mathbb{Z} \rightarrow \mathbb{Z}_n$，$\forall z \in \mathbb{Z}, \varphi(z) = z \mod n$，是满同态：$\forall z_1, z_2 \in \mathbb{Z}$，
   $$
   \varphi(z_1 + z_2) = (z_1 + z_2) \mod n = (z_1 \mod n) \oplus_n (z_2 \mod n) = \varphi(z_1) \oplus_n \varphi(z_2)
   $$

3. 对于实数加群 $(\mathbb{R},+)$ 和非零实数集关于乘法构成的群 $(\mathbb{R}^*, \cdot)$，固定某实数 $a \in \mathbb{R} (a \neq 0, 1)$，定义 $\varphi: \mathbb{R} \rightarrow \mathbb{R}^*$，$\forall r \in \mathbb{R}, \varphi(r) = a^r$，是单同态：$\forall r, r' \in \mathbb{R}$，
   $$
   \varphi(r + r') = a^{r+r'} = a^r \cdot a^{r'} = \varphi(r) \cdot \varphi(r')
   $$

4. 模 $n$ 加群 $(\mathbb{Z}_n, \oplus_n)$ 恰好有 $n$ 个自同态。这 $n$ 个自同态分别是
   $$
   \forall p = 0, \cdots, n-1, \varphi_p: \mathbb{Z}_n \rightarrow \mathbb{Z}_n, \quad \forall z \in \mathbb{Z}_n, \quad \varphi_p(z) = (pz) \mod n = p \otimes_n z
   $$

   > 可验证 $\varphi_p$ 确实是同态：对任意 $x, y \in \mathbb{Z}_n$,
   > $$
   > \varphi_p(x \oplus_n y) = p \otimes_n (x \oplus_n y) = (px + py) \mod n \\
   > \varphi_p(x) \oplus_n \varphi_p(y) = (p \otimes_n x) \oplus_n (p \otimes_n y) = (px + py) \mod n
   > $$
   > 而且，对模 $n$ 加群的每个自同态 $\varphi: \mathbb{Z}_n \rightarrow \mathbb{Z}_n$，若 $\varphi(1) = p$，则对任意 $z \in \mathbb{Z}_n$，由 $z = \underbrace{1 \oplus_n \cdots \oplus_n 1}_{z \text{ 个 } 1}$ 得
   > $$
   > \varphi(z) = \varphi(\underbrace{1 \oplus_n \cdots \oplus_n 1}_{z \text{ 个 } 1}) = \varphi(1) \oplus_n \cdots \oplus_n \varphi(1) = p \oplus_n \cdots \oplus_n p = p \otimes_n z
   > $$
   > 因此 $\varphi = \varphi_p$，也即模 $n$ 加群上的自同态 $\varphi$ 由 $\varphi(1)$ 完全确定！

5. 设 $G$ 是群，$a \in G$ 是 $G$ 的元素，定义 $\varphi: G \rightarrow G$ 为：
   $$
   \forall x \in G, \quad \varphi(x) = axa^{-1}
   $$
   则 $\varphi$ 是 $G$ 的自同构，称为 $G$ 的由 $a$ 导出的内自同构

   > 不难验证 $\varphi$ 是同态，因为对任意的 $x, y \in G$，
   >
   > $$
   > \varphi(xy) = axy a^{-1} \\
   > \varphi(x)\varphi(y) = axa^{-1} aya^{-1} = axy a^{-1}
   > $$
   > $\varphi: G \rightarrow G$ 是同构，因为它的逆函数 $\varphi^{-1}: G \rightarrow G$ 可定义为：$\forall x \in G, \ \varphi^{-1}(x) = a^{-1}xa$，这可验证如下：对任意的 $x \in G$
   >
   > $$
   > \varphi(\varphi^{-1}(x)) = \varphi(a^{-1}xa) = aa^{-1}xaa^{-1} = x \\
   > \varphi^{-1}(\varphi(x)) = \varphi^{-1}(axa^{-1}) = a^{-1}axa^{-1}a = x
   > $$
   > 即 $\varphi \circ \varphi^{-1} = id, \ \varphi^{-1} \circ \varphi = id$，从而 $\varphi$ 是同构。

### 群同构的例子

1. 对任意群 $G$，设 $a \in G$，可定义函数 $\varphi_a: G \rightarrow G, \forall x \in G, \varphi_a(x) = ax$，则 $\varphi_a$ 是 $G$ 上的一个双函数，也即 $\varphi_a$ 是集合 $G$ 上的一个置换（左乘置换）。令
   $$
   G_l = \{\varphi_a \mid a \in G\}
   $$
   则 $G_l$ 是 $G$ 上置换的集合，它关于置换的乘积（即函数的复合）也构成群：

   1) 设 $e$ 是 $G$ 的单位元，则显然 $\varphi_e$ 是恒等函数，从而是 $G_l$ 的单位元；

   2) 对任意 $a, b \in G$，以及任意 $x \in G$，$(\varphi_a \circ \varphi_b)(x) = \varphi_a(\varphi_b(x)) = \varphi_a(bx) = abx = \varphi_{ab}(x)$，即 $\varphi_a \circ \varphi_b = \varphi_{ab}$，从而对任意 $a \in G$，$\varphi_a$ 的逆元是 $\varphi_{a^{-1}}$。

   置换群 $G_l$ 称为群 $G$ 的左正则表示，置换 $\varphi_a$ 称为由元素 $a$ 确定的左平移。

### 群同构的性质

1. 凯莱定理：每个群都同构于一个置换群。

   > 证明：我们证明群 $G$ 与它的左正则表示 $G_l$ 同构。定义函数 $\rho: G \rightarrow G_l$，$\forall a \in G$，$\rho(a) = \varphi_a$：
   >
   > 1) $\rho$ 是单函数：对任意 $a, b \in G$，若 $\rho(a) = \rho(b)$，即 $\varphi_a = \varphi_b$，从而 $\varphi_a(e) = \varphi_b(e)$，即 $ae = be$，即 $a = b$。
   >
   > 2) $\rho$ 是满函数：显然对任意 $\varphi_a \in G_l$，有 $a \in G$ 使得 $\rho(a) = \varphi_a$。
   >
   > 3) $\rho$ 是同态：对任意 $a, b \in G$，$\rho(ab) = \varphi_{ab}$，而 $\rho(a) \circ \rho(b) = \varphi_a \circ \varphi_b = \varphi_{ab}$。

2. 循环群的结构定理：设 $G$ 是循环群

   1. 如果 $G = \langle a \rangle$ 是无限循环群，则 $G \cong (\mathbb{Z}, +)$;
   2. 如果 $G = \langle a \rangle$ 是 $n$ 阶循环群，则 $G \cong (\mathbb{Z}_n, \oplus_n)$;

   > 证明：
   >
   > 1) 定义函数 $\varphi: \mathbb{Z} \rightarrow G$，$\forall k \in \mathbb{Z}, \varphi(k) = a^k$，则显然 $\varphi$ 是满函数，且在无限循环群中，由 $a^k = a^l$ 可得 $k = l$，因此 $\varphi$ 也是单函数，且由 $a^{k+l} = a^k a^l$ 得 $\varphi$ 是同态，因此 $\varphi$ 是同构。
   >
   > 2) 定义函数 $\varphi: \mathbb{Z}_n \rightarrow G$，$\forall k \in \mathbb{Z}_n, \varphi(k) = a^k$，则显然 $\varphi$ 是满函数，且在 $n$ 阶循环群中，由 $a^k = a^l$ 可得 $n \mid k - l$，因此 $\varphi$ 是单函数，且同样由 $a^{k+l} = a^k a^l$ 得 $\varphi$ 是同态，因此 $\varphi$ 是同构。

### 群同态的性质

1. 设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，$e$ 与 $e'$ 分别是 $G$ 和 $G'$ 的单位元，$a \in G$ 是 $G$ 的元素：

   1. $\forall n \in \mathbb{Z}$，$\varphi(a^n) = \varphi(a)^n$;
   2. 若 $a$ 是有限阶元，且 $|a| = n$，则 $|\varphi(a)|$ 是 $n$ 的因子。

   > 证明：
   >
   > 1) 当 $n = 0$ 时，显然 $\varphi(a^0) = \varphi(e) = e' = (\varphi(a))^0$
   >
   >    当 $n > 0$ 时：
   >    $$
   >    \varphi(a^n) = \varphi(a^{n-1}a) = \varphi(a^{n-1})\varphi(a) = \cdots = \varphi(a)^{n-1}\varphi(a) = \varphi(a)^n
   >    $$
   >    当 $n < 0$ 时：
   >    $$
   >    \varphi(a^n) = \varphi((a^{-1})^{-n}) = \varphi(a^{-1})^{-n} = (\varphi(a)^{-1})^{-n} = \varphi(a)^n
   >    $$
   >
   > 2) 因为：
   >    $$
   >    \varphi(a)^n = \varphi(a^n) = \varphi(e) = e'
   >    $$
   >    因此根据元素阶的性质，$\varphi(a)$ 的阶是 $n$ 的因子。

2. 设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，则：

   1) 若 $H$ 是 $G$ 的子群，则 $\varphi(H)$ 是 $G'$ 的子群，即 $H \leq G \Rightarrow \varphi(H) \leq G'$

   2) 若 $K$ 是 $G'$ 的子群，则 $\varphi^{-1}(K)$ 是 $G$ 的子群，即 $K \leq G' \Rightarrow \varphi^{-1}(K) \leq G$

      > $\varphi(H) = \{b \in G' \mid \exists h \in H, \varphi(h) = b\}, \quad \varphi^{-1}(K) = \{a \in G \mid \varphi(a) \in K\}$

      > 证明：
      >
      > 1) 对任意的 $x, y \in \varphi(H)$，即存在 $a, b \in H$ 使得 $\varphi(a) = x$，$\varphi(b) = y$，从而
      >    $$
      >    xy^{-1} = \varphi(a)(\varphi(b))^{-1} = \varphi(a)\varphi(b^{-1}) = \varphi(ab^{-1})
      >    $$
      >    由 $a, b \in H$ 可得 $ab^{-1} \in H$，所以 $xy^{-1} \in \varphi(H)$，从而根据子群判定定理二，$\varphi(H)$ 是 $G'$ 的子群。
      >
      > 2) 对任意的 $a, b \in \varphi^{-1}(K)$，即 $\varphi(a) \in K, \varphi(b) \in K$，而我们有
      >    $$
      >    \varphi(ab^{-1}) = \varphi(a)\varphi(b^{-1}) = \varphi(a)\varphi(b)^{-1}
      >    $$
      >    由 $\varphi(a), \varphi(b) \in K$ 可得 $\varphi(a)\varphi(b)^{-1} \in K$，从而 $ab^{-1} \in \varphi^{-1}(K)$，这表明 $\varphi^{-1}(K)$ 是 $G$ 的子群。

   3) 设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，则：

      1) 若 $N$ 是 $G$ 的正规子群，则 $\varphi(N)$ 是 $\varphi(G)$ 的正规子群，即 $N \trianglelefteq G \Rightarrow \varphi(N) \trianglelefteq \varphi(G)$

      2) 若 $M$ 是 $G'$ 的正规子群，则 $\varphi^{-1}(M)$ 是 $G$ 的正规子群，即 $M \trianglelefteq G' \Rightarrow \varphi^{-1}(M) \trianglelefteq G$。

         > 证明
         >
         > 1) 对任意的 $x \in \varphi(G), m \in \varphi(N)$，即存在 $a \in G, n \in N$ 使得 $\varphi(a) = x, \varphi(n) = m$，从而
         >    $$
         >    xmx^{-1} = \varphi(a)\varphi(n)\varphi(a)^{-1} = \varphi(ana^{-1}) \in \varphi(N)
         >    $$
         >    根据正规子群判定定理，$\varphi(N)$ 是 $\varphi(G)$ 的正规子群。
         >
         > 2) 对任意的 $a \in G, n \in \varphi^{-1}(M)$，由 $n \in \varphi^{-1}(M)$ 有 $\varphi(n) \in M$，从而由 $M$ 是 $G'$ 的正规子群得：
         >    $$
         >    \varphi(ana^{-1}) = \varphi(a)\varphi(n)\varphi(a)^{-1} \in M
         >    $$
         >    从而 $ana^{-1} \in \varphi^{-1}(M)$，于是由正规子群判定定理 $\varphi^{-1}(M)$ 是 $G$ 的正规子群。

### 群同态基本定理

1. 同态核：设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，$e'$ 是 $G'$ 的单位元，称 $e'$ 在 $G$ 中的原像
   $$
   \varphi^{-1}(\{e'\}) = \{a \in G \mid \varphi(a) = e'\}
   $$
   为同态 $\varphi$ 的核，记作 $\text{Ker}(\varphi)$。

2. 设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，则：
   $$
   \forall a, b \in G, \quad \varphi(a) = \varphi(b) \iff ab^{-1} \in \text{Ker}(\varphi)
   $$

   > 证明：$\varphi(a) = \varphi(b) \iff \varphi(a)\varphi(b)^{-1} = e' \iff \varphi(ab^{-1}) = e' \iff ab^{-1} \in \text{Ker}(\varphi)$

3. 设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，则 $\text{Ker}(\varphi)$ 是 $G$ 的正规子群。

   > 证明：
   >
   > 步骤 1：证明 $\text{Ker}(\varphi)$ 是 $G$ 的子群。
   >
   > - 单位元：由于 $\varphi$ 是同态，有 $\varphi(e) = e'$，其中 $e$ 是 $G$ 的单位元。因此 $e \in \text{Ker}(\varphi)$，所以 $\text{Ker}(\varphi)$ 非空。
   > - 封闭性：设 $a, b \in \text{Ker}(\varphi)$，则 $\varphi(a) = e'$ 和 $\varphi(b) = e'$。由于 $\varphi$ 是同态，$\varphi(ab) = \varphi(a)\varphi(b) = e'e' = e'$，所以 $ab \in \text{Ker}(\varphi)$。
   > - 逆元：设 $a \in \text{Ker}(\varphi)$，则 $\varphi(a) = e'$。由于 $\varphi$ 是同态，$\varphi(a^{-1}) = (\varphi(a))^{-1} = (e')^{-1} = e'$，所以 $a^{-1} \in \text{Ker}(\varphi)$。
   >
   > 因此，$\text{Ker}(\varphi)$ 是 $G$ 的子群。
   >
   > 步骤 2：证明 $\text{Ker}(\varphi)$ 是正规子群。
   >
   > 我们需要证明对于任意 $g \in G$ 和任意 $k \in \text{Ker}(\varphi)$，有 $gkg^{-1} \in \text{Ker}(\varphi)$。即证明 $\varphi(gkg^{-1}) = e'$。
   >
   > 由于 $\varphi$ 是同态，有：
   >
   > $$
   > \varphi(gkg^{-1}) = \varphi(g)\varphi(k)\varphi(g^{-1})
   > $$
   > 因为 $k \in \text{Ker}(\varphi)$，有 $\varphi(k) = e'$，所以：
   >
   > $$
   > \varphi(gkg^{-1}) = \varphi(g) \cdot e' \cdot \varphi(g^{-1}) = \varphi(g)\varphi(g^{-1})
   > $$
   > 又因为 $\varphi$ 是同态，有 $\varphi(g^{-1}) = (\varphi(g))^{-1}$，因此：
   > $$
   > \varphi(g)\varphi(g^{-1}) = \varphi(g)(\varphi(g))^{-1} = e'
   > $$
   > 所以 $\varphi(gkg^{-1}) = e'$，这意味着 $gkg^{-1} \in \text{Ker}(\varphi)$。
   >
   > 因此，对于所有 $g \in G$ 和 $k \in \text{Ker}(\varphi)$，有 $gkg^{-1} \in \text{Ker}(\varphi)$，这表明 $\text{Ker}(\varphi)$ 是 $G$ 的正规子群。

5. 群同态基本定理：设 $\varphi: G \rightarrow G'$ 是群 $G$ 到群 $G'$ 的同态，则：
   $$
   G/\text{Ker}(\varphi) \cong \varphi(G)
   $$

   > 证明：
   >
   > 记 $K = \text{Ker}(\varphi)$，定义函数 $\psi: G/K \rightarrow \varphi(G)$：$\forall a \in G$, $\psi(Ka) = \varphi(a)$。
   >
   > 1) 首先，证明 $\psi$ 是合适的，即证明若 $Ka = Kb$，则 $\varphi(a) = \varphi(b)$
   >
   >    $\forall a, b \in G$，$Ka = Kb$ 当且仅当 $ab^{-1} \in K$
   >
   >    所以 $\varphi(ab^{-1}) = e'$，即 $\varphi(a) \varphi(b) ^{-1} = e'$
   >
   >    所以 $\varphi(a) = \varphi(b)$
   >
   > 2) 然后，证明 $\psi$ 是单函数
   >
   >    假设 $\psi(Ka) = \psi(Kb)$，即 $\varphi(a) = \varphi(b)$。那么 $\varphi(a)\varphi(b)^{-1} = e'$，所以 $\varphi(ab^{-1}) = e'$，这意味着 $ab^{-1} \in K$，因此 $Ka = Kb$。所以 $\psi$ 是单射。
   >
   > 3) 其次，证明 $\psi$ 是满函数
   >
   >    因为对任意 $x \in \varphi(G)$，总存在 $a \in G$ 使得 $x = \varphi(a)$，从而有 $\psi(Ka) = \varphi(a) = x$。
   >
   > 3) 最后，证明 $\forall a, b \in G$ 是同态
   >
   >    $\psi(Ka \circ Kb) = \psi(Kab) = \varphi(ab) = \varphi(a)\varphi(b) = \psi(Ka)\psi(Kb)$，因此 $\psi$ 是同态。

### 典型例题

1. 同态核典型练习：

   ![image-20250823021804351](GroupNote_img/image-20250823021804351.png)

   ![image-20250823021819443](GroupNote_img/image-20250823021819443.png)

## 群的外直积

### 外直积的定义

1. 设 $G_1, G_2$ 是两个群，在它们的笛卡尔积 $G_1 \times G_2 = \{\langle a_1, a_2 \rangle \mid a_1 \in G_1, a_2 \in G_2\}$ 上定义运算，$\forall \langle a_1, a_2 \rangle, \langle b_1, b_2 \rangle \in G_1 \times G_2$
   $$
   \langle a_1, a_2 \rangle \cdot \langle b_1, b_2 \rangle = \langle a_1b_1, a_2b_2 \rangle
   $$
   不难证明 $G_1 \times G_2$ 关于上述运算构成群，这个群称为 $G_1$ 和 $G_2$ 的外直积。如果 $G_1$ 和 $G_2$ 都是加群（即交换群），也将它们的外直积记为 $G_1 \oplus G_2$。

2. 单位元：群 $G_1 \times G_2$ 的单位元是 $\langle e_1, e_2 \rangle$，这里 $e_1, e_2$ 分别是群 $G_1, G_2$ 的单位元；

   逆元：元素 $\langle a_1, a_2 \rangle$ 的逆是 $\langle a_1^{-1}, a_2^{-1} \rangle$，即 $\langle a_1, a_2 \rangle^{-1} = \langle a_1^{-1}, a_2^{-1} \rangle$。更一般地，对任意整数 $n \in \mathbb{N}$，有 $\langle a_1, a_2 \rangle^n = \langle a_1^n, a_2^n \rangle$。

### 外直积的性质

1. 设 $G_1 \times G_2$ 是群 $G_1$ 和 $G_2$ 的外直积。

   1) $G_1 \times G_2$ 是有限群当且仅当 $G_1$ 和 $G_2$ 都是有限群，且当 $G_1 \times G_2$ 是有限群时，$|G_1 \times G_2| = |G_1| \cdot |G_2|$

   2) $G_1 \times G_2$ 是交换群当且仅当 $G_1$ 和 $G_2$ 都是交换群

   3) $G_1 \times G_2 \cong G_2 \times G_1$

   > 证明：
   >
   > (1), (2) 显然。
   >
   > 3. 定义 $\varphi: G_1 \times G_2 \rightarrow G_2 \times G_1$，$\forall \langle a_1, a_2 \rangle \in G_1 \times G_2$，$\varphi(\langle a_1, a_2 \rangle) = \langle a_2, a_1 \rangle$，则不难得到 $\varphi$ 是双函数，且有：$\forall \langle a_1, a_2 \rangle, \langle b_1, b_2 \rangle \in G_1 \times G_2$
   >    $$
   >    \varphi(\langle a_1, a_2 \rangle \cdot \langle b_1, b_2 \rangle) = \varphi(\langle a_1b_1, a_2b_2 \rangle) = \langle a_2b_2, a_1b_1 \rangle \\
   >    \varphi(\langle a_1, a_2 \rangle) \cdot \varphi(\langle b_1, b_2 \rangle) = \langle a_2, a_1 \rangle \cdot \langle b_2, b_1 \rangle = \langle a_2b_2, a_1b_1 \rangle
   >    $$
   >    因此 $\varphi$ 是群同构，即 $G_1 \times G_2 \cong G_2 \times G_1$。

2. 设 $G_1$ 和 $G_2$ 是群，$a$ 和 $b$ 分别是 $G_1$ 和 $G_2$ 的有限阶元素，则对 $G_1$ 和 $G_2$ 的外直积中的元素 $\langle a, b \rangle \in G_1 \times G_2$ 有：$|\langle a, b \rangle| = [[a], [b]]$，即 $\langle a, b \rangle$ 的阶是 $a$ 和 $b$ 的阶的最小公倍数。

   > 证明：
   >
   > 设 $|a| = m$, $|b| = n$，且记 $s = [m, n]$，即 $s$ 是 $|a|$ 和 $|b|$ 的最小公倍数。由于 ${\langle a, b \rangle}^{s} = \langle a^s, b^s \rangle = \langle e_1, e_2 \rangle$，这里 $e_1, e_2$ 分别是 $G_1$ 和 $G_2$ 的单位元，从而 $\langle e_1, e_2 \rangle$ 是 $G_1 \times G_2$ 的单位元，因此 $|\langle a, b \rangle| \mid s$。记 $t = |\langle a, b \rangle|$，即有 $t \mid s$。
   >
   > 另一方面，由于 $\langle e_1, e_2 \rangle = \langle a^t, b^t \rangle$，因此 $a^t = e_1$ 且 $b^t = e_2$，因此 $m \mid t$ 且 $n \mid t$，因此 $t$ 是 $m$ 和 $n$ 的公倍数，而 $s$ 是 $m, n$ 的最小公倍数，因此 $s \mid t$。综上有 $s = t$，即 $|\langle a, b \rangle| = s = [[a], [b]]$。

3. 设 $G_1$ 和 $G_2$ 分别是 $m$ 阶和 $n$ 阶循环群，则 $G_1 \times G_2$ 是循环群当且仅当 $(m, n) = 1$（即 $m$ 和 $n$ 互质）。

   > 证明：
   >
   > 设 $G_1 = \langle a \rangle$ 且 $G_2 = \langle b \rangle$。
   >
   > 1) 必要性：
   >
   >    假设 $G_1 \times G_2 = \langle c \rangle$ 是循环群，若 $(m, n) = t \neq 1$，则由于 $|a| = m$, $|b| = n$，从而 $a^{m/t}$ 和 $b^{n/t}$ 都是各自群中的 $t$ 阶元，从而由 $\langle a^{m/t}, e_2 \rangle$ 生成的循环群是 $G_1 \times G_2$ 的 $t$ 阶子群，而 $\langle e_1, b^{n/t} \rangle$ 生成的循环群也是 $G_1 \times G_2$ 的 $t$ 阶子群，且这两个子群显然是两个不相同的子群。但 $G_1 \times G_2$ 作为循环群，它的所有子群都具有形式 $\langle c^d \rangle$，这里 $d$ 是 $G_1 \times G_2$ 的阶的因子，也即 $G_1 \times G_2$ 的阶的每个因子都有且只有一个子群，不可能有两个不同的 $t$ 阶子群，矛盾！因此必有 $(m, n) = 1$，这时 $\langle e_1, b^{n/t} \rangle = \langle a^{m/t}, e_2 \rangle = \langle e_1, e_2 \rangle$ 都是单位元。
   >
   > 2) 当 $(m, n) = 1$ 时，根据数论基础知识有 $[m, n] = mn = |G_1 \times G_2|$，而 $|\langle a, b \rangle| = [m, n]$，因此 $G_1 \times G_2$ 是由 $\langle a, b \rangle$ 生成的循环群。

## 群的内直积

### 内直积的定义

1. 设 $H$ 和 $K$ 都是群 $G$ 的正规子群。若群 $G$ 满足：
   $$
   G = HK = \{hk \mid h \in H, k \in K\} \quad H \cap K = \{e\}, e \text{ 是 } G \text{ 的单位元}
   $$
   则称 $G$ 是 $H$ 和 $K$ 的内直积。

### 内直积的性质

1. 若 $G$ 是它的两个正规子群 $H$ 和 $K$ 的内直积，则：

   1) $G$ 的每个元素都可唯一地表示为 $hk$ 的形式，其中 $h \in H, k \in K$;

   2) $H$ 的每个元素都可与 $K$ 的任意元素可交换，即 $\forall h \in H, k \in K, hk = kh$。

   > 证明：
   >
   > 1) 根据内直积的定义有 $G = HK$，因此 $G$ 的每个元素 $g$ 都可表示为 $hk$ 的形式，只需要证明这种表示是唯一的。
   >
   >    $\forall g \in G$，若存在 $h, h \in H, k, k' \in K$ 使得 $g = hk = h'k'$，则有 $h^{-1}h = k'k^{-1} \in H \cap K$，而根据内直积定义有 $H \cap K = \{e\}$，从而 $h^{-1}h = e, k'k^{-1} = e$，即有 $h' = h$ 且 $k' = k$，即 $g$ 表示为 $hk$ 的形式是唯一的。
   >
   > 2) 对任意 $h \in H, k \in K$，考虑 $g = hkh^{-1}k^{-1}$，由于 $K$ 是 $G$ 的正规子群，所以 $hkh^{-1} \in K$，因此：
   >    $$
   >    g = (hkh^{-1})k^{-1} \in K \cap k^{-1} = K
   >    $$
   >    类似地，由于 $H$ 是 $G$ 的正规子群，所以 $kh^{-1}k^{-1} \in H$，因此：
   >    $$
   >    g = h(kh^{-1}k^{-1}) \in hH = H
   >    $$
   >    因此 $g \in H \cap K$，而 $H \cap K = \{e\}$，因此 $g = e$，即 $hkh^{-1}k^{-1} = e$，即 $hk = kh$。

2. **==（判定内直积）==**设 $H$ 和 $K$ 是群 $G$ 的两个子群。若它们满足：

   1) $G$ 的每个元素都可唯一地表示为 $hk$ 的形式，其中 $h \in H, k \in K$;

   2) $H$ 的每个元素都可与 $K$ 的任意元素可交换，即 $\forall h \in H, k \in K, hk = kh$。

   则 $H$ 和 $K$ 都是 $G$ 的正规子群，且 $G$ 是 $H$ 和 $K$ 的内直积。

   > 证明：
   >
   > 因为 $G$ 的每个元素都可唯一地表示为 $hk$ 的形式，因此 $G = HK$。又对任意 $h_1 \in H, g = hk \in G$，其中 $h \in H, k \in G$，根据条件 (2) 有 $h_1k = kh_1$，所以：
   > $$
   > gh_1g^{-1} = (hk)h_1(hk)^{-1} = (hk)h_1(k^{-1}h^{-1}) = hh_1(kk^{-1})h^{-1} = hh_1h^{-1} \in H
   > $$
   > 根据正规子群判定定理，这表明 $H$ 是 $G$ 的正规子群。同理可证 $K$ 也是 $G$ 的正规子群。
   >
   > 显然 $e \in H \cap K$，而对任意 $g \in H \cap K$，若 $g \neq e$，则由于 $g = eg = eg$，$g$ 可表示成 $ge$ 和 $eg$ 两种 $hk$ 的形式，与条件 (1) 矛盾！因此必有 $g = e$，即有 $H \cap K = \{e\}$。综上，根据内直积的定义，$G$ 是 $H$ 和 $K$ 的内直积。

3. 如果群 $G$ 是正规子群 $H$ 和 $K$ 的内直积，则 $H \times K \cong G$。

   > 证明：
   >
   > 定义函数 $\varphi: H \times K \rightarrow G$，$\forall \langle h, k \rangle \in H \times K$，$\varphi(\langle h, k \rangle) = hk \in G$。
   >
   > 由于 $G = HK$，因此 $\varphi$ 是满函数
   >
   > 而 $G$ 的每个元素可唯一地表示为 $hk(h \in H, k \in K)$ 的形式，因此 $\varphi$ 也是单函数，从而 $\varphi$ 是双函数。
   >
   > 进一步，对任意 $\langle h_1, k_1 \rangle, \langle h_2, k_2 \rangle \in H \times K$，由于 $H$ 中的任意元素都可与 $K$ 的任意元素交换，因此：
   > $$
   > \varphi(\langle h_1, k_1 \rangle \cdot \langle h_2, k_2 \rangle) = \varphi(\langle h_1h_2, k_1k_2 \rangle) = h_1h_2k_1k_2 = h_1k_1h_2k_2 \\
   > 
   > \varphi(\langle h_1, k_1 \rangle) \cdot \varphi(\langle h_2, k_2 \rangle) = (h_1k_1) \cdot (h_2k_2) = h_1k_1h_2k_2
   > $$
   > 这表明 $\varphi$ 是群同态，因此就是群同构，从而 $H \times K \cong G$。

4. 如果群 $G = G_1 \times G_2$ 是群 $G_1$ 和 $G_2$ 的外直积，则存在 $G$ 的两个正规子群 $G'_1$ 和 $G'_2$，$G'_1$ 与 $G_1$ 同构，$G'_2$ 与 $G_2$ 同构，且 $G$ 是 $G'_1$ 和 $G'_2$ 的内直积。

   > 证明：
   >
   > 当 $G = G_1 \times G_2$ 是群 $G_1$ 和 $G_2$ 的外直积时，记 $G_1$ 的单位元 $e_1$，$G_2$ 的单位元是 $e_2$，定义：
   > $$
   > G'_1 = \{\langle a_1, e_2 \rangle \mid a_1 \in G_1\} \\
   > G'_2 = \{\langle e_1, a_2 \rangle \mid a_2 \in G_2\}
   > $$
   > 显然 $G'_1$ 和 $G'_2$ 都是 $G$ 的正规子群，且对任意 $\langle a_1, a_2 \rangle \in G$
   > $$
   > \langle a_1, a_2 \rangle = \langle a_1, e_2 \rangle \langle e_1, a_2 \rangle \in G'_1 G'_2
   > $$
   > 显然这种表示法是唯一的，且对任意 $\langle a_1, e_2 \rangle \in G'_1, \langle e_1, a_2 \rangle \in G'_2$ 有：
   > $$
   > \langle a_1, e_2 \rangle \langle e_1, a_2 \rangle = \langle a_1, a_2 \rangle = \langle e_1, a_2 \rangle \langle a_1, e_2 \rangle
   > $$
   > 
   >
   > 即 $G'_1$ 的任意元素与 $G'_2$ 的任意元素都可交换，所以 $G$ 是 $G'_1$ 和 $G'_2$ 的内直积，而如下定义的 $\varphi_1, \varphi_2$ 显然是群同构：
   > $$
   > \varphi_1: G_1 \rightarrow G'_1, a_1 \mapsto \langle a_1, e_2 \rangle \\
   > \varphi_2: G_2 \rightarrow G'_2, a_2 \mapsto \langle e_1, a_2 \rangle
   > $$
   > 因此 $G_1 \cong G'_1$ 且 $G_2 \cong G'_2$。

## 专题

### 模 $m$ 剩余类加群

定义：对整数 $m \geq 2$，记 $\mathbb{Z}_m = \{0, 1, \cdots, m-1\}$，$\mathbb{Z}_m$ 及模 $m$ 加 $\oplus_m$ 构成群，称为模 $m$ 剩余类加群

运算法则：$\forall \overline{a},\overline{b} \in \mathbb{Z}_m,\ \overline{a} \oplus \overline{b} = \overline{(a+b)}$

### 贝祖定理

定义： $\forall a, b \in \mathbb{Z}^+$，存在 $s, t \in \mathbb{Z}$ 使得 $\gcd(a, b) = as + bt$

### 欧拉函数

$\varphi(m) = m \prod_{i=1}^{s} \left(1 - \frac{1}{p_i}\right)$，这里 $p_1, \cdots, p_s$ 是 $m$ 的 $s$ 个不同的素因子
