# 제95장. 회전과 보조 형식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 그람 행렬식의 하한
> 이전 장: [제94장. 제곱과 삼각형](ch094-squares-and-the-triangle.md) · 다음 장: [제96장. 리프트 하나의 비용](ch096-the-cost-of-one-lift.md)

| 원제 | Turns and the auxiliary forms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T060200--turns-and-the-auxiliary-forms__workbook.html) |
| 체감 난이도 | ★★★★★ (격자 위의 경로 세기와 유한체 푸리에 계산은 따라갈 수 있고, 나머지는 대학원 수준) |
| 증명에서의 역할 | $T$를 생성하면서 꼬임 $\vartheta$마다 하나의 스칼라 $\gamma(\vartheta)$를 곱하면 $\mathrm{Nm}\,Q_\vartheta$ 바깥에서 정수적이 되는 "보조 형식"을 만든다 (정리 95.4.1) |

## 1. 개요

정리 C([제89장](ch089-theorem-c.md))는 일차독립인 형식들의 족을 $T$의 기저로 확장해야 한다. 이때 쓰는 것이 **보조 형식**(auxiliary forms)이다. 이 형식의 꼬인 리프트 $\Theta_\vartheta y$는 하나의 스칼라 $\gamma(\vartheta)$를 곱하면 $\mathrm{Nm}\,Q_\vartheta$ 바깥의 모든 소수에서 **정수적**(integral)이 되고, 길이는 $e^{c_{\mathrm{short}}}$ 이하이다.

그 스칼라를 어떻게 구하는가? 원문의 답은 이렇다. 에르미트 공간의 **두 개의 격자**(grid)를 만들고 그 위의 **경로**(path)를 하나씩 바꿔 가면서, 한 단계("회전", turn)마다 [제93장](ch093-the-exchange-identity.md)의 교환 인수 하나씩이 스칼라에 곱해지게 한다. 격자의 정사각형이 모두 한 번씩 쓰이므로 $\gamma(\vartheta)$의 크기는 $m^2$개의 "회전 비율" $\rho'_{ij}$의 곱이 된다(정리 95.4.1).

이 장의 앞부분은 순수 조합이고 뒷부분은 정수성(integrality)과 크기 추정을 증명에서 가져온 입력으로 쓴다. 이 해설은 조합과 간단한 유한체 계산을 직접 보이고 나머지는 구조만 소개한다.

## 2. 배경 지식

### 2.1. 정수성과 "게이지"

보형형식을 $\mathbb C_p$로 보내는 사상 $\eta:\mathbb C\to\mathbb C_p$ 아래에서 그 값이 $p$진 정수이면 "$\eta$에서 정수적"이라 한다. 정리 C에서는 소수 $p$로 나누어떨어지는 정도를 비교하므로(2장 큰 그림의 "크기 대 나누어떨어짐") 형식이 정수적이라는 사실이 필수적이다. 정수 격자를 맞춰 주는 하나의 스칼라가 $\gamma$이다.

### 2.2. 유한 환 위의 푸리에 변환

유한 가환환 $\mathfrak R$과 덧셈 지표 $\mathbf e$에 대해 $\hat F(v')=\sum_v\mathbf e(v'v)F(v)$로 **유한 푸리에 변환**을 쓴다. 이 장의 대각 회전 단계에서 쓰인다.

### 2.3. 앞 장들에서 가져오는 것

[제93장](ch093-the-exchange-identity.md)(맞춰진 함수, 정리 93.5.1, $L^S(z,\nu)$의 비소거성), [제94장](ch094-squares-and-the-triangle.md)(관계 $\doteq$, 정의 94.3.1), 68장 3절(정수성과 제곱 노름), 70장 정리 70.2.2(좋은 부분 입력), 89장(임계쌍)이 필요하다.

## 3. 상세

### 3.1. 두 격자와 경로 (§95.1)

