# 제59장. 유한 자리의 자유 정수 좌표

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제58장. 실수 층 상한과 최종 그람 행렬](ch058-real-floor-bounds-and-terminal-gram-matrix.md) · 다음 장: [제60장. 유한 깊이 모멘트와 층 상한](ch060-finite-depth-moments-and-floor-bounds.md)

| 원제 | Free integral coordinates at the finite places |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030400--free-integral-coordinates-at-the-finite-places__workbook.html) |
| 체감 난이도 | ★★★★★ (국소체와 격자 언어. 확률 계산 문제 59.1.4는 고등학교 수준으로 따라갈 수 있다) |
| 증명에서의 역할 | 유한 자리(분해되거나 비분기인 소수들)에서 "정수 좌표를 자유롭게 쓸 수 있고, 합동 조건이 상관의 비소멸에서 어떻게 따라오는가"를 확립한다(정리 59.1.1, 59.2.1) |

## 1. 개요

실수 자리를 닫은 [제57장](ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md)~[제58장](ch058-real-floor-bounds-and-terminal-gram-matrix.md)에 이어, 이 장은 유한 자리 쪽 입력을 마련한다. 원문의 질문은 "두 개의 정수 틀이 합동(congruence) 조건까지 부과할 때 푸리에 반전에 쓸 수 있는 노름 올(norm fiber)이 얼마나 남는가?"이다. 두 부분으로 되어 있다. §59.1에서는 정수 격자의 기저를 적절히 바꿔 "자유 푸리에 좌표 $s_{\rm free}=k-18\varrho-41$개"를 확보하고 그 위의 노름 올 질량을 위에서 누른다(정리 59.1.1). §59.2에서는 "코셋(coset) 벡터" $W(g)\in\ell^2(K_M\backslash Z)$를 정의해 **상관이 0이 아니면 합동이 따라온다**는 사실을 이끌어 내고, 그에 따라 변위·궤도·단면 가정(정의 53.1.1, 55.1.1, 55.1.2)이 성립함을 보인다(정리 59.2.1).

## 2. 배경 지식

- **유한 자리의 환**: $E$는 CM 체, $\mathsf P$는 켤레에 닫힌 유한 자리 집합, $A=\prod_{v\in\mathsf P}E_v$, $O=\prod\mathcal{O}_{E_v}$(정수환의 곱). 각 켤레 궤도는 "분해(split)" 또는 "비분기(unramified)" 이차 대수이다. 직관: $\mathbb{Z}$ 위에서 소수 $p$ 근방을 확대해서 보는 $p$진 세계의 곱이며, "정수"는 이 세계에서 크기 $\le1$인 수이다.
- **크기 집합**: $R_i=\alpha_{\rm g}^{-i}O$. $i$가 클수록 분모를 더 허용한다. 손실 $\Lambda=2/\operatorname{mod}_A(\alpha_{\rm g})$.
- **주합동군**: $K_M=\{g\in K:(g-1)\mathfrak{L}\subset M\mathfrak{L}\}$. 격자 $\mathfrak L$를 안정시키는 군 $K$ 안에서 "$M$을 법으로 항등과 같은" 원소들의 군이다. 고등학교 식으로는 "$g\equiv1\pmod M$".

## 3. 상세

### 3.1. 크기 배율과 이중성 (문제 59.1.1)

- 체 인자에서 $\operatorname{mod}_A(\varpi_v)=q_v^{-1}$, 분해 쌍에서 값이 $(m_1,m_2)$이면 $q_v^{-m_1-m_2}$이다. 따라서 $\operatorname{mod}_A(M)=M^{-2f}$ ($2f=[E:\mathbb Q]$). 이것이 [제56장](ch056-shell-sums-and-head-weights.md)에서 본 "$\operatorname{mod}_A(g_*)=M^{-2f}$"의 출처이다.
- $O$는 $\psi$에 대해 자기 자신의 소멸자이고, $\psi(x+\bar x)=1$이 모든 $x\in A$에서 성립한다. 또 합이 1인 정수 $a_{\rm tr}$와 기울어진 정수 직선의 단위 생성원이 있어 [제50장](ch050-a-frame-through-one-floor.md)의 트레이스 분해가 측도를 보존한다.

### 3.2. 정수 기저로의 변환 (문제 59.1.2, 59.1.3)

격자 기저에서 $x_0$ 열은 $x_0/\bar\pi+z/N$으로 바뀌어 있고 이 열과 $z$의 그람 행렬은 $\begin{pmatrix}0&-1\\-1&-N\end{pmatrix}$이다. 합이 1인 정수 $a_{\rm tr}$을 이용해 이를 정수적으로 **쌍곡 쌍**으로 바꿀 수 있다. 또 정규직교 쌍 하나도 단위 노름의 전사성과 $a_{\rm tr}$로 쌍곡 쌍으로 바꿀 수 있다(힌트: 정수 등방 벡터와 짝짓기가 1인 다른 정수 벡터를 잡고, 등방 벡터의 배수를 더하면 둘째 벡터의 노름이 트레이스만큼 바뀐다). 이런 변환은 벡터 하르 측도를 보존한다.

