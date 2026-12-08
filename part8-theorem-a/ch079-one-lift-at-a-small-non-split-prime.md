# 제79장. 작은 비분해 소수에서의 리프트 한 번

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제78장. 개수 세기: 합동, 방향, 계승](ch078-the-count-congruences-directions-and-factorials.md) · 다음 장: [제80장. 리프트 하나의 핵](ch080-the-kernel-of-one-lift.md)

| 원제 | One lift at a small non-split prime |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050200--one-lift-at-a-small-non-split-prime__workbook.html) |
| 체감 난이도 | ★★★☆☆ (장난감 모델 $(\mathbb Z/40)^\times$의 계산은 고교 수준으로 따라가기 쉽다. 일반 정리는 부등식 정리) |
| 증명에서의 역할 | 한 리프트의 "단계 한계" $\mathcal D_j(\Phi')$가 소수 하나의 평균 이득 $\mathrm{gain}(p)/m$에서 충돌합 등을 뺀 값 이상임을 보인다 (정리 79.3.1) |

## 1. 개요

[제77장](ch077-divisibility-of-the-composite-lift.md)은 소수 $p<x_1$, $\chi_K(p)\ne1$에서 합성 리프트의 값이 $\mathrm{gain}(p)$에 가깝다고 주장했고, 그 입력 (iii)이 "리프트 한 번의 단계 한계가 이득의 평균 $\mathrm{gain}(p)/m$보다 충돌합만큼 작을 뿐이다"였다. 이 장이 그 입력(정리 79.3.1)을 증명한다.

작업은 두 부분이다. (1) **단계 한계** $\mathcal D_j(\Phi')$를 정의한다(정의 79.1.1). 그것은 [제78장](ch078-the-count-congruences-directions-and-factorials.md)의 예측된 나누어떨어짐 $\mathcal D(\beta)$를 열 몇 개를 지운 도형 $\beta\smallsetminus\Phi'$에서 계산하고, 지운 상자마다 신용 $\gamma_p$를 되돌려 주며, 로그 오차를 뺀 것이다. (2) 이를 이득과 비교하는 부등식을 증명한다. 원문은 이를 $\Phi=(\mathbb Z/40)^\times$의 장난감 모델에서 먼저 구체적 숫자로 해 보고(79.2), 실제 데이터에 대해 같은 논증을 되풀이한다(79.3).

## 2. 배경 지식

- 도형 $\beta$, 열의 높이 1 개수 $\beta_1$, 그 밖의 열의 개수 $\beta_{>1}$, 상자 수 $|\beta|$, 지움 $\beta\smallsetminus\Phi'$ ([제78장](ch078-the-count-congruences-directions-and-factorials.md)).
- 이득 $\mathrm{gain}(p)=m\Bigl(\sum_{\tau\in\Phi_a}s_{\mathrm{fin},p}(a,\tau)+k\sum_{\tau\in\Phi}s_{\mathrm{fin},p}(\kappa(\tau),\tau)\Bigr)$, 충돌 $(\tau,e)$ ($\tau$와 $\tau_e=[-p^e]\tau$ 둘 다 $\Phi_a\smallsetminus\Phi'$)과 충돌합 $C_p(\Phi')=\sum a/p^e$ ([제77장](ch077-divisibility-of-the-composite-lift.md)).
- 양의 부분 $z_+=\max(z,0)$.
- 데이터의 도형 (제39장): $a$-자리($\Phi_a$)에서는 높이 1 열이 $a$개, 그 밖에는 $\kappa_1(\tau)-\lfloor(k'+t+1)/2\rfloor$ 등의 개수. 정확한 식은 원문 79.1을 참조.

## 3. 상세

### 3.1. 단계 한계 (79.1)

**정의 79.1.1**. $\chi_K(p)\ne1$, $j\ge0$, $\Phi'\subseteq\Phi$일 때

$$\mathcal D_j(\Phi'):=\mathcal D(\beta\smallsetminus\Phi')+\gamma_p\bigl(|\beta|-|\beta\smallsetminus\Phi'|\bigr)-fn_{j+1}^3\bigl(1+\log_p\max(|\beta|,1)\bigr).$$

세 항: 지운 도형의 예측 나누어떨어짐, 지운 상자마다 돌려받는 신용 $\gamma_p$, 그리고 **원래의** 상자 수에 대한 로그 계산 비용. 원문의 말: "지운 뒤 예측을 계산하고, 지운 상자마다 신용을 주고, 원래 상자 수에 기반한 로그 항을 뺀다."

(문제 79.1.1) 데이터의 도형은 $\beta_1(\tau)=a\mathbf 1_{\Phi_a}(\tau)$이고 $\beta_{>1}(\tau)\le\kappa(\tau)+\varepsilon$, $k\kappa(\tau)\le\|\beta\|_{>1}(\tau)\le k\kappa(\tau)+\varepsilon$ ($\varepsilon=x^{O(1)}$). 즉 긴 열들의 개수와 상자 수는 $\kappa$로 가깝게 근사되고, 오차는 $x$의 다항식 크기다.

### 3.2. 모델 $(\mathbb Z/40)^\times$ (79.2)

모델: $\Phi=(\mathbb Z/40)^\times$, $q_0=8$, $\Phi_a=\{\tau\equiv1\bmod8\}$, $\Phi_b=\{7\}$, $x=6$, $b=343$, $a=xb=2058$, $x_1=49$, $k=2$, $\kappa=b$ ($\Phi_b$ 위), 그 밖에서는 $\kappa=a/x_1=42$. 소수 3과 7을 비분해로 다룬다 ($c_p=1$, $I_p$는 홀수 $e$, $\gamma_p=p/(p^2-1)$). 원문은 "이 숫자들은 실제 데이터가 아니고($18480\nmid8$), 모델은 장부 정리만 남긴다"고 명시한다.

#### 3.2.1. 직접 해 보기 1: 충돌이 있는가 (원문 문제 79.2.1)

$\Phi_a$는 40과 서로소이면서 $8$로 나눈 나머지가 1인 수: $1,9,17,33$ (네 개; $25$는 5와 만나서 제외). 이제 충돌 판정을 하자.

- $p=3$: $-3\equiv5\pmod8$이고 $5^2=25\equiv1$이므로 위수 2. 홀수 $e$에서 $[-3^e]\equiv5\pmod8$이어서 $\tau\equiv1$이면 $[-3^e]\tau\equiv5\not\equiv1\pmod8$. 따라서 $\tau_e\notin\Phi_a$이고 충돌이 없다.
- $p=7$: $-7\equiv33\pmod{40}$. $33^2=1089=27\cdot40+9\Rightarrow9$, $33^3=9\cdot33=297=7\cdot40+17\Rightarrow17$, $33^4=17\cdot33=561=14\cdot40+1\Rightarrow1$. 즉 $33$의 거듭제곱은 $\{1,33,9,17\}=\Phi_a$ 전체이다. 홀수 $e$에서 $[-7^e]=33^e$는 $\Phi_a$ 안에 있으므로 $\tau\in\Phi_a$이면 $\tau_e\in\Phi_a$ (군이 닫혀 있음). 모든 $(\tau,e)$ ($\tau\in\Phi_a$, $e$ 홀수)가 충돌이다.

#### 3.2.2. 직접 해 보기 2: 충돌합 (원문 문제 79.2.2)

$p=7$에서 $C_7(\varnothing)=\sum_{\tau\in\Phi_a}\sum_{e\ \mathrm{odd}}a/7^e=4\cdot2058\cdot\dfrac{7^{-1}}{1-7^{-2}}=4\cdot2058\cdot\dfrac7{48}=\dfrac{4\cdot14406}{48}=\dfrac{57624}{48}=1200.5=\dfrac{2401}2$. 원문과 일치한다 (등비급수의 합 $\sum_{e\ \mathrm{odd}}x^e=x/(1-x^2)$, $x=1/7$). 또 $\Phi'=\{1,9\}$이면 $\Phi_a\smallsetminus\Phi'=\{17,33\}$이고 $33$을 곱하면 $17\to17\cdot33=561\equiv1$, $33\to9$로 $\Phi'$ 안으로 들어가므로 홀수 $e$에서 짝이 $\Phi_a\smallsetminus\Phi'$ 안에 남지 않아 $C_7(\{1,9\})=0$. 이 계산은 "충돌합이 큰 소수에서 $\Phi'$을 적절히 고르면 충돌합이 0이 된다"는 예외적 소수 처리(제77장, 제83장)의 모형이다.

원문은 이득의 값도 준다: $\mathrm{gain}(3)/m=25718/9$, $\mathrm{gain}(7)/m=1022$ (원문 79.2.2).

#### 3.2.3. 세 가지 비교 보조정리

$\beta$는 $\beta_1=a\mathbf 1_{\Phi_a}$이고 $\beta_{>1}\le\kappa+\varepsilon$, $k\kappa\le\|\beta\|_{>1}\le k\kappa+\varepsilon$인 임의 도형.

- (문제 79.2.3) $(\|\beta\|_{>1}(\tau)/p^e-\|\beta\|_{>1}(\tau_e))_+\ge k(\kappa(\tau)/p^e-\kappa(\tau_e))_+-\varepsilon$. 이유: $(y-z)_+$가 $y$에 대해 증가, $z$에 대해 감소하는 함수이기 때문 (원문 힌트).
- (문제 79.2.4) $\tau\in\Phi_a\smallsetminus\Phi'$, $e\in I_p$에서 $\tau_e\notin\Phi_a\smallsetminus\Phi'$이면 $\mathcal D(\beta\smallsetminus\Phi')$의 첫 양의 부분이 $(a/p^e-\kappa(\tau_e))_+-\varepsilon$ 이상이고, 충돌이면 0이며 이는 $(a/p^e-\kappa(\tau_e))_+-a/p^e$ 이상. 즉 충돌이 있으면 정확히 $a/p^e$만큼 손해이다 (이것이 충돌합 $C_p$의 정의의 이유).
- (문제 79.2.5) $1\in I_p$, $p<x_1$, $\kappa\ge a/x_1$이면 $\gamma_pa\ge c_p\sum_{e\in I_p}(a/p^e-\kappa(\tau_e))_++c_pa/x_1$.

이 셋을 모으면 (문제 79.2.6) 모델에서 $p\in\{3,7\}$, 모든 $\Phi'$에 대해

$$\mathcal D(\beta\smallsetminus\Phi')+\gamma_pa|\Phi_a\cap\Phi'|\ge\frac{\mathrm{gain}(p)}m-C_p(\Phi')+|\Phi_a\cap\Phi'|\frac a{x_1}-\gamma_p\sum_{\tau\in\Phi}\kappa(\tau).$$

(문제 79.2.7) 원문의 숫자: $p=3$, $\Phi'=\varnothing$에서 양변이 모두 $179473/72$. $p=7$에서는 $\Phi'=\varnothing$이면 좌변 $-6139/48$, 우변 $-15379/48$; $\Phi'=\{1,9\}$이면 좌변 $46865/48$, 우변 $46277/48$이고 여유(slack)가 $49/4$. 즉 충돌합이 큰 $p=7$에서는 $\Phi'=\varnothing$이면 이득이 음수가 되지만 $\Phi'=\{1,9\}$를 지우면 양수로 뒤바뀐다. 두 지점이 모두 부등식을 만족한다.

### 3.3. 데이터 (79.3)

데이터에서 $p<x_1$, $\chi_K(p)\ne1$에 대해:

- (문제 79.3.1) $p^e\ge x_1$이면 이득의 두 양의 부분이 모두 0이고 오차 항들 $\varepsilon\lceil\log_px_1\rceil+\gamma_p\beta_{>1}(\tau)+n_{j+1}^3(1+\log_p\max(|\beta|,1))$이 $\ll b/p$.
- (문제 79.3.2) $p=d$일 때 $\tau$와 $\tau_0=[-1]\tau$가 둘 다 $\Phi_a$이거나 둘 다 $\Phi_b$일 수 없다 ($\Phi_b$는 $-1$ 류). 따라서 보정 $\tfrac12\sum\mathrm{rc}(\tau)\ll fb/d$.
- (문제 79.3.3) 모든 $\Phi'$에서 $\mathcal D_j(\Phi')\ge\dfrac{\mathrm{gain}(p)}m-C_p(\Phi')+c_p|\Phi_a\cap\Phi'|\dfrac a{x_1}-O(fb/p)$.

$mb=o(a)$이고 $\log b\to\infty$이므로 손실 $O(fb/p)$는 $o(fa(\log b)^2/(mp))$이다.

> **정리 79.3.1.** $x\ggg1$이고 $p<x_1$, $\chi_K(p)\ne1$이면 모든 $0\le j<m$과 $\Phi'\subseteq\Phi$에 대해
> $$\mathcal D_j(\Phi')\ \ge\ \frac{\mathrm{gain}(p)}m-C_p(\Phi')+c_p\,|\Phi_a\cap\Phi'|\,\frac a{x_1}-O\!\left(\frac{fa(\log b)^2}{mp}\right).$$

이 부등식이 [제77장](ch077-divisibility-of-the-composite-lift.md)의 입력 (iii)이다.

### 3.4. 충돌합의 크기 (79.4)

[제77장](ch077-divisibility-of-the-composite-lift.md) 문제 77.4.2는 거친 한계 $mC_p(\varnothing)\le j_p=\lceil2mfa/p\rceil$를 썼다.

#### 3.4.1. 직접 해 보기: 둘째 모델 (원문 문제 79.4.1)

$\Phi=(\mathbb Z/4)^\times=\{1,3\}$, 두 자리 모두 $a$-자리, $a=24$, $p=5$ (비분해로 취급). $-5^e\equiv-1\equiv3\pmod4$이므로 홀수 $e$에서 $[-5^e]$는 두 자리를 맞바꾼다. 모든 $(\tau,e)$ ($\tau$ 2개, $e$ 홀수)가 충돌이므로

$$C_5(\varnothing)=2\sum_{e\ \mathrm{odd}}\frac{24}{5^e}=2\cdot24\cdot\frac{1/5}{1-1/25}=48\cdot\frac5{24}=10.$$

$f=2$, $m=8$이면 $mC_5(\varnothing)=80$이고 $j_5=\lceil2\cdot8\cdot2\cdot24/5\rceil=\lceil153.6\rceil=154$. $80\le154$로 성립한다. 원문의 "10, 80, 154"와 일치한다.

## 4. 직관과 비유

한 번의 리프트는 "한 달치 월급"이고, 이득 $\mathrm{gain}(p)/m$은 평균 월급이다. 단계 한계 $\mathcal D_j(\Phi')$는 그 월급에서 (i) 충돌(이중 계상)로 잃는 몫, (ii) 로그 크기의 수수료를 뺀 "실수령액"이다. 장난감 모델은 3과 7이라는 두 가게에서 실제로 영수증을 합쳐 보며 "실수령액이 평균 월급에서 충돌비를 뺀 것 이상"임을 숫자로 보이는 것이다. 충돌이 심한 7번 가게에서는 일부 직원(자리 $1,9$)을 명단에서 지우면(지움 $\Phi'$) 충돌이 사라지고 오히려 이득이 커진다.

## 5. 증명 전체에서의 위치

- 정리 79.3.1은 [제77장](ch077-divisibility-of-the-composite-lift.md)의 입력 (iii)로, 정리 77.6.2(나누어떨어짐 정리)의 소수 $p<x_1$ 분해/비분해 구분 증명에 쓰인다.
- 한 리프트의 게이지 한계(정리 80.1.5, [제80장](ch080-the-kernel-of-one-lift.md))와 함께 쓰여 $\mathcal D_j(\varnothing)\ge\mathrm{gain}(p)/m-\ldots$를 준다. 예외적 소수에서는 [제83장](ch083-exceptional-primes-a-full-mark.md) (문제 83.5.1)이 이를 $\Phi'$이 있는 형태로 다시 인용한다.
- 정의 79.1.1의 $\mathcal D_j$ 자체가 제78장의 개수 세기(정리 78.3.3)에서 나온 값이다.

## 6. 믿고 쓰는 것

이 장에는 새로 가져오는 블랙박스는 없다. 단 입력들은 앞 장에 의존한다. 정리 78.3.3 (또는 17.5.1)의 제트 하한, 데이터의 도형(정의 39.3.1)과 매개변수 부등식(문제 37.3.1, 37.4.1). 모델의 숫자는 원문이 계산한 값을 따른다.

## 7. 여담

- 원문 Lean 쪽: 단계 한계는 `Data.divisibilityBound`, 정리 79.3.1은 `Data.le_divisibilityBound` (`JetExponent.lean`).
- 모델에서 $(\mathbb Z/40)^\times$를 고른 이유는 $\mathbb Z/8$의 $1$ 류 ($\Phi_a$)와 $-1$ 류에 해당하는 자리를 같이 담으면서 7과 3의 곱셈 구조가 작게 나오는 가장 단순한 선택이라고 보인다. 원문이 이유를 직접 설명하지는 않는다.
