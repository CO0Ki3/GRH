# 제105장. 국소 손실과 성긴 자리

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제104장. 사영 정리하기: 두 개의 류](ch104-clearing-a-projection-two-classes.md) · 다음 장: [제106장. 길이로 제한되는 합동](ch106-congruences-bounded-by-lengths.md)

| 원제 | The local loss and the sparse places |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051800--the-local-loss-and-the-sparse-places__workbook.html) |
| 체감 난이도 | ★★★★★ (군더더기 없이 따라갈 수 있는 부분은 ★★☆☆☆ 정도) |
| 증명에서의 역할 | 지우기 경계 $\mathrm{cl}_\ell$ 안의 국소 손실 $\mathrm{loc}_\ell$이 각 소수에서 "한 정수의 부치"의 상수배이며, 모든 소수에 대해 합쳐도 예산 $B/L^2$보다 훨씬 작음을 보인다 |

## 1. 개요

[제103장](ch103-denominators-of-projections-to-lifts.md)의 지우기 경계 $\mathrm{cl}_\ell$에는 $\ell$ 위에서 결정질(crystalline) 조건을 코사이클에 부과하는 비용으로 $r'\mathrm{loc}_\ell$이 들어 있었다. 이 장의 결론은 다음과 같다. $\mathrm{loc}_\ell$은 $D_b=M^b(2b)!\,\mathrm{Int}_b^{(\Delta/2)^3}$이라는 **한 정수**의 $\ell$-진 부치의 고정된 상수배이고, 자리 $b$들이 **성기게**(sparse) 분포하기 때문에 모든 소수에 걸친 합 $\sum_\ell\mathrm{loc}_\ell\log\ell$이 예산 $B/L^2$보다 훨씬 작다(정리 105.4.1).

이 장은 "한 자리에서의 손실"(1절), "한 소수의 결정질 손실"(2절), "굵은(thick) 문자"(3절), "소수에 대해 합하기"(4절)로 구성된다. 1~3절은 갈루아 표현의 $p$-진 호지 이론에 깊이 의존하므로 아이디어와 계산 가능한 부분만 소개하고, 4절의 합 정리는 계산이 보인다.

## 2. 배경 지식

### 2.1. 국소체와 분해군

소수 $\ell$ 위의 자리 $v$에서 완비체 $E_v$의 차수는 $[E_v:\mathbb Q_\ell]=e_vf_v$ (분기 지수 $\times$ 잉여차수)이다. 분해군 $\Gamma_v\subseteq G_{\mathbb Q_\ell}$의 지표가 이 차수와 같다.

### 2.2. 결정질 코사이클

$\ell$-진 갈루아 표현이 "결정질"이라는 것은 $p$-진 호지 이론의 주기환 $B_{\max}$ 안에서 잘 행동한다는 조건이다. 이 장에서는 결정질 코사이클을 토션 계수의 코사이클에 부과하는 비용(**쌍대 결함**, dual defect)이 문제다. 대학원 수준 부분이다.

### 2.3. 레전드르

$\mathrm{val}_\ell(n!)=\sum_{i\ge1}\lfloor n/\ell^i\rfloor$. 이 공식이 $D_b$의 부치를 계산하는 기본 도구다(개요 문서의 "$u!$ 모형").

## 3. 상세

### 3.1. 한 자리에서의 손실 (원문 1절)

**정의 105.1.1.** $D_b=M^b(2b)!\,\mathrm{Int}_b^{(\Delta/2)^3}$, $\mathrm{defect}_\ell=10^6(m/k)\mathrm{val}_\ell(D_b)$, $\mathrm{loc}_\ell=4f\,\mathrm{defect}_\ell$, 그리고 $\mathrm{crys}_\ell:=\mathrm{val}_\ell(D_b/M^b)$. ($\mathrm{Int}_b$는 $b$ 근처 구간의 정수들의 곱.)

**정의 105.1.2(쌍대 결함).** 격자 $L'$의 $\mathcal C$에 대한 쌍대 결함은 $Z_f(L')/(Z_f(L')\cap\mathcal C^\perp(L'))$의 길이로 정의된다. 직관은 결정질 코사이클들 중 짝짓기에서 "자명한 코바운더리"가 되지 못하는 부분의 크기이다.

