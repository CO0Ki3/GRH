# 제65장. 성분들에 대한 체

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제64장. 열린 세포와 지겔 공식](ch064-the-open-cell-siegels-formula-and-poisson-summation.md) · 다음 장: [제66장. 양의 형과 부트스트랩: 2차 모멘트](ch066-positive-type-and-the-bootstrap-the-second-moment.md)

| 원제 | The sieve over the entries |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T080400--the-sieve-over-the-entries__workbook.html) |
| 체감 난이도 | ★★★★☆ (장난감 예는 고등학생도 가능, 일반 정리는 대학 수준) |
| 증명에서의 역할 | 머리 성분을 하나씩 "푸아송 합산"으로 떼어 내는 점화식 $\Sigma_{i+1}\le c_i(\Sigma_i+2\varepsilon\lambda_i^2)$ (정리 65.5.1). 64장의 입력 |

## 1. 개요

64장은 "머리(head) 위의 합"을 정리 65.5.1에 맡기고 넘어갔다. 이 장이 그 정리를 증명한다. 아이디어는 다음과 같다. 머리는 성분 $\mathfrak e_0,\mathfrak e_1,\dots$의 나열이다. 성분을 **한 번에 하나씩** 합에서 풀어낸다. 이때 쓰는 것이 **푸아송 합산**(Poisson summation)이다. 격자 위의 합을 "푸리에 변환 위의 합"으로 바꾸어, 영주파수(zero frequency) 항은 바로 앞 단계의 합이 되고 나머지 주파수 항은 오차로 통제한다. 그 결과가

$$\Sigma_{i+1}\le c_i\bigl(\Sigma_i+2\varepsilon\lambda_i^2\bigr)$$

이다. 오차가 **두 개**($2\varepsilon$) 나오는 이유는 영주파수 항 안에서 "같은 마지막 성분"과 "다른 마지막 성분"을 나눠야 하고, 별도로 0이 아닌 주파수 항이 있기 때문이다(문제 65.6.1 참조).

## 2. 배경 지식

### 2.1. 푸아송 합산, 가장 간단한 형태

유한 군 $\mathbb Z/p$ 위의 함수 $\mathfrak f$는 $\mathfrak f(j)=\sum_l\hat{\mathfrak f}(l)\,\mathrm e(lj/p)$ 로 쓰인다($\mathrm e(x)=e^{2\pi\mathrm i x}$). 이것은 수열을 삼각함수의 합으로 쓰는 푸리에 급수의 유한판이다. 푸아송 합산은 "부분군 $H$ 위의 합 $=$ $H^\perp$ 위 푸리에 계수의 합 (비례상수 $|H|/q$)"이다(문제 65.2.1).

### 2.2. 양의 준정부호 행렬과 곱

양의 준정부호 행렬 둘의 **성분별 곱**(Hadamard 곱)도 양의 준정부호이다(문제 65.1.6). 텐서 곱의 그람 벡터를 쓰면 된다. 그래서 실수 자리와 유한 자리의 국소 체를 곱해 하나의 큰 체로 만들 수 있다.

## 3. 상세

### 3.1. 한 번에 한 성분 (§65.1)

**문제 65.1.1 (직접 계산).** $\mathbb Z/5$에서 $\mathfrak f(j)=2+\cos(2\pi j/5)$를 보자. 푸리에 계수는 $\hat{\mathfrak f}(l)=\tfrac15\sum_j\mathfrak f(j)\mathrm e(-lj/5)$이다. $\cos$는 한 주기 평균이 0이므로 $\hat{\mathfrak f}(0)=2$이고, $\cos(2\pi j/5)=\tfrac12(\mathrm e(j/5)+\mathrm e(-j/5))$이므로 $\hat{\mathfrak f}(\pm1)=\tfrac12$, 나머지는 0이다. $j=0$에서 반전 공식:

$$\mathfrak f(0)=3=\underbrace{2}_{l=0}+\underbrace{\tfrac12+\tfrac12}_{l\ne0}.$$