공통 정규직교 부분에서 $3\varrho+6$개의 쌍을 쌍곡 쌍으로 바꾼 뒤 남은 정규직교 좌표 $k-(6\varrho+13)$개를 센다. 데이터에서 $k\asymp x^5$, $\varrho=O(\sqrt x)$이므로 계수 $6\varrho+14$인 서로소 블록 두 개가 들어가고, 이를 모든 층에 대해 한 번만 예약한다. 블록 밖의 정규직교 좌표가 이루는 공간 $X'$의 계수가 $s_{\rm free}=k-18\varrho-41$이다.

### 3.3. 직접 계산: 최소 값매김의 기댓값 (문제 59.1.4)

예약 블록에서 노름 밀도를 계산할 때, 두 좌표를 독립적이고 균등한 정수로 잡아 둘의 값매김(valuation) 중 최소값 $J_{\rm val}$를 쓴다. 잔여체 크기를 $Q$라 하자.

**(i)** 한 좌표가 $\varpi^t$로 나누어떨어질 확률이 $Q^{-t}$이므로, 두 독립 좌표가 모두 $\varpi^t$의 배수일 확률은 $\Pr(J_{\rm val}\ge t)=Q^{-2t}$. 정확히 $t$일 확률은 $Q^{-2t}-Q^{-2t-2}$이고

$$\mathbb{E}(Q^{J_{\rm val}})=\sum_{t\ge0}Q^t(Q^{-2t}-Q^{-2t-2})=(1-Q^{-2})\sum_{t\ge0}Q^{-t}=\frac{1-Q^{-2}}{1-Q^{-1}}=1+Q^{-1}.$$

**(ii)** 지수를 $L$에서 자르면 $J_{\rm val}\wedge L$이고 $t=L$일 확률은 $Q^{-2L}$(원자). 따라서

$$\mathbb{E}(Q^{J_{\rm val}\wedge L})=(1-Q^{-2})\sum_{t<L}Q^{-t}+Q^{L}Q^{-2L}=(1+Q^{-1})(1-Q^{-L})+Q^{-L}=1+Q^{-1}-Q^{-L-1}.$$

$L=2$에서 $Q=3$이면 $1+\tfrac13-\tfrac1{27}=\tfrac{35}{27}$, $Q=9$이면 $1+\tfrac19-\tfrac1{729}=\tfrac{809}{729}$로 원문 값과 일치한다.

이 계산이 말해 주는 것은 "노름 밀도의 평균이 $1+Q^{-1}$ 정도로, 1에서 크게 벗어나지 않는다"는 점이다.

### 3.4. 노름 올의 질량 한계 (문제 59.1.5, 정리 59.1.1)

위 계산을 블록의 쌍 수 $b_{\rm pair}=3\varrho+7$로 일반화하면 정규화 합동 밀도가 모든 노름에서 $(1-Q^{-(2b_{\rm pair}-1)})^{-1}$ 이하이고, 모든 켤레 궤도에 대한 곱은 $\zeta_O(3\varrho+5)$ 이하이다. 여기서 $\zeta_O(s)=\sum_{\mathfrak b}[O:\mathfrak b]^{-s}=\prod_v(1-q_v^{-s})^{-1}$로, 정수 아이디얼에 대한 제타합이고 $s\ge2n$에서 $\zeta_O(s)\le2$이다(문제 37.3.3, 37.3.4). 크기 $i$ 상자 $R_i^B$의 올 질량은 $2\operatorname{mod}_A(\alpha_{\rm g})^{-i(|B|-1)}$ 이하이다.

**정리 59.1.1**: 정수 기저 변환으로 정의 51.1.1의 유한 기저를 택할 수 있고, 예약 블록($B$, 계수 $2(3\varrho+7)$)에서 정규화 노름 올이 모든 노름에서 존재하며 위의 질량 한계가 성립해서 정의 51.1.2의 슬라이스 크기 한계가 $C=4$, $L_{\rm box}=\Lambda$로 성립한다.

### 3.5. 코셋 벡터와 합동 (§59.2)

**$\mathcal{N}_a$의 정수 좌표**: $n_0v'_{a+1}=v'_{a+1}+\eta+\lambda_{\rm col}v_{a+1}$일 때 유니터리성에서 $\operatorname{Tr}(\lambda_{\rm col})=-h(\eta,\eta)$이다. $\beta_{\rm int}=\lambda_{\rm col}+a_{\rm tr}h(\eta,\eta)$로 놓으면 기울어진 변수가 되어 하르 측도가 보존되고, 정수 열이 $M$으로 나뉘는 것은 $\eta,\beta_{\rm int}$가 $M$으로 나뉘는 것과 동치이다. 이로부터

$$m_{\mathcal U}:=\nu_{<\varrho}(\mathcal U\cap K_M)=\prod_{a<\varrho}\mathfrak m_a(M)=M^{-f\varrho(2k+2\varrho+1)}\quad(59.2.1)$$

