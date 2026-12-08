# 제55장. 한 위치에서의 푸리에 이득과 깊이 이득

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제54장. 한 틀·두 틀 모멘트](ch054-one-and-two-frame-moments.md) · 다음 장: [제56장. 껍질 합과 머리 가중치](ch056-shell-sums-and-head-weights.md)

| 원제 | Fourier and depth gains at one position |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030250--gains-and-shells__workbook.html) |
| 체감 난이도 | ★★★★★ |
| 증명에서의 역할 | 위치 $\gamma$를 고정했을 때 54장의 점별 추정 (54.1.5)에 들어가는 이득 인자 $E$를 세 가지(깊이, 공통 성분 파동, 역성분 주파수)로 공급한다 |

## 1. 개요

[제54장](ch054-one-and-two-frame-moments.md)의 정리 54.1.1은 "점별 추정 (54.1.5) $F(\gamma)\le E\,\Lambda^{C_{\rm pt}n^3}L_j(p)\sqrt{\mathcal{B}_0^1(\gamma)\mathcal{B}_j^{\Delta_j}(\gamma)}$ 이 성립하면 적분도 통제된다"고 말했다. 그러나 $E=1$이면 이득이 없다. 이 장은 $E$를 실제로 작게 만들 수 있는 세 경우를 보인다. 원문 제목대로 "**두 이득의 원천**", 곧 깊이가 크다는 사실과 덧셈 주파수(푸리에)가 크다는 사실이다.

- 명제 55.1.1(깊이 이득): $E=\mathcal{V}$ 이고, 모든 활성점에서 어떤 깊이가 $\epsilon^{-1}$ 이상이면 $E=\mathcal{V}\epsilon^{s_{\rm dep}/2}$ (빈 머리에서는 $\mathcal{V}\epsilon^{s_{\rm dep}}$).
- 명제 55.1.2(공통 성분 파동): 꼬임 $\omega=\psi(lZ_j)$에 대해 $E=\mathcal{K}(\eta)$.
- 명제 55.1.3(역성분 주파수): $l=g_*^{-1}(p[i]^{-1}-q[i]^{-1})$가 가역이면 꼬임 없는 $F_1$에서 $E=\mathcal{K}(l)$.

## 2. 배경 지식

### 2.1. $\mathcal{V}$와 $\epsilon$

$\mathcal{V}\ge1$은 한 피벗에서 "가까운 집합에 도달하는" 질량의 상한이다. $\epsilon\in(0,1]$는 깊이가 얼마나 깊어야 이득이 나는지의 문턱이다. 깊이가 $\epsilon^{-1}$ 이상이라는 것은 [제53장](ch053-depth-and-two-frames.md)의 안정 상 부피가 $\epsilon$ 이하라는 뜻이다.

### 2.2. 푸리에 인자 $\mathcal{K}(l)$

원문은 스칼라 하르 배율 $\operatorname{mod}_A(l)$을 무한 자리에서 $|l|^2$, 유한 자리에서 $[O:lO]^{-1}$로 두고, 플랑슈렐 상수 $c_\psi$는 각각 $\pi^2$, $1$이라 한다. 푸리에 인자는

$$\mathcal{K}(l)=\left(\frac{c_\psi}{\operatorname{mod}_A(l)}\right)^{s_{\rm free}/2},\qquad l\in A^\times.$$

여기서 $s_{\rm free}$는 정리 51.1.1의 자유 푸리에 좌표 개수이다. 이를테면 무한 자리에서 $\mathcal{K}(l)=(\pi^2/|l|^2)^{s_{\rm free}/2}=(\pi/|l|)^{s_{\rm free}}$이므로, $|l|$이 $\pi$보다 훨씬 크면 인자가 매우 작아진다. 고등학교의 "주파수가 높은 파동은 적분하면 상쇄된다"는 감각이다.

## 3. 상세

### 3.1. 깊이 이득 (명제 55.1.1)

첫 번째 줄(이득 없음, $E=\mathcal{V}$)은 (54.1.4)와 문제 54.1.2에서 곧바로 나온다. 깊이 가정이 있을 때의 구조는 이렇다.

