# 제41장. 세타 리프트와 목표 격자

> 상위 문서: [GRH 워크북 해설](../README.md) · 제6부 데이터, 공간, 주 부등식
> 이전 장: [제40장. 원천 형식, 목표 형식, 꼬임](ch040-source-forms-target-forms-and-twists.md) · 다음 장: [제42장. 주 부등식](ch042-theorem-c-and-the-main-inequality.md)

| 원제 | Theta lifts and the target lattice |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T040120--theta-lifts-and-the-target-lattice__workbook.html) |
| 체감 난이도 | ★★★★★ (세타 대응 자체는 대학원 수준. 문제 41.1.3, 41.3.2 의 계산은 고등학생도 가능) |
| 증명에서의 역할 | 사슬 $Y_0\to Y_1\to\cdots\to Y_m$ 의 세타 리프트와 단일 리프트를 정의하고, 목표 공간 $T$ 위에 "길이"와 "정수성"을 재는 격자를 세운다 |

## 1. 개요

[제40장](ch040-source-forms-target-forms-and-twists.md)이 목표 공간 $T=H_g(Y_0)$ 를 정의했고, 이 장은 두 가지를 한다. (1) **세타 리프트**(theta lift)의 정의. 사슬의 $m$ 단계를 이루는 변환 $Y_{j-1}\to Y_j$ 와, 그 한 단계만의 "단일 리프트". (2) $T$ 위에 **목표 격자**(target lattice)를 만든다. 곧 어떤 벡터가 "정수적"인지, 크기(제곱 길이)와 "공부피"(covolume)가 얼마인지를 재는 틀이다.

이 증명의 핵심 아이디어 "**크기 대 나누어떨어짐**"([제1장](../part1-target/ch001-zeros-to-ramp-sums.md)의 개요)을 형식 공간에서 실현하려면, 형식들이 **정수 격자**를 이루고 그 격자의 그람 행렬식이 정수여야 한다. 이 장의 목표 격자가 바로 그 격자이다. 정리 C(제42장, 제89장)는 이 격자 위에서 "정수의 하한"을 대신한다.

## 2. 배경 지식

### 2.1. 세타 함수와 세타 리프트

**세타 리프트**는 한 군(여기서는 유니터리 군 $U(V)$)의 보형형식을 다른 군($U(W)$)의 보형형식으로 옮기는 방법이다. 두 군이 함께 작용하는 공간의 특별한 함수 **세타 함수** $\theta_\phi(g,h)$ 를 "핵"으로 놓고 한쪽에 대해 적분한다.

$$(\Theta_\phi y)(h):=\int_{[U(V)]}\theta_\phi(g,h)\,y(g)\,dg .$$

비유하자면 $\theta_\phi(g,h)$ 는 두 장소 $g,h$ 를 잇는 "전화번호부"이고, $y$ 로 가중치를 매겨 모든 $g$ 에 대해 합치면 $h$ 의 입장에서 새 함수가 된다. 이런 방식은 푸리에 변환의 정신과 닮았다.

### 2.2. 와일 표현과 진공 벡터

세타 함수는 **와일 표현**(Weil representation)에서 온다. 이 표현의 가장 기본 벡터가 **진공**(vacuum)이다. 무한 소점에서는 가우스 함수, 유한 소점에서는 격자의 지시함수에 가산 지표의 위상을 곱한 것이다. 이 장의 진공은 원점에서 값이 $1$ 인 것으로 정규화되고, 증명은 상수 $c_{\mathrm{vac}}$ 를 곱해서 정수 값을 갖도록 만든다.

### 2.3. 그람 행렬식과 공부피

벡터 $y_1,\dots,y_n$ 의 **그람 행렬** $(\langle y_i,y_j\rangle)$ 의 행렬식은 그 벡터들이 만드는 평행다면체 부피의 제곱이다. 정수 격자에서는 이 값이 양의 정수이므로 "$1$ 이상"이라는 하한이 있다. 이 증명이 [제1장](../part1-target/ch001-zeros-to-ramp-sums.md)의 체비쇼프식 아이디어를 구현하는 곳이다.

## 3. 상세

### 3.1. 정수 진공 (1절)