영주파수가 평균(주항), 나머지 주파수가 오차이다. 이것이 모든 단계의 구조다. 문제 65.1.2는 일반 유한 아벨군에서 $\mathfrak f(j)\le\hat{\mathfrak f}(\psi_0)+\sum_{\psi'\ne\psi_0}|\hat{\mathfrak f}(\psi')|$를 보인다.

**문제 65.1.3 (클루스터만 합).** $\mathrm{Kl}(j)=\sum_{l\in(\mathbb Z/p)^\times}\mathrm e\bigl((l+jl^{-1})/p\bigr)$. $j=0$이면 $\sum_{l\ne0}\mathrm e(l/p)=-1$이다(전체 합이 0인데 $l=0$ 항이 1이므로). $p=5$, $j=1$이면 $l=1,2,3,4$에서 $l+l^{-1}=2,0,0,3 \pmod 5$이므로

$$\mathrm{Kl}(1)=\mathrm e(2/5)+2+\mathrm e(3/5)=2+2\cos\frac{4\pi}5=2-\frac{1+\sqrt5}2=\frac{3-\sqrt5}2,$$

원문이 말한 값이다.

**정리 65.1.1 (한쪽 푸아송 합산).** 전복소수체 $E$의 아델 $\mathbb A_E$ 위에서, 비음이고 적분 가능하며 유한 집합 $\mathcal Z\subset E$의 점들에서 하반연속인 $\mathfrak f$에 대해, 푸리에 변환의 유한 부분 합이 항상 $c_{\mathfrak f}$ 이하면 $\sum_{u\in\mathcal Z}\mathfrak f(u)\le c_{\mathfrak f}$이다. 증명은 $E$로 주기화한 함수 $P(v)=\sum_{a\in E}\mathfrak f(a+v)$를 만들어 그 푸리에 급수가 연속 함수 $H$를 정하고 $P=H$ 거의 어디서나이므로, 0 근방에서 하반연속성으로 점값 부등식을 얻는 것이다. 비음성이 있으므로 일부 항만 골라도 부등식이 성립한다(합에서 항을 덜 잡으면 작아지므로).

### 3.2. $\mathbb Z/25$에서의 한 걸음 (§65.2)

이 절이 장난감 모형이라 가장 이해하기 좋다. $w(j)=1+\cos(2\pi j/25)$, $H=5\mathbb Z/25$. 머리는 잉여류 $a\in\mathbb Z/25$이고 항은

$$\mathcal J_2((a,j),(a',j))=w(j)\,\mathrm e\bigl((a-a')j/25\bigr),\qquad\mathcal J_1(a,a')=\sum_j\mathcal J_2((a,j),(a',j)).$$

**(a) 푸리에 계수.** $w(j)=1+\tfrac12(\mathrm e(j/25)+\mathrm e(-j/25))$이므로 $\hat w(0)=25$, $\hat w(\pm1)=25/2$, 그 밖에는 0이다(문제 65.2.2; 여기서 $\hat w(l)=\sum_j w(j)\mathrm e(-lj/25)$는 계수를 세는 측도로 정의). 그러면 $\sum_{h\in H}w(h)=\tfrac15\sum_{l\in H^\perp}\hat w(l)=\tfrac15\cdot25=5$이다. $H^\perp=5\mathbb Z/25$이고 이 중 $\hat w\ne0$인 것은 $l=0$뿐이다. 직접 세어도 $w(0)+w(5)+\dots+w(20)=5+\sum_{m=0}^4\cos(2\pi m/5)=5$이다.

