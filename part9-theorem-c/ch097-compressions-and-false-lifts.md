# 제97장. 압축과 가짜 리프트

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 그람 행렬식의 하한
> 이전 장: [제96장. 리프트 하나의 비용](ch096-the-cost-of-one-lift.md) · 다음 장: [제98장. 비교 작용소](ch098-the-comparison-operator.md)

| 원제 | Compressions and false lifts |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050800--compressions-and-false-lifts__workbook.html) |
| 체감 난이도 | ★★★☆☆ (1~2절은 선형대수 연습문제 수준, 3절은 앞 장 정의가 많아 어렵다) |
| 증명에서의 역할 | 그람 행렬식 $Z_j(\vartheta)$를 직접 계산하지 않고 "압축 행렬식 $D_\vartheta$ × 헤케 값의 비"로 환산하며, $D_\vartheta$를 위에서 누른다 (정리 97.3.1) |

## 1. 개요

[제96장](ch096-the-cost-of-one-lift.md)은 $Z_j(1)/Z_j(\vartheta)$의 높이를 위에서 누르는데, 그러려면 행렬식 $Z_j$ 두 개를 직접 평가하지 않고도 비를 다루는 방법이 필요하다. 이 장이 그 방법이다. 아이디어는 이렇다. 그람 행렬식에 **또 하나의 연산자 $\Upsilon$를 상(image)으로 눌러서(compress) 얻은 행렬식**을 곱하면, 꼬임과 무관한 0이 아닌 수에 헤케 값의 비의 거듭제곱을 곱한 것이 된다. 압축 행렬식은 크기(아르키메데스 쪽)와 나누어떨어짐($\ell$-진 쪽)에서 따로 위로 누를 수 있다. 특히 $\ell$-진 쪽에서는 **가짜 리프트**(false lift), 즉 리프트가 만족하는 방정식은 만족하지만 실제 리프트와는 직교하는 형식들을 상대하게 된다.

이 장은 1~2절에서 유한 차원 선형대수와 장난감 예제(세 성분 벡터 공간 $\mathbb C^3$ 안의 직선들)로 아이디어를 다 보이고, 3절에서 실제 설정의 정의(정의 97.3.1~97.3.4)와 정리 97.3.1을 서술한다. 그래서 대학원 수준 설정을 모르는 독자도 1~2절은 거의 따라올 수 있다.

## 2. 배경 지식

### 2.1. 사영과 행렬식

벡터 공간 $V$ 안의 부분공간 $R$로의 **직교사영** $\mathrm{pr}_R$은 벡터를 $R$ 위의 가장 가까운 점으로 보낸다. 선형 사상 $G$를 $R$로 **압축**(compression)한다는 것은 $\mathrm{pr}_RG|_R$를 만드는 것이다. 쉽게 말해 $G$가 $R$에서 나가는 성분은 버리고 $R$ 안에 남는 부분만 본다.

### 2.2. $p$진 절댓값

소수 $\ell$에 대한 $\ell$-진 절댓값은 $|\ell|_\ell=1/\ell$이다. 정수가 $\ell$로 많이 나뉠수록 $|\cdot|_\ell$은 작다. 예컨대 $|12|_2=|4\cdot3|_2=1/4$, $|1/2|_2=2$이다. "$\ell$-진으로 정수적"이란 $|\cdot|_\ell\le1$이라는 뜻이다.

### 2.3. 앞 장들에서 가져오는 것

30장(합동 모듈), 23장(정부호 공간의 세타 리프트의 노름), 5장·7장(높이와 $\iota\mid\ell$), 39~41장(공간, 꼬임, 단일 리프트 $u_{\xi,j}$), 91장·92장(단사성과 $\dim H_g(W_j)=d_T$)이 쓰인다.

## 3. 상세

### 3.1. 압축 (§97.1)

단사 선형 사상 $u:A\to V$의 상을 $R$이라 하자.

**원문 문제 97.1.1.** 모든 $G\in\mathrm{End}\,V$에 대해

$$\det(u^*u)\cdot\det(\mathrm{pr}_RG|_R)=\det(u^*Gu).$$

