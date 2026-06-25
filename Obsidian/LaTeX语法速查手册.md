---
tags:
  - 开发工具/Obsidian
cover: 📐
date: 2026-06-22
---

# LaTeX 语法速查手册

> Obsidian 中 LaTeX 数学公式的完整语法参考。行内公式用 `$...$`，居中公式用 `$$...$$`。

---

## 1. 插入公式

### 1.1 行内公式

**格式**：`$数学公式$`

数学公式与 `$` 连接处不要有空格。`+ - * / = ( ) | , . '` 公式内直接识别，不用转义。

```
$x+y=z$
```

$x+y=z$

### 1.2 居中公式

**格式**：`$$ 数学公式 $$`

数学公式与 `$$` 之间可以有空格。

```
$$x+y=z$$
```

$$x+y=z$$

### 1.3 空格

| 命令 | 效果 |
|------|------|
| `\quad` | 空一格 |
| `\qquad` | 空两格 |

```
$$
a \quad b \qquad c
$$
```

$$
a \quad b \qquad c
$$
```

### 1.4 注释

**格式**：`%` + 注释内容（单行注释）

```
$$
%第1个极限
\lim_{n \to \infty} \frac{1}{n(n+1)}
\quad %空一格
and %英文单词and
\quad %空一格
%第2个极限
\lim_{x\leftarrow{example} \infty} \frac{1}{n(n+1)}
$$
```
$$
%第1个极限
\lim_{n \to \infty} \frac{1}{n(n+1)}
\quad %空一格
and %英文单词and
\quad %空一格
%第2个极限
\lim_{x\leftarrow{example} \infty} \frac{1}{n(n+1)}
$$
```
## 2. 字母

### 2.1 希腊字母

`\小写希腊字母英文全称` → 小写，`\首字母大写希腊字母英文全称` → 大写。

| 输入         | 显示         | 输入         | 显示         |
| ---------- | ---------- | ---------- | ---------- |
| `\alpha`   | $\alpha$   | `A`        | $A$        |
| `\beta`    | $\beta$    | `B`        | $B$        |
| `\gamma`   | $\gamma$   | `\Gamma`   | $\Gamma$   |
| `\delta`   | $\delta$   | `\Delta`   | $\Delta$   |
| `\epsilon` | $\epsilon$ | `E`        | $E$        |
| `\zeta`    | $\zeta$    | `Z`        | $Z$        |
| `\eta`     | $\eta$     | `H`        | $H$        |
| `\theta`   | $\theta$   | `\Theta`   | $\Theta$   |
| `\iota`    | $\iota$    | `I`        | $I$        |
| `\kappa`   | $\kappa$   | `K`        | $K$        |
| `\lambda`  | $\lambda$  | `\Lambda`  | $\Lambda$  |
| `\nu`      | $\nu$      | `N`        | $N$        |
| `\mu`      | $\mu$      | `M`        | $M$        |
| `\xi`      | $\xi$      | `\Xi`      | $\Xi$      |
| `o`        | $o$        | `O`        | $O$        |
| `\pi`      | $\pi$      | `\Pi`      | $\Pi$      |
| `\rho`     | $\rho$     | `P`        | $P$        |
| `\sigma`   | $\sigma$   | `\Sigma`   | $\Sigma$   |
| `\tau`     | $\tau$     | `T`        | $T$        |
| `\upsilon` | $\upsilon$ | `\Upsilon` | $\Upsilon$ |
| `\phi`     | $\phi$     | `\Phi`     | $\Phi$     |
| `\chi`     | $\chi$     | `X`        | $X$        |
| `\omega`   | $\omega$   | `\Omega`   | $\Omega$   |

一键展示全部：

$$
\alpha A \beta B \gamma \Gamma \delta \Delta \epsilon E \zeta Z \eta H \theta \Theta \iota I \kappa K \lambda \Lambda \nu N \mu M \xi \Xi o O \pi \Pi \rho P \sigma \Sigma \tau T \upsilon \Upsilon \phi \Phi \chi X \omega \Omega
$$

### 2.2 字体转换

**格式**：`\字体{需转换的字符}`

