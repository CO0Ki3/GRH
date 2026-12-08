# 제98장. 비교 연산자

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 그람 행렬식의 하한
> 이전 장: [제97장. 압축과 가짜 리프트](ch097-compressions-and-false-lifts.md) · 다음 장: [제99장. 곱이 생성한다: 봉우리, 고립, 원 평균](ch099-products-span.md)

| 원제 | The comparison operator |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T060300--the-comparison-operator__workbook.html) |
| 체감 난이도 | ★★★★★ (1~2절의 작은 계산과 4절의 부등식 보조정리는 따라갈 수 있으나, 구성 자체는 대학원 수준) |
| 증명에서의 역할 | [제97장](ch097-compressions-and-false-lifts.md)이 요구한 비교 연산자를 실제로 만들어 [제96장](ch096-the-cost-of-one-lift.md)의 비용 정리를 가능하게 한다 (정리 98.5.1) |

## 1. 개요

[제96장](ch096-the-cost-of-one-lift.md)의 비용 상한은 "비교 연산자"의 존재를 전제했다. 이 장은 그 연산자를 **구성**한다. 구성은 한 줄로 말하면 $\Upsilon_\vartheta:=\mathcal N h^2\,g_\vartheta g_\vartheta^*$이다. 여기서 $g_\vartheta$는 **붙임 사상**(gluing map)으로, 정부호 공간 $V^\circ$ 위의 형식들의 튜플을 단일 리프트 $u_{\vartheta,j}$의 목표 공간으로 보낸다.

왜 이렇게 만드는가? 핵심은 **세이소(seesaw) 논법**이다. 꼬임 $\vartheta$가 바뀌어도 $g_\vartheta^*u_{\vartheta,j}$가 "스칼라 $c'_\vartheta$를 빼면" $\vartheta$와 무관한 사상(주기, period)이 된다. 그 스칼라의 크기는 [제93장](ch093-the-exchange-identity.md)의 교환 인수를 세 번 쓴 결과인 $|c'_\vartheta|^2=C/\mathcal H_j(\vartheta)$이다. 이로부터 정의 97.3.3의 성질 (1)~(5)가 차례로 확인된다.

이 장은 대부분 이전 결과와 증명 코드(Lean)에서 읽어 온 입력으로 이루어져 있고, 직접 풀 수 있는 부분은 1절의 장난감 세이소와 2절·4절·5절의 작은 대수 보조정리들이다. 해설도 이 부분을 직접 계산하고 구성은 개요만 소개한다.

## 2. 배경 지식

### 2.1. 세이소 논법

두 개의 리프트 $u:A\to V$, $g:T\to V$이 있고 $g^*u$가 $\vartheta$와 무관하다고 하자. 이때 $\Upsilon=ng\,g^*$라 두면 $u^*\Upsilon u=n(g^*u)^*(g^*u)$이므로 $\vartheta$에 대한 의존은 오직 $g^*u$ 안의 스칼라에서만 나온다. "한 번은 $u$ 쪽에서, 한 번은 $g$ 쪽에서 본 같은 양"이 세이소(seesaw, 시소)의 이름이다.

### 2.2. 탱글된 프레임

**꽉 찬 프레임**(tight frame)은 벡터 족 $(\eta_a)$가 $\sum_a(\eta_a^*G\xi)\eta_a=h^2\xi$를 만족하는 것이다. 정규직교 기저의 일반화이며 항등 연산자를 "계수 1짜리 연산자들의 합"으로 쓰게 해 준다.

### 2.3. 앞 장들에서 가져오는 것

21장·23장(가우스 정수 위의 리프트·노름·가우스 모멘트), 37장·39장(자료와 공간), 97장(정의 97.3.1~97.3.4와 정리 97.3.1), 93장(교환 인수), 99장(주기의 단사성)이 쓰인다.

## 3. 상세

### 3.1. 꼬임이 있는 세이소 (§98.1)

