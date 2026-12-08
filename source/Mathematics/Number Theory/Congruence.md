<center><b><font size=6>Congruence</font></b></center>



### 1. Modular Arithmetic

___

​	In **the Set of Equivalence Classes Modulo** $n$, $\mathbb{Z}/n\mathbb{Z}=\{a+n\mathbb{Z}\mid a\in\mathbb{Z}\}=\{[a]_n\mid 0\leqslant a\leqslant n-1\}$, define addition and multiplication modulo $n$
$$
[a]_n+[b]_n=[a+b]_n\\
[a]_n\times[b]_n=[a\times b]_n
$$

​	The structure $(\mathbb{Z}/n\mathbb{Z}, +)$ forms a **Finite Abelian Group** of order $n$. Similarly, $((\mathbb{Z}/n\mathbb{Z})^\times,\times)$ is also a finite abelian group, whose elements are all classes in $\mathbb{Z}/n\mathbb{Z}$ represented by integers $a$ coprime to $n$
$$
(\mathbb{Z}/n\mathbb{Z})^\times=\{[a]_n\in\mathbb{Z}/n\mathbb{Z}\mid\gcd(a,n)=1\}
$$

​	$|(\mathbb{Z}/n\mathbb{Z})^\times|=\varphi(n)$, the **Euler Totient Function**
$$
\varphi(n)=n\times\prod_{\text{prime}\ p\mid n}\left(1-\frac1p\right)
$$

```python
# Factorization-based computation of phi(n)
def phi(n):
    val,p=n,2
    while p*p<=n:
        if n%p==0:
            val-=val//p
            while n%p==0: n//=p
        p+=1
    if n>1: val-=val//n
    return val
```

```python
# O(nloglog n) sieve method
def phiTable(n):
    phi=[0]*(n+1)
    if n>=1: phi[1]=1
    for i in range(2,n+1):
        if phi[i]==0:
            for j in range(i,n+1,i):
                if phi[j]==0: phi[j]=j
                phi[j]-=phi[j]//i
    return phi
```

​	A nonempty closed subset of a finite group is a **Subgroup**. Thus, subgroups may be generated via closure. For a group $(S, \oplus)$ and any element $a \in S$
$$
a^{(k)}=\bigoplus_{i=1}^ka=\underbrace{a\oplus a\oplus\cdots\oplus a}_k\\
\langle a \rangle:=\{a^{(k)}\mid k\geqslant1\}
$$

​	The size of the generated subgroup $(\langle a\rangle, \oplus)$ equals the **Order** of the generator $a$
$$
|\langle a \rangle|=\text{ord}(a):=\min\{k\in\mathbb{N}_+\mid a^{(k)}=a^{(0)}\}
$$



### 2. Linear Congruence

---

​	For any positive integers $a$ and $n$, in $\mathbb{Z}/n\mathbb{Z}$ we have $a^{(k)} = ka \bmod n$, and
$$
\langle a \rangle=\langle\gcd(a,n)\rangle=\{0,\gcd(a,n),2\gcd(a,n),\cdots,n-\gcd(a,n)\}\\
|\langle a \rangle|=n/\gcd(a,n)
$$

​	By Bezout’s identity, there exist $x^\prime$ and $y^\prime$ such that $\gcd(a,n)=ax^\prime+ny^\prime$. The congruence $ax\equiv b\pmod n$ is solvable if and only if $\gcd(a,n)\mid b$. In that case, it has exactly $\gcd(a,n)$ distinct solutions modulo $n$
$$
\displaystyle x_i=\frac{bx^\prime+in}{\gcd(a,n)}\bmod n
\qquad i=0,1,\cdots,\gcd(a,n)-1
$$

```python
# O[logn+gcd(a,n)]
def solve_linear_congruence(a,b,n):
    a,b=a%n,b%n
    d,x,_=exgcd(a,n)
    if b%d: return []
    n//=d
    return [(b//d)*x%n+i*n for i in range(d)]
```



### 3. Chinese Remainder Theorem

---

​	Let $n = n_1 n_2 \cdots n_k$ with $n_i$ pairwise coprime. For any $a\in\mathbb{Z}/n\mathbb{Z}$, define $a_i = a \bmod n_i \in \mathbb{Z}/n_i\mathbb{Z}$. There is a bijection:
$$
a\leftrightarrow(a_1,a_2,\cdots,a_k)
$$
​	Algebraically,
$$
\mathbb{Z}/n\mathbb{Z}\cong\prod_{i=1}^k\mathbb{Z}/n_i\mathbb{Z}
$$