| 输入 | 说明 | 显示 |
|------|------|------|
| `\mathit` 或 `\it` | 斜体（默认，意大利体） | $\mathit{D}$ |
| `\mathrm` 或 `\rm` | 罗马体 | $\mathrm{D}$ |
| `\mathbf` 或 `\bf` | 粗体 | $\mathbf{D}$ |
| `\mathbb` | 黑板粗体 | $\mathbb{D}$ |
| `\mathsf` 或 `\sf` | 等线体 | $\mathsf{D}$ |
| `\mathcal` | 花体 | $\mathcal{D}$ |
| `\mathscr` | 手写体 | $\mathscr{D}$ |
| `\mathtt` | 打字机体 | $\mathtt{D}$ |
| `\mathfrak` | 哥特体 | $\mathfrak{D}$ |
| `\boldsymbol` | 黑体 | $\boldsymbol{D}$ |

---

## 3. 运算符

### 3.1 普通运算符

键盘直接打出：`+` `-` `/` `=`

$$
a+b-c/d=e
$$

### 3.2 关系运算符

| 符号 | 命令 | 符号 | 命令 |
|------|------|------|------|
| $\pm$ | `\pm` | $\times$ | `\times` |
| $\div$ | `\div` | $\mid$ | `\mid` |
| $\nmid$ | `\nmid` | $\cdot$ | `\cdot` |
| $\circ$ | `\circ` | $\ast$ | `\ast` |
| $\odot$ | `\odot`（可加前缀 `big`） | $\otimes$ | `\otimes`（可加前缀 `big`） |
| $\oplus$ | `\oplus`（可加前缀 `big`） | | |

$$
\pm \times \div \mid \nmid \cdot \circ \ast \odot \bigodot \otimes \bigotimes \oplus \bigoplus
$$

### 3.3 集合运算符

| 符号 | 命令 | 符号 | 命令 |
|------|------|------|------|
| $\emptyset$ | `\emptyset` | $\in$ | `\in` |
| $\notin$ | `\notin` | $\subset$ | `\subset` |
| $\supset$ | `\supset` | $\subseteq$ | `\subseteq` |
| $\supseteq$ | `\supseteq` | $\cap$ | `\cap`（可加前缀 `big`） |
| $\cup$ | `\cup`（可加前缀 `big`） | $\vee$ | `\vee`（可加前缀 `big`） |
| $\wedge$ | `\wedge`（可加前缀 `big`） | $\uplus$ | `\uplus`（可加前缀 `big`） |
| $\sqcup$ | `\sqcup`（可加前缀 `big`） | | |

$$
\emptyset \in \notin \subset \supset \subseteq \supseteq \cap \bigcap \cup \bigcup \vee \bigvee \wedge \bigwedge \uplus \biguplus \sqcup \bigsqcup
$$

### 3.4 对数运算符

| 符号 | 命令 |
|------|------|
| $\log$ | `\log` |
| $\lg$ | `\lg` |
| $\ln$ | `\ln` |

### 3.5 三角运算符

| 符号 | 命令 | 符号 | 命令 |
|------|------|------|------|
| $\bot$ | `\bot` | $\angle$ | `\angle` |
| $30^\circ$ | `30^\circ` | $\sin$ | `\sin` |
| $\cos$ | `\cos` | $\tan$ | `\tan` |
| $\cot$ | `\cot` | $\sec$ | `\sec` |
| $\csc$ | `\csc` | $\bigtriangleup$ | `\bigtriangleup` |
| $\bigtriangledown$ | `\bigtriangledown` | $\triangleleft$ | `\triangleleft` |
| $\triangleright$ | `\triangleright` | | |

### 3.6 逻辑运算符

| 符号 | 命令 | 符号 | 命令 |
|------|------|------|------|
| $\because$ | `\because` | $\therefore$ | `\therefore` |
| $\forall$ | `\forall` | $\exists$ | `\exists` |
| $\not=$ | `\not=` | $\not>$ | `\not>` |
| $\not<$ | `\not<` | $\not\subset$ | `\not\subset` |
| $\not\supset$ | `\not\supset` | $\neg$ | `\neg` |

### 3.7 箭头运算符

