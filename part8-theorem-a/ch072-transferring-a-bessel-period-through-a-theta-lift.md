# 제72장. 세타 리프트를 통한 베셀 주기의 전달

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제71장. 시소 항등식](ch071-the-seesaw-identity.md) · 다음 장: [제73장. 리프트 두 개씩](ch073-two-lifts-at-a-time.md)

| 원제 | Transferring a Bessel period through a theta lift |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051200--transferring-a-bessel-period-through-a-theta-lift__workbook.html) |
| 체감 난이도 | ★★★★★ (정리는 대학원 수준. $\mathbb F_3$ 위의 작은 예제는 가능) |
| 증명에서의 역할 | 시소 항등식 증명의 첫 단계: 리프트 한 번이 베셀 주기를 "다음 공간의 주기"로 옮겨 놓는다 (정리 72.4.4) |

## 1. 개요

[제71장](ch071-the-seesaw-identity.md)에서 시소 항등식의 증명은 네 단계로 소개되었다. 이 장은 그중 첫 번째, 리프트 **한 번**에 대한 보조정리를 다룬다. 주장은 다음과 같다. 공간 $V$의 베셀 부분군 $R$ 위의 함수 $\mathcal W$를 세타 함수와 곱해 $R$를 따라 적분한 것은, "전달(transfer)" $\mathcal W'$를 새 공간 $V'$의 군 $U(V')$ 위에서 (분모를 $R'(F)$로 줄인 채) 적분한 것과 같다 (정리 72.4.4).

원문의 구성이 독특한 점은 증명을 읽기 전에 먼저 소체 $\mathbb F_3$과 $\mathbb F_9$ 위의 **유한 장난감 모델**로 메커니즘을 보여 주는 것이다. 유한체 위에서는 "어떤 항이 살아남고 어떤 항이 소멸하는가"를 손으로 셀 수 있다. 이 해설에서도 그 부분을 직접 따라간다. 정리 자체의 증명은 아델 위의 푸리에 전개와 위트(Witt)의 확장정리, 이산군의 풀기(unfolding) 등을 쓰며, 이 해설에서는 아이디어와 구조만 소개한다.

## 2. 배경 지식

### 2.1. 베셀 주기란

푸앵카레 사상의 정의에서 나온 적분 $\langle\mathcal P_{g,\lambda}\varphi,y\rangle=\int_{[R_0]}\mathcal W_{\lambda,\varphi}(r)\overline{y(r(g,1))}dr$를 베셀 주기라 부를 수 있다 ([제43장](../part7-theorem-b/ch043-bessel-poincare-series-and-their-gram-operators.md)). 곡선 위의 함수를 곡선을 한 바퀴 돌며 적분하는 "고리 적분"과 비슷하지만, 여기서는 군의 부분군 $R$를 한 바퀴 도는 적분이다.

### 2.2. 풀기(unfolding)의 아이디어

합 $\sum_{\gamma\in\Gamma/\Gamma'}$ 와 적분 $\int_{\Gamma\backslash G}$을 합쳐 $\int_{\Gamma'\backslash G}$ 하나로 만드는 기술을 **풀기**(unfolding)라 한다. 고교 수준 비유: 달력의 7일을 매 주마다 적분한 것과 전체 연도를 한 번에 적분한 것이 같다는 것. [제10장](../part2-method/ch010-poincare-series-and-near-orthogonality.md)에서 이미 나왔다.

### 2.3. 문자열(string)과 등급(grade)

이 장에서 공간은 "정부호 부분 + 문자열"로 이루어진다. 문자열 기저 $f_0,\dots,f_{s-1}$는 반대각선 쌍을 갖고, $f_i$의 **등급**(grade)은 $s-1-2i$이다 (정의 72.2.1~72.2.2). 길이 3이면 등급이 $2,0,-2$, 길이 2이면 $1,-1$이다. 정부호 부분의 벡터의 등급은 0이다. 베셀 부분군은 "등급을 낮추지 않는" 행렬들의 군이다.

## 3. 상세

### 3.1. $\mathbb F_3$ 위의 평면에서 지표와 세타 (72.1)