이유는 이렇다. $u^*$는 $R^\perp$를 0으로 보내므로 $u^*Gu=u^*\,\mathrm{pr}_R\,G\,u$이다. $u$를 동형 $\varphi:A\to R$과 포함 사상의 합성으로 보면 우변은 $\varphi^*(\mathrm{pr}_RG|_R)\varphi$이다. 행렬식을 취하면 $\det(\varphi^*\varphi)\det(\mathrm{pr}_RG|_R)$이고 $\det(\varphi^*\varphi)=\det(u^*u)$이다.

**원문 문제 97.1.2.** 어떤 양의 연산자 $\Upsilon^\circ$($\langle y,\Upsilon^\circ y\rangle>0$)가 있어 $\langle u_\vartheta y',\Upsilon_\vartheta u_\vartheta y\rangle=\rho_\vartheta\langle y',\Upsilon^\circ y\rangle$이면, 즉 $u_\vartheta^*\Upsilon_\vartheta u_\vartheta=\rho_\vartheta\Upsilon^\circ$이면 문제 97.1.1에 $G=\Upsilon_\vartheta$를 넣어

$$Z(\vartheta)\,D_\vartheta=\det(\Upsilon^\circ)\,\rho_\vartheta^{\dim A}.$$

$\rho_1=1$이면 $Z(1)/Z(\vartheta)=(D_\vartheta/D_1)\rho_\vartheta^{-\dim A}$이다. 이것이 정리 97.3.1(a)와 문제 97.3.2의 모형이다. 우변이 $\vartheta$에 의존하는 부분은 $\rho_\vartheta^{\dim A}$ 하나뿐이라는 점이 핵심이다.

### 3.2. 장난감 예제로 직접 확인

원문의 장난감은 $\mathbb C^3$ 안의 직선 두 개와 꼬임 집합 $\{1,\vartheta\}$이다.

$$v_1=(1,-1,0),\ v_\vartheta=(1,1,-2),\qquad w_1=(2,0,1),\ w_\vartheta=(1,1,0),$$

$u_\bullet(z)=zv_\bullet$, $\Upsilon_\bullet=w_\bullet w_\bullet^*$. 하나의 열벡터 $v$에 대해 $Z=\|v\|^2$이고 $D=|\langle w,v\rangle|^2/\|v\|^2$이다(**문제 97.1.3**: $u$가 직선이므로 압축은 스칼라이고 $\Upsilon=ww^*$의 $v/\|v\|$ 성분의 크기).

**원문 문제 97.1.4.** 계산해 보자.

- $Z(1)=\|v_1\|^2=1+1+0=2$, $Z(\vartheta)=1+1+4=6$.
- $\langle w_1,v_1\rangle=2\cdot1+0\cdot(-1)+1\cdot0=2$이므로 $D_1=4/2=2$.
- $\langle w_\vartheta,v_\vartheta\rangle=1+1+0=2$이므로 $D_\vartheta=4/6=2/3$.
- $Z(1)D_1=4$이고 $Z(\vartheta)D_\vartheta=6\cdot\tfrac23=4$. 곱이 같다.

**원문 문제 97.1.5.** $w_\vartheta$를 $3w_\vartheta$로 바꾸면 $D_\vartheta=9\cdot\tfrac23=6$이고 $Z(\vartheta)D_\vartheta=36$이다. 곱 $Z(1)D_1=4$이므로 $\Upsilon^\circ=4$로 두면 $\rho_1=1$, $\rho_\vartheta=36/4=9$이다. 그러면 $(D_\vartheta/D_1)\rho_\vartheta^{-1}=(6/2)/9=1/3=Z(1)/Z(\vartheta)=2/6$이 되어 항등식이 확인된다.

**원문 문제 97.1.6**은 고유값으로 행렬식을 누르는 보조정리다. $G$의 모든 고유값 $\alpha$에서 $|f_0(\alpha)|\le c$이면 $|f_0(\det G)|\le c^{\dim Y}$이다. 행렬식이 고유값의 곱이라서($\det G=\prod\alpha_i$) 자명하다.

### 3.3. 가짜 리프트 ($\mathbb C^3$ 안에서) (§97.2)

$D_\vartheta$의 $\ell$-진 상한은 어디서 나올까? $V=\mathbb C^n$, $X\subseteq V$를 "모든 리프트가 만족하는 방정식으로 잘라낸 부분공간", $R\subseteq X$를 리프트들의 공간이라 하자. $F:=X\cap R^\perp$를 **가짜 리프트**라 부른다. 방정식은 만족하지만 리프트가 아닌 것들이다. $\Upsilon(R)\perp F$를 가정한다.

