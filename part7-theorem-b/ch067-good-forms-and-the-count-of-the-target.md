# 제67장. 좋은 형식과 목표 공간의 개수

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제66장. 양의 형과 부트스트랩: 2차 모멘트](ch066-positive-type-and-the-bootstrap-the-second-moment.md) · 다음 장: [제68장. 정리 A: 짧은 형식](../part8-theorem-a/ch068-theorem-a-short-forms.md)

| 원제 | Good forms and the count of the target |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T052100--good-forms-and-the-count-of-the-target__workbook.html) |
| 체감 난이도 | ★★★★☆ (유한군 표현론 기초가 필요; 작은 예는 계산 가능) |
| 증명에서의 역할 | 정리 B의 나머지 두 입력, 곧 "좋은 형식으로 줄여도 근-등장성이 거의 유지됨"(정리 67.2.2)과 "목표 공간의 차원 상계 $d_T\le|\bar G|\cdot\deg\cdot\mathrm{mass}_r$"(정리 67.3.1) |

## 1. 개요

정리 B(43장)는 스케일된 푸앵카레 사상 $\mathcal P^\circ$에 대한 세 가지 추정에서 나온다. (1) $\bar G$ 위의 2차 모멘트(66장), (2) $e_0\mathcal P^\circ$가 **근등장사상**(near isometry)이라는 것, (3) 목표 공간 차원 $d_T$의 상계. 이 장은 (2)와 (3)을 증명한다.

- (2)는 $\mathcal P^\circ$를 "좋은 형식"(good forms)으로 잘라 내는 사영 $e_0$가 거의 아무것도 잃지 않음을 보인다. 잃는 양은 베셀 표현(Bessel representation)과의 **자취**(trace)로 측정되고, 켤레 평균이 작아서 작다.
- (3)은 정부호 공간 $W_m$ 위의 류(class) 개수 세기로, 준위가 자유(free)이므로 $d_T\le|\bar G|\cdot\deg\cdot\mathrm{mass}_r$.

## 2. 배경 지식

### 2.1. 중심 멱등원과 "몫"

유한군 $H$의 군환 $\mathbb C[H]$의 원소 $g=\sum_tg(t)t$가 **중심 멱등원**(central idempotent)이라 함은 $g^2=g$이고 $t\mapsto g(t)$가 류함수인 것이다. 어떤 유니터리 표현에서도 $g$는 직교 사영으로 작용한다. 항등원 계수 $g(1)$을 **몫**(share)이라 부르는데, $g(1)=\dim(g\,\mathbb C[H])/|H|$로, 정규 표현 중 $g$가 남기는 비율이다(문제 67.1.3). $1-g$도 중심 멱등원이다.

### 2.2. 근등장사상

선형사상 $L:\mathcal X\to\mathcal Y$가 오차 $\varepsilon$의 근등장사상이라 함은 모든 부분공간 $Z$에 대해 $\dim Z-\varepsilon\dim\mathcal X\le\|L\,\mathrm{pr}_Z\|^2$인 것이다. "길이를 거의 보존하는 사상"이다. $\|L^*L-1\|^2\le\varepsilon^2\dim\mathcal X$이면 성립한다(문제 9.3.1).

## 3. 상세

### 3.1. 중심 멱등원과 몫 (§67.1)

레이블 $c$의 멱등원 $e_c$의 몫은 $\Xi_c(1)^2/|\mathrm{GL}_r(k_w)|$이다. 그린(Green)의 차수 공식에서 $\mathrm{Re}\,d\ge0$이고 $|d|^2/|\mathrm{GL}_r(k)|\ge(1-r/q)/q^r$이다. $r=2$이면 차수는 $k$에 근이 둘인 레이블에서 $q+1$, 기약인 레이블에서 $q-1$이다.