$\mathbb F_3^2$에서 $Q(v)=v_1^2+v_2^2$, $\zeta_3=e^{2\pi\mathrm i/3}$, $(n(b)\phi)(v)=\zeta_3^{bQ(v)}\phi(v)$, $\theta(\phi)=\sum_v\phi(v)$로 둔다. 예로 $\phi(v)=1+[v_1]+2[v_2]$ ($[\cdot]\in\{0,1,2\}$는 최소 잉여).

#### 3.1.1. 직접 해 보기 1: 층별 합 (원문 문제 72.1.1)

$\mathbb F_3$에서 제곱은 $0^2=0,\ 1^2=1,\ 2^2=1$이다. $Q(v)$의 값별로 점을 분류하자.

- $Q=1$: $(1,0),(2,0),(0,1),(0,2)$. $\phi$ 값은 각각 $1+1=2,\ 1+2=3,\ 1+2=3,\ 1+4=5$이므로 합 $13$.
- $Q=2$: $(\pm1,\pm1)$ 네 점. $\phi(1,1)=4$, $\phi(1,2)=6$, $\phi(2,1)=5$, $\phi(2,2)=7$이므로 합 $22$.
- $Q=0$: 원점뿐. $\phi(0,0)=1$.

원문이 말한 $13,22,1$ ($j=0,1,2$일 때 $Q=1+j$)과 일치한다.

#### 3.1.2. 직접 해 보기 2: 지표에 대한 주기 (원문 문제 72.1.2)

$\theta(n(b)\phi)=\sum_v\zeta_3^{bQ(v)}\phi(v)$이므로, 지표 $\zeta_3^{-b}$와 곱해 $b$에 대해 평균을 내면

$$\frac13\sum_b\zeta_3^{-b}\theta(n(b)\phi)=\sum_v\phi(v)\cdot\frac13\sum_b\zeta_3^{b(Q(v)-1)}.$$

안쪽 합은 $Q(v)=1$이면 $1$, 아니면 $0$ (단위근의 합). 그래서 $\sum_{Q(v)=1}\phi(v)=13$이 나온다. "지표에 맞춘 주기에서는 $Q(v)=1$인 $v$만 살아남는다"가 요점이다. 이것이 정리 72.4.4의 장난감 판이다. 푸리에 계수 하나를 뽑는 연산이 곧 "베셀 주기"인 셈이다.

#### 3.1.3. 직교군과 궤도 (원문 문제 72.1.3~72.1.4)

$-1$이 $\mathbb F_3$의 제곱이 아니므로 $Q$는 등방적 벡터가 없다(anisotropic). $O(Q)$의 원소는 8개(부호와 좌표 교환), $v_0=(1,0)$의 안정자군은 2개, $v_0$의 궤도는 $\{Q=1\}$ 네 점이다. 원문 문제 72.1.4는 이로부터

$$\sum_{h}z(h)\,\mathrm{cf}(h\phi)=\sum_h\Bigl(\tfrac1{|\mathrm{Stab}|}\sum_\gamma z(\gamma h)\Bigr)\phi(h^{-1}v_0)$$

를 얻는다. 요약: 푸리에 계수의 합은 "궤도 위로 풀린 합"으로 바뀐다. 이것이 풀기의 유한 모델이다.

### 3.2. 문자열, 등급, 문자열 사상 (72.2)

$E=\mathbb F_9=\mathbb F_3[\mathrm i]$ ($\bar{\mathrm i}=-\mathrm i$), $N=1$로 하고 길이 3과 길이 2의 문자열 공간 $V,V'$(정부호 부분 없음)를 잡는다. $J_V=\mathrm{antidiag}(1,-1,1)$, $J_{V'}=\mathrm{antidiag}(1,1)$, 등급은 $V$에서 $2,0,-2$, $V'$에서 $1,-1$. **문자열 사상**(string map) $\mathrm{st}\colon V\to V'$는 $\bigl(\begin{smallmatrix}1&0&0\\0&-1&0\end{smallmatrix}\bigr)$이다.

