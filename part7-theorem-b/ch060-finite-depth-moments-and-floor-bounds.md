# 제60장. 유한 자리의 깊이 모멘트와 바닥 한계

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제59장. 유한 자리의 자유 정수 좌표](ch059-free-integral-coordinates-at-the-finite-places.md) · 다음 장: [제61장. 합동 질량과 고정자로 얻는 절약](ch061-congruence-mass-and-the-saving-from-a-fixer.md)

| 원제 | Finite depth moments and floor bounds |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030450--finite-depth-moments-and-floor-bounds__workbook.html) |
| 체감 난이도 | ★★★★★ |
| 증명에서의 역할 | 57장(실수 자리)에서 한 일을 **유한 자리**에서 반복한다. 정수 공통 열로 깊이 모멘트·위치 공·컷 한계를 확인(정리 60.1.1)하고, 껍질 합을 거쳐 유한 자리 바닥 형식의 한계를 얻는다(정리 60.2.1) |

## 1. 개요

[제59장](ch059-free-integral-coordinates-at-the-finite-places.md)이 정수 격자와 코셋 벡터를 마련했다. 이 장은 그 위에서 (§60.1) 깊이 가중치가 피벗 적분과 유니포텐트 단면 적분에 어떤 영향을 주는지, 곧 정의 54.1.1과 54.1.2의 가정을 유한 자리에서 증명하고, (§60.2) [제56장](ch056-shell-sums-and-head-weights.md)의 껍질 합을 정규화 유한 자리 부등식으로 마무리한다. 핵심은 "두 틀에서 모두 정수인 **공통 열**을 고르면, 깊이를 그 열에 대한 한 함수 $\phi$로 누를 수 있고 그 $s_{\rm dep}$제곱의 적분이 유한하다"는 것이다.

## 2. 배경 지식