$\psi_E$ 는 $\mathbb A_E/E$ 의 표준 가산 지표이다. 무한 소점 $\tau$ 성분은 $z\mapsto\exp(-4\pi i\,\mathrm{Re}\,z)$, 유한 부분은 $a_f\in E$ ($z_f-a_f$ 가 정수) 에 대해 $\exp(2\pi i\,\mathrm{Tr}_{E/\mathbb Q}(a_f))$. (문제 41.1.1) 유한 부분은 $a_f$ 의 선택에 의존하지 않고 $\hat{\mathcal O}$ 에서 자명하며 $\psi_E$ 는 $E$ 에서 자명하다. 힌트: $E\cap\hat{\mathcal O}$ 는 $E$ 의 정수환이고 $\mathrm{Tr}_{E/\mathbb Q}(z)=2\sum_\tau\mathrm{Re}\,\Phi_\tau(z)$.

**진공**: 와일 모형에서 무한 소점에 가우스를, 유한 소점에 (고정된 유한 아델로 크기를 키운) 표준 격자의 지시함수에 $-\tfrac14\sum\bar y_iy_i$ 에서의 $\psi_E$ 유한 부분을 곱한 것. 증명은 각 $s$ 에 대해 $c_{\mathrm{vac}}\in\mathbb C^\times$ 를 골라 $c_{\mathrm{vac}}\times$ (계수 1 표준 공간의 진공) 의 값이 모든 환 사상 $\mathbb C\to\mathbb C_p$ 에서 유한 인수에서 정수적이고, $K$ 위의 모든 켤레의 절댓값이 $\exp(v_0q_1^2)$ 이하가 되게 한다($v_0\ge0$ 은 $q_0,d$ 에만 의존). 계수 $n$ 인 공간의 **정수 진공**은 $c_{\mathrm{vac}}^n\times$ 진공이다.

(문제 41.1.2) 직교 정규 좌표 $y_f=(y_0,\dots,y_{n-1})$ 에서 진공의 유한 부분은 계수 1 진공들의 곱이다(격자가 $n$ 개 곱이고 $\psi_E$ 가 가법적이므로). 그러므로 정수 진공의 유한 값은 모든 $\mathbb C\to\mathbb C_p$ 에서 정수적이고 켤레의 크기는 $\exp(nv_0q_1^2)$ 이하이다.

### 3.2. 세타 리프트 (1.1절)

사슬은 $Y_0\to Y_1\to\cdots\to Y_m$ 이고 $j$ 번째 단계는 $Y_{j-1}\to Y_j$ ($1\le j\le m$). 같은 세타 적분이 각 단계와, 제91장에서 노름을 계산하는 **단일 리프트**를 정의한다. $V,W$ 가 틀 있는 에르미트 공간이고 $F=E^+$ 일 때 쌍 $(g,h)\in U(V)\times U(W)$ 는 $\mathrm{Hom}_E(V,W)$ 에 $x\mapsto hxg^{-1}$ 로 작용한다. 와일 자료는 순허수 스칼라 $-1/\sqrt{-d}$ 와 $\psi_E$ 를 쓴다. 와일 표현은 심플렉틱 군의 중심 덮개 위에 있으므로 **분할**(splitting)로 쌍에 끌어당긴다(분기하지 않는 소점에서의 세부는 [HKS]). 분할 지표는 [제40장](ch040-source-forms-target-forms-and-twists.md)의 $\widetilde\upsilon$ 로 $z\mapsto\chi_V(z/\bar z)\widetilde\upsilon(z)^{-\dim V}$ 꼴이다.

사슬의 $j$ 번째 단계에서 계수 $n$ 인 공간에 붙는 지표는 $\mu_j^0\xi^j\upsilon^{\lfloor n/2\rfloor}$ 이다. $W_j\to V_j$ 에서는 순서대로 $\upsilon^{m-j}$ 와 $\mu_j^0\xi\upsilon^{\lfloor(r+t)/2\rfloor}$.

세타 함수 $\theta_{\mathrm{Weil}}$ 은 유리 하이젠베르크 평행이동에 불변이고 "진공을 아델 벡터 $x$ 만큼 옮긴 값의 제곱 절댓값의 $x$ 에 대한 평균이 $1$"이 되도록 정규화한다. 핵과 리프트는 $\theta_\phi(g,h)=\theta_{\mathrm{Weil}}(\omega(g,h)\phi)$, $(\Theta_\phi y)(h)=\int_{[U(V)]}\theta_\phi(g,h)y(g)\,dg$. 사슬 $j$ 번째 단계의 **정규화된 리프트**는 $[K^\circ(Y_{j-1}):K_{\mathrm{src}}]\Theta_\phi$ ($K_{\mathrm{src}}$ 는 $\mathcal M\cup Q_\xi$ 에서 환원이 단위행렬인 부분군). 단일 리프트는 원래 측도를 쓴다.

