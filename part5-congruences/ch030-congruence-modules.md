# 제30장. 합동 모듈

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제29장. 가우스 합으로 본 홀수 류](ch029-the-minus-part-by-gauss-sums.md) · 다음 장: [제31장. 아이젠슈타인 합동과 셀머 류](ch031-eisenstein-congruences-and-selmer-classes.md)

| 원제 | Congruence modules |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T014100--congruence-modules__workbook.html) |
| 체감 난이도 | ★★★☆☆ (30.1~30.3은 계산 위주, 30.4의 히다 정리는 대학원 수준) |
| 증명에서의 역할 | 정사영의 분모를 지우는 비용을 **합동 모듈**로 재는 방법을 익히고, 레벨 1의 무게 12, 24에서 직접 계산한다. 증명 한 단계("세타 리프트 상으로의 정사영의 분모 소거")의 모형이다 |

## 1. 개요

증명의 한 단계는 "좋은 형식들에 제한한 세타 리프트의 상(image)으로의 직교 정사영의 분모를 지우는 연산자"를 요구한다. 이 장은 그 문제의 가장 단순한 모형, 즉 **헥케 고유공간들의 합으로의 정사영**을 다룬다. 이 정사영의 비용은 얼마이고 무엇이 비용을 결정하는가? 전체 격자 위에서의 답이 **합동 모듈**(congruence module)이다. 원문은 레벨 1, 무게 12에서 $\mathbb{Z}/691$, 무게 24에서 판별식 $D=144169$인 이차체에서 두 뉴폼의 합동이 나온다고 계산한다. 30.4절은 가장 어려운 입력인 히다(Hida) 정리를 소개한다. 첨점 고유 형식의 합동 소수가 수반(adjoint) $L$-값으로 검출된다는 내용이다.

## 2. 배경 지식

### 2.1. 격자와 사영

벡터공간 $V=V_1\oplus V_2$를 두 부분공간으로 쪼개면 각 벡터를 $v=v_1+v_2$로 나누는 사영 $\pi_1,\pi_2$가 있다. 정수 구조(격자 $\Lambda$)가 있을 때, $\pi_1$이 $\Lambda$를 $\Lambda$ 안으로 보내지 않을 수 있다. 그 어긋남이 이 장의 주제이다.

### 2.2. 모듈러 형식 레벨 1

$\mathrm{SL}_2(\mathbb{Z})$ 위 무게 $k$의 모듈러 형식의 공간 $M_k$는 아이젠슈타인 급수 $E_k$와 첨점 형식 공간 $S_k$의 직합이다. 헥케 연산자 $T_n$이 작용하고, 정규화된 고유 형식 $f=\sum a(n)q^n$은 $a(1)=1$이며 $a(n)$이 $T_n$ 고유값이다. 무게 12에서는 $S_{12}=\mathbb{C}\Delta$ ($\Delta$는 라마누잔의 델타)이다.

### 2.3. 합동

두 고유 형식 $f,g$의 계수가 어떤 소수(아이디얼) $\mathfrak{p}$에 대해 모든 $n$에서 $a_n(f)\equiv a_n(g)\pmod{\mathfrak{p}}$이면 $f$와 $g$는 $\mathfrak{p}$에서 **합동**이다. 유명한 예가 라마누잔의 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$이다.

## 3. 상세

### 3.1. 합동 모듈의 정의와 성질 (30.1절)

$\mathcal{O}$는 데데킨트 정역, $V=V_1\oplus V_2$, $\Lambda\subset V$는 격자이다.

$$\mathrm{C}(\Lambda;V_1):=\pi_1(\Lambda)\big/(\Lambda\cap V_1).$$

**(원문 문제 30.1.1)** $\pi_1(\Lambda)=V_1\cap(\Lambda+V_2)$이고

$$\mathrm{C}(\Lambda;V_1)\cong\Lambda\big/\bigl((\Lambda\cap V_1)\oplus(\Lambda\cap V_2)\bigr)\cong\mathrm{C}(\Lambda;V_2).$$

곧 $\Lambda$가 두 성분의 직합이 아닌 정도를 재는 유한 꼬임 모듈이고 양쪽에서 같다. 사영이 정수 구조를 보존하는 것과 이 모듈이 0인 것이 동치이다.