(원문 문제 72.2.1)은 $J_V$에 대해 유니타리인 상삼각 유니포텐트 행렬 $u=\bigl(\begin{smallmatrix}1&a&b\\0&1&\bar a\\0&0&1\end{smallmatrix}\bigr)$ ($b+\bar b=a\bar a$)가 정확히 27개라고 한다. 개수를 확인하자. $a\in\mathbb F_9$는 9가지이고, $b+\bar b=\mathrm{Tr}(b)$는 $\mathbb F_9\to\mathbb F_3$의 사상이므로 주어진 값 $a\bar a\in\mathbb F_3$에 대해 $b$는 $9/3=3$가지다. 따라서 $9\times3=27$. 이 27개가 군 $\mathcal U$를 이룬다.

### 3.3. 생존 시험 (72.3)

아델 위에서 $\mathcal U$의 지표는 $\psi_{\mathcal U}(n)=\psi_E\bigl(\tfrac12j_E\,\mathrm{tr}(\mathrm{st}^*\mathrm{st}\,n)\bigr)$이고, 유한체에서는 $\psi_E(x)=\zeta_3^{\mathrm{Tr}\,x}$를 쓴다. 유리 사상 $w\colon V\to V'$가 **생존한다**(survive)는 것은 이 지표가 $\mathrm{st}$ 대신 $w$로 계산해도 같다는 뜻이다(정의 72.3.1). 살아남지 못한 $w$의 항은 지표의 위상이 어긋나서 적분하면 0이 된다 (원문 문제 72.3.4: $\mathfrak f(ux)=\zeta\mathfrak f(x)$, $\zeta\ne1$이면 $\sum_x\mathfrak f(x)=0$).

#### 3.3.1. 직접 해 보기: 소멸의 유한 모델 (원문 문제 72.3.4)

유한군 $H$ 위의 함수 $\mathfrak f$가 어떤 $u$에 대해 $\mathfrak f(ux)=\zeta\mathfrak f(x)$ ($\zeta\ne1$)이면, $x\mapsto ux$가 $H$의 일대일대응이므로

$$\sum_{x}\mathfrak f(x)=\sum_x\mathfrak f(ux)=\zeta\sum_x\mathfrak f(x).$$

$(1-\zeta)\sum\mathfrak f=0$이고 $\zeta\ne1$이므로 합은 0이다. $S$-왼쪽 불변이면 $S\backslash H$ 위의 합도 마찬가지로 0. 아델 위의 판은 적분이라서 같은 논법에 측도의 스케일 인수를 추가해야 하며, 원문은 "스칼라, 적분 가능한 경우의 twisted-integral 보조정리"를 쓴다고 밝힌다.

#### 3.3.2. 원문의 유한 계산

