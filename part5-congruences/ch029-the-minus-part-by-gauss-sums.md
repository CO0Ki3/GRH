# 제29장. 가우스 합으로 보는 홀수 클래스

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제28장. 홀수 테이트 꼬임](ch028-tate-twists-and-sha.md) · 다음 장: [제30장. 합동 모듈](ch030-congruence-modules.md)

| 원제 | Odd classes by Gauss sums |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T020430--the-minus-part-by-gauss-sums__workbook.html) |
| 체감 난이도 | ★★★★★ (정수 $X$를 만드는 29.2절의 계산은 따라갈 수 있고, 29.3절은 대학원 수준이다) |
| 증명에서의 역할 | 제28장의 정리 28.3.2, 곧 "모든 소수 $\ell$, 모든 꼬임 $e<t$에서 홀수 코사이클 모듈의 길이를 한 정수 $X_{\mathrm{odd}}$로 누른다"를 가우스 합과 콜리바긴 유도자(derivative) 방법으로 증명한다 |

## 1. 개요

[제28장](ch028-tate-twists-and-sha.md)이 정의한 홀수 코사이클 모듈 $\mathrm{Sha}^{\mathrm{odd}}_\ell(E,\mathcal{O};e,n)$의 길이를, $\ell$, $\mathcal{O}$, $n$, $0\le e<t$ 전부에 대해 **하나의 정수** $X_{\mathrm{odd}}$의 부치로 위에서 누르는 것이 목표이다. 마주르–와일스의 주 추측을 쓰지 않고 한다. 방법은 세 단계다.

1. (29.1절) 코사이클을 디리클레 지표 $\psi$ 별 성분으로 분해한다. 임계(critical) 지표가 아닌 성분은 복소 켤레 조건 때문에 사라진다.
2. (29.2절) 모든 지표의 고유값을 동시에 나누는 정수 $X$를 만든다 (스티켈베르거 한계, 정리 29.2.1). 베르누이 다항식으로 쓴 정수 행렬 $T$의 행렬식이 핵심이다.
3. (29.3절) 가우스 합에서 얻은 오일러 계(Euler system)와 아르틴 상호법칙으로 "$4X^2$가 성분을 죽인다"를 보이고, 체보타레프와 유한 검출 집합으로 길이를 센다.

왜 필요한가. 증명에서 분모를 지울 때 소수 $\ell$마다 생기는 오차의 총합 $\sum t\,v_\ell(X_{\mathrm{odd}})\log\ell\le t\log X_{\mathrm{odd}}$가 $x^{O(1)}$ 크기로 억제되어야 한다. 이 장이 그 억제를 증명한다.

## 2. 배경 지식

### 2.1. 디리클레 지표와 임계성

법 $N$의 **디리클레 지표**(Dirichlet character) $\psi$는 $(\mathbb{Z}/N)^\times\to\mathbb{C}^\times$인 곱셈 준동형이다. $\psi(-1)=\pm1$이므로 짝수/홀수로 나뉜다. 꼬임 지수 $e$에 대해 $\psi(-1)=(-1)^{e+1}$이면 $e$에 **임계**라 한다. 제28장의 정의대로이다.

### 2.2. 베르누이 다항식과 허위츠 제타

$B_k(x)$는 $\frac{te^{xt}}{e^t-1}=\sum B_k(x)t^k/k!$로 정의되는 다항식이고 $B_k(0)=B_k$이다. $B_2(x)=x^2-x+\frac16$. 허위츠(Hurwitz) 제타 함수에서 $\zeta(-m,x)=-B_{m+1}(x)/(m+1)$이다. 디리클레 $L$-함수의 음의 정수에서의 값은 $L(1-k,\chi)=-B_{k,\chi}/k$로 베르누이 수로 표현된다.

### 2.3. 가우스 합과 콜리바긴 방법

**가우스 합** $g(\chi)=\sum_{x\in\mathbb{F}_p^\times}\chi(x)\zeta_p^x$는 지표와 1의 근을 섞은 합이다. 콜리바긴(Kolyvagin)의 **유도자 방법**은 소수 $p$마다 가우스 합에서 만든 "알려진 부치의 원소"로 코호몰로지 클래스를 위에서 누르는 오일러 계 방법이다. 이 장에서는 이 방법을 블랙박스에 가깝게 쓰고, 어디서 입력이 들어가는지만 짚는다.