**데이터 $\phi=\phi_\infty\otimes F_{\mathrm{fin}}$.** 무한 소점에서는 **포크 모형**(가우스 노름을 가진 완전 해석 함수의 공간, 제12장)에서 선택한 조화 다항식을 쓴다. 유한 데이터는 선택된 분해 소점 $\mathcal M\cup Q_\xi$ 에서의 잔여 함수(슈뢰딩거 모형)이다. 사슬 $j$ 번째 단계에서 $\mathcal M\cup Q_\xi$ 의 모든 $w$ 에서 좌표 포함 $\binom{I_{r+(j-1)t}}0$ 의 지시함수를 쓴다.

**이중 하리시-찬드라 매개변수.** $Y_j$ 의 $\tau$ 에서의 이중 매개변수는 $2\varsigma_\tau$ 로 시작하고, 이어서 각 $1\le i\le j$ 에 대해 $t$ 개의 항 $-2\kappa_i(\tau)+t-1,\ -2\kappa_i(\tau)+t-3,\dots,-2\kappa_i(\tau)-t+1$ 이 붙는다($j$ 가 홀수이면 모든 항에서 $1$ 을 뺀다). 처음 $r$ 개 항에서 항 $i$ 의 부호는 $(-1)^{a_i+\min(a_i,j)}$ ($a_i=\max(i+1-k,0)$), 덧붙은 항은 모두 $+1$ 이다. 증명은 단계 $j$ 가 $Y_{j-1}$ 형의 이산 계열 형식을 $Y_j$ 형의 형식으로 보낸다는 것을 보인다.

**(원문 문제 41.1.3) 부호의 개수 세기.** $0\le j\le m$ 에 대해 부호 $(-1)^{a_i+\min(a_i,j)}$, $0\le i<r$ 은 정확히 $\lfloor(m-j)/2\rfloor$ 개의 $-1$ 을 갖고, $j=0$ 에서는 $Y_0$ 의 부호이다. 직접 세어 보자. 힌트에 따라 $a_i$ 는 $i\le k-1$ 에서 $0$ 이고 $k\le i<r$ 에서 $1,2,\dots,m-1$ 이다 ($r=k-1+m$ 이므로 $i=r-1$ 에서 $a=r-k=m-1$).

- $a=0$: 지수가 $0$ (짝수), 부호 $+$.
- $1\le a\le j$: $\min(a,j)=a$, 지수 $2a$ (짝수), 부호 $+$.
- $a>j$: $\min(a,j)=j$, 지수 $a+j$. 홀수이면 $-1$. 곧 $a-j$ 가 홀수일 때, 즉 $a=j+1,j+3,\dots\le m-1$.

그러므로 $-1$ 의 개수는 $a=j+1,j+3,\dots,m-1$ 또는 $m-2$ 의 개수, $\lfloor(m-1-j+1)/2\rfloor=\lfloor(m-j)/2\rfloor$. 예: $m=8,j=2$ 이면 $a\in\{3,5,7\}$ 이므로 $3=\lfloor6/2\rfloor$. 원문과 일치한다. 이는 [제37장](ch037-the-data.md) 문제 37.3.5의 "음의 지수 $\lfloor(m-j)/2\rfloor$" 와 같은 수이다.

(문제 41.1.4) $1\le j\le m$, $0\le i<r$ 에 대해 $Y_j$ 의 항 $i$ 의 부호가 $Y_{j-1}$ 에서와 다른 것은 $a_i\ge j$ 일 때, 그리고 $2\varsigma_\tau(i)<-2\kappa_j(\tau)$ 일 때이다. 첫 동치: $\min(a,j)-\min(a,j-1)$ 는 $a\ge j$ 에서 $1$, 아니면 $0$ 이라서 지수의 홀짝이 $a\ge j$ 에서만 바뀐다. 둘째 동치는 힌트의 $-2\kappa_j=-2\kappa-(2j+1)\Delta$ 와 $\varsigma_\tau(k-2+l)=-\kappa-l\Delta$ 를 비교하면 $l\ge j+1$ (곧 $a=l-1\ge j$) 일 때에 해당한다.

