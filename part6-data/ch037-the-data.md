# 제37장. 데이터

> 상위 문서: [GRH 워크북 해설](../README.md) · 제6부 데이터, 공간, 주 부등식
> 이전 장: [제36장. 블랙박스: 고유형식의 갈루아 표현 II](../part5-congruences/ch036-black-box-galois-representations-of-eigenforms-ii.md) · 다음 장: [제38장. 데이터의 존재](ch038-existence-of-the-data.md)

| 원제 | The data |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030300--the-data__workbook.html) |
| 체감 난이도 | ★★★☆☆ (정의가 많아 길지만, 개별 계산은 고등학생도 따라올 수 있는 것이 다수) |
| 증명에서의 역할 | 모든 $x$ 에 대해 길이 $m\asymp\sqrt x$ 의 세타 리프트 사슬을 만들기 위한 모든 매개변수(체, 무게, 수준, 소수)의 목록과 그 크기 관계를 확정한다 |

## 1. 개요

이후 모든 장이 "데이터"라는 한 단어를 쓴다. 이 장이 그 정의다. [제1장](../part1-target/ch001-zeros-to-ramp-sums.md)에서 $R_{q_0}(y)$ 를 위로 억제하는 것이 목표임을 정했고, 이 증명은 길이 $m\approx\sqrt x$ 인 리프트 사슬을 통해 그것을 한다. 이 장은 "그 사슬이 실제로 돌아가려면 정확히 어떤 수와 집합을 골라야 하는가"를 적어 놓은 **재료 목록**이다. 계산은 대부분 크기를 비교하는 기초 부등식이다.

원문 첫머리의 물음을 그대로 옮기면 "각 큰 정수 $x$ 에 대해 길이 $m\asymp\sqrt x$ 의 리프트 사슬을 주는 체, 무게, 수준은 무엇인가"이다. 이 장은 그 답의 **정의** 부분이고, 그런 데이터가 실제로 존재함은 [제38장](ch038-existence-of-the-data.md)에서 보인다.

## 2. 배경 지식

### 2.1. 점근 기호

원문은 $x\to\infty$ 에서 쓰는 기호를 선언한다. $A=O(B)$ 또는 $A\ll B$ 는 $|A|\le C|B|$ ($C>0$ 은 고정된 $q_0,d$ 에만 의존), $A\asymp B$ 는 $A\ll B$ 이고 $B\ll A$, $A=o(B)$ 는 $A/B\to0$, $A\sim B$ 는 $A/B\to1$, $x\ggg1$ 은 "충분히 큰 $x$" 이다. 수학 시간의 "충분히 크다면"과 같은 뜻이다.

### 2.2. 어디서 온 것들인가

- 무한 소점들의 집합 $\Phi$ 와 가중치 $\kappa$, 나머지 $\mathrm{rem}$: [제3장](../part1-target/ch003-galois-fourier-and-averaging.md).
- 이차 지표 $\chi_K$ 와 불활성 소수: [제2장](../part1-target/ch002-inert-primes-and-estimate-b.md).
- 사슬과 제곱근: 제8장.
- 스털링 공식: $\log(y!)=y\log\frac ye+\tfrac12\log(2\pi y)+O(1/y)$. [Rob]에서 가져온다. $\log y!$ 의 크기를 정확히 잰다.

## 3. 상세

### 3.1. 법과 소수 $d$ (1절)

**정의 37.1.1.** 자연수 $q_0,d$ 가 $18480\mid q_0$, $d$ 는 소수, $q_0\mid2(d+1)$, $q_0\nmid d+1$ 을 만족한다. $K=\mathbb Q(\sqrt{-d})$.

