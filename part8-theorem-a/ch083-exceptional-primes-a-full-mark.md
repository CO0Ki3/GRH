# 제83장. 예외 소수: 만점

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제82장. 틀과 결합: 모든 자리에서의 표준형](ch082-frames-and-couplings-the-normal-form-at-all-places.md) · 다음 장: [제84장. 헤케 작용소는 거의 전사다](ch084-a-hecke-operator-is-nearly-onto.md)

| 원제 | Exceptional primes: a full mark |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051700--exceptional-primes-a-full-mark__workbook.html) |
| 체감 난이도 | ★★★★★ (설정이 매우 두껍다. 소수 계산 예 한두 개만 고등학생도 해 볼 수 있다) |
| 증명에서의 역할 | 이득(gain)을 갉아먹는 "충돌"이 일어나는 예외 소수에서, 헤케 연산자 $Y_{\mathfrak M}^m$를 사슬 앞에 걸어 충돌을 제거하고, 그 대가를 치른 뒤에도 $\operatorname{gain}(p)-O(L_p)$만큼의 나누어떨어짐이 남는다는 정리 83.4.1을 증명한다 |

## 1. 개요

앞 장들에서 불활성 소수 $p$는 사슬의 각 고리에서 일정한 나누어떨어짐(이득, gain)을 준다고 했다. 그런데 어떤 소수에서는 같은 자리가 자기 자신의 켤레와 **충돌**해서 이득이 줄어든다. 이런 소수를 **예외 소수**(exceptional prime)라 한다. 이 장은 예외 소수에서 사슬의 앞에 헤케 연산자 $Y_{\mathfrak M}$를 $m$번 걸면 충돌이 제거된다는 아이디어(원문 서두의 질문 "헤케 연산자가 어떻게 충돌을 제거하며 그 비용은?")를 구현한다. 결론은 정리 83.4.1: 제한 사슬 $R_{\vartheta,\Psi}(Y_{\mathfrak M}^m\varphi)$의 값매김이 $\operatorname{gain}(p)-O(L_p)$ 이상이라는 것이다. 이 장의 요지는 (1) 예외 소수 정의와 "만점 표시(full mark)"의 존재, (2) 이웃(neighbor) 연산자의 게이지 상계, (3) 헤케 연산자를 자료로 옮기기, (4) 그 비용 정산이다.

## 2. 배경 지식

