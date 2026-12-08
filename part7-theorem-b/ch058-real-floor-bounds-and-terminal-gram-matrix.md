# 제58장. 실수 바닥 한계와 종단 그람 행렬

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제57장. 실수 차트와 깊이 모멘트](ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md) · 다음 장: [제59장. 유한 자리의 자유 정수 좌표](ch059-free-integral-coordinates-at-the-finite-places.md)

| 원제 | Real floor bounds and the terminal Gram matrix |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030350--real-floor-bounds-and-terminal-gram-matrix__workbook.html) |
| 체감 난이도 | ★★★★★ (군 표현론의 형식 차수가 나온다. 뼈대와 쉬운 검산만 따라간다) |
| 증명에서의 역할 | 실수 자리의 "바닥 형식 $J_j^\tau$"를 모아 한 정리(정리 58.2.1, "실수 체 체(sieve) 자료")로 정리하고, 맨 위층의 형식이 그람 행렬(양의 준정부호)임을 밝힌다 |

## 1. 개요

[제57장](ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md)이 실수 자리의 크기·모멘트 가정을 확인했다면, 이 장은 그 결과를 [제56장](ch056-shell-sums-and-head-weights.md)의 껍질·주파수 추정에 대입해 실수 바닥 형식의 구체적 한계를 얻는다. 또 두 가지를 더 한다. (1) **바닥(floor zero)**: 가장 아래층의 형식 $J_0^\tau$가 베셀 계의 형식 차수 $d_\tau$의 역수 근처($\le(1+O(b^{-10}))/d_\tau$)임을 보인다. (2) **종단 그람 행렬**: 가장 위층 형식 $J_n^\tau(p,q)$가 두 머리에서 만든 텐서 $\Xi_p,\Xi_q$의 내적(그람 짝짓기)이어서, 공통 마지막 성분의 같은 조각 위에서 양의 준정부호이다. 그람 행렬은 이 증명의 주연인 **그람 행렬식**([GRH의 큰 그림](../README.md))에 직접 이어지는 대상이다.

## 2. 배경 지식

- **부피 상수**: $V_\ell=\prod_{0\le a<\ell}2\pi^{a+1}/a!$, 그리고 $\mathfrak{a}=\dfrac{V_k/V_r}{(\lambda_\tau d_I)^2}$, $c_{\rm vol}=\pi^{(2\varrho+1)k}V_k/V_r$ ($d_I=|I_\tau|$는 베셀 좌표 개수). 정규화 바닥 형식 $J_j^\tau(p,q)=\mathfrak{a}I_j(p,q;1)$.
- **그람 행렬**: 벡터 $x_1,\dots,x_N$이 있을 때 행렬 $(\langle x_\alpha,x_\beta\rangle)$. 고등학교 벡터의 내적 표를 일반화한 것이다. 이런 행렬은 항상 **양의 준정부호**(PSD)이다. 이유는 간단하다. 임의의 계수 $\lambda_\alpha$에 대해 $\sum\lambda_\alpha\bar\lambda_\beta\langle x_\alpha,x_\beta\rangle=\|\sum\lambda_\alpha x_\alpha\|^2\ge0$.
- **형식 차수**: 이산계열 표현의 "크기"를 하르 측도에 대해 재는 상수 $d_\tau$. Schur 직교 관계 $\|Q_{W,W}\|^2_{L^2(dg)}=d_I^2/d_\tau$로 베셀 벡터의 정규화와 연결된다.

## 3. 상세

### 3.1. 껍질과 바닥 (§58.1)