- (원문 문제 72.3.1) 가중치 $(0,0)$일 때 유한 모델의 사상류는 81개이고, 이 중 정확히 32개가 생존한다 — $v\ne0$이고 $\bar v^tJ_{V'}v=0$인 경우. ($\mathbb F_9^2$에서 $v\ne0$인 $v$ 중 이 조건을 만족하는 것이 32개.)
- (원문 문제 72.3.2) 유니타리군 $U(V')(\mathbb F_3)$는 96개 원소이고, 첫 열이 바로 그 32개 벡터다. $(1,0)^t$의 안정자군은 위수 3이며 $V'$의 베셀 부분군 $R'$이다. $96/3=32$.
- (원문 문제 72.3.3) 가중치를 등급 $(1,-1)$로 바꾸면 문자열 사상과 일치하는 9개 부류 $\bigl(\begin{smallmatrix}1&0&0\\0&c&0\end{smallmatrix}\bigr)$ 중 $c=-1$, 즉 $\mathrm{st}$ 자신의 부류만 생존한다.

종합: 가중치 0에서는 생존자가 "$\mathrm{st}$와 일치하는 한 부류의 $U(V')(\mathbb F_3)$ 이동들"이며 $U(V')(\mathbb F_3)/R'$와 일대일(96/3 = 32). 등급 가중치에서는 $\mathrm{st}$ 부류 하나만 남는다. 증명은 이 두 선택을 번갈아 쓴다.

### 3.4. 상수항과 전달 (72.4)

**정의 72.4.1 (상수항)**. 자료 $\phi$와 사상 $w$에 대해

$$\mathrm{CT}^d_w(\phi)=\int_{\mathbb W^d_{>0}(E)\backslash\mathbb W^d_{>0}(\mathbb A_E)}\theta\bigl(\mathrm{Heis}(y)\mathrm{Heis}(w)\phi\bigr)\,dy.$$

양의 등급 성분만 평균 낸 것이다. 세타 함수는 이 상수항들의 (절대수렴하는) 합으로 전개된다: $\theta(\phi)=\sum_w\mathrm{CT}^d_w(\phi)$. 원문은 이 전개와 노름 상한을 "[GL]에서 가져온 입력"으로 사용한다.

**정의 72.4.2 (전달)**. $\mathcal W$가 $R$ 위에서 $\mathcal W(nr)=\psi_{\mathcal U}(n)\mathcal W(r)$를 만족할 때

$$\mathcal W'(h):=\int_{[R]}\mathcal W(r)\,\mathrm{CT}_{\mathrm{st}}\bigl(\omega(r,h)\phi\bigr)\,dr.$$

#### 3.4.1. 보조 결과들

- (문제 72.4.1) 대칭: 유리 원소 $\gamma\in R(F)$, $\gamma'\in U(V')(F)$에 대해 $\mathcal Q^d_{\gamma'w\gamma^{-1}}(\gamma'h,\gamma r)=\mathcal Q^d_w(h,r)$. 항들이 군에 의해 서로 옮겨진다.
- (문제 72.4.2) 시험에 실패한 부류 $w$의 궤도에 대한 기여는 0. 이산군 풀기와 3.3.1의 소멸 논법이다.
- (명제 72.4.1) $w$가 가중치 0에서 생존하면 양의 등급 열 $w_+$가 일차독립이고 $\bar w_+^tJ_{V'}w_+=\bar{\mathrm{st}}_+^tJ_{V'}\mathrm{st}_+$. 원문은 이를 [GL]에서 가져온 것으로 밝힌다.
- (문제 72.4.3) 위트 정리: 같은 에르미트 Gram 행렬을 갖는 일차독립 열의 두 행렬은 $U(V')(F)$의 한 원소로 옮겨진다. 따라서 어떤 $\gamma'\in U(V')(F)$에 대해 $\gamma'w$가 $\mathrm{st}$와 일치한다.
- (문제 72.4.4) 군이 집합에 작용하고 안정자군이 $S$일 때, $(H/S)\times\mathcal C\to$ ($\mathcal C$의 이동들의 합집합)이 전단사다. 즉 생존자는 "한 부류의 이동들"로 깔끔하게 쪼개진다.
- (명제 72.4.2, 72.4.3) 가중치 0의 일치 부류들의 상수항 합은 등급 가중치의 일치 부류들의 합과 같고, 등급 가중치에서는 오직 $\mathrm{st}$의 부류만 생존하며 이 부류는 $R(F)$에 고정된다.
- (문제 72.4.5) 모든 $h$에 대해 $\int_{[R]}\mathcal W(r)\theta(\omega(r,h)\phi)dr=\sum_{q\in U(V')(F)/R'(F)}\mathcal W'(q_{\mathrm{rep}}^{-1}h)$ (절대수렴).
- (문제 72.4.6) 이산 부분군 $\Gamma'\subseteq\Gamma$의 풀기: $\int_{\Gamma\backslash G}\sum_{q\in\Gamma/\Gamma'}\mathfrak f(q^{-1}h)z(h)\,dh=\int_{\Gamma'\backslash G}\mathfrak f(h)z(h)\,dh$.

#### 3.4.2. 정리 72.4.4

모든 가정(자동 형식 $z$가 급감소)을 만족할 때

$$\int_{[R]}\mathcal W(r)\int_{[U(V')]}\theta\bigl(\omega(r,h)\phi\bigr)z(h)\,dh\,dr=\int_{R'(F)\backslash U(V')(\mathbb A)}\mathcal W'(h)\,z(h)\,dh.$$

증명 흐름(원문 72.5.1의 요약): 0 가중치로 상수항 전개 → 위상 법칙으로 실패한 궤도 소거 → 일치 블록에서 가중치를 등급으로 바꿔 한 부류만 남김 → 이동들의 합을 $z$와 풀어서 $U(V')(F)/R'(F)$ 위의 합을 $R'(F)\backslash U(V')(\mathbb A)$ 위의 적분으로 바꿈. 이 최종 적분에서 $R'(F)$가 분모로 남는 이유는, $R'(F)$가 일치 블록의 안정자군이기 때문이다.

원문은 마지막에 중요한 점을 덧붙인다. $c_V=c_{V'}$이면 전달 $\mathcal W'$도 다시 베셀 함수가 되며 문자열 길이는 $\max(\mathrm{len}V-1,0)$이다. 하위 사슬에서는 $Y_j$의 문자열 길이가 $m-1-j$($j<m$), $Y_m$에서 $0$이므로, 리프트를 한 번 할 때마다 문자열이 하나씩 짧아져 결국 정부호 $Y_m$에 도달한다.

## 4. 직관과 비유

고리 적분 비유를 계속 쓰자. 큰 건물(공간 $V$) 안을 복도 한 바퀴(적분 $R$) 돌면서 점수를 매기는데, 대부분의 방(사상류 $w$)은 점수 표(지표)의 위상이 엇갈려 서로 상쇄되어 0점이다. 상쇄되지 않고 살아남는 방은 "규격 방($\mathrm{st}$와 일치하는 것)"의 복제본들뿐이다. 이 복제본들은 건물 관리인(군 $U(V')(F)$)이 규격 방을 옮겨 놓은 것이어서, 관리인의 이동을 한꺼번에 풀면 "규격 방 하나를 새 건물 전체에서 한 바퀴"로 단순화된다. 이것이 전달이다.

## 5. 증명 전체에서의 위치

- 시소 항등식([제71장](ch071-the-seesaw-identity.md))의 4단계 증명 중 1단계이며, 정리 72.4.4가 직접 인용된다.
- [제73장](ch073-two-lifts-at-a-time.md)은 이 전달을 한 번에 두 개씩 묶어 진행한다. 정의 72.4.1(상수항), 72.2.2(등급), 72.2.3(문자열 사상)이 거기서 쓰인다. 문자열 사상은 [제74장](ch074-lattices-cuts-and-the-ramified-forms.md)의 격자 지지 한계에서도 쓰인다.

## 6. 믿고 쓰는 것

원문 자체가 정직하게 목록을 준다. "증명 없이 가져다 쓰는 입력"은 다음과 같다.

- 와일 표현·하이젠베르크·세타 함수에 대한 고전적 사실 (Status: classical).
- 세타 함수의 상수항 전개와 노름 상한, 명제 72.4.1~72.4.3 (원문은 [GL]에서 가져온 것으로 표기).
- "in the proof"로 표시된 문장들 (연속성, 불변성, 위상 법칙, 높이 추정 등)은 이 시트에서는 증명하지 않고 Lean 증명을 참조한다.
- 위트 확장정리와 이산군의 풀기, 꼬인 적분 보조정리.

## 7. 여담

- 원문에서 이 장의 정리 72.4.4는 Lean 쪽에서 `New.Grading.integral_besselGroup_unfold`에 해당한다고 적는다.
- 유한 모델의 숫자들(81, 32, 96, 27)은 모두 서로 맞물린다. 예컨대 $96/3=32$는 군의 위수를 안정자군의 위수로 나눈 궤도 개수이고, 이는 군 작용의 기본 공식 $|G|=|\text{궤도}|\cdot|\text{안정자군}|$이다. 고교 수준 군론 정도로 확인할 수 있다.[^1]

[^1]: 원문 72.3.2에서 $U(V')(\mathbb F_3)$ 의 위수 96을 직접 확인하는 것은 이 해설에서는 하지 않았다. 원문의 값을 그대로 인용한다.
