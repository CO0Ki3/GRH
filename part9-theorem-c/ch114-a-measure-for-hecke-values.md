# 제114장. 헤케 값의 스티켈베르거 계통

> 상위 문서: [GRH 워크북 해설](../README.md) · 제IX부 정리 C: 하한
> 이전 장: [제113장. 묶인 소수](ch113-tied-primes.md) · 다음 장: [제115장. 표현에서 셀머 자료로](ch115-from-a-representation-to-a-selmer-datum.md)

| 원제 | Stickelberger systems for Hecke values |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T081200--a-measure-for-hecke-values__workbook.html) |
| 체감 난이도 | ★★★★★ (가우스 정수 모형의 계산만 ★★☆☆☆~★★★☆☆) |
| 증명에서의 역할 | 분기된 임계쌍과 부호마다 "스티켈베르거 계통"을 만들어, 꼬임 전후의 $L$-값 비율을 대수적 양(군환 원소의 지표값)으로 바꾼다(정리 114.3.1). 제110장 꼬임 정리의 세 번째 조건에 쓰인다. |

## 1. 개요

제110장의 꼬임 정리는 모든 분기된 임계쌍에서 $L$-값 비율 $R_P(\vartheta^j,\epsilon)$의 $\ell$-진 값매김이 작다고 요구한다. 그런데 $L$-값은 해석적 대상이다. 이 장은 $L$-값 비율을 "유한군(노름 1 류군) $\mathrm{Cl}_Q$의 군환 원소 $\mathrm{St}_Q$를 지표로 평가한 값"으로 쓰는 법을 제시한다. 군환 원소는 소수를 하나 더할 때마다 오일러 인수가 곱해지는 규칙(삽입 항등식)을 만족하고, 그래서 제112장의 다항식 입력이 적용된다. 결과인 정리 114.3.1은 "$\|\hat\xi(\mathrm{St}_{Q_\xi})\|=\|1(\mathrm{St}_\varnothing)\|\cdot\|\iota(R_P(\xi,\epsilon))\|^{n_z}$"이다. 이 해설은 원문 114.1절의 가우스 정수 위의 모형을 직접 계산해 보이는 데 집중한다.

## 2. 배경 지식

- **스티켈베르거 계통**은 제110, 112장에서 이미 정의했다. 소수 $v$를 하나 더할 때 $\mathrm{St}_{Q\cup\{v\}}$를 $\mathrm{Cl}_Q$로 밀어낸 것이 $\mathrm{St}_Q$에 오일러 인수 $\prod_e\prod_\pm(1-(\cdot)^{\pm}q_v^{-e})$를 곱한 것과 같다는 성질이다.
- **임계쌍** $P=(\nu,z)$와 비율 $R_P$는 제89장 정의 89.1.1이다. $z$는 $L$-함수를 평가하는 점이다.
- **가우스 정수** $\mathbb{Z}[i]$: $a+bi$ ($a,b$ 정수). 노름 $\mathrm{N}(z)=z\bar z$. $q\equiv1\pmod4$인 소수는 $q=\pi\bar\pi$로 쪼개진다(예: $5=(2+i)(2-i)$, $13=(3+2i)(3-2i)$).
- **레무니스케이트 상수** $\varpi=2\int_0^1(1-t^4)^{-1/2}dt$와 허르비츠 공식 $\sum_{0\ne\lambda\in\mathbb{Z}[i]}\lambda^{-4}=\varpi^4/15$(제11장, 고전).

## 3. 상세

### 3.1. $\mathbb{Q}(i)$ 위의 모형 (원문 114.1절)

$\mathbb{Q}(i)$는 제37장의 자료 체가 아니므로 이 절은 모형이다. $q\equiv1\pmod4$인 소수에 대해 $\pi$를 하나 고르고 $\mathrm{Cl}_q=\mathbb{F}_q^\times/\{\pm1\}$(순환군, 위수 $(q-1)/2$)로 둔다. $\lambda$가 $q$와 서로소인 가우스 정수면 $[\lambda]$는 $\lambda/\bar\lambda\bmod\pi$의 잉여류이다. 소수 집합 $Q$에 대해

$$\mathrm{St}_Q:=\frac{15}{\varpi^4}\sum_{\substack{0\ne\lambda\in\mathbb{Z}[i]\\(\lambda,\mathrm{Nm}Q)=1}}\lambda^{-4}\,[\lambda]_Q.$$

$Q=\varnothing$이면 허르비츠 공식으로 $1(\mathrm{St}_\varnothing)=1$이다.

**직접 확인 1(문제 114.1.2).** 삽입 항등식은 $L=[2]$인 모양이고, 특히 $1(\mathrm{St}_q)=(1-\pi^{-4})(1-\bar\pi^{-4})=\mathrm{N}(\pi^4-1)/q^4$이다. 이유는 $q$를 나누는 $\lambda$(곧 $\pi$나 $\bar\pi$의 배수)를 거르면 $\sum\lambda^{-4}$에서 $\pi^{-4}$와 $\bar\pi^{-4}$ 배만큼 빠지기 때문이다. 수치로 확인한다.