**원문 문제 97.2.1.** $y\perp F$이면 $\mathrm{pr}_Ry=\mathrm{pr}_Xy$이다. 이유는 $X=R\oplus F$(직교합)이라서 $y$의 $X$ 성분에서 $F$ 성분이 없기 때문이다.

장난감에서는 $e=$ 항등, $\mathbf H$를 모든 성분이 1인 $3\times3$ 행렬이라 하면 $X=\{y_1+y_2+y_3=0\}$이다(**문제 97.2.2**). 이 평면은 $v_1=(1,-1,0)$과 $v_\vartheta=(1,1,-2)$ 둘 다 포함한다(각각 성분합이 0). $X$는 2차원이고 $R_1=\mathbb Cv_1$, $R_\vartheta=\mathbb Cv_\vartheta$이므로 가짜 리프트는 서로 다른 쪽이다. $v_1\cdot v_\vartheta=1-1+0=0$이므로 직교하고 $F_1=\mathbb Cv_\vartheta$, $F_\vartheta=\mathbb Cv_1$이다.

**$\ell$-진 쪽의 비결.** $\mathbb Z^3$에서 $X$로의 사영은 정수성을 보존하지 않을 수 있다. 분모를 정리하는 최소 양의 정수 $c$는 합동 모듈 $\mathbb Z^n/((X\cap\mathbb Z^n)\oplus(X^\perp\cap\mathbb Z^n))$의 지수이다(30장). **원문 문제 97.2.7**에서 $\mathbb Q^3=(X\cap\mathbb Q^3)\oplus\mathbb Q(1,1,1)$이고 합동 모듈은 $\mathbb Z/3$이므로 $3\,\mathrm{pr}_X(\mathbb Z^3)\subseteq\mathbb Z^3$이다. 직접 확인해 보면 $e_1=(1,0,0)$의 $X$ 사영은 $e_1-\frac13(1,1,1)=\frac13(2,-1,-1)$이므로 3배하면 정수 벡터이고 3보다 작은 배수로는 안 된다.

**원문 문제 97.2.6.** $\Upsilon$가 정수 격자 $\mathcal L_\iota$를 보존하고, 어떤 $\Lambda\in\mathrm{End}\,R$가 $y\in\mathcal L_\iota$, $y\perp F$에서 $\Lambda(\mathrm{pr}_Ry)\in\mathcal L_\iota$를 만족하면 $|\iota(\det\Lambda\cdot D)|_\ell\le1$이다. 즉 $\Lambda$가 분모를 정리해 주기만 하면 $D$의 $\ell$-진 크기가 $|\iota(\det\Lambda)|_\ell^{-1}$ 이하이다. 이것이 정의 97.3.4의 "사영을 지운다(clear)"의 원형이다.

**원문 문제 97.2.8.** 장난감에서 $\Upsilon_1(R_1)\perp F_1$이고 $\Upsilon_\vartheta(R_\vartheta)\perp F_\vartheta$이다. 확인: $\Upsilon_1v_1=w_1\langle w_1,v_1\rangle=2w_1=(4,0,2)$이고 $F_1$의 생성원 $v_\vartheta=(1,1,-2)$와의 내적은 $4+0-4=0$이다. 그리고 $\Upsilon_\vartheta v_\vartheta=2w_\vartheta=(2,2,0)$과 $F_\vartheta$의 생성원 $v_1=(1,-1,0)$의 내적은 $2-2=0$이다. 그러면 아르키메데스 쪽: $|\sigma(D_1)|\le5$ ($D_1=2$는 정수라서 모든 $\sigma$에서 2, $5$는 $\exp(c)$로 문제 97.2.5가 주는 상한). $\ell$-진 쪽: $\iota\mid3$에서 $\Lambda=3$으로 지우면 $|D_\vartheta|_3\le3$이고 실제 $D_\vartheta=2/3$이라 $|2/3|_3=3$이므로 등호가 성립한다.

이 예가 정리 97.3.1(b)와 (c)가 말하는 두 종류의 상한(국소와 아르키메데스)을 작게 만들어 준 것이다.