**(원문 문제 37.1.1) 가장 작은 $d$.** $q_0\mid2(d+1)$ 이고 $q_0\nmid d+1$ 이면 $2(d+1)/q_0$ 가 홀수여야 한다. $2(d+1)=q_0\cdot(\text{홀수})$ 이므로 $d\equiv q_0/2-1\pmod{q_0}$ 가 된다. $q_0=18480=2^4\cdot3\cdot5\cdot7\cdot11$ 이면 $q_0/2-1=9239$. 이 수가 소수인지 확인하자. $9239$ 는 $2,3,5,7,\ldots$ 로 $\sqrt{9239}\approx96$ 까지 나누어 보면 나누어떨어지는 소수가 없으므로 소수이다(컴퓨터로 확인). 따라서 가장 작은 허용 $d=9239$ 이다. 또 $\varphi(q_0)=\varphi(16)\varphi(3)\varphi(5)\varphi(7)\varphi(11)=8\cdot2\cdot4\cdot6\cdot10=3840$ 이다. 이 값 모두 원문과 같다. $d\equiv7\pmod8$ 도 성립한다: $9239=8\cdot1154+7$.

**(문제 37.1.2) $q_0$ 의 소인수는 $K$ 에서 분해된다.** (i) $p\mid q_0$ 이면 $p\mid(d+1)/4$ 이고 $K$ 에서 분해된다. 풀이: $d\equiv-1\pmod p$ 이므로 $-d\equiv1\pmod p$ 이고, 홀수 $p$ 에서 $-d$ 가 제곱수이므로 $p$ 는 $\mathbb Q(\sqrt{-d})$ 에서 분해된다(이차 상반법칙, 힌트). $p=2$ 에서는 $d\equiv7\pmod8$ 이면 $-d\equiv1\pmod8$ 이므로 분해된다. (ii) $\chi_K(p)\ne1$ 이면 $p\ge13$. (iii) $d=9239$ 이면 가장 작은 불활성 소수는 $19$ 이다. 확인: $-d\bmod p$ 를 구하면 $p=3,5,7,11$ 에서 $1$, $p=13$ 에서 $4$($=2^2$), $p=17$ 에서 $9$($=3^2$), $p=19$ 에서 $14$. $\mathbb F_{19}$ 의 제곱수는 $1,4,9,16,6,17,11,7,5$ 이므로 $14$ 는 제곱수가 아니다. 따라서 $19$ 에서 처음 불활성이 된다. 이는 원문(오일러 판정법으로 13, 17, 19에서 확인)과 같다.

### 3.2. 체와 소점 (2절)

정수 $s\ge1$ 에 대해 $N_0(s)$ 는 $27s$ 보다 큰 가장 작은 $3$ 의 거듭제곱, $N_0(0)=81$ 이다. 예컨대 $s=22$ 이면 $27\cdot22=594$ 이고 $3^6=729>594$ 이므로 $N_0(22)=729$ 이다. 이 수들로

$$q_1:=3q_0N_0(s)2^s,\qquad q_2:=(q_0d)^{s+6}$$

를 정의하고 $E=E_s:=K(\zeta_{q_1})$ 로 둔다. $5040\mid q_1$ 이므로 $E$ 는 원시 5040제곱근을 포함한다(제33장 정리 33.4.1의 Weil 자료 조건과 맞는 것이다). $\Phi$ 는 $E$ 의 무한 소점, $f=|\Phi|$, $\Phi\cong\mathrm{Gal}(E/K)\cong(\mathbb Z/q_1)^\times$. 클래스 $k$ 의 소점을 $[k]$ 로 쓰고 $\tau$ 의 짝(partner)은 $[-n]\tau$ 이다. $\Phi_a:=\mathrm{cl}_{q_0}^{-1}(1)$.

- (문제 37.2.1) $N_0(s)\asymp1+s$, $N_0(s)>24s$. 직관: $3$ 의 거듭제곱 사이의 간격이 3배 이하이므로 $27s<N_0(s)\le81s$.
- (문제 37.2.2) $[E:K]=f=\varphi(q_1)=\varphi(q_0)q_1/q_0$ 이고 $\mathrm{cl}_{q_0}$ 의 모든 올(fiber)은 $q_1/q_0$ 개의 소점을 갖는다. 이유: $q_1/q_0$ 의 모든 소인수가 $q_0$ 를 나누므로 $\varphi(q_1)=\varphi(q_0)\cdot q_1/q_0$.
- (문제 37.2.3) $q_1d\mid q_2$, $E\subset\mathbb Q(\zeta_{q_1d})$ 이고 근 판별식 $\mathrm{rd}_E\le q_1d$. $p\equiv1\pmod{q_1d}$ 이면 $E$ 에서 완전 분해. (근 판별식 $\mathrm{rd}_F=|\mathrm{disc}F|^{1/[F:\mathbb Q]}$.)
- (문제 37.2.4) $s\ge1$ 에서 $\mathrm{rd}_E\ge\mathrm{rd}_{\mathbb Q(\zeta_{2^s})}=2^{s-1}$.

