# 제42장. 주 부등식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제6부 데이터, 공간, 주 부등식
> 이전 장: [제41장. 세타 리프트와 목표 격자](ch041-theta-lifts-and-the-target-lattice.md) · 다음 장: [제43장. 정리 B: 충분한 형식](../part7-theorem-b/ch043-bessel-poincare-series-and-their-gram-operators.md)

| 원제 | The main inequality |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T031100--theorem-c-and-the-main-inequality__workbook.html) |
| 체감 난이도 | ★★★☆☆ (정리 A, B, C 를 블랙박스로 받으면 나머지는 거의 초등적인 부등식 정리) |
| 증명에서의 역할 | 정리 A, B, C 를 조합해 주 부등식 $(m\,\mathrm{rem})_+\ll faL^4$ 를 얻고, 이를 소수 합의 나머지 $R_{q_0}(y)\le y^{-1/2+\varepsilon}$ 와 GRH 로 연결한다 |

## 1. 개요

이 장이 이 증명의 **조립 공장**이다. 앞의 장들은 재료(데이터, 공간, 격자)를 만들었고, 정리 A(제68장), B(제43장), C(제89장)는 블랙박스로 받는다. 이 장은 세 정리의 결론을 모아 두 번의 변환을 한다.

1. **주 부등식**: 크기(그람 행렬식의 상한)와 나누어떨어짐(하한)의 비교에서 $(m\,\mathrm{rem})_+\ll faL^4$ 를 얻는다(정리 42.1.1).
2. **정리로의 환원**: 이를 $m\gtrsim\sqrt x$ 로 나눠 $R_{q_0}(x)\le x^{-1/2+o(1)}$ 를 얻고(문제 42.2.3), 실수 $y$ 로 확장하여 [제1장](../part1-target/ch001-zeros-to-ramp-sums.md)의 한쪽 방향 기준(one-sided criterion)에 넣어 $\mathrm{Re}\,s>1/2$ 에서 $L(s,\chi)\ne0$ 을, 곧 GRH를 얻는다(정리 42.2.2, 문제 42.2.7).

원문은 증명이 옳다고 확정된 것이 아니라 학계에서 검증 중인 주장임을 앞에서 밝히므로, 이 해설도 "이 장은 ~을 보인다고 주장한다"는 입장에서 읽는다. 위 두 변환의 산술 자체는 원문이 "초등적"이라 부르는 부분이다.

## 2. 배경 지식

### 2.1. 아다마르 부등식

양의 정부호 에르미트 행렬의 행렬식은 대각 성분의 곱 이하이다. $2\times2$ 에서는 $\begin{pmatrix}A&B\\\bar B&C\end{pmatrix}$ 에 대해 $\det=AC-|B|^2\le AC$ 이다. 기하학적으로는 "평행사변형의 넓이는 두 변의 길이의 곱 이하(직각일 때 같다)"는 사실이고, 일반 차원에서는 "평행다면체의 부피는 각 변 길이의 곱 이하"이다. 그람 행렬식이 부피의 제곱이므로 $\det(\text{Gram})\le\prod\|y_i\|^2$ 이다. 이 부등식이 "각 벡터가 짧다 $\Rightarrow$ 공부피가 작다"를 준다. 원문은 [HJ]를 인용한다.

### 2.2. 이 증명의 구조 요약

[제1장](../part1-target/ch001-zeros-to-ramp-sums.md)과 개요: 소수 합의 나머지 $R_{q_0}(y)$ 가 $y^{-1/2+\varepsilon}$ 이하이면(한쪽 방향) 영점이 임계선 밖에 있을 수 없다. 이 장은 그 부등식을 정리 A, B, C 에서 얻는다.

### 2.3. 기호

$L=\log b$, $U=faL^3$, 주량 $h_{\mathrm{main}}$ 과 총 나머지 $\mathrm{rem}$ 은 [제37장](../part6-data/ch037-the-data.md) 4절의 것이다. 문제 37.4.6에서 $h_{\mathrm{main}}/(UL)\to+\infty$ 이므로 $x$ 가 크면 $h_{\mathrm{main}}>0$ 이다.