## 3. 상세

### 3.1. 홀수 클래스의 성분 분해 (29.1절)

**(원문 문제 29.1.1)** 환 $R$에서 $2\in R^\times$이고 $\sigma$가 $R$-선형 대합이면 $M=M^{\sigma=1}\oplus M^{\sigma=-1}$이다 (사영 $(1\pm\sigma)/2$). 따라서 홀수 $\ell$, $e>0$에서 (a)~(c)를 만족하는 사상들은 $\mathrm{Sha}^{\mathrm{odd}}$와 $z(cgc)=z(g)$인 것의 직합이다.

$E\subseteq\mathbb{Q}(\mu_N)$이고 $\mathcal{O}$가 법 $N$ 지표의 값을 모두 포함한다고 하자. $\Upsilon=\chi_\ell^e\cdot(\psi\circ\chi_N)$로 두고, 지표 $\psi$의 **성분**을 $\Upsilon^{-1}$ 코사이클들로 정의한다. $z\in\mathrm{Sha}^{\mathrm{odd}}_{e,n}$마다 $z_\psi(g)=\sum_a\Upsilon(s_a)z(b(s_a,g))$로 성분 코사이클을 만들고, 지표 직교성에서 $\sum_\psi z_\psi(h)=\varphi(N)(z(chc)-z(h))$이다. 임계가 아닌 성분($\Upsilon(c)=-1$이 아닌 것)이 사라지면 합이 $h\mapsto chc$ 아래 불변이 되어 $4\varphi(N)z=0$을 얻는다.

**(문제 29.1.2)** $\chi_\ell(c)=-1$이므로 $\Upsilon(c)=-1\iff\psi(-1)=(-1)^{e+1}$, 곧 $\psi$가 $e$에 임계일 때이다.
**(문제 29.1.3)** $B_{k,\chi}=0$ ($\chi(-1)\ne(-1)^k$), $\ne0$ ($\chi(-1)=(-1)^k$)이다. 그래서 $e\ge1$에서 $L(-e,\chi)\ne0\iff\chi$가 임계이다. 임계 지표들에서만 $L$-값이 살아 있는 것이 이 장 전체의 이유이다.

### 3.2. 모든 지표를 위한 정수 하나 (29.2절)

$\beta_a=(e+2)!\,N^{e+1}B_{e+1}(a/N)$ ($0\le a<N$)로 둔다.

**(문제 29.2.1)** $(k+1)!N^kB_k(a/N)$는 정수이므로 $\beta_a\in\mathbb{Z}$이다 (폰슈타우트–클라우젠).

**(문제 29.2.2)** 법 $N$의 지표 $\chi$에 대해 $\sum_{0\le a<N}\chi(a)\beta_a=-(e+2)!(e+1)N\,L(-e,\chi)$. **직접 확인 ($N=3$, $e=1$, $\chi$ 자명).** $B_2(x)=x^2-x+\frac16$이므로 $B_2(0)=\frac16$, $B_2(\frac13)=\frac19-\frac13+\frac16=-\frac1{18}$, $B_2(\frac23)=\frac49-\frac23+\frac16=-\frac1{18}$. $(e+2)!N^{e+1}=6\cdot9=54$이므로 $\beta_0=9$, $\beta_1=\beta_2=-3$. 자명 지표 mod 3에서는 $\chi(0)=0$이므로 좌변은 $-3-3=-6$이다. 우변은 $-6\cdot2\cdot3\cdot L(-1,\chi_0)=-36L(-1,\chi_0)$이고 $L(-1,\chi_0)=\zeta(-1)(1-3)=(-\tfrac1{12})(-2)=\tfrac16$이므로 $-6$이다. 일치한다. 원문도 "양변이 $-6$"이라 쓴다.

**행렬 $T$.** $\kappa(t)=2\beta_t+(-1)^e[t=1]+[t=-1]$으로 두고 $T_{s,t}=\kappa(t/s)$ ($s,t\in(\mathbb{Z}/N)^\times$)인 정수 행렬을 만든다. (문제 29.2.4) 지표 $\psi$마다 $(\psi(t))_t$가 $T$의 고유벡터이고 고유값은 $\lambda_\psi=\sum_t\psi(t)\kappa(t)$이다. (문제 29.2.5) $\lambda_\psi=2\sum_a\psi(a)\beta_a+(-1)^e+\psi(-1)$이고, 임계이면 $2\sum\psi(a)\beta_a\ne0$, 그렇지 않으면 $2(-1)^e$이다. 보정항 $(-1)^e[t=1]+[t=-1]$이 비임계 지표에서 0이 되는 고유값을 $\pm2$로 바꿔 $\det T\ne0$을 보장한다.

