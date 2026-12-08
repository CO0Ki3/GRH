# 제76장. 시소 텐서: 이동된 진공, 붙임, 단위

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제75장. 절단과 시소 텐서](ch075-cuts-and-the-seesaw-tensor.md) · 다음 장: [제77장. 합성 리프트의 나누어떨어짐](ch077-divisibility-of-the-composite-lift.md)

| 원제 | The seesaw tensor: translated vacua, gluing and the unit |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051500--the-seesaw-tensor-translated-vacua-gluing-and-the-unit__workbook.html) |
| 체감 난이도 | ★★★★★ (국소 와일 표현 계산이 많다. 유한 모델과 스칼라 정리 부분만 고등학생도 따라간다) |
| 증명에서의 역할 | 시소 항등식의 마지막 단계: 시소 텐서를 "붙임 텐서의 정수적 결합"으로 쓰고, 분모와 크기를 통제해 사슬 데이터 $\Psi$와 0이 아닌 스칼라 $c$를 만든다 |

## 1. 개요

[제75장](ch075-cuts-and-the-seesaw-tensor.md)에서 시소 텐서 $\mathrm{ss}_\xi$는 컷 위에서 평가된 쌍 데이터를 합한 것이었다. 이 장은 세 가지 국소적 사실(잉여 가군 위의 푸리에 반전, 진공의 격자 모델, $N$에서의 이웃 격자)로 $\mathrm{ss}_\xi$를 **이동된 진공들의 붙임 텐서** $\mathrm{gl}(\mathfrak t)$들의 결합으로 표현한다. 정리 76.5.1은 $\mathrm{ss}_\xi=\sum_{\mathfrak t}r_{\xi,\mathfrak t}\,c_{\mathrm{gl}}\,\mathrm{gl}(\mathfrak t)$이고, 계수가 $\mathrm{Nm}\,Q_\xi$ 밖에서 정수적(분모 $c_{\mathrm{res}}^{2m}$)이며 자명한 꼬임에서는 계수 크기의 로그가 $O(mfn_m^2\log M)$임을 말한다.

마지막에 스칼라를 정리해 [제71장](ch071-the-seesaw-identity.md) 정리 71.4.1을 완성한다. 곱 $c'c_{\mathrm{gl}}$이 0이 아니면 $c=c'c_{\mathrm{gl}}/c_{\mathrm{res}}^{2m}$, 0이면 $c=1,\Psi=0$. 이 선택 덕분에 정리는 "$c\ne0$"이라는 약속을 만족시킨다. 원문은 "$c$의 크기에 대해서는 아무 말도 하지 않는다"고 명시한다.

## 2. 배경 지식

### 2.1. 정수성과 분모를 세는 이유

증명 전략은 "크기 대 나누어떨어짐"([제5장](../part2-method/ch005-slope-method.md))이다. 나누어떨어짐을 얻으려면 계수가 정수여야 하고(또는 알려진 분모만 있어야 하고), 크기를 얻으려면 계수의 절댓값 합이 작아야 한다. 이 장은 그 둘을 "분모 $\mathfrak d$, 크기 $\mathfrak s$"의 결합이라는 개념(정의 76.1.1)으로 정리한다. 고교 수준 비유: 요리 레시피에서 재료 양을 분수로 쓸 때, 분모가 있으면 그 분모만큼 전체를 키워야 정수 개의 재료가 된다. "분모 $\mathfrak d$, 크기 $\mathfrak s$"는 "$\mathfrak d$배로 키우면 정수 계수이고 계수 크기의 합이 $\mathfrak s$ 이하"라는 뜻이다.

### 2.2. 진공과 이동

"진공"(vacuum) $\mathrm{vac}$은 국소 와일 표현(Schrödinger 모형)에서 격자의 지시함수에 해당하는 특별한 벡터이다 ([제71장](ch071-the-seesaw-identity.md) 3.3.2 참조). 하이젠베르크 연산자 $\mathrm{Heis}(\mathfrak z)$는 평행이동과 지표곱을 합친 것이며, $\mathfrak z$가 격자 $\Lambda$에 속하면 진공을 움직이지 못한다 (L1).

## 3. 상세

### 3.1. 잉여 가군과 푸리에 반전 (76.1)

수준 $\mathfrak m=(\pi_M)\prod_{w\in Q_\xi}w$ 위에서 데이터 $\mathbf 1_j(\xi)$는 포함 행렬의 잉여류 $\mathfrak i\in\mathsf A_{\mathfrak m}=(\mathcal O_E/\mathfrak m)^n$에 놓인 점질량(point mass)에 대응하는 연산자를 진공에 적용한 것이다. 점질량은 지표들의 직교성으로 전개된다.