## 3. 상세

### 3.1. 입력: 세 정리의 결론 (1절)

사용하는 군, 공간, 격자는 [제39장](ch039-spaces-forms-and-twists.md), [제40장](ch040-source-forms-target-forms-and-twists.md), [제41장](ch041-theta-lifts-and-the-target-lattice.md)의 것이다. 유한군 $\bar G$, 분기 원천 형식의 공간 $S_{\mathrm{ram}}$ (정수 형식의 부분집합 $S_{\mathrm{ram}}^{\mathrm{int}}$), 목표 형식 $T$ (차원 $d_T$), 좌표 벡터 $v_\sigma(y)$ 와 그람 행렬 $G$ 에서 오는 제곱 길이 $\|y\|_\sigma^2$, 가족의 공부피와 지수. 정리 68.3.2와 43.4.2는 같은 선형 사상 $A_g:S_{\mathrm{ram}}\to T$ ($g\in\bar G$, 제68장에서 고정된 한 사상의 정규화된 평행이동들)를 다룬다. 충분히 큰 $x$ 에서 다음이 성립한다.

- **(A1) 짧은 형식 (정리 68.3.2(a)).** 공통 상계 $w=h_{\mathrm{main}}-m\,\mathrm{rem}+O(U)$ 가 있어서, 모든 $g$, $\sigma$ 에 대해 $\|A_g\varphi\|_\sigma^2\le\exp(w)$ 인 정수 형식 $\varphi\in S_{\mathrm{ram}}^{\mathrm{int}}$ 들이 $S_{\mathrm{ram}}$ 의 생성집합 $S_{\mathrm{short}}$ 를 이룬다.
- **(A2) 지수 (정리 68.3.2(b)).** 유한 $J\subseteq\bar G$ 에 대해 $\bigcup_{g\in J}A_g(S_{\mathrm{ram}}^{\mathrm{int}})$ 에서 뽑은 모든 유한 가족의 지수는 $O(|J|\dim S_{\mathrm{ram}}\,U)$ 이하이다.
- **(B) 충분한 형식 (정리 43.4.2).** $d_T>0$ 이고, $|J|\dim S_{\mathrm{ram}}\ll d_TL$ 이면서 $d_T-\dim\sum_{g\in J}A_g(S_{\mathrm{ram}})=O(d_Tb^{-3})$ 인 유한 $J\subseteq\bar G$ 가 있다.
- **(C) 하한 (정리 89.2.1).** 독립한 목표 형식 $n$ 개가 공부피 $c$ 이하, 지수 $\delta$ 이하이고 $d_T-n=O(d_Tb^{-2})$ 이면 $d_Th_{\mathrm{main}}\le c+2\delta+O(d_TUL)$.

A는 "짧은 형식들이 $S_{\mathrm{ram}}$ 을 생성한다(그리고 지수가 작다)", B는 "이동한 사본들이 $T$ 를 거의 다 채운다", C는 "독립 가족의 공부피와 지수에 하한이 있다"이다. 개요의 표현으로 C가 "0이 아닌 정수의 절댓값은 $1$ 이상"을 대체한다.

**아다마르 부등식으로 공부피 줄이기.** $\|y_i\|_\sigma^2\le\exp(w)$ ($1\le i\le n$, 모든 $\sigma$) 이면 가족의 공부피는 $nw$ 이하이다. 실제로
$$\det\bigl(v_\sigma(y_i)^*Gv_\sigma(y_j)\bigr)\le\prod_{i=1}^n\|y_i\|_\sigma^2\le\exp(nw).$$

### 3.2. 주 부등식의 유도 (문제 42.1.1~42.1.4)