### 3.3. 사슬과 단일 리프트 (2절)

**정의 41.2.1 (마지막 수준).** 길들여진 지표 $\xi$ 에 대해 $K_{\mathrm{last}}(\xi)$ 는 $K^\circ(Y_m)$ 의 원소 중 모든 $w\in\mathcal M$ 에서 $1$ 로, 모든 $w\in Q_\xi$ 에서 블록 상삼각 행렬(크기 $r$ 인 블록 $0$ 과 크기 $t$ 인 블록 $1,\dots,m$)로 환원되는 것이다. $\xi$ 가 정하는 지표는 $g\mapsto\prod_{w\in Q_\xi}\prod_{j=1}^m\psi_w(\det g_w^{(j)})^j$.

**하부 사슬** $\Theta_\xi$: $H(Y_0)$ 에서 $Y_m$ 위 이 무게의 대수적 형식으로 가는 선형 사상으로, 정규화된 세타 리프트 $Y_{j-1}\to Y_j$ ($1\le j\le m$, 지표 $\mu_j^0\xi^j$) $m$ 개의 합성에 $Y_m$ 의 와일 가군의 단위 최고 벡터의 평행이동에 대한 적분(가군의 차원을 곱함)을 이어 붙인 것이다. 증명은 $\Theta_\xi$ 의 상이 수준 $K_{\mathrm{last}}(\xi)$ 이고 $\xi$ 가 정하는 지표를 갖는 형식임을 보인다. 이런 형식의 공간이 $\mathcal A_\xi$ 이고, $m$-겹 비틀림 $\vartheta$ 에 대해 $\Theta_\vartheta$ 는 $T$ 로의 제한도 가리키며 공역이 $\mathcal A_\vartheta$ 이다.

**단일 리프트** $\hat u_{\xi,j}$ ($1\le j\le m$): $H(W_j)$ 에서 $V_j$ 위 대수적 형식으로 가는 세타 리프트, 지표 $\mu_j^0\xi$. $V_j$ 위 수준은 선택된 소점에서 처음 $r$ 개의 기저 벡터를 법으로 고정하고 $Q_\xi$ 에서 마지막 $t$ 개 기저 벡터의 생성공간을 보존하는 $K^\circ(V_j)$ 의 부분군이다. $V_j$ 에서의 무게는 $\beta^\pm_h$ 를 쓰는 열 개수와 행렬식 지수 $-\sum\beta^-_h$ 로 주어진다(수식은 원문 참조; $u_\tau^\pm=\pm(t-1)/2-\kappa_j(\tau)$). 단일 리프트 $u_{\xi,j}$ 는 $\hat u_{\xi,j}$ 의 $H_g(W_j)$ 로의 제한이다.

**와일 쌍과 행렬식.** 좌표 벡터 $v,v'$ 에 대해 $\langle v,v'\rangle_{\mathrm{Weyl}}=v^*G_{\mathrm{Weyl}}v'$ ($G_{\mathrm{Weyl}}$ 는 항등 행렬에서의 값의 노름을 $1$ 로 정규화한 유니터리 불변 형식의 정수 그람 행렬). 이 쌍을 유한 이중 코세트 대표에서 합하여(안정자 위수로 나눔) 내적을 정의하고
$$Z(\vartheta):=\det\bigl((\Theta_\vartheta|_T)^*(\Theta_\vartheta|_T)\bigr),\qquad Z_j(\vartheta):=\det(u_{\vartheta^j,j}^*u_{\vartheta^j,j}).$$
이들이 **정리 C**(제89장, 제90장)에서 "사슬 전체의 그람 행렬식이 단일 리프트들의 그람 행렬식의 곱으로 인수분해된다"는 항등식의 재료이다.

### 3.4. 목표 격자 (3절)

$\iota\mid\ell$ 은 체 동형 $\mathbb C\to\overline{\mathbb Q}_\ell$ 이다. $\mathcal A_\vartheta$ 의 형식이 $\iota$ 에서 **정수적**이라는 것은 값의 게이지([제39장](ch039-spaces-forms-and-twists.md))가 모든 유한 아델 인수에서 $1$ 이하라는 뜻이다. 최종 수준에서 안정자가 자명하므로 각 이중 코세트 $g_c$ 가 한 개의 와일 쌍을 기여하고 내적은 $\langle F,F'\rangle=\sum_c\langle F(g_c),F'(g_c)\rangle_{\mathrm{Weyl}}$.

