# 제54장. 한 틀과 두 틀의 모멘트

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제53장. 두 틀의 깊이와 변위](ch053-depth-and-two-frames.md) · 다음 장: [제55장. 한 위치에서의 푸리에 이득과 깊이 이득](ch055-gains-and-shells.md)

| 원제 | One- and two-frame moments |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030220--one-and-two-frame-moments__workbook.html) |
| 체감 난이도 | ★★★★★ (코시–슈바르츠를 층마다 적용하는 구조만 잡으면 충분하다) |
| 증명에서의 역할 | 두 틀 상관의 곱을 적분한 값을 "한 틀의 $L^2$ 노름" $\mathcal{L}(W)$ 로 위에서 누르는 부등식(정리 54.1.1)을 세운다 |

## 1. 개요

원문의 질문은 "한 틀에 대한 상한이 두 상관의 곱을 어떻게 통제하는가?"이다. 정리 B에서 필요한 2차 모멘트는 두 틀 $g$와 $g\gamma$의 상관을 곱해서 적분한 값이다. 이 장은 이 적분을 (a) 층마다 코시–슈바르츠로 쪼개고, (b) 각 층의 "깊이 가중치의 역수"에 대한 모멘트 가정으로 통제하며, (c) 마지막에 한 틀의 양 $\mathcal{L}(W)=\int|\langle W(g),W(y)\rangle|^2$ 으로 환원한다. 결론인 정리 54.1.1은 정리 B 증명에서 두 틀 상관의 곱을 다루는 모든 곳에 쓰인다(55, 56, 57, 60장).

## 2. 배경 지식

### 2.1. 코시–슈바르츠로 곱을 쪼갠다

실수 함수 $f,h$에 대해 $\left(\int fh\right)^2\le\int f^2\int h^2$ 이다. 고등학교 벡터의 $|a\cdot b|\le|a||b|$의 적분판이다. 이 장의 모든 상한은 "곱의 적분을 두 제곱 적분의 곱의 제곱근으로 누른다"에서 나온다.

### 2.2. 깊이 가중치