**문제 67.1.2 (직접 확인).** $\mathrm{GL}_2(\mathbb F_3)$의 위수는 $(9-1)(9-3)=48$이다. 레이블 $X^2+2=X^2-1$은 $\mathbb F_3$에 근 $\pm1$이 둘이므로 차수 $q+1=4$, 몫 $16/48=1/3$. 기약 레이블은 차수 $q-1=2$, 몫 $4/48=1/12$이고 $1/12\ge(1-2/3)/9=1/27$이다. 근 1이 없는 세 레이블은 $X^2+1$, $X^2+X+2$, $X^2+2X+2$이다(문제 67.1.1의 근의 위수 표). 셋 모두 기약이므로 몫이 각각 $1/12$이고, 합은 $1/4$로 원문과 일치한다.

**문제 67.1.4와 데이터의 멱등원.** $i=0,1$마다 "어떤 $c_w$도 $z^{q_2}=1$인 근 $z$를 갖지 않고 어떤 $c_w$는 위수 $p_i^r-1$인 근을 가진 기약"인 레이블 가족에 대한 $\bigotimes_we_{c_w}$를 합해 $g_i$를 만든다. $g_0\otimes g_1$이 $H(Y_0)$ 위에서 $e_0$로 작용한다. 빠진 몫을 $\beta_i=(1-g_i)(1)$이라 하면, 개수 추정 $|A|m'\ge1-\varepsilon'$, $|B|m'\le\eta$와 $(1-\varepsilon')^f\ge1-f\varepsilon'$으로

$$\beta_i\le f\varepsilon'+\eta^f,\qquad\varepsilon'=\frac{1+q_2+2r}{q},\ \eta=\exp\Bigl(-\frac{c_*}{r^2\log q}\Bigr).$$

이다. 즉 "나쁜 레이블이 차지하는 비율"이 $b$의 큰 음의 거듭제곱으로 작다.

