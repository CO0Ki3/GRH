# 제77장. 합성 리프트의 나누어떨어짐

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제76장. 시소 텐서: 이동된 진공, 붙이기, 단위](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md) · 다음 장: [제78장. 개수 세기: 합동, 방향, 계승](ch078-the-count-congruences-directions-and-factorials.md)

| 원제 | Divisibility of the composite lift |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030500--divisibility-of-the-composite-lift__workbook.html) |
| 체감 난이도 | ★★★★☆ (뼈대는 "소수별 이득과 손실 장부"라 따라갈 수 있다. 국소 입력은 뒷장에 위임) |
| 증명에서의 역할 | 정리 A의 "나누어떨어짐" 입력(정리 77.6.2): 모든 소수 $p$에서 합성 리프트의 $p$진 값이 $\mathrm{gain}(p)-\mathrm{err}(p)$ 이상임을 보이고, 총 손실이 $o(U)$임을 보인다 |

## 1. 개요

이 증명의 핵심 구도는 [제5장](../part2-method/ch005-slope-method.md)의 "크기 대 나누어떨어짐"이다. 정리 A에서 짧은 형식의 크기(제곱 길이)는 $\exp(H-m\,\mathrm{rem}+O(U))$ 이하여야 한다. 이 장은 그중 나누어떨어짐 쪽을 맡는다. 합성 리프트 $B_{\vartheta,\Psi}$가 각 소수 $p$에서 **$p$로 얼마나 잘 나누어떨어지는가**(= $p$진 값, valuation)를 아래로 잡는다.

결론은 정리 77.6.2다. 소수마다 $\mathrm{gain}(p)$(이득)와 $\mathrm{err}(p)$(손실 허용치)가 있어서, 어떤 부분모듈 $S'$ 위에서 $B_{\vartheta,\Psi}\varphi$의 $p$진 값이 $\mathrm{gain}(p)-\mathrm{err}(p)$ 이상이고, $S'$의 여길이(colength)는 $p^l$ ($l\le\mathrm{err}(p)D_X$)의 약수이며, 총 손실 $\sum_p\mathrm{err}(p)\log p$는 $o(U)$이다. 증명은 네 종류의 소수로 나눠 진행한다. 이 장은 뼈대와 가벼운 계산을 보여 주고, 어려운 국소 입력은 제79~80, 83~84, 87장으로 넘긴다.

## 2. 배경 지식

### 2.1. $p$진 값(valuation)

정수 $n$의 $p$진 값 $v_p(n)$은 $p$가 $n$을 나누는 최대 횟수다 ($v_p(12)=2$ if $p=2$). $\mathbb C_p$의 절댓값은 $|p|_p=p^{-1}$이고, "값이 $c$ 이상"은 $|x|_p\le p^{-c}$를 뜻한다. 크기는 작을수록, $p$진 값은 클수록 좋다는 점이 "크기 대 나누어떨어짐"이다. 비슷한 상황: 체비쇼프가 $\binom{2n}{n}$이 $(n,2n]$의 모든 소수로 나누어떨어짐을 이용했다([제5장](../part2-method/ch005-slope-method.md)).

### 2.2. 초거리 부등식

$p$진 절댓값에서는 $|x+y|_p\le\max(|x|_p,|y|_p)$ (초거리, ultrametric)가 성립한다. 그래서 원문 문제 77.3.1이 쉽다: 각 항의 노름이 $p^{-(\rho_0+\cdots+\rho_{m-1})}\|u\|$ 이하이고 계수의 절댓값이 1 이하이면, 합의 노름도 같은 상한을 만족한다. (연쇄 $\Theta_{m-1}\cdots\Theta_0$의 각 단계가 노름을 $p^{-\rho_j}$배 이하로 줄이므로 곱하면 지수가 더해진다.)

### 2.3. 여길이

가군 $\mathcal L'\subseteq\mathcal L$에서 **여길이**(colength)는 "$\mathcal L$이 $\mathcal L'$보다 얼마나 큰가"로 몫 $\mathcal L/\mathcal L'$의 크기다. 정수 격자 $\mathbb Z^n$의 부분격자 $p\mathbb Z^n$은 $[\mathbb Z^n:p\mathbb Z^n]=p^n$으로 여길이가 $p^n$이다. 부분모듈을 작게 잡으면 값을 올리기 쉽지만 여길이가 커지므로 손실을 관리해야 한다.

### 2.4. 변수들