| 符号 | 命令 | 符号 | 命令 |
|------|------|------|------|
| $\uparrow$ | `\uparrow` | $\downarrow$ | `\downarrow` |
| $\updownarrow$ | `\updownarrow` | $\Uparrow$ | `\Uparrow` |
| $\Downarrow$ | `\Downarrow` | $\Updownarrow$ | `\Updownarrow` |
| $\rightarrow$ $\to$ | `\rightarrow` 或 `\to` | $\leftarrow$ $\gets$ | `\leftarrow` 或 `\gets` |
| $\leftrightarrow$ | `\leftrightarrow` | $\Rightarrow$ | `\Rightarrow` |
| $\Leftarrow$ | `\Leftarrow` | $\Leftrightarrow$ | `\Leftrightarrow` |
| $\longrightarrow$ | `\longrightarrow` | $\longleftarrow$ | `\longleftarrow` |
| $\Longrightarrow$ $\implies$ | `\Longrightarrow` 或 `\implies` | $\Longleftarrow$ | `\Longleftarrow` |
| $\Longleftrightarrow$ | `\Longleftrightarrow` | $\rightharpoonup$ | `\rightharpoonup` |
| $\leftharpoonup$ | `\leftharpoonup` | $\rightharpoondown$ | `\rightharpoondown` |
| $\leftharpoondown$ | `\leftharpoondown` | $\swarrow$ | `\swarrow` |
| $\nearrow$ | `\nearrow` | $\nwarrow$ | `\nwarrow` |
| $\searrow$ | `\searrow` | $\mapsto$ | `\mapsto` |
| $\longmapsto$ | `\longmapsto` | | |

### 3.8 离散数学符号

| 符号 | 命令 | 名称 |
|------|------|------|
| $\neg$ | `\neg` | 非 |
| $\wedge$ | `\wedge` | 合取（且） |
| $\vee$ | `\vee` | 析取（或） |
| $\rightarrow$ | `\rightarrow` | 充分条件 |
| $\leftarrow$ | `\leftarrow` | 必要条件 |
| $\leftrightarrow$ | `\leftrightarrow` | 充要条件 |

### 3.9 戴帽符号

| 符号 | 命令 | 符号 | 命令 |
|------|------|------|------|
| $\hat{A}$ | `\hat{A}` | $\widehat{A}$ | `\widehat{A}` |
| $\check{A}$ | `\check{A}` | $\breve{A}$ | `\breve{A}` |
| $\tilde{A}$ | `\tilde{A}` | $\widetilde{A}$ | `\widetilde{A}` |
| $\overline{A}$ | `\overline{A}` | $\underline{A}$ | `\underline{A}` |
| $\overleftarrow{A}$ | `\overleftarrow{A}` | $\overrightarrow{A}$ | `\overrightarrow{A}` |
| $\overbrace{A}$ | `\overbrace{A}` | $\underbrace{A}$ | `\underbrace{A}` |
| $\overset{a}{b}$ | `\overset{a}{b}` | $\underset{a}{b}$ | `\underset{a}{b}` |

### 3.10 特殊符号

| 名称 | 符号 | 命令 |
|------|------|------|
| 无穷大 | $\infty$ | `\infty` |
| 领结 | $\bowtie$ | `\bowtie` |
| 帽 | $\hat x$ | `\hat x` |
| 范数 | $\ell_p$ | `\ell_p` |
| 箭头备注 | $\xrightarrow{f}$ | `\xrightarrow{f}` |
| 上备注 | $\overset{def}{=}$ | `\overset{def}{=}` |
| 下备注 | $\underset{x\in S\subseteq X}{max}$ | `\underset{x\in S\subseteq X}{max}` |

---

## 4. 表达式

### 4.1 上下标

**格式**：`^` 上标，`_` 下标。

如果上下标内容多于一个字符，需要用 `{}` 括起来。上下标可以嵌套，也可以同时使用。

```
$$
x^{y^z_w}=(1+{\rm e}^x)^{-2xy^w} \qquad f(x) = x_1^2 + {x}_{2}^{2}
$$
```

$$
x^{y^z_w}=(1+{\rm e}^x)^{-2xy^w} \qquad f(x) = x_1^2 + {x}_{2}^{2}
$$