### 3.3. 규모, 계수, 부호 (3절)

**희박 집합.** $\mathcal P\subseteq\Phi$ 가 소수 $P$ 까지에 대해 **희박**(sparse)이라 함은, 각 소수 $\ell\le P$ 와 각 $\sigma\in\mathcal P$ 에 대해 $\mathrm{cl}_{q_{(\ell)}}(\tau/\sigma)=\pm\ell^i$ 를 만족하는 정수 $0<i<N_0(s)$ 가 ($\tau\in\mathcal P$ 에 대해) 많아야 하나라는 뜻이다. ($q_{(\ell)}$ 은 $q_1$ 의 $\ell$ 과 서로소인 부분.)

**정의 37.3.1 (데이터).** 고정된 $(q_0,d)$ 에 대해 $x\in X$ 마다 다음 (1)~(6)을, $x\to\infty$ 에서 (7)을 만족하는 선택의 모임이다. 먼저 정수 $e\ge1$ 을 고르고 $m:=2^e$, $s:=22e$ 로 둔다.

1. 정수 $x,x_1,b\ge2$, $q_1x_1\mid b$, $(\log x_1)^6\le\log b$. $L:=\log b$, $a:=xb$.
2. $r=3^{e'}$ ($e'\ge1$), $\sqrt x\le m\le2\sqrt x$, $x^5\le r\le3x^5$, $s\le32\log x$.
3. 집합 $\Phi_b\subseteq\mathrm{cl}_{q_0}^{-1}(-1)$, $(r+1-m)5r$ 까지의 소수에 대해 희박, $q_1/q_0\le|\Phi_b|L$.
4. 무게 $\kappa:\Phi\to\mathbb Z_{>0}$, $\Phi_b$ 에서 $b$, 그 밖에서 $a/x_1$.
5. $[b^{10},b^{11}]$ 안의 서로 다른 소수 $p_0,p_1\equiv1\pmod{q_2^2}$ 와 $\alpha\in\mathcal O_K$, $\alpha\bar\alpha=p_0p_1=:M$, $\pi_M:=\bar\alpha\in\mathcal O_E$.
6. $L_-:=m\log\bar\kappa+(m-1)\log\frac{M\,\mathrm{rd}_E}{2\pi}-\frac{15}2L$ 에 대해 $N\equiv1\pmod{q_2^2}$ 인 소수 $N$ 이 $0\le\log N-L_-\le\sqrt L$ 을 만족하고 $\pi_N\in\mathcal O_E$, $\pi_N\bar\pi_N=N$.
7. $x\to\infty$ 에서 $b=\exp(x^{o(1)})$, $x=x_1^{o(1)}$, 즉 $\log L=o(\log x)$, $\log x=o(\log x_1)$.

원문은 $k:=r+1-m$, $t:=5r$, $n_j:=k+j(t+1)$ 도 정의하고 초기 공간 $X_0,Y_0$ 의 계수가 각각 $k$, $r$ 이며 린 증명에서는 정부호 공간 $X_0$ 위의 형식을 **열(columns)**, 부정부호 공간 $Y_0$ 위의 형식을 **행(rows)** 이라 부른다고 한다. $M$ 은 **주 수준**(principal level), $N$ 은 **수준**(level)이다.

**크기 관계(문제 37.3.1~37.3.4).**

- (37.3.1) 어떤 고정된 $A>0$ 에 대해서도 $L^A=o(x)$, $x^A=o(x_1)$, $x_1^A=o(b)$. 또 $q_1d=x^{O(1)}$ 이고 $(\log x_1)^2=o(L)$. 이는 항목 (1)과 (7)에서 따라 나온다.
- (37.3.2) 항목 (5)에서 $20L\le\log M\le22L$. 이유: $M=p_0p_1$ 이고 $p_i\in[b^{10},b^{11}]$ 이므로 $\log M\in[20L,22L]$.
- (37.3.3) $m\asymp\sqrt x$, $k\sim r\asymp x^5$. $k=r+1-m$ 이고 $m\le2\sqrt x$ 이므로 $m/r\to0$.
- (37.3.4) $2^s=m^{22}\asymp x^{11}$ 이고 $q_1/q_0\asymp q_1\asymp f\asymp x^{11}\log x$. 근거: $s=22e$, $2^s=(2^e)^{22}=m^{22}$.