- (문제 58.1.1) 머리 게이지 반지름 $T_0=\max(\rho_\tau,\max_a|D_a(p)|^{-1},\max_a|D_a(q)|^{-1})$로 두 머리가 적응되었음을 보이고, 56장의 덮개·깊이 함의를 57장의 결과로 확인한다. 그러면 가정이 정리 56.1.1에 들어맞아 $s_{\rm dep}-D_*-(k_1+6)=n^7-C_*n^4-3n-12>0$이 성립한다(원문 값; 데이터에서 $n$이 크므로 $n^7$이 압도). 이것이 바닥 형식의 절대 적분 가능성과 내림($j<\varrho$)을 준다.
- (식 58.1.1) 주파수 $l\in\mathbb{C}^\times$에 대해 $\beta_\tau(l)=c_{\rm vol}\,b^{O(n^9)}|l|^{-k_1}\min(1,|l|^{-1})^6$이 정규화 파동·머리 형식의 상한 계수이다. 주파수가 클수록 $|l|^{-k_1}$($k_1\approx x^5$)로 매우 빨리 줄어든다.
- (식 58.1.2) 꼬리 위치(변위 공 밖)의 기여는 $c_{\rm vol}\rho_\tau^{24k+O(n^4)}R_{\rm tail}^{-k+O(n^4)}$ 이하이다. $R_{\rm tail}$이 크면 지수가 $-k$에 가까워 사라진다.
- (문제 58.1.2) 베셀 계의 성질 44.3.1(b)와 문제 57.2.3으로 $\mathcal{L}(W^\flat)\le\lambda_\tau^2d_I$.
- (문제 58.1.3) 형식 차수와 부피 한계: $0<d_\tau c_{\rm vol}\le b^{4r^2}$ (정리 45.2, 지수 $k,\dots,r-1$의 팩토리얼을 약분), $|\mathsf c_\tau(g)|\ge1/2$ ($\|g-1\|\le(200b^{20})^{-1}$), 그리고 $d_\tau\operatorname{vol}\{\|g\|\le Y\}\le Y^{9r^2}b^{99r^2}$. (카시미르 고윳값과 슈어 직교 관계라는 대학원 표현론이 쓰이며, 이 해설에서는 결과만 소개한다.)
- (문제 58.1.4~58.1.5) 잘린 상관과 전체 상관의 차이를 위치 공 위에서는 $b^{-12}d_I/\sqrt{d_\tau}$, 바깥에서는 $b^{-12}/d_\tau$로 누르고 $0\le J_0^\tau\le(1+O(b^{-10}))/d_\tau$를 얻는다. 잘림 꼬리 $\|W-W^\flat\|\le b^{-r^3f}\sqrt{d_I}$는 46장의 결과를 가져다 쓴다($f$는 무한 자리 개수이며 데이터에서 $f\ge4000n$).

### 3.2. 종단 그람 행렬 (§58.2)

마지막 성분 $c=p[\varrho]$가 잔여 등장 $\sigma\in G^{(\varrho)}$의 이중 잉여류 $H\sigma H$를 결정한다는 것이 이 절의 질문이다. 기준 평면 $(e_+,z)$($h(z,z)=-1$)에서 $|c|\ge1$일 때

$$\sigma_c=\begin{pmatrix}\bar c&\sqrt{|c|^2-1}\\-\sqrt{|c|^2-1}&-c\end{pmatrix}$$

로 정의한다(나머지 방향에서는 항등). **직접 확인해 보자**(원문 문제 58.2.1(i)). 형식을 $h(x,y)=x_1\bar y_1-x_2\bar y_2$로 두고 $s=\sqrt{|c|^2-1}$로 쓰면 열 1은 $(\bar c,-s)$, 열 2는 $(s,-c)$이다.

- 열 1의 노름: $|\bar c|^2-s^2=|c|^2-(|c|^2-1)=1$ (= $h(e_+,e_+)$).
- 열 2의 노름: $s^2-|c|^2=-1$ (= $h(z,z)$).
- 직교: $h(\text{열}1,\text{열}2)=\bar c\cdot\bar s-(-s)\overline{(-c)}=\bar cs-s\bar c=0$.

따라서 $\sigma_c$는 등장이다. 또 $\sigma_cz$는 열 2, 즉 $se_+-cz$이고 $Z_\varrho(\sigma_c)=h(\sigma_cz,z)=-c\cdot h(z,z)=c$이다. 원문은 나아가 $Z_\varrho(\sigma)=c$인 모든 $\sigma$가 $H\sigma_cH$에 속한다고 보인다($|c|<1$이면 $\sigma_{c/|c|}$를 사용, $|c|\le1$에서는 $\Xi_p=0$으로 정의된다).

**종단 텐서**: $\mathcal{T}_p(\sigma)=\int_GW^\flat(y)\otimes W^\flat((w_p\sigma)^{-1}y)^*\,dg(y)$, $\Xi_p=a(p)\mathcal{T}_p(\sigma_c)$, 스케일

$$a(p)=\frac{V_k}{d_I\sqrt{V_rV_{k-1}}}\,(|c|^2-1)_+^{(k-1)/2}\prod_{i<\varrho}|p[i]|^{d_i}.$$

