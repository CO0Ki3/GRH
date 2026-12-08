# 제44장. 두 번 펼치기: 그람 연산자를 유리점 위의 합으로

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제43장. 정리 B: 충분한 형식](ch043-bessel-poincare-series-and-their-gram-operators.md) · 다음 장: [제45장. 블랙박스: 이산 계열과 대각합 비교](ch045-black-box-discrete-series-and-the-comparison-of-traces.md)

| 원제 | Unfolding twice: Gram operators as sums over rational points |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051900--unfolding-twice-gram-operators-as-sums-over-rational-points__workbook.html) |
| 체감 난이도 | ★★★★★ (1~2절의 유한 모형은 ★★☆☆☆) |
| 증명에서의 역할 | 정리 B의 2차 모멘트 계산 도구. 그람 연산자 $\mathcal K_s$의 각 성분을 유리점 위 "진폭 합"으로 쓰는 블록 항등식(정리 44.3.2)을 제시한다. |

## 1. 개요

[제43장](ch043-bessel-poincare-series-and-their-gram-operators.md)의 정리 B는 그람 연산자 $\mathcal K_s=\mathcal P^{\circ*}\rho(s)\mathcal P^\circ$의 2차 모멘트 $\sum_s\|\mathcal K_s\|^2$를 위에서 누르는 데 기댄다. 이 장은 그 $\mathcal K_s$를 **계산 가능한 꼴**로 쓰는 법을 준다. 방법은 페테르손 공식과 같다. 푸앵카레 급수 두 개의 내적을 구할 때 첫 번째를 "펼치고(unfold)" 두 번째를 항별로 전개한다. 그러면 각 성분이 "유한 성분이 정수이고 환원이 $s$인 유리점들"에 대한 합이 된다.

이 장은 세 부분이다. (1) 유한군 모형에서 모든 것이 손으로 계산되는 장난감 예시, (2) 2차 모멘트의 **최솟값**이 얼마인가, (3) 실제 데이터에 대한 **블록 항등식**과 이를 쓰기 위한 베셀 함수 정리(44.3.1). 증명 전체에서는 "2차 모멘트가 $D_{\mathrm{main}}=D_X^2/(\deg\cdot\mathrm{mass}_r)$ 정도"라는 것이 핵심 추정의 기준선이 된다.

## 2. 배경 지식

- **그람 연산자와 2차 모멘트**: [제43장](ch043-bessel-poincare-series-and-their-gram-operators.md) 참조. $\|\cdot\|$는 힐베르트-슈미트 노름, 즉 $\|L\|^2=\mathrm{Tr}(L^*L)$(성분의 절댓값 제곱의 합).
- **양의 정부호형**(positive type): 함수 $\Theta$가 군 위에서 $\langle u_s,u_t\rangle=\Theta(s^{-1}t)$를 만족하는 벡터 $u_s$가 있으면 양의 정부호형이다. 이 장에서 $\Theta(s)=\|\mathcal K_s\|^2$이 그렇다.
- **슈어 직교 관계**(Schur orthogonality): 기약 표현 $\pi$에 대해 $\sum_{\gamma\in\Gamma}|\langle\pi(\gamma)v,v'\rangle|^2=|\Gamma|\,\|v\|^2\|v'\|^2/\dim V_\pi$. 군 표현론의 고전 정리다[^1].

## 3. 상세

### 3.1. 유한 모형 (원문 §44.1)

**정의 44.1.1**(유한 모형)은 다음으로 이루어진다. 유한군 $\bar G\supseteq\Gamma\supseteq\Gamma_X$, $\Gamma$의 유니터리 표현 $\pi$($V_\pi$ 위), $\Gamma_X$의 표현 $\sigma_X$($V_X$ 위), 그리고 등변 사상 $\jmath:V_X\to V_\pi$($\jmath^*\jmath=c_0$). **형식**은 $\varphi(\gamma g)=\pi(\gamma)\varphi(g)$를 만족하는 함수 $\varphi:\bar G\to V_\pi$이고, $\bar G$는 오른쪽 이동 $(\rho(s)\varphi)(g)=\varphi(gs)$로 작용한다. 푸앵카레 사상 $P:V_X\to\mathcal Y$는 $\Gamma$ 위에서 $c_0^{-1/2}\pi(g)\jmath w$, 밖에서 0인 함수다.