**직접 계산 ($N=3$, $e=1$ — 문제 29.2.7).** $\kappa(1)=2(-3)-1=-7$, $\kappa(2)=2(-3)+1=-5$ ($2\equiv-1$). $T=\begin{pmatrix}-7&-5\\-5&-7\end{pmatrix}$. 자명 지표(임계)의 고유값 $-12$, 나머지 지표(비임계)의 고유값 $-7+5=-2$. $\det T=49-25=24=(-12)(-2)$. 원문의 값과 일치한다.

**(문제 29.2.6)** 가환환 $R$, 자유 $R$-대수 $A$, $z\in A$, $\Delta=\det_R(z|A)$이면 $\Delta\in zA$이다(케일리–해밀턴). 그래서 $z$로 죽는 $A$-가군은 $\Delta$로도 죽는다. 이를 군환 $A=\mathbb{Z}[(\mathbb{Z}/N)^\times]$에 적용해 $\det T$가 모든 $\lambda_\psi$의 배수가 된다.

**(문제 29.2.8~29.2.9)** 보로노이(Voronoi) 합동의 지표 가중판이다. $u\equiv1\pmod N$이고 $F$가 $u$와 서로소일 때 바닥 함수 합에 대해

$$(e+2)!(e+1)Nu^e\sum_{0\le a<NF}\Bigl\lfloor\frac{ua}{NF}\Bigr\rfloor a^e\chi(a)\equiv(u^{e+1}-1)\sum_{0\le a<N}\chi(a)\beta_a\pmod F.$$

원문의 확인: $N=1$, $e=1$, $u=2$, $F=5$에서 두 변이 $168$과 $3$이고 $168-3=165=5\cdot33$이므로 법 5에서 합동이다.

**정리 29.2.1 (스티켈베르거 한계).** $N,e\ge1$에 대해 정수 $1\le X\le2^{(N+e+3)^6}$가 있고 (a) 모든 소수 $\ell$에 대해 $u\equiv1\pmod N$, $\ell\nmid u$, $(u^e-1)(u^{e+1}-1)\mid X$인 $u$가 존재, (b) 모든 $u\equiv1\pmod N$, 모든 지표 $\psi$ ($\psi(-1)=-(-1)^e$)에 대해 $w\in\Lambda$가 있어 $F\mid(u^{e+1}-1)X-2w\sum\lfloor ua/NF\rfloor a^e\psi(a)$이다. 원문은 $N=3$, $e=1$에서 $X=311040$이라 쓴다. 증명에 쓰는 $X$는

$$X=((1+N)^e-1)((1+N)^{e+1}-1)((1+2N)^e-1)((1+2N)^{e+1}-1)|\det T|$$

이다. $u=1+N$, $1+2N$ 중 하나는 $\ell$과 서로소임을 쓴다.

### 3.3. 가우스 합과 오일러 계 (29.3절)

이 절은 콜리바긴의 유도자 방법을 가우스 합에 적용한다 ([Ru91], 그리고 [Liu]의 야코비 구성). 다음만 짚는다.

- **(문제 29.3.1)** $\vartheta_u(x)=\lfloor u\langle x\rangle\rfloor-\lfloor u\langle-x\rangle\rfloor$이고 $a$가 $F$와 서로소이면 $\vartheta_u(a/F)=2\lfloor u\langle a/F\rangle\rfloor-u+1$이다. 확인 ($F=5$, $u=2$): $a=1,2$에서 $\lfloor0.4\rfloor=0$, $\lfloor0.8\rfloor=0$이므로 $-1,-1$; $a=3,4$에서 $\lfloor1.2\rfloor=1$, $\lfloor1.6\rfloor=1$이므로 $+1,+1$. 원문의 $-1,-1,1,1$과 같다. 제27장의 문제 27.2.3의 바닥 함수 꼬임과 같은 구조이다.
- **(문제 29.3.2)** 순환군 위 유도자 $D=\sum_{i=1}^{M-1}i\sigma^i$는 $(\sigma-1)D=M-\mathcal{N}$을 만족한다 ($\mathcal{N}=\sum\sigma^i$). 증명은 $\sigma^M=1$을 쓴 telescoping이다: $(\sigma-1)D$에서 $2\le i\le M-1$인 $\sigma^i$의 계수는 $(i-1)-i=-1$이고 $\sigma^1$도 $-1$, $\sigma^M=1$의 계수는 $M-1$이어서 $M-\mathcal{N}$이 된다.
- **(문제 29.3.3)** 힐베르트 기호 $(-1,-1)_v$는 $v=\infty$, $2$에서 $-1$이고 홀수 $v$에서 1이다. 곱 공식 $\prod_v(a,b)_v=1$이므로 한 자리를 뺀 모든 자리에서 1이면 그 자리에서도 1이다. 전역 상호법칙의 고전적 예이다.