**(문제 30.1.2)** $(\Lambda+\pi_1(\Lambda))/\Lambda\cong\mathrm{C}(\Lambda;V_1)$이므로 제27장의 문제 27.1.5의 분모 비용 $\log[M+T(L):M]$에서 $T=\pi_1$, $L=M=\Lambda$로 두면 비용이 정확히 이 모듈의 크기이다. $\mathcal{O}=\mathbb{Z}$이면 $c\,\pi_1(\Lambda)\subseteq\Lambda$인 최소 양의 정수 $c$는 모듈의 **지수**(exponent)이다.

**(문제 30.1.4) 가장 작은 예.** $\Lambda=\{(a,b)\in\mathbb{Z}^2:a\equiv b\pmod N\}$, $V_1=\mathbb{Q}e_1$이다. $\pi_1(\Lambda)=\mathbb{Z}e_1$ (임의의 $a$를 고르고 $b=a$로 두면 $(a,a)\in\Lambda$ 이므로), $\Lambda\cap V_1=\{(a,0):a\equiv0\ (N)\}=N\mathbb{Z}e_1$. 따라서 $\mathrm{C}(\Lambda;V_1)\cong\mathbb{Z}/N$이다. 한편 $\Lambda=\mathbb{Z}^2$이면 $\pi_1(\Lambda)=\Lambda\cap V_1$이므로 0이다. "두 성분이 법 $N$에서 붙어 있는" 격자가 합동 모듈 $\mathbb{Z}/N$을 낳는다는 것이다. 이것이 합동의 가장 단순한 그림이다.

**(문제 30.1.3)** $T=\mathrm{diag}(0,5,5,10)$에서 첫 좌표 사영 $e_0$는 이미 $\mathbb{Z}^4$를 보존하지만 $\mathbb{Z}[T]$ 속의 다항식으로 구현하려면 $c\,e_0$가 필요하고 최소 $c=50=(0-5)(0-10)$이다. 곧 헥케 대수 안에서 사영을 구현하는 비용은 다른 고유값들과의 차이의 곱이다.

**헥케 대수.** 유한 집합 $X$ 위의 $\mathcal{O}$-대수 $\mathbf{T}\subseteq\prod_x\mathcal{O}$가 점들을 분리한다고 하자. $x$의 **합동 아이디얼**은 $\mathfrak{c}_x=\{t(x):t\in\mathbf{T},\,t(y)=0\ (y\ne x)\}$이다. (문제 30.1.5~30.1.6) $\mathfrak{c}_x$는 $\mathrm{C}(\Lambda;V_x)$를 소멸시키고, DVR이면 길이가 $\dim V_x\cdot\min v(\mathfrak{c}_x)$ 이하이다. $\Lambda\cong\mathbf{T}$이면 $\mathrm{C}(\Lambda;V_x)\cong\mathcal{O}/\mathfrak{c}_x$이다. 예를 들어 $\mathbf{T}=\{(a,b):a\equiv b\ (N)\}$이면 $\mathfrak{c}_x=N\mathbb{Z}$이다.

**쌍대성 (문제 30.1.7~30.1.8).** 완전 쌍 $\langle,\rangle$이 있고 $V_1\perp V_2$이면 $\pi_1(\Lambda)=(\Lambda\cap V_1)^\vee$이고 $\mathrm{C}(\Lambda;V_1)\cong(\Lambda\cap V_1)^\vee/(\Lambda\cap V_1)$, 곧 **판별식 모듈**이다. $f$가 $\Lambda\cap V_1$의 기저이면 $\mathrm{C}\cong\mathcal{O}/\langle f,f\rangle$. **직접 확인.** $\Lambda=\mathbb{Z}^2$ (점곱), $V_1=\mathbb{Q}(1,1)$, $V_2=\mathbb{Q}(1,-1)$이다. $\Lambda\cap V_1=\mathbb{Z}(1,1)$이고 $\langle(1,1),(1,1)\rangle=2$이므로 합동 모듈은 $\mathbb{Z}/2$이다. 직접 보아도 $\pi_1(1,0)=(\tfrac12,\tfrac12)$이므로 $\pi_1(\Lambda)=\mathbb{Z}(\tfrac12,\tfrac12)$이고 $\mathbb{Z}(1,1)$ 위의 지수 2이다.

### 3.2. 무게 12의 아이젠슈타인 직선 (30.2절)

$M_k(\mathbb{Z})=M_k\cap\mathbb{Z}[[q]]$이고 $E_k=1-\frac{2k}{B_k}\sum\sigma_{k-1}(n)q^n$이다. $B_{12}=-691/2730$이다.

**(문제 30.2.1)** $M_{12}(\mathbb{Z})=\mathbb{Z}E_4^3\oplus\mathbb{Z}\Delta$.