1. 첫 피벗을 따라가다가 처음으로 $\operatorname{depth}_a\ge\epsilon^{-1}$인 층 $a$에서 **멈춘다**. 그러면 $P_1(g)$는 "층 $a$에서 처음 멈춘 경로들 위의 $|C_{a+1}^1|$ 적분"의 합으로 쓰인다(문제 52.1.4의 분해 사용).
2. 정지합의 점화식으로 $\sum_a\int_{\text{첫 정지}}\mathfrak{t}_a|C_{a+1}^1|^2\le B_j^1(g)$.
3. 가중 코시–슈바르츠: 멈춘 층에서 $\mathfrak{t}_a\ge\epsilon^{-s_{\rm dep}}$, 즉 역가중치 $U_a\le\epsilon^{s_{\rm dep}}$이므로

$$P_1(g)^2\le\epsilon^{s_{\rm dep}}\Lambda^{O(n^2)}B_j^1(g)U_j(g).$$

4. 이를 둘째 피벗 추정과 곱해 제곱근을 취하면 $E=\mathcal{V}\epsilon^{s_{\rm dep}/2}$. 빈 머리($j=0$)에서는 $\mu_0=\delta_1$이어서 두 피벗이 같은 멈춘 경로로 처리되어 지수가 두 배, $E=\mathcal{V}\epsilon^{s_{\rm dep}}$이다.

가장 쉬운 사슬 계산을 직접 해 보자. 제곱근 하나가 지수를 반으로 가르는 이유는 단순하다. $P_1^2\le X$이고 $P_2^2\le Y$이면 $P_1P_2\le\sqrt{XY}$인데, $X$에만 $\epsilon^{s}$가 붙으면 $\sqrt{\epsilon^{s}}=\epsilon^{s/2}$이다. 빈 머리에서는 두 피벗이 같은 것이어서 $X$와 $Y$ 모두에 $\epsilon^{s}$가 붙고 $\sqrt{\epsilon^s\epsilon^s}=\epsilon^s$이다.

### 3.2. 궤도 이동 한계(정의 55.1.1)와 공통 성분 파동 (명제 55.1.2)

가정으로 두는 정의 55.1.1: $g$와 $\mathfrak{w}_j(p)^{-1}g$가 가까우면, $G^{(j)}$의 원소 $t_0$가 있어서 두 행렬을 크기 $60n^2$, $99n^2$로 만들고, $t_0\sigma^{-1}v_{j+1}$의 크기가 $m+6$ 이내이다.

꼬임 $\omega=\psi(lZ_j)$일 때 두 피벗은 각각 "역궤도 벡터의 함수"이고(명제 52.1.2), 짝짓기 $Z_j(\sigma\xi^{-1})=h(\xi^{-1}v_{j+1},\sigma^{-1}v_{j+1})$는 두 지지집합 위에서 $R_{200n^2}$ 안에 있다. $\psi(lc)=\psi(\eta c)$($R_{200n^2}$ 위)인 가역 $\eta$로 $l$을 바꾼 뒤, 정리 51.2.1(궤도 푸리에 추정)을 쓰면 $E=\mathcal{K}(\eta)$를 얻는다. 힌트의 요약: "이중적분을 한 피벗과 다른 피벗의 푸리에 변환의 짝짓기로 본다."

### 3.3. 역성분 주파수 (명제 55.1.3, 문제 55.1.3~55.1.6)

길이 $j=i+1$인 머리에서 $p[i]^{-1}-q[i]^{-1}$가 가역이면 새 주파수 $l=g_*^{-1}(p[i]^{-1}-q[i]^{-1})$가 생긴다. 원문 문제 55.1.3의 핵심 계산은 좌표 $u=n_i(\eta_u,\beta_u)$에서의 작용이다.

$$uv=v,\quad ux_0=x_0-h(x_0,\eta_u)v,\quad uv'=v'+\eta_u+(\beta_u-h(\eta_u,\eta_u)/2)v.$$