- $q=5$, $\pi=2+i$: $\pi^2=4+4i+i^2=3+4i$, $\pi^4=(3+4i)^2=9-16+24i=-7+24i$. 따라서 $\pi^4-1=-8+24i$, $\mathrm{N}=64+576=640$. $q^4=625$이므로 $640/625=128/125$.
- $q=13$, $\pi=3+2i$: $\pi^2=9-4+12i=5+12i$, $\pi^4=25-144+120i=-119+120i$. $\pi^4-1=-120+120i$, $\mathrm{N}=14400+14400=28800$. $13^4=28561$이므로 $28800/28561$.

원문이 적은 $128/125$, $28800/28561$과 일치한다.

**직접 확인 2(문제 114.1.6).** $q\equiv1\pmod{12}$이면 $\pi^4\equiv1\pmod3$이어서 $9\mid\mathrm{N}(\pi^4-1)$, 즉 $\mathrm{val}_3(1(\mathrm{St}_q))\ge2$이다. $q=13$에서 $28800=2^7\cdot3^2\cdot5^2$이므로 $\mathrm{val}_3=2$로 정확히 일치한다. 이 관찰이 중요한 이유: 지표 위수가 3의 거듭제곱인 비자명 길들인 잔여 지표를 허용하는 분할 소수 $q$는 $q\equiv1\pmod{12}$여야 하므로, 이런 소수를 끼우면 자명 지표에서의 값매김이 최소 2만큼 늘어난다.

**와이어슈트라스 함수와 정수성(문제 114.1.3~114.1.5).** $\wp$가 $\varpi\mathbb{Z}[i]$의 와이어슈트라스 함수일 때 $c_u=(5/q^4)\sum_{[a]=u}(3x(P_a)^2-1)$이다($x(P_a)=\wp(\varpi\tilde a/q)$는 $q$-비틀림점의 $x$-좌표). 이로부터 $c_u$는 $q$ 밖에서 정수이다. 갈루아 작용이 $(c_u)$를 치환하므로 $\prod_u(X-c_u)\in\mathbb{Q}[X]$이다. $q=5$에서는 $\prod_{u\in\mathrm{Cl}_5}(X-c_u)=X^2-\tfrac{128}{125}X-\tfrac{7424}{15625}$이고, 두 계수의 합이 $128/125$로 위 $1(\mathrm{St}_5)$와 일치함을 확인할 수 있다($c_{\pm1}+c_{\pm2}=1(\mathrm{St}_5)$). 원문은 $q=13,17$에서의 분모 $q^{4k}$를 "기계 계산"으로 제시하며 이 해설은 재현하지 않는다.

**분기 모형(문제 114.1.7, 114.1.8).** $w_0=(2+i)$에서 이차 잔여 지표 $(x\mid w_0)$를 붙여 $\mathrm{St}^\nu_Q$를 정의한다. 3-진 값매김이 $\mathrm{val}(\iota(1(\mathrm{St}^\nu_\varnothing)))=\mathrm{bd}(\mathrm{St}^\nu)=1$이고(수치 $96\sqrt5/125$), 위수 3 지표들에서의 비율이 3-진 단위임을 기계로 확인했다고 원문이 적는다. 114.1.8은 $\chi(\mathrm{St}^\nu_q)/1(\mathrm{St}^\nu_\varnothing)$가 $L$-값의 비 $L^{\{w_0,(\pi)\}}(2,\psi_\chi)/L^{\{w_0\}}(2,\psi_1)$과 같음을 보인다. 즉 모형에서도 "군환 원소의 지표값 = $L$-값 비율"이 성립한다.

### 3.2. 부호 있는 계수 (원문 114.2절)

일반 자료에서 분기된 임계쌍 $P=(\nu,z)$에 대해 두 경우로 계수를 정의한다.

- $z\ge2$: 리프트의 노름 제곱에서 $c_{ij}=\mathcal{N}d_P^2B_{ij}/q_Q^{2z-1}$ (그람 내적 $B_{ij}$, 보조정리 114.2.2).
- $z=1$: 랭크 2 주기 $\Lambda_Q(\tau)$의 제곱 크기에서 $c_{ij}=a_i\bar a_j$ (보조정리 114.2.1).

두 경우 모두 계수가 $q_Q$ 밖에서 정수이고, **부호 클래스 합**

$$\Theta_{\epsilon,Q}=\sum_{i,j}\iota(c_{ij})[(u_i/u_j)^{-\epsilon}]\in\bar{\mathbb{Z}}_\ell[\mathrm{Cl}_Q]$$