### 3.4. 일반적인 진술 (§97.3)

실제 설정에서는 $H_g(W_j)$에서 가는 단일 리프트 $u_{\vartheta,j}$가 단사이고($\mathrm{R}_{\vartheta,j}$는 그 상), $\dim H_g(W_j)=d_T$이다([제91장](ch091-the-norm-of-one-lift.md), [제92장](ch092-equal-multiplicities.md)). 원문의 정의들은 다음과 같다.

- **정의 97.3.1** 헤케 값의 곱 $\mathcal H_j(\vartheta)=\prod_{i\in\{\varnothing,+,-\}}\mathrm{ex}_{z_i}(\mathcal M\cup Q_\vartheta,(\nu_i\vartheta^{\epsilon_i})^{-1})$는 [제93장](ch093-the-exchange-identity.md)의 교환 인수를 세 번 곱한 것이다. $z_\varnothing=(7m+k)/2$, $z_+=m$, $z_-=m/2$이다.
- **정의 97.3.2** 헤케 다항식 $\mathbf H_w=\sum_{i=0}^{r+t}(-c_w)^iq_w^{i(i-1)/2}T_{w,i}$의 핵 안의 $e_0$-상에서 $R$에 직교하는 것을 자리 $w$의 **가짜 리프트**라 부른다. 진짜 리프트가 $\mathrm{im}\,e_0\cap\ker\mathbf H_w$에 들어간다는 것은 비분기(unramified) 헤케 관계로서, 원문이 증명에서 가져온 입력이다(배경은 [Ra82]).
- **정의 97.3.3** 비교 연산자 $(\Upsilon_\vartheta)$는 앞 장 [제96장](ch096-the-cost-of-one-lift.md)에서 정리한 다섯 성질을 만족하는 연산자 족이다.
- **정의 97.3.4** 실수 $\mathrm{cl}(\ell)$이 사영을 지운다는 것은 $|\iota(\det\Lambda)|_\ell\ge e^{-(\dim R)r\,\mathrm{cl}(\ell)}$인 $\Lambda$가 있어서 $\Lambda(\mathrm{pr}\,y)$가 정수적이 되는 것이다.

**정리 97.3.1.** $1\le j\le m$이고 $(\Upsilon_\vartheta)$가 비교 연산자일 때,

- (a) $\det(u^*_{\vartheta,j}u_{\vartheta,j})\,D_\vartheta\,(\mathcal H_j(\vartheta)/\mathcal H_j(1))^{-d_T}$는 0이 아니고 $\vartheta$에 의존하지 않는다.
- (b) $\ell\nmid\mathrm{Nm}\,Q_\vartheta$, $\iota\mid\ell$, 사영을 지우는 $\mathrm{cl}(\ell)$에서 $|\iota(D_\vartheta)|_\ell\le e^{d_Tr\,\mathrm{cl}(\ell)}$.
- (c) 모든 $\sigma\in\mathrm{Aut}(\mathbb C)$에서 $\log|\sigma(D_1)|\le(C/2)d_Tfm bL^2$.

(a)는 3.1절의 문제 97.1.2를 정리 97.3.1의 설정에 옮긴 것이고($\rho_\vartheta=\mathcal H_j(\vartheta)/\mathcal H_j(1)$), (b)는 문제 97.2.6을 형식 공간으로 옮긴 것, (c)는 문제 97.2.5와 비교 연산자의 성질 (5)에서 나온다. 이 증명에서 필수 입력은 "$e_0$가 자기수반이고 $\mathbf H_w$가 자기 수반과 가환이라는 사실"이다(원문: "We use two adjoint facts from the proof"). 이 부분은 대학원 수준이라 아이디어만 소개한다.

**문제 97.3.2.** (a)를 $\vartheta^j$와 $1$에서 쓰면

$$\frac{Z_j(1)}{Z_j(\vartheta)}=\frac{D_{\vartheta^j}}{D_1}\Bigl(\frac{\mathcal H_j(\vartheta^j)}{\mathcal H_j(1)}\Bigr)^{-d_T}.$$

이 식이 [제96장](ch096-the-cost-of-one-lift.md)의 출발점이다.

### 3.5. 변형 문제 직접 풀어 보기 (문제 97.4.2)