[제37장](../part6-data/ch037-the-data.md)의 데이터: $L=\log b$, $U=faL^3$, $x_1$ 등. $K=\mathbb Q(\sqrt{-d})$는 허수 이차체, $\chi_K$는 그 지표이고, $\chi_K(p)=-1$이면 $p$는 **비분해**(inert, [제2장](../part1-target/ch002-inert-primes-and-estimate-b.md)), $\chi_K(p)=1$이면 분해(split)이다.

## 3. 상세

### 3.1. 소수 하나의 이득 (77.1)

각 소수 $p$에 대해 $c_p=\tfrac12$ ($p=d$) 또는 $1$이고, $I_p$는 $p=d$이거나 ($\chi_K(p)=-1$이고 $e$가 홀수)인 $e\ge1$들의 집합이다. 국소 소수합과 이득은

$$s_{\mathrm{fin},p}(y,\sigma)=c_p\sum_{e\in I_p}\Bigl(\frac y{p^e}-\kappa([-p^e]\sigma)\Bigr)_+,\qquad\mathrm{gain}(p)=m\Bigl(\sum_{\tau\in\Phi_a}s_{\mathrm{fin},p}(a,\tau)+k\sum_{\sigma\in\Phi}s_{\mathrm{fin},p}(\kappa(\sigma),\sigma)\Bigr).$$

여기서 $z_+=\max(z,0)$이다. 직관: "$y/p^e$가 $\kappa$보다 큰 만큼"이 그 거듭제곱 $p^e$에서의 나누어떨어짐 이득이다 ([제14장](../part3-divisibility/ch014-one-cm-determinant.md), 르장드르 공식과 같은 취지).

#### 3.1.1. 직접 해 보기: $p=13$에서의 이득 (원문 문제 77.1.2)

$p\ne d$가 비분해이고 모든 홀수 $e$에서 $\kappa([-p^e]\tau)=w$이면 $s_{\mathrm{fin},p}(a,\tau)=\sum_{e\ \mathrm{odd}}(a/p^e-w)_+$이다. 원문의 값 $p=13$, $a=13^4=28561$, $w=1$로 계산하자.

- $e=1$: $28561/13=2197$, $2197-1=2196$.
- $e=3$: $28561/13^3=13$, $13-1=12$.
- $e=5$: $28561/13^5=1/13<1$이므로 $(1/13-1)_+=0$. 이후도 0.

합은 $2196+12=2208$. 원문의 값과 일치한다. 거의 모든 이득이 가장 작은 거듭제곱 $e=1$ 항에서 온다는 점에 주목하자.

(문제 77.1.3) $\chi_K(p)=1$이면 $I_p$가 비어서 이득은 0이고, $p\ge x_1$이어도 이득은 0이다. (문제 77.1.4) 폰 만골트 함수 $\Lambda$를 쓴 $s_{\mathrm{fin}}(y,\sigma)$에서 $p$의 거듭제곱 항들을 모으면 $2\,s_{\mathrm{fin},p}(y,\sigma)\log p$가 된다. 따라서 소수에 대해 합하면 $2\sum_{p\in\Pi}\mathrm{gain}(p)\log p$는 제37장의 전체 소수합이 된다. 즉 "전체 이득 = 소수별 이득의 합"이다.

### 3.2. 충돌 (77.2)

**충돌**(collision)은 $e\in I_p$이고 $\tau$와 $[-p^e]\tau$가 모두 $\Phi_a\smallsetminus\Phi'$에 속하는 쌍 $(\tau,e)$이다. 충돌합 $C_p(\Phi')=\sum_{(\tau,e)}a/p^e$는 이득이 얼마나 "겹쳐서 줄어드는가"를 잰다. $o_p$는 $[-p]$의 $(\mathbb Z/q_0)^\times$ 안에서의 위수, $r_p$는 $m\le p^h$인 최소 $h\ge0$. 비분해 소수 $p$가 **예외적**(exceptional)이라는 것은 $p\not\equiv\pm1\pmod m$이고 $o_p$가 홀수이며 $o_p\le r_p$인 것이다. 국소 손실 허용치는

$$L_p=fL^2\frac ap\cdot\begin{cases}m&m\mid p\pm1,\\1&\text{otherwise.}\end{cases}$$