**문제 76.1.2**. $\text{점질량}=|\mathsf A_{\mathfrak m}|^{-1}\sum_{\mathfrak b}\psi_{\mathfrak m}(-\mathfrak i\cdot\mathfrak b)\chi_{\mathfrak b}$. 따라서

$$\mathbf 1_j(\xi)=|\mathsf A_{\mathfrak m}|^{-1}\sum_{\mathfrak b}\psi_{\mathfrak m}(-\mathfrak i\cdot\mathfrak b)\,\mathrm{Heis}(t_{\mathfrak b})\mathrm{vac},$$

계수의 $\sigma$-켤레 절댓값의 합은 모든 $\sigma\in\mathrm{Aut}\,\mathbb C$에 대해 1이다 (항이 $|\mathsf A_{\mathfrak m}|$개이고 각 계수의 절댓값이 $|\mathsf A_{\mathfrak m}|^{-1}$이기 때문).

#### 3.1.1. 직접 해 보기: $\mathbb F_{11}$에서의 푸리에 직교성 (원문 문제 76.1.1)

덧셈군 $\mathbb Z/5$와 값이 $\mathbb F_{11}$의 5제곱근인 지표로 직교성을 계산해 보자. 먼저 3의 위수: $3^1=3,\ 3^2=9,\ 3^3=27\equiv5,\ 3^4=15\equiv4,\ 3^5=12\equiv1\pmod{11}$이므로 위수 5. 그러면 $\sum_{l=0}^{4}3^{\,l(j-2)}$는

- $j=2$이면 모든 항이 $3^0=1$이어서 합은 $5$.
- $j\ne2$이면 $\rho:=3^{j-2}\ne1$이 5제곱근이므로 $\sum_{l=0}^4\rho^l=\dfrac{\rho^5-1}{\rho-1}=0$.

그래서 $j=0,\dots,4$에서 합은 $0,0,5,0,0$. 푸리에 반전이 "원하는 한 점만 남기고 나머지는 상쇄"한다는 것의 가장 작은 판이다. 원문 문제 76.1.3은 이를 이용해 $\mathbf 1_j(\xi)$가 $\mathrm{Heis}(\mathfrak z)\mathrm{vac}$들의 결합이며 분모 $|\mathcal O_E/\pi_M\mathcal O_E|^n$, 크기 1이라고 한다 ($\bar\pi_M\mathfrak z$가 $q$ 밖에서 정수적).

### 3.2. 격자 모형 (76.2)

원문은 와일 표현의 네 가지 성질 (L1)~(L4)를 [GL]의 정규화로 가져온다. 그중 (L4)는 $\omega(h)\mathrm{vac}=c_h\sum_{\mathfrak z\in\Lambda/(\Lambda\cap h^{-1}\Lambda)}\mathrm{Heis}(h\mathfrak z)\mathrm{vac}$이고, $c_h\ne0$이며 $h$가 모든 유한 자리에서 정수적이면 $c_h=1$이다. 결과:

- (문제 76.2.2) $h$가 $q$ 밖에서 정수적이면 $\omega(h)\mathrm{Heis}(\mathfrak z_0)\mathrm{vac}$는 $\mathrm{Heis}(\mathfrak z)\mathrm{vac}$들의 결합으로 분모 1, 크기 1.
- (문제 76.2.3) 국소체 위의 자기쌍대 격자 $L$과 등방 부분공간 $I$에 대해 $L\cap I^\perp$의 $I^\perp/I$ 위 상은 자기쌍대 격자이다. 이것이 쌍의 "영항 격자"(zero-term lattice)의 자기쌍대성의 국소 판이다.

### 3.3. $N$에서의 이웃 (76.3)

**정의 76.3.1**은 쌍 $i$의 **이웃 격자**(neighbor lattice)를 $\gamma_P:=1+(\pi_P-1)e_Pe_P^*$ 로 정의한다. $e_P=e+\bar u_{-1}\bar{\mathbf 1}_Pe''$이고 $\pi_P$는 $P$ 위에서 $\pi_N$, $\bar P$ 위에서 $\bar\pi_N^{-1}$이다. 문제 76.3.1은 $e_P^*e_P=1$, $\pi_P\bar\pi_P=1$이고 $\gamma_P$가 유니타리임을 말한다.

#### 3.3.1. 직접 해 보기: $N=5$ 장난감 모델 (원문 문제 76.3.2~76.3.3)

