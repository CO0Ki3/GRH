# 제104장. 사영 지우기: 두 개의 클래스

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제103장. 리프트로의 사영의 분모](ch103-denominators-of-projections-to-lifts.md) · 다음 장: [제105장. 국소 손실과 성긴 자리](ch105-the-local-loss-and-the-sparse-places.md)

| 원제 | Clearing a projection: two classes |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T070000--clearing-a-projection-two-classes__workbook.html) |
| 체감 난이도 | ★★★☆☆ (1~2절은 ★★☆☆☆ 정도로 직접 계산 가능, 3절은 ★★★★★) |
| 증명에서의 역할 | [제103장](ch103-denominators-of-projections-to-lifts.md)의 "사영의 분모"를 가장 작은 모형(클래스 두 개)에서 계산해 보이고, 그 뒤에 숨은 합동과 갈루아 쪽 비용을 설명한다 |

## 1. 개요

제103장은 분모를 "지우는 연산자의 행렬식"으로 재는 정의를 세웠다. 이 장은 같은 틀을 매우 작은 예, 곧 소수 11에서 분기하는 사원수 대수의 **두 개의 이상 클래스**에서 직접 계산한다. 결과는 분모가 정확히 $5$이고, 이것이 $f_{11}=q\prod(1-q^n)^2(1-q^{11n})^2$의 계수 $a_\ell$이 $1+\ell\pmod5$와 합동이라는 것과 같은 정보라는 것이다(정리 104.2.1). 마지막 절에서는 이 합동이 갈루아 표현에서 어떤 클래스를 만들고, 일반 증명의 비용이 어디서 오는지를 설명한다.

## 2. 배경 지식

### 2.1. 격자 위의 사영과 분모

$\mathbb Q^2$의 점 $(1,2)$를 지나는 직선에 $\mathbb Z^2$의 점을 직교 사영하면 분모가 5인 점이 나온다. 이것이 이 장 전체의 가장 단순한 모형이다.

### 2.2. 합동 가군

격자 $L$을 부분공간 $\mathcal F$로 사영한 결과 $\mathrm{pr}(L)$과 $L\cap\mathcal F$의 몫 $\mathrm C(L;\mathcal F):=\mathrm{pr}(L)/(L\cap\mathcal F)$가 **합동 가군**(congruence module, 제30장)이다. 이것의 크기가 분모의 크기다.

### 2.3. 브란트 행렬

사원수 대수의 이상 클래스 위의 함수에 헤케 연산자가 작용하는 것이 **브란트 행렬**(Brandt matrix) $B(\ell)$이다. 이 장의 모형(제24.4절)에서는 클래스 2개에 무게 $w_1=2,\ w_2=3$이고 $B(2)=\begin{pmatrix}1&2\\3&0\end{pmatrix}$, $B(3)=\begin{pmatrix}2&2\\3&1\end{pmatrix}$이다.

## 3. 상세

### 3.1. 사영을 지운다는 것 (원문 1절)

**(원문 문제 104.1.1)** 연산자 $C_\ell\in\mathrm{End}_K(\mathcal F)$가 $L$ 위에서 $\mathrm{pr}$를 지우는(clear) 것은 $C_\ell(\mathrm{pr}\,L)\subseteq L\cap\mathcal F$일 때이고, $\mathrm{ord}(\det C_\ell)$의 최솟값은 합동 가군의 길이 $\mathrm{len}\,\mathrm C(L;\mathcal F)$이다. 두 격자 $\mathrm{pr}(L)\supseteq L\cap\mathcal F$의 소인수(elementary divisor)로 보면 곧 나온다.

**(원문 문제 104.1.2(a)) 직접 계산.** $\mathbb Q^2$에서 $(1,2)$ 방향으로의 직교 사영 행렬은 $\frac{vv^T}{v^Tv}=\frac15\begin{pmatrix}1&2\\2&4\end{pmatrix}$이다. $\mathbb Z^2$를 보존하려면 $c$배가 정수 행렬이어야 하는데, 성분이 $c/5,2c/5,4c/5$이므로 $c\in5\mathbb Z$이다. 즉 이 사영은 정확히 5가 분모이다.

**(b)** $T=\begin{pmatrix}\ell^s&1\\0&0\end{pmatrix}$이면 $\ker T$는 $(1,-\ell^s)$이 생성하고, $\ell^s$-고유직선 방향의 사영은 $\ell^{-s}T$이다. 고유값 $\ell^s$와 $0$의 차이가 분모를 만든다.

**(원문 문제 104.1.3)** 기저에서 대각인 지우는 연산자들을 일반적인 계수로 섞어, 각 방향에서 가장 좋은 것을 하나의 연산자로 모을 수 있다.

