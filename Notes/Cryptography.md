
### Cipher
- **Symmetric encryption** is a method in which the same key is used for both encryption and decryption. Consequently, this key must remain secure and never be disclosed to anyone except the intended party. 

- **Asymmetric encryption** is a method that uses two different keys: a public key for encryption and a private key for decryption.
	- **RSA** 


**Authentication** is the process of verifying the identity of the person or system you are communicating with.

**Integrity** means ensuring that data has not been altered, corrupted, or tampered with without detection.

**Confidentiality** means ensuring that information is accessible only to **authorized** people or systems.

XOR properties:
- Commutative: A ⊕ B = B ⊕ A
- Associative:  A ⊕ (B ⊕ C) = (A ⊕ B) ⊕ C
- Identity: A ⊕ 0 = A
- Self-Inverse: A ⊕ A = 0

##### Extended Euclidean Algorithm
Used to find the **multiplicative inverse** of (a) modulo (n).
$ax+ny=1$
**Table method:**
- Start: ((r,x,y)=(n,0,1)) and ((a,1,0)).
- (q) = integer quotient of the two previous remainders.
- **New row = two rows above − q × row above** (for (r,x,y)).
**Example: $(15^{-1}\pmod{26})$**

| (r)   | (q)   | (x)   | (y)    |
| ----- | ----- | ----- | ------ |
| 26    | –     | 0     | 1      |
| 15    | –     | 1     | 0      |
| 11    | 1     | −1    | 1      |
| 4     | 1     | 2     | −1     |
| 3     | 2     | −5    | 3      |
| **1** | **1** | **7** | **−4** |

**Result:** $(15^{-1}\equiv7\pmod{26})$.
If the last non-zero remainder is not 1, the inverse does not exist.


##### Finite Field: 
Set of finite integers (0, 1,...., $p-1$)  all operations modulo $p$  equals number in this field defined as $F_p$.
$p$ - prime number
Inverse elements for every element $a$:
$b_+$ -> a+$b_+$ = 0
$b_*$ -> a * $b_*$ = 1

 $a^2≡xmodp$:
- if $a$ exists $x$ is a **_Quadratic Residue_** 
- if $a$ does not exists $x$ is a **Quadratic Non-Residue**

For all elements gg in the field, there exists a unique integer d such that
$g⋅d≡1 mod  p$.
##### Ring:
all integers modulo $n$ defined as $F_p$.
$n$ - composit number 

**Fermat's theorem:**
$a^{p-1} \equiv 1 \pmod{p}$