$m$이 짝수라 하자. 첫 번째 격자의 공간 $Y^i_j$는 계수 $r+(i+j)t$, 음의 부호 $\lfloor(m-j)/2\rfloor$개를 갖는다. 두 번째 격자의 $\widetilde Y^i_j$는 계수 $r+1+i(t-1)+j(t+1)$이고 음의 부호 $\lfloor(m-i+1)/2\rfloor$개이며 대각선 위에서는 첫 격자의 공간에 선 하나를 더한 것 $\widetilde Y^j_j=Y^j_j\oplus(\text{부호 }(-1)^j\text{인 선})$이다. 단계 $(i,j)\to(i,j+1)$를 위(up, $U$), $(i+1,j)\to(i,j)$를 왼쪽(left, $L$)이라 부른다. 각 변에는 세타 리프트 또는 전치된 세타 리프트가 있으며, 유한 자료는 그 변의 행렬에서의 점질량이다. 이 규칙은 원문이 증명에서 읽어 온 것("read from the proof")이다.

**경로**는 $(m,0)$에서 $(0,m)$까지 $L$을 $m$번, $U$를 $m$번 걷는 길이며 문자열로 쓴다. 첫 번째 경로는 $L^mU^m$이고 마지막은 $U^mL^m$이다. $i-j$가 한 걸음마다 1씩 줄어서 모든 경로는 대각선을 정확히 한 번 지난다.

**회전**(turn)은 경로에서 $LU$를 $UL$로 바꾸는 것이다. 노드 $(i,j)$를 $(i+1,j+1)$로 옮긴다(잃은 노드 $(i,j)$, 얻은 노드 $(i+1,j+1)$, 보존된 노드 $(i,j+1)$, $(i+1,j)$).

**원문 문제 95.1.1.** 마지막 경로의 모든 공간은 양의 정부호이고, $\widetilde Y^{j+1}_j$와 $Y^{j+1}_j$는 계수와 음의 부호 수가 같다. 계수의 일치를 직접 확인해 보자(힌트가 가리키는 계산).

$$r+1+(j+1)(t-1)+j(t+1)=r+1+(j+1)t-(j+1)+jt+j=r+(2j+1)t.$$

우변 $r+(2j+1)t$는 $Y^{j+1}_j$의 계수 $r+((j+1)+j)t$와 같다.

**원문 문제 95.1.2.** $L^mU^m$에서 단계 이름을 $L_{m-1},\dots,L_0$, $U_0,\dots,U_{m-1}$로 붙이자. $U_0$부터 차례로 모든 $L$ 단계들을 왼쪽으로 건너가게 옮기면 $U^mL^m$이 된다. 이때 $L_i$와 $U_j$가 교차하는 것이 노드 $(i,j)$에서의 회전이다. 모든 $L$과 $U$의 쌍이 정확히 한 번씩 교차하므로

- 회전은 모두 $m\times m=m^2$번이고 각 단위 정사각형이 정확히 한 번씩 쓰인다.
- 대각 회전($i=j$)은 $L_i$와 $U_i$의 교차이므로 $m$번이다.

작은 경우로 $m=2$를 세어 보면 쌍 $(i,j)\in\{0,1\}^2$는 네 개이고 그중 $i=j$인 것은 $(0,0),(1,1)$ 두 개이다. 위 결론 $m^2=4$, 대각 $m=2$와 일치한다.

### 3.2. 한 번의 회전 (§95.2)

**정의 95.2.1(회전 비율).** $\nu:=\mu^0_{i+1}\mu^0_{j+1}$일 때

$$\rho'_{ij}(\vartheta):=\prod_{z=1}^t\frac{|L^{\mathcal M\cup Q_\vartheta}(z,(\nu\vartheta^{j+1})^{-1})|}{|L^{\mathcal M}(z,\nu^{-1})|}.$$

[제94장](ch094-squares-and-the-triangle.md)의 $\rho_{ij}$($i<j$, 쌍의 비율)와 비슷한 모양이다. 여기서는 문제 95.2.2에서 각 $P_z=(\mu^0_{i+1}\mu^0_{j+1},z)$가 "ramified critical pair"이고 $\rho'_{ij}(1)=1$이라고 정리한다. 증명은 무게 $-(\kappa_{i+1}+\kappa_{j+1})$이 $t$ 이상 $4b$ 이하라는 크기 추정과 tame 부분 $(\omega_w^{i+j+2})$이 $\mathcal M$에서만 비자명이라는 사실을 쓴다.

