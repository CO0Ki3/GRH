# 제56장. 껍질 합과 머리 가중치

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제55장. 한 위치에서의 푸리에 이득과 깊이 이득](ch055-gains-and-shells.md) · 다음 장: [제57장. 실수 차트와 깊이 모멘트](ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md)

| 원제 | Shell sums and head weights |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030270--shell-sums-and-head-weights__workbook.html) |
| 체감 난이도 | ★★★★★ (기하급수 합과 지수 계산이 본체. 구조는 따라갈 만하다) |
| 증명에서의 역할 | 한 위치의 이득(55장)을 모든 상대 위치 $\gamma$에 대해 적분해도 살아남게 하고, 그 결과를 머리 가중치 $\mathrm{wt}$를 붙인 "국소 체 부등식"(정리 56.2.1)으로 정리한다 |

## 1. 개요

원문의 질문은 "한 위치에서의 이득이 모든 상대 등장(relative isometry)에 대한 적분을 거쳐도 살아남을 수 있는가?"이다. 위치 $\gamma$가 항등에서 멀어질수록 점점 많은 영역(공)이 필요해서 손실이 커지지만, 멀어질수록 깊이가 깊어져 이득도 커진다. 이 장은 위치를 **높이 $H_{\rm sh}$로 이진(dyadic) 분해한 껍질(shell)** 로 나누어 두 효과를 비교하고, 껍질별 합이 기하급수적으로 줄어 전체 적분이 유한함을 보인다(정리 56.1.1). 이어 §56.2에서 실수 자리와 유한 자리 각각에 대해 최종 꼴의 부등식(정리 56.2.1)을 만든다.

## 2. 배경 지식