**자기 수반 연산자와 거짓 리프트.** 정의: $T$가 $L$을 보존하는 자기 수반 연산자이고 $\mathcal F\subseteq\ker(T-\lambda)$이면, $F_T:=\mathcal F^\perp\cap\ker(T-\lambda)$가 **거짓 리프트**(false lifts)다. 고유값은 $\mathcal F$와 같은데 $\mathcal F$에는 없는 벡터들이다. $\Pi(X):=\prod_{\mu\ne\lambda}(X-\mu)$로 두자.

**(원문 문제 104.1.4)** $F_T$에 직교하는 $y\in L$에 대해 $\Pi(T)y=\Pi(\lambda)\mathrm{pr}(y)$. $y$를 $T$의 고유벡터로 분해하면 $\mu\ne\lambda$ 성분은 $\Pi(\mu)=0$으로 죽고 $\lambda$ 성분만 남는데, 거짓 리프트 성분이 없다면 그것이 $\mathrm{pr}(y)$이기 때문이다. 따라서 스칼라 $\Pi(\lambda)$가 지우개 역할을 하며 그 비용 $\mathrm{ord}\,\Pi(\lambda)=\sum_\mu\mathrm{ord}(\lambda-\mu)$는 "$\mathcal F$의 고유값과 다른 고유값 사이의 합동"의 개수이다.

**(원문 문제 104.1.5) 왜 거짓 리프트를 배제해야 하는가.** $V=K^2$, $L=\mathcal O^2$, $T=\lambda\cdot1$, $\mathcal F=K(1,1)$이고 $\mathrm{ord}(2)>0$이라 하자. 그러면 $F_T=K(1,-1)$이다. 사영 $\mathrm{pr}(y)=\frac{y_1+y_2}2(1,1)$은 2가 분모에 있고 $\mathrm{ord}(2)>0$이므로 단위 $c\in\mathcal O^\times$로는 지울 수 없다. 반면 $F_T$에 직교하는 $y$, 즉 $y_1=y_2$이면 $\mathrm{pr}(y)=y$이므로 $c=1$로 충분하다. 시험 형식이 거짓 리프트에 직교해야 한다는 제102장의 조건(정의 102.1.1)의 이유가 이것이다.

### 3.2. 두 개의 클래스 (원문 2절) ← 가장 쉽게 따라갈 수 있다

**무대.** 사원수 대수(소수 11과 $\infty$에서 분기)의 극대 위수의 왼쪽 이상 클래스는 둘, 무게 $w_1=2,\ w_2=3$이다. 함수 $\varphi=(\varphi(1),\varphi(2))$에 내적