원문은 증명에서 읽어 온 추정 (105.1.1)을 쓴다. 호지-테이트 점프 가족이 허용 가능하고 격자들이 클래스 $\mathcal C$에 속하면, 각 행 $L$의 쌍대 결함은

$$[G_{\mathbb Q_\ell}:\Gamma_v]\cdot\mathrm{rk}_{\mathcal O}(L)\cdot\mathrm{defect}_\ell/t_L$$

이하이다 ($t_L=1$은 주 행, $t_L=t$는 지표 행).

**(원문 문제 105.1.1)** 자리마다의 지표를 합치면 $\sum_{v\mid\ell}[G_{\mathbb Q_\ell}:\Gamma_v]=[E:\mathbb Q]=2f$. $\ell$ 위의 임베딩들을 그것이 유도하는 자리별로 세면 된다. 모형 $\mathbb Q(i)$에서 직접 확인하자. 3은 $\mathbb Q(i)$에서 불분해(분기 지수 1, 잉여 차수 2)이므로 자리가 하나이고 지표는 $e_vf_v=1\cdot2=2$. 5는 $5=(2+i)(2-i)$로 분해되어 두 자리 각각 $(e,f)=(1,1)$이므로 지표의 합은 $1+1=2$. 둘 다 $[\mathbb Q(i):\mathbb Q]=2$. 이 모형에서 $f$는 1에 해당한다.