- **(문제 42.1.1)** (B)의 $J$ 에 대해 $\sum_{g\in J}A_g(S_{\mathrm{ram}})$ 은 $\bigcup_{g\in J}A_g(S_{\mathrm{short}})$ 에서 뽑은 크기 $n$ 의 기저를 갖고 $0\le d_T-n=O(d_Tb^{-3})$. 힌트: 생성집합의 상은 상을 생성한다. $S_{\mathrm{short}}$ 가 $S_{\mathrm{ram}}$ 을 생성하므로 $A_g(S_{\mathrm{short}})$ 가 $A_g(S_{\mathrm{ram}})$ 을 생성하고, 생성집합에서 기저를 뽑는다.
- **(문제 42.1.2)** 그 기저의 공부피는 $c=nw=n(h_{\mathrm{main}}-m\,\mathrm{rem})+O(nU)$ 이하이고 지수는 $\delta=O(d_TUL)$ 이하이다. 공부피는 아다마르로, 지수는 (A2)와 $|J|\dim S_{\mathrm{ram}}\ll d_TL$ 로 $O(d_TL\cdot U)$.
- **(문제 42.1.3) 대수.** (C)에 대입하면
$$d_Th_{\mathrm{main}}\le n\bigl(h_{\mathrm{main}}-m\,\mathrm{rem}\bigr)+O(nU)+2\cdot O(d_TUL)+O(d_TUL).$$
$n\le d_T$ 이므로 $O(nU)\subseteq O(d_TUL)$ 이다. 좌변에서 $nh_{\mathrm{main}}$ 을 이항하면 $(d_T-n)h_{\mathrm{main}}\le-n\,m\,\mathrm{rem}+O(d_TUL)$, 곧
$$n\,m\,\mathrm{rem}\le-(d_T-n)h_{\mathrm{main}}+O(d_TUL).$$
- **(문제 42.1.4)** $h_{\mathrm{main}}>0$ 이고 $d_T-n\ge0$ 이므로 $-(d_T-n)h_{\mathrm{main}}\le0$. 그러므로 $n\,m\,\mathrm{rem}\le O(d_TUL)$ 이고 $n\asymp d_T$ (정리 B로 $d_T>0$ 이고 $d_T-n=O(d_Tb^{-3})$) 이므로 양변을 $n$ 으로 나누면 $m\,\mathrm{rem}\le O(UL)$. 음수일 수도 있는 $\mathrm{rem}$ 에 대해 양의 부분만 쓰면 $(m\,\mathrm{rem})_+\ll UL$.

$U=faL^3$ 이므로 다음이 나온다.

> **정리 42.1.1 (주 부등식).** 데이터에 대해 $(m\,\mathrm{rem})_+\ll faL^4$.

**직관적 읽기.** 이 증명의 "**크기 대 나누어떨어짐**"이 여기서 실현된다. 위쪽: 짧은 형식의 공부피는 $n(h_{\mathrm{main}}-m\,\mathrm{rem})$ 이하(정리 A와 아다마르). 아래쪽: 같은 가족의 공부피는 $d_Th_{\mathrm{main}}-O(\cdot)$ 이상(정리 C). 둘을 비교하면 $m\,\mathrm{rem}$ 이 위로 눌린다. $\mathrm{rem}$ 이 크면 위 상계가 아래 하한보다 작아져 모순이 생기기 때문이다. 원문의 표현: 체비쇼프가 $\binom{2n}{n}\le4^n$ 이 소수 곱을 위로 누르는 것과 같은 원리이다.

원문은 정리 89.2.1이 제7장의 비틀린 비교(정리 7.3.1)의 응용이며, 제7장 7.4절이 같은 정리를 제6장의 행렬식에 보조 벡터 없이, 지수 $0$ 으로 적용한다고 한다. 거기서는 소수 위의 합이 부피 항이고, 여기서는 $y_i$ 들의 제곱 길이를 통해 나머지가 들어온다.

### 3.3. 정리로의 환원 (2절)