($\sum(d_a+\tfrac12)$를 더한 것).

**코셋 벡터**: $K_M\subseteq Z\subseteq K$인 부분군 $Z$에 대해 $W(g)\in\ell^2(K_M\backslash Z)$를 $W(g)_{K_Mc}=\chi_M(gc^{-1})$로 정의한다(식 59.2.2). 여기서 $\chi_M(uk)=\psi_{\mathcal U}(u)$ ($k\in K_M$), $\mathcal{U}K_M$ 밖에서는 0이다. $m_Z=\mu(Z)\mu(K_M)/m_{\mathcal U}^2$.

- (문제 59.2.1) $W$가 잘 정의되고 국소상수이며 좌 $\mathcal U$-등변, 우 $K_M$-불변, 우 $Z$-공변이다. 각 코셋 좌표의 지지가 몫 질량 $\mu(K_M)/m_{\mathcal U}$를 갖고 서로 같거나 소이며 중복도가 $[\mathcal U\cap Z:\mathcal U\cap K_M]\le1/m_{\mathcal U}$. 결론 $m_{\mathcal U}\mathcal L(W)\le m_Z$.
- (문제 59.2.2) $\langle W(g),W(g\gamma)\rangle\ne0$이면 어떤 $u,u'\in\mathcal U$에 대해 $ug,u'g\gamma$가 같은 우측 이동 $K_Mc$에 있다. 즉 $\gamma\in\mathcal X=\bigcup g^{-1}\mathcal UgK_M$이고 $(u'g\gamma-ug)/M$이 정수 성분을 갖는다. 즉 **상관의 비소멸 $\Rightarrow$ 합동**이다.
- (문제 59.2.3) 활성점에서 접두곱이 정수 $D_a(p)\in O$이고 $D_a(p)\,g^{-1}v'_{a+1}\in\mathfrak L$ (식 59.2.3). 이로부터 안정 상 $\mathfrak d_a(g,g\gamma)$가 완전 분수 $O$-아이디얼이 되고, $\alpha_{\rm g}^2\in\mathfrak d_a$ ($a<j$)를 얻는다.
- (문제 59.2.4~59.2.6) 위를 이용해 변위 자료, 궤도 이동 한계, 중심 단면 한계를 확인한다.

**정리 59.2.1**: 활성점에서 머리 게이지가 정의 53.1.1을 만족하고, 머리 게이지에서 정의 55.1.1, 55.1.2의 한계가 성립한다.

## 4. 직관과 비유

시계의 눈금판에서 "3시와 같은 위치"를 판단하는 상황과 닮았다. 두 개의 정수 틀이 서로 눈금 하나 차이 이내(합동)에서만 상관을 가질 수 있다는 것이 코셋 벡터의 의미이다. 코셋 벡터는 "눈금판의 각 칸에 해당하는 좌표"이고, 두 틀이 서로 다른 칸에 있으면 내적이 0이다. 그래서 0이 아닌 상관만 세면 되고, 그 개수는 칸 수($\mu(Z)/\mu(K_M)$) 이하이다.

## 5. 증명 전체에서의 위치

- 정리 59.1.1은 60장(문제 60.1.6)에서, 정리 59.2.1은 60장에서 쓰인다. 정의 59.2.1의 불변성은 60, 61, 62, 63장에서 되불린다.
- 이 장은 유한 자리 쪽 "정리 B 입력"의 첫 단추이며, 이어 [제60장](ch060-finite-depth-moments-and-floor-bounds.md)에서 깊이 모멘트와 바닥 한계를 완성하고, [제61장](ch061-congruence-mass-and-the-saving-from-a-fixer.md)에서 합동 질량과 고정자(fixer)의 이득을 다룬다.

## 6. 믿고 쓰는 것

- 정수 쌍곡 기저와 완성(filling) 격자의 구체 구조, 각 켤레 궤도가 분해/비분기라는 사실, 정수의 이중성(트레이스 이중 격자가 역 차이식)은 [Liu]에 의지한다(원문: "[Liu]").
- 정의 43.4.1, 43.4.3, 37.3.1과 문제 37.2.3(주합동 $M$ 위의 소수가 분해 쌍으로 나타남), 37.3.3, 37.3.4의 데이터 사실이 입력이다.
- 소수 $p$ 근방 국소 이론의 기초 사실(기본 인자 정리, 국소 하르 측도)은 표준 이론이다.

## 7. 여담

원문은 Lean 쪽에서 exists_isFillingData(유한 채움), exists_stableProducts_eq_unit_mul_integers, pairingNormSq_mul_le_massRatio 등을 대응으로 적는다.[^1]

[^1]: "코셋(coset)"은 군을 부분군으로 나눈 조각이다. 정수를 $5$로 나눈 나머지에 따라 $\{5k\}, \{5k+1\},\dots$로 나누는 것이 가장 쉬운 예이다.