**정의 41.3.1 (목표 격자).** $T$ 위의 비틀린 격자(제7장 7.1절)로서 비틀림은 $m$-겹 비틀림(자명 비틀림 $1$ 포함), 사상은 하부 사슬 $\Theta_\vartheta$ 이다. 비틀림 $\vartheta$ 가 $n\ge1$ 에서 **허용**된다는 것은 $\gcd(n,\mathrm{Nm}\,Q_\vartheta)=1$. $\mathfrak L_{\vartheta,\iota}$ 는 $\iota$ 에서 정수적인 $\mathcal A_\vartheta$ 의 형식의 $\mathcal O_\iota$-가군. 벡터 $y\in T$ 가 $\iota\mid\ell$ 에서 **정수적**이라는 것은 $\ell$ 에서 허용된 모든 비틀림에 대해 $\Theta_\vartheta y\in\mathfrak L_{\vartheta,\iota}$ 라는 뜻이다. 가족의 지수(제7장 7.3절)에서는 각 $\iota$ 마다 한 행렬이 가족을 "$\iota$ 에서 정수적인 $T$ 의 벡터 가군"으로 옮겨야 한다.

**크기와 공부피.** $F\in\mathcal A_1$ 에 대해 $\mathrm{coord}(F)$ 는 값 $F(g_c)$ 의 와일 좌표들의 이어 붙임이고, 이 좌표 공간에서 유리 양의 정부호 그람 행렬 $G$ 는 블록 대각이다. $y\in T$, $\sigma\in\mathrm{Aut}(\mathbb C)$ 에 대해
$$v_\sigma(y):=\sigma\bigl(\mathrm{coord}(\Theta_1y)\bigr),\qquad\|y\|_\sigma^2:=v_\sigma(y)^*Gv_\sigma(y).$$
가족 $y_1,\dots,y_n$ 의 **공부피가 $c$ 이하**라는 것은 모든 $\sigma\in\mathrm{Aut}(\mathbb C)$ 에 대해 $\det\bigl(v_\sigma(y_i)^*Gv_\sigma(y_j)\bigr)\le\exp(c)$ 라는 뜻이다. 여기서 "모든 $\sigma$"는 복소수의 모든 대수적 켤레를 따로따로 점검한다는 뜻이다. 곱 공식에서 모든 켤레(모든 아르키메데스 자리)를 다 보아야 하기 때문이다.

(문제 41.3.1) $y\in T$ 이면 $\|y\|_\sigma^2=\sum_cv_{\sigma,c}^*G_{\mathrm{Weyl}}v_{\sigma,c}$ 이고 클래스가 $h$ 개, 각 항이 $B$ 이하이면 $\|y\|^2_\sigma\le hB$. $G$ 가 클래스마다 한 블록이라서 쉽게 따라 나온다.

**(원문 문제 41.3.2) 켤레에 따라 길이가 달라진다.** $c\in\mathbb C$ 에 대해 $\|cy\|_\sigma=|\sigma(c)|\,\|y\|_\sigma$ ($v_\sigma(cy)=\sigma(c)v_\sigma(y)$), 그리고 $y\ne0$ 이면 $\|y\|_\sigma>0$ ($\Theta_1$ 이 $T$ 에서 단사이고 $G$ 가 양의 정부호이기 때문). **구체적인 예**: $c=1+\sqrt2$. $\sigma$ 가 $\sqrt2\mapsto-\sqrt2$ 를 보내는 $\mathbb C$ 의 자기동형이면 $\sigma(c)=1-\sqrt2$ 이고 $|\sigma(c)|=\sqrt2-1\approx0.414$ 이다. 따라서 $\|cy\|_\sigma=(\sqrt2-1)\|y\|_\sigma$. 곧 한 켤레에서는 길이가 커지고 다른 켤레에서는 줄어든다. 정수 격자가 모든 켤레에서 동시에 "작다"는 것은 강한 조건이므로, 증명이 모든 $\sigma$ 에서 그람 행렬식을 제한하는 것이다(힌트에서 $\Theta_1$ 의 단사성은 문제 94.4.3).