**(원문 문제 105.1.2)** 주 행(계수 $r'$)과 $t'$개의 지표 행에 대한 경계 (105.1.1)를 모든 행과 자리에서 합치면 총합이 $4fr'\mathrm{defect}_\ell=r'\mathrm{loc}_\ell$ 이하이다. 먼저 자리에 대해 합해 $2f$를 얻고(문제 105.1.1), 행들의 합이 계수 $r'$과 $t'\cdot\frac1t\le1$ 때문에 위 형태가 나오며 상수 $4$는 이 합산 방식에서 온다. 이것이 제103장 문제 103.1.3의 $r'\mathrm{loc}_\ell$ 항이다.

### 3.2. 한 소수의 결정질 손실 (원문 2절)

**(원문 문제 105.2.1)** $\lfloor2b/\ell\rfloor\le\mathrm{crys}_\ell$, 따라서 $2b<\ell(\mathrm{crys}_\ell+1)$. 레전드르에 의해 $\mathrm{val}_\ell((2b)!)\ge\lfloor2b/\ell\rfloor$이기 때문이다. 또 $\ell$이 구간 $\mathrm{Int}_b$의 한 정수를 나누면 $\mathrm{Int}_b^{(\Delta/2)^3}$의 지수 때문에 $\mathrm{crys}_\ell\ge(\Delta/2)^3$.

원문은 (105.1.1)을 경우 나누기로 증명한다고만 설명한다. 길들인 경우($\ell\in\{p_0,p_1\}$)는 $b\,\mathrm{val}_\ell(M)$ 항이, 결정질 경우는 $(2b)!$와 구간의 곱이 비용을 감당한다. 작은 $\ell\le kt$와 큰 $\ell>kt$로 갈라 "창(window)" 추정을 쓰는데, 큰 $\ell$ 쪽 증명은 **창 안에 $\ell$의 배수가 없다**는 사실에 의존한다. $D_b$의 구간 곱 $\mathrm{Int}_b$가 바로 이 사실의 대용이다(구간에 $\ell$의 배수가 있으면 $\mathrm{val}_\ell(D_b)$가 커져 손실이 커지는 것으로 반영된다).

**(원문 문제 105.2.2) 직접 확인.** $\ell=101$, $\lambda=\lambda_0=\lambda_1=1$, 모든 문자 $i$에서 $\mathrm{fs}_i=42$이면 창 추정의 가정이 성립한다. 가정들을 하나씩 확인하자.

- 높이: $\mathrm{fs}_i+\lambda_1+\lambda_0=42+1+1=44\le(\ell-3)\lambda=98$. ✓
- 분리: $6(\lambda+\lambda_0+\lambda_1)=6\cdot3=18<\mathrm{fs}_i=42$. ✓
- 나눔 조건: $\ell=101$이 $0$, $42$, $-42$에서 거리 18 이내인 0이 아닌 정수를 나누지 않아야 한다. 구간 $[-18,18]$, $[24,60]$, $[-60,-24]$에 101의 0이 아닌 배수는 없다($|n|\le60<101$). ✓

### 3.3. 굵은 문자 (원문 3절)

$\ell\le kt$인 작은 소수에서는 가중치 $b$를 갖는 자리들 $\Phi_b$ (굵은, thick 자리)의 **간격**을 쓴다. 정의 37.3.1의 성김 조건은 $\Phi_b$에서 비율이 $\pm\ell^i,\pm\ell^j$ ($0<i<j<N_0(s)$)와 합동인 세 개 조를 제외한다. 프로베니우스를 거듭 취하면 자리들의 클래스가 $\ell^{\pm1}$ 배씩 움직이는 순환이 생기므로(문제 105.3.1), 순환 위의 세 점이 모두 굵을 수 없다(문제 105.3.2).

**(원문 문제 105.3.1) 작은 예.** $\ell=2$, 법 31: 2의 거듭제곱은 $1,2,4,8,16,32\equiv1$로 순환한다. $-1\equiv30$은 이 순환에 없다. 그래서 $\pm$ 부호 문제를 피할 수 있다.

**(원문 문제 105.3.3)** 이 순환 위에서 "허용 부분집합"(세 원소 $\sigma,\tau,\rho$가 $\tau/\sigma\equiv\pm2^i$, $\rho/\sigma\equiv\pm2^j$ ($0<i<j<5$)를 만족하는 조가 없는 것)을 생각하면 $\{1,2\}$는 허용, $\{1,2,8\}$은 금지($2/1=2^1$, $8/1=2^3$), 모든 허용 집합의 원소는 2개 이하이다. $N_0(s)\ge81$이면 이 순환에서 허용 부분집합은 빈 집합뿐이다.

**부호에 관한 두 문제.** (문제 105.3.4) $\ell\mid q_1$이면 모든 굵은 임베딩이 같은 부호를 갖는다. (문제 105.3.5) $d=q_0/2-1$이고 $4\mid q_0$이므로 $d^2\equiv1$이고 $d\not\equiv\pm1\pmod{q_0}$이다. 따라서 $d^n\not\equiv-1$이고 $\ell=d$ 위의 굵은 임베딩도 같은 부호를 갖는다. 수치 확인: $q_0=18480$, $d=9239=q_0/2-1$ ($18480/2=9240$). $d^2=(9240-1)^2=9240^2-2\cdot9240+1=q_0\cdot(q_0/4-1)+1\equiv1\pmod{q_0}$. 마지막 식은 $9240^2=q_0^2/4=q_0\cdot4620$이고 $2\cdot9240=q_0$이므로 $4620q_0-q_0+1$이다.

### 3.4. 소수에 대한 합 (원문 4절)

예산은 $B=fxbL^3/(mk)$, $L=\log b$이다. $\log M\asymp L$이고 $r\asymp x^5$이므로 $(\Delta/2)^6=r^{48}=o(b)$.

**(원문 문제 105.4.1)** $\log D_b=O(bL)$이다. $D_b=M^b(2b)!\,\mathrm{Int}_b^{(\Delta/2)^3}$의 각 인자를 보면 $\log M^b=b\log M\asymp bL$, $\log(2b)!\le2b\log2b=O(bL)$, 구간 곱은 $60(\Delta/2)^3$개의 인수가 각각 $\le2b$이므로 $\log\mathrm{Int}_b^{(\Delta/2)^3}\le60(\Delta/2)^6\log2b=o(b)\cdot O(L)$. 합치면 $O(bL)$. 그리고 $\mathrm{val}_\ell(n)\log\ell$를 모든 $\ell$에 대해 합하면 $\log n$이므로

$$\sum_{\ell\in P_0}\mathrm{loc}_\ell\log\ell=10^6\cdot4f\frac mk\sum_{\ell\in P_0}\mathrm{val}_\ell(D_b)\log\ell\le4\cdot10^6f\frac mk\log D_b\ll f\frac mkbL.$$

**(원문 문제 105.4.2)** $f(m/k)bL\asymp B/L^2$. $B/L^2=fxbL/(mk)$이므로 $f(m/k)bL$과의 비는 $m^2$ 대 $x$이고 $m\asymp\sqrt x$ (문제 37.3.3)이므로 같은 크기이다.

**정리 105.4.1.** 모든 유한 소수 집합 $P_0$에 대해 $\sum_{\ell\in P_0}\mathrm{loc}_\ell\log\ell\ll B/L^2$.

핵심은 **하나의 정수** $D_b$의 로그가 $O(bL)$로 제한되고, 모든 소수에서의 손실이 그 정수의 소인수 분해로 한꺼번에 설명된다는 점이다. 개요의 크기-나누어떨어짐 원리와 같은 모양이다. 로그 크기가 정수를 위에서 눌러 주고, 부치의 합은 그 로그를 넘을 수 없다.

### 3.5. 되돌아보기

원문 문제 105.5.2는 $\mathrm{Int}_b^{(\Delta/2)^3}$를 $D_b$에서 빼면 무엇이 깨지는지 묻는다. $b+1=\ell$이 소수이고 $\ell>kt$이면 $\mathrm{val}_\ell((2b)!)=\lfloor(2\ell-2)/\ell\rfloor=1<H^3$ ($H=\Delta/2>1$)인데 $\ell$은 $\mathrm{Int}_b$의 구간 안에 있다. 그러면 창 추정에서 굵은 시작점 $b+\delta$ 주변에 $\ell$의 배수가 없어야 한다는 나눔 조건이 깨진다는 것이 요지다.

## 4. 직관과 비유

가게(자리)마다 부과되는 손실이 모두 서로 다른 소수의 "벌금"인데, 모든 벌금의 로그 합이 한 장부 $\log D_b$ 안에 모두 적혀 있다. 장부의 총액이 예산 $B/L^2$보다 훨씬 작으니 모든 벌금을 합해도 예산 안에 든다. 가게들이 성기게 있다는 사실(성긴 자리)은 같은 벌금을 두 번 내는 일을 막아 준다.

## 5. 증명 전체에서의 위치

- 정리 105.4.1은 [제103장](ch103-denominators-of-projections-to-lifts.md)의 문제 103.2.1에서 쓰이고, 제8장의 보조 결과로도 인용된다(원문 "Used in"). 이로써 지우기 경계의 합이 예산 $B/L^2$ 안에 든다(정리 103.1.2).
- 문제 105.1.2는 [제107장](ch107-the-cost-of-a-clearing-operator.md)과 제108장에서, 정의 105.1.1은 제107장에서 쓰인다.
- 제3장의 성긴 자리 집합 $\Phi_b$와 제37장의 자료가 입력이다.

## 6. 믿고 쓰는 것

- 쌍대 결함의 경계 (105.1.1)(증명에서 읽음; 경우 나누기 증명은 설명만).
- 창 추정과 "흉터" 지시자들(원문 이 소절에서 "We use the following local window estimate"), Colmez 결정질 주기환 $B_{\max}$.
- 문제 35.2.2의 유한 지표 경계와 정리 35.1.1(결정질 코사이클의 계수).
- Lean 쪽: `New.Selmer.sum_localDefectBound_mul_log_le`의 상수 $4\cdot10^6e^{180}$ 등.

## 7. 여담

- 원문 참고문헌에는 Bhatt–Morrow–Scholze의 적분 $p$-진 호지 이론, Kisin의 결정질 표현과 $F$-결정 등 현대 $p$-진 호지 이론의 핵심 문헌이 있다.
- 문제 105.3.5의 $q_0=18480=2^4\cdot3\cdot5\cdot7\cdot11$은 $\mathrm{lcm}$ 같은 구조이고, $d\equiv q_0/2-1$ 꼴의 소수 $d$는 제2장의 불분해 소수 선택에서 나온다.
