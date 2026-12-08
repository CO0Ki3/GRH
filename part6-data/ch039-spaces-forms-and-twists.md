# 제39장. 소점, 무게, 틀 공간

> 상위 문서: [GRH 워크북 해설](../README.md) · 제6부 데이터, 공간, 주 부등식
> 이전 장: [제38장. 데이터의 존재](ch038-existence-of-the-data.md) · 다음 장: [제40장. 원천 형식, 목표 형식, 꼬임](ch040-source-forms-target-forms-and-twists.md)

| 원제 | Places, weights and framed spaces |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T040100--spaces-forms-and-twists__workbook.html) |
| 체감 난이도 | ★★★★☆ (정의가 두껍지만 문제 39.2.5, 39.3 의 수치 예는 손으로 따라올 수 있음) |
| 증명에서의 역할 | 사슬을 이루는 에르미트 공간 $Y_j,W_j$ 와 그 위 형식의 무게(디아그램), 정수성을 재는 "게이지"를 정의한다 |

## 1. 개요

[제37장](ch037-the-data.md)은 숫자(크기)를, [제38장](ch038-existence-of-the-data.md)은 그 존재를 다뤘다. 이 장부터 그 숫자들이 **구체적인 대상**(군, 공간, 무게)이 된다. 세 가지를 한다.

1. **선택된 소점**(chosen places)에서 유한군 $\bar G=\prod\mathrm{GL}_r(k_w)$ 와 그 위의 좋은 멱등원 $e_0$ 를 정의해, 어떤 종류의 형식을 남길지 정한다.
2. 사슬의 각 단계의 **에르미트 공간**과 그 **틀**(frame)을 구체적으로 만든다. $Y_j=X_j\perp S_j$ (정부호 부분 + 끈), $W_j$, $V_j$.
3. 각 리프트의 **무게**(Young 도형)와, 형식 값의 $p$-진 정수성을 재는 **게이지**(gauge)를 정의한다.

이후 [제40장](ch040-source-forms-target-forms-and-twists.md)이 원천/목표 형식과 비틀림을, [제41장](ch041-theta-lifts-and-the-target-lattice.md)이 세타 리프트와 목표 격자를 만든다. 이 장은 그 무대이다.

## 2. 배경 지식

### 2.1. 에르미트 형식과 유니터리 군

