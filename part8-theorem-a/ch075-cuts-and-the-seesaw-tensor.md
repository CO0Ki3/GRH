# 제75장. 컷과 시소 텐서

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제74장. 단계 격자와 분기 형식](ch074-lattices-cuts-and-the-ramified-forms.md) · 다음 장: [제76장. 시소 텐서: 이동된 진공, 붙이기, 단위](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md)

| 원제 | Cuts and the seesaw tensor |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051450--cuts-and-the-seesaw-tensor__workbook.html) |
| 체감 난이도 | ★★★★☆ (군 작용과 중복도의 유한 모델은 따라갈 수 있다. 본문 적분은 대학원 수준) |
| 증명에서의 역할 | 시소 증명의 3단계: 외부 적분을 컷 위의 유한 합으로 바꾸고, 시소 텐서 $\mathrm{ss}_\xi$를 정의해 정리 75.2.2(스칼라 $c'$ 배 비례)를 얻는다 |

## 1. 개요

[제74장](ch074-lattices-cuts-and-the-ramified-forms.md)은 단계 함수가 0이 아닌 유한 점이 격자 경계 안에 있음을 보였다. 이 장은 그 결과로 외부 적분을 **컷**(cut)이라 불리는 유한 집합 위의 합으로 바꾼다. 각 점은 "그 점이 몇 번 덮이는가"(중복도 mult)의 역수로 가중된다. 이렇게 만든 합이 **시소 텐서**(seesaw tensor) $\mathrm{ss}_\xi$이다.

결과(정리 75.2.2)는 다음과 같다. 선형형식 $\lambda$와 점 $g$를 고정하면, 꼬임 지표 $\xi$에 무관한 $c'\in\mathbb C$(0일 수 있음)가 있어, 모든 $\varphi\in S_{\mathrm{ram}}$에 대해

$$\Theta_{\xi,m}\cdots\Theta_{\xi,1}\mathcal P_{g,\lambda}\varphi=c'\,\mathrm{res}\,\Theta^X_\xi(\mathrm{ss}_\xi)\varphi.$$

"$c'$이 0일 수 있다"는 점은 [제71장](ch071-the-seesaw-identity.md)의 "정리는 $c\ne0$만 주장하고 양변이 0이 아니라고는 주장하지 않는다"와 이어진다.

## 2. 배경 지식

- 유한 군 작용의 "대표원을 중복도로 나눠 합하기"는 [제71장](ch071-the-seesaw-identity.md) 문제 71.3.2에서 $\mathbb Z/5$ 예제로 이미 다루었다. 이 장의 아델 판은 그 일반화다.
- 군 $G_0$가 집합에 작용하고 부분군 $G_1\subseteq G_0$가 있을 때, 컷 $\mathrm{Cut}$은 $G_1$-안정 유한 부분집합이고 $\mathrm{mult}(t):=|\{rG_1\in G_0/G_1:\ r^{-1}t\in\mathrm{Cut}\}|$로 정의한다 (무한이면 0).
- 이 장의 핵심 통찰: **적분을 유한 합으로 바꿀 때 한 점이 여러 번 세어진 횟수만큼 나눠 준다**. 연주회 입장객 수를 입구 통과 기록으로 셀 때, 입구를 여러 번 드나든 사람은 통과 횟수로 나눠 한 명으로 세는 것과 같다.

## 3. 상세

### 3.1. 컷과 중복도 (75.1)

**정의 75.1.2**. $\mathrm{Cut}_0(\xi)$는 $K_M$의 원소들의 $K^Y_0(\xi)$ 법 부류이고 $\mathrm{mult}_0=1$. $1\le j\le m-1$에서는 $G_0=R_j(\mathbb A_f)$, $G_1=R_j(\mathbb A_f)\cap K^{Y\circ}_j$가 $U(Y_j)(\mathbb A_f)/K^Y_j(\xi)$에 작용한다. 단계 $j$의 컷은 유한 집합으로서 (a) $G_1$-안정, (b) $\mathrm{Nm}\,Q_\xi$의 소인수 위가 아닌 모든 자리에서 정수적, (c) $\mathrm{mult}_j$가 $\mathrm{Nm}\,Q_\xi$의 거듭제곱의 약수, (d) 격자 경계를 만족하는 등급 점을 포함하는 모든 궤도에서 $\mathrm{mult}_j\ne0$이어야 한다. (d)가 제74장의 격자 경계(명제 74.2.1)를 쓰는 지점이다.

#### 3.1.1. 직접 해 보기: $S_3$ 예제 (원문 문제 75.1.1)

$G_0=H=S_3$이 $H/H_0$에 작용한다 ($H_0=\langle(1\,2)\rangle$). 잉여류 $hH_0$를 $h(3)\in\{1,2,3\}$ 로 식별한다 ($H_0$가 3을 고정하므로 잘 정의된다). $x=(1\,2\,3)$이면 $x(3)=1$이고, 컷은 $\{hxH_0:h\in H_0\}$이다. $h=1$이면 점 1, $h=(1\,2)$이면 $(1\,2)x(3)=(1\,2)(1)=2$. 즉 $\mathrm{Cut}\leftrightarrow\{1,2\}$이고 $|\mathrm{Cut}|=2$.

중복도: 점 $p$에서 $\mathrm{mult}(p)$는 $r^{-1}p\in\{1,2\}$인 $r H_0$의 개수다. $r^{-1}p\in\{1,2\}$는 $p\in\{r(1),r(2)\}$, 즉 $p\ne r(3)$과 같다. $r(3)$이 가능한 값은 3개이므로 $p\ne r(3)$인 것은 정확히 2개: 모든 $p$에서 $\mathrm{mult}=2$. 원문의 "$2,2,2$"와 일치한다.

합 확인: $f_1(hH_0)=h(3)$이면 $\sum_tf_1(t)=1+2+3=6$. 오른쪽은 $r(3)=q$인 잉여류마다 $r(1),r(2)$가 $\{1,2,3\}\setminus\{q\}$이므로 $\sum_{c}f_1(rc)=6-q$, 중복도 2로 나누어 $(6-q)/2$. $q=1,2,3$에 대해 합하면 $(5+4+3)/2=6$. 양변이 같다. 컷 위의 중복도 가중합이 전체 합을 정확히 되살린다.

#### 3.1.2. 중복도 공식과 분모 (원문 문제 75.1.3~75.1.4)

- (75.1.3) 컷이 $G_1\cdot C$이고 $C$가 궤도마다 최대 한 점이면 $\mathrm{mult}(c)=[\mathrm{Stab}_c:\mathrm{Stab}_c\cap G_1]$.
- (75.1.4) (a) 위수가 $q^n$의 약수인 원소만 있는 유한군의 위수는 $q$의 거듭제곱의 약수 (코시의 정리). (b) $p=3$, $u=\bigl(\begin{smallmatrix}4&3\\3&1\end{smallmatrix}\bigr)\equiv1\pmod3$, $x=\mathrm{diag}(3^{-2},1)$이면 $xux^{-1}$의 (1,2)성분이 $3^{-2}\cdot3=1/3$으로 정수가 아니다. 반면 일반적으로 $u\equiv1\pmod p$이면 $u^p\equiv1\pmod{p^2}$이어서 $xu^px^{-1}$는 정수적이다. (c) 따라서 모든 중복도는 $(\mathrm{Nm}\,Q_\xi)^n$의 약수. 이것이 [제71장](ch071-the-seesaw-identity.md) 3.4에서 "각 중복도는 $\mathrm{Nm}\,Q_\xi$의 거듭제곱의 약수"라고 한 근거다.

(문제 75.1.5) $Q_\xi=\varnothing$이면 컷은 $K^{Y\circ}_j/K^Y_j(\xi)$ 안에 있고 중복도는 모두 1이다. $\pi_M$ 법 환원으로 $|\mathrm{Cut}_j(\xi)|\le|\mathrm{GL}_{r+jt}(\mathcal O_E/(\pi_M))|$이고, $|\mathcal O_E/(\pi_M)|=M^f$이므로

$$\log\max\{1,|\mathrm{Cut}_j(\xi)|\}\ll f(r+jt)^2\log M.$$

즉 컷의 크기는 $\log$ 척도로 $f(r+jt)^2\log M$ 정도다 ($\mathrm{GL}_n$의 원소 수가 대략 (체의 크기)$^{n^2}$이기 때문). 이는 [제76장](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md)에서 계수의 로그 크기 한계에 쓰인다.

### 3.2. 컷 위의 합 (75.2)

**문제 75.2.1**. 컷이 모든 궤도를 덮고 $f_1$의 적분이 $[K^{Y\circ}_j:K']F_\infty(x_\infty)h_1(x_fK')$ 형태이면

$$\int_{R_j(F)\backslash U(Y_j)(\mathbb A)}f_1=k(F_\infty)\sum_{c\in\mathrm{Cut}}\frac{h_1(c)}{\mathrm{mult}(c)}.$$

레벨 지수와 부피가 약분됨($[K^{Y\circ}_j:K']\mathrm{vol}(K')=\mathrm{vol}(K^{Y\circ}_j)$)을 쓴다. 이것이 71.3.2의 유한 모델의 아델 판이다.

**명제 75.2.1 (단계 컷 위의 합)**. 각 단계에서 외부 적분이 $F_\infty\cdot S_1$ 꼴이면, $z\cdot\Theta_{\xi,j+1}\cdots\Theta_{\xi,1}\mathcal P_{g,\lambda}\varphi$의 적분은

$$c_j(F_\infty)\sum_{c_0\in\mathrm{Cut}_0(\xi),\dots,c_j\in\mathrm{Cut}_j(\xi)}\frac{S_1(c_0,\dots,c_j,1,\dots)}{\prod_{k=0}^j\mathrm{mult}_k(c_k)}.$$

증명 개요: 문제 74.1.1의 초기 평균, 각 단계에서 명제 74.2.1로 레벨 부류를 컷으로 제한, 전치와 문제 75.2.1로 적분을 합으로 바꾸고 $1/\mathrm{mult}_k(c_k)$ 가중치를 붙이는 것을 반복한다.

### 3.3. 맨 위: 분기 사상과 한 번 곱하기 (75.2)

맨 위 $Y_m$에서 $X_m$의 바일(Weyl) 가군을 $U(Y_m)_\infty$에 제한할 때 최고 가중치가 교차하여(interlace) $Y_m$의 바일 가군이 **중복도 1**로 나타난다 ([GW, Thm 8.1.1]). 이 사실로 (문제 75.2.2) 정부호 사슬의 계수와 $\mathrm{res}\,\psi$의 쌍 사이에 $\xi,\varphi,h'$에 무관한 스칼라 $c(l)$이 생긴다.

#### 3.3.1. 직접 해 보기: 평균으로 한 가중치 뽑기 (원문 문제 75.2.2의 힌트)

원문 힌트의 모델: $\mu_4=\{1,\mathrm i,-1,-\mathrm i\}$에 대해

$$\frac14\sum_{u\in\mu_4}u^{-1}(2+3u)=\frac14\sum_{u\in\mu_4}(2u^{-1}+3)=\frac14\bigl(2\cdot0+12\bigr)=3.$$

$\sum_{u\in\mu_4}u^{-1}=1+(-\mathrm i)+(-1)+\mathrm i=0$이기 때문이다. 즉 군 위에서 평균을 내면 $u$의 비자명 거듭제곱 항($2u^{-1}$)은 사라지고 "불변 성분"($3$)만 남는다. 정리의 증명에서도 $U(Y_m)_\infty$ 위의 평균과 슈어 직교성이 같은 역할을 한다.

**정의 75.2.3 (시소 텐서)**.

$$\mathrm{ss}_\xi:=\sum_{c_0\in\mathrm{Cut}_0(\xi),\dots,c_{m-1}\in\mathrm{Cut}_{m-1}(\xi)}\Bigl(\prod_{j=0}^{m-1}\frac1{\mathrm{mult}_j(c_j)}\Bigr)\bigl(\phi^{\mathrm{ev}}_\varrho(\xi,c)\otimes\cdots\otimes\phi^{\mathrm{ev}}_0(\xi,c)\bigr),\quad c_m:=1.$$

평가된 쌍 데이터([제73장](ch073-two-lifts-at-a-time.md) 정의 73.4.2)를 컷 위에서 중복도 가중으로 합한 텐서다. 대표원의 선택에 무관하다.

**정리 75.2.2**. 위의 대로 $\Theta_{\xi,m}\cdots\Theta_{\xi,1}\mathcal P_{g,\lambda}\varphi=c'\,\mathrm{res}\,\Theta^X_\xi(\mathrm{ss}_\xi)\varphi$ ($\varphi\in S_{\mathrm{ram}}$), $c'$은 $\xi$와 무관. 증명은 정리 73.4.1, 명제 75.2.1, 문제 75.2.2를 합치되, 맨 위 쌍의 짝짓기가 $Y_m$ 위 자동 형식을 검출한다는 사실(원문은 [GL] 인용)로 마무리한다.

## 4. 직관과 비유

설문 조사를 생각하자. 한 사람이 여러 개의 서로 다른 입구로 들어올 수 있다면, 입구별 집계의 총합은 그 사람을 중복 계산한다. 올바른 인원수를 얻으려면 각 사람을 "들어온 입구 수"로 나누어 더해야 한다. 컷은 "대표 입구들"이고 중복도는 "그 사람이 몇 개의 입구로 들어오는가"이다. 모든 입구 방문 기록이 격자 경계 안에 있으므로(제74장) 대표 입구의 수도 유한하다.

## 5. 증명 전체에서의 위치

- 시소 항등식([제71장](ch071-the-seesaw-identity.md))의 3단계. 정의 75.1.2, 75.2.3, 명제 75.2.1, 정리 75.2.2가 71.4의 정리 증명에서 인용되고, 비율 $c'$이 정리의 상수 $c$의 한 인수가 된다.
- 다음 [제76장](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md)은 $\mathrm{ss}_\xi$가 이동된 진공의 붙임 텐서들의 합 $c_{\mathrm{gl}}\sum_{\mathfrak t}r_\xi(\mathfrak t)\mathrm{gl}(\mathfrak t)$임을 보여 정리를 완성한다.
- 컷 크기 $\ll f(r+jt)^2\log M$은 정리 A의 크기 추정(제88장)에 간접적으로 이어진다.

## 6. 믿고 쓰는 것

- 사실 (ii)(유한 집합 $\mathcal Z_j$의 존재, [제74장](ch074-lattices-cuts-and-the-ramified-forms.md))은 컷의 존재 증명에 쓰인다.
- 한 번의 전치가 켤레형을 보존하고 쌍이 $Y_m$ 위의 자동 형식을 검출한다는 사실 ([GL]).
- 바일 가군의 제한에서 중복도 1 ([GW]), 정수 분기 행렬 (제71장 정의 71.4.3).
- 몫 적분의 단계 적분 (Bourbaki).

## 7. 여담

- 원문의 Lean 형식화에서 컷, 중복도, 텐서는 `cutPoints`, `cutMultiplicity`, `seesawDatum`이고, 정리 75.2.2는 `exists_lowerChainUpTo_poincareAt_eq`이다.
- 문제 75.1.4(b)의 숫자 $u=\bigl(\begin{smallmatrix}4&3\\3&1\end{smallmatrix}\bigr)$는 행렬식이 $4-9=-5$로 3과 서로소이므로 $\mathrm{GL}_2(\mathbb Z_3)$에 들어간다. 작은 반례가 깔끔히 정수성을 깨 보여 준다.