​	For a **System of Linear Congruences**
$$
\left\{\begin{matrix}
x\equiv a_1\pmod{n_1}\\ 
x\equiv a_2\pmod{n_2}\\ 
\vdots\\
x\equiv a_k\pmod{n_k}\\ 
\end{matrix}\right.
$$
​	With pairwise coprime $n_i$, the solution is obtained as follows:

* Compute $n=n_1n_2\cdots n_k$
* For each $i$

  * Compute $m_i=n/n_i$
  * Compute the modular inverse $m_i^{-1}\pmod{n_i}$
  * Compute $c_i=m_im_i^{-1}$
* The solution is $x\equiv\sum_{i=1}^ka_ic_i\pmod n$

```python
def crt(k,a,n):
    prod,res=1,0
    for i in range(k):
        prod*=n[i]
    for i in range(k):
        m=prod//n[i]
        _,inv,_=exgcd(m,n[i])
        res+=a[i]*m*inv
    return res%prod
```



### 4. Modular Exponentiation

---

​	**Euler’s Theorem** states that for any integer $n > 1$
$$
\forall a\in(\mathbb{Z}/n\mathbb{Z})^\times,a^{\varphi(n)}\equiv1\pmod n
$$

​	For a prime $p$, this gives **Fermat’s Little Theorem**
$$
\forall a\in(\mathbb{Z}/p\mathbb{Z})^\times,a^{p-1}\equiv1\pmod p
$$

​	Euler’s theorem can be extended to compute $a^k\bmod n$ for arbitrary $a,n$
$$
a^k=\begin{cases}
a^{k\bmod\varphi(n)}&\gcd(a,n)=1\\
a^k&\gcd(a,n)\ne1,k<\varphi(n)\\
a^{k\bmod\varphi(n)+\varphi(n)}&\gcd(a,n)\ne1,k\geqslant\varphi(n)
\end{cases}\pmod n
$$

​	If $\text{ord}(g)=|(\mathbb{Z}/n\mathbb{Z})^\times|$, then generator $g$ is called a **Primitive Root**, and $(\mathbb{Z}/n\mathbb{Z})^\times$ is cyclic. Primitive roots modulo $n$ exist if and only if $n=1,2,4,p^e,2p^e$ where $p$ is an odd prime and $e\in\mathbb{N}_+$. The number of primitive roots is $\varphi(\varphi(n))$

​	If $g$ is a primitive root of $(\mathbb{Z}/n\mathbb{Z})^\times$, then for any $a\in (\mathbb{Z}/n\mathbb{Z})^\times$ there exists $\text{ind}_g(a)$ such that $g^{\text{ind}_g(a)}\equiv a\pmod n$. This $\text{ind}_g(a)$ is the **Discrete Logarithm** of $a$, modulo $n$, to the base $g$
$$
x\equiv y\pmod{\varphi(n)}\Leftrightarrow g^x\equiv g^y\pmod{n}
$$

​	The **Baby-Step Giant-Step Algorithm** is a classic method for computing discrete logarithms. For $g^x\equiv a\pmod n$, set $x=i\lceil\sqrt{n}\rceil-j$. The equation becomes $g^{i\lceil\sqrt{n}\rceil}=ag^j$. For all $j$ in the range $0\sim\lceil\sqrt{n}\rceil-1$, store $ag^{j}\bmod n$ in a hash table. Then enumerate all $i$ in the range $0\sim\lceil\sqrt{n}\rceil$, compute $g^{i\lceil\sqrt{n}\rceil}\bmod n$, query the hash table for a matching value of $ag^j$, and update the solution accordingly.

```python
# O[sqrt(n)] compute the smallest non-negative solution
def baby_step_giant_step(g,a,n):
    a,t=a%n,math.isqrt(n)+1
    if a==1%n: return 0
    table,val={a:0},a
    for j in range(1,t):
        val=val*g%n
        table[val]=j
    g,val=pow(g,t,n),1
    for i in range(1,t+1):
        val=val*g%n
        j=table.get(val)
        if j is not None: return i*t-j
    return None
```