분해 대수 $\mathbb Q_5\times\mathbb Q_5$, $\pi_N=(5,1)$, $u_{-1}=(1,-1)$, $\mathbf 1_P=(1,0)$으로 하자. 켤레는 두 성분을 맞바꾼다. 그러면

- $\bar u_{-1}=(-1,1)$, $\bar{\mathbf 1}_P=(0,1)$, 곱 $\bar u_{-1}\bar{\mathbf 1}_P=(0,1)$이므로 $e_P=e+(0,1)e''$. 성분별로 $e_P=\bigl((1,1),(0,1)\bigr)$ (원문 그대로).
- $\pi_P$: $P$ 위에서 $\pi_N=5$, $\bar P$ 위에서 $\bar\pi_N^{-1}$. $\bar\pi_N=\overline{(5,1)}=(1,5)$이고 그 역수의 $\bar P$ 성분은 $1/5$. 따라서 $\pi_P=(5,\tfrac15)$이고 $\pi_P\bar\pi_P=(5,\tfrac15)\cdot(\tfrac15,5)=(1,1)$ ($\bar\pi_P$는 성분을 맞바꾼 것).
- 원문이 주는 $w$, $\bar w$ 성분은 $G=\bigl(\begin{smallmatrix}5&4\\0&1\end{smallmatrix}\bigr)$, $G'=\bigl(\begin{smallmatrix}1/5&0\\-4/5&1\end{smallmatrix}\bigr)$이다. 이 둘이 서로 역전치 관계 $G^tG'=1$임은 직접 곱해 확인된다.

$$G^tG'=\begin{pmatrix}5&0\\4&1\end{pmatrix}\begin{pmatrix}1/5&0\\-4/5&1\end{pmatrix}=\begin{pmatrix}1&0\\4/5-4/5&1\end{pmatrix}=I.$$

(문제 76.3.3) $G$는 정수적이고, $G'\mathbb Z_5^2+\mathbb Z_5^2$는 $\mathbb Z_5^2$에 $\tfrac15(1,1)^t$를 더한 것으로, $\mathbb Z_5^2$ 법의 5개 류는 $\tfrac15(y,y)^t$ ($y=0,\dots,4$)이다. 핵심: 두 행에 붙는 잉여가 **독립이 아니라 같은 $y$ 하나**로 표시된다. 이것이 정의 71.4.3의 붙임이 "두 인수에 같은 잉여를 쓴다"는 이유이다. 원문 71.6.2가 이를 유한 모델($(-u,u)$ 평균은 고정, $(-u,v)$ 평균은 소멸)로 설명했다.

**명제 76.3.1**. 이동된 진공 한 쌍의 평가가 붙임 텐서들의 평균이 된다.

$$\boxtimes^{-1}\mathrm{zt}_f\mathrm{Heis}(A_f)\mathrm{Heis}(\mathfrak z)\mathrm{vac}=C_i\sum_a\frac{\epsilon_a}{K}\mathrm{Gl}_i\bigl(\mathrm{Heis}(t_{1,a})\mathrm{vac}\otimes\mathrm{Heis}(t_{2,a})\mathrm{vac}\bigr).$$

$\epsilon_a$는 0 또는 1의 거듭제곱근, $K$는 이웃 격자 몫의 개수, $K\mid|\mathcal O_E/\pi_M\mathcal O_E|^{(n_{2i}+n_{2i+2})n_{2i+1}}$이며 계수 $\epsilon_a/K$의 절댓값 합은 켤레마다 최대 1이다.

### 3.4. 불변성 (76.4)

#### 3.4.1. 직접 해 보기: 궤도 합은 고정된다 (원문 문제 76.4.1)

$\mathrm{sw}$를 $\mathbb Q^2$의 좌표 교환이라 하자. $v=(1,2)^t$, $v'=(3,-1)^t$일 때 $X=vv'^t=\bigl(\begin{smallmatrix}3&-1\\6&-2\end{smallmatrix}\bigr)$이고 $\mathrm{sw}\,X\,\mathrm{sw}^t$는 행과 열을 모두 바꾼 $\bigl(\begin{smallmatrix}-2&6\\-1&3\end{smallmatrix}\bigr)$이다. 궤도의 합은

$$\begin{pmatrix}3&-1\\6&-2\end{pmatrix}+\begin{pmatrix}-2&6\\-1&3\end{pmatrix}=\begin{pmatrix}1&5\\5&1\end{pmatrix}.$$