### 4.2 绝对值与范数

**绝对值**：`|` 或 `\vert` 或 `\mid`

$$
|x| \quad \vert x\vert \quad \mid x\mid
$$

**范数**：`||` 或 `\vert\vert` 或 `\mid\mid`

$$
||x|| \quad \vert\vert x\vert\vert \quad \mid\mid x\mid\mid
$$

### 4.3 括号

**普通括号**：`()` `[]`

$$
(x) \quad [x]
$$

**自动匹配高度括号**：`\left(` 和 `\right)` 配合使用，自动匹配高度。

```
$$
\left( x \right) \quad \left( \frac{x}{y} \right) \quad
\left[ x \right] \quad \left[ \frac{x}{y} \right] \quad
\left| x \right| \quad \left| \frac{x}{y} \right|
$$
```

$$
\left( x \right) \quad \left( \frac{x}{y} \right) \quad
\left[ x \right] \quad \left[ \frac{x}{y} \right] \quad
\left| x \right| \quad \left| \frac{x}{y} \right|
$$

**特殊括号**：

| 符号 | 命令 |
|------|------|
| $\langle$ $\rangle$ | `\langle` `\rangle`（尖括号） |
| $\lceil$ $\rceil$ | `\lceil` `\rceil`（向上取整） |
| $\lfloor$ $\rfloor$ | `\lfloor` `\rfloor`（向下取整） |
| $\lbrace$ $\rbrace$ | `\lbrace` `\rbrace`（大括号） |

**大括号**：`\big`、`\bigg` 控制大小

```
$$
\bigg( x\bigg) \quad \big( x \big) \quad (x) \quad
\bigg[ x\bigg] \quad \big[ x \big] \quad
\bigg| x\bigg| \quad \big| x \big|
$$
```

$$
\bigg( x\bigg) \quad \big( x \big) \quad (x) \quad
\bigg[ x\bigg] \quad \big[ x \big] \quad
\bigg| x\bigg| \quad \big| x \big|
$$

**单侧括号**：`\left.` 省略左侧，`\right.` 省略右侧。

```
$$
\left. x\right) \quad \left[ x \right.
$$
```