이 모형에서는 "$P$는 등거리사상이고 $\mathcal K_s=c_0^{-1}\jmath^*\pi(s)\jmath$ ($s\in\Gamma$), $\mathcal K_s=0$ ($s\notin\Gamma$)"가 성립한다(원문 문제 44.1.2; 힌트: $\langle\rho(s)Pw,Pw'\rangle$의 지지집합이 코셋 $\Gamma$ 하나뿐이라 항이 많아야 하나). 모형에서는 $\bar R_0:=\Gamma_X$, $\rho_{\mathrm{Bes}}:=\sigma_X$로 둔다.

**가장 작은 경우를 직접 계산하기 (원문 문제 44.1.5, 44.1.6).** 가우스 정수 $\mathbb Z[\mathrm i]$에서 $2+\mathrm i$로의 환원은 $\mathrm i\mapsto 3$인 환 사상 $\mathbb Z[\mathrm i]\to\mathbb F_5$다. 실제로 $3^2=9\equiv-1\pmod5$이므로 $3$은 $\mathbb F_5$에서 $-1$의 제곱근이다. $\mu_4$가 $\mathbb F_5^\times$($=\{1,2,3,4\}$)에 단사로 들어가므로 위수 32인 단항 행렬군 $\Gamma_{I_2}$는 $\bar G=\mathrm{GL}_2(\mathbb F_5)$에 단사로 들어간다.

$|\mathrm{GL}_2(\mathbb F_5)|=(5^2-1)(5^2-5)=24\cdot20=480$이고, 지표는 $480/32=15$. 표준 표현 $V_\pi=\mathbb C^2$로 $\dim\mathcal Y=15\cdot2=30$이다. 또한 $|\bar G|\cdot\mathrm{mass}_2\cdot\dim V_\pi=480\cdot\tfrac1{32}\cdot2=30$으로 일치한다(원문 44.1.5).

이제 $\Gamma_X=\{\mathrm{diag}(u,1)\}$(위수 4), $V_X=\mathbb Ce_1$, $\jmath$는 포함사상($c_0=1$, $D_X=1$)으로 둔다. $s\in\Gamma$에 대해 $\mathcal K_s=\langle\pi(s)e_1,e_1\rangle$는 $s$의 $(1,1)$ 성분이다. 단항 행렬에서 $(1,1)$ 성분이 0이 아닌 것은 대각 행렬뿐이고(개수 $4\cdot4=16$), 그때 $|\mathcal K_s|=1$이다. 따라서

$$\sum_{s\in\bar G}\|\mathcal K_s\|^2=16\cdot1^2+464\cdot0=16 .$$

이 16은 $\bar R_0$의 네 원소가 기여하는 $|\bar R_0|D_X=4$와, 나머지 세 코셋 $\bar R_0\,\mathrm{diag}(1,u)$ ($u\neq1$)가 각 4씩 기여하는 12의 합이다. 즉 2차 모멘트의 상당 부분이 $\bar R_0$ **밖**에서 온다. (43장 3.4의 "수준 1 그람 성분"과 대응: 항등 클래스 $\delta_{jj'}$, 이 세 클래스가 $3\delta_{jj'}$.)

**문제 44.1.7**: 이 장난감에서 $\|\mathcal K-1\|^2=9D_{\mathrm{toy}}$이다. 힌트대로 $2j,2j'<a$이면 $\delta_{j',a-j}=0$이라 $\mathcal K_{jj'}=4\delta_{jj'}$이고, $\mathcal K-1=3\cdot\mathrm{id}$이므로 힐베르트-슈미트 노름 제곱은 $9D_{\mathrm{toy}}$다. 그래서 수준 1에서는 그람 연산자가 항등에 가깝지 않다(정리 B가 주 수준을 쓰는 이유).