복소수의 내적처럼 $h(y,y')=y^*Jy'$ ($y^*$ 는 켤레 전치)로 주어지는 것이 **에르미트 형식**이다. 이것을 보존하는 가역 행렬 $\gamma$ ($\gamma^*J\gamma=J$)들의 군이 **유니터리 군** $U(V)$ 이다. 실수 위의 내적과 직교군의 복소판이다. 형식이 양수 정부호이면 "길이가 항상 양수", 부호 $\varepsilon$ 에 $-1$ 이 섞이면 "길이가 음수일 수 있는" 부정부호이다.

### 2.2. 아델 틀(adelic frame)

공간 $V=E^n$ 의 **아델 틀**은 모든 무한 소점에서 $x^*Jx=\mathrm{diag}(\varepsilon)$, 모든 유한 소점에서 $x^*Jx=I_n$ 이 되는 $x\in\mathrm{GL}_n(\mathbb A_E)$ 이다. 쉽게 말해 "모든 소점에서 동시에 직교 정규 기저를 잡아 두는" 것이다. 틀이 항상 있는 것은 아니다. 국소 에르미트 형식의 분류 [Sch]에 따르면 틀의 존재 조건은 (무한 소점에서) $J$ 의 음의 고유값 개수가 $\varepsilon$ 의 $-1$ 개수와 같고, $\bar w=w$ 인 유한 소점에서 $\det J$ 가 $E_w$ 의 노름이어야 한다.

### 2.3. 영 도형과 가중치

$U(n)$ 의 지배적 무게는 $\lambda_0\ge\lambda_1\ge\cdots\ge\lambda_{n-1}$ 인 정수 수열이다. 영 도형(Young diagram)으로 그린다. 높이 $h$ 인 열의 개수 $\beta(h)=\lambda_{h-1}-\lambda_h$ 와 행렬식 지수 $c=\lambda_{n-1}$ 로 $\lambda_i=c+\sum_{i<h<n}\beta(h)$ 이다.

## 3. 상세

### 3.1. 선택된 소점과 $\bar G$, $e_0$ (1절)

$E$ 의 유한 소점 $w$ 가 $\pi_M$ 을 나누면 **선택된**(chosen) 소점이라 한다. $\mathcal M$ 은 그 집합, $\mathcal M_i$ 는 $p_i$ 위의 것($i=0,1$). 잔여체 $k_w$ 에 대해
$$\bar G:=\prod_{w\in\mathcal M}\mathrm{GL}_r(k_w)=\bar G_0\times\bar G_1 .$$

**레이블과 그린의 지표.** 차수 $r$ 의 **레이블**은 상수항이 $0$ 이 아닌 무제곱(squarefree) $r$ 차 일계수 다항식이다. 그린(Green)의 매개화로 레이블 $c$ 마다 $\mathrm{GL}_r(k_w)$ 의 기약 지표 $\Xi_c$ 와 중심 멱등원 $e_c:=(\Xi_c(1)/|\mathrm{GL}_r(k_w)|)\sum_g\overline{\Xi_c(g)}g$ 가 있다. 레이블들의 족 $(c_w)$ 이 **좋다**(good)는 것은 $i=0,1$ 에 대해 $w\in\mathcal M_i$ 인 어떤 $c_w$ 도 $z^{q_2}=1$ 인 근 $z\in k_w$ 를 갖지 않고, 적어도 하나의 $c_w$ 는 기약이고 위수 $|k_w|^r-1$ 인 근을 갖는 것이다. $e_0\in\mathbb C[\bar G]$ 는 좋은 족들의 $\bigotimes_we_{c_w}$ 의 합이다. 다른 레이블은 서로 동치가 아닌 기약 지표를 주므로 각 항은 서로 직교하는 중심 멱등원이고 그 합도 중심 멱등원이다.

(원문 문제 39.1.1) 각 $i=0,1$ 에 대해 $p_i$ 위의 선택된 소점은 정확히 $f$ 개이고 $|k_w|=p_i$. 그리고 $\log\mathcal N\le(rt)^2f\log M$ ($\mathcal N$ 은 큰 군 $\prod_w\mathrm{GL}_{rt}(k_w)$ 의 위수, $rt=5r^2$). 이 값은 $x^{O(1)}$ 이다. 이유: $p_i\equiv1\pmod{q_1d}$ 이므로 $E$ 에서 완전 분해되고(문제 37.2.3) $[E:K]=f$ 이다. $|\mathrm{GL}_n(\mathbb F_q)|<q^{n^2}$ 이므로 $\log|\mathrm{GL}_{rt}(k_w)|<(rt)^2\log p_i$. 합치면 $\log\mathcal N<(rt)^2f\log M$ 이다. 이 $\mathcal N$ 이 단일 리프트의 사영의 "지움 경계"(clearing bound)에 들어간다(원문: 정의 103.1.2).

### 3.2. 공간들 (2절)

[제37장](ch037-the-data.md)의 $k=r+1-m$, $t=5r$, $n_j=k+j(t+1)$ 를 쓴다.

**틀 있는 공간.** 부호 $\varepsilon\in\{\pm1\}^n$ 와 틀 $x$ 를 갖춘 $V=E^n$ 를 틀 있는 공간(framed space)이라 한다. **아델 유니터리 군** $G_\varepsilon:=\prod_{\tau\in\Phi}U(\varepsilon)\times G_f$ 는 $\varepsilon$ 에만 의존하고 $J$ 나 틀에는 의존하지 않는다. 틀은 **유리 부분군** $\Gamma(V)=\{x^{-1}\gamma x:\gamma\in U(V)(E^+)\}\subset G_\varepsilon$ 를 통해서만 들어온다. 이 원소들이 $V$ 의 **유리점**이다.

- (문제 39.2.1) $\gamma^*J\gamma=J$ 이면 $x^{-1}\gamma x\in G_\varepsilon$ 이고 $\gamma\mapsto x^{-1}\gamma x$ 는 단사 군 준동형이다. 힌트: $g=x^{-1}\gamma x$ 에 대해 각 소점에서 $g^*(x^*Jx)g$ 를 계산한다. 곧 $g^*(x^*Jx)g=x^*\gamma^*J\gamma x=x^*Jx$ 이므로 $g$ 는 $x^*Jx$ ($=\mathrm{diag}(\varepsilon)$ 또는 $I_n$) 를 보존한다.
- **표준 격자**: $\{y\in E^n:x_f^{-1}y\in\hat{\mathcal O}^n\}$. **표준 격자 안정자**: $K^\circ(V)=G_f\cap\mathrm{GL}_n(\hat{\mathcal O})$.
- (문제 39.2.2) $g\mapsto x_fgx_f^{-1}$ 는 $G_f$ 에서 $\{h:h^*Jh=J\}$ 위로의 동형이고 $K^\circ(V)$ 를 $x_f\hat{\mathcal O}^n$ 의 안정자로 보낸다.
- (문제 39.2.3) **분해 소점에서의 모습**: $\bar w\ne w$ 이면 $w,\bar w$ 밖에서 자명한 $G_f$ 의 원소는 $(a,(a^*)^{-1})$ ($a\in\mathrm{GL}_n(E_w)$) 이고 $K^\circ(V)$ 에 속할 필요충분조건은 $a$ 가 정수환 위 가역인 것이다. 곧 분해 소점에서 유니터리 군은 $\mathrm{GL}_n$ 처럼 보인다([제33장](../part5-congruences/ch033-galois-representations-black-box.md) 문제 33.1.1과 같은 현상).

**표준 정부호 공간.** $J=I_n$, 부호 모두 $+1$, $x=I_n$. $X_j$ 는 계수 $n_j$ 의 표준 정부호 공간이다.

**공간 $Y_j$ ([제37장](ch037-the-data.md) 3.3절).** $Y_j=X_j\perp S_j$ ($j<m$), $Y_m=E^{n_m-1}$. $S_j$ 의 기저 $f_0,\dots,f_{s_j-1}$ ($s_j=m-1-j$) 는 짝 $h(f_i,f_{s_j-1-i})=1$ 이고 $s_j$ 가 홀수이면 가운데에서 $h(f_i,f_i)=-N$. 부호는 $-1$ 이 정확히 $\lceil s_j/2\rceil$ 개이다.

**유한 틀을 만드는 법(요약).** 유한 틀은 세 유한 아델 $\pi_N$ ($\pi_N\bar\pi_N=N$), 고정된 $\mathfrak a$, $u_j:=(\mathfrak a/\bar{\mathfrak a})^{\lceil(m-j)/2\rceil}$ ($u_j\bar u_j=1$) 로 격자를 지정해 만든다. **등급 기저**(graded basis)는 $X_j$ 의 기저는 그대로 두고, $s_j$ 가 짝수이면 $f_i$ 를 $i<s_j/2$ 에서 $u_j\mathfrak a^{-1}f_i$, $i\ge s_j/2$ 에서 $u_j\bar{\mathfrak a}f_i$ 로 바꾼다. $s_j$ 가 홀수이면 $f_i$ 를 $u_jf_i$ 로, $X_j$ 의 마지막 기저 $e$ 를 $e/\bar\pi_N+u_jf_{(s_j-1)/2}/N$ 으로 바꾼다. 이 기저의 행렬 $B_j$ 에 대해 틀을 $B_jk$ ($k\in\mathrm{GL}(\hat{\mathcal O})$, 선택된 소점에서 환원이 단위행렬) 꼴로 잡는다.

(문제 39.2.4) $s_j$ 가 홀수일 때 $e'$ 를 $e$ 를 대체한 벡터, $c=(s_j-1)/2$ 라 하면 $h(e',e')=0$, $h(e',u_jf_c)=h(u_jf_c,e')=-1$ 이다. 등급 기저의 그람 행렬은 정수 성분이고 행렬식은 $(-1)^{\lceil s_j/2\rceil}$ 이다. 곧 단위 행렬식이므로 가역(unimodular)이다.

**(원문 문제 39.2.5) 가장 작은 경우에서 직교 정규 기저를 직접 만들기.** $\nu\in\hat{\mathcal O}^\times$, $\nu\bar\nu=-1$ 이라 하자. $s_j=1$ 일 때 $e'$ 와 $g=u_jf_0$ 가 마지막 두 등급 기저 벡터이고 $h(e',e')=0$, $h(e',g)=h(g,e')=-1$, $h(g,g)=-N$ 이다. 이때
$$v_1=g-\tfrac{N+1}2e',\qquad v_2=\nu\bigl(g-\tfrac{N-1}2e'\bigr)$$
이 직교 정규임을 확인하자.