- 지수 $s_{\rm dep}=k-24\varrho-51$, 자유 푸리에 계수 $s_{\rm free}=k-18\varrho-41$, 공통 열의 계수 $d_{\rm com}=s_{\rm free}-4\varrho$. 따라서 $d_{\rm com}-s_{\rm dep}=2\varrho+10$. 이 "여유 $2\varrho+10$"이 적분의 유한성을 보장한다.
- **기본 인자 정리**: 이산 값매김환 위에서 포화(saturated) 부분가군은 직접합 인자이다. 고등학교 대응물로 "정수 격자에서 일차 방정식의 해 공간은 다시 정수 격자를 이룬다"는 정도의 느낌이다.
- 위치 상자 $\mathcal{X}_{R'}=\{\gamma\in\mathcal X:\alpha_{\rm cov}(\gamma-1)/M\in\operatorname{Mat}_r(O)\}$.

## 3. 상세

### 3.1. 공통 열과 세 모멘트 (§60.1)

- **문제 60.1.1**: $g\in K$, $\gamma=y_\gamma^{-1}u_\gamma y_\gamma k_\gamma$ ($u_\gamma\in\mathcal U$, $k_\gamma\in K_M$)에서 $u_\gamma-1$의 계수가 $2\varrho$ 이하이다. $X'\cap\mathfrak L$의 직접합 인자 $L_0$를 $(u_\gamma-1)y_\gamma g^{-1}$과 추가 방정식 $\le\varrho$개의 핵에서 잡으면 모든 $w\in L_0$가 가까운 쌍 $(g^{-1}w,(g\gamma)^{-1}w)$를 준다. 그러면 $c\in A^\times$에 대해

$$\int_{c(X'\cap\mathfrak L)}\phi(v)^{s_{\rm dep}}dv=\operatorname{mod}_A(c)^{s_{\rm free}-s_{\rm dep}}\prod_{v_0\in\mathsf P}\frac{1-q_{v_0}^{-d_{\rm com}}}{1-q_{v_0}^{-(d_{\rm com}-s_{\rm dep})}}\le2\operatorname{mod}_A(c)^{s_{\rm free}-s_{\rm dep}}.$$

여기서 $\phi(v)$는 아이디얼 $h(L_0,v)$의 부피의 역수이다. 마지막 부등식은 $d_{\rm com}-s_{\rm dep}=2\varrho+10$에서 $\prod(1-q^{-(2\varrho+10)})^{-1}\le\zeta_O(2\varrho+10)\le2$ 때문이다. (이 값매김 확률 계산의 모형이 [제59장](ch059-free-integral-coordinates-at-the-finite-places.md)의 문제 59.1.4이다.)
- **문제 60.1.2**: 피벗 모멘트 $\int_{\sigma g\text{ near}}\operatorname{depth}_a^{s_{\rm dep}}d\theta_a\le4$. 공통 열 적분 $\le2$에 보완 질량 $\zeta_O(3\varrho+5)\le2$를 곱해 $2\times2=4$.
- **문제 60.1.3**: 바일 단면 모멘트 $\le2\mathfrak m_a(p[a])^{-1}\operatorname{mod}_A(\alpha_{\rm g})^{-(d_a-s_{\rm dep}+1/2)}$. 식 (59.2.3)을 역 바일 원소에 적용해 $x(n_0)=\bar p[a]n_0^{-1}v'_{a+1}$의 투영이 $\alpha_{\rm g}^{-1}\mathfrak L$에 있음을 쓴다.
- **문제 60.1.4**: 위치 공 모멘트 $M_{a+1}(g,y)\le2B_{\rm pos}\mathfrak m_a(M)\operatorname{mod}_A(\alpha_{\rm cov})^{-2(d_a-s_{\rm dep})-1}$. 중간 단계로 식 (60.1.1) $(\gamma_1\gamma_0^{-1}-1)/M=((\gamma_1-\gamma_0)/M)\gamma_0^{-1}\in\alpha_{\rm cov}^{-2}\operatorname{Mat}_r(O)$ 가 쓰이는데, 이는 $\alpha_{\rm cov}\gamma_0^{-1}$이 정수라는 것(정수 그람과 역그람으로 수반을 취함)에서 나온다.
- **문제 60.1.5~60.1.7**: 컷 한계. 코셋 벡터의 지지로 $g$가 가까움을 보이고, 출력 좌표가 $M\alpha_{\rm cov}^{-2}$ 상자에 있음을 중심 $n_c$로 확인한다. 이어 단면 적분을 푸리에 변환($\psi(h(z'_\sigma,\eta'/M))$)으로 써서 플랑슈렐을 적용하면
$$\int T_a\,d\nu_a\le2\mathfrak m_a(M)\operatorname{mod}_A(\alpha_{\rm cov})^{-2(d_a-s_{\rm free})-1}\int|C_{a+2}^\Delta|^2d\theta_{a+1}.$$
여기서 $g_*=M$, $c_\psi=1$이다.

**정리 60.1.1(유한 모멘트·컷 한계)**: 정의 54.1.1, 54.1.2가 $g_*=M$, $c_\psi=1$로 성립한다. 절대 수렴에서 다음 가까운 집합으로 가는 피벗 질량은 $\le2$이고 꼭대기 콤팩트 안정자 질량은 $\le1$이다.

### 3.2. 껍질과 정규화 유한 추정 (§60.2)

- **문제 60.2.1**: 높이를 $H_{\rm sh}$ = $[O:\mathfrak b_\gamma]$의 이진 상계로 하여 껍질이 $\mathcal X$를 덮고, 높이 1 껍질이 정확히 $K_M$이다. 깊이 함의는 정수 안정 아이디얼과 변위 시험(문제 53.1.5)에서 나온다. 머리 스케일은 빈 머리에서 $1$, 아니면 $\alpha_{\rm g}=MP_{\rm head}\overline{P_{\rm head}}$, $P_{\rm head}=\prod_{a<j}D_a(p)D_a(q)$.
- **문제 60.2.2**: 데이터에서 $4D'\le k_2$이고 $s_{\rm dep}-D_*\ge k_1+6$.
- **문제 60.2.3**: 최종 상수를 계산해 $\beta_{\mathsf P}(l)=b^{n^9f}[O:lO]^{k_1/2}N_{\rm den}(l)^{-3}$ ($N_{\rm den}(l)=[O:O\cap l^{-1}O]$)를 얻는다.
- **문제 60.2.4**: [제52장](ch052-descent-along-a-common-entry.md)의 내림 정리로 공통 대체 대표를 식별한다.

**직접 확인해 보기: 마지막 상수 부등식 (문제 60.2.3).** 원문은 나머지 스칼라가 $2(2M^{2f})^{n^6}$ 이하이고

$$2(2M^{2f})^{n^6}\le b^{1+(44f+1)n^6}\le b^{n^9f}$$

임을 확인하라고 한다. $M\le b^{22}$(문제 37.3.2)이고 $b\ge2$이므로 $2\le b$, $M^{2f}\le b^{44f}$이다. 따라서 $2M^{2f}\le b\cdot b^{44f}=b^{44f+1}$이고, 이를 $n^6$제곱해서 앞의 $2\le b$를 곱하면 $b^{1+(44f+1)n^6}$. 마지막 부등식은 $n^9f\ge1+(44f+1)n^6$, 곧 $n$이 충분히 크면($n^3\ge45$ 정도이면) 성립하는 지수 비교이다(이 마지막 비교는 해설자의 확인이다).

**정리 60.2.1(유한 일반 형식)**: $m_{\mathcal U}\mathcal L(W)\le m_Z$이고, 규격 $m_Z^{-1}$로 정규화한 일반 바닥 형식이 절대 수렴하며 (i) $|m_Z^{-1}I_j(p,q;\psi(lZ_j))|\le\beta_{\mathsf P}(l)\mathrm{wt}_j^{\mathsf P}(p)\mathrm{wt}_j^{\mathsf P}(q)$이고 공통 성분 푸리에 변환 공식이 성립한다. (ii) $l=M^{-1}(p[i]^{-1}-q[i]^{-1})\in A^\times$이면 $|J_{i+1}(p,q)|\le\beta_{\mathsf P}(l)\mathrm{wt}\,\mathrm{wt}$.

원문은 또 "부분곱(subproduct) 제한"을 따로 적어, 임의의 비어 있지 않은 켤레 안정 부분 집합 $\mathsf P'\subseteq\mathsf P$에서도 같은 결과가 성립함을 밝힌다. 이는 이후 어느 유한 자리를 쓸지 고르는 자유를 준다.

## 4. 직관과 비유

실수 자리에서는 "작은 벡터를 구면에서 센다"였다면, 유한 자리에서는 "정수 격자에서 방정식 몇 개를 만족하는 정수 벡터를 센다"이다. 방정식 수가 계수 $d_{\rm com}$보다 충분히 적으면(여유 $2\varrho+10$) 모든 방향에서 평균이 유한하다. 이를테면 $n$개의 독립 제약이 있어도 격자 안에 자유 방향이 충분히 남는다는 것이다.

## 5. 증명 전체에서의 위치

정리 60.2.1은 61장, 62장(정리 62.4.1 등), 64장, 65장(명제 65.5.1)에서 쓰인다. 정리 60.1.1은 이 장 안에서 쓰이며 [제57장](ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md)의 유한 자리 짝이다. 실수 자리의 최종 형태는 [제58장](ch058-real-floor-bounds-and-terminal-gram-matrix.md)의 정리 58.2.1이다.

## 6. 믿고 쓰는 것

- 공통 열의 존재와 "포화 부분가군은 직접합 인자"(기본 인자 정리, 표준 사실), 정수 환 위 슬라이스 한계(정리 59.1.1, 정리 59.2.1), 단계 질량 계산 [Liu]가 입력이다.
- Lean 쪽에서는 exists_isCommonBound, exists_intGL_mulVec_mem_commonVectors 등이 대응한다.

## 7. 여담

Lean 형식화에서 내적이 둘째 자리에서 선형이므로 $J_j=\overline{J_j^{\rm Lean}}$이고 주파수 부호가 뒤집힌다는 비교식이 원문에 적혀 있다(52장, 58장과 같은 규약).[^1]

[^1]: 이 계열 장들의 정리에는 $b^{n^9f}$처럼 거대한 지수가 흔히 나온다. 목표가 "지수를 정확히 구하는 것"이 아니라 "$x$가 크면 이길 수 있을 만큼 작다는 것"이기 때문에, 상수를 헐렁하게 올림하는 것이 관행이다.
