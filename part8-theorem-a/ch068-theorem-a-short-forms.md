# 제68장. 정리 A: 짧은 형식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제67장. 좋은 형식과 목표 공간의 개수](../part7-theorem-b/ch067-good-forms-and-the-count-of-the-target.md) · 다음 장: [제69장. 자유 레벨과 짧은 기저](ch069-free-levels-and-short-bases.md)

| 원제 | Theorem A: short forms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030600--theorem-a-short-forms__workbook.html) |
| 체감 난이도 | ★★★★★ (앞 절의 "정수 격자 장난감"만 고등학생 수준, 정리 A 자체는 매우 두꺼움) |
| 증명에서의 역할 | 증명의 "크기" 쪽 기둥 정리 A. 분기된(ramified) 원천 공간이 정수적이고 짧은 형식들로 생성되고, 평행이동된 상들의 가족의 "지수"가 이동 개수에 비례해 작다 |

## 1. 개요

정리 A는 두 가지를 주장한다. 분기 원천 공간 $S_{\rm ram}$이 **정수적**이면서 **짧은**(제곱 노름이 $\exp(h_{\rm main}-m\,\mathrm{rem}+O(U))$ 이하) 형식들로 펼쳐진다는 것, 그리고 이 형식들을 정규화해서 이동(translate)시킨 상들의 가족에 대해 **지수**(index)가 이동 개수 $|J|$와 차원 $\dim S_{\rm ram}$, 단위 $U$의 곱 $O(|J|\cdot\dim S_{\rm ram}\cdot U)$ 이하라는 것이다. 정규화는 소수 $p$에서의 **나누어떨어짐의 이득**(gain)을 미리 나눠 버리는 것이다.

이 장은 증명이 쓰는 모든 입력(시소 항등식, 크기 상계, 나누어떨어짐 상계)을 하나의 틀로 묶어 정리 A를 조립한다. 먼저 정수 벡터 장난감 모형으로 두 상계를 설명한 뒤 본론으로 간다. 본론의 세부는 다른 장(71, 77, 88, 70장)의 정리를 가져온 것이라 이 해설은 조립 구조를 중심으로 설명한다.

## 2. 배경 지식

### 2.1. 크기 대 나누어떨어짐

0이 아닌 정수가 $D$의 배수이면 절댓값이 $D$ 이상이다(5장). 정리 A는 이 원리를 쓰기 위한 "크기" 쪽 재료다. 형식 $\varphi$의 값이 소수 $p$로 많이 나누어떨어질수록 그 $p$-진 이득을 미리 나눠 줄 수 있고, 남는 짧은 형식의 크기가 정리 C의 그람 행렬식 하한과 맞붙는다.

### 2.2. 국소화 환 $\mathbb Z_{(p)}$

$\mathbb Z_{(p)}$는 분모가 $p$와 서로소인 유리수의 환이다. $v_p$는 $p$-진 부가치로 $v_p(p)=1$, $v_p(0)=+\infty$. $\mathbb Z_{(p)}$ 위의 유한 지수 부분 가군은 자유이고 대각 형태로 만들 수 있다(DVR 위의 가군 구조 정리).

## 3. 상세

### 3.1. $\mathbb Z$ 위의 지수와 여길이 (§68.1)

유한 가족 $y=(y_i)\subset\mathbb Q^n$와 $\mathbb Z_{(p)}$ 위의 정사각 행렬 $u$가 $y$를 **손실 $\delta_p$로 운반한다**는 것은 모든 $\sum_ku_{ik}y_k\in\mathbb Z_{(p)}^n$이고 $v_p(\det u)\le\delta_p$인 것이다. 소수마다 이런 행렬이 있고 $\sum_p\delta_p\log p\le\delta$이면 가족의 **지수**가 $\delta$ 이하이다.

**문제 68.1.1.** 가족 $(1/6)\subset\mathbb Q$를 보자. $1\times1$ 행렬 $u$가 $u/6\in\mathbb Z_{(p)}$로 만들려면 $v_p(u)\ge-v_p(1/6)=v_p(6)$여야 한다. $p=2$에서 $v_2(6)=1$, $p=3$에서 $v_3(6)=1$, 다른 $p$에서는 0이다. 따라서 $\delta_2=\delta_3=1$이 최소이고 $\sum\delta_p\log p=\log2+\log3=\log6$. 더 작은 $\delta$로는 불가능하다.