- $h(v_1,v_1)=h(g,g)-\tfrac{N+1}2\bigl(h(g,e')+h(e',g)\bigr)+\bigl(\tfrac{N+1}2\bigr)^2h(e',e')=-N-\tfrac{N+1}2(-2)+0=-N+N+1=1$.
- $h(v_2,v_2)=\bar\nu\nu\bigl[-N-\tfrac{N-1}2(-2)\bigr]=(-1)(-N+N-1)=(-1)(-1)=1$.
- $h(v_1,v_2)=\nu\bigl[h(g,g)-\tfrac{N-1}2h(g,e')-\tfrac{N+1}2h(e',g)+0\bigr]=\nu\bigl[-N+\tfrac{N-1}2+\tfrac{N+1}2\bigr]=\nu\cdot0=0$.

(그리고 두 벡터가 $e',g$ 와 같은 $\hat{\mathcal O}$-격자를 생성한다는 점은 변환 행렬의 행렬식이 단위임으로 확인된다. 원문은 이를 확인하라고만 한다.) 곧 "끈 끝의 홀수 가운데 벡터가 있는 격자도 정수 계수로 직교 정규 기저가 있다"는 구체적 증거이다.

$s_j=2$ 일 때는 $g_0,g_1$ ($h(g_0,g_1)=1$) 과 $\beta+\bar\beta=1$ 인 $\beta\in\mathcal O_E$ (예: $\beta=(1+\sqrt{-d})/2$) 에 대해 $g_0+\beta g_1$, $\nu(g_0-\bar\beta g_1)$ 이 직교 정규이고 같은 격자를 생성한다.

**일반론(정리 39.2.1).** $\mathrm{GL}_n(\hat{\mathcal O})$ 의 모든 에르미트 행렬은 $k^*k$ ($k\in\mathrm{GL}_n(\hat{\mathcal O})$) 꼴이다. 이는 에르미트 격자의 국소 이론 [Jac]에 기대며 $E$ 가 원시 5040제곱근을 포함한다는 사실이 쓰인다.

- (문제 39.2.6) $k_0\in\mathrm{GL}_n(\hat{\mathcal O})$ 이면, 선택된 소점들에서의 환원이 $k_0$ 와 같은 $k\in\mathrm{GL}_n(\hat{\mathcal O})$, $k^*k=I_n$ 이 있다(힌트: 분해 소점에서 $(a,(a^*)^{-1})$ 를 쓴다. $p_0,p_1$ 이 $E$ 에서 분기하지 않으므로 선택된 소점이 다른 선택된 소점의 켤레일 수 없다).
- (문제 39.2.7) $j<m$ 에 대해 선택된 소점에서 환원이 단위행렬이고 $B_jk$ 가 유한 소점에서 직교 정규인 $k$ 가 있다.
- (문제 39.2.8) 그런 $k,k'$ 에 대해 $k^{-1}k'\in K^\circ(Y_j)$ 이고 선택된 소점에서 환원이 단위행렬이다.

**부호와 $W_j$, $V_j$.** $Y_j$ 의 틀 지표 $i$ 가 부호 $-1$ 인 것은 $k+j\le i<r$ 이고 $i-k-j$ 가 짝수일 때이며 그 외에 $+1$ 이다. 예: $Y_0$ 는 $0,\dots,k-1$ 에서 $+1$ 이고 $k$ 부터 부호가 교대된다. $1\le j\le m$ 에서 $W_j=E^r$ 는 부호 $\varepsilon_i=+1$ ($0\le i<k+j-1$), 그 외 $-1$, 그람 행렬 $\mathrm{diag}(\varepsilon)$, 틀은 무한 소점에서 $I_r$, 유한 소점에서 양의 지표에 $1$, 음의 지표에 $\nu$ 인 대각행렬이다. $V_j$ 는 계수 $r+t$ 의 표준 정부호 공간이다. (문제 39.2.9) $W_j$ 의 음의 부호는 정확히 $r-(k+j-1)=m-j$ 개이다. $r=(k-1)+m$ 이므로 계산은 한 줄이다.

### 3.3. 간격과 리프트의 무게 (3절)

간격 $\Delta:=2r^8$, 리프트 $j$ 의 무게 $\kappa_j(\tau):=\kappa(\tau)+(j+\tfrac12)\Delta$. 모든 공간 $Y_0,W_1,\dots,W_m$ 는 계수 $r=(k-1)+m$ 이고, 모든 무한 소점 $\tau$ 에서 같은 **하리시-찬드라 매개변수**
$$\varsigma_\tau(i)=\begin{cases}\tfrac k2-1-i,&0\le i\le k-2,\\ -\kappa(\tau)-l\Delta=\tfrac\Delta2-\kappa_l(\tau),&i=k-2+l,\ 1\le l\le m\end{cases}$$
를 쓰고 공간마다 부호만 다르다. (문제 39.3.1) 이 수열은 순감소한다. 앞부분은 $k/2-1$ 에서 $1-k/2$ 로 내려가고($k$ 는 짝수), 뒷부분은 $-\kappa-\Delta,\dots,-\kappa-m\Delta$. 이음새에서 $\kappa(\tau)+\Delta>k/2$ 이면 감소한다.

**정의 39.3.1 (데이터의 도형).** $\beta(\tau,1)=a$ ($\tau\in\Phi_a$), 아니면 $0$. $\beta(\tau,k)=\kappa_1(\tau)-\lfloor(k+t+1)/2\rfloor$. $h>k$ 이고 $(t+1)\mid(h-k)$ 이면 $\beta(\tau,h)=\Delta-(t+1)$. 그 밖에는 $0$. ($k\asymp x^5$ 이므로 첫 두 경우는 서로소이고 $k+t+1<\Delta<\kappa_1$ 이라 모두 $\ge0$.)

**정의 39.3.2.** $X_j$ 위의 무게는 열 개수 $\beta(\tau,h)$ ($1\le h<n_j$) 와 행렬식 지수 $c_0=0$, $c_j=\lfloor n_{j-1}/2\rfloor-\kappa_j(\tau)$ ($j\ge1$) 로 정해지는 $U(n_j)$ 의 지배적 무게이다. 그 도형은 길이가 같은 행들의 블록으로 이루어진다(원문의 도식: 첫 행 1개는 $\beta(\tau,k)+(j-1)D$ ($\tau\in\Phi_a$ 이면 $+a$), 이어서 행 $k-1$ 개는 같은 길이, 이어서 $t+1$ 개씩의 블록들이 $(j-1)D,(j-2)D,\dots,D,0$ ($D=\Delta-t-1$)).

(문제 39.3.2) $X_0$ 의 무게는 $\tau\in\Phi_a$ 에서 $(a,0,\dots,0)$, 그 외에서 $0$.

**(원문의 형식적 수치 예) 직접 계산해 보기.** $k=4$, $t=5$, $\Delta=8$, $a=3$, $\tau\in\Phi_a$ 에서 $\kappa_j(\tau)=12+8j$ 라 하자. $n_0=4$, $n_1=k+(t+1)=10$, $n_2=16$.

- 열 개수: $\beta(1)=3$. $\beta(4)=\kappa_1-\lfloor(4+5+1)/2\rfloor=20-5=15$. $h>4$, $6\mid h-4$ 인 $h=10,16,\dots$ 에서 $\beta(h)=\Delta-(t+1)=2$. 나머지 $0$.
- $X_1$: $c_1=\lfloor n_0/2\rfloor-\kappa_1=2-20=-18$. $h<10$ 의 열 개수는 $\beta(1)=3$, $\beta(4)=15$ 만 있다. $\lambda_i=c_1+\sum_{i<h<10}\beta(h)$ 에서 $\lambda_0=-18+3+15=0$, $\lambda_1=\lambda_2=\lambda_3=-18+15=-3$, $\lambda_4,\dots,\lambda_9=-18$. 곧 $(0,-3,-3,-3)$ 다음 $-18$ 이 여섯 개. 원문과 같다.
- $X_2$: $c_2=\lfloor n_1/2\rfloor-\kappa_2=5-28=-23$. 이제 $h<16$ 이므로 $\beta(10)=2$ 도 들어온다. $\lambda_0=-23+3+15+2=-3$, $\lambda_1,\lambda_2,\lambda_3=-23+15+2=-6$, $\lambda_4,\dots,\lambda_9=-23+2=-21$, $\lambda_{10},\dots,\lambda_{15}=-23$. 곧 $(-3,-6,-6,-6)$ 다음 $-21$ 이 여섯 개, $-23$ 이 여섯 개. 원문의 "$-21$ 여섯 개, $-23$ 여섯 개"와 같다.

이 계산이 "사슬을 한 칸 오를 때마다 $t+1=6$ 개의 새 행이 생기고 그 길이는 $D=\Delta-t-1$ 씩 늘어난다"는 구조를 보여 준다.

### 3.4. 게이지 (4절)

형식은 위 무게의 **와일 가군**(Weyl module) $A_\lambda$ 값을 취한다(제40장). 그 값의 $p$-진 정수성을 어떻게 재는가.

**정의 39.4.1.** $y$ 는 $n\times n$ 부정원 행렬, $R$ 은 가환환. $\lambda$ 의 **채움**(filling)은 도형의 각 칸에 $\{0,\dots,n-1\}$ 의 지표를 넣은 것(순서 조건 없음). 그 **소행렬식 곱**은 각 열(높이 $h$)에 대해 그 열의 지표들을 행으로 하고 처음 $h$ 개를 열로 하는 $y$ 의 소행렬식을 곱한 것이다. $M_\lambda(R)$ 은 소행렬식 곱들의 $R$-생성공간이다. 열이 위에서 아래로 엄격히 증가하고 행이 약하게 증가하는 채움들이 **표준** 집합을 이룬다 [DEP]. $z\in\mathrm{GL}_n(R)$ 의 작용 $(z\cdot\xi)(f):=\det(z)^{\lambda_{n-1}}\xi(f(zy))$. $A_\lambda$ 는 $R=\mathbb C$ 일 때 이 사상들의 공간이다.

**정의 39.4.2 (게이지).** 소수 $p$ 와 환 사상 $\eta:\mathbb C\to\mathbb C_p$ 에 대해, CM 유형으로 정해지는 $\Phi_\tau$ 로부터 소점 $w_{\eta,\tau}\mid p$ 가 정해진다. $g\in G_f$ 는 $\tau$ 성분이 $w_{\eta,\tau}$-성분인 족을 통해 $\mathbb C_p$ 위 좌표 벡터에 작용한다. 와일 벡터 $\omega$ 의 $g$ 에서의 **게이지** $\|\omega\|_g$ 는 $g^{-1}\cdot\eta(\omega)$ 의 좌표 중 절댓값이 가장 큰 것이다. 형식 $\varphi$ 의 $\eta$ 에서의 **가치가 $c$ 이상**은 모든 $g$ 에서 $\|\varphi(g)\|_g\le p^{-c}$ 이고, **정수적**은 가치가 $0$ 이상이다.

(문제 39.4.1) 표준 채움을 바꿔도 좌표가 정수 행렬(역행렬도 정수)로만 바뀌므로 게이지는 변하지 않는다. (문제 39.4.2) $k\in G_f$ 의 $w_{\eta,\tau}$ 성분들이 정수환 위 가역이면 $\|\omega\|_{gk}=\|\omega\|_g$. 특히 $k\in G_f\cap\mathrm{GL}_n(\hat{\mathcal O})$ 에 대해 성립한다. 힌트: $(gk)^{-1}=k^{-1}g^{-1}$ 이고 $k,k^{-1}$ 의 행렬식이 단위이다. 이는 이후 격자의 정수성이 선택된 틀에 의존하지 않음을 보장한다.

원문은 린(Lean) 대응(`Data.IsChosen`, `Data.e₀`, `Data.chosenGL`, `Data.spaceY`, `Data.spaceW`, `Data.gap`, `Data.liftWeight`, `Data.columnCount`, `Data.weightX`, `weylGauge`, `Tableau`, `BasisTableau` 등)을 자세히 나열한다.

### 3.5. 복습 문제 (5절)

문제 39.5.1: $j<m$ 에 대해 $Y_j$ 의 무한 틀은 고정하고 유한 틀을 허용된 다른 것으로 바꾸면 표준 격자와 선택된 소점에서 그 안정자의 환원, 유리 부분군은 어떻게 되는가. 원문 힌트는 새 틀을 옛 틀과 유니터리 정수 행렬의 곱으로 쓰고 선택된 소점에서 환원한 뒤 $x^{-1}\gamma x$ 에 대입하라는 것이다. 이 해설은 풀이하지 않는다.

## 4. 직관과 비유

이 장은 **연극 무대 설치**이다. 소점과 멱등원 $e_0$ 는 "관객석에 앉을 배역(형식의 종류)을 거르는 체", 에르미트 공간들은 "층층이 올라가는 무대 세트(사슬)", 무게의 영 도형은 "각 층 배우들의 대본(어떤 표현 값을 갖는가)", 게이지는 "대본이 정수(깨끗한 글씨)로 쓰였는지 재는 자"이다. 공간의 틀은 "무대 바닥에 그린 눈금"이고, 눈금을 바꿔 그려도 연극의 내용(유리점, 게이지)은 변하지 않는다는 것이 문제 39.2.8과 39.4.1이다.

## 5. 증명 전체에서의 위치

- 문제 39.1.1은 [제40장](ch040-source-forms-target-forms-and-twists.md), 제47, 61, 67, 70, 98, 103장에서, 문제 39.2.3은 제40장에서, 문제 39.2.9는 제92, 99장에서, 문제 39.3.1은 제92장에서, 정의 39.3.1은 제68, 71, 77, 78, 79, 83, 87, 88장, 제103장 정의 103.1.3에서, 문제 39.3.2는 제40, 44, 46장에서, 정의 39.4.1은 제40장에서, 정의 39.4.2(게이지)는 제40, 41, 68, 69, 70, 77, 80, 83, 87, 95~98, 100, 102, 103, 107, 114장에서 쓰인다(원문 표기).
- [제41장](ch041-theta-lifts-and-the-target-lattice.md)이 세타 리프트의 사슬 $Y_0\to Y_1\to\cdots$ 를 이 공간들 위에 구성한다.

## 6. 믿고 쓰는 것

- 그린의 일반선형군 기약 지표 매개화.
- 에르미트 형식의 분류 [Sch], 에르미트 격자의 국소 이론 [Jac] (정리 39.2.1).
- 표준 채움이 와일 가군의 기저를 이룬다는 사실 [DEP]. 원문은 "(Lean 세부 사항)"으로 표시한 곳들이 있다.

## 7. 여담

- 문제 39.2.5의 $\beta=(1+\sqrt{-d})/2$ 는 $\mathbb Q(\sqrt{-d})$ 의 정수환 $\mathcal O_K$ 의 대표적 원소이다($d\equiv3\pmod 4$ 일 때 $\mathcal O_K=\mathbb Z[(1+\sqrt{-d})/2]$). 이 증명의 $d\equiv7\pmod8$ 가 그 경우이다.
- "에르미트"는 프랑스 수학자 샤를 에르미트(Charles Hermite)에서 왔다. 에르미트 행렬이 켤레 전치와 같은 행렬이다.