**원문 문제 98.1.1 (일반 틀).** $u_\vartheta:A\to V_\vartheta$, $g_\vartheta:T\to V_\vartheta$가 있고 수 $c'_\vartheta\ne0$에 대해 $c'_\vartheta g_\vartheta^*u_\vartheta=\mathrm{per}$ ($\mathrm{per}:A\to T$는 단사이고 $\vartheta$와 무관)이면 $\Upsilon_\vartheta:=ng_\vartheta g_\vartheta^*$가

$$\langle u_\vartheta y',\Upsilon_\vartheta u_\vartheta y\rangle=\rho_\vartheta\langle y',\Upsilon^\circ y\rangle,\quad\rho_\vartheta=\frac{|c'_1|^2}{|c'_\vartheta|^2},\ \Upsilon^\circ=\frac{n}{|c'_1|^2}\mathrm{per}^*\mathrm{per}$$

를 만족한다. 증명은 $u_\vartheta^*\Upsilon_\vartheta u_\vartheta=n(g_\vartheta^*u_\vartheta)^*(g_\vartheta^*u_\vartheta)=n\,|c'_\vartheta|^{-2}\mathrm{per}^*\mathrm{per}$ 한 줄이다. $\rho_\vartheta$와 $\Upsilon^\circ$를 이렇게 읽으면 된다. 또한 $\mathrm{per}$가 단사이므로 $u_\vartheta$도 단사이고 $\Upsilon^\circ$는 양의 정부호이다. 이것이 [제97장](ch097-compressions-and-false-lifts.md)의 문제 97.1.2의 가정이다.

**장난감 세이소.** 원문은 $\mathcal O=\mathbb Z[\mathrm i]$, $\mathfrak q=(3+2\mathrm i)$ ($\mathcal O/\mathfrak q\cong\mathbb F_{13}$, $\mathrm i\mapsto5$)에서 꼬임 $\psi$를 자명 지표 또는 13을 법으로 하는 세제곱 지표로 삼는다. 모멘트 $c_a(\psi):=\sum_{\alpha\in\mathcal O}\psi(\alpha)\alpha^ae^{-\pi|\alpha|^2}$를 쓰고 $A=\mathbb C$에서 8차 대칭 텐서 공간 $\mathrm{Sym}^8(\mathbb C^2)$으로 가는 사상

$$u_\psi(\varphi)=\frac\varphi4\sum_{x\in\mathcal O^2}\psi(x_2)(x_1e_1+x_2e_2)^8e^{-\pi|x|^2},\qquad g(\zeta)=8\zeta\,e_1^4e_2^4$$

를 정의한다. 문제 98.1.2는 이항정리를 전개하면 $e_1^4e_2^4$의 계수가 $\binom84=70$으로 나와

$$u_\psi(\varphi)=\tfrac\varphi4\bigl(c_8c_0(\psi)e_1^8+70\,c_4c_4(\psi)e_1^4e_2^4+c_0c_8(\psi)e_2^8\bigr)$$

가 된다는 것이다(홀수 차 모멘트는 $\alpha\mapsto\mathrm i\alpha$ 회전 대칭으로 사라진다는 힌트가 있다). 문제 98.1.3은 $g^*u_\psi(\varphi)=c_4c_4(\psi)\varphi/4$이고 $c_\psi':=c_4/c_4(\psi)$라 두면 $c'_\psi g^*u_\psi$가 $\psi$와 무관한 곱셈 $c_4^2/4$가 된다. 문제 98.1.4는 기계 계산으로 $c_4(\psi)\approx0.187713+0.026069\mathrm i$ ($\psi\ne1$), $c_4\approx0.143191$이고 $\rho_\psi=|c_4(\psi)|^2/c_4^2\approx1.75167$이라 한다. 이 예의 의도는 "꼬임을 바꾸면 주기는 같고 스칼라만 바뀐다"는 구조를 숫자로 보이는 것이다. 이 수치(기계 계산)는 해설자가 따로 재계산하지 않았다.

문제 98.1.5는 이 모형에 대해 $Z(\psi)D_\psi=\Upsilon^\circ\rho_\psi$이고 $Z(1)/Z(\psi)=(D_\psi/D_1)\rho_\psi^{-1}$이 성립하며 자명한 꼬임에서 $D_1=1/81$임을 밝힌다(기계 확인 포함). 문제 98.1.6은 가짜 리프트 $\phi_{\mathrm f}=e_1^8-34e_1^4e_2^4+e_2^8$이 $u_1(\mathbb C)$와 직교하지만 $g^*\phi_{\mathrm f}=-17/35\ne0$이므로 $\langle\phi_{\mathrm f},\Upsilon_1u_1(\varphi)\rangle\ne0$임을 보여, 장난감에서는 성질 (3)이 일부러 깨지는 예를 준다. 이는 실제 구성에서 (3)이 따로 증명되어야 하는 이유를 보여 준다.

### 3.2. 합동으로 붙이기 (§98.2)

붙임 사상의 주기에서는 합동군 위의 합이 행렬 합동을 강제한다.

**원문 문제 98.2.1.** 9를 법으로 $\Gamma=\{Y\equiv1\ (\mathrm{mod}\ 3)\}=\{1,4,7\}$이다. $vY\equiv1\ (\mathrm{mod}\ 9)$가 $\Gamma$에서 해를 가질 조건은 $v\equiv1\ (\mathrm{mod}\ 3)$이고 그때 해는 정확히 하나이다. 직접 확인해 보자.

- $v=1$이면 $Y=1$, $v=4$이면 $4\cdot7=28\equiv1$이므로 $Y=7$, $v=7$이면 $7\cdot4=28\equiv1$이므로 $Y=4$이다. 각각 유일하다.
- $v\equiv2\ (\mathrm{mod}\ 3)$ ($v=2,5,8$)이면 $v^{-1}\equiv2\ (\mathrm{mod}\ 3)$이라 $\Gamma$에 속하지 않는다. $v\equiv0\ (\mathrm{mod}\ 3)$ ($v=0,3,6$)이면 가역이 아니므로 해가 없다.

따라서 $\mathbf 1_{v\equiv1\,(3)}=\sum_{Y\in\Gamma}\mathbf 1_{vY=1}$이다. **원문 문제 98.2.2**는 이를 일반 군 작용으로 옮긴다: $\Gamma$가 유한 집합 $X$에 작용하고 $S,N$이 조건을 만족하면 $\mathbf 1_S(x)=\sum_Y\mathbf 1_N(xY)$이고 $\Gamma$-불변 $f$에서 $\sum_x\mathbf 1_S(x)f(x)=|\Gamma|\sum_x\mathbf 1_N(x)f(x)$이다. 마지막 식의 $|\Gamma|$가 정의 98.3.1의 주기 상수 $c^\circ_i$ 안에 들어가는 합동군의 위수이다.

### 3.3. 일반적인 서술 (§98.3)

공간 $V_j=V''\oplus V^\circ$로 쪼개자. 정부호인 $V''$의 계수는 $r+9m+1$, $V^\circ$의 계수는 $t-9m-1$이다. 붙임 사상(정의 98.3.1)은 형식 튜플 $\zeta=(\zeta_{i,c})$를 $u_{\vartheta,j}$의 목표 공간으로 보내는 $g_\vartheta\zeta=M^{l_1}\sum_{i,c,d''}\delta_{\ldots}(\phi''_{\vartheta,i}(d'')\odot\zeta_{i,c})$이며, 꼬임은 $V''$ 쪽의 세타 급수 $\phi''_{\vartheta,i}$ 안에 있고 $V^\circ$ 쪽은 꼬임 없는 세타 핵과 짝지어진다.

핵심 세 단계는 다음과 같다(원문의 설명).

1. **교환을 세 번 적용.** [제93장](ch093-the-exchange-identity.md)의 정리 93.5.1을 세 번 적용해서(첫 두 번은 부호 $(2m,m)$인 운반 형식을 만들고 마지막에 목표 형식), 꼬임 $\vartheta$마다 스칼라 $c'_\vartheta$가 있어 $c'_\vartheta\mathsf S_{\vartheta,i}(g)=c''F_i(g)$이고 $F_i$는 꼬임에 무관하다. 크기는 $|c'_\vartheta|^2=C/\mathcal H_j(\vartheta)$이다. 세 교환 인수의 곱이 $\mathcal H_j$(정의 97.3.1)이기 때문이다. 이는 원문이 증명 코드에서 읽어 온 결과이다("Status: read from the code").
2. **주기 항등식(98.3.1)과 (98.3.2).** 좋은 형식 $y$에 대해 $c'_\vartheta\langle\zeta,g_\vartheta^*u_{\vartheta,j}y\rangle=\sum_ic^\circ_i\int yF_i\Theta^\circ(\zeta_i)$이고 우변이 $\vartheta$와 무관하므로 $c'_\vartheta g_\vartheta^*u_{\vartheta,j}=\mathrm{per}_j:=c'_1g_1^*u_{1,j}$.
3. **$\mathrm{per}_j$는 $H_g(W_j)$에서 단사.** 원문은 이를 입력으로 가져온다(증명은 [제99장](ch099-products-span.md), 안정 범위 비소거는 [Li92]).

이로부터 두 소정리가 나온다.

**원문 문제 98.3.1.** (98.3.2)가 모든 꼬임에서 성립하고 $\mathrm{per}_j$가 단사이며 $\dim H_g(W_j)>0$이면 $c'_\vartheta\ne0$이다. $c'_\vartheta=0$이라면 (98.3.2)에서 $\mathrm{per}_j=0$이 되어 단사성에 모순이기 때문이다. ($\dim H_g(W_j)=d_T>0$은 92장과 정리 43.4.2에서 온다.)

**원문 문제 98.3.2.** $|c'_\vartheta|^2=C/\mathcal H_j(\vartheta)$ (단 $1/0:=0$)이고 모든 $c'_\vartheta\ne0$이면 $C\ne0$, 모든 $\mathcal H_j(\vartheta)\ne0$이고 $\mathcal H_j(\vartheta)/\mathcal H_j(1)=|c'_1|^2/|c'_\vartheta|^2\ne0$이다. 이것이 성질 (1)이다.

**원문 문제 98.3.3.** 이 위에서 $\Upsilon_\vartheta:=\mathcal Nh^2g_\vartheta g_\vartheta^*$가 성질 (2)를 만족하고 ($\Upsilon^\circ=\mathcal Nh^2|c'_1|^{-2}\mathrm{per}_j^*\mathrm{per}_j$), 또한 $\Upsilon_\vartheta u_{\vartheta,j}y=\mathcal Nh^2c'^{-1}_\vartheta g_\vartheta\mathrm{per}_jy$이다. 3.1절의 일반 틀 98.1.1에 $n=\mathcal Nh^2$를 넣은 것이다.

### 3.4. 가짜 리프트의 주기 (§98.4)

성질 (3)을 위해 $g_\vartheta\mathrm{per}_jy$가 가짜 리프트에 직교함을 보여야 한다. 이는 쌍곡평면 탑(theta tower)을 올라가면서 가짜 리프트의 하강이 사라진다는 **명제 98.4.1**에서 나온다. 한 단계의 논법은 유한체 위의 부분공간 합에 관한 부등식이다.

**원문 문제 98.4.1.** $\mathbb F_q^n$의 부분공간 $U$에 대해 $\sum_Uq^{\binom{\dim U}2}x^{\dim U}=\prod_{k=0}^{n-1}(1+q^kx)$ (가우스 이항정리 꼴). $q=2$, $n=2$이면 부분공간은 $\{0\}$(1개), 직선(3개), 전체(1개)이고 $\prod_{k=0}^{1}(1+2^kx)=(1+x)(1+2x)=1+3x+2x^2$이다. 합의 각 항을 보면 $\dim U=1$일 때 $q^0=1$이 3개, $\dim U=2$일 때 $q^1=2$가 1개이므로 일치한다.

**원문 문제 98.4.2.** 유계 함수 $F$가 모든 $g$에서 $\sum_Ua_UF(gg_U)=0$, $a_{\{0\}}=1$, $|a_U|=q^{\binom{\dim U}2}|X|^{\dim U}$를 만족하고 $q^{n+1}|X|\le1$이면 $F=0$이다. 아이디어는 $\{0\}$ 항이 $F(g)$ 자신이고 나머지 항의 계수 합이 1보다 작으므로 $\sup$ 노름으로 $\sup|F|\le(\text{1 미만})\cdot\sup|F|$ 이 되어 $F=0$이라는 것이다(노이만 급수와 같은 논법이며 [제91장](ch091-the-norm-of-one-lift.md)의 문제 91.4.1과 같은 뿌리).

**원문 문제 98.4.3.** $q=2$, $n=2$, $|X|=1/8$ (조건 $q^{n+1}|X|=8\cdot\frac18=1\le1$)이면 계수의 절댓값 합은

$$\sum_U|a_U|=1+3\cdot\tfrac18+1\cdot2\cdot\tfrac1{64}=1+\tfrac38+\tfrac1{32}=\tfrac{32+12+1}{32}=\tfrac{45}{32},$$

이고 $\{0\}$을 뺀 합은 $13/32<1$이다. $F(g)=-\sum_{U\ne0}a_UF(gg_U)$이므로 $\sup|F|\le\frac{13}{32}\sup|F|$, 곧 $\sup|F|=0$이다.

이 논법을 $a=1,\dots,n_{\mathbb H}$번 쌍곡평면을 더해 가며 반복한다. 반복 조건은 $2\,\mathrm{rk}W_j+2n_{\mathbb H}+3<\mathrm{rk}V_j$이고 $n_{\mathbb H}=r+9m+1$일 때 $18m+5<2r$로 바뀌는데(**원문 문제 98.4.4**), 데이터에서 $m\asymp\sqrt x$이고 $r\asymp x^5$이므로 성립한다. 한 단계의 변환 입력(헤케 이동의 스칼라 인자)은 증명에서 읽어 온 것이라고 원문이 밝힌다. 이 단계는 대학원 수준이라 아이디어만 소개한다.

**원문 문제 98.4.5.** $\langle\phi_{\mathrm f},g_\vartheta\mathrm{per}_jy\rangle=\langle g_\vartheta^*\phi_{\mathrm f},\mathrm{per}_jy\rangle$이고 명제 98.4.1이 $\Theta^\circ((g_\vartheta^*\phi_{\mathrm f})_i)=0$을 주므로 주기 항등식에서 0이다. 문제 98.3.3의 $\Upsilon_\vartheta u_{\vartheta,j}y\propto g_\vartheta\mathrm{per}_jy$와 합쳐서 성질 (3)이 나온다.

### 3.5. 꽉 찬 프레임, 정수성, 크기 (§98.5)

성질 (4)(정수성 보존)와 (5)(크기 상한)을 위해 $g_\vartheta g_\vartheta^*$를 **계수 1짜리 연산자들의 합**으로 쓰는 프레임이 필요하다.

**정의 98.5.1(꽉 찬 프레임).** $G$가 양의 정부호 $d\times d$ 에르미트 행렬이고 $h>0$일 때 $(\eta_a)$가 $(G,h)$의 꽉 찬 프레임이라는 것은 $\sum_a(\eta_a^*G\xi)\eta_a=h^2\xi$ (모든 $\xi$).

**원문 문제 98.5.1.** 정수 행렬 $F$(독립인 열 $d$개)와 $G:=F^tF$, 정수 행렬 $H$가 $GH=hI$를 만족하면 $\eta_T:=HF^te_T$는 꽉 찬 프레임이고 $\eta_T^*G\eta_T\le h^2$이다. 이유: $G\eta_T=GHF^te_T=hF^te_T$.

**원문 문제 98.5.2 (직접 계산).** $\mathrm{Sym}^2(\mathbb C^2)$를 보자. 기저 $11,12,22$이고 단항식은 직교하며 제곱 노름이 $\alpha!$이다. 이때 $G=\mathrm{diag}(a!/\alpha!)=\mathrm{diag}(1,2,1)$, $H=\mathrm{diag}(\alpha!)=\mathrm{diag}(2,1,2)$, $h=a!=2$이고 $GH=\mathrm{diag}(2,2,2)=2I=hI$이다. 프레임은 $\eta_T=HF^te_T$로 $2e_{11},\,e_{12},\,e_{12},\,2e_{22}$이고 $G$-노름 제곱은 각각 $4\cdot1=4,\ 1\cdot2=2,\ 2,\ 4$이다. 그리고 $\sum_T\eta_T\eta_T^tG$를 성분별로 계산하면 $2e_{11}$은 $\mathrm{diag}(4,0,0)$, 두 개의 $e_{12}$는 $\mathrm{diag}(0,2,0)$씩 합쳐 $\mathrm{diag}(0,4,0)$, $2e_{22}$는 $\mathrm{diag}(0,0,4)$를 준다. 합은 $4I=h^2I$로 프레임 조건이 확인된다.

프레임에서 **문제 98.5.3** $\Upsilon_\vartheta\phi=\sum_a\mathcal N\langle g_\vartheta f_a,\phi\rangle g_\vartheta f_a$를 얻고 이 계수가 모두 정수적이면 **문제 98.5.4**로 $\ell\nmid\mathrm{Nm}\,Q_\vartheta$에서 $\Upsilon_\vartheta$가 정수적 형식을 보존한다(성질 (4)). 이를 위해서는 프레임 벡터가 켤레 사상 $\eta\circ\mathrm{conj}$와 $\eta$에서 모두 정수적이어야 한다. 이는 원문 문제 98.6.2가 묻는 내용이다. 예컨대 $|\eta(2+\mathrm i)|_5=1/5$라 하자. $(2+\mathrm i)(2-\mathrm i)=5$이고 $|5|_5=1/5$이므로 $|\eta(2-\mathrm i)|_5=1$이다. 그래서 $\phi'=(2-\mathrm i)^{-1}\phi_0$는 $\eta$에서 정수적이다. 그런데 내적이 첫 인수에서 켤레선형이라 $\langle\phi',\phi\rangle=(2+\mathrm i)^{-1}\langle\phi_0,\phi\rangle$이고 $|\eta((2+\mathrm i)^{-1})|_5=5>1$이므로 내적은 정수적이지 않을 수 있다. 그래서 프레임 벡터가 $\eta$와 $\eta\circ\mathrm{conj}$ 두 사상에서 모두 정수적이어야 한다.

**크기(성질 (5)).** 원문은 [Liu]의 클래스 좌표 수반으로 $C_S^{-1}\overline{g_1}^tC_T$가 $g_1^*$를 준다고 하고(문제 98.5.5), 붙임 추정 $N_\sigma(g_1\zeta)\le\exp(O(fmbL^2))N_\sigma(\zeta)$와 $\log(\mathcal Nh^2)=x^{O(1)}=o(b)$를 합쳐 $N_\sigma(\Upsilon_1\phi)\le\exp(O(fmbL^2))N_\sigma(\phi)$를 얻는다.

종합한 **정리 98.5.1.** 모든 $1\le j\le m$에 대해 $\Upsilon_\vartheta:=\mathcal Nh^2g_\vartheta g_\vartheta^*$ (꼬임마다 하나)은 정의 97.3.3의 의미에서 비교 연산자이다. 여기서 $h$는 형식 무게 $\mu^-$의 훅 수(hook number)이다.

## 4. 직관과 비유

두 사람이 같은 산을 서로 다른 길(꼬임)로 오른다. 산 정상에서 본 풍경(주기 $\mathrm{per}_j$)은 길과 상관없이 같지만 올라갈 때 입는 옷의 두께(스칼라 $c'_\vartheta$)가 길마다 다르다. 옷의 두께만 알면 길을 바꿔도 풍경을 환산할 수 있다. 그 두께의 제곱의 역수가 바로 교환 인수 세 개의 곱 $\mathcal H_j$이다. 비교 연산자는 이 환산 공식을 하나의 연산자 $g_\vartheta g_\vartheta^*$로 포장한 것이다.

## 5. 증명 전체에서의 위치

- 정리 98.5.1은 [제96장](ch096-the-cost-of-one-lift.md)(정리 96.2.1)에서 쓰이는 연산자의 존재를 보장한다(원문 "Used in: Chapter 96").
- 정의 98.3.1은 정리 98.5.1과 96장에서 쓰인다.
- 입력으로 정의 97.3.1~97.3.3([제97장](ch097-compressions-and-false-lifts.md)), 정리 93.5.1([제93장](ch093-the-exchange-identity.md)), 99장의 주기 단사성, 정리 70.2.2 등이 들어간다. 헤케 값의 곱 $\mathcal H_j$의 인수들의 크기는 100장에서 다룬다(원문: "Chapter 100 treats the factors of the inverse ratio").
- 큰 그림에서는 사슬 행렬식이 "단일 리프트들의 곱 × 교환 인수"로 분해된 뒤, 각 단일 리프트의 크기와 정수성을 통제하는 도구가 이 장의 연산자이다.

## 6. 믿고 쓰는 것

- 세 교환 적용과 주기 항등식(98.3.1)의 상수 $c^\circ_i$ ("Status: read from the code").
- $\mathrm{per}_j$가 $H_g(W_j)$에서 단사라는 사실(원문: "we use as an input"; 증명은 [제99장](ch099-products-span.md), 비소거 정리 [Li92]).
- 쌍곡평면 탑의 한 단계에서의 헤케 이동 스칼라 인자 (증명 [GL]에서 읽음, 비교: [Ra84]).
- 정수 프레임의 존재와 항등식 $GH=hI$ ("read from the code").
- 붙임 추정과 훅 수의 크기 상한.
- Lean 형식화 [GL]에서 정리 98.5.1은 `New.Data.isComparisonOperator_comparisonOp`에 대응한다고 원문이 적었다.
- 1절의 수치(예: $c_4(\psi)\approx0.1877+0.0261\mathrm i$, $\rho_\psi\approx1.75167$, $D_1=1/81$)는 원문이 기계 계산으로 제시한 것이며 이 해설에서 재현하지 않았다.

## 7. 여담

- 정리 98.5.1의 구성 $\mathcal Nh^2g_\vartheta g_\vartheta^*$에서 $\mathcal N=\prod_{w\in\mathcal M}|\mathrm{GL}_{rt}(k_w)|$는 유한군의 위수이고 $h$는 "훅 길이 공식"에서 이름을 딴 훅 수이다. 파이 연산자(Young 도형)를 쓰는 표현론의 $\dim=\frac{n!}{\prod\text{hook}}$ 공식과 같은 계열의 양이다.
- 꽉 찬 프레임은 신호처리에서 "프레임 이론"으로 쓰이는 개념이다. 정규직교 기저보다 약한 조건이지만 재구성 공식이 똑같이 성립한다.