**공간의 사슬(문제 37.3.5).** $0\le j<m$ 에 대해 $Y_j=X_j\perp S_j$ 로 $X_j=E^{n_j}$ 의 그람 행렬은 단위 행렬 $I_{n_j}$, $S_j$ 는 기저 $f_0,\ldots,f_{s_j-1}$ ($s_j=m-1-j$) 로 유일한 비영 짝지음이 $h(f_i,f_{s_j-1-i})=1$ 이고 $s_j$ 가 홀수일 때 가운데 벡터에서 $h(f_i,f_i)=-N$ 이다. 끝점 $Y_m$ 은 표준 정부호 공간 $E^{n_m-1}$ 이다. 각 무한 소점에서 $Y_j$ 의 계수는 $r+jt$, 음의 지수(negative index)는 $\lfloor(m-j)/2\rfloor$ 이다. 곧 사슬을 한 단계 오르는 동안 부정부호성은 $\approx m/2$ 에서 $0$ 으로 줄어들어 마지막에 정부호가 된다.

### 3.4. 무게와 두 양 (4절)

원문의 질문은 "도함수의 유한 나누어떨어짐을 고려한 뒤 크기가 얼마나 남는가"이다.

$\mathrm{CS}(d):=\gamma-L'(1,\chi_K)/L(1,\chi_K)$ ($\gamma$ 는 오일러 상수), $\lambda_1(n):=\Lambda(n)(1-\chi_K(n))$, $\Omega:=2\pi e^{\mathrm{CS}(d)}/\mathrm{rd}_E$ 로 둔다.

$$s_{\mathrm{fin}}(y,\sigma):=\sum_{\substack{n\le a\\(n,q_1)=1}}\lambda_1(n)\Bigl(\frac yn-\kappa([-n]\sigma)\Bigr)_+,\qquad s_\infty(j):=\log j!+j\log\frac M\Omega.$$

$s_\infty(j)$ 는 $j$ 차 도함수의 **크기**, $s_{\mathrm{fin}}(\kappa(\sigma),\sigma)$ 는 그 **보장된 나누어떨어짐**이다. [제3장](../part1-target/ch003-galois-fourier-and-averaging.md)의 소수 합과 같은 형태이다.

- **방향량** $h_{\mathrm{dir}}:=\sum_{\tau\in\Phi}(s_\infty(\kappa(\tau))-s_{\mathrm{fin}}(\kappa(\tau),\tau))$.
- **주량** $h_{\mathrm{main}}:=mk\,h_{\mathrm{dir}}$.
- **오차 단위** $U:=faL^3$.

정의 37.4.1: 분모 예산 $B:=U/(mk)$.

$s_{\mathrm{main}}:=a(\log a-\log\bar\kappa+c_1)$ ($c_1=-1-\mathrm{CS}(d)$), $\mathrm{rem}:=\sum_{\tau\in\Phi_a}(s_{\mathrm{fin}}(a,\tau)-s_{\mathrm{main}})$ 이고 [제3장](../part1-target/ch003-galois-fourier-and-averaging.md)의 중심화 항등식으로

$$\frac{\mathrm{rem}}a=|\Phi_b|\bigl(R_{q_0}(x)-R_{q_0}(x_1)\bigr)+|\Phi_a|R_1(x_1).$$

**크기 관계(문제 37.4.1~37.4.7).**