**문제 68.1.2.** 가족의 지수 $\le\delta$는 $\delta\ge\log[\Lambda_y:\mathbb Z^n]$와 동치이다. $\Lambda_y=\mathbb Z^n+\sum_i\mathbb Zy_i$이다. 예: $y=((\tfrac12,\tfrac12),(0,\tfrac14))\subset\mathbb Q^2$. $\Lambda_y\ni(0,\tfrac14)$이고 $(\tfrac12,\tfrac12)-2(0,\tfrac14)=(\tfrac12,0)$이므로 $\Lambda_y=\mathbb Z(\tfrac12,0)+\mathbb Z(0,\tfrac14)$이고 지수 $2\cdot4=8$이다.

**문제 68.1.3.** 가족을 두 부분 가족으로 나누면 지수는 합 이하(블록 대각 행렬). 예: $(\tfrac12,\tfrac13)\subset\mathbb Q$를 싱글톤으로 나누면 상계 $\log2+\log3=\log6$이고 실제 지수도 $\log6$ ($\mathbb Z+\tfrac12\mathbb Z+\tfrac13\mathbb Z=\tfrac16\mathbb Z$). $(\tfrac12,\tfrac12)$는 상계 $2\log2$이지만 실제 지수는 $\log2$이다. 나눠서 합치면 느슨해질 수 있다는 점이 눈에 띈다.

문제 68.1.4와 68.1.5는 "선형 사상 $A$가 각 소수에서 유한 지수 부분가군을 정수 벡터로 보내면, $A(\mathbb Z^k)$의 유한 가족의 지수는 $\sum_pj_p\log p$ 이하"임을 보인다. 아래 모형의 핵심 도구이다.

### 3.2. 정리 A의 모형 (§68.2)

선형 사상 $B:\mathbb Q^k\to\mathbb Q^n$, 유한 소수 집합 $\Pi_0$, 각 $p\in\Pi_0$에 실수 $\gamma_p$와 지수 $p^{j_p}$인 부분가군 $W_p\subseteq\mathbb Z_{(p)}^k$에서 $v_p(B\varphi)\ge\gamma_p$라 하자. $g_p=\lfloor\gamma_p\rfloor$, $c_B=\prod p^{-g_p}$, $A=c_BB$로 정규화하면 $v_p(A\varphi)\ge\epsilon_p:=\gamma_p-\lfloor\gamma_p\rfloor\in[0,1)$이다(문제 68.2.1). 따라서

- $A(\mathbb Z^k)$의 유한 가족의 지수 $\le\sum_pj_p\log p$,
- $|A\varphi|^2=c_B^2|B\varphi|^2$, $\ \log c_B=-\sum\gamma_p\log p+\sum\epsilon_p\log p$.

**문제 68.2.2 (직접 계산).** $k=n=2$, $\Pi_0=\{2,3\}$, $B(\varphi_1,\varphi_2)=(4\varphi_1+6\varphi_2,\ 12\varphi_2)$.

$\gamma_2=1$, $W_2=\mathbb Z_{(2)}^2$이면 $v_2(4\varphi_1+6\varphi_2)\ge1$, $v_2(12\varphi_2)\ge2\ge1$. $\gamma_3=1$, $W_3=\{3\mid\varphi_1\}$이면 $v_3(4\varphi_1+6\varphi_2)\ge1$, $v_3(12\varphi_2)\ge1$. 그러면 $c_B=2^{-1}3^{-1}=1/6$이고

$$Ae_1=\tfrac16(4,0)=(\tfrac23,0),\qquad Ae_2=\tfrac16(6,12)=(1,2).$$

$|Ae_1|^2=4/9$, $|Ae_2|^2=1+4=5$ ✓. 이 가족의 지수는 $\Lambda=\mathbb Z^2+\mathbb Z(\tfrac23,0)+\mathbb Z(1,2)$에서 $(1,2)\in\mathbb Z^2$이므로 $\mathbb Z^2+\mathbb Z(\tfrac23,0)=\mathbb Z(\tfrac13,0)\oplus\mathbb Z(0,1)$이고 지수 3, 곧 $\log3$이다. 이득을 미리 나누면 벡터가 짧아지지만(나누는 쪽), 그 대신 가족이 정수가 아니게 되어 "지수"라는 비용이 생긴다. 이 균형이 정리 A의 구조이다.