**원문 문제 95.2.3**은 각 정사각형이 [제93장](ch093-the-exchange-identity.md)의 정리 93.5.1의 가정(계수와 부호 조건)을 만족함을 확인한다. 얻은 노드는 잃은 노드보다 계수가 $2t$ 크므로 $n^\sharp-n^\flat=2t$, 즉 $h=t$이다.

**정사각형 법칙(square law of a turn).** 원문은 이를 증명에서 읽어 온 것이라 하며, 요지는 이렇다. 소스와 타깃 노드 사이에서 잃은 노드를 지나는 합 $\sum_{\mathbf y}\Psi(\mathbf y)L'(\mathbf y)$와 얻은 노드를 지나는 합 $\sum_{\mathbf x}\Phi(\mathbf x)L(\mathbf x)$가, 맞춰진 $(\Phi,\Psi)$에 대해 $C_\square/c(\vartheta)$ 배로 같다. 여기서 $c\doteq\rho'_{ij}$이다. 이 부분은 대학원 수준이라 아이디어만 소개한다.

**원문 문제 95.2.4**는 맞춰진 함수의 존재를 보인다. $\Psi$가 $\chi(\det h)\Psi(\mathbf yh)=\Psi(\mathbf y)$를 만족하고 $k_{\mathcal B}$ 위에서만 0이 아니면, $\chi(\det k)\Psi(k_{\mathcal B})$가 $k^{-1}$의 마지막 $n^\sharp$개의 행에만 의존하고 그것으로 정의된 $\Phi$가 $\Psi$와 맞춰진다.

### 3.3. 대각 회전의 푸리에 변환 (§95.2 후반)

대각 회전에서는 선(line)의 변수에 푸리에 변환이 한 번 끼어든다. 쉬운 유한체 예가 **원문 문제 95.2.5**이다. $\mathbb F_3$에서 $\mathbf e(x)=e^{2\pi\mathrm ix/3}$, $F$를 $\{1\}$의 지시함수라 하자.