을 만든다. 문제 114.2.1은 $\hat\tau(\Theta_{\epsilon,Q})=\iota(A_{P,Q}(\tau^\epsilon))$임을 보인다. 랭크 2 주기 입력과 리프트 노름 입력은 원문이 [Liu]와 Lean 코드에서 가져온 것이라고 밝힌다.

### 3.3. 스티켈베르거 계통 (원문 114.3절)

$(L_z,n_z)=([z],1)$ ($z\ge2$), $([0,1],2)$ ($z=1$)로 둔다. 노름 공식은

$$A_{P,Q}(\xi^\epsilon)=A_{P,\varnothing}(1)\,q_Q^{n_z-1}R_P(\xi,\epsilon)^{n_z}$$

이다. 소수 $v$를 더하면 $A_{P,Q\cup\{v\}}(\tau')=A_{P,Q}(\tau)\prod_{\delta=\pm1}(1-a^\delta q_v^{-z})$(보조정리 114.2.2)이므로 삽입 항등식이 성립하고(문제 114.3.1), $\mathrm{St}_Q=\Theta_{\epsilon,Q}$로 두면 스티켈베르거 계통이 된다.

**문제 114.3.2.** $\prod_{\zeta^n=1,\zeta\ne1}(1-\zeta)=n$. 증명: $(X^n-1)/(X-1)=\prod_{\zeta\ne1}(X-\zeta)$에 $X=1$을 넣으면 좌변은 $1+X+\dots+X^{n-1}=n$. 이 곱의 각 인수 $1-\zeta$가 $\ell$-진 정수이므로 한 인수의 값매김은 $\mathrm{val}_\ell(n)$ 이하이다. $\alpha(g_0)^{|k_{w_0}|-1}=1$이고 $|L|\le2$이면 $\mathrm{bd}(\mathrm{St})-\mathrm{val}(1(\mathrm{St}_\varnothing))=2|L|\mathrm{val}(\alpha(g_0)-1)\le4\mathrm{val}_\ell(|k_{w_0}|-1)$을 얻는다. 이것이 정리의 "여분 값매김 $4\mathrm{val}_\ell(|k_{w_0}|-1)$"의 출처이다.

**정리 114.3.1.** 각 분기된 임계쌍과 부호에 대해 스티켈베르거 계통이 있어서 $\mathrm{bd}(\mathrm{St})\le\mathrm{val}(1(\mathrm{St}_\varnothing))+4\mathrm{val}_\ell(|k_{w_0}|-1)$이고, 허용 가능한 모든 꼬임 $\xi$에 대해 $\|\hat\xi(\mathrm{St}_{Q_\xi})\|=\|1(\mathrm{St}_\varnothing)\|\cdot\|\iota(R_P(\xi,\epsilon))\|^{n_z}$.

### 3.4. 되돌아보기 (원문 114.4절)

문제 114.4.1은 계통의 구성을 재구성하는 문제, 114.4.2는 "genuine twist에서만 평가하면 왜 안 되는가"를 묻는다. 힌트는 새 자리의 국소 단위군에서의 끌어올림(pullback)을 살피라는 것이다. 해설은 답을 쓰지 않는다.

## 4. 직관과 비유

$L$-값은 무한히 많은 소수의 곱이라 다루기 어렵다. 군환 원소 $\mathrm{St}_Q$는 그것을 유한한 장부(지표값의 표)로 압축한 것이다. 소수를 하나 추가하면 장부 전체에 오일러 인수만 곱해진다는 규칙이 있어서, 장부 정리가 쉽다. 그리고 그 장부를 $\ell$-진으로 읽으면 "$L$-값 비율이 $\ell$로 얼마나 나뉘는가"가 곧바로 읽힌다.

## 5. 증명 전체에서의 위치

- 정리 114.3.1은 [제110장](ch110-twists-with-few-congruences.md)(정리 110.1.2 세 번째 조건), 제112장 문제 112.5.4, [제115장](ch115-from-a-representation-to-a-selmer-datum.md)에서 쓰인다.
- 제112장의 정리 112.6.1이 이 계통의 다항식 $F$를 만들고, 제111장이 $\zeta$를 고른다.

## 6. 믿고 쓰는 것

- 랭크 2 주기 입력(보조정리 114.2.1)과 리프트 노름 입력(보조정리 114.2.2)은 [Liu]와 Lean 코드 `ClassSums.lean`에서 온다.
- 와이어슈트라스 함수의 비틀림점 정수성은 Silverman의 고전 결과(status: classical).
- 이 장의 $q=13,17$에 대한 계산, $P_3(13)$, 위수 3 지표 비율의 3-진 단위성은 "기계 계산"(SageMath 구간 연산)이다.

## 7. 여담

- $\sum\lambda^{-4}=\varpi^4/15$는 레무니스케이트(제11장)의 주기와 가우스 정수의 아이젠슈타인 급수를 연결하는 허르비츠의 공식이다. 원문은 이를 고전으로 분류한다.
- 원문은 수치 검사 코드를 SageMath로 제공한다.