- **껍질**: 높이 $H_{\rm sh}\ge1$인 껍질은 위치의 측도가능 집합으로, 최대 $2H_{\rm sh}^{9n}$개의 공(손실 $\Lambda'\le\Lambda H_{\rm sh}^2$)으로 덮이며, 높이가 충분히 크면($\Lambda^{1200n^2}\le\upsilon^{400n^2}H_{\rm sh}$) 모든 활성점의 어떤 깊이가 $\upsilon^{-2}$ 이상이어야 한다. 위치가 클수록 깊이가 깊다는 [제53장](ch053-depth-and-two-frames.md)의 변위 정리가 이 함의를 공급한다.
- **이진 높이**: 무한 자리에서는 $H_{\rm sh}$를 $\max_{\ell,m}|(\gamma-1)_{\ell m}|$ 이상인 가장 작은 $1,2,4,\dots$로, 유한 자리에서는 분모 아이디얼의 지표 $[O:\mathfrak{b}_\gamma]$ 이상인 가장 작은 2의 거듭제곱으로 정한다.
- **머리와 가중치**: 머리 $p$의 부분곱 $D_a(p)=p[0]\cdots p[a]$로 가중치를 만든다. 무한 자리 $\mathrm{wt}_j^\tau(p)=\prod_{a<j}\max(1,|D_a(p)|^{-1})^{k_2}$, 유한 자리 $\mathrm{wt}_j^{\mathsf P}(p)=\prod_{a<j}[O:D_a(p)O]^{k_2/2}$. 여기서 $k_2=n^6$.

## 3. 상세

### 3.1. 껍질 덮개의 구성 (원문 문제 56.1.1, 56.1.2)

- 무한 자리에서는 반지름 $T$인 크기 집합 $|c|\le T^i$, 손실 $T^2$를 쓰면 높이 $H_{\rm sh}$ 껍질 전체를 손실 $\Lambda H_{\rm sh}^2$ 이하의 공 하나로 덮을 수 있다. 깊이 함의는 53장 문제 53.1.5를 검정 반지름 $T_0^{11n}/\upsilon$에서 적용해 얻는다.
- 유한 자리에서는 분모 아이디얼 $cO$를 고정하면 위치가 공 하나에 들어가고, 아이디얼 수가 $[O:\mathfrak b]^{-s_{\rm id}}$의 합 $\le2$ 조건 아래 $2H_{\rm sh}^{9n}$개 이하이다(가정).

### 3.2. 껍질 합 (원문 문제 56.1.3, 56.1.4, 식 56.1.1)

한 공에서의 추정 (54.1.6)을 공들에 대해 더하면 껍질 위 적분에 $\Lambda^{O(n^3)}H_{\rm sh}^{O(n^2)}E\,\mathcal{S}(W)$가 곱해진다. $s_{\rm dep}>D_*=C_*n^4$라 가정한다.

- **낮은 껍질**($H_{\rm sh}\le\Lambda^{1200n^2}$): 원래 이득 $E=\mathcal{V}\epsilon_0^{s_{\rm dep}}$를 쓰고 $H_{\rm sh}$의 거듭제곱을 $\Lambda$ 거듭제곱에 흡수한다.
- **높은 껍질**($H_{\rm sh}>\Lambda^{1200n^2}$): $\upsilon=\Lambda^3H_{\rm sh}^{-1/(400n^2)}$로 놓으면 깊이 함의가 성립하고 명제 55.1.1이 $\epsilon=\upsilon^2$로 $E=\mathcal{V}\upsilon^{s_{\rm dep}}$를 준다. 두 이득을 보간(interpolate)한다.

결과적으로 두 범위 모두 $\kappa_j(p,q)\int_{\rm shell}F\le H_{\rm sh}^{-1}\mathcal{V}\Lambda^{O(n^4)}\epsilon_0^{s_{\rm dep}-D_*}\mathcal{S}(W)$. 높이 $H_{\rm sh}$가 $2$배씩 커질 때마다 $H_{\rm sh}^{-1}$이 절반으로 줄므로 이진 높이에 대한 합은 기하급수이다. 이것을 더하면 (56.1.1)

$$\kappa_j(p,q)\int F\,d\mu_{\varrho+2}\le\mathcal{V}\Lambda^{O(n^4)}\epsilon_0^{\,s_{\rm dep}-D_*}\mathcal{S}(W).$$

즉 원래 이득 $\epsilon_0$의 지수가 $s_{\rm dep}$에서 $s_{\rm dep}-O(n^4)$로 줄기만 하고 살아남는다. 문제 56.1.4는 $C_*=800(C_H+1)$이면 충분하고, 덮개 손실이 $\Lambda^{2\cdot10^6n^3}H_{\rm sh}^{10^5n^2}$ 이하이면 $D_*=9\cdot10^7n^4$, $\Lambda$의 지수 $4\cdot10^8n^4$를 쓸 수 있다고 한다(상수는 원문 값을 옮긴 것이다).

### 3.3. 정리 56.1.1 (조건부 바닥 추정)

54장·55장·53장의 가정(정의 53.1.1, 54.1.1, 54.1.2, 55.1.1, 55.1.2와 껍질 덮개)과 $s_{\rm dep}>D_*$ 아래에서, 바닥 형식의 결합 절대 적분이 유한하고, (54.1.5)를 $E=\mathcal{V}e^{s_{\rm dep}}$로 만족하는 $0\le F\le F_+$에 대해 (56.1.1)이 성립한다. 그 우변은 파동 $\psi(lZ_j)$ 꼬임 형식과, $l=g_*^{-1}(p[i]^{-1}-q[i]^{-1})$가 가역인 길이 $i+1$ 머리의 $|I_{i+1}(p,q;1)|$을 위에서 누른다. 또 $J_{j+1}(p[j:c],q[j:c])$가 $c$에 대해 적분가능하며 그 푸리에 변환이 $\mathfrak a I_j(\cdot;\psi(lZ_j))$이다([제52장](ch052-descent-along-a-common-entry.md)과 일치).

### 3.4. 실수 자리와 유한 자리의 마무리 (§56.2)

데이터: $n=m/2\asymp\sqrt{x}$, $k=r+1-m\asymp x^5$, $k_1=k-n^7$, $k_2=n^6$. 그러면 $s_{\rm dep}=k-O(n)$이므로 충분히 큰 $x$에서 $s_{\rm dep}-D_*\ge k_1+6$이다. 껍질 추정은 "주 주파수 한계에 $k_1$제곱, 추가 감쇠에 6제곱"을 남긴다.

- 실수 자리(문제 56.2.1): $\epsilon_0\le X_\tau(l)^{-1}$, $X_\tau(l)=\max(1,\rho_\tau^{24}|l|)$. 정규화 파동·머리 추정은 $\beta_\tau(l)\mathrm{wt}_j^\tau(p)\mathrm{wt}_j^\tau(q)$ 이하, $\beta_\tau(l)=c_{\rm vol}b^{O(n^9)}|l|^{-k_1}\min(1,|l|^{-1})^6$. 꼬리 영역은 $R_{\rm tail}^{-s_{\rm free}+O(n^4)}$로 눌린다.
- 유한 자리(문제 56.2.2~56.2.3): $\epsilon_0\le\operatorname{mod}_A(l)^{-1/2}$, $\epsilon_0^2\le Q(l)^{-1}\Lambda^{C_1n^2}$, $Q(l)=[O:O\cap l^{-1}O]$. $\beta_{\mathsf P}(l)=b^{O(n^9f)}[O:lO]^{k_1/2}Q(l)^{-3}$. 합동군 $K_M$ 밖의 위치는 어떤 깊이가 $Q_0$ 이상이 되어 $\int_{G\setminus K_M}F_+\le m_ZQ_0^{-h_0}$.

**정리 56.2.1(국소 체 부등식)**: (i) $|\mathfrak a I_j(p,q;\psi(lZ_j))|\le\beta_{\rm loc}(l)\mathrm{wt}_j^{\rm loc}(p)\mathrm{wt}_j^{\rm loc}(q)$, 공통 성분 적분 $\int_A\psi(lc)J_{j+1}(p[j:c],q[j:c])\,dc$가 절대 수렴하고 $l=0$에서 $J_j(p,q)$. (ii) $|J_{i+1}(p,q)|\le\beta_{\rm loc}(l)\mathrm{wt}_{i+1}^{\rm loc}(p)\mathrm{wt}_{i+1}^{\rm loc}(q)$.

### 3.5. 직접 해 보기: 분할 유한 자리에서 $\operatorname{mod}_A(l)$과 $Q(l)$ (원문 문제 56.3.2 앞부분)

분할된 두 유한 자리(잔여체 크기 $q$)에서 $l=(\varpi^{-a},\varpi^{a})$를 보자($\varpi$는 각 성분의 균일화 원소). 성분별로 계산한 뒤 곱한다는 힌트를 따른다.

- $\operatorname{mod}_A(l)$: 첫 성분은 $\varpi^{-a}O\supset O$로 팽창해서 하르 부피가 $q^{a}$배, 둘째 성분은 $\varpi^aO\subset O$로 수축해 $q^{-a}$배이므로 곱은 $q^a\cdot q^{-a}=1$. 즉 $a$가 아무리 커도 $\operatorname{mod}_A(l)=1$로 일정하다.
- $Q(l)=[O:O\cap l^{-1}O]$: $l^{-1}=(\varpi^a,\varpi^{-a})$이므로 $O\cap l^{-1}O=\varpi^aO\times O$이고 지표는 $q^a$. 즉 $Q(l)=q^a$로 $a$와 함께 **지수적으로 커진다**.

그래서 "모듈러스는 일정한데 $Q(l)$은 커지는" 경우가 생기고, 이때 $\mathcal{K}(l)$만으로는 감쇠가 없으므로 $Q(l)^{-1}$ 감쇠를 따로 얻어야 한다. 원문은 이를 문제 56.2.2(iii) $\epsilon_0^2\le Q(l)^{-1}\Lambda^{C_1n^2}$으로 해결한다(파동의 경우 주파수 대표원 $\eta$의 분모를 $l$의 분모와 비교한다는 것이 힌트). 이 계산은 해설자가 정의에서 직접 유도한 것이며, 원문 문제 56.3.2의 답 전체는 아니다.

## 4. 직관과 비유

흩어진 먼지(위치 $\gamma$)를 거리별로 양동이(껍질)에 나누어 담는다고 하자. 먼 양동이일수록 필요한 그물(덮는 공)이 많아지지만, 그 먼지는 무겁고 깊어서 한 알의 기여가 훨씬 작다. 양동이마다 무게 $\approx H_{\rm sh}^{-1}$이 2배씩 줄므로 모든 양동이를 합쳐도 유한하다.

## 5. 증명 전체에서의 위치

- 정리 56.1.1은 56.2.1, 58장(문제 58.2.3, 58.3.1), 60장(문제 60.2.4, 60.3.1), 61장, 65장에서 쓰인다. 정리 56.2.1은 58장, 60장(문제 60.3.1), 65장에서 쓰인다. 즉 "정리 B의 2차 모멘트의 최종 국소 부등식"이다.
- 입력: [제52장](ch052-descent-along-a-common-entry.md)(내림), [제53장](ch053-depth-and-two-frames.md)(변위), [제54장](ch054-one-and-two-frame-moments.md)(모멘트), [제55장](ch055-gains-and-shells.md)(이득).
- 후속: [제57장](ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md)(실수 자리 검증), [제58장](ch058-real-floor-bounds-and-terminal-gram-matrix.md)(실수 바닥 한계).

## 6. 믿고 쓰는 것

- 껍질 덮개와 그 깊이 함의, 가우스(gauge)의 존재, 바닥 질량 한계 $\mathcal{V}$, 유한 자리의 $\sum[O:\mathfrak b]^{-s_{\rm id}}\le2$, 하르 정규화($m_{\mathcal U}$, $m_Z$), $\mathcal{L}(W)$ 상한 등이 모두 가정이다. 일부는 57~60장이 확인한다.

## 7. 여담

원문의 되돌아보기 문제 56.3.1은 "한 공에서의 덮개 비용과 점별 이득을 비교하고, 높은 껍질에서는 지수를 두 이득에 나눠 쓰고, 기하급수로 합친다"는 요지로 풀라 하는데, 이는 본문 3.2절의 구조와 같다.[^1] Lean 대응은 IsShell, lintegral_le_of_shells, norm_floorForm_le, enorm_floorForm_le, setLIntegral_compl_congruenceSubgroup_le.

[^1]: "껍질(shell)"이라는 이름은 구의 껍질처럼 항등원 둘레의 동심 영역에서 왔다. 높이 $H_{\rm sh}$를 2의 거듭제곱으로 잡는 것은 정수론에서 흔한 이진 분할 기법이다.