[제53장](ch053-depth-and-two-frames.md)의 깊이 $\operatorname{depth}_a(g,g')$를 층 $b<a$에 대해 곱해서 **깊이 가중치**를 만든다.

$$\mathfrak{t}_a(g;\gamma)=\prod_{b<a}\operatorname{depth}_b(g,g\gamma)^{-s_{\rm dep}},\qquad U_a(g)=\frac{\mathbf 1_{\{g\text{ near at }a\}}}{\mathfrak{t}_a(g;\gamma)}.$$

여기서 지수 $s_{\rm dep}$는 무한 자리에서 $k-3\varrho-9$, 유한 자리에서 $k-24\varrho-51$이다($k$는 중간 공간의 계수). $U_a$는 가중치의 역수이다.

## 3. 상세

### 3.1. 역가중치 모멘트 (정의 54.1.1, 믿고 쓰는 입력)

각 층 $a<\varrho$에서 $\gamma\in\mathcal{X}$에 대해, 깊이의 $s_{\rm dep}$제곱을 피벗 측도 $\theta_a$로 적분한 값이 $\Lambda^{O(n)}$ 이하라고 가정한다(식 54.1.1). 또 단면 $\nu_a$ 위의 같은 적분이 $\mathfrak{m}_a(p[a])^{-1}\Lambda^{O(n^2)}$ 이하라고 가정한다. 여기서 $\mathfrak{m}_a(c)=\operatorname{mod}_A(c)^{d_a+1/2}$는 $\mathcal{N}_a$의 하르 부피 배율이다. 이 가정이 실제로 참임은 이후 장에서(57장, 60장) 실수·유한 자리별로 확인된다.

### 3.2. 직접 계산: 모형에서의 가중치 (원문 문제 54.1.1(i))

[제53장](ch053-depth-and-two-frames.md)의 모형에서 $\mathfrak{t}_{a+1}=\mathfrak{t}_a\operatorname{depth}_a^{-s_{\rm dep}}$이다. 항등 틀에서 $\operatorname{depth}_0=1/\pi$, $\operatorname{depth}_1=4/\pi$였으므로 길이 2 가중치는

$$\mathfrak{t}_2=\left(\tfrac1\pi\right)^{-s}\left(\tfrac4\pi\right)^{-s}=\left(\pi\cdot\tfrac\pi4\right)^{s}=\left(\tfrac{\pi^2}{4}\right)^{s_{\rm dep}}.$$

어떤 양의 지수에서든 성립한다. 깊이가 깊을수록(부피가 작을수록) 가중치가 커지는 구조이다.

### 3.3. 역접두 한계와 층 올라가기 (문제 54.1.1(ii), (iii))

- (54.1.2) $\int U_{a+1}(\sigma g)\,d\theta_a(\sigma)\le\Lambda^{O(n)}U_a(g)$: 피벗을 한 번 평균하면 역가중치가 한 층 올라가도 상수 $\Lambda^{O(n)}$ 배로 눌린다.
- (54.1.3, 명제 54.1.1) 적응된 머리 $p$에 대해 $\int U_j(\mathfrak{w}_j(p)ug)\,d\nu_{<j}(u)\le\Lambda^{O(n^3)}L_j(p)$, 여기서 $L_j(p)=\prod_{a<j}\mathfrak{m}_a(p[a])^{-1}$.

### 3.4. 정지합(stop sum)과 불변성 (명제 54.1.2, 문제 54.1.2)

위치 $\gamma$를 고정하고 "층 $a$에서 멈춘다"는 가중 제곱 $\mathcal{A}_a^\Delta(g)=\mathfrak{t}_a(g)|C_{a+1}^\Delta(g,g\gamma)|^2$을 정의하고, 아래층에서부터 되돌림 점화식 $B_a^\Delta(g)=\int(\mathcal{A}_a^\Delta+B_{a+1}^\Delta)(\sigma g)\,d\theta_a(\sigma)$ 로 **정지합** $B_a^\Delta$를 만든다. 원문은 이것이 좌측 $R^{(a)}$ 불변이고 가까운 집합 밖에서 0임을 보이며(명제 54.1.2), 피벗 한 번의 제곱 적분이 $B_a^\Delta(g)U_a(g)$ 이하라는 (54.1.4)를 얻는다.

문제 54.1.2는 코시–슈바르츠에서 가장 중요한 한 수를 쓴다. **각 $B$를 다른 틀의 역가중치와 짝지어 교차(crossed) 코시–슈바르츠를 적용**하는 것이다. 그러면 $\int f_\gamma\,d\mu_j\le\sqrt{K_0}\,\Lambda^{O(n^3)}L_j(p)\sqrt{\mathcal{B}_0^1(\gamma)\,\mathcal{B}_j^{\Delta_j}(\gamma)}$ 를 얻는다. (원문 문제 54.2.2가 "왜 하필 교차 짝짓기인가"를 묻는다. 힌트는 바일 평행이동이 역가중치 안에서 유니포텐트 적분을 따라간다는 점을 쓰라고 한다.)

### 3.5. 위치 공의 크기와 컷 한계 (정의 54.1.2, 문제 54.1.3~54.1.5)

위치 $\gamma$를 가까운 집합 $\mathcal{X}_{R'}=\{\gamma:(\gamma-1)/g_*\text{ 크기 }1\}$로 제한하고 위치 적분 $M_a(g,y)=\int\mathfrak{t}_a(g;g^{-1}uy)\,d\nu_{<a}(u)$을 센다. 정의 54.1.2는 두 가정을 둔다. (1) 층을 올라갈 때 위치 공의 부피가 $\mathfrak{m}_a(g_*)(\Lambda')^{C_{\rm pos}n}$배 이하로만 늘어난다. (2) 한 층 컷에서 푸리에 자유 좌표 $s_{\rm free}$개(무한 자리 $k-5$, 유한 자리 $k-18\varrho-41$)로부터 $c_\psi^{s_{\rm free}}$ 이득이 생긴다(정리 51.1.1 사용).

- (문제 54.1.3) $M_0\le1$에서 시작해 $M_a(g,y)\le(\Lambda')^{C_{\rm pos}na}\prod_{b<a}\mathfrak{m}_b(g_*)$.
- (문제 54.1.4) 꼭대기 컷에서 $\mathcal{I}_\varrho^\Delta\le\mathcal{I}_{\varrho+1}^\Delta\le\mathcal{L}_\Delta(W)$.
- (문제 54.1.5) 위 둘을 합치면 명제 54.1.3: $\int_{\mathcal{X}_{R'}}\mathcal{B}_j^\Delta\,d\mu_{\varrho+2}\le(\Lambda')^{O(n^2)}c_\psi^{s_{\rm free}\varrho}\prod_{a<\varrho}\mathfrak{m}_a(g_*)\,\mathcal{L}_\Delta(W)$.

### 3.6. 두 한 틀 양을 이어 붙이기 (문제 54.1.6)

$\mathcal{L}_{\Delta_j}(W)$는 $\Delta_j$로 비튼 한 틀 양이다. 원문은 $\mathcal{U}$ 위에서 $\Delta_j$로 켤레하면 하르 부피가 $J_\Delta=\prod_{a<j}\operatorname{mod}_A(p[a]/q[a])^{d_a+1}$ 배가 되고, 이로부터 $\mathcal{L}_{\Delta_j}(W)=J_\Delta\mathcal{L}(W)$ 를 얻는다. 적응된 머리에서는 스칼라 거듭제곱이 상쇄되어
$$\kappa_j(p,q)L_j(p)J_\Delta^{1/2}=\operatorname{mod}_A(D_{j-1}(q))^{-1/2}\le\Lambda^{1/2}$$
이다($j>0$). (지수 놀이이므로 증명 대신 결과만 옮긴다.)

### 3.7. 정리 54.1.1 (두 틀 적분)

위 가정들 아래, 적응된 머리 $p,q$(길이 $j$), 덮개 게이지 $R'$, 그리고 점별 추정 (54.1.5) $F(\gamma)\le E\Lambda^{C_{\rm pt}n^3}L_j(p)\sqrt{\mathcal{B}_0^1\mathcal{B}_j^{\Delta_j}}$ 를 만족하는 $F\ge0$에 대해

$$\kappa_j(p,q)\int_{\mathcal{Y}}F(\gamma)\,d\mu_{\varrho+2}(\gamma)\le E\,\Lambda^{O(n^3)}(\Lambda')^{O(n^2)}\,\mathcal{S}(W),\qquad \mathcal{S}(W)=c_\psi^{s_{\rm free}\varrho}\mathcal{L}(W)\prod_{a<\varrho}\mathfrak{m}_a(g_*).$$

증명(문제 54.1.7): $\gamma$에 대해 한 번 더 코시–슈바르츠를 쓰면 $\int\sqrt{\mathcal{B}_0^1\mathcal{B}_j^{\Delta_j}}\le\sqrt{\int\mathcal{B}_0^1}\sqrt{\int\mathcal{B}_j^{\Delta_j}}$ 이고, 각각을 명제 54.1.3으로, 계수를 문제 54.1.6으로 처리한다.

## 4. 직관과 비유

두 사람이 각자 쓴 답안(상관)의 곱이 얼마나 클 수 있는지 묻는 문제를, "각 사람의 답안 전체 점수(제곱합)만 알면 곱은 그것의 기하평균 이하"로 바꾸는 것이다. 층마다 이 기법을 적용하고, 층 사이의 환율(깊이 가중치, 부피 증가율)을 따로 정리해 둔다. 최종 가격표가 $\mathcal{S}(W)$이다.

## 5. 증명 전체에서의 위치

원문 "Used in"에 따르면 정의 54.1.1은 56장(정리 56.1.1), 57장(정리 57.3.1), 60장(정리 60.1.1)에서, 정의 54.1.2는 같은 장들에서, 정리 54.1.1은 55장과 56장(문제 56.3.1)에서 쓰인다. 앞 장은 [제52장](ch052-descent-along-a-common-entry.md)(측도), [제53장](ch053-depth-and-two-frames.md)(위치 제한)이다.

## 6. 믿고 쓰는 것

- 정의 54.1.1(역가중치 모멘트)과 정의 54.1.2(위치 공·컷 한계)는 이 장에서 가정으로 둔다. 확인은 57, 60장 등 후속 장이 맡는다.
- 가측성과 절대 수렴은 52장처럼 가정한다. $\mathcal{L}(W)<\infty$도 가정이다.

## 7. 여담

원문은 Lean 쪽 대응 이름으로 floorMassLe_depth_pow, lintegral_depth_pow_section_le, lintegral_depthWeight_succ_le, lintegral_cutSquare_le, lintegral_weylRatio_mul을 꼽는다.[^1]

[^1]: 부등식 한 줄 한 줄에 $\Lambda^{O(n^3)}$ 같은 손실이 붙는데, 이것이 곧 $\log$의 거듭제곱 손실로 환산된다. 주 부등식의 $(\log b)^4$ 같은 항이 이런 곳에서 쌓이는 것으로 보이나, 구체적 대응은 이 장만으로는 확인되지 않는다.