이 행렬은 행·열을 모두 바꿔도 그대로이므로 고정된다. 일반 사실(문제 76.4.2): 군 $H$가 유한 집합들에 작용하고 중복도가 $H$-불변이며 $\mathcal E(bc)=b\mathcal E(c)$이면 $\sum_c\prod_j\mathrm{mult}_j(c_j)^{-1}\mathcal E(c)$는 $H$에 의해 고정된다 (치환 $c\to bc$). 레벨 $K^X_j$의 원소 $b_j$가 컷을 치환하고 중복도를 보존하므로(문제 75.1.3), $\mathrm{ss}_\xi$는 $\bigotimes_j\omega^X_j(b_j,b_{j+1})$ ($b_m=1$)에 의해 고정된다. 이것이 사슬 데이터 정의 71.4.4의 마지막 조건 (iv)이다.

### 3.5. 분모와 크기 (76.5)

$c_{\mathrm{res}}:=M^{fn_m^2}$ (정의 76.5.1).

#### 3.5.1. 직접 해 보기: 지수 $\mathfrak e_i\le4n_m^2$ 점검 (원문 문제 76.5.1)

$\mathfrak e_i=\dim Y_{2i}\dim Y_{2i+1}+\dim Y_{2i+1}\dim Y_{2i+2}+(n_{2i}+n_{2i+2})n_{2i+1}$. 원문의 점검용 대입: $Y$의 세 차원과 $X$의 세 계수에 1,2,3을 넣으면

$$\mathfrak e_i=1\cdot2+2\cdot3+(1+3)\cdot2=2+6+8=16\le4\cdot3^2=36.$$

(원문은 $16\le 4\cdot3^2$로 쓴다.) 모든 차원이 $n_m$ 이하이면 각 곱이 $n_m^2$ 이하이므로 항 네 개로 $\mathfrak e_i\le4n_m^2$. 그러면 $|\mathcal O_E/\pi_M|^{\mathfrak e_i}=M^{f\mathfrak e_i}$이 $c_{\mathrm{res}}^4$를 나눈다.

문제 76.5.2는 분모는 곱해지고 크기는 곱해진다는 합성 규칙, 문제 76.5.3은 $\mathrm{ss}_\xi$의 크기가 $\prod_{j<m}|\mathrm{Cut}_j(\xi)|$이고 자명 꼬임에서 $\log(1+\text{크기})=O(mfn_m^2\log M)$임을 말한다 ([제75장](ch075-cuts-and-the-seesaw-tensor.md) 문제 75.1.5). 결합하면

**정리 76.5.1**. 모든 꼬임 지표 $\xi$에 대해 유한 지지 계수 $r_{\xi,\mathfrak t}$가 있어 $\mathrm{ss}_\xi=\sum_{\mathfrak t}r_{\xi,\mathfrak t}c_{\mathrm{gl}}\mathrm{gl}(\mathfrak t)$, $c_{\mathrm{res}}^{2m}r_{\xi,\mathfrak t}\in\mathcal O^{[q]}$, $Q_\xi=\varnothing$이면 모든 $\sigma$에서 $\log\bigl(1+\sum_{\mathfrak t}|\sigma(r_{\xi,\mathfrak t})|\bigr)\ll mfn_m^2\log M$. 여기서 $c_{\mathrm{gl}}=\prod_i C_i/(c_{\mathrm{vac}}^{n_{2i}n_{2i+1}}c_{\mathrm{vac}}^{n_{2i+1}n_{2i+2}})$는 0이 아닌, 선택에만 의존하는 수다.

### 3.6. 단위와 시소 항등식 (76.6)

#### 3.6.1. 직접 해 보기: 스칼라를 0이 아니게 만들기 (원문 문제 76.6.1)

원문의 숫자 예: $c'=2$, $c_{\mathrm{gl}}=3$, 분모 $4$, $r=(\tfrac14,-\tfrac12)$. 스칼라 $c'c_{\mathrm{gl}}/4=6/4=\tfrac32$는 0이 아니므로 [제71장](ch071-the-seesaw-identity.md) 문제 71.5.5에서 $u=c'^{-1}$ 꼴: $u=\tfrac23$, $c=u^{-1}=\tfrac32$. 분모를 지워 $\Psi=4r=(1,-2)$를 얻고

$$c\Psi=\tfrac32(1,-2)=(\tfrac32,-3)=c'c_{\mathrm{gl}}\,r=6\bigl(\tfrac14,-\tfrac12\bigr)=(\tfrac32,-3).$$

스칼라가 0이면 $c=1$, $\Psi=0$으로 둔다. 어느 쪽이든 $c\ne0$이고 항등식 "$\text{왼쪽}=c\cdot\text{오른쪽}$"이 성립한다 (0=0). 이것이 정리 71.4.1의 "$c\in\mathbb C^\times$"의 정체다.