**비틀림의 비교(문제 7.1.3).** 기저 $y$ 에 대해 $\Gamma_\vartheta(y)$ 가 $\Theta_\vartheta$ 상의 그람 행렬식이라 하면 부피 $Z(\vartheta)$ 가 비교
$$\Gamma_1(y)=\frac{Z(1)}{Z(\vartheta)}\Gamma_\vartheta(y)$$
를 준다. 이 식이 정리 C가 "자명 비틀림의 그람 행렬식을 비틀린 것의 비로 바꿔 쓰는" 재료이다(개요 §5).

원문은 쌍 입력도 명시한다. $\ell$ 에서 허용된 비틀림에 대해 $F\in\mathfrak L_{\vartheta,\bar\iota}$, $F'\in\mathfrak L_{\vartheta,\iota}$ ($\bar\iota(z)=\iota(\bar z)$) 이면 $\langle F,F'\rangle\in\mathcal O_\iota$ (문제 69.1.8).

### 3.5. 복습 문제 (4절)

원문 문제 41.4.1: 목표 격자의 정의에서 자명 비틀림만 남기면 $\iota$ 에서 정수적인 벡터의 가군이 원래와 어떻게 다른가, 제곱 길이와 공부피에는 무슨 일이 일어나는가. 힌트는 $1$ 이 모든 소수에서 허용되는지 확인하고 허용된 비틀림 전체에 대한 교집합과 $\Theta_1$ 의 역상을 비교하라는 것이다. 이 해설은 풀지 않는다.

## 4. 직관과 비유

이 장은 **환전소와 저울**을 만든다. 세타 리프트는 한 화폐(형식 공간)를 다른 화폐로 바꾸는 환전기이고, 사슬은 $m$ 번 환전소를 거치는 것이다. 목표 격자는 환전된 돈의 **검증용 저울**로, 두 가지를 잰다. (1) 정수적인가(나누어떨어지는가): 각 소수 $\ell$ 와 허용된 비틀림마다 점검한다. (2) 얼마나 큰가(그람 행렬식): 모든 켤레 $\sigma$ 마다 점검한다. 증명 전체는 "크기에는 상한, 나누어떨어짐에는 하한이 있다"는 두 저울의 눈금 비교이다.

## 5. 증명 전체에서의 위치

- 정의 41.2.1은 제69, 70, 94장에서, 정의 41.3.1은 제42, 68, 69(문제 69.1.8), 89, 90, 95(정의 95.4.1)장과 개요에서 쓰인다(원문 표기). [제42장](ch042-theorem-c-and-the-main-inequality.md)은 정리 A, B, C를 조합하여 주 부등식을 도출할 때 이 격자를 쓴다.
- 개요 §5의 정리 C는 "독립 가족의 그람 행렬식 로그 상한 $c$, 가족의 지수 $\delta$ 에 대해 $d_TH\le c+2\delta+O(d_TF)$" 이다. 여기서 "지수"와 "공부피"가 이 장의 정의 41.3.1이다.

## 6. 믿고 쓰는 것

- 와일 표현의 중심 덮개의 분할과 끌어당김(분기 소점에서는 [HKS], Harris-Kudla-Sweet).
- 세타 적분의 수렴과 "빠른 감소"(rapid decay), 이산 계열 형식의 리프트가 규정된 형을 갖는다는 사실: 원문이 "증명이 확인한다"고 서술하되 세부는 "(Lean 세부 사항)"으로 표시한다.
- 정수 진공 상수 $c_{\mathrm{vac}}$ 의 존재, 포크 모형(제12장 12.1절), 비틀린 격자의 정의(제7장), 쌍 입력(문제 69.1.8), $\Theta_\vartheta$ 의 단사성(문제 94.4.3).
- 린 대응: `stdAddChar`, `vacuumFn`, `Parameters.intVacuum`, `pairWeil`, `pairTheta`, `Space.θ`, `Data.liftY`, `Data.weightY`, `Data.lowerChain`, `Data.singleLift`, `Data.goodLift`, `Data.chainDeterminant`, `Data.liftDeterminant`, `Data.targetLattice` 등.

## 7. 여담

- 세타 대응(theta correspondence)은 하우(Roger Howe)가 체계화한 이중 쌍(dual pair) 이론에 뿌리를 둔다. 이 장에 인용된 [HKS]는 유니터리 군에 대한 "세타 이분성"(theta dichotomy) 논문이다.
- "진공"이라는 이름은 물리학에서 온 포크 공간(Fock space)의 용어와 같다. 포크 모형이 물리학의 조화진동자 양자화와 같은 수학이라는 점이 이름의 유래이다.