**정리 29.3.1.** $e,n\ge1$, $\psi$ 임계, $z$가 $\psi$의 성분에 속하면 $F=N\ell^n$이고 $u$가 정리 29.2.1(a)의 것일 때 $p\equiv1\pmod F$인 소수 위의 산술 프로베니우스 lift $\sigma$에 대해 $S_u\cdot2(u^e-1)z(\sigma)=0$ ($S_u=\sum_a\vartheta_u(a/F)a^e\psi(a)$)이다. 원문은 여기서 $wS_u=(1-\ell^e\psi(\ell))(u^{e+1}-1)X$를 쓰고 오일러 인자가 단위원이므로 $2X^2z(\sigma)=0$을 얻는다. 체보타레프 밀도 정리로 모든 원소를 프로베니우스로 실현하면 $z'=2X^2z$가 $G_{\mathbb{Q}(\mu_F)}$ 위에서 0이다. $\Upsilon(c)=-1$, $z'(c)=0$이므로 $2z'=0$이고 $4X^2$가 성분을 죽인다.

**검출 집합.** (정리 29.3.2) $N\le y$, $\ell\le y^2$이면 조건 (a),(b)를 만족하는 코사이클을 검출하는 $G_E$의 원소 집합이 $y^{20}$개 이하로 존재한다(유체론). (정리 29.3.3) $\ell>y^2$이면 오일러 계가 제공하는 원소들이 $\mathrm{Sha}^{\mathrm{odd}}_{e,n}$을 검출하며 $y^{20}$개 이하이다. (문제 29.3.4) $m$으로 죽는 가군 $Z$를 $k$개 원소가 검출하면 $\mathrm{len}\,Z\le v_\mathcal{O}(m^k)$이다. 평가 사상 $z\mapsto(z(g_1),\dots,z(g_k))$가 단사이므로 $Z\hookrightarrow\mathcal{O}_n^k$ 속에서 $m$-꼬임이다.

종합하면 $y=N+t+3$에서 $\mathrm{len}\le v_\mathcal{O}(Y_e^{y^{20}})$, $Y_e=4\varphi(N)\cdot4X_e^2$이고 (문제 29.3.5) $\prod_{0<e<t}Y_e^{y^{20}}\le2^{4y^{27}}$이다. 그래서

$$X_{\mathrm{odd}}=h_E\Bigl(\prod_{0<e<t}Y_e\Bigr)^{y^{20}}\le2^{4(N+t+3)^{27}}h_E.$$

(문제 29.3.6) 계수환을 확대해도 길이가 분기 지수 $a$배가 되어 정리 28.3.2가 모든 계수환에서 성립한다.

### 3.4. 예와 주 추측 (29.4절)

$\ell$ 홀수, $e$ 홀수일 때 주 지표 mod $\ell$의 고유값을 마주르–와일스의 정확한 값 $h_{\ell,e}(\mathbb{Q})$와 비교해 "얼마를 잃는가"를 본다.

**(문제 29.4.2) $\ell=691$, $e=11$.** $N=\ell$, $\psi=1$에서 $v_\ell(\lambda_\psi)=v_\ell(B_{e+1})+1+v_\ell((e+2)!)$. $B_{12}=-691/2730$이므로 $v_{691}(B_{12})=1$, $13!$에는 691이 없으므로 $v(\lambda)=1+1+0=2$이다. 한편 $h_{691,11}(\mathbb{Q})=1$이다. **(문제 29.4.3)** $(\ell-1)\nmid(e+1)$이면 차이가 정확히 $1+v_\ell((e+2)!)+v_\ell(e+1)$이다. 여기서는 $1+0+0=1$로 $2-1=1$과 일치한다. 곧 이 방법은 주 추측이 주는 정확한 값보다 약간(소수 하나 정도) 더 잃지만 그 손실은 한 정수로 통제된다.