### 3.2. 최소 2차 모멘트 (원문 §44.2)

9장의 문제 9.2.5는 $pP$가 등거리이면 $|\bar G|D_X^2\le\dim\mathcal Y_0\sum_s\|\mathcal K_s\|^2$이라고 한다. **언제 등호인가?** 원문 문제 44.2.1: $\pi$가 기약이면 $\sum_s\|\mathcal K_s\|^2=|\Gamma|D_X^2/\dim V_\pi$이고 등호가 성립한다. 증명 아이디어는 슈어 직교 관계를 $V_X$의 정규직교기저에 적용하는 것이다. 위 예시에서 $32\cdot1/2=16$, $30\cdot16=480=|\bar G|$로 확인된다.

$\deg=\dim V_\pi$, $\mathrm{mass}=1/|\Gamma|$로 두면 하한은 $D_X^2/(\deg\cdot\mathrm{mass})$이다. 이것이 $D_{\mathrm{main}}$의 유한군 아날로그다. 문제 44.2.2는 $\pi$가 기약이 **아니면** 2차 모멘트가 훨씬 클 수 있음을 보인다. $V_\pi=\mathrm{Sym}^8(\mathbb C^2)$, $j=0$이면 2차 모멘트는 16인데 기준량 $32/(a+1)=32/9$이므로 비는 $16/(32/9)=9/2$. (원문: "the ratio is $9/2$".)

두 번째 예 ($S_3$): $V_\pi=\{x\in\mathbb C^3:\sum x_i=0\}$(2차원 기약 표현), $\Gamma_X=1$, $\jmath(1)=(e_1-e_2)/\sqrt2$이면 $\mathcal K_s$ 값은 (사전식 순서로) $1,\tfrac12,-1,-\tfrac12,-\tfrac12,\tfrac12$이고 $\sum|\mathcal K_s|^2=1+\tfrac14+1+\tfrac14+\tfrac14+\tfrac14=3=6/2$. 기약이므로 등호다.

### 3.3. 블록 항등식 (원문 §44.3)

**고전 모형.** 푸앵카레 급수 $P_n$(무게 $k$, 지수 $n$)에 대해 $\langle P_n,P_m\rangle=\Gamma(k-1)(4\pi m)^{1-k}p_n(m)$이고, $P_n$의 $m$번째 푸리에 계수는 $\Gamma_\infty$ 항에서 $\delta(n,m)$, 하단 왼쪽 성분이 $\pm c$인 항에서 $2\pi\mathrm i^{-k}(m/n)^{(k-1)/2}c^{-1}S(n,m;c)J_{k-1}(4\pi\sqrt{mn}/c)$다(원문 문제 44.3.1). 여기서 $S$는 클루스터만 합, $J$는 베셀 함수다.

**증명의 설정에서의 대응.** $\Gamma_\infty\to$ 베셀 부분군 $R=\mathcal U\rtimes U(X_0)$의 유리점들, $e(mz)\to$ 각 무한 자리 $\tau$의 베셀 함수, 지표 $m\to$ (클래스, 베셀 좌표)의 쌍. $\delta(n,m)$이 $\rho_{\mathrm{Bes}}(s)$가 되고 클루스터만 항들이 "$R(F)$ 밖 유리점 합"이 된다. 원문은 이 합이 **무한 항**일 수 있다고 주의한다.

**정리 44.3.1**(베셀 함수; 원문은 이것을 **입력으로 받아들인다**). $x\ggg1$일 때 각 무한 자리 $\tau$에서 유한 집합 $I_\tau$, 이산계열의 **형식 차수**(formal degree) $d_\tau>0$, 연속 함수 $W_\tau,W^\flat_\tau:G_\tau\to\mathbb C^{I_\tau}$가 존재하여 (a) $\mathcal U_\tau$-지표 $\psi_{\mathcal U}$와 $U(X_0)_\tau$-표현에 대한 동변성, (b) $\int W_{\tau,i}\overline{W_{\tau,j}}=\delta_{ij}$(정규직교), (c) 상관 함수의 제곱적분이 $|I_\tau|^2/d_\tau$, (d) 베셀 길이에서 잘라낸 $W^\flat_\tau$와 $W_\tau$의 차가 $b^{-2r^3f}|I_\tau|$ 이하, (e) 우세함수(majorant) $A_\tau$가 존재한다. 증명은 46장(노름·상관 공식, 45장의 정리 45.2 이용)과 58장(절단 추정)에 있다.