- (문제 77.2.1~77.2.2) 충돌은 $e$가 홀수이고 $o_p\mid e$일 때, 즉 $o_p$가 홀수일 때만 존재한다. $o_p>r_p$이면 모든 충돌에서 $p^e\ge pm$.
- (문제 77.2.3) $q_0=18480$이면 $o_p$가 홀수인 $p\nmid q_0$는 $p\equiv-1\pmod{240}$이고 $o_p\in\{1,3,5,15\}$. $d=138599$에서 비분해 소수 13의 $o_{13}=20$, $o_p$가 홀수인 최소 소수는 $479$ ($o=15$), $o_p=1$인 최소는 $55439$이다 (원문 주장; 소수 탐색으로 확인했다고 한다).
- (문제 77.2.4~77.2.5) 모든 충돌이 $e\ge o$이면 $C_p(\Phi')\le2fa/p^o$. 예외적이 아닌 $p<x_1$ ($\chi_K(p)\ne1$)에서는 $m\,C_p(\varnothing)\le L_p$.
- (문제 77.2.6) 예외적이고 $o_p=1$이면 $m\,C_p(\varnothing)\ge mfa/(h_0p)$로 $L_p$를 넘는다 ($h_0=|(\mathbb Z/q_0)^\times|$). 즉 예외적 소수에서는 손실 허용치가 충돌을 덮지 못한다. 그래서 77.4에서 부분모듈 위에서 따로 다룬다.

### 3.3. 리프트의 사슬 (77.3)

소수 $p$와 환 사상 $\eta:\mathbb C\to\mathbb C_p$를 고정한다. **정의 77.3.1**: 바일 벡터의 **게이지**(gauge) $\|\omega\|_g$는 $g^{-1}\cdot\eta(\omega)$의 좌표 상한 노름이고, 모든 $g$에서 게이지가 $p^{-c}$ 이하이면 "값이 $c$ 이상"이다. $S_\eta$는 정수적 원천 형식의 모듈, $S_{\mathrm{ram},\eta}=S_\eta\cap S_{\mathrm{ram}}$.

**정의 77.3.2 (약한 사슬 데이터)**와 **정리 77.3.4**: [제71장](ch071-the-seesaw-identity.md)의 사슬 데이터 $\Psi$를 "$N$ 밖에서 정수적" 조건으로 약화한 $\Psi'$로 바꿔도 $B_{\vartheta,\Psi}\varphi=R_{\vartheta,\Psi'}\varphi$이다 (원문은 Lean 형식화에서 읽어 온 것). 이를 위해 $\mathrm{gl}(\mathfrak t)=\sum_y\mathrm{pl}(\mathfrak t+\mathfrak g_y)$로 전개하고 ([제76장](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md)), 이동 개수 $N^{f\sum_in_{2i+1}}$ 때문에 계수 크기의 로그가 $f(\sum n_{2i+1})\log N$ 이하로 커진다는 점을 $x^{O(1)}$로 흡수한다.

세 입력이 있다.

