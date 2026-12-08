<center><b><font size=6>Prime</font></b></center>



### 1. Density of Primes

___

​	For real number $x>0$ , let $\pi(x)$ denote the number of primes not exceeding $x$ . It satisfies the estimate
$$
\lim_{x\rightarrow\infty}\frac{\pi(x)}{x/\ln x}=1
$$


### 2. Primality Testing

___

​	The simplest method is **Trial Division**: test whether any integer in $[2,\sqrt{n}]$ divides $n$ , in $O(\sqrt{n})$ time.

```python
def is_prime(n):
    if n<4: return n>1
    if n%2==0 or n%3==0: return False
	return all(n%i and n%(i+2) for i in range(5,math.isqrt(n)+1,6))
```

​	Consider the converse of Fermat’s little theorem. For a candidate $n$ , choose several random bases $a\in\{2,\cdots,n-2\}$ ; if $a^{n-1}\equiv1\pmod n$ holds for all of them, declare $n$ prime. This is the **Fermat Primality Test**. Because of Carmichael numbers, its false-positive rate cannot be eliminated by adding more bases.

```python
def fermat(n,k=20):
    if n<3 or n%2==0: return n==2
    for _ in range(k):
        a=random.randint(2,n-2)
        if math.gcd(a,n)!=1 or pow(a,n-1,n)!=1:
            return False
    return True
```

​	We therefore invoke a consequence of **Hensel’s lemma**: if $p$ is an odd prime and $e\geqslant1$ , then
$$
x^2\equiv1\Leftrightarrow x\equiv\pm1\pmod{p^e}
$$
​	Taking $e=1$ and the contrapositive, if an odd integer $n>1$ has a nontrivial square root of 1 modulo $n$, then $n$ is composite. To test whether $a^{n-1}\equiv1\pmod n$, we write $n-1=2^t u$ with $t\geqslant1$ and $u$ odd, compute $x_0=a^u \bmod n$, and then squaring the result $t$ times successively.

​	Consider the sequence $\langle a^u, a^{2u},\dots,a^{2^{t-1}u},a^{n-1}\rangle$ . Once a term equals $\pm 1$ , all subsequent terms equal $1$. Hence exactly four cases arise:

-   $\langle\cdots,d\rangle$ with $d\ne 1$ : $a$ is a witness to the compositeness of $n$ (by Fermat’s little theorem)
-   $\langle 1,1,\cdots,1\rangle$ : $a$ is not a witness
-   $\langle\cdots,-1,1,\cdots,1\rangle$ : $a$ is not a witness
-   $\langle\cdots,d,1,\cdots,1\rangle$ with $d\ne\pm 1$ (a nontrivial square root of $1$) : $a$ is a witness

​	This is the **Miller–Rabin Test**. With $s$ bases, it runs in $O(s\log n)$ modular multiplications. For $n\in[1,2^{32})$, the bases $\{2,7,61\}$ suffice for a deterministic result.

```python
base=[2,325,9375,28178,450775,9780504,1795265022]
def miller_rabin(n):
    if n<3 or n%2==0: return n==2
    t=(n-1&1-n).bit_length()-1
    def witness(a):
        cur=pow(a,(n-1)>>t,n)
        if cur in (1,n-1): return False
        return all((cur:=cur*cur%n)!=n-1 for _ in range(t-1))
    return not any(witness(a) for a in base if a%n)
```



### 3. Prime Sieves

___

​	Given an integer $n$, find all primes in $[2,n]$.

​	The **Sieve of Eratosthenes** scans $x=2,3,\cdots,n$. If $x$ is unmarked when reached, no integer in $[2,x-1]$ divides it, so $x$ is prime; its multiples $2x,3x,\dots,\lfloor n/x\rfloor x$ are then marked as composite.

```python
# O(nloglogn)
def eratosthenes(n):
    if n<2: return []
    is_prime=[True]*(n+1)
    is_prime[0]=is_prime[1]=False
    for i in range(2,math.isqrt(n)+1):
        if is_prime[i]:
            # Multiples below i^2 were already marked in earlier iterations
            is_prime[i*i::i]=[False]*len(range(i*i,n+1,i))
    return [i for i in range(2,n+1) if is_prime[i]]
```

​	Even with the standard optimization (marking from $x^2$), the sieve of Eratosthenes still marks some composites more than once. The **Linear Sieve** avoids this: each composite $m$ is generated exactly once, as $m=xp$, where $p$ is the smallest prime factor of $m$.

```python
def linear_sieve(n):
    spf,primes=[0]*(n+1),[]
    for i in range(2,n+1):
        if spf[i]==0:
            spf[i]=i
            primes.append(i)
        for p in primes:
            if p>spf[i] or i*p>n: break
            spf[i*p]=p
    return primes,spf
```