**(문제 30.2.2) 합동 모듈 $\mathbb{Z}/691$.** $E_4^3=1+720q+\cdots$이고 $E_{12}=1+\frac{65520}{691}q+\cdots$이므로 $E_4^3=E_{12}+c\Delta$에서 $q$ 계수를 비교해 $c=720-\frac{65520}{691}=\frac{497520-65520}{691}=\frac{432000}{691}$. 곧

$$E_4^3=E_{12}+\frac{432000}{691}\Delta.$$

$\Delta$ 성분으로의 사영 $\pi_\Delta$는 $E_4^3\mapsto\frac{432000}{691}\Delta$, $\Delta\mapsto\Delta$이고 $\gcd(432000,691)=1$이므로 $\pi_\Delta(M_{12}(\mathbb{Z}))=\frac1{691}\mathbb{Z}\Delta$이다. 그래서

$$\mathrm{C}(M_{12}(\mathbb{Z});\mathbb{Q}\Delta)\cong\mathbb{Z}/691.$$

이 691이 베르누이 수 $B_{12}$의 분자이고, 제27장의 $A^{(679)}\ne0$(691-유수 군의 성분)과 같은 소수이다.

**(문제 30.2.3) 일반 무게.** 짝수 $k\ge4$에서 아이젠슈타인 직선의 합동 모듈은 $\mathbb{Z}/N_k$, $N_k=\mathrm{num}(B_k/2k)$이다. $k=4,6,8,10,14$에서 $N_k=\pm1$, $|N_{16}|=3617$, $|N_{22}|=77683=131\cdot593$, $|N_{24}|=236364091=103\cdot2294797$이다. 증명 개요: 사영은 상수항을 읽는 $g\mapsto a_0(g)E_k$이고 상수항 1인 정수 형식이 있으므로 $a_0(M_k(\mathbb{Z}))=\mathbb{Z}$이다. $E_k$의 계수 $-2k/B_k$가 정수화되려면 분모 $N_k$가 필요하다.

**(문제 30.2.4) 헥케 대수.** $\mathbf{T}_{12}=\{(a,b)\in\mathbb{Z}^2:a\equiv b\ (691)\}$, 그래서 $\Delta$의 합동 아이디얼은 $691\mathbb{Z}$이다. 힌트: $\tau(2)=-24$, $\sigma_{11}(2)=2049$이므로 차이 $2049+24=2073=3\cdot691$이고, $\tau(3)=252$, $\sigma_{11}(3)=177148$이므로 차이 $176896=256\cdot691$이다. $\gcd(2073,176896)=691$이다. 이것이 라마누잔의 합동 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$의 처음 두 경우이다. (문제 30.2.5) 그래도 $M_{12}(\mathbb{Z})$는 $\mathbf{T}_{12}$ 위에서 랭크 1의 자유 가군이 **아니다.**

### 3.3. 무게 24의 두 뉴폼 (30.3절)

$S_{24}$는 2차원이고 두 정규화 고유 형식은 유리수 계수가 아니다. $D=144169$ (소수, $D\equiv1\pmod{24}$), $K=\mathbb{Q}(\sqrt D)$, $\mathfrak{p}=\sqrt D\,\mathcal{O}$로 둔다.

**(문제 30.3.1~30.3.2)** $S_{24}(\mathbb{Z})=\mathbb{Z}g_1\oplus\mathbb{Z}g_2$, $g_1=\Delta E_4^3-696\Delta^2=q+195660q^3+\cdots$, $g_2=\Delta^2=q^2-48q^3+\cdots$. $T_2g_1=20468736\,g_2$, $T_2g_2=g_1+1080g_2$이다. 따라서 $T_2$의 특성다항식은 $x^2-1080x-20468736$이다.

**직접 확인.** 판별식은 $1080^2+4\cdot20468736=1166400+81874944=83041344$이고 $24^2D=576\cdot144169=83041344$이므로 $=24^2D$. 근은 $\lambda_\pm=540\pm12\sqrt D$이다. 정규화 고유 형식 $f_\pm=g_1+\lambda_\pm g_2$이다.