**(b) $\mathcal E=\{0,1,7\}$인 머리 집합.** $\Sigma_1=\sum_a\mathcal J_1(a,a)=3\hat w(0)=75$. $\Sigma_2=\sum_{j\in H}\sum_{a,a'}\mathcal J_2$를 푸아송으로 풀면(문제 65.2.5) 영주파수 $l=0$에서 $\hat w$의 인수 $a'-a$가 0인 쌍(같은 머리) 3개가 $3\times25=75$, $a'-a=\pm1$인 쌍 $(0,1),(1,0)$이 $2\times\tfrac{25}{2}=25$, 주파수 $l=\pm5$에서 $(7,1),(1,7)$ 쌍이 각각 $12.5$, 그 외는 0이다. 따라서

$$\Sigma_2=\frac{75+25+25}{5}=25.$$

**(c) 두 오차의 크기.** $\mathcal E=\{0,7,14\}$이면 $\Sigma_2=(75+0+25)/5=20$, $\mathcal E=\{0,1,\dots,6\}$이면 $\Sigma_2=(175+150+200)/5=105$이다. 마지막 경우 주항(=같은 머리 쌍의 기여 $175/5=35$)에 대해 오차가 $(150+200)/5=70$으로 **주항의 두 배**이다. 즉 머리가 많고 서로 가까우면 오차가 주항을 압도한다. 문제 65.2.7은 이를 일반화한 부등식

$$\Sigma_2\le\tfrac15\bigl(\Sigma_1+2\varepsilon|\mathcal E|^2\bigr)$$

이다. 여기서 $\varepsilon$은 (i) 서로 다른 머리 쌍의 영주파수 값 $|\mathcal J_1(a,a')|$과 (ii) 0이 아닌 주파수 합의 상계를 모두 덮는 수이다. 이 모형에서 $\mathcal E=\{0,1,7\}$이면 최소 $\varepsilon=25$이고 상계는 $\tfrac15(75+2\cdot25\cdot9)=105$이다. 이것이 정리 65.3.1의 계수 $2\varepsilon$의 원형이다.

### 3.3. 체 시스템과 점화식 (§65.3)

**정의 65.3.1(체 시스템).** 환 $\mathsf C$, 문자 $\psi$, 머리의 성분(entries), 쌍 함수 $\mathcal J_i$들과 가중치 $\mathrm{wt}_i$, 감쇠 $\mathrm{dec}$, 상수 $c_{\rm mass}$가 다음을 만족하는 구조이다. (i) $\psi(0)=1$; (ii) $u\mapsto\psi(lu)\mathcal J_{i+1}(\mathfrak h[i{:}u],\mathfrak h'[i{:}u])$의 적분이 $l=0$이면 $\mathcal J_i$, $l$이 단위이면 $\mathrm{dec}(l)\,\mathrm{wt}_i(\mathfrak h)\mathrm{wt}_i(\mathfrak h')$ 이하; (iii) 마지막 층의 행렬이 양의 준정부호; (iv) 연속성; (v) $|\mathcal J_0|\le c_{\rm mass}$; (vi) 서로 다른 성분을 가진 쌍에서의 감쇠.

한마디로 (ii)는 62장의 정리 62.4.1("푸리에 적분이 앞 층을 되살린다")을 공리로 만든 것이다. 장난감 모형에서 문제 65.2.4가 (iii), 문제 65.2.7이 (ii)(vi)의 경계를 보여 준다.

**정리 65.3.1 (한 걸음 점화식).** 위 가정에서 $0\le i\le\varrho$에 대해

$$\Sigma_{i+1}\le c_i\bigl(\Sigma_i+2\varepsilon\lambda_i^2\bigr),\qquad c_i=\frac{\mathrm{vol}(\hat{\mathcal O}_E)}{\prod_\tau R_{\tau i}^2}.$$

증명 구성: $\mathfrak f_i(u)=\sum_{\mathfrak h,\mathfrak h'}\mathcal J_{i+1}(\mathfrak h[i{:}u],\mathfrak h'[i{:}u])$로 놓으면 $\Sigma_{i+1}=\sum_{\mathfrak e\in\mathcal E}\mathfrak f_i(\mathrm{ent}_i(\mathfrak e))$이다.
1. $\mathfrak f_i\ge0$이고 점에서 하반연속이다(문제 65.3.1: 위 층으로 계속 적분하면 마지막 층의 양의 준정부호 행렬의 쌍선형합이 됨).
2. $\int\mathfrak f_i=\sum\mathcal J_i(\mathfrak h,\mathfrak h')$이고, 마지막 성분이 다른 쌍은 감쇠 조건으로 $\varepsilon\,\mathrm{wt}\,\mathrm{wt}$ 이하이므로 $\int\mathfrak f_i\le\Sigma_i+\varepsilon\lambda_i^2$ (문제 65.3.2). **첫 번째 오차.**
3. 단위 주파수에서 $|\hat{\mathfrak f}_i(l)|\le\mathrm{dec}(l)\lambda_i^2$ (문제 65.3.3). 이를 확대 푸아송 부등식(명제 65.3.1)에 넣으면 $\varepsilon c_{\mathfrak f}$ 항이 생긴다. **두 번째 오차.**
4. 합치면 $c_i(\varepsilon\lambda_i^2+\Sigma_i+\varepsilon\lambda_i^2)$.

두 오차의 정체는 이렇게 구별된다. 하나는 영주파수 항 안에서 "성분이 다른 쌍"에서 오고, 다른 하나는 0이 아닌 주파수 항에서 온다.

### 3.4. 주파수 합의 크기 (§65.4)

조건 (65.3.1)의 $\varepsilon$은 "0이 아닌 유리수들 $y$에 대한 감쇠 함수의 합"이다. 감쇠 (65.4.2)는

$$\mathrm{dec}(l)=c'\prod_\tau|l_\tau|^{-k_1}\min(1,|l_\tau|^{-1})^6\cdot\frac{[\mathcal O_{\mathsf P}:l_{\mathsf P}\mathcal O_{\mathsf P}]^{k_1/2}}{[\mathcal O_{\mathsf P}:\mathcal O_{\mathsf P}\cap l_{\mathsf P}^{-1}\mathcal O_{\mathsf P}]^3}$$

꼴이다. 점들을 분모 아이디얼 $\mathfrak b$로 묶으면 같은 잉여류 위의 점은 반지름 $1/2$ 원판이 서로소이고(문제 65.4.4), $\max(1,|\tau\nu|)^{-6}$의 합은 지수 6이 2보다 크므로 수렴한다. 아이디얼 합은 $\zeta_E(2)\le\zeta(2)^{2f}$ 로 묶인다. 정리 65.4.1:

$$\sum_{\nu\in\mathcal Z}\prod_\tau\max(1,|\tau\nu|)^{-6}\,\mathrm N\mathfrak b_\nu^{-3}\le\exp(O(f)).$$

따라서 $\varepsilon=c_{\rm fr}\le b^{O((\varrho+1)^9f)}c_{\rm dec}$를 쓸 수 있다.

### 3.5. 머리 가중치와 체 (§65.5)

머리에 가중치 (65.5.1)

$$[\mathcal O_{\mathsf P}:\delta_a\mathcal O_{\mathsf P}]^{k_2/2}\prod_\tau\max(1,|z_{\tau a}|^{-1})^{k_2}$$

을 주고(조건이 어긋나면 0), 접두 곱이 대수적 정수이며 모든 $\tau$에서 크기가 $B_{\rm wt}N^i$ 이하임을 이용해 머리의 개수를 $b^{O(i(\varrho+1)^2f)}$로 센다(서로소 원판의 부피 비교). 이로부터 $\lambda_i^2\le c_{\rm wt}\prod_{a<i}c_a$.

**정리 65.5.1 (체).** 실수들 $\Sigma_0,\dots,\Sigma_{\varrho+1}$, $\lambda_0,\dots,\lambda_\varrho\ge0$이 존재하여

$$\Sigma_0\le c_{\rm bot},\quad\Sigma_{i+1}\le c_i\bigl(\Sigma_i+2c_{\rm fr}\lambda_i^2\bigr),\quad\lambda_i^2\le c_{\rm wt}\prod_{i'<i}c_{i'},$$

$$c_{\rm bot}\le(1+O(b^{-6}))\frac{b^{-6k|\mathcal D|}}{\prod_\tau d_\tau},\quad c_{\rm fr}\le b^{O(n^9f)}c_{\rm dec},\quad c_{\rm wt}\le b^{O(n^9f)}.$$

그리고 $\Sigma_n$이 마지막 위층 형식의 모든 쌍 합을 위에서 누른다. 증명은 실수 자리 $\tau$마다(58장), 유한 자리 $\mathsf P$에서(60·61·62장) 체 시스템의 공리 (i)-(vi)를 확인하고, 문제 65.1.6의 성분별 곱으로 두 시스템을 곱하는 것이다. 바닥 상계 $c_{\rm bot}$은 국소 상계들의 곱이다. 그래서 정리 65.5.1은 앞 장들의 결과를 "체 시스템의 공리"로 번역하는 어댑터이다.

## 4. 직관과 비유

옷가게 점원이 가격표를 하나씩 확인하는 상황을 생각해 보자. 상품이 줄줄이 늘어선 카탈로그(머리)를 한 번에 세기는 어렵다. 그래서 "마지막 칸 하나만" 격자 위에서 풀어 평균(영주파수)과 흔들림(다른 주파수)으로 나눈다. 평균은 한 칸 전 카탈로그의 값이고, 흔들림은 감쇠 함수로 눌린다. 이를 $\varrho+1$번 반복하면 전체 합이 $c_{\rm bot}\prod c_i$ 꼴의 상계가 된다. 오차가 두 종류인 것은 한 칸을 풀 때 "같은 칸 값끼리의 비교"와 "서로 다른 칸 값끼리의 엇갈림"에서 따로 새기 때문이다.

## 5. 증명 전체에서의 위치

- 입력: 52장(층별 푸리에 상계), 56·58장(실수 자리), 60장(유한 일반 형식), [제61장](ch061-congruence-mass-and-the-saving-from-a-fixer.md)(바닥 상계), [제62장](ch062-the-last-fiber-and-its-gram-matrix.md)(정리 62.4.1, 종단 핵).
- 출력: 정리 65.5.1은 [제64장](ch064-the-open-cell-siegels-formula-and-poisson-summation.md)의 문제 64.3.1, 64.3.4, 정리 64.3.2에 쓰인다. 거기서 주항 $c_{\rm bot}$과 오차 $c_{\rm fr}$이 비교된다.

## 6. 믿고 쓰는 것

- 푸리에 반전과 푸리에 계수의 유일성은 [Ta]에서, 데데킨트 제타의 오일러 곱과 곱 공식은 [Ne]에서 온다.
- 감쇠 상수 $c'\le c_{\rm vol}^fb^{O((\varrho+1)^9f)}$와 $\lambda_i^2\le c_{\rm wt}\prod c_a$의 지수 평가의 세부는 Lean 형식화 [GL]에 있다고 원문이 밝힌다("[GL]").
- 실수·유한 자리의 푸리에 상계(정리 58.2.1, 60.2.1)는 앞 장 결과 인용이다.

## 7. 여담

- 푸아송 합산은 시메옹 드니 푸아송(Siméon Denis Poisson)의 이름이 붙은 공식이다. 같은 발상이 리만 제타 함수의 함수 방정식을 증명하는 리만의 방법(테타 함수의 변환)에도 쓰인다.[^1]
- 클루스터만 합은 이 장에서 $p=5$ 예가 값 $(3-\sqrt5)/2$를 준다. 이 수는 황금비 $\varphi=(1+\sqrt5)/2$에 대해 $2-\varphi$이다. 우연이 아니라 5차 단위근의 합이 이차 무리수로 나오기 때문이다.

[^1]: 리만이 제타 함수를 쓴 방식은 이 장 문맥과 직접 관계는 없다. 일반 상식으로 덧붙인 것이다.
