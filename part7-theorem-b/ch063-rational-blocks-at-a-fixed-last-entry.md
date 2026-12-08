# 제63장. 고정된 마지막 성분에서의 유리 블록

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제62장. 마지막 올과 그 그람 행렬](ch062-the-last-fiber-and-its-gram-matrix.md) · 다음 장: [제64장. 열린 세포와 지겔 공식](ch064-the-open-cell-siegels-formula-and-poisson-summation.md)

| 원제 | Rational blocks at a fixed last entry |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030650--rational-blocks-at-a-fixed-last-entry__workbook.html) |
| 체감 난이도 | ★★★★★ (아이디어는 "합동류별 제곱합 부등식"이지만 설정이 매우 두껍다) |
| 증명에서의 역할 | 유리수 "블록"들의 제곱 노름 합을, 62장의 유한 그람 행렬 값으로 위에서 누르는 정리 63.1.1 |

## 1. 개요

이 장은 62장에서 만든 유한 그람 행렬(위치 $\mathsf P$에서의 국소 정보)이 **유리수 쪽 블록**(rational block)들의 크기를 어떻게 위에서 제어하는지를 보인다. 마지막 성분 $t$를 고정하고, 원소 $\gamma$를 "머리(head) 성분들 $p$, 마지막 성분 $t$, 나머지 $\sigma$"로 분해한 다음, 같은 $t$를 가진 모든 블록의 제곱 노름의 합 $\sum\|B\|^2$이