**명제 76.6.1**. 꼬임 $\vartheta$에 대해 $\mathcal V$를 $M\,\mathrm{Nm}\,Q_\vartheta$를 나누는 소수 위의 유한 자리들의 집합이라 하고, $c'c_{\mathrm{gl}}\ne0$이면 $\Psi(\mathfrak t)=c_{\mathrm{res}}^{2m}\sum_{\mathbf 1_{\mathcal V}\mathfrak t'=\mathfrak t}r_{\vartheta,\mathfrak t'}$, 아니면 $\Psi=0$으로 둔다. 이것이 $\vartheta$의 사슬 데이터이고, $Q_\vartheta=\varnothing$이면 $\log\bigl(1+\sum_{\mathfrak t}|\sigma\Psi(\mathfrak t)|\bigr)\ll mfn_m^2\log M$. ($\mathcal V$ 위의 성분을 0으로 만들어도 붙임 텐서가 변하지 않는다: 문제 76.6.2.)

이제 정리 75.2.2, 76.5.1, 명제 76.6.1, 문제 71.5.5로 정리 71.4.1이 증명된다고 원문은 쓴다: $c=c'c_{\mathrm{gl}}/c_{\mathrm{res}}^{2m}$ (곱이 0이 아닐 때), 아니면 $c=1,\Psi=0$.

## 4. 직관과 비유

시소 텐서는 "여러 재료를 중복도로 나눠 섞은 큰 국"이다. 이 장은 그 국이 사실은 "표준 육수(붙임 텐서 $\mathrm{gl}(\mathfrak t)$)를 정수 비율에 가깝게 섞은 것"임을 증명한다. 비율의 분모는 $c_{\mathrm{res}}^{2m}$ 이내, 비율의 크기 합은 $e^{O(mfn_m^2\log M)}$ 이내다. 마지막으로 국 전체에 곱해진 "알 수 없는 맛 상수" $c'$를 하나의 스칼라 $c$로 정리해 두는데, 이 상수가 0이어도 전체 방정식이 무너지지 않게 설계된다.

## 5. 증명 전체에서의 위치

- 시소 항등식([제71장](ch071-the-seesaw-identity.md))의 마지막 단계. 정리 76.5.1과 명제 76.6.1이 그 증명에 직접 인용된다. 원문의 "정리 A" 개요도 시소 항등식, 합성 리프트의 크기·나누어떨어짐(정리 88.3.6과 77.6.2)을 쓴다.
- 평범한 진공 텐서 $\mathrm{pl}(\mathfrak t)$ (정의 76.6.1)는 [제77장](ch077-divisibility-of-the-composite-lift.md)의 나누어떨어짐 증명에서 쓰인다. 원문은 $\mathfrak t$가 $N$ 위에서 사라지면 $\mathrm{gl}(\mathfrak t)$가 $\mathrm{pl}(\mathfrak t+\mathfrak g_y)$를 잉여 $y$에 대해 합한 것이라고 한다.
- 계수 크기의 로그 상한이 정리 A의 크기 쪽 입력이 된다 ([제88장](ch088-the-size-of-the-composite-lift.md)).

## 6. 믿고 쓰는 것

원문의 말: "두 와일 모델과 그 승수 한계, 영항 격자와 그 들어올림, 쌍 평가, 레벨 아래의 등변성, $Y_m$ 위 대수적 형식으로의 이행을 가져온다(We take as given...)". 구체적으로:

- (L1)~(L4)와 승수 $c_h$의 한계 (고전적 격자 모델, [GL]에서 증명).
- 적분 들어올림 계산과 쌍 평가 (명제 76.3.1의 입력, [GL]).
- 이웃 격자 몫의 개수에 대한 상한 (Lean: `NeighbourLattice`).
- 레벨 하의 등변성과 $K^X_j\hookrightarrow R_j(\mathbb A_f)\cap K^{Y\circ}_j$ 사상.

## 7. 여담

- 원문의 Lean 형식화에서 정리 76.5.1은 `Data.exists_isAdmissibleCombination_seesawDatum`, 정리 71.4.1은 `Data.seesaw_identity`이다. "허용 결합"(`IsAdmissibleCombination`)이 이 장의 정의 76.1.1(분모 $\mathfrak d$, 크기 $\mathfrak s$ 결합)을 그대로 옮긴 것이다.
- 문제 76.1.1이 $\mathbb F_{11}$을 고른 이유는, $11-1=10$이 5로 나누어지므로 5제곱근이 존재하기 때문이다. 유한체에는 위수 5인 원소가 있다는 것을 작은 소수로 보여 주려는 장치로 보인다 (원문이 이유를 설명하지는 않는다).