- (i) $p\ne N,d$이면 $R_{\vartheta,\Psi'}$가 $S_\eta$를 정수적 형식으로 보낸다 (원문: [GL]에서 읽어 옴).
- (ii) 각 이동 $\mathfrak t$에서 $v_j(\mathfrak t)$가 표준 데이터이고, 각 단계의 값 하한 $\rho_j$가 있으면 $R_{\vartheta,\Psi'}$가 값 $\sum_{j<m}\rho_j$ 이상을 준다.
- (iii) $\chi_K(p)\ne1$이면 단계 한계 $\mathcal D_j(\Phi')$가 있고, $p<x_1$이면 $\mathcal D_j(\Phi')\ge\dfrac{\mathrm{gain}(p)}m-C_p(\Phi')+c_p|\Phi_a\cap\Phi'|\dfrac a{x_1}-O\!\left(\dfrac{faL^2}{mp}\right)$ (제79장 정리 79.3.1과 제80장 정리 80.1.5에서 나옴).

이를 모으면(문제 77.3.2) $p<x_1$, $\chi_K(p)\ne1$일 때 $B_{\vartheta,\Psi}\varphi$의 값은 $\mathrm{gain}(p)-mC_p(\varnothing)-O(faL^2/p)$ 이상이다. 예외적이 아닌 소수에서는 $mC_p(\varnothing)\le L_p$이므로 값 $\ge\mathrm{gain}(p)-O(L_p)$.

### 3.4. 예외적 소수 (77.4)

비분해 소수 $p$에서 각 자리 $\sigma$는 $E$의 소수 $v_\sigma$ ($p$ 위)를 주고, 홀수 $e$에서 $v_{[-p^e]\sigma}=\bar v_\sigma$ (복소켤레). **표시**(mark) $\mathfrak M$은 $\Phi_a$ 자리들이 만드는 소수들의 집합으로 $v\in\mathfrak M\Rightarrow\bar v\notin\mathfrak M$이고, 모든 $\tau\in\Phi_a$에 대해 $v_\tau$ 또는 $\bar v_\tau$를 포함하면 **완전**(full)이라 한다. 완전 표시가 있으면 충돌이 사라진다(문제 77.4.1: $C_p(\Phi_{\mathfrak M})=0$, 이유는 $v_{[-p^e]\sigma}=\bar v_\sigma$ 관계).

예외적 소수에서는 헤케 연산자 $Y_v=p^{a_v}T_v$를 쓴다. 부분모듈 $S'=Y_{\mathfrak M}^mS_\eta+p^{j_p}S_\eta$ ($j_p=\lceil2mfa/p\rceil$) 위에서 $B_{\vartheta,\Psi}$는 값 $\mathrm{gain}(p)-O(L_p)$ 이상(문제 77.4.3, 정리 83.4.1). 여길이는 $p^l$의 약수, $l\ll faD_X/p$ (문제 77.4.5; 정리 84.4.1에서 나오는 부등식 (84.5.1)을 입력으로 쓴다).

#### 3.4.1. 직접 해 보기: 왜 $p^{j_p}\mathcal L$만으로는 부족한가 (원문 문제 77.7.2)

예외적 소수에서 정수 원천이 계수 $D_X>0$인 자유 $\mathbb Z_p$-가군 $\mathcal L$이라 하자. $p^{j_p}\mathcal L$만 쓰면 여길이는

$$[\mathcal L:p^{j_p}\mathcal L]=\bigl|(\mathbb Z/p^{j_p})^{D_X}\bigr|=p^{j_pD_X},\quad\text{즉}\quad\log_p[\mathcal L:p^{j_p}\mathcal L]=j_pD_X.$$

허용 한도는 $L_pD_X$이다. 비율은 $j_p/L_p$이고 $j_p\approx2mfa/p$, $L_p=fL^2\cdot\tfrac ap\cdot m$이거나 $fL^2\cdot\tfrac ap$이다 (예외적이고 $o_p=1$이면 $p\equiv-1\bmod 240$ 이므로 $m\mid p\pm1$ 의 경우다). 원문이 말하는 바는 이 비율이 $\asymp m/L^2$ 이므로 ($m\asymp\sqrt x$, $L^2=o(m)$) 큰 $x$에서 무한대로 간다는 것이다. 그러므로 $p^{j_p}\mathcal L$ 하나로는 허용 여길이를 초과하고, 완전 표시의 상 $Y_{\mathfrak M}^mS_\eta$(여길이가 훨씬 작음)가 필요하다. 이 계산이 "왜 헤케 연산자를 쓰는가"의 답이다.

### 3.5. 레벨 소수와 오차의 합 (77.5)

레벨 소수 $N>x_1$에서는 이득이 0이다. 정리 87.3.1이 $S'=S_N\cap S_\eta$를 주는데, 여길이는 $N^l$ ($l\ll mfbD_X$)의 약수이고 $\varphi\in S_{\mathrm{ram}}\cap S_N$에서 $B_{\vartheta,\Psi}\varphi$의 값이 $-O(mfb)$ 이상이다. 허용 손실:

$$\mathrm{loss}(p)=\begin{cases}CL_p&p<x_1\text{ prime},\ \chi_K(p)\ne1,\\Cmfb&p=N,\\0&\text{otherwise.}\end{cases}$$

(문제 77.5.1) $p\equiv\pm1\pmod m$이면 $p=mc\pm1$ ($1\le c\le p$)이고 $m\le2p/c$. (문제 77.5.2) 이를 이용해 $\mathrm{loss}(p)\log p\ll faL^2\log x_1/c$. (문제 77.5.3) 따라서 모든 유한 집합 $A$에서 $\sum_{p\in A}\mathrm{loss}(p)\log p\ll faL^2(1+\log x_1)^2$. (문제 77.5.4) $faL^2(1+\log x_1)^2=o(U)=o(faL^3)$ — $(\log x_1)^2=o(L)$이기 때문 (제37장). 레벨 소수의 기여 $O(mfb\log N)=O(faL)$도 $o(U)$이다 ($\log N\ll mL$, $m^2\ll x$, $a=xb$).

### 3.6. 정리 (77.6)

네 종류의 소수:

1. $p\ne N$, 분해이거나 $p\ge x_1$: $S_\eta$, $l=0$ (입력 (i), 이득 0).
2. $p<x_1$ 비분해, 예외적이지 않음: $S_\eta$, $l=0$ (입력 (ii),(iii)).
3. $p<x_1$ 예외적: $S'$ (77.4).
4. $p=N$: 77.5의 $S'$.

**정리 77.6.1**은 이 네 경우를 $\mathrm{gain}(p)-\mathrm{loss}(p)$로 정리하고, $\mathrm{err}=\mathrm{loss}$로 두고 $S_{\mathrm{ram},\eta}$에 교차시킨 것이 **정리 77.6.2**이다.

> **정리 77.6.2.** 실수 $\mathrm{err}(p)\ge0$가 있어서, (b) $p\ne N$이고 $\chi_K(p)=1$ 또는 $p\ge x_1$이면 $\mathrm{err}(p)=0$, (c) $\sum_{p\in A}\mathrm{err}(p)\log p=o(U)$ (유한 집합 $A$에 무관), (d) 모든 $p$와 $\eta$에 대해 $l\le\mathrm{err}(p)D_X$인 정수 $l$과 여길이가 $p^l$의 약수인 $S'\subseteq S_{\mathrm{ram},\eta}$가 있어서, $p\nmid\mathrm{Nm}\,Q_\vartheta$인 모든 꼬임과 사슬 데이터, 모든 $\varphi\in S'$에 대해 $B_{\vartheta,\Psi}\varphi$의 값이 $\mathrm{gain}(p)-\mathrm{err}(p)$ 이상.

## 4. 직관과 비유

가계부를 쓴다고 하자. 소수 $p$마다 "수입(gain)"과 "허용 적자(loss)"가 있다. 대부분의 소수($p\ge x_1$ 또는 분해 소수)는 수입도 적자도 0이다. 작은 비분해 소수는 수입이 있고 충돌(이중 계상)로 인한 적자가 허용치 이하다. 몇몇 예외적 소수는 적자가 허용치를 넘어서므로 "계좌 일부(부분모듈 $S'$)"만 쓰는 대신 그 일부의 크기가 소수 $p$의 거듭제곱으로 한정된다는 보증을 받는다. 연말 결산에서 모든 적자의 총합이 전체 수입 규모 $U$의 극히 일부($o(U)$)에 불과함을 보인다.

## 5. 증명 전체에서의 위치

- 정리 77.6.2는 정리 A([제68장](ch068-theorem-a-short-forms.md))의 나누어떨어짐 입력이다. 원문은 "(c), (d)를 [제71장](ch071-the-seesaw-identity.md)의 시소 항등식 등과 합쳐 정규화된 이동 $A_s$의 상 $A_s(S^{\mathrm{int}}_{\mathrm{ram}})$ 위 유한 가족의 지수를 유계로 한다"고 쓴다.
- 크기는 [제88장](ch088-the-size-of-the-composite-lift.md)이 자명한 꼬임에서 한정하고, 정리 A가 둘을 맞세운다.
- 입력의 출처: 한 소수에서의 리프트 한계는 [제79장](ch079-one-lift-at-a-small-non-split-prime.md)과 [제80장](ch080-the-kernel-of-one-lift.md), 개수는 [제78장](ch078-the-count-congruences-directions-and-factorials.md), 예외적 소수는 [제83장](ch083-exceptional-primes-a-full-mark.md), 헤케 연산자의 전사성은 [제84장](ch084-a-hecke-operator-is-nearly-onto.md), 레벨 소수는 [제87장](ch087-the-level-prime-and-the-ramified-forms.md).

## 6. 믿고 쓰는 것

원문 표시 그대로:

- "Read from the proof": 사슬 데이터에서 약한 사슬 데이터로의 전개(정의 77.3.2, 정리 77.3.4)와 입력 (i), (ii).
- 입력 (iii)은 79, 80장에서 개발된다. 다음 정리들은 이 장에서 쓰이고 뒷장에서 증명된다: 정리 83.4.1(완전 표시), 정리 87.3.1(레벨 소수), 부등식 (84.5.1)과 정리 84.4.1(소 약수 정리).
- 문제 77.2.3의 숫자들은 원문이 기계로 확인했다고 한다(해설에서는 재확인하지 않았다).

## 7. 여담

- 원문 Lean 쪽의 이름: 정리 77.6.2는 `New.Data.exists_err_gaugeLe_compositeLift`, 정리 77.6.1은 `New.Data.exists_colengthDvd_gaugeLe_compositeLift`.
- 예외적 소수의 정의에 $o_p$ 홀수 조건이 들어가는 이유는, 충돌이 홀수 $e$에서만 생기고 $o_p\mid e$여야 하므로 $o_p$가 짝수이면 충돌이 아예 없기 때문이다(문제 77.2.1~77.2.2). 구체 예로 $d=138599$에서 소수 13은 $o_{13}=20$이라 충돌이 없다(원문 문제 77.2.3).