**문제 67.1.5.** 직교 사영 $p$와 연산자 $q'$에 대해 $\|(1-pq')L\|^2\le\|(1-p)L\|^2+\|(1-q')L\|^2$. $1-pq'=(1-p)+p(1-q')$로 쪼개 서로 직교하는 두 조각으로 보면 된다. 두 사영을 합칠 때 쓰는 보조 도구이다.

### 3.2. 베셀 부분군 위의 자취 (§67.2)

**명제 67.2.1 (베셀 자취).** $s\in\bar G$의 $\bar G_0$ 성분 또는 $\bar G_1$ 성분이 1이면 $\mathrm{tr}\,\rho_{\rm Bes}(s)=D_X\psi_{\mathcal U}(s)$.

**켤레 평균.** 유한군 $H$ 위의 함수 $\psi$의 켤레 평균은 $\psi^\natural(s)=|H|^{-1}\sum_y\psi(ysy^{-1})$이다.

**문제 67.2.3 (직접 계산).** $S_3$에서 $\varphi(1)=1$, $\varphi((12))=-1$, 나머지 0. 항등원은 자기 자신만이 켤레이므로 $\varphi^\natural(1)=1$. 호환(transposition) 3개 $(12),(13),(23)$는 한 켤레류이므로 켤레 평균은 $(−1+0+0)/3=-1/3$이고, 3-사이클은 0이다. 그러므로

$$\sum_s|\varphi(s)|^2=1+1=2,\qquad\sum_s|\varphi^\natural(s)|^2=1+3\cdot\tfrac19+0=\tfrac43.$$

켤레 평균을 하면 제곱합이 줄어든다. 이 장의 핵심 사실은 베셀 지표 $\psi_{\mathcal U}$에 대해 이 제곱합이 $O(1)$이라는 따름정리 67.2.1(=정리 61.4.1)이다. 그래서 몫이 작은 멱등원 $g$와의 자취는 $D_X\sqrt{g(1)}$ 정도로 작다(문제 67.2.6).

**정리 67.2.2 (좋은 형식).** 중심 멱등원 $g'_i\in\mathbb C[\bar G_i]$, $e=\rho(g'_0\otimes g'_1)$, $\beta'_i=(1-g'_i)(1)$이라 하자.

- (a) $\|(1-e)\mathcal P^\circ\|^2\ll D_X(\delta+\sqrt{\beta'_0}+\sqrt{\beta'_1})$,
- (b) $e\mathcal P^\circ$는 오차 $O(\delta+\sqrt{\beta'_0}+\sqrt{\beta'_1})$의 근등장사상,
- (c) 특히 $e_0\mathcal P^\circ$는 오차 $O(b^{-4})$의 근등장사상.

증명 뼈대(문제 67.4.1): 한 소수씩 다룬다. 한 소수에서의 손실 $\|\rho(1-g)\mathcal P^\circ\|^2$은 $\mathrm{tr}(\mathcal K_{\cdot})$에 대한 $(1-g)$ 가중합이다. 이를 $\rho_{\rm Bes}$ 부분(자취가 $D_X\psi_{\mathcal U}$)과 오차 $\delta$ 부분으로 나누고, 베셀 부분은 켤레 평균을 취해 코시-슈바르츠로 $\sqrt{g(1)}$이 나온다. 두 소수는 문제 67.1.5로 합친다. 스트립(strip) 추정 $\delta=O(b^{-4})$는 정리 47.3.3에서 온다.

**문제 67.2.2(자유성).** 정부호 공간에서 $K$가 어떤 갈라지는 자리에서 $1+pM_n(\mathbb Z_p)$로 사상되면($p$ 홀수) $\Gamma\cap hKh^{-1}=\{1\}$이다. 핵심 사실은 $A\ne1$, $A\in1+pM_n(\mathbb Z_p)$에서 $v_p(A^j-1)=v_p(A-1)+v_p(j)$이므로, 유한 위수 원소는 자명해야 한다는 점이다. 그래서 준위 $K'$에서 모든 안정자가 자명하고 "자유"이다.

### 3.3. 목표 공간 개수 (§67.3)

**문제 67.3.1 (직접 풀이).** $E=\mathbb Q(\mathrm i)$, 계수 1 유니터리군, 격자 $\mathbb Z[\mathrm i]$의 준위 $K$에서 류수 1, 안정자 $\mu_4=\{1,\mathrm i,-1,-\mathrm i\}$, 질량 $\mathrm{mass}_1=1/4$. 갈라지는 소수 $13=(3+2\mathrm i)(3-2\mathrm i)$에서 $w=(3+2\mathrm i)$로 보면 $3+2\mathrm i\equiv0$이므로 $\mathrm i\equiv-3/2\equiv-3\cdot7=-21\equiv5\pmod{13}$이다($2^{-1}=7$). 실제로 $5^2=25\equiv-1$ ✓. 따라서 $\mu_4$의 축소는 $\{1,5,-1,-5\}=\{1,5,12,8\}$이다. 1로 축소되는 단위가 $1$뿐이므로 "1로 축소되는" 준위(주 준위)에서의 류수는 $|\mathbb F_{13}^\times|/|\mu_4|=12/4=3$이고, 이는 $|\bar G|\cdot\mathrm{mass}_1=12\cdot\tfrac14=3$ 과 일치한다(문제 67.3.1; 힌트: 류는 $\mu_4$-궤도). 일반 정리가 이 모양이다.

**문제 67.3.2.** (a) $K'\subseteq K$이면 $\sum_{[h]\in\Gamma\backslash G_f/K'}1/|\Gamma_h(K')|=[K:K']\sum_{[h]\in\Gamma\backslash G_f/K}1/|\Gamma_h(K)|$ (궤도-안정자). (b) 모든 안정자가 자명이면 $\Gamma$-등변 함수의 공간의 차원은 $|\Gamma\backslash G_f/K'|\cdot\dim A$. (c) 주 준위 $K'$에서 $[K:K']=|\bar G|$이고 류수는 $|\bar G|\cdot\mathrm{mass}_r$.

그러면 $\dim H(W_m)=|\bar G|\cdot\mathrm{mass}_r\cdot\deg$이고 $d_T=\dim H_g(W_m)\le\dim H(W_m)$ (좋은 형식은 주 형식에 포함됨)이므로

**정리 67.3.1 (개수).** $d_T\le|\bar G|\cdot\deg\cdot\mathrm{mass}_r$.

가우스 정수 랭크 2 예에서는 차원이 $30=480\cdot\tfrac1{32}\cdot2$ (문제 44.1.5에서 인용).

**문제 67.3.5.** 66장 정리 66.3.1의 $\sum_s\|\mathcal K_s\|^2\le(1+O(b^{-6}))D_{\rm main}$과 $D_{\rm main}=D_X^2/(\deg\cdot\mathrm{mass}_r)$, 정리 67.3.1을 곱하면

$$d_T\sum_s\|\mathcal K_s\|^2\le|\bar G|\,(1+O(b^{-6}))D_X^2,$$

이므로 정리 9.3.1의 가정이 $T_0=T$, $\varepsilon=b^{-3}$로 성립한다.

## 4. 직관과 비유

큰 합창단(전체 푸앵카레 상)에서 "음정이 안정한 단원(좋은 형식)"만 추려서 공연한다고 하자. 추려 내도 합창의 길이 보존(근등장성)이 거의 그대로이려면 쫓겨난 단원이 전체의 작은 비율이어야 한다. 쫓겨난 단원들은 "나쁜 레이블"이고 그 몫이 매우 작다(3.1). 또 공연장의 객석 수는 합창단원 수 이상이어야 하고(목표 공간의 차원), 이를 격자 점의 개수(류 세기)로 센다(3.3). 이 장은 두 가지 점검, "추려도 손해가 작다"와 "자리가 충분하다"이다.

## 5. 증명 전체에서의 위치

- 입력: 39·40장(레이블, 좋은 형식, 목표 공간 $T$), 43·44장(푸앵카레 사상, 블록 항등식), 47장(스트립 추정), 9장(근등장사상), 21장(질량, 바일 공식), 61장 정리 61.4.1(켤레 평균), 92장 따름정리 92.4.1.
- 출력: 정리 67.2.2와 67.3.1은 43장(정리 B의 증명), 10장, 전체 개요에서 쓰인다. 문제 67.2.2는 [제69장](../part8-theorem-a/ch069-free-levels-and-short-bases.md)에서도 쓰인다. [제66장](ch066-positive-type-and-the-bootstrap-the-second-moment.md)의 2차 모멘트와 합쳐 정리 B가 된다.

## 6. 믿고 쓰는 것

- 그린(Green)의 $\mathrm{GL}_r(\mathbb F_q)$ 지표 차수 하한("Status: classical; Green [Gr, Thms. 12–14]")은 증명 없이 인용한다.
- 다항식 개수 $|A|m'\ge1-\varepsilon'$, $|B|m'\le\eta$는 "증명에서 쓰이는 개수"로 원문이 인용하며 상수 $c_*>0$은 고정된 값으로만 주어진다.
- 45장의 형식 차수(formal degree)와 바일 공식, 92장 따름정리 92.4.1($d_T=\dim H_g(W_m)$)은 앞뒤 장의 결과를 인용한다.
- Lean 형식화 대응(`bad_types_rare`, `targetDim_le_card_mul_besselDegree_mul_mass` 등)을 원문이 열거한다.

## 7. 여담

- 문제 67.3.3의 형식 차수 예에서 이중 매개변수 $(6,2,-2)$는 $\mathbb S_{(2,1,0)}(\mathbb C^3)$의 차원 8, 곧 $\mathfrak{sl}_3$의 수반(adjoint) 표현의 차원이다. 바일 차원 공식 $\prod_{i<j}\frac{\lambda_i-\lambda_j+j-i}{j-i}$에 $\lambda=(2,1,0)$을 넣으면 $\frac{(1+1)(2+2)(1+1)}{1\cdot2\cdot1}=8$이 된다.[^1]

[^1]: 바일 차원 공식은 일반 상식이고 원문 문제 67.3.3의 결론(차원 8)과 일치한다.