**따름정리 44.3.1**(실수 띠 한계)은 포아송 합산용 국소 형식 추정이며 대학원 수준의 길고 기술적인 서술이다. 이 해설에서는 "마지막 바닥 형식이 $(1+O(b^{-10}))/d_\tau$ 이하"라는 한 줄만 소개한다.

**정의 44.3.1.** 클래스 $c,c'$와 유리점 $\gamma\in U(Y_0)(F)$에 대해 **진폭**(amplitude)을

$$\mathrm{Amp}_\gamma(c,c')_{ij}:=\int_{G_\infty}u_c(y)\,u_{c'}(\gamma_\infty^{-1}y)\,W_i(y)\,\overline{W_j(\gamma_\infty^{-1}y)}\,dy$$

로 정의하고, **진폭 합** $\mathrm{Amp}(\mathfrak S;c,s,c')$는 $h_c^{-1}\gamma_fh_{c'}$이 정수적이고 환원이 $s$인 $\gamma\in\mathfrak S$에 대한 합이다.

**정리 44.3.2**(블록 항등식). 모든 $c,c',i,j,s$에 대해

$$\bigl\langle\mathcal P^\circ e_{c,i},\,\rho(s)\mathcal P^\circ e_{c',j}\bigr\rangle=\nu^{-1}\,\mathrm{Amp}\bigl(U(Y_0)(F);c,s,c'\bigr)_{ij}.$$

증명 스케치(원문 설명): 첫 번째 급수를 기본영역 위에서 펼친 뒤 나머지 이동을 전개하고, 유한 지지집합의 겹침을 계산한다. 중요한 한 줄은

$$\int 1_{h_cK_M}(x)\,1_{h_{c'}K_M}(\gamma_f^{-1}x\tilde s)\,dx=\mathrm{vol}(K_M)\,1_{K_M\tilde s}(h_c^{-1}\gamma_fh_{c'}).$$

$K_M$이 정수군에서 정규부분군이라 두 지지집합이 $K_M$의 좌잉여류이기 때문이다. 이 부피가 지도의 스케일링 인자와 상쇄된다. 합과 적분의 교환은 [GL]의 합산 가능성 추정이 보장한다(여기서는 입력으로 받는다).

**정의 44.3.2.** $D_{\mathrm{id}}:=|\bar R_0|D_X$, $D_{\mathrm{main}}:=D_X^2/(\deg\cdot\mathrm{mass}_r)$. 데이터에서는 $b^{11kf}D_{\mathrm{id}}\le D_{\mathrm{main}}\le(M/b^6)^{kf}D_{\mathrm{id}}$ ([GL]에서 가져온 "모멘트 창").

문제 44.3.2: $\|\mathcal K_s\|^2=\nu^{-2}\sum_{c,c'}\|\mathrm{Amp}(U(Y_0)(F);c,s,c')\|^2$ (성분 절댓값 제곱의 합; 켤레는 절댓값을 안 바꾼다).

### 3.4. 베셀 부분군과 근사 등거리 (원문 §44.4)

$\mathcal K_{st}=\mathcal K_s\rho_{\mathrm{Bes}}(t)$ ($t\in\bar R_0$)이면 $\rho(t)\mathcal P^\circ=\mathcal P^\circ\rho_{\mathrm{Bes}}(t)$ (문제 44.4.1; $d:=\rho(t)\mathcal P^\circ x-\mathcal P^\circ\rho_{\mathrm{Bes}}(t)x$에 대해 $\mathcal P^{\circ*}\rho(s^{-1})d=0$을 보인다). 이로부터