$$\langle\varphi,\varphi'\rangle=\frac{\varphi(1)\overline{\varphi'(1)}}2+\frac{\varphi(2)\overline{\varphi'(2)}}3$$

을 주고 $\mathcal F$를 상수함수의 직선, $L=\mathbb Z^2$로 한다.

**(원문 문제 104.2.1) 직접 확인.** $\varphi_{11}:=(2,-3)$은 $\mathcal F^\perp$를 생성한다. $\langle\varphi_{11},1\rangle=\frac22+\frac{-3}3=1-1=0$. $B(2)\varphi_{11}=\begin{pmatrix}1&2\\3&0\end{pmatrix}\begin{pmatrix}2\\-3\end{pmatrix}=\begin{pmatrix}-4\\6\end{pmatrix}=-2\varphi_{11}$이므로 $a_2=-2$. $B(3)\varphi_{11}=\begin{pmatrix}4-6\\6-3\end{pmatrix}=\begin{pmatrix}-2\\3\end{pmatrix}=-\varphi_{11}$이므로 $a_3=-1$. 이는 $f_{11}=q-2q^2-q^3+\cdots$의 계수와 일치한다. 또 행의 합이 $\ell+1$이므로 $B(\ell)1=(\ell+1)1$.

**(원문 문제 104.2.2) 사영의 계산.** 상수함수로의 사영은 $\mathrm{pr}(\varphi)=\dfrac{\langle\varphi,1\rangle}{\langle1,1\rangle}\cdot1$이다. $\langle\varphi,1\rangle=\frac{\varphi(1)}2+\frac{\varphi(2)}3=\frac{3\varphi(1)+2\varphi(2)}6$, $\langle1,1\rangle=\frac12+\frac13=\frac56$. 따라서

$$\mathrm{pr}(\varphi)=\frac{3\varphi(1)+2\varphi(2)}5\cdot1.$$

행렬로는 $5\,\mathrm{pr}=\begin{pmatrix}3&2\\3&2\end{pmatrix}$이고, 이것이 $B(2)+2=\begin{pmatrix}3&2\\3&2\end{pmatrix}$이며 $B(3)+1=\begin{pmatrix}3&2\\3&2\end{pmatrix}$이기도 하다. 모두 일치한다. 이제 $\mathrm{pr}(\mathbb Z^2)$는 $\frac{3a+2b}5$ 꼴이고 $3a+2b$는 모든 정수를 낸다($a=1,b=-1$에서 1). 그러므로 $\mathrm{pr}(L)=\frac15\mathbb Z\cdot1$이고 $L\cap\mathcal F=\mathbb Z\cdot1$이어서 $\mathrm C(L;\mathcal F)\cong\mathbb Z/5$. 5-진으로 지우는 연산자의 행렬식의 최소 부치는 1, $\ell\ne5$에서는 항등원이 지운다. 문제 104.1.4의 스칼라 $\Pi(\lambda)$는 $T=B(2)$, $T=B(3)$ 둘 다에서 $5$이다. (예: $T=B(2)$의 고유값은 $3$과 $-2$이므로 $\Pi(\lambda)=\lambda-\mu=3-(-2)=5$.)

**(원문 문제 104.2.3) 합동.** $B(\ell)-a_\ell=(\ell+1-a_\ell)\,\mathrm{pr}$ (두 연산자는 $\mathcal F^\perp$에서 0, $\mathcal F$에서 $\ell+1-a_\ell$). 좌변은 정수 행렬이고 $\mathrm{pr}$의 분모가 5이므로 $\ell+1-a_\ell$은 5의 배수이다. 즉

$$a_\ell\equiv1+\ell\pmod5\quad(\ell\ne11).$$

예로 $a_{13}=4$ (원문 문제 33.3.1)는 $1+13=14\equiv4\pmod5$를 만족한다. 또 $a_2=-2\equiv3=1+2$, $a_3=-1\equiv4=1+3$으로 위의 계산과 맞는다.

**정리 104.2.1.** 상수 직선 $\mathcal F$와 $L=\mathbb Z^2$에서 합동 가군은 위수 5의 순환군이고, $a_\ell\equiv1+\ell\pmod5$.

**분모 5의 정체.** 5는 질량(mass) $1/w_1+1/w_2=\frac12+\frac13=\frac56$의 분자이다. 원문 문제 104.2.4는 일반화한다. $\ell$이 $w_i$를 모두 나누지 않으면 $\mathrm C(\mathbb Z_\ell^I;\mathcal F)\cong\mathbb Z/\ell^{\mathrm{val}_\ell(\mathfrak m)}$, $\mathfrak m=\sum1/w_i$. 소수 $p$에서 분기하는 경우 질량이 $(p-1)/12$이고 Mazur가 아이젠슈타인 이데알의 지표가 $(p-1)/12$의 분자임을 보였다(원문은 이 사실을 여담 정도로만 인용). $p=11$이면 $(11-1)/12=5/6$ 맞다.

**(원문 문제 104.2.5)** $n_0$을 $w_i$의 공배수로 하면 $n_0C_\ell$도 지우고 내적 $\langle n_0C_\ell\mathrm{pr}(y),\varphi'\rangle$가 정수이다. 이 모형에서 $6\langle\varphi,\varphi'\rangle=3\varphi_1\varphi_1'+2\varphi_2\varphi_2'\in\mathbb Z$. 제103장의 $\mathcal N$이 곱해진 이유가 이것이다.

### 3.3. 리프트와 그들이 낳는 클래스 (원문 3절)

이 부분은 대학원 수준이라 아이디어만 소개한다.

**합동이 말하는 것.** 상수함수에는 갈루아 표현 $1\oplus\chi_{\mathrm{cyc}}$이, $f_{11}$에는 $X_0(11)$의 5-진 테이트 가군 위의 표현 $\rho_{11}$이 붙는다. $a_\ell\equiv1+\ell\pmod5$는 이 표현의 5로의 환원의 반단순화가 $1\oplus\omega$ ($\omega$는 $\chi_{\mathrm{cyc}}$의 환원)임을 뜻한다(문제 104.3.1, 체보타레프와 브라우어–네스빗을 사용). $\rho_{11}$ 자체는 팔팅스 정리로 기약이므로 리벳 보조정리(정리 31.2.1)가 안정 격자와 비분할 잉여 확대를 주고, 그에서 $\mathbb F_5(\omega)$ 또는 $\mathbb F_5(\omega^{-1})$ 계수의 0이 아닌 클래스가 나온다. 복소켤레 $c$에서 $\omega(c)=-1$이므로 이 지표는 **홀수**(odd)이다.

**일반 증명의 비용.** 일반 증명(제103장)에서는 주 합성분 $R$의 정규화된 표현의 흔적이 $\hat\xi(g)\mathrm{tr}R(g)+\sum_{0\le e<t'}\chi_{\mathrm{cyc}}(g)^{-e}$이다. 두 순환 지표 사이 확대의 코사이클은 $(\mathcal O/\ell^\nu)(-a)$ ($a=e-e'$)에서 값을 갖는다.

- **(원문 문제 104.3.2)** $\ell$이 홀수이고 $a$가 홀수이면, $E^+$ (최대 실부분체)의 코사이클을 $E$로 제한한 클래스는 홀수 대표원을 갖는다. 이것이 정리 28.3.2의 홀수 클래스 길이 경계 $X_{\mathrm{odd}}$로 제어된다. 짝수 클래스는 보조 소수에서의 시험(제108장)으로 처리하며 그 비용이 지우기 경계에 들어 있다.
- **(원문 문제 104.3.3)** 쿠머 클래스의 국소 소멸 시험. $\ell=3$, $u=2$이면 $q=7$은 $\mathrm{kum}_2$를 검출한다($2^{(7-1)/3}=2^2=4\not\equiv1\pmod7$). 반면 $q=31$은 검출하지 못한다($2^{30/3}=2^{10}=1024=33\cdot31+1\equiv1\pmod{31}$). 직접 계산해 보면 위와 같이 확인된다.
- **리벳 보조정리의 비용**: 두 지표가 달라지는 원소 $g$가 필요하고, 그 비용은 $\chi_{\mathrm{cyc}}(g)^a-1$의 부치이다. $\chi_{\mathrm{cyc}}(g)$가 $\mathbb F_\ell^\times$의 생성원으로 환원되고 $t\le\ell-1$이면 부치 0이다(문제 104.3.4: 생성원 $g$에서 $0<a<\ell-1$이면 $g^a\not\equiv1$). 선택된 자리의 프로베니우스에서는 $\chi_{\mathrm{cyc}}(g)=|k_w|$이고 $q^a-1\mid|\mathrm{GL}_n(\mathbb F_q)|$ (문제 104.3.5, $a\le n$)이므로 부치가 $\mathrm{val}_\ell(\mathcal N)$ 이하이다.

**(원문 문제 104.3.4 확인)** $\ell=7$, $g=3$ (7의 원시근: $3^1=3,3^2=2,3^3=6,3^4=4,3^5=5,3^6=1$)이면 $0<a<6$에서 $3^a-1$이 7로 나뉘지 않음을 위 거듭제곱 값으로 확인할 수 있다. 모두 $1$이 아니다.

## 4. 직관과 비유

좌표 두 개짜리 작은 모형으로 "사영 후 정수가 아니게 되는 분모"의 정체를 해부한 장이다. 분모 5는 우연이 아니라 두 헤케 고유값 $\ell+1$과 $a_\ell$이 5를 법으로 합동이라는 사실의 다른 얼굴이다. 마치 두 악기가 거의 같은 음(합동)을 내서 소리를 분리(사영)하려면 큰 증폭(분모)이 필요한 것과 같다.

## 5. 증명 전체에서의 위치

- 이 장은 일반 정리(제103장 정리 103.1.1)가 예측하는 구조의 모형이고, 일반 증명에서 필요한 세 가지, 곧 분모의 측정(지우는 연산자), 거짓 리프트의 배제, 합동의 갈루아 쪽 비용이 모두 등장한다.
- 문제 104.2.5는 [제103장](ch103-denominators-of-projections-to-lifts.md)에서, 문제 104.2.1은 제108장에서, 문제 104.2.2와 104.3.3은 제108장에서 쓰인다. 문제 104.3.4, 104.3.5는 [제107장](ch107-the-cost-of-a-clearing-operator.md)에서 쓰인다.

## 6. 믿고 쓰는 것

- 브란트 행렬(Gross의 기술, 제24.4절)과 $X_0(11)$의 테이트 가군(제33.3절).
- 팔팅스 정리, 리벳 보조정리(정리 31.2.1), 브라우어–네스빗과 체보타레프, 홀수 클래스 경계(정리 28.3.2).
- 마주르의 정리(여담으로만 인용).

## 7. 여담

- $X_0(11)$은 모듈러 곡선 중 가장 작은 종수 1 곡선(타원곡선)이고 $f_{11}=q\prod(1-q^n)^2(1-q^{11n})^2$이 그 L-함수와 대응하는 가중치 2 형식이다. 이 곡선의 $j$-불변량은 $-122023936/161051$로 정수가 아니므로 복소곱셈이 없다고 원문이 설명한다.
- 원문은 Zhang의 preprint(Alpöge의 증명 제안에 대한 예비 노트)를 문제 104.1의 한 보조정리의 출처로 인용한다.