**(문제 30.3.3~30.3.4)** $\mathbf{T}_{24}=\mathbb{Z}[T_2]$이고 $S_{24}(\mathbb{Z})=\mathbf{T}_{24}g_2$는 랭크 1 자유 가군이다. 그래서 합동 아이디얼은 $(\lambda_+-\lambda_-)\mathcal{O}=24\sqrt D\,\mathcal{O}$이고 $\mathrm{C}(\Lambda;Kf_+)\cong\mathcal{O}/24\sqrt D\,\mathcal{O}$이다. **(문제 30.3.5)** $a_n(f_+)\equiv a_n(f_-)\pmod{24\sqrt D}$이고, 2와 3은 $K$에서 분해되며 길이는 $\mathfrak{p}$에서 1, 2 위의 각 소수에서 3, 3 위의 각 소수에서 1이다. 원문은 분기 소수 $\mathfrak{p}$에서의 합동이 흥미로운 것이고, 2와 3은 무게 24보다 작아서 아래 히다 정리의 범위 밖이라고 쓴다.

### 3.4. 히다의 항등식 (30.4절)

어떤 소수가 첨점 고유 형식의 합동 모듈에 나타나는가? $f\in S_k$가 정규화 고유 형식이고 $\Lambda=S_k(\mathbb{Z})\otimes\mathcal{O}$이다. 페테르손 내적에 대해 헥케 연산자가 자기수반이므로 $Y$는 $f$의 직교 여공간이고 정사영은 $g\mapsto\frac{\langle g,f\rangle}{\langle f,f\rangle}f$이다 (문제 30.4.1). 따라서 $\mathrm{C}(f)\cong J_f/\mathcal{O}$이고 $J_f$는 $\langle g,f\rangle/\langle f,f\rangle$ ($g\in S_k(\mathbb{Z})$)들이 생성하는 모듈이다. $f=f_+$이면 $J_f=(24\sqrt D)^{-1}\mathcal{O}$이다. 정사영의 분모는 $\langle f,f\rangle$로 나누는 데서 온다.

**랭킨 공식과 수반 $L$-함수.** (문제 30.4.2, 식 30.4.1) $\langle f,f\rangle=\frac{(k-1)!}{2^{2k-1}\pi^{k+1}}L(\mathrm{Sym}^2f,k)$ (랭킨의 방법). $f=\Delta$이면 양변이 $1.0353620568\ldots\times10^{-6}$이라고 원문이 적는다. **주기 다항식.** $r_f(X)=\int_0^{\mathrm{i}\infty}f(z)(X-z)^{k-2}dz$의 짝수/홀수 부분이 마닌(Manin) 정리에 따라 상수 $\omega_f^\pm$ 곱 유리수 계수 다항식이고, $\Delta$에서는 $\omega^+(\frac{36}{691}(X^{10}-1)+X^2-3X^4+3X^6-X^8)$, $\omega^-(4X^9-25X^7+42X^5-25X^3+4X)$이다. 문제 30.4.3은 이 다항식들이 $P(X)+X^{10}P(-1/X)=0$을 만족함을 묻는다. $X^{10}-1$을 보면 $P(-1/X)X^{10}=(-1)^{10}X^{-10}\cdot X^{10}\cdots$ 식으로 직접 확인되는 코바운더리 조건이다. 점검: $P=X^{10}-1$이면 $X^{10}P(-1/X)=X^{10}(X^{-10}-1)=1-X^{10}=-P$이다.

**정리 30.4.1 (Hida).** $\eta_f=\langle f,f\rangle/(\mathrm{i}\,\Omega_f^+\Omega_f^-)\in K$이고 $\mathfrak{p}$가 $p>k$인 소수 위에 있으면 $\mathrm{C}(f)\otimes\mathcal{O}_\mathfrak{p}\ne0\iff\eta_f\in\mathfrak{p}\mathcal{O}_\mathfrak{p}$.

즉 **합동 소수는 수반 $L$-값의 대수적 부분의 분자에서 읽힌다.** 원문은 이를 입력으로 쓰고(레벨 1 경우, Hida, Ribet, [Gh]) 증명 윤곽을 소개한다. 완전 쌍이 있는 포물선 코호몰로지 격자에 문제 30.1.8(ii)을 적용한다. 계산 예: $\Delta$에서는 $\widetilde\eta_\Delta=-2^{-10}$이고, $X^{10}$ 계수 $(36/691)\widetilde\Omega^+$로 바꾸면 691에서 부치 1이다. $f_+$에서는 $N_{K/\mathbb{Q}}(\widetilde\eta_f)/D=1/(2^{61}3^85^2\cdot7\cdot11\cdot17\cdot19)$이어서 $v_\mathfrak{p}(\widetilde\eta_f)=1$이다. 이는 앞의 직접 계산 $\mathfrak{p}$에서 길이 1과 일치한다. 이런 크기 계산은 PARI/GP로 했다고 원문이 적는다.