- $\hat F(v')=\sum_v\mathbf e(v'v)F(v)=\mathbf e(v')$. 따라서 $\sum_{v'}|\hat F(v')|^2=1+1+1=3$.
- 역변환: $\sum_{v'}\mathbf e(v'v)\hat F(v')=\sum_{v'}\mathbf e(v'(v+1))$. 이 합은 $v+1=0$이면 3, 아니면 0이다. 즉 $3F(-v)$이다.

일반적으로 $\sum_{v'}|\hat F(v')|^2=|\mathfrak R|^u\sum_v|F(v)|^2$(플랑슈렐 항등식)이다. 힌트대로 $|\hat F|^2$를 전개해서 $v\mapsto\mathbf e(av)$의 직교성을 쓰면 증명된다.

이로부터 **원문 문제 95.2.6**이 나온다. $|\mathfrak R_\vartheta|=(\prod_{w\in\mathcal M}q_w)^b\,\mathrm{Nm}\,Q_\vartheta$이고 선의 상수 $c_{\mathrm{line}}$는 $|c_{\mathrm{line}}|^2|\mathfrak R_\vartheta|^u=1$을 만족한다. 그래서 대각 회전의 분모는 $c/c_{\mathrm{line}}\doteq\rho'_{jj}$이다.

### 3.4. 첫 경로에서 마지막 경로로의 이동 (§95.3)

이제 이동(transfer)을 정의한다. 꼬임 $\vartheta$를 고정하고 경로 위의 **튜플**은 각 변에 $\mathfrak R_\vartheta$ 위의 행렬을 배정한 것이고, **경로 자료**(path datum) $\mathfrak d$는 군 작용에 대한 공변성, 위 변의 행렬이 왼쪽 역원을 가질 때만 0이 아님, 값이 최대 $\mathcal C$개의 1의 거듭제곱근(root of unity)의 합이라는 성질을 갖는 함수다. 경로 $\Gamma'$가 $\Gamma$로 인수 $(k,c)$와 함께 **이동한다**는 것은 $\Gamma$ 위의 경로 자료가 있어서 $\mathfrak d\propto_\Gamma\mathcal X$이면 $\mathfrak d'\propto_{\Gamma'}\mathcal X/c$가 되는 것이다.

**명제 95.3.1(회전 한 번의 이동).** 회전 $(i,j)$는 $c_{ij}\doteq\rho'_{ij}$와

$$k_{ij}(\vartheta)=\begin{cases}1&i\ne j\\|\mathfrak R_\vartheta|^{r+(2j+1)t}&i=j\end{cases}$$

로 이동한다. 대각이 아닌 회전은 정사각형 법칙만 쓰고, 대각 회전은 선 항등식 다음에 정사각형 법칙을 쓴다. 자료의 크기 한계는 푸리에 합에서 열의 개수만큼($|\mathfrak R|^u$배) 커진다(문제 95.2.7).

**원문 문제 95.3.1.** 이동은 합성되고 인수는 곱해진다. 따라서 첫 경로에서 마지막 경로까지 $m^2$번의 회전을 합치면

$$k=\prod_{j=0}^{m-1}|\mathfrak R_\vartheta|^{r+(2j+1)t}=|\mathfrak R_\vartheta|^{mr+t\sum_{j=0}^{m-1}(2j+1)}=|\mathfrak R_\vartheta|^{mr+m^2t},$$

(홀수의 합 $1+3+\cdots+(2m-1)=m^2$, 힌트의 "대각 정사각형이 $m$개")이고 $c=\prod_{0\le i,j<m}c_{ij}\doteq\prod\rho'_{ij}$이다.

**두 끝(two ends).** 첫 경로의 주기(period)는 하부 사슬의 내적(꼬인 리프트와 켤레 형식의 적분)에 비례하고, 마지막 경로의 모든 공간은 정부호라서 그 주기가 유한 합(대수적 형식의 클래스 적분)으로 표현되어 정수성과 크기 추정이 가능하다. 이 추정(원문: "We use the period estimates from the proof")을 모아 놓은 것이 **명제 95.3.2(짧은 리프트)**이다. $c\doteq\prod\rho'_{ij}$와 $B_0=b^2x^{O(1)}$가 존재하여 $H(Y_0)$는 다음 두 조건을 만족하는 형식 $z$들로 생성된다. (a) 모든 $\vartheta$, 모든 $p\nmid\mathrm{Nm}\,Q_\vartheta$, 모든 $\eta$에서 $(c(\vartheta)/c(1))\Theta_\vartheta z$가 정수적이다. (b) 모든 $\sigma\in\mathrm{Aut}(\mathbb C)$와 $g$에서 $|\sigma(\Theta_1z)(g)|^2\le e^{B_0}$.

### 3.5. 보조 형식 (§95.4)

**정의 95.4.1.** $\gamma:\mathrm{Tw}\to\mathbb C$와 $c_{\mathrm{short}}\ge0$에 대해, $y\in T$가 $\gamma$에 대한 **보조 형식**이라는 것은 (i) 모든 소수 $\ell$, 체 동형 $\iota:\mathbb C\to\overline{\mathbb Q}_\ell$, $\gcd(\ell,\mathrm{Nm}\,Q_\vartheta)=1$인 $\vartheta$에서 $\gamma(\vartheta)\Theta_\vartheta y$가 목표 격자 $\mathfrak L_{\vartheta,\iota}$ 안에 있고(게이지 $\le1$), (ii) 모든 $\sigma$에서 $\|y\|_\sigma^2\le e^{c_{\mathrm{short}}}$라는 것이다.

$\gamma:=c/c(1)$로 두면 $\gamma(1)=1$이고 문제 95.4.2에서 $|\gamma(\vartheta)|=(\mathrm{Nm}\,Q_\vartheta)^{e_\gamma/2}\prod_{i,j<m}\rho'_{ij}(\vartheta)$. 문제 95.4.3은 좋은 부분 사영 $z\mapsto|\bar G|\rho(e_0)z$가 $H(Y_0)$를 $T$ 위로 보내고 생성집합의 상이 $T$를 생성한다고 한다(이유: $T=e_0H(Y_0)$이고 $e_0$가 멱등원). 좋은 부분 입력(정리 70.2.2)이 정수성과 크기를 보존한다(문제 95.4.4, 95.4.5).

종합한 정리는 다음이다.

**정리 95.4.1.** 정수 $e_\gamma$와 함수 $\gamma:\mathrm{Tw}\to\mathbb C$가 있어서 $\gamma(\vartheta)\ne0$, $\gamma(1)=1$,

$$|\gamma(\vartheta)|=(\mathrm{Nm}\,Q_\vartheta)^{e_\gamma/2}\prod_{0\le i,j<m}\rho'_{ij}(\vartheta),$$

이고 $T$는 $\gamma$에 대한 보조 형식들(공통 한계 $c_{\mathrm{short}}=b^2x^{O(1)}$)로 생성된다.

## 4. 직관과 비유

물 흐르는 배수관 네트워크에 비유해 보자. 첫 경로에서 마지막 경로까지 관을 하나씩 갈아 끼워 가며 연결을 바꾼다(회전). 연결을 하나 바꿀 때마다 수압(스칼라)이 한 번씩 정해진 비율 $\rho'_{ij}$로 바뀐다. 모든 교차점을 한 번씩 거치므로 $m^2$번 바뀌고, 최종 수압 $\gamma$는 그 비율들의 곱이다. 마지막 경로의 관은 모두 "정부호" 재질이라 수압을 정확히 재고 정수성을 검사할 수 있다. 그래서 중간에서는 재기 어려운 양을 끝에서 재서 되돌아오는 것이 이 장의 전략이다(원문 문제 95.5.2가 묻는 "왜 마지막 경로로 옮기는가").

## 5. 증명 전체에서의 위치

- 정리 95.4.1은 [제89장](ch089-theorem-c.md)의 문제 89.3.1, 90장, Overview에서 쓰인다. 정리 C의 증명에서 정수성을 확보하는 부분이다.
- 정의 95.2.1의 $\rho'_{ij}$는 89장과 [제90장](ch090-the-determinant-of-a-chain.md)에서 쓰인다.
- 정리 93.5.1([제93장](ch093-the-exchange-identity.md))의 교환 항등식이 각 정사각형에서 쓰이고, 맞춰진 함수(정의 93.1.3)가 문제 95.2.4에서 쓰인다.
- 원문은 정리 90.4.1이 $\prod\rho'_{ij}$의 곱의 크기를 $x^{O(1)}=o(b)$로 제어한다고 언급한다.

## 6. 믿고 쓰는 것

- 두 격자의 변 데이터(문자와 레벨)는 "Status: read from the proof".
- 정사각형 법칙(회전)과 대각선 위 선의 커널 식은 "read from the proof".
- 양 끝의 비교(첫 경로의 주기가 하부 사슬 적분에 비례, 전사성 [Sim]), 마지막 경로의 주기 추정, $D\le\exp(x^{O(1)}b^2)$와 훅(hook) 수의 상한. 이들이 명제 95.3.2의 입력이다.
- 좋은 부분 입력(정리 70.2.2).
- Lean 형식화 [GL]에서 수치 버전은 `exists_span_isAuxiliaryForm_eq_top`에 해당한다고 원문이 적었다.

## 7. 여담

- "회전"이라는 이름은 경로 $LU$를 $UL$로 바꿀 때 격자의 한 칸을 뒤집는 모양에서 왔다. 두 번 이어 하면 정사각형을 한 바퀴 돌게 된다.
- $1+3+5+\cdots+(2m-1)=m^2$은 고대 그리스의 그노몬(ㄱ자 모양)으로도 보이는 사실이다. 여기서는 각 대각 정사각형에서 선의 차원이 $r+(2j+1)t$로 늘어나서 합이 그대로 이 식이 된다.