**(문제 29.4.1)** $\ell=N=37$, $e=1$, $\psi=\omega^j$ ($j$ 짝수)에서 $v_{37}(\lambda_\psi)$는 $j=30$에서 2, $j=34$에서 0, 그 외 1이다. $j=30$의 값은 제27장의 비정규 쌍 $(37,32)$를 쿠머 합동으로 반영한다.

원문은 마지막에 증명 데이터에서 $N=q_1d=x^{O(1)}$이고 $\log h_E=x^{O(1)}$, $t=5r=x^{O(1)}$이므로 $\log X_{\mathrm{odd}}=x^{O(1)}$이며 제103장의 분모 오차 항 $t\,v_\ell(X_{\mathrm{odd}})$의 $\log\ell$ 가중합이 $t\log X_{\mathrm{odd}}=x^{O(1)}$임을 적는다.

### 3.5. 돌아보기 (29.5절)

29.5.1은 정리 29.2.1, 29.3.1~29.3.3으로 한 정수 $Y$를 만드는 증명 재구성이고, 29.5.2는 "$X$의 합동은 임계 지표만 다루는데 길이 한계는 $\mathrm{Sha}^{\mathrm{odd}}$ 전체를 덮는 이유"를 묻는다. 힌트: 정의의 홀수 조건 (d)가 임계가 아닌 성분을 없애 임계 성분만으로 전체의 소멸자를 얻게 한다.

## 4. 직관과 비유

범인(홀수 코사이클)이 너무 많아서 하나하나 잡을 수 없다. 이 장의 전략은 (1) 범인을 소속(지표)별로 분류하고, (2) 소속마다 흔적(가우스 합)이 남는 사건들(소수 $p$)에서 정보를 모아 "범인은 반드시 $4X^2$번 이내에 체포된다"는 보편 기한을 정하고, (3) 필요한 수사 건수(검출 집합)를 센다. 기한 $X$는 소속별 기한의 최소공배수 같은 역할을 하며, 모든 소수 $\ell$를 한꺼번에 덮는다.

## 5. 증명 전체에서의 위치

- 정리 28.3.2(이 장에서 증명)는 [제103장](../part9-theorem-c/ch103-denominators-of-projections-to-lifts.md), [제104장](../part9-theorem-c/ch104-clearing-a-projection-two-classes.md), [제107장](../part9-theorem-c/ch107-the-cost-of-a-clearing-operator.md), [제108장](../part9-theorem-c/ch108-auxiliary-primes-even-classes-at-no-cost.md)에서 분모 오차를 통제하는 입력이다.
- 입력: [제28장](ch028-tate-twists-and-sha.md)의 정리 28.1.2(마주르–와일스)와 정의 28.3.1, [제27장](ch027-denominators-and-sha.md)의 스티켈베르거 원소와 문제 27.2.3, 27.2.8.
- 이 장의 파라미터 $N=q_1d$는 [제37장](../part6-data/ch037-the-data.md)의 데이터에서 온다.

## 6. 믿고 쓰는 것

- 콜리바긴/루빈의 오일러 계 방법 ([Ru91], [Liu]의 야코비 유도자 코사이클과 프로베니우스–관성 비교)는 구성의 세부를 원문이 인용으로 처리한다.
- 체보타레프 밀도 정리, 아르틴 상호법칙, 스티켈베르거 인수분해, 힐베르트 기호의 곱 공식은 고전이다.
- Lean 대응으로 원문은 `New.OddPart.exists_detecting_points_cocycles`, `New.exists_length_shaOdd_le`, `New.OddPart.exists_isStickelbergerBound` 등을 든다.

## 7. 여담

- 보로노이 합동은 베르누이 수의 합동식을 바닥 함수 합으로 나타낸 고전적 결과이다. 원문은 이 장에서 그것의 지표 가중판이 증명의 열쇠라 밝힌다.
- 이 장이 정수 $X$의 크기로 얻는 지수 27은 $y^{20}\cdot y^6$이 곱해진 결과의 흔적이다(문제 29.3.5). 최적화한 값이 아니라 충분한 값이다.