매개변수 $(q_0,d)$ 는 정의 37.1.1의 것이다. 문제 37.1.1에서 $d\equiv q_0/2-1\pmod{q_0}$, $d\equiv7\pmod8$ 이므로 $\gcd(q_0,d)=1$. $d$ 와 서로소인 $q$ 에 대해
$$R_q(y)=\sum_{\substack{n\le y\\n\equiv1\,(q)}}\Lambda(n)\bigl(1-(n/d)\bigr)\Bigl(\frac1n-\frac1y\Bigr)-\frac{\log y}{\varphi(q)}-c_{d,q}$$
이다([제1장](../part1-target/ch001-zeros-to-ramp-sums.md), $R_q(y)\to0$).

정리 3.2.1(제3장)을 $R_{q_0}(x)$ 에 대해 풀면(문제 3.3.1)
$$R_{q_0}(x)=\frac{\mathrm{rem}}{a|\Phi_b|}+R_{q_0}(x_1)-\frac{|\Phi_a|}{|\Phi_b|}R_1(x_1).$$
올 크기로 $|\Phi_a|=q_1/q_0=f/\varphi(q_0)$ (문제 3.1.3, 37.2.2), 항목 (3)의 밀도 조건으로 $|\Phi_a|/|\Phi_b|\le L$, $f/|\Phi_b|\le\varphi(q_0)L$.

**(문제 42.2.1)** 주 부등식 $\mathrm{rem}\ll faL^4/m$ 의 양의 부분에서 $\dfrac{\mathrm{rem}}{a|\Phi_b|}\ll\dfrac{fL^4}{m|\Phi_b|}\le\varphi(q_0)\dfrac{L^5}m$. 따라서
$$R_{q_0}(x)\le O(L^5/m)+|R_{q_0}(x_1)|+L\,|R_1(x_1)|.$$

**두 $x_1$ 항의 처리 (문제 42.2.2).** (i) 고정된 $\varepsilon_0$ 에 대해 문턱 $x_0'(\varepsilon_0)\ge x_0(\varepsilon_0)$ 이 있어서 $x\ge x_0'$ 이고 $\log y\ge x^{\varepsilon_0/14}$ 이면 $q\in\{1,q_0\}$ 에서 $|R_q(y)|\le x^{-2}$. 이유: 고정된 법에서 $R_q(y)=O((\log y)^{-A})$ 가 모든 고정된 $A>0$ 에 대해 성립하고(문제 1.3.7(ii)), $\log y\ge x^{\varepsilon_0/14}$ 이므로 $A>28/\varepsilon_0$ 로 잡으면 $(\log y)^{-A}\le x^{-2}$. (ii) 정리 38.1.1(ii)를 그 문턱과 함께 적용하면 모든 큰 정수 $x$ 에 대해 $|R_q(x_1)|\le x^{-2}$ 이고 $m\ge\sqrt x$ 인 데이터가 있다.

**(문제 42.2.3)** 이 데이터에서
$$(R_{q_0}(x))_+\ll\frac{L^5}m+(1+L)x^{-2}=x^{-1/2+o(1)}.$$
**직접 계산:** $m\ge\sqrt x$ 이므로 $L^5/m\le L^5x^{-1/2}$. $L=x^{o(1)}$ 이므로 $L^5=x^{o(1)}$, 첫 항은 $x^{-1/2+o(1)}$. 둘째 항은 $x^{-2+o(1)}$ 로 더 작다. 정수 $x$ 에서의 한쪽 방향 상계가 얻어졌다.

**실수로 확장 (문제 42.2.4, 42.2.5).** (42.2.4) $q\ge1$, $d$ 와 서로소, 실수 $y\ge2$ 에서 $R_q(y)-R_q(\lfloor y\rfloor)=O_{q,d}(1/y)$. $-1\le\alpha\le0$ 에서 $\lfloor y\rfloor^\alpha\le2y^\alpha$ ($\lfloor y\rfloor\ge y/2$ 이므로). (42.2.5) 고정된 $\varepsilon>0$ 에 대해 충분히 큰 모든 실수 $y$ 에서 $R_{q_0}(y)\le y^{-1/2+\varepsilon}$. 힌트: 문제 42.2.3을 손실 $0<\varepsilon'<\min(\varepsilon,1/2)$ 로 쓰고 여분의 거듭제곱 $y^{\varepsilon-\varepsilon'}$ 으로 바닥 함수의 상수와 $O(1/y)$ 오차를 흡수한다.