$$\sum_{t\in\bar R_0}\|\mathcal K_t-\rho_{\mathrm{Bes}}(t)\|^2=|\bar R_0|\cdot\|\mathcal P^{\circ*}\mathcal P^\circ-1\|^2$$

(문제 44.4.3). 즉 $\bar R_0$ 위의 합이 작으면 $\mathcal P^\circ$가 근사 등거리다. 또 $\|\mathcal K_s\|^2$는 양의 정부호형이므로 $\|\mathcal K_s\|^2\le\|\mathcal K_1\|^2$ (문제 44.4.5). 문제 44.4.6: 장난감에서 $D_{\mathrm{id}}=4$, $D_{\mathrm{main}}=16$, 비는 $1/4$. 실제 데이터에서는 $\bar R_0$ 원소들이 $O(b^{-11kf}D_{\mathrm{main}})=o(D_{\mathrm{main}})$만 기여하므로 $D_{\mathrm{main}}$ 크기의 2차 모멘트는 거의 전부 $\bar R_0$ **밖**에서 나와야 한다.

### 3.5. 되돌아보기 (원문 §44.5)

문제 44.5.1은 블록 항등식을 두 번 펼쳐서 증명하라는 것이고, 44.5.2는 $K_M$ 대신 정규가 아닌 $K$를 쓰면 부피와 합 조건이 어떻게 바뀌는지, 어느 단계에서 정규성을 쓰는지를 묻는다. 원문은 힌트만 제공한다.

## 4. 직관과 비유

두 개의 스탬프 도장을 서로 겹쳐 눌러 보는 상황이다. 겹침의 정도(내적)를 구하려면 첫 도장이 찍힌 영역만 고정하고(펼치기) 둘째 도장의 모든 회전 사본이 그 위에 얼마나 겹치는지를 하나씩 센다. 사본의 "위치"가 유리점 $\gamma$이고, 겹치는 양이 진폭이다. 겹침을 환원 $s$별로 모은 것이 $\mathcal K_s$다.

## 5. 증명 전체에서의 위치

- 정리 43.4.2(정리 B)의 2차 모멘트 입력은 이 장의 블록 항등식으로 쓰이고, 실제 합 추정은 47, 48, 49, 63, 64, 66, 67장에서 이루어진다(원문 "Used in" 목록).
- 베셀 함수 정리 44.3.1은 [제45장](ch045-black-box-discrete-series-and-the-comparison-of-traces.md), [제46장](ch046-a-bessel-function-at-a-real-place.md)에서 이어진다.

## 6. 믿고 쓰는 것

- 정리 44.3.1(베셀 함수): 이 장에서는 입력. 증명은 46장(노름·상관 공식, 정리 45.2 사용)과 58장(정리 58.2.1)에 있다.
- 합산 가능성(summability) 추정과 모멘트 창 $b^{11kf}D_{\mathrm{id}}\le D_{\mathrm{main}}\le(M/b^6)^{kf}D_{\mathrm{id}}$: Lean 쪽 [GL]에서 가져옴.
- $\mathcal K_{st}=\mathcal K_s\rho_{\mathrm{Bes}}(t)$: 증명에서 가져옴.
- 쓰이는 Lean 이름: `Data.hasAmplitudeBlocks_scaledPoincare`, `Filling.petersson_poincare` 등.

## 7. 여담

- 푸앵카레 급수의 내적에서 클루스터만 합이 나오는 페테르손 공식을 상대적 대각합 공식으로 증명한 논문으로 Knightly–Li가 인용된다([KL]).
- 이 장의 "최솟값은 기약 표현일 때 달성"은 슈어 직교 관계에서 나오며, 원문의 $S_3$ 예는 가장 작은 비가환군의 2차원 기약 표현이다.

[^1]: Serre의 『유한군의 선형 표현』(Linear Representations of Finite Groups)이 원문의 참고문헌이다.
