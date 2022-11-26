### 稳定态Navier-Stokes方程

$$
\begin{equation}
-\mu \Delta \mathbf{u} + \mathbf{u} \cdot \nabla \mathbf{u} + \nabla p = \mathbf{f} ~~~~ \mathrm{in} ~~~~\Omega
\end{equation}
$$

不可压缩条件：

$$
\begin{equation}
\text{div}~~ \mathbf{u} = \nabla \cdot \mathbf{u} = 0, ~~~~ \mathrm{in} ~~~~ \Omega
\end{equation}
$$

齐次无滑动边界条件：

$$
\begin{equation}
u = 0, ~~~~ \mathrm{on} ~~\Gamma
\end{equation}
$$

### Galerkin-Type 弱形式N-S方程

对于给定的 $\mathbf{f}\in \bf{H}$, 我们想要找到一个 $\mathbf{u}\in\mathbf{H}_0^1(\Omega)$ 和 $p\in L_0^2(\Omega)$ 使得

$$
\begin{align}
a(\mathbf{u},\mathbf{v})+c&(\mathbf{u,u,v})+b(\mathbf{v},p)=(\mathbf{f,v}), ~~~~\mathrm{for ~~all} ~~~~\mathbf{v\in H}_0^1(\Omega)\\
&b(\mathbf{u},q)=0, ~~~~\mathrm{for ~~all} ~~q\in L_0^2(\Omega)
\end{align}
$$

其中

$$
\begin{align}
&a(\mathbf{u},\mathbf{v})=\mu \int_\Omega \nabla \mathbf{u} : \nabla \mathbf{v} d\Omega ~~~~\mathrm{for ~~all } ~~~~\mathbf{u,v\in H^1}(\Omega)\\
&b(\mathbf{v},p)=-\int_\Omega p \nabla \cdot \mathbf{v} d\Omega ~~~~ \mathrm{for~~ all } \mathbf{v\in H}^1(\Omega), ~~p\in L^2_0(\Omega)\\
&c(\mathbf{u,u,v})=\int_\Omega \mathbf{u}\cdot \nabla \mathbf{u}\cdot \mathbf{v}~~ \mathrm{for~~ all }~~~~ \mathbf{u,v\in H}^1(\Omega)
\end{align}
$$

### 问题1：弱形式的推导

下面我们来推从方程(1-3)到弱形式(4-5):

对式（1）等号两边同时点乘 $\mathbf{v\in H}_0^1(\Omega)$ , 在 $\Omega$ 范围内积分, 由此很容易得到方程左边第2项等于 $c(\mathbf{u,u,v})$ , 右边项等于 $(\mathbf{f,v})$ . 

由高维形式的向量分部积分公式, 我们有:

$$
\begin{equation}
\int_\Omega \nabla p \cdot \mathbf{v} d \Omega = \int_{\partial \Omega}p\mathbf{v}ds-\int_\Omega p\nabla \cdot \mathbf{v}d\Omega
\end{equation}
$$

由于 $\mathbf{v\in L}^2_0(\Omega)$ ，故 $\mathbf{v}=0$ on $\Gamma(=\partial \Omega)$ ，故上式第一项变为零消去，于是(1)式左边第三项对应$b(\mathbf{v},p)$ ．

对于(1)式左边第一项, 由格林公式我们有

$$
-\int_\Omega \mu \Delta \mathbf{u \cdot v } d\Omega = \int_\Omega \nabla \mathbf{u} : \nabla \mathbf{v} d\Omega -\int_{\partial \Omega}\mathbf{v}\frac{\partial \mathbf{u}}{\partial \vec{n}}ds
$$

同样由于 $\mathbf{v\in L}^2_0(\Omega)$ ，故 $\mathbf{v}=0$ on $\Gamma(=\partial \Omega)$ ，故上式右边第二项变为零消去，于是(1)式左边第一项对应 $a(\mathbf{u},\mathbf{v})$ ．

对(2)式点乘 $q\in L_0^2(\Omega)$ , 在 $\Omega$ 上积分可以直接得到(5)式.

### 问题2：在什么条件下，弱解等于强解？

书上给的是，我们需要pair $(\mathbf{u},p)$ 满足(4-5)式，且足够的光滑以至于可以满足分部积分(integration by parts(由推导过程可以看出这一点！))，并且 $(\mathbf{u},p)$ 还得是原方程组(1-3)的解.(这是必须的！)