문제 68.2.3은 $\{0,\pm1\}$ 좌표의 정수 벡터들이 $\mathbb C^k$를 생성하고, 서로 교환하는 등장사상 $T_i$들에 대해 $\prod(1-T_i)$의 상이 제곱 노름 $4^fk$ 이하인 정수 벡터로 생성된다는 것이다. 이것이 3.3의 문제 68.3.1-68.3.2의 장난감 버전이다.

### 3.3. 정리 A (§68.3)

**이득 함수.** 소수 $p<x_1$이고 $\chi_K(p)\ne1$인 $p$들의 집합 $\Pi$에 대해

$$s_p(y,\tau)=c_p\sum_{e\in I_p}\Bigl(\frac y{p^e}-\kappa([-p^e]\tau)\Bigr)_+,\qquad\mathrm{gain}(p)=m\Bigl(\sum_{\tau\in\Phi_a}s_p(a,\tau)+k\sum_{\tau\in\Phi}s_p(\kappa(\tau),\tau)\Bigr)$$

이고 $\Sigma=\sum_{p\in\Pi}\mathrm{gain}(p)\log p$이다. 이 같은 이득이 크기와 나누어떨어짐 입력에 동시에 들어간다. 여기서 $I_p$는 $p=d$면 모든 양의 정수, $\chi_K(p)=-1$이면 양의 홀수, 아니면 공집합이다. 즉 불활성 소수가 이득의 원천이다(2장, 13장의 아이디어).

**짧은 형식.** $Z>0$에 대해 $\varphi$가 $Z$-short라 함은 모든 $\eta:\mathbb C\to\mathbb C_p$에서 정수적이고 모든 $\sigma\in\mathrm{Aut}(\mathbb C)$, $g$에 대해 $|\sigma\varphi(g)|^2\le Z$인 것이다.

**입력 세 가지**(원문에서 다른 장의 정리):
1. 시소 항등식(정리 71.4.1, [제71장](ch071-the-seesaw-identity.md)): 모든 꼬임 $\vartheta$마다 연쇄 자료 $\Psi$가 있어 $\Theta_\vartheta(\mathcal P\varphi)=c_{\rm ss}B_{\vartheta,\Psi}\varphi$ ($\varphi\in S_{\rm ram}$).
2. 크기 상계(정리 88.3.6): $|\sigma\varphi|^2\le e^c$이면 $|\sigma(B_{1,\Psi}\varphi)|^2\le\exp(c+h_{\rm main}-m\,\mathrm{rem}+2\Sigma+O(fa\log b))$.
3. 나누어떨어짐 상계(정리 77.6.2): $B_{\vartheta,\Psi}\varphi$의 $p$-진 부가치가 $\mathrm{gain}(p)-\mathrm{err}(p)$ 이상, 오차 $\sum\mathrm{err}(p)\log p=o(U)$.

**정규화된 이동.** 정의 68.3.1:

$$A_s\varphi=c_B\,c_{\rm ss}^{-1}\,|\bar G|\,\rho(e_0)\rho(s)\,\mathcal P\varphi,\qquad c_B=\prod_{p\in\Pi\cup\{N\}}p^{-g_p},\ g_p=\lfloor\mathrm{gain}(p)-\mathrm{err}(p)\rfloor.$$

문제 68.2.1의 로그 항등식에 의해

$$2\log c_B+2\Sigma=2\sum_{p}(\mathrm{err}(p)+\epsilon_p)\log p,\qquad0\le\epsilon_p<1.$$

즉 정규화로 이득 $\Sigma$가 정확히 상쇄되고 남는 것은 오차와 반올림 $\epsilon_p$뿐이다. 문제 68.3.3은 $\sum_{p\in\Pi\cup\{N\}}\log p=o(b)$, $b=o(U)$이므로 이 잔여가 $o(U)$ 크기임을 말한다.

**짧은 형식 생성(문제 68.3.1-68.3.2).** $w\mid\pi_N$일 때 $(T_w\varphi)(g)=\varphi(gz_w)$로 정의하면 $\varphi$가 $Z$-short이면 $(1-T_w)\varphi$는 $4Z$-short이다. 삼각부등식 $|a-b|^2\le(|a|+|b|)^2\le4\max(|a|^2,|b|^2)$로 따른다. $f$개의 $w$에 대해 곱하면 $e^c$-short가 $\exp(c+O(f))$-short로 간다. 69장 정리 69.3.6(b)가 $S$를 $\exp(O(fa\log x))$-short 형식으로 생성하고, $\prod_w(1-T_w)S=S_{\rm ram}$(문제 71.5.3)이므로 $S_{\rm ram}$이 $\exp(o(U))$-short 형식으로 생성된다.