> **정리 42.2.1 (한쪽 방향 상계).** $q_0\ge1$ 은 $18480$ 의 배수, $d\equiv q_0/2-1\pmod{q_0}$ 인 소수 $d$, 고정된 $\varepsilon>0$. 그러면 충분히 큰 모든 실수 $y$ 에서 $R_{q_0}(y)\le y^{-1/2+\varepsilon}$ (문턱은 $q_0,d,\varepsilon$ 에 의존).

### 3.4. 상계에서 GRH로

$q\ge1$ 에 대해 $q_0=18480q$, $d_0=q_0/2-1$ 로 두면 $8\mid q_0/2$ 이고 $q_0-2d_0=2$ 이므로 $d_0\equiv7\pmod8$ 이고 $\gcd(q_0,d_0)=1$ 이다. $d\equiv d_0\pmod{q_0}$ 인 소수 $d$ 와 고정된 $\beta>1/2$ 에 대해 정리 42.2.1에서 $\varepsilon=\beta-1/2$ 로 $R_{d,q_0}(y)\le y^{\beta-1}$ 이 충분히 큰 $y$ 에서 성립한다. 한쪽 방향 기준(정리 1.3.1)에 의해 법 $q_0$ 의 모든 지표 $\nu$ 에 대해 $s\ne1$, $\mathrm{Re}\,s>\beta$ 이면 $L(s,\nu)\ne0$.