$$\frac{r_{\rm norm}^2A_t\,m_Z}{D_{\rm fin}}\sum\|B_{c,c',s,\sigma}\|^2\ \le\ \sum_c\sum_{y^*y=\beta_t}\phi_t(h_c^{-1}y)$$

로 눌린다는 것이 정리 63.1.1이다. 우변은 이차곡면 위 유리점들에서의 어떤 시험 함수의 합이다. 이렇게 하면 "행렬식(그람 행렬식)의 크기"를 곡면 위의 점 세기와 적분으로 바꾸어 이후([제64장](ch064-the-open-cell-siegels-formula-and-poisson-summation.md), [제66장](ch066-positive-type-and-the-bootstrap-the-second-moment.md))에서 지겔 공식이나 이차 모멘트로 평가할 수 있다.

이 장 역시 대학원 수준(유니터리군, 아델, 하르 측도)이라, 아래에서는 구조와 아이디어를 위주로 설명하고 고등학교 수준 유비로 풀 수 있는 부분만 계산해 보인다.

## 2. 배경 지식

### 2.1. 피벗과 LU 분해

선형대수를 배웠다면 가우스 소거법을 기억할 것이다. 행렬 $\gamma$의 왼쪽 위 $j\times j$ 소행렬식을 **선행 주소행렬식**(leading minor) $\langle\gamma\rangle_j$라 하고 $\langle\gamma\rangle_0=1$로 둔다. 이것들이 모두 0이 아니면 $\gamma$를 (아래삼각)$\times$(대각)$\times$(위삼각)으로 분해할 수 있고, **피벗**(pivot) 은

$$p[a]=\frac{\langle\gamma\rangle_{a+1}}{\langle\gamma\rangle_a}$$

이다. 원문이 쓰는 분해 $\gamma=v^{-1}w_p\sigma v'$는 이 일반화이다. 여기서 $v,v'$는 (위삼각 같은) 유니포텐트 $\mathcal U(F)$의 원소, $w_p$는 피벗 $p$를 담은 바일 원소, $\sigma$는 "나머지"이다.[^1]

**작은 예.** $\gamma=\begin{pmatrix}2&1\\4&5\end{pmatrix}$이면 $\langle\gamma\rangle_0=1$, $\langle\gamma\rangle_1=2$, $\langle\gamma\rangle_2=\det\gamma=6$이므로 피벗은 $p[0]=2/1=2$, $p[1]=6/2=3$이다. 실제로

$$\begin{pmatrix}2&1\\4&5\end{pmatrix}=\begin{pmatrix}1&0\\2&1\end{pmatrix}\begin{pmatrix}2&0\\0&3\end{pmatrix}\begin{pmatrix}1&1/2\\0&1\end{pmatrix}$$

이다. 가운데 대각 성분이 피벗 2, 3이다. 원문 §63.1은 "마지막 성분 $t$는 마지막 소행렬식과 그 앞의 비 $t=\langle\gamma\rangle_{\varrho+1}/\langle\gamma\rangle_\varrho$"라는 같은 이야기를 한다.

### 2.2. 서로소 좌표 위의 제곱합

벡터의 노름 제곱은 좌표 제곱의 합이므로, 일부 좌표만 골라 제곱을 더하면 전체 노름 제곱 이하이다. 이 장의 부등식 (63.1.2)는 "서로 다른 환원 $s$마다 **서로소인 좌표 집합**을 배정하면 $\sum_s\|B_s\|^2$가 한 텐서의 노름 안에 들어간다"는 형태이다. 예를 들어 $v=(3,4,12)$에서 첫 두 좌표만 보면 $9+16=25\le 9+16+144=169$이다. 사소하지만 이 장의 논법의 뼈대다.

### 2.3. 앞 장의 입력

62장의 이차곡면 $\mathcal Q$, 궤도 텐서 $A_p(u)$, 보조정리 62.3.1(고정자 평균)을 그대로 쓴다. 58장의 실수 쪽 그람 행렬(정리 58.2.1), 44장의 진폭(amplitude), 61장의 고정자(fixer) 리프트 등도 인용한다. 이 장은 정의가 많으므로 원문 §63.1의 서두 설정을 먼저 읽기를 권한다.

## 3. 상세

### 3.1. 블록 분해와 마지막 성분의 크기

**유리 분해.** 선행 소행렬식이 모두 0이 아닌 $\gamma\in U(Y_0)(F)$는 $\gamma=v^{-1}w_p\sigma v'$로 유일하게 쓰인다. 유한 자리에서는 모든 피벗이 단위이면 인자들이 정수적이다. $t=h(\sigma z,z)$, $y=\mathrm{pr}_{X_0}(\sigma z)$라 하면 $y^*y=\beta_t=t\bar t/N-N$이다(62장의 이차곡면). $X_0$가 무한 자리에서 양의 정부호이므로 모든 복소 매장 $\tau$에서 $|\tau(t)|>N$이다.

**유한 집합 $\mathcal E$ 와 하나의 $\mathsf P$.** 비영인 절단항에 나타날 수 있는 피벗들과 마지막 성분들은 유한 개의 대수적 정수에 대한 유계 조건 아래 있으므로 유한 집합 $\mathcal E\subset E^\times$에 들어간다. 이 집합이 단위가 아닌 자리를 모두 포함하도록 하나의 유한 자리 집합 $\mathsf P$를 잡고, 61장 정리 61.3.1로 하나의 $Z$를 고른다. 이 선택이 "모든 머리에 대해 한 $\mathsf P$"를 쓰게 해 준다.

### 3.2. 환원이 좌표를 고른다 (문제 63.1.1)

환원(reduction) $s$는 유한 텐서의 좌표 $(\zeta_{\rm L},\zeta_{\rm R})$ 중 $\zeta_{\rm L}\zeta_{\rm R}^{-1}\in\tilde sK_M$인 것을 고른다. 우측 $K_M$-불변성으로

$$A_p(u)_{\zeta_{\rm L},\zeta_{\rm R}}=\kappa_\varrho(p,1)\,\mu(K_M)\,\mathrm{Kl}(g_p,\tilde s)\qquad(63.1.1)$$

이다. 여기서 $\mathrm{Kl}$은 지표 $\chi_M$의 합(클루스터만 합과 같은 모양의 지표합)이다. 또 $Z/K_M$에서 이 관계를 만족하는 좌표의 수는 각 $s$마다 $[Z:K_M]$이고, 서로 다른 $s$의 좌표 집합은 서로소이다. 후자가 2.2절의 "서로소 좌표"를 준다.

### 3.3. 진폭 합과 클루스터만 합 (보조정리 63.1.1, 문제 63.1.2)

보조정리 63.1.1은 [Liu]에서 가져온 근사·절단 공식들이며 증명 없이 인용된다. 내용은 (a) 유리 유니포텐트에서 $\mathcal U\cap K_M$ 몫으로 가는 사상이 전사이고 섬유가 $v\Gamma_c^{\mathcal U}$라는 것, (b) 유한 조건이 $\mathsf P$ 밖의 정수성과 $n_{\rm L}^{-1}g_pn_{\rm R}\in\tilde sK_M$과 동치라는 것, (c) 계급 절단 분할 $\sum_\eta u_c(\eta_\infty g_\infty)=1$과 절댓값 적분의 유한성, (d) 곱 공식으로부터 $\psi_\infty(v)^{-1}=\chi_M(n_{\rm L})$ 이라는 것이다. 이들로 문제 63.1.2는

$$B_p=\mathrm{Kl}(g_p,\tilde s)\,\mathcal T_p^\infty(\sigma)$$

를 얻는다. 이로써 **블록 진폭 = (유한 클루스터만 합) $\times$ (실수 궤도 텐서)** 가 된다. 합과 적분의 교환은 토넬리(Tonelli) 정리로 정당화한다.

### 3.4. 서로 다른 쌍은 서로 다른 우측 잉여류 (문제 63.1.3)

같은 $(c,y,t)$ 위의 서로 다른 쌍 $(c',\sigma)$가 서로 다른 우측 잉여류 $K_Mu$를 주어야 보조정리 62.3.1을 쓸 때 중복 계산이 없다. 원문은 소스 준위로의 당김(pullback)이 소스 수준이고 그 유리 계급 안정자가 자명하다는 사실(정의 43.4.3)로 이를 보인다. 이것이 §63.2의 "왜 이렇게?" 문제의 답이기도 하다.

### 3.5. 머리 인자의 소거 (문제 63.1.4)

실수 자리의 스케일 $R_{\tau j}$와 상수 $c_G$, $d_B$ 등으로 $\alpha_\infty(p,t)$를 정의하면 놀랍게도

$$\alpha_\infty(p,t)\,\kappa_\varrho(p,1)=r_{\rm norm}\sqrt{A_t}$$

로 **머리 $p$에 의존하는 인자가 모두 소거**된다(각 피벗에 곱 공식 적용). 그래서 $p$에 대한 합을 먼저 하면 선택된 좌표에서 $\mu(K_M)r_{\rm norm}\sqrt{A_t}\,B_{c,c',s,\sigma}$가 되고, 그람 수축을 전개하면 (63.1.2):

$$[Z:K_M]\mu(K_M)^2r_{\rm norm}^2A_t\sum_s\|B_{c,c',s,\sigma}\|^2\le\mathcal H_{R_t}(u)$$

를 얻는다. 여기서 $A_t=\prod_\tau(|\tau(t)|^2-N^2)^{k-1}$이다.

### 3.6. 질량 항등식 (문제 63.1.5)

$\bar R_0$ (환원된 정수 베셀 부분군)가 환원된 유니포텐트 부분과 정부호 부분의 곱이고 교집합이 자명함을 보이고, 각 인수를 지수로 표현하면

$$\mu_H(H_0)\,\mu(K_M)^2\,[Z:K_M]=\frac{m_Z}{D_{\rm fin}}$$

이 된다. 부등식 (63.1.2)의 상수를 체(sieve)의 정규화로 바꿔 주는 계산이다. 계산 자체는 하르 질량을 지수로 바꾸는 것뿐이다.

### 3.7. 정리 63.1.1

같은 $(c,y,t)$ 위의 모든 $(c',\sigma)$에 대해 (63.1.2)를 합하고, 서로 다른 우측 잉여류이므로 보조정리 62.3.1을 써서 $\Psi_t$로 위에서 누른다. 이어 $c$와 $y$에 대해 합하며 $\phi_t(u_0)=\mathbf 1_{\text{integral off }\mathsf P}\Psi_t(e_{t_{\mathsf P}}((u_0)_{\mathsf P}))$를 시험 함수로 쓴다. 결과가 정리 63.1.1이고, 부가적으로 국소 시험의 적분이 $\sum_{p,q}R_t(p,q)L_{t_{\mathsf P}}(p,q)$ (62장의 밀도)임을 준다.

## 4. 직관과 비유

큰 도서관에서 장서 하나하나(블록)가 서로 다른 서가 구간(서로소인 좌표 집합)에 꽂혀 있다고 하자. 모든 서가의 총 무게(그람 수축)는 알고 있다면, 각 책의 무게의 제곱을 더한 값은 그 총량을 넘을 수 없다. 이 장은 "책마다 다른 서가 구간을 배정한다"는 것(서로 다른 환원·서로 다른 우측 잉여류)을 엄밀히 하고, 책 무게에 붙는 번거로운 환산 상수가 머리 $p$와 무관하게 정리됨을 보인 것이다.

## 5. 증명 전체에서의 위치

- 입력: [제62장](ch062-the-last-fiber-and-its-gram-matrix.md)의 보조정리 62.3.1·문제 62.3.4, 정리 58.2.1, 59장의 격자와 코세트 벡터, 61장 정리 61.3.1.
- 출력: 정리 63.1.1은 [제64장](ch064-the-open-cell-siegels-formula-and-poisson-summation.md) 문제 64.4.1과 [제66장](ch066-positive-type-and-the-bootstrap-the-second-moment.md)에 쓰인다. 문제 63.1.2는 [제65장](ch065-the-sieve-over-the-entries.md)에서도 쓰인다.
- 정리 B 안에서의 역할은 "유리 블록의 노름 제곱합 $\le$ 곡면 위 점 합"이라는 부등식을 제공하는 것이다.

## 6. 믿고 쓰는 것

- 보조정리 63.1.1의 근사·절단 공식, 유니포텐트의 유리 분해의 유일성, 유한 자리에서의 정수적 소거, 격자 동일시는 모두 [Liu]에서 인용한다.
- Lean 형식화 이름으로 `scaledOrbitalIntegral_smul_eq_cosetAmplitude`, `mul_sum_norm_sum_cosetAmplitude_sq_le_fiberPairing`, `gramScalar_mul_headDensity`가 원문에 언급된다.

[^1]: 이 해설은 원문의 정확한 정의(에르미트 공간의 베셀 짝짓기 행렬)를 단순화해 일반 행렬의 LU 분해에 비유했다. 실제 군은 유니터리군이다.