- (37.4.1) $x_1\mid a$ 이고 모든 $\tau$ 에서 $a/x_1\le\kappa(\tau)\le b$.
- (37.4.2) $0\le y\le a$ 이면 $0\le s_{\mathrm{fin}}(y,\sigma)\ll y\log x_1$, 지지집합은 $n<x_1$.
- (37.4.3) $\log(1/\Omega)\sim11\log x$, $\log(M/\Omega)\asymp L$.
- (37.4.4) 스털링 공식으로 $s_\infty(y)=y\log\frac{yM}{e\Omega}+\tfrac12\log(2\pi y)+O(1/y)$. $1\le y\le a$ 에서 $s_\infty(y)\asymp yL$. 유도는 간단하다. $s_\infty(y)=\log y!+y\log(M/\Omega)$ 에 $\log y!=y\log(y/e)+\ldots$ 를 넣으면 된다.
- (37.4.5) $s_\infty(\kappa(\tau))-s_{\mathrm{fin}}(\kappa(\tau),\tau)\asymp L\kappa(\tau)$. 그러므로 $h_{\mathrm{dir}}\asymp bL|\Phi_b|$ 이고 $h_{\mathrm{dir}}\ge b|\Phi_a|$.
- (37.4.6) $h_{\mathrm{main}}/(UL)\to+\infty$. 즉 주량이 오차 단위의 어떤 상수배보다도 커진다. 이 장에서 가장 중요한 결과이다. 힌트에 따르면 문제 37.4.5와 $L|\Phi_b|\ge q_1/q_0=f/\varphi(q_0)$ 를 쓰고 $mk$ 와 $xL^4$ 를 비교한다. 증명 전체에서 $H=h_{\mathrm{main}}\ge0$ 을 쓰는 근거가 된다(전체 개요 §5의 $H\ge0$).
- (37.4.7) $s_{\mathrm{main}}/a=\log x_1-\frac{|\Phi_b|}{f}\log(x_1/x)+c_1$, 비율 $\frac1{\varphi(q_0)L}\le|\Phi_b|/f\le\frac1{\varphi(q_0)}$. 따라서 $s_{\mathrm{main}}/a\asymp\log x_1$.

### 3.5. 수준 소수 (5절)

- (문제 37.5.1) 분해되는 서로 다른 소수 $h_K+1$ 개 중에 곱이 $\alpha\bar\alpha$ ($\alpha\in\mathcal O_K$) 꼴인 쌍이 있다. 이는 **비둘기집 원리**이다. 각 소수 위의 소 아이디얼의 아이디얼 류는 류군 $\mathrm{Cl}(K)$ (위수 $h_K$) 안에 있고, 소수 $h_K+1$ 개이면 두 소수의 아이디얼 류가 같다. 풀이: 각 소수 $p_i$ 위의 소 아이디얼 $\mathfrak p_i$ 를 하나씩 고르면, 둘이 같은 류에 속하는 $i\ne j$ 가 있다. 그러면 $\mathfrak p_i\bar{\mathfrak p}_j$ 의 류는 $[\mathfrak p_i][\mathfrak p_j]^{-1}=1$ 이라 주 아이디얼 $(\alpha)$ 이고, $\alpha\bar\alpha$ 는 $\mathfrak p_i\bar{\mathfrak p}_i\mathfrak p_j\bar{\mathfrak p}_j=(p_ip_j)$ 를 생성하므로 $\alpha\bar\alpha=p_ip_j$ (양수이므로 단위 인수 없이)이다.
- (문제 37.5.2) $p\equiv1\pmod4$ 인 모든 소수는 $\pi\bar\pi$ ($\pi\in\mathbb Z[i]\subset\mathcal O_E$). 이는 $p=a^2+b^2$ ([IR, Prop. 8.3.1]) 이면 $\pi=a+bi$ 이기 때문이다. $4\mid q_1$ 이므로 $i\in E$ 이다.

**$L_-$ 의 의미.** 항목 (6)에서 $\log N$ 의 창이 왜 $L_-$ 에서 시작하는가. 원문의 설명: $O(L)$ 오차 내에서 끝점은 $a$ 당 크기 $a$ 차 도함수가 주 소수 합을 초과하는 양의 $m$ 배이므로, 수준 $N$ 에서 얻는 절약 $a\log N$ 이 그 초과분을 갚는다.