**(문제 42.2.6) 유도된 지표.** $\chi'$ 이 법 $q_0=18480q$ 의 지표로 법 $q$ 의 $\chi$ 에서 유도되면 $s\ne1$ 에서 $L(s,\chi')=L(s,\chi)\prod_{p\mid q_0}(1-\chi(p)p^{-s})$ 이다. 그러므로 $L(s,\chi')\ne0$ 이면 $L(s,\chi)\ne0$. (원문 힌트: $\mathrm{Re}\,s>1$ 에서 오일러 곱을 비교한 뒤 해석적으로 접속한다.) 직관: $\chi'$ 은 $\chi$ 에 소수 $p\mid q_0$ 에서 $\chi(p)$ 를 $0$ 으로 바꾼 것이므로 오일러 곱에서 그 소수의 인수 $(1-\chi(p)p^{-s})^{-1}$ 만 빠진다.

$s\ne1$, $\mathrm{Re}\,s>1/2$ 이면 $1/2<\beta<\mathrm{Re}\,s$ 를 고르고 기준을 유도된 지표에 적용한다. $s=1$ 에서는 비주 지표 $\chi$ 에 대한 $L(1,\chi)\ne0$ 을 쓴다.

> **정리 42.2.2.** $q\ge1$, 법 $q$ 의 디리클레 지표 $\chi$, $\mathrm{Re}\,s>\tfrac12$ (주지표이면 $s\ne1$) 이면 $L(s,\chi)\ne0$.

**(문제 42.2.7) 임계선.** $0<\mathrm{Re}\,s<1$ 인 디리클레 $L$-함수의 모든 영점 $s$ 는 $\mathrm{Re}\,s=\tfrac12$ 에 있다. 원문 힌트: 원시 지표에서 법 $q$ 의 지표로 유도할 때 $q$ 를 나누는 소수의 오일러 인수는 $\mathrm{Re}\,s>0$ 에서 $0$ 이 아니다. 원시 함수 방정식은 영점 $s$ 를 켤레 지표의 영점 $1-s$ 로 보낸다. $\mathrm{Re}\,s>1/2$ 인 영점은 정리 42.2.2가 금지하고, $\mathrm{Re}\,s<1/2$ 인 영점 $s$ 이면 $1-s$ 가 $\mathrm{Re}>1/2$ 인 영점이 되어 역시 금지된다. 그래서 $\mathrm{Re}\,s=1/2$ 만 남는다. 곧 **GRH**이다.

## 4. 직관과 비유

저울 두 개를 비교하는 일이다. 한쪽 저울(정리 A, 아다마르)은 "상자(그람 행렬식)가 이보다 작을 수밖에 없다"고 하고, 다른 쪽 저울(정리 C)은 "상자는 이보다 작을 수 없다"고 한다. 두 숫자가 어긋나면 한쪽이 틀린 것이므로, 어긋남의 크기가 나머지 $\mathrm{rem}$ 의 상한을 준다. 이후 이 상한을 길이 $m\approx\sqrt x$ 로 나눠 지수 $-1/2$ 를 얻고, 한쪽 방향 기준을 통해 영점 금지로 바꾼다.

## 5. 증명 전체에서의 위치

- 정리 42.1.1(주 부등식)은 제3장, 제8장에서 쓰인다고 원문이 표시한다. 문제 42.1.3은 제89장에서, 문제 42.2.1은 제3장에서, 문제 42.2.2는 제8장과 개요에서, 문제 42.2.3은 개요에서, 정리 42.2.1은 문제 42.3.2와 제3장에서, 정리 42.2.2는 문제 42.3.1에서, 문제 42.2.7은 개요에서 쓰인다.
- 이 장이 [제1장](../part1-target/ch001-zeros-to-ramp-sums.md)(한쪽 방향 기준), [제3장](../part1-target/ch003-galois-fourier-and-averaging.md)(총 나머지 항등식), [제37장](ch037-the-data.md)(데이터), 제7장(지수)을 모아 정리 A(제68장 [정리 A: 짧은 형식](../part8-theorem-a/ch068-theorem-a-short-forms.md)), B(제43장), C(제89장 [정리 C](../part9-theorem-c/ch089-theorem-c.md))의 결론을 하나로 잇는다. 개요의 "직접 경로"가 바로 1~3장, 37장, 42장이다.

## 6. 믿고 쓰는 것

- **정리 A, B, C**: 제68장(정리 68.3.2), 제43장(정리 43.4.2), 제89장(정리 89.2.1). 이 장에서는 블랙박스로, 그 증명은 7~9부의 몫이다. 원문은 이 세 정리의 입력 목록이 개요의 §6에 있다고 한다.
- 아다마르 부등식 [HJ], 디리클레 $L$-함수의 고전 사실([Dav]): 유도된 지표의 오일러 인수, $L(1,\chi)\ne0$, 원시 함수 방정식.
- [제1장](../part1-target/ch001-zeros-to-ramp-sums.md)의 한쪽 방향 기준(정리 1.3.1)과 고정된 법에서의 소수 정리형 추정 $R_q(y)=O((\log y)^{-A})$ (문제 1.3.7).

## 7. 여담

- 마지막 복습 문제(원문 문제 42.3.2)는 데이터가 $m\ge x^\theta$ ($0<\theta<1$) 만 주면 지수가 얼마나 나오는지 묻는다. 위 유도에서 $R\lesssim1/m$ 이므로 $-\theta$ 가 되는 것이 직관이지만, 원문은 "$\theta>1/2$ 에서 $N$ 에서의 손실과 국소 결함(문제 8.7.5)의 예산 추정이 깨지는 곳이 어디인가"를 함께 묻는다. 이 해설은 풀이하지 않는다. 제8장의 "사슬과 제곱근"이 $m\approx\sqrt x$ 가 왜 최적인지 다룬다.
- 원문은 이 장의 진술들이 린 형식화에서 `New.star_inequality`(정리 42.1.1), `New.Data.primeRemainder_le`(문제 42.2.1), `New.eventually_primeRemainder_le_rpow`(정리 42.2.1), `New.grh`(정리 42.2.2), `New.zeros_on_line`(문제 42.2.7)로 대응된다고 한다.
- 이 증명이 학계에서 검증되는 중이라는 점은 [제36장](../part5-congruences/ch036-black-box-galois-representations-of-eigenforms-ii.md)의 참고문헌(Hexagon 프리프린트의 검토 노트들)에서도 드러난다.