$$
\left. x\right) \quad \left[ x \right.
$$

常见用法：

```
$$
\left. \frac{ {\rm d}u }{ {\rm d}x }\right| _{x=0}
$$
```

$$
\left. \frac{ {\rm d}u }{ {\rm d}x }\right| _{x=0}
$$

### 4.4 分式

| 格式 | 说明 |
|------|------|
| `\frac{分子}{分母}` | 标准分式 |
| `\frac xy` | 便捷分式 |
| `分子 \over 分母` | 复杂分式 |

```
$$
\frac{a+b}{c+d} \over \frac ab
$$
```

$$
\frac{a+b}{c+d} \over \frac ab
$$

### 4.5 根式

**格式**：`\sqrt[根指数]{被开方数}`

根指数缺省时默认为 2。

```
$$
\sqrt[n]{a+b} \quad \sqrt{2}
$$
```

$$
\sqrt[n]{a+b} \quad \sqrt{2}
$$

### 4.6 对数

**格式**：`\log_{对数底数}{表达式}`

```
$$
\log_{n}{x}
$$
```

$$
\log_{n}{x}
$$

### 4.7 最值

| 命令 | 说明 |
|------|------|
| `\max_{下标}{表达式}` | 最大值 |
| `\min_{下标}{表达式}` | 最小值 |

```
$$
||x||_\infty=\max_{1\leq i\leq n}{|x_i|}
$$
```

$$
||x||_\infty=\max_{1\leq i\leq n}{|x_i|}
$$

---

## 5. 方程

### 5.1 单行方程

使用 `\begin{aligned}` 进行对齐，`&` 表示对齐位置（一般在等号 `=` 前），`\\` 表示换行。

```
$$
\begin{aligned}
    f(x)&=2x+1\\
        &=2+1\\
        &=3
\end{aligned}
$$
```

$$
\begin{aligned}
    f(x)&=2x+1\\
        &=2+1\\
        &=3
\end{aligned}
$$

### 5.2 方程组

**方法一 `{aligned}`**：使用 `\left\{` + `\begin{aligned}`

不对齐：

```
$$
\left\{
    \begin{aligned}
        a+b+c=2 \\
        a-b=4 \\
    \end{aligned}
\right.
$$
```

$$
\left\{
    \begin{aligned}
        a+b+c=2 \\
        a-b=4 \\
    \end{aligned}
\right.
$$

对齐（`&` 标记等号位置）：

```
$$
\left\{
    \begin{aligned}
        a+b+c&=2\\
        a-b&=4\\
    \end{aligned}
\right.
$$
```

$$
\left\{
    \begin{aligned}
        a+b+c&=2\\
        a-b&=4\\
    \end{aligned}
\right.
$$

**方法二 `{cases}`**：

对齐：

```
$$
\begin{cases}
    a+b+c&=2\\
    a-b&=4\\
\end{cases}
$$
```

$$
\begin{cases}
    a+b+c&=2\\
    a-b&=4\\
\end{cases}
$$

### 5.3 分段函数

使用 `{cases}` ，`&` 在方程和条件之间对齐。

```
$$
\begin{cases}
    \sin(x)     & x<0 \\
    x^2 +2x +4  & 0 \leq x<1 \\
    x^3         & x \leq 1 \\
\end{cases}
$$
```

$$
\begin{cases}
    \sin(x)     & x<0 \\
    x^2 +2x +4  & 0 \leq x<1 \\
    x^3         & x \leq 1 \\
\end{cases}
$$

---

## 6. 集合与矢量

### 6.1 集合

**并集**：`\bigcup_{下标}^{上标}{表达式}`

$$
\bigcup_{i=1}^2 R \quad \bigcup_{i=1}^2{R}
$$

**交集**：`\bigcap_{下标}^{上标}{表达式}`

$$
\bigcap_{i=1}^2 R \quad \bigcap_{i=1}^{2}{R}
$$

### 6.2 矢量

| 命令 | 显示 |
|------|------|
| `\vec{xy}` | $\vec {xy}$ |
| `\vec x` | $\vec x$ |
| `\overleftarrow{xy}` | $\overleftarrow{xy}$ |
| `\overrightarrow{xy}` | $\overrightarrow{xy}$ |
| `\overleftrightarrow{xy}` | $\overleftrightarrow{xy}$ |

---

## 7. 极限

### 7.1 累加

**格式**：`\sum_{下标}^{上标}{表达式}`

```
$$
\sum_{i=1}^n \frac{1}{i^2}
$$
```

$$
\sum_{i=1}^n \frac{1}{i^2}
$$

### 7.2 累乘

**格式**：`\prod_{下标}^{上标}{表达式}`

```
$$
\prod_{i=1}^n \frac{1}{i^2}
$$
```

$$
\prod_{i=1}^n \frac{1}{i^2}
$$

### 7.3 极限

**格式**：`\lim_{变量 \to 表达式}`

```
$$
\lim_{n \to +\infty} \frac{1}{n(n+1)}
$$
```

$$
\lim_{n \to +\infty} \frac{1}{n(n+1)}
$$

---

## 8. 微积分

### 8.1 导数

| 写法 | 命令 |
|------|------|
| ${\rm d}x$ | `{\rm d}x` |
| ${\text d}x$ | `{\text d}x` |
| $\text{d}x$ | `\text{d}x` |

### 8.2 积分

**格式**：`\int_积分下限^积分上限{被积表达式}`

```
$$
\int_0^1{x^2}{\rm d}x
$$
```

$$
\int_0^1{x^2}{\rm d}x
$$

### 8.3 偏导

**格式**：`\frac{\partial y}{\partial x}`

$$
\frac{\partial y}{\partial x}
$$

### 8.4 梯度

**格式**：`\nabla f(x)`

$$
\nabla f(x)
$$

---

## 9. 矩阵

### 9.1 矩阵

**格式**：`\begin{matrix}` ... `\end{matrix}`

```
$$
\begin{matrix}
    1 & x & x^2 \\
    1 & y & y^2 \\
    1 & z & z^2 \\
\end{matrix}
$$
```

$$
\begin{matrix}
    1 & x & x^2 \\
    1 & y & y^2 \\
    1 & z & z^2 \\
\end{matrix}
$$

### 9.2 带括号的矩阵

**方法一 `\left \right`**：使用 `\left` 和 `\right` 配合括号符号。

```
$$
\left[
    \begin{matrix}
        1 & x & x^2 \\
        1 & y & y^2 \\
        1 & z & z^2 \\
    \end{matrix}
\right]
$$
```

$$
\left[
    \begin{matrix}
        1 & x & x^2 \\
        1 & y & y^2 \\
        1 & z & z^2 \\
    \end{matrix}
\right]
$$

**方法二 专用 matrix 环境**：

| 环境 | 显示 |
|------|------|
| `pmatrix` | $\begin{pmatrix}1&2\\3&4\end{pmatrix}$ |
| `bmatrix` | $\begin{bmatrix}1&2\\3&4\end{bmatrix}$ |
| `Bmatrix` | $\begin{Bmatrix}1&2\\3&4\end{Bmatrix}$ |
| `vmatrix` | $\begin{vmatrix}1&2\\3&4\end{vmatrix}$ |
| `Vmatrix` | $\begin{Vmatrix}1&2\\3&4\end{Vmatrix}$ |

### 9.3 行列式

**方法一 `\left \right`**：

```
$$
\left|
    \begin{matrix}
        1 & x & x^2  \\
        1 & y & y^2  \\
        1 & z & z^2  \\
    \end{matrix}
\right|
$$
```

**方法二 `vmatrix`**：直接使用 `\begin{vmatrix}` ... `\end{vmatrix}`。

### 9.4 元素省略矩阵

| 命令 | 显示 | 说明 |
|------|------|------|
| `\cdots` | $\cdots$ | 横省略号 |
| `\vdots` | $\vdots$ | 竖省略号 |
| `\ddots` | $\ddots$ | 斜省略号 |

```
$$
\begin{pmatrix}
    1 & a_1 & a_2^2 & \cdots & a_1^n  \\
    1 & a_2 & a_2^2 & \cdots & a_2^n  \\
    \vdots & \vdots & \vdots & \ddots & \vdots  \\
    1 & a_m & a_m^2 & \vdots & a_m^n  \\
\end{pmatrix}
$$
```

$$
\begin{pmatrix}
    1 & a_1 & a_2^2 & \cdots & a_1^n  \\
    1 & a_2 & a_2^2 & \cdots & a_2^n  \\
    \vdots & \vdots & \vdots & \ddots & \vdots  \\
    1 & a_m & a_m^2 & \vdots & a_m^n  \\
\end{pmatrix}
$$

### 9.5 增广矩阵

使用 `\begin{array}` + `\left[` `\right]`，对齐参数：`c` 居中 / `r` 右对齐 / `l` 左对齐，`|` 插入竖线，`\hline` 插入横线。

```
$$
\left[
    \begin{array} {c c | c}
        1 & 2 & 3  \\
        \hline
        4 & 5 & 6  \\
    \end{array}
\right]
$$
```

$$
\left[
    \begin{array} {c c | c}
        1 & 2 & 3  \\
        \hline
        4 & 5 & 6  \\
    \end{array}
\right]
$$

### 9.6 表格

`\begin{array}` 可实现通用表格。`&` 分隔列，`\\` 分隔行。

```
$$
\begin{array}{c|lcr}
    n & \text{Left} & \text{Center} & \text{Right}  \\
    \hline
    1 & 0.24 & 1 & 125  \\
    2 & -1 & 189 & -8  \\
    3 & -20 & 2000 & 1+10i  \\
\end{array}
$$
```

$$
\begin{array}{c|lcr}
    n & \text{Left} & \text{Center} & \text{Right}  \\
    \hline
    1 & 0.24 & 1 & 125  \\
    2 & -1 & 189 & -8  \\
    3 & -20 & 2000 & 1+10i  \\
\end{array}
$$

---

## 相关笔记

- [[Mermaid可用图表示例]] — Obsidian 中 Mermaid 图表的语法参考

---

*整理自 LaTeX 数学公式常用语法，适用于 Obsidian 环境*
