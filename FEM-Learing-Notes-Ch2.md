# Ch2 The Finite Element Problem and the Div-Stability Condition

上一节我们已经介绍了Naver-Stikes方程的Galerkin弱形式, 下面那我们考虑他的离散形式: 

### 2.1. The Discrete Finite Element Problem

$$
\begin{align}
a(\mathbf{u^h},\mathbf{v^h})+c&(\mathbf{u^h,u^h,v^h})+b(\mathbf{v^h},p^h)=(\mathbf{f,v^h}), ~~~~\mathrm{for ~~all} ~~~~\mathbf{v^h\in V}_0^h(\Omega)~~~~(2.1)\\
&b(\mathbf{u^h},q^h)=0, ~~~~\mathrm{for ~~all} ~~q^h\in S_0^h(\Omega)~~~~(2.2)
\end{align}
$$

其中 $\mathbf{u^h}\in \mathbf{V_0^h}, ~~p^h\in S_0^h(\Omega)$, 如果 $\mathbf{V_0^h}\subset\mathbf{H_0^1}(\Omega), ~~ S_0^h\subset L_0^2(\Omega)$, 则我们称由公式(2.1-2.2)定义的FEM为保结构的(conforming), 否则称为非保结构的(nonconforming). 

remark: 后面我们会介绍, 仅仅是conforming的是不够的, 对于方程的稳定性、有效估计是不充分的, 因此下面需要引入Div-Stability的条件.

由Soblev空间的性质, 我们可以将 $p^h$ 和 $\bf u^h$ 写成由对应空间内的基函数表达的形式. 由此可以将方程(2.1-2.2)写成J+K个方程，只需要求一个线性系统, 这里并不想赘述，可以直接看书第10页. 

需要注意的地方是, (**因为我泛函学的比较差**), 需要回顾一下Soblev空间的相关知识, 是否这俩空间是可以由基函数表示的.

### 2.2 The Div-Stability Conditions

这一节中给出了许多不等式, 老师说是要记的, **感觉很多可以由泛函空间的性质推出来, 这里挖个坑之后填**, 这里只是一一列出: 

$$
\begin{align}
|a(\mathbf{u^h,v^h})|\leq\kappa_a|{\bf u^h}|_1|{\bf,v^h}|_1, ~~~~ {\rm for ~~~~all} ~~{\bf u^h,v^h}\in{\bf V^h_0} ~~~~(2.3)\\
|b(\mathbf{v^h,}q^h)|\leq\kappa_b|{\bf v^h}|_1||q^h||_0, ~~~~ {\rm for ~~~~all} ~~{\bf v^h}\in{\bf V^h_0}, ~~q^h \in S_0^h ~~~~(2.4)\\
|c(\mathbf{w^h,u^h,v^h})|\leq\kappa_c|{\bf w^h}|_1|{\bf u^h}|_1|{\bf,v^h}|_1, ~~~~ {\rm for ~~~~all} ~~{\bf w^h, u^h,v^h}\in{\bf V^h_0} ~~~~(2.5)
\end{align}
$$

以上三个条件都与连续性, 有界性相关, 其中 $\kappa_a,\kappa_b,\kappa_c$ 均为正参数.

第四个, (弱)矫顽力条件: 

$$
\sup_{0\neq v^h\in Z^h} \left( \frac{a({\bf z^h,v^h})}{|{\bf v^h}|_1} \right)\geq \gamma_a |{\bf z^h}|_1 ,~~~~~ {\rm for ~~~~ all }~~~~{\bf z^h\in Z^h} ~~~~(2.6)
$$

其中 $\gamma_a>0$ 且与 $h$ 无关.

$$
{\bf Z^h=v^h\in V_0^h: }b({\bf v^h},q^h)=0 ~~~~{\rm for ~~~~all}~~~~q^h \in S_0^h
$$
称为离散自由散度函数构成的子空间.

#### LBB条件(inf-sub条件)

$$
\sup_{0\neq v^h\in V^h_0} \left( \frac{b({\bf v^h},q^h)}{|{\bf v^h}|_1} \right)\geq \gamma ||q^h||_0 ,~~~~~ {\rm for ~~~~ all }~~~~q^h\in S^h_0 ~~~~(2.7)
$$

其中 $\gamma>0$ 且与 $h$ 和所有的 $q^h\in S^h_0$ 无关. 

方程(2.7)也可以写作下面的形式: 

$$
\inf_{0\neq q^h\in S^h_0}\sup_{0\neq v^h\in V^h_0} \left( \frac{b({\bf v^h},q^h)}{|{\bf v^h}|_1||q^h||_0 } \right)\geq \gamma,~~~~~ {\rm for ~~~~ all }~~~~q^h\in S^h_0 ~~~~(2.8)
$$

**Remark**:  LBB条件是非常重要的, 它与方程的div-stability息息相关, 它保证了当 $h\rightarrow 0$时, 离散格式的螺旋性(solenoidal, 其大概可以理解为无散度, $\nabla \cdot u =0$ )可以得到原函数的螺旋性. 因此我们需要选取合适的方法，使得离散形式的解确实是稳定收敛到真解的, 比如定义未知压力场和速度场的交错网格(staggered meshes).

### 2.3 误差估计

上一节中介绍的Galerkin弱形式的解的唯一性, 由下列不等式保证: 

$$
\frac{\kappa_c ||f||_{-1}}{\mu^2}<1
$$

即, 只有data ${\bf f}$ 充分小或者 viscosity(粘性系数) $\mu$充分大时, 才能保证解的唯一性. 

然而, 当Galerkin弱形式解不唯一时，也有讨论的必要. 因此, 我们引入非奇异分支解的概念, 懒得写了, 在书的第14页. 

无论是唯一解还是非奇异分支解, 都有如下的误差估计式: 

$$
\begin{align}
|{\bf u-u^h}|_1\leq C_1\inf_{\bf v^h\in V_0^h}|{\bf u-v^h}|_1 +C_2 \Theta \inf_{q^h\in S_0^h}||p-q^h||_0 ~~~~(2.16)\\
|p-p^h|_0\leq C_3\inf_{\bf v^h\in V_0^h}|{\bf u-v^h}|_1 +C_2 \inf_{q^h\in S_0^h}||p-q^h||_0 ~~~~(2.16)
\end{align}
$$

其中 

$$
\Theta = \sup_{\bf z^h\in Z^h, ~~z\in Z,|z^h|_1=1} \inf_{\bf z\in Z}|{\bf z-z^h}|_1. 
$$

我们称其为空间 ${\bf Z^h}$ 和 $\bf Z$ 之间的"夹角".

上述误差分析的不等式可由 ${\bf H^1_0}(\Omega)\timesL_0^2(\Omega)$ 的图范数相关理论得到, (泛函还是挺有用的, 不过我懒得证了)