- **예외 소수의 정의** (원문 서두): 데이터에 대해 불활성 소수 $p<x_1$이 예외적이라 함은 $p\not\equiv\pm1\pmod m$이고 $o_p$가 홀수이면서 $o_p\le r_p$인 것이다. 여기서 $o_p$는 $-p\bmod q_0$의 곱셈 위수(order), $r_p$는 $p^{r_p}\ge m$인 최소 정수이다. 예외 소수의 허용량(allowance)은 $L_p=fa(\log b)^2/p$이다.
- **위수**(order): $a^k\equiv1\pmod n$을 만족하는 최소 양의 정수 $k$. 예를 들어 $3^4=81\equiv1\pmod5$이므로 $3$의 mod 5 위수는 4이다.
- **자리 $v_\sigma$**: $\eta\circ\Phi_\sigma$가 유도하는 $E$의 소 아이디얼. $\bar v$는 복소켤레.
- **표시(mark)**: 예외 소수에서 $\Phi_a$의 자리가 유도하는 소수를 켤레 쌍당 최대 하나 고른 집합 $\mathfrak M$. 켤레 쌍을 만나는 모든 쌍에서 하나씩 고르면 **만점**(full)이다.
- 나머지 용어($c_p$, $I_p$, $\operatorname{gain}(p)$, $C_p(\Phi')$, $Y_v$ 등)는 77~79장에서 정의된다.

## 3. 상세

### 3.1. 예외 소수 위의 소수들 (83.1절)

$\chi_K(p)=-1$(불활성)인 소수 $p$와 환 준동형 $\eta:\mathbb C\to\mathbb C_p$를 잡는다. $p\ne d$, $p\nmid q_1$이므로 $E$에서 비분기이다.

**정의 83.1.1.** $p$ 위의 잔여 차수는 $f_p:=\operatorname{lcm}(2,o)$이다. 여기서 $o$는 $\Phi\cong(\mathbb Z/q_1)^\times$에서 $[-p]$의 위수.

**문제 83.1.1.** $v_\sigma=v_\tau$일 필요충분조건은 $\sigma=[-p]^i\tau$($i$ 짝수), $v_\sigma=\bar v_\tau$는 $i$ 홀수이다. 모든 $v\mid p$의 잔여체 크기는 $p^{f_p}$이다. 힌트는 $\mathrm{Gal}(E/\mathbb Q)\cong\mathrm{Gal}(K/\mathbb Q)\times(\mathbb Z/q_1)^\times$에서 $p$의 프로베니우스가 (비자명, $p$), 복소켤레가 (비자명, $-1$)임을 쓰는 것이다.

#### 문제 83.1.2 (직접 계산)

$q_0=18480$, $d=138599$, $m=16384$, $x_1>55439$인 수치 시험이다.

- 소수 $479$는 $K$에서 불활성이고 $o_{479}=15$(홀수), $r_{479}=2$이다. $479^1=479<16384\le479^2=229441$이므로 $r=2$이다. 조건 $o_p\le r_p$는 $15\le2$로 거짓이다. **예외 소수가 아니다.**
- 소수 $55439\equiv6287\pmod m$은 불활성이고 $o=r=1$이다($55439\ge16384$이므로 $r=1$이고, $-55439\equiv1\pmod{18480}$이어야 $o=1$인데 $55439=3\cdot18480-1$이다). $55439\not\equiv\pm1\pmod{16384}$이고 $o_p=1$은 홀수이며 $1\le1$이다. **예외 소수이다.**

(이 값들을 직접 계산해 본 결과 원문과 일치한다.) 두 소수의 차이는 "$-p\bmod q_0$의 위수가 작은가"이다. 위수가 작으면 파트너 $[-p^{o_p}]\tau$가 자기 자리로 곧 돌아오기 때문에 충돌이 생긴다.

**문제 83.1.3.** $p\not\equiv\pm1\pmod m$이면 $m$이 $[-p]$의 위수를 나누고, 따라서 $f_p$는 그 위수이고 짝수이며 $f_p\ge m$이다. 수치 예에서 $-55439\bmod q_1$의 위수는 2-진 값매김 308을 갖는다는 확인이 요구된다.

**문제 83.1.4.** $p$가 예외이면 $\tau\in\Phi_a$(class $1\bmod q_0$인 자리)에 대해 파트너 $[-p^{o_p}]\tau$도 $\Phi_a$에 속하고 $v_{[-p^{o_p}]\tau}=\bar v_\tau$이다. 어떤 $v\mid p$도 $\bar v$와 같지 않다. 즉 $v$와 $\bar v$는 **서로 다른** 소수(분해된 쌍)이다.

**문제 83.1.5.** $p<x_1$이 예외이면 만점 표시가 존재한다. 힌트: 각 $\tau\in\Phi_a$에 대해 쌍 $\{v_\tau,\bar v_\tau\}$ 중 하나를 전순서로 고른다.

**문제 83.1.6.** $\Phi_b$는 class $-1\bmod q_0$에 포함된다. $\sigma\in\Phi_{\mathfrak M}\cup\Phi_{\bar{\mathfrak M}}$는 무게 $b$의 자리 $\Phi_b$에 없으므로 $\kappa(\sigma)=a/x_1$이다. $v\in\mathfrak M$에 대해 $\sigma\mapsto[-p]\sigma$는 $\{\sigma:v_\sigma=v\}$에서 $\{\sigma:v_\sigma=\bar v\}$로 가는 일대일 대응이고 $\kappa$를 보존한다. 힌트: $[-p]^i$의 class는 위수 $o_p$(홀수)의 군에 있고, 그 군은 $-1$을 포함하지 않는다.

**문제 83.1.7(모형).** $\Phi=(\mathbb Z/4)^\times=\{1,3\}$, 두 자리 모두 $a$-자리, $a=24$, $p=5$를 불활성으로 취급한다. 행은 0과 1이고 $\beta$는 각 자리에 높이 1인 열 24개를 가진다. 결과: $C_5(\varnothing)=10$, $C_5(\{1\})=0$이고 $\mathcal D(\beta)=0$인 반면 $\mathcal D(\beta\smallsetminus\{1\})+\gamma_5\cdot24=10=48\gamma_5$($\gamma_5=5/24$). 힌트: $1/25$의 등비급수. 높이 1 열 24개를 한 자리에서 지우면 충돌 비용 $C$가 10에서 0으로 줄어든다는 모형이다.

### 3.2. 이웃에서의 리프트 하나 (83.2절)

$v\in\mathfrak M$이면 $\{v,\bar v\}$는 분해된 쌍이고 $X_{j+1}$의 유니터리 군은 이 자리에서 $\mathrm{GL}_{n_{j+1}}(E_v)$($v$에서 $g$, $\bar v$에서 $(\bar g^t)^{-1}$)이다. $p$는 $E_v$의 균일화 원이다.

**정의 83.2.1.** $\mathfrak M$에서 지수 $\le r_p$인 **이웃**(neighbor)은 $\mathfrak M\cup\bar{\mathfrak M}$ 밖에서 1이고 각 $v\in\mathfrak M$의 성분 $g_v$가 $\mathrm{diag}(p1_i,1)$($i\le r_p$)의 $\mathrm{GL}_{n_{j+1}}(\mathcal O_v)$-양측 잉여류에 있는 유한 아델 유니터리 군 원소이다.

문제 83.2.1~83.2.3은 이웃 대각 원소 $g_{\mathcal I}$의 형태(각 자리에서 $p^{-\epsilon_\tau(i)}$ 꼴의 대각 행렬)와, 상자 하나가 게이지를 $p^{\epsilon_\tau(i)}$배 한다는 사실, 그리고 $\mathfrak c(\tau,h,i)$가 78장의 의미에서 **전하**(charge)임을 보인다. 이 중 문제 83.2.2(ii)는 "$\kappa(\tau)=c$인 자리들에 대해 $\sum_\tau\sum_i\epsilon_\tau(i)=0$"인데, 이는 83.1.6의 쌍 $\sigma\leftrightarrow[-p]\sigma$에서 $\epsilon$의 부호가 반대($+1$ 대 $-1$)이기 때문이다.

**입력 (C)** [GL]: 80장의 슈르 성분 판정 (II)를 대각 원소로 확장한다. 표준 자료의 제트 슈르 행렬 성분에 $\mathrm{dw}(\mathbf i')$를 곱한 크기가 $\mathfrak b$ 이하이면 $(1,g_1g_0g_2)\phi$가 게이지를 $\mathfrak b$배 이하로 곱한다.

**문제 83.2.4.** 분모 1인 표준 자료 $\phi$와 지수 $\le r_p$인 이웃 $g$에 대해 $(1,g)\phi$는 게이지를 많아야

$$p^{\sum_{v\in\mathfrak M}a_v+r_p\sum_{\sigma\in\Phi_{\mathfrak M}}\beta_{>1}(\sigma)-\mathcal D_j(\Phi_{\mathfrak M})}$$

배 한다. 83.2절 모형($\mathcal I=\{0\}$)에서 $F=\exp\bigl(\sum_{i=0,1}(z_{1i}^5z_{3i}+z_{3i}^5z_{1i})/5\bigr)$로 계산하면, 그냥 제트의 최소 값매김은 0, $5^{24}$를 곱한 가중 제트는 8이고 예고된 크레딧 10과의 차 2는 "팩토리얼 자릿수 손실"이다. 문제 83.2.5는 기계 계산으로 $625$쌍 $(a_0,a_0')$ 중 25개만 제트가 0이 아니고 모두 값매김 0이며, $\operatorname{val}(\text{제트})+a_1+a_0'\ge8$에서 등호는 $(a_0,a_0')=(20,4)$에서만 성립한다고 밝힌다.

### 3.3. 헤케 연산자를 자료 안으로 (83.3절)

$v\in\mathfrak M$에 대해 $q_v:=p^{f_p}$이고 $T^{(j)}_{v,i}$는 $\mathrm{diag}(p1_i,1)$의 잉여류에 대응하는 헤케 연산자이다. $\mathbf T_j(X):=\sum_{i\le n_j}(-X)^iq_v^{\binom i2}T^{(j)}_{v,i}$로 두면 $T_v=T^{(0)}_{v,r_p}$이다.

- **입력 (A)** [GL]: 분해 비분기 자리에서의 세타 대응의 헤케 전달 법칙. 소스와 타깃의 헤케 다항식 $\mathbf T,\mathbf T'$가 $\mathbf T'(X)\Theta(\phi_0;\varphi)=\prod_{0\le l<k'}(1-q^l\mathrm{fr}\,X)\Theta(\phi_0;\mathbf T(q^{k'}\mathrm{fr}\,\mathrm{fr}'^{-1}X)\varphi)$로 이어진다.
- **입력 (B)** [GL]: 사슬 전달. 순위 증가가 $t+1$이고 $\mathrm{fr}'=p^{(t+1)f_p/2}\mathrm{fr}$이며 $\mathbf T_{j+1}(X)\Theta=\mathcal Q_j(X)\Theta\mathbf T_j(p^{(t+1)f_p/2}X)$.

**문제 83.3.1.** (B) 아래 $0\le j<m$에서 $v$에서 구면(spherical)인 형식 위에서
$p^{e_{\mathrm{tr}}}C^{\mathfrak t}_{j+1}T^{(0)}_{v,r_p}=\sum_{i=0}^{r_p}c_iT^{(j+1)}_{v,i}C^{\mathfrak t}_{j+1}$이고 $c_i\in\mathcal O_\eta$는 모든 $\mathfrak t$에 공통이다. 여기서 $e_{\mathrm{tr}}:=r_pf(n_m+r_p)$이다.

원문이 쓰는 논법: 자료 쪽에 헤케 연산자 $H^{(j+1)}_{v,i}$를 적용한 리프트는 형식 쪽의 $T^{(j+1)}_{v,i}$를 적용한 것과 같다. 그래서 $A_j$를 "각 $v\in\mathfrak M$에서 옮긴 연산자들의 곱"이라 하면 $A_jC^{\mathfrak t}_{j+1}=C^{\mathfrak t}_{j+1}Y_{\mathfrak M}$이고, 귀납적으로 $C_j^{\mathfrak t}Y_{\mathfrak M}^j$에서 $C_{j+1}^{\mathfrak t}Y_{\mathfrak M}^{j+1}$로 간다. $a_v$가 상쇄되어 새 자료는 게이지를 $p^{|\mathfrak M|e_{\mathrm{tr}}+r_p\sum\beta_{>1}-\mathcal D_j(\Phi_{\mathfrak M})}$배 이하로 곱한다.

**명제 83.3.1.** $\mathfrak M$이 표시, $\Psi$가 $p\nmid\mathrm{Nm}\,Q_\vartheta$인 약한 사슬 자료, $\varphi\in S_\eta$이면 $R_{\vartheta,\Psi}(Y_{\mathfrak M}^m\varphi)$의 값매김은 $-\sum_{j<m}\bigl(|\mathfrak M|e_{\mathrm{tr}}+r_p\sum_{\Phi_{\mathfrak M}}\beta_{>1}-\mathcal D_j(\Phi_{\mathfrak M})\bigr)$ 이상이다.

### 3.4. 전달 비용 정산 (83.4절)

**문제 83.4.1.** $\sigma\in\Phi_{\mathfrak M}$에 대해 $r_p\beta_{>1}(\sigma)\le a/(pm)+\mathbf 1_{\Phi_a}(\sigma)\,a/x_1$.

**문제 83.4.2.** $|\mathfrak M|e_{\mathrm{tr}}+r_p\sum_{\sigma\in\Phi_{\mathfrak M}}\beta_{>1}(\sigma)\le|\Phi_a\cap\Phi_{\mathfrak M}|\,a/x_1+O(fa/(mp))$ (원문은 이것이 26장에서 쓰인다고 한다).

만점 표시에서는 $C_p(\Phi_{\mathfrak M})=0$, $c_p=1$, $L_p=fa(\log b)^2/p$이므로 정리 79.3.1이 $\mathcal D_j(\Phi_{\mathfrak M})\ge\operatorname{gain}(p)/m+|\Phi_a\cap\Phi_{\mathfrak M}|\,a/x_1-O(L_p/m)$를 준다.

**문제 83.4.3.** 만점이면 $|\mathfrak M|e_{\mathrm{tr}}+r_p\sum\beta_{>1}-\mathcal D_j(\Phi_{\mathfrak M})\le-\operatorname{gain}(p)/m+O(L_p/m)$. 즉 비용 $|\Phi_a\cap\Phi_{\mathfrak M}|a/x_1$ 항이 이득의 같은 항과 정확히 상쇄되어 이득 $\operatorname{gain}(p)/m$만 남는다.

**정리 83.4.1.** $p$ 소수, $\eta$, 꼬임 $\vartheta$, $p\nmid\mathrm{Nm}\,Q_\vartheta$인 약한 사슬 자료 $\Psi$, 그리고 $(p,\eta)$의 만점 표시 $\mathfrak M$($p<x_1$ 예외)에 대해 모든 $\varphi\in S_\eta$에서 $R_{\vartheta,\Psi}(Y^m_{\mathfrak M}\varphi)$의 값매김은 $\operatorname{gain}(p)-O(L_p)$ 이상이다.

증명은 명제 83.3.1에 문제 83.4.3의 $j<m$에 대한 $m$개 항을 합하면 끝난다($m\cdot\operatorname{gain}(p)/m=\operatorname{gain}(p)$).

## 4. 직관과 비유

두 사람이 같은 계단 칸을 밟으려고 해서(충돌) 한 명의 보폭이 헛되이 줄어든다고 하자. 예외 소수의 문제가 이것이다. 해결은 줄을 서기 전에 한 사람을 미리 다른 칸으로 옮겨 놓는 것(헤케 연산자 $Y_{\mathfrak M}$)이고, 이사 비용(전달 비용 $e_{\mathrm{tr}}$ 등)은 든다. 정산하면 이사 비용이 원래 낭비분과 상쇄되어 본래의 이득 $\operatorname{gain}(p)$이 거의 그대로 남는다.

## 5. 증명 전체에서의 위치

- 정리 83.4.1은 26장과 77장에서 쓰이고 문제 83.5.1에서 재구성 문제가 된다(원문). 문제 83.4.2는 26장에서 쓰인다.
- 정의 83.1.1(잔여 차수)과 문제 83.1.1·83.1.3·83.1.4는 [제84장](ch084-a-hecke-operator-is-nearly-onto.md)에서 쓰인다.
- 사용하는 앞 장: [제80장](ch080-the-kernel-of-one-lift.md)(표준 자료, 게이지), 78장(전하, 정리 78.3.3), 79장(정리 79.3.1).

## 6. 믿고 쓰는 것

원문이 [GL]에서 읽어 오는 입력: (A) 분해 비분기 세타 대응의 헤케 전달, (B) 사슬 전달(헤케 다항식 법칙), (C) 대각 원소로의 확장. 모두 Lean 형식화에 대응 선언이 있다고 밝혀져 있다(예: 정리 83.4.1은 `Data.IsWeakChainDatum.gaugeLe_restrictedChain_of_isFullMark`, 문제 83.1.5는 `Data.exists_isFullMark`).

## 7. 여담

- 83.5절 "되돌아보기"의 문제 83.5.2는 "지수 $r_p$인 소스 연산자를 옮길 때 지수 $r_p$ 미만의 타깃 연산자가 왜 섞이며, 스칼라 헤케 인자의 어떤 성질이 $\mathcal O_\eta$ 위의 섞임을 되돌리게 해 주는가"를 묻는다. 힌트는 "스칼라 다항식의 역수를 0에서의 멱급수로 전개하라"이다.
- 제목의 "만점"(a full mark)은 점수의 만점이 아니라 "모든 켤레 쌍에서 하나씩 표시를 했다"는 뜻이다.[^1]

[^1]: 이 해석은 원문 정의("켤레 쌍을 만나는 모든 쌍에서 하나씩 선택하면 full")에서 온 것이고, 제목의 말장난 여부는 원문이 밝히지 않는다.