- (문제 58.2.2~58.2.3) 마지막 층의 두 피벗 적분을 $H$-등변성으로 정리하고, $Z_\varrho(\zeta)=c$로 쪼개서 밀도 $d_{\rm top}(c)=\dfrac{2\pi^k}{(k-1)!}(|c|^2-1)_+^{k-1}$를 쓰면
$$\int_{\mathbb{C}}\phi(c)\,J_n^\tau(p[\varrho:c],q[\varrho:c])\,dc=\mathfrak{a}\,I_\varrho(p,q;\phi\circ Z_\varrho).$$
스칼라 인자의 일치는 $V_k/V_{k-1}=2\pi^k/(k-1)!$로 확인한다(정의 $V_\ell$의 $a=k-1$ 항이 정확히 이 값이다). 즉 **맨 위층 형식을 마지막 성분에 대해 적분하면 한 층 아래의 바닥 형식이 된다**([제52장](ch052-descent-along-a-common-entry.md)의 내림 정리의 실수 자리 최종판).
- (문제 58.2.4) **양의 준정부호성**: $J_n^\tau(p,q)=\langle\Xi_p,\Xi_q\rangle$이므로 같은 마지막 성분 $\mathbf c$를 가진 머리들 $p^1\mathbf c,\dots,p^N\mathbf c$에 대해 $\sum_{\alpha,\beta}J_n^\tau(p^\alpha\mathbf c,p^\beta\mathbf c)=\|\sum_\alpha\Xi_{p^\alpha\mathbf c}\|^2\ge0$. 적분하면 $\int\sum J_n^\tau\,d\mathbf c=\sum J_j^\tau(p^\alpha,p^\beta)$이므로 **아래층의 합 $\sum_{\alpha,\beta}J_j^\tau(p^\alpha,p^\beta)$도 비음수**이다.
- (문제 58.2.5) 공통 성분 $c_0$를 바꿀 때 그 합이 하반연속이다.

### 3.3. 정리 58.2.1 (실수 체 자료)

요약: (1) $J_j^\tau$가 가측이며 공통 대체로 얻은 함수가 적분 가능하고 푸리에 변환이 $\mathfrak aI_j(p,q;\psi(lZ_j))$ (정리 52.1.1과 일치); (2) 주파수 $l\neq0$에서 $|\cdot|\le\beta_\tau(l)\mathrm{wt}_j^\tau(p)\mathrm{wt}_j^\tau(q)$; 길이 $i+1$ 머리에서 $|J_{i+1}^\tau(p,q)|\le\beta_\tau(l)\mathrm{wt}\,\mathrm{wt}$, $l=p[i]^{-1}-q[i]^{-1}$; (3) 종단 형식은 연속이고 공통 마지막 성분 조각에서 PSD이며 $|c|\le1$에서 0; (4) 바닥에서 $0\le J_0^\tau\le(1+O(b^{-10}))/d_\tau$, $d_\tau c_{\rm vol}\le b^{4r^2}$, $d_\tau\operatorname{vol}\{\|g\|\le Y\}\le Y^{9r^2}b^{99r^2}$.

## 4. 직관과 비유

건물 맨 아래층(바닥)의 총 하중이 얼마인지 재고($\approx1/d_\tau$), 맨 위층에서는 "방마다 사람 수의 내적표"가 항상 양수 쪽에 놓인다는 보증을 만든다. 그 사이의 모든 층은 위층 표를 마지막 칸 좌표에 대해 적분하면 아래층 표가 된다는 사다리로 이어져 있다. 그람 표가 PSD라는 사실이 "부호의 보장"이므로, 훗날 그람 행렬식이 0 이상이라는 성질과 크기 상한을 비교하는 데 쓰인다.

## 5. 증명 전체에서의 위치

정리 58.2.1은 원문 "Used in"에 따르면 44장(정리 B의 베셀 포아송 급수 구성), 63장(문제 63.2.1), 64장, 65장(명제 65.5.1)에서 쓰인다. 즉 정리 B의 실수 자리 입력이다. 유한 자리 대응은 [제59장](ch059-free-integral-coordinates-at-the-finite-places.md)~[제61장](ch061-congruence-mass-and-the-saving-from-a-fixer.md)이다.

## 6. 믿고 쓰는 것

- 하리시찬드라 매개변수, 카시미르 고윳값 공식, 정리 45.2(형식 차수·슈어 직교), 정리 46.3.1과 46장의 절단 꼬리 한계는 앞 장과 [Liu]에서 가져온 입력이다. 이 장은 이를 "[Liu]의 정규화로" 사용한다고 밝힌다.
- 데이터 의존 사실($f\ge4000n$, 계수 $b^4$ 한계 등)은 37, 39장에서 온다.

## 7. 여담

원문은 Lean 쪽 대응을 isShell_dyadicShell, normalizedCellIntegral, formalDegree_mul_volume_ball_le 등으로 적고, 종단 그람 성분은 켤레가 되며 비교에서 주파수 부호가 바뀐다고 적는다(52장과 같은 규약 차이).[^1]

[^1]: "그람(Gram)"이라는 이름은 덴마크 수학자 Jørgen Pedersen Gram에서 온 것이다. 그람–슈미트 직교화로도 유명하다.
