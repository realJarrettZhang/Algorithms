<center><b><font size=6>Factor</font></b></center>



### 1. Integer Factorization

___

​	The **Fundamental Theorem of Arithmetic** states that any positive integer greater than $1$ can be uniquely factored into a product of finitely many primes
$$
n=p_1^{c_1}p_2^{c_2}\cdots p_m^{c_m}
$$
​	Where $c_i \in \mathbb{N}_+$ and each $p_i$ is a prime.

​	To obtain the **Prime Factorization** of $n$, one may apply **Trial Division**. Enumerate each integer $d$ from $2$ to $\left\lfloor\sqrt{n}\right\rfloor$. If $d \mid n$, repeatedly divide out all factors of $d$ from $n$ and record their multiplicities. Because any composite factor will have been removed before being reached in enumeration, the method yields the valid prime factorization.

```python
# O[sqrt(n)]
def factorize(n):
    res,p=[],2
    while p*p<=n:
        if n%p==0:
            cnt=0
            while n%p==0:
                n//=p
                cnt+=1
            res.append((p,cnt))
        p+=1 if p==2 else 2
    if n>1: res.append((n,1))
    return res
```

​	Let $p$ be a prime factor of composite $n$ and consider the pseudorandom sequence $x_{k+1}=(x_k^2-1)\bmod n$ with a random seed $x_1$. Since the sequence takes at most $p$ distinct values modulo $p$, heuristically, a collision $x_i\equiv x_j\pmod p$ is expected within $O(\sqrt p)$ iterations. Then $p\mid\gcd(|x_i-x_j|,n)$, which yields a nontrivial factor of $n$ unless the $\gcd$ equals $n$; in the latter case the seed is resampled. Collisions are detected by comparing the current term with a single checkpoint updated at steps $2,4,8,\dots$, hence only $O(1)$ memory is required.

```python
def pollard_rho(n):
    if n%2==0: return 2
    while True:
        x=y=random.randint(1,n-1)
        for i in itertools.count(2):
            x=(x*x-1)%n
            if (d:=math.gcd(y-x,n))!=1: break
            if (i&(i-1))==0: y=x
        if d!=n: return d
```

```python
def factorize(n):
    def generate(n):
        if n<2: return
        if is_prime(n): yield n
        else:
            d=pollard_rho(n)
            yield from generate(d)
            yield from generate(n//d)
    return sorted(collections.Counter(generate(n)).items())
```




### 2. Greatest Common Divisor

___

​	The most commonly used algorithm for computing the greatest common divisors is the **Euclidean Algorithm**, $\gcd(a,b) = \gcd(b, a \bmod b)$, with time complexity $O[\log\min(a,b)]$

```python
def gcd(a, b):
    return gcd(b,a%b) if b else abs(a)
```

​	By extending the Euclidean algorithm, we may solve for integers $x$ and $y$ such that $\gcd(a,b) = ax + by$. Perform the following recursive computation
$$
\gcd(b, a \bmod b) = b x' + (a \bmod b) y'
$$
​	This may be rewritten as
$$
\begin{align}
\gcd(a,b) &= b x' + \left(a - b \left\lfloor \frac{a}{b} \right\rfloor\right) y' \\
&= a y' + b\left(x' - \left\lfloor \frac{a}{b} \right\rfloor y'\right)
\end{align}
$$

​	Thus, we obtain the solution:
$$
\begin{cases}
x = y' \\
y = \displaystyle x' - \left\lfloor \frac{a}{b} \right\rfloor y'
\end{cases}
$$

```python
def exgcd(a,b):
    if b==0: return a,1,0
    d,x,y=exgcd(b,a%b)
    return d,y,x-(a//b)*y
```