원문의 변형 문제는 이렇다. $X=V=\mathbb C^2$, $R=\mathbb C(1,1)$, $\Upsilon=\mathrm{diag}(1,0)$, 표준 내적이다. $R$로의 직교사영 $\mathrm{pr}_R$은 단위벡터 $e=(1,1)/\sqrt2$에 대한 $ee^*$이다. 압축 $\mathrm{pr}_R\Upsilon|_R$는 $R$가 1차원이므로 스칼라이고 값은 $\langle e,\Upsilon e\rangle=\tfrac12(1\cdot1+1\cdot0)=\tfrac12$이다. 따라서 $D=1/2$이고 $|1/2|_2=2$이다. 원문이 묻는 두 번째 질문은 "사영을 $X$ 위로 지우고 가짜 리프트에 대한 직교성을 버리면 어디가 깨지는가"이다. 이 예에서는 $X=V$이므로 $F=X\cap R^\perp=\mathbb C(1,-1)$이 가짜 리프트이고, $\Upsilon(1,1)=(1,0)$이 $F$와 직교하지 않는다($\langle(1,0),(1,-1)\rangle=1$). 곧 가정 $\Upsilon(R)\perp F$가 깨져서 $\mathrm{pr}_R y=\mathrm{pr}_X y$ 같은 환원이 더는 쓰이지 않는다.

## 4. 직관과 비유

아파트 건물(전체 공간 $V$)에서 특정 층(상 $R$)의 거주자들만 투표에 참여한다고 하자. 압축 $D$는 "다른 층의 의견은 무시하고 그 층 안에서만 모은 표 수"이다. 가짜 리프트는 그 층과 같은 건물 설계(리프트의 방정식)를 만족하지만 거주자가 아닌 "유령 입주자"이다. 유령 입주자가 있는 상태에서 표를 세면 오차가 나므로, 연산자 $\Upsilon$를 유령과 직교하게(= 유령의 의견은 반영하지 않게) 만들어 두는 것이 이 장의 설계 포인트이다.

## 5. 증명 전체에서의 위치

- 정리 97.3.1과 문제 97.3.2는 [제96장](ch096-the-cost-of-one-lift.md)(정리 96.2.1의 입력), 98장([제98장](ch098-the-comparison-operator.md): 비교 연산자의 구성), 100장(헤케 곱의 분해), 103장에서 쓰인다(원문 "Used in"). 정의 97.3.2는 102~104장과 Overview에서 쓰이는 정의이다.
- 문제 97.1.2는 [제98장](ch098-the-comparison-operator.md)의 문제 98.1.1에서 쓰이고, [제90장](ch090-the-determinant-of-a-chain.md)도 문제 97.3.2를 인용한다.
- 큰 그림에서는 크기와 나누어떨어짐을 비교하는 행렬식 부등식에서 "정확히 계산하기 어려운 그람 행렬식을 두 연산자 비교로 우회하는" 부분이다.

## 6. 믿고 쓰는 것

- 비분기 헤케 관계(진짜 리프트가 $\mathrm{im}\,e_0\cap\ker\mathbf H_w$에 속함)는 증명에서 가져온 입력이다([Ra82]).
- $e_0$의 자기수반성과 $\mathbf H_w$가 자기 수반과 가환이라는 사실.
- 정수 격자에서 한 형식의 상수배가 정수적이 되지만 절댓값이 1을 넘는 배수에서는 정수성을 잃는다는 사실(문제 97.3.1, 가우지(gauge)에 대한 계산은 Lean 증명 쪽에 있음).
- 비교 연산자 클래스 자체의 존재는 [제98장](ch098-the-comparison-operator.md)의 정리 98.5.1에 맡겨 둔다.
- Lean 형식화 [GL]에서 정리 97.3.1은 `Data.IsComparisonOperator.exists_normDet_sq_mul_det_eq` 등에 해당한다고 원문이 적었다.

## 7. 여담

- 장난감 예제의 $\mathbb Z/3$ 합동 모듈은 $X=\{y_1+y_2+y_3=0\}$와 $(1,1,1)$이 서로 직교하지만 $\mathbb Z^3$을 정확히 나누지는 못하고 지수 3만큼 어긋난다는 뜻이다. 이 3이 $D_\vartheta=2/3$의 분모 3의 정체이다.