**정리 68.3.2 (정리 A).**

(a) $S_{\rm ram}$은 $S^{\rm int}_{\rm ram}$의 형식들로 생성되며 모든 $s\in\bar G$, $\sigma\in\mathrm{Aut}(\mathbb C)$에 대해
$$\|\Theta_1A_s\varphi\|_\sigma^2\le\exp\bigl(h_{\rm main}-m\,\mathrm{rem}+O(U)\bigr),$$
상수는 모든 형식에 대해 공통이다.

(b) 유한 $J\subseteq\bar G$에 대해 $\bigcup_{s\in J}A_s(S^{\rm int}_{\rm ram})$의 모든 유한 가족의 지수는 $O(|J|\cdot\dim S_{\rm ram}\cdot U)$.

(a)의 증명: 문제 68.3.4에서 $e^c$-short $\varphi$에 대해 $\|\Theta_1A_s\varphi\|_\sigma^2\le\exp(c+h_{\rm main}-m\,\mathrm{rem}+o(U))$를 보이는데, $c_B^2$이 이득을 상쇄하고(위 로그 항등식), 좋은 부분 사영 $|\bar G|\rho(e_0)\rho(s)$가 정수성을 보존하며 로그 제곱 노름에 $o(U)$만 더한다(정리 70.2.2, [제70장](ch070-the-good-part-and-the-ramified-forms.md)). 거기에 $c=o(U)$ (짧은 형식 생성)를 넣으면 된다.

(b)의 증명: 각 소수 $p$와 $\iota$마다 정리 77.6.2(d)가 부분 가군 $S'_{p,\eta}$와 $j_{p,\eta}\le D_X\mathrm{err}(p)$인 지수를 준다(문제 68.3.6, 68.3.7). 모형 68.1.5와 같은 논법으로 $s$ 하나당 지수가 $D_X\sum_p\mathrm{err}(p)\log p=o(\dim S_{\rm ram}\,U)$이고($\dim S_{\rm ram}\sim D_X$, 문제 68.3.5), 문제 68.1.3의 블록 대각 구성으로 $|J|$개의 이동을 합친다.

## 4. 직관과 비유

시골 창고에서 쌀자루(형식)에 번호표를 붙이는 것을 상상하자. 자루마다 "포장 안에 이미 $p$번 상자가 들어 있다"(이득, 나누어떨어짐)는 표시가 있다. 미리 상자를 꺼내 버리면(정규화) 자루가 가벼워지는데(크기 감소), 대신 자루가 규격에서 벗어나 규격에 맞추는 비용(지수)이 든다. 정리 A는 "가벼워진 만큼이 정확히 이득이고(크기), 규격 비용은 이동 수에 비례해 작다"는 회계 장부이다.

## 5. 증명 전체에서의 위치

- 정리 A는 주 부등식을 이루는 세 정리 중 "크기" 쪽이다. 원문 목록에 따라 [제70장](ch070-the-good-part-and-the-ramified-forms.md), 42장(문제 42.3.1), 43장, 85장, 개요에서 쓰인다.
- 입력: [제69장](ch069-free-levels-and-short-bases.md)(짧은 기저 정리 69.3.6), [제71장](ch071-the-seesaw-identity.md)(시소), 77장(나누어떨어짐), 88장(크기), 70장(좋은 부분).
- 정리 B([제67장](../part7-theorem-b/ch067-good-forms-and-the-count-of-the-target.md))와 합쳐 정리 C의 그람 행렬식 하한과 비교된다.

## 6. 믿고 쓰는 것

- 시소 항등식, 나누어떨어짐 오차 $\mathrm{err}(p)$, 크기 상계는 각각 71, 77, 88장의 결과를 인용한다. 이 장에서는 증명하지 않는다.
- DVR 위 가군 구조 정리는 [La] (Lang, Algebra)의 고전이다.
- Lean 형식화로 `span_short_integralRamified_eq_top`, `indexLe_normalizedPoincare` 등과 대응한다고 원문이 밝힌다.

## 7. 여담

- 문제 68.1.3의 예 $(\tfrac12,\tfrac12)$처럼 "가족을 쪼개 합치면 지수의 상계가 실제보다 커진다"는 점은 증명이 일부러 느슨한 상계를 택해도 손해가 작음을 보여 준다. 정리 A(b)의 $O(|J|\cdots)$ 상계가 바로 그런 쪼갬을 쓴다.