- (문제 37.5.3) $\frac ma(s_\infty(a)-s_{\mathrm{main}})=L_-+\log\frac{M\mathrm{rd}_E}{2\pi}+\frac{15}2L+o(1)$. 특히 $aL_-=m(s_\infty(a)-s_{\mathrm{main}})+O(aL)$. $\mathrm{CS}(d)$ 가 $\Omega$ 와 $c_1$ 에서 상쇄된다(힌트).
- (문제 37.5.4) $L_-\asymp mL$.
- (문제 37.5.5) $\log N\asymp mL$, $M<N$.

원문은 린(Lean) 대응도 알린다. `Parameters`, `Data` 가 데이터를, `Data.constantBound_le`, `Data.log_N_mem_Icc` 가 명시적 경계를, `Data.directionAmount`, `Data.mainAmount`, `Data.totalRemainder` 가 두 양과 나머지를 나타낸다. 규모 가설로 $10^{12}C\le\log L$, $L^{100}\le x$, $x^{10^6}\le x_1$, $x_1^{10^6}\le b$, $(\log x_1)^6\le L$ 이 쓰인다.

### 3.6. 복습 문제 (6절)

원문 문제 37.6.1: 항목 (3)의 하한을 버리고 $\Phi_b$ 를 $-1$ 의 올 속의 한 소점으로 하면 $h_{\mathrm{main}}/(UL)\to0$ 임을 보이라. 증명 중 어디서 하한이 쓰이고, 항목 (3)의 어떤 조건이 $\Phi_b$ 를 올 전체로 잡지 못하게 막는가. 이 해설에서는 풀이하지 않는다.

## 4. 직관과 비유

이 장은 큰 공사의 **자재 명세서**이다. 길이 $m$ 의 사슬(건물의 층수), 체 $E$ (건축 부지), 무게 $\kappa$ (층마다 쓰는 철근 굵기), $M,N$ (기초에 박는 말뚝), $\Phi_b$ (보강 구역)를 명세하고, 이 자재들이 서로 맞물리는 크기 관계($L^A=o(x)$ 같은 부등식)를 미리 정해 둔다. 후속 장은 이 명세서를 읽고 건물을 짓는다.

## 5. 증명 전체에서의 위치

- 원문은 이 장의 정의 37.1.1이 제3장, 제38장, 제42장, 제61장에서, 정의 37.3.1이 사실상 모든 후속 장(제3장, 제4장, 제38장 정리 38.1.1, 제39장, 제42장, 제43장 정의 43.4.1, ... 제115장, 개요)에서 쓰인다고 표시한다. 문제 37.3.1은 거의 모든 장에서 점근 관계로 쓰인다.
- 문제 37.4.6은 제42장([제42장](ch042-theorem-c-and-the-main-inequality.md))과 개요에서 쓰인다. 주 부등식을 도출할 때 $H\ge0$ 이 필요하기 때문이다.
- [제38장](ch038-existence-of-the-data.md)은 이 정의를 만족하는 데이터가 모든 큰 $x$ 에 대해 존재함을 보인다. [제39장](ch039-spaces-forms-and-twists.md), [제40장](ch040-source-forms-target-forms-and-twists.md), [제41장](ch041-theta-lifts-and-the-target-lattice.md)은 이 데이터 위에 공간과 형식을 세운다.

## 6. 믿고 쓰는 것

이 장은 정의가 중심이며 증명이 필요한 문제들은 초등적이다. 외부에서 들여오는 것은 원분체의 판별식([Wa, Ex. 2.1, Prop. 2.7]), 탑에서의 판별식과 유수 유한성([Ne]), 이차 상반법칙, 체비쇼프의 $\psi(u)\ll u$ ([RS]), 스털링 공식의 나머지 평가([Rob]), 두 제곱수의 합([IR])이다.

## 7. 여담

- $q_0$ 의 최소값 $18480=2^4\cdot3\cdot5\cdot7\cdot11$ 이다. 가장 작은 $d=9239$ 이므로 $K=\mathbb Q(\sqrt{-9239})$ 이다.
- 원문은 원시 5040제곱근을 요구한다. $5040=7!=2^4\cdot3^2\cdot5\cdot7$ 이며 제33장 문제 33.4.6의 단서이다.
- 원문 문제 37.5.2의 $p=a^2+b^2$ 는 페르마의 두 제곱수 정리(Fermat's theorem on sums of two squares)이다.