여기서 $\sigma n_0\sigma^{-1}v_{i+2}$의 $v$ 계수가 $-h(y,\eta_0)$이고 $h(y,y')=-p[i]\,h(y,\eta_0)$이다($y=\sigma^{-1}v_{i+2}$). 따라서 위상은 기울어진 변수 $\beta_0$에 의존하지 않고, 두 슬롯에서 문자를 적용하면

$$C_{i+2}^{\Delta_j}\text{의 평균이 } \int\psi(l\,h(y,y'))\,C_{i+2}^{\Delta_j}(\sigma g,\sigma g')\,d\theta_{i+1}(\sigma)$$

꼴이 된다. 둘째 문자의 계수가 $p[i]/q[i]$ 배인 것이 $l$을 만든다(힌트).

문제 55.1.4~5는 "중심 단면(centered section)"을 통해 $\nu_i$ 위의 적분을 벡터 하르 측도 위의 적분으로 바꾸고 (55.1.1)

$$\int_S|C_j^{\Delta_j}(ug,ug\gamma)|^2\,d\nu_i(u)\le\Lambda^{O(n^3)}\mathfrak{m}_i(p[i])^{-1}\mathcal{K}(l)^2B_j^{\Delta_j}(g)U_j(g)$$

를 얻는다. 그 안에서 문제 55.1.4의 아핀 변환 계산, 곧 $\zeta(u)=\bar{p}[i]t_c(\eta_c-\eta_u)$가 $d\eta_u$를 $\operatorname{mod}_A(p[i])^{-d_i}\,d\zeta$로 보내고, 기울어진 변수 질량이 $\operatorname{mod}_A(p[i])^{-1/2}\Lambda^{1000n^2+3}$ 이하라는 것을 곱해서 $\mathfrak{m}_i(p[i])^{-1}$ ($=\operatorname{mod}_A(p[i])^{-(d_i+1/2)}$)이 나오는 부분이 가장 이해하기 쉽다. 지수 덧셈 $d_i+\tfrac12$일 뿐이다.

마지막(문제 55.1.6) 코시–슈바르츠로 $\mathfrak{m}_i(p[i])^{-1}L_i(p)=L_j(p)$를 써서 $E=\mathcal{K}(l)$을 얻는다.

## 4. 직관과 비유

한 위치에서 두 개의 소리(상관)를 겹쳐 들을 때, 소음이 줄어드는 이유가 둘이다. 하나는 한쪽 소리가 매우 좁은 구간에서만 나서(깊이가 깊다) 곱의 적분 자체가 작아지는 경우이고, 다른 하나는 두 소리가 높은 주파수로 서로 엇갈려서(푸리에) 상쇄되는 경우이다. 이 장은 두 이득을 각각 숫자 $\epsilon^{s_{\rm dep}/2}$, $\mathcal{K}(l)$로 기록한다.

## 5. 증명 전체에서의 위치

- 명제 55.1.1은 56장(문제 56.1.3, 56.1.5, 56.2.3, 56.3.1), 61장에서 쓰인다. 명제 55.1.2, 55.1.3은 56장(정리 56.1.1, 문제 56.2.1, 56.2.2)에서 쓰인다. 정의 55.1.1, 55.1.2는 57, 59장에서 확인·사용된다. 즉 이 세 이득이 [제56장](ch056-shell-sums-and-head-weights.md)에서 머리들의 껍질(shell)별로 합쳐진다.
- 위치 한 점 위의 추정이므로 54장의 정리 54.1.1이 이를 위치에 대해 적분한다.

## 6. 믿고 쓰는 것

- 정의 55.1.1(궤도 이동 한계)과 55.1.2(중심 단면과 기울어진 부피)는 가정이다. 이 장의 서문에는 "슬라이스 추정에서 제곱 노름이 $\mathcal{K}(l)^2\Lambda^{42n(m+m'+10)}$"라는 입력도 있다(정리 50.2.1과 51.1.1에서 가져옴).

## 7. 여담

원문 되돌아보기 문제 55.2.2는 "$p=q$인 비어 있지 않은 머리에서는 왜 빈 머리의 증명이 그대로 안 되는가"를 묻는데, 힌트는 "빈 경우에는 바일 접두가 항등이라는 점을 확인하라"이다.[^1] Lean 대응은 formMajorant_sq_le_of_hasDeepVector, partialCorrelation_mul_eq_integral_sectionPoint 등이다.

[^1]: 힌트만으로는 정답이 확정되지 않으므로 여기서는 질문만 소개한다.