**전체 격자와의 비교.** 부분 집합 $I\subseteq X$에 대한 고유공간들의 합으로의 사영은 $\mathrm{C}(\Lambda;V_1)$이 장애이고 $\bigcap_{x\in I}\mathfrak{c}_x$가 이를 소멸시킨다. 홀수 $\ell$에서 정리 28.1.1, 28.1.2가 셀머(Selmer) 길이와 베르누이 분자를 연결하고, 제32장의 정리 32.3.1이 한 고유 형식의 합동 길이를 셀머 길이로 누른다고 원문이 예고한다. 증명은 이 단계에서 정사영 연산자를 지정된 정수 형식들에 시험하고 그 행렬식의 $\ell$진 부치로 비용을 재며(정의 103.1.5, 제104장), 이는 Lean의 `ClearsProjection`, `denominatorLe_clearingBound` 등에 해당한다고 원문이 적는다.

**연습.** $k=16,18,20,22,26$에서 $S_k$는 정규화 고유 형식 $f_k$ 하나로 생성되고 $a_\ell(f_k)\equiv1+\ell^{k-1}\pmod{N_k}$이다 (아이젠슈타인 합동).

### 3.5. 돌아보기 (30.5절)

30.5.1은 아이젠슈타인 직선의 합동 모듈이 $\mathbb{Z}/N_k$임을 증명하라는 것이고, 30.5.2는 그람 행렬 $\mathrm{diag}(2,1)$인 격자($\Lambda=\mathbb{Z}e_1\oplus\mathbb{Z}e_2$, $V_i=\mathbb{Q}e_i$)에서 합동 모듈과 판별식 모듈을 비교하라는 것이다. 이 쌍은 판별식이 2이므로 $\Lambda$ 위 완전 쌍(자기 쌍대)이 아니다. 이 점이 "어느 단계가 쌍의 완전성을 쓰는가"의 답과 연결된다.

## 4. 직관과 비유

두 사람이 팔짱을 끼고 걷는다고 하자. 각자의 위치를 따로 측정하려면 팔짱을 풀어야 하는데, 풀 때 생기는 "어긋남의 크기"가 합동 모듈이다. $\Lambda=\{(a,b):a\equiv b\ (N)\}$는 두 사람이 $N$ 간격 눈금에서만 함께 서 있을 수 있는 경우이고 어긋남이 $\mathbb{Z}/N$이다. 무게 12에서 아이젠슈타인 급수와 $\Delta$는 691으로 "팔짱을 끼고" 있다. 그 691이 정확히 $\Delta$로 사영할 때 지불하는 분모이다.

## 5. 증명 전체에서의 위치

- 문제 30.1.1, 30.1.2는 [제97장](../part9-theorem-c/ch097-compressions-and-false-lifts.md)과 [제104장](../part9-theorem-c/ch104-clearing-a-projection-two-classes.md)에서, 문제 30.1.4는 [제106장](../part9-theorem-c/ch106-congruences-bounded-by-lengths.md)에서, 문제 30.2.2는 [제31장](ch031-eisenstein-congruences-and-selmer-classes.md)과 [제99장](../part9-theorem-c/ch099-products-span.md)에서 쓰인다.
- [제27장](ch027-denominators-and-sha.md)의 분모 비용(문제 27.1.5)과 정리 27.2.2, [제28장](ch028-tate-twists-and-sha.md)의 정리 28.1.1, 28.1.2가 입력이다. 이후 [제32장](ch032-pseudocharacters-and-the-length-bound.md)이 합동 길이를 셀머 길이로 누른다.

## 6. 믿고 쓰는 것

- 히다 정리(정리 30.4.1, 레벨 1)는 문헌 [Hi1; Hi2], [Ri], [Gh]에서 가져오는 입력이다.
- 랭킨 공식(30.4.1), 마닌 정리, 쿠자기어(Kohnen–Zagier)의 $\Delta$ 주기 다항식은 인용이다. $\widetilde\eta$의 수치는 PARI/GP 계산이다.

## 7. 여담

- 691은 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$로 라마누잔이 발견한 합동의 법으로 유명하다. 이 장에서는 같은 숫자가 $B_{12}$의 분자, 아이젠슈타인 직선의 합동 모듈 $\mathbb{Z}/691$, 그리고 제27장의 유수 군 성분으로 한꺼번에 등장한다.
- $D=144169$는 원문에서 소수라고 명시한다($D\equiv1\pmod{24}$).
