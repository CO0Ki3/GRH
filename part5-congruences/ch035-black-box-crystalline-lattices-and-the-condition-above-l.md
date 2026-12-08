# 제35장. 블랙박스: 결정 격자와 $\ell$ 위의 조건

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제34장. 블랙박스: 수체의 갈루아 코호몰로지](ch034-black-box-galois-cohomology-of-number-fields.md) · 다음 장: [제36장. 블랙박스: 고유형식의 갈루아 표현 II](ch036-black-box-galois-representations-of-eigenforms-ii.md)

| 원제 | Black box: crystalline lattices and the condition above $\ell$ |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T080800--black-box-crystalline-lattices-and-the-condition-above-l__workbook.html) |
| 체감 난이도 | ★★★★★ (p-진 호지 이론 자체는 대학원 이상. 2번 예제 두 개만 고등학생이 계산 가능) |
| 증명에서의 역할 | $\ell$ 위의 갈루아 표현이 "결정적(crystalline)"일 때, 해당 코사이클 가군의 계수(rank)와 환원 후 지수를 통제하는 정리들을 입력으로 선언한다 |

## 1. 개요

이 장도 [제33장](ch033-galois-representations-black-box.md), [제34장](ch034-black-box-galois-cohomology-of-number-fields.md)과 같은 **블랙박스 장**이다. 원문 서두에 따르면 제33장에서 고유형식에 붙은 갈루아 표현을 소개했고, 이번에는 $\ell$ 위의 소점에서 **결정 코사이클**(crystalline cocycle)의 격자를 다룬다. 이 장이 주는 것은 두 가지다. 코사이클 가군의 계수 공식, 그리고 모듈로 $\ell^n$ 으로 환원한 상(image)의 위수/지수에 대한 상한이다. 원문은 둘 다 **타테 비틀림**(Tate twist, 계수 1의 격자 $\mathbb Z_\ell(e)$)으로 예증한다.

본문 정리(결정성, 브로이-키신 가군 등)는 모두 고전적 $p$-진 호지 이론으로 이 해설은 "무슨 말을 하는지"만 소개하고 증명은 하지 않는다. 고등학생 눈높이에서 가능한 것은 타테 비틀림의 계수와 지수 계산이다.

## 2. 배경 지식

### 2.1. 격자와 지표

$\mathbb Z_\ell$ 위의 유한 자유가군 $L$ 에 갈루아 군이 연속으로 작용하는 것을 **격자**(lattice)라 한다. 가장 단순한 예가 계수 1 격자 $\mathbb Z_\ell(e)$ 로, 갈루아 군이 **원분 지표**(cyclotomic character) $\chi_{\mathrm{cyc}}$ 의 $e$ 제곱으로 작용한다. 원분 지표는 갈루아 원소 $g$ 가 $\ell$-거듭제곱 근 $\zeta$ 에 $g(\zeta)=\zeta^{\chi_{\mathrm{cyc}}(g)}$ 로 작용하는 정도를 재는 수 $\chi_{\mathrm{cyc}}(g)\in\mathbb Z_\ell^\times$ 이다.

### 2.2. 호지-테이트 점프

원문 정의 35.1.2에 따르면, 격자 $L$ 이 **호지-테이트**(Hodge-Tate)라는 것은 $\mathbb C_\ell\otimes L$ 이 $\mathbb C_\ell(e)$ 꼴의 합으로 쪼개진다는 뜻이다. 각 조각 $\mathbb C_\ell(e)$ 는 점프 $u=-e$ 를 기여한다. 따라서 $\mathbb Z_\ell(e)$ 의 점프는 $-e$ 이다. 점프가 모두 $0$ 인 결정 격자는 비분기이다.

### 2.3. 결정 격자와 $Z_f(L)$

정의 35.1.1: $L$ 이 **결정적**(crystalline)이라는 것은 콜메즈의 주기환 $B_{\max}$ 에서 $G_{F_v}$-불변 벡터가 $B_{\max}\otimes L$ 을 생성한다는 뜻이다. 정의 35.1.3의 $Z_f(L)$ 은 $c:G_{F_v}\to L$ 중 $B_{\max}\otimes L$ 의 어떤 $y$ 에 대해 $1\otimes c(g)=gy-y$ 인 것들의 가군이다. 곧 "$B_{\max}$ 안에서는 코바운더리가 되는 코사이클"이다. 코바운더리 $B^1$ 은 $g\mapsto gy-y$ 인 $y\in L$ 로 이루어진다.

이 해설은 $B_{\max}$ 나 $B_{\mathrm{cris}}$ 의 구성을 설명하지 않는다. 원문도 "고전적"이라고 말한다.

## 3. 상세

### 3.1. 결정 코사이클 (1절)

> **정리 35.1.1 (결정 코사이클의 계수).** $L$ 이 잠재 결정적이면 $Z_f(L)$ 은 $Z^1(F_v,L)$ 의 포화(saturated) 부분가군이고 $\mathbb Z_\ell$ 위 유한 자유가군이다. 음의 점프(중복 포함)의 개수를 $n^-$ 라 하면
> $$\mathrm{rk}_{\mathbb Z_\ell}Z_f(L)=\mathrm{rk}_{\mathbb Z_\ell}L+[F_v:\mathbb Q_\ell]\,n^-.$$

원문은 이것이 블로흐-카토(Bloch-Kato)의 차원 공식 [BK, Cor. 3.8.4]에 코바운더리를 더해 얻은 것이라 설명한다. 유리수 쪽 조건 $H^1_f(F_v,V)$ 는 $B_{\mathrm{cris}}$ 로의 스칼라 확장에서 사라지는 클래스들이다. 자명한 표현에서 이 조건은 비분기 준동형이고, $\mathbb Q_\ell(1)$ 에서는 단위원의 쿰머 상이다.

**(원문 문제 35.1.1) 타테 비틀림의 계수.** $L=\mathbb Z_\ell(e)$ 일 때 $\mathrm{rk}\,Z_f(L)$ 은 $e<0$, $e=0$, $e>0$ 에서 각각 $1$, $1$, $1+[F_v:\mathbb Q_\ell]$ 이다. 이를 정리 35.1.1로 확인하자. $L$ 의 계수는 $1$ 이고 점프는 $-e$ 이다. $e>0$ 이면 점프 $-e<0$ 이므로 $n^-=1$ 이고 계수는 $1+[F_v:\mathbb Q_\ell]$ 이다. $e\le0$ 이면 점프 $\ge0$ 이므로 $n^-=0$ 이고 계수는 $1$ 이다. $H^1_f$ 의 차원은 코바운더리의 계수(자명하지 않은 $e\ne0$ 에서 코바운더리는 계수 $1$, $e=0$ 에서는 $0$)를 빼서 $0,1,[F_v:\mathbb Q_\ell]$ 이다. 원문의 값과 같다.

**(문제 35.1.2)** $Z_f(\mathbb Z_\ell)$ 은 비분기 준동형들이며 자유 매개변수는 산술적 프로베니우스에서의 값 하나이다.

**(원문 문제 35.1.3) 구체적인 코바운더리의 지수.** $F_v=\mathbb Q_\ell$, $\ell$ 은 홀수, $e<0$ 이라 하자. $(\ell-1)\nmid e$ 이면 $n_0=0$, 아니면 $n_0=1+\mathrm{val}_\ell(e)$ 로 두면, 기저를 잡았을 때 함수 $g\mapsto(\chi_{\mathrm{cyc}}(g)^e-1)/\ell^{n_0}$ 가 $Z_f(\mathbb Z_\ell(e))$ 를 생성하고 코바운더리의 지수는 $\ell^{n_0}$ 이다. 이를 $(\ell,e)=(5,-4)$ 와 $(5,-20)$ 에서 직접 계산해 보자. 힌트는 $\mathbb Z_\ell^\times=\mu_{\ell-1}\times(1+\ell\mathbb Z_\ell)$ 이다. $\ell=5$ 이면 $\mu_4$ 와 $1+5\mathbb Z_5$ 의 곱이다.

- $e=-4$: $\ell-1=4$ 가 $e$ 를 나누고 $\mathrm{val}_5(-4)=0$ 이므로 $n_0=1+0=1$. 직관: $\chi_{\mathrm{cyc}}(g)$ 의 $\mu_4$ 부분은 4제곱하면 $1$ 이 되어 $\chi^{-4}\in1+5\mathbb Z_5$ 이고, 그 때문에 $\chi^{-4}-1$ 은 $5$ 의 배수이다. 가장 작은 가치가 정확히 $1$ 이므로 지수 $5^1=5$.
- $e=-20$: $4\mid20$ 이고 $\mathrm{val}_5(20)=1$ 이므로 $n_0=2$. $(1+5a)^{-20}-1$ 에서 5제곱이 가치를 하나 더 올리기 때문에 가장 작은 가치가 $2$ 이며 지수 $5^2=25$. 원문이 말한 "$5$ 와 $25$"와 일치한다.

(고등학생을 위한 해석: $\chi_{\mathrm{cyc}}(g)^{e}$ 와 $1$ 의 차이가 $\ell$ 로 몇 번까지 나누어지는지가 지수이며, 이는 앞의 장들에서 소수 거듭제곱의 가치(valuation)를 세던 것과 같은 계산이다.)

**환원과 쌍대 (문제 35.1.4, 35.1.5).** $n\ge1$ 에 대해 $Z_f(L)$ 위 $\mathrm{red}_n$ 의 핵은 $\ell^nZ_f(L)$ 이고($Z_f$ 가 포화이기 때문), 따라서 $|\mathrm{red}_nZ_f(L)|=\ell^{n\,\mathrm{rk}Z_f(L)}$ 이다. $L$ 의 점프 $u$ 는 타테 쌍대 $L^*(1)$ 의 점프 $-u-1$ 에 대응하며 둘 중 정확히 하나가 음수이다. 따라서
$$|\mathrm{red}_nZ_f(L)|\cdot|\mathrm{red}_nZ_f(L^*(1))|=|L/\ell^nL|^{2+[F_v:\mathbb Q_\ell]}.$$

**타테 비틀림에서의 점검.** $F_v=\mathbb Q_\ell$ ($[F_v:\mathbb Q_\ell]=1$), $L=\mathbb Z_\ell(e)$, $L^*(1)=\mathbb Z_\ell(1-e)$ 이다. $e<0$ 이면 $\mathrm{rk}Z_f(L)=1$ 이고 $1-e>0$ 이므로 $\mathrm{rk}Z_f(L^*(1))=1+1=2$, 합이 $3$. $e=0$ 이면 $1$ 과 $Z_f(\mathbb Z_\ell(1))$ 의 계수 $2$, 합 $3$. $e=1$ 이면 $2$ 와 $Z_f(\mathbb Z_\ell(0))$ 의 계수 $1$, 합 $3$. $e\ge2$ 이면 $2$ 와 $1-e<0$ 이므로 $1$, 합 $3$. 모든 $e$ 에서 지수가 $\ell^{3n}$, 우변도 $\ell^{n(2+1)}=\ell^{3n}$ 이다. 원문이 "모든 $e$ 에서 $\ell^{3n}$"이라고 한 것과 같다.

### 3.2. 직교성 (2절)

> **정리 35.2.1 (결정 국소 이중성).** $L$ 이 잠재 결정적이고 $L'=L^*(1)$, $V'=L'\otimes\mathbb Q_\ell$ 이라 하자. $H^1(F_v,L)$ 과 $H^1(F_v,V'/L')$ 의 국소 테이트 쌍에서, 결정 국소 조건 $H^1_f(F_v,L)$ 과 $H^1_f(F_v,V')$ 의 상은 서로의 정확한 소멸자이다.

이는 블로흐-카토 이중성의 격자 판본이다 [BK, Prop. 3.8]. 유리수 쪽에서는 $H^1_f(F_v,V)\cup H^1_f(F_v,V')=0$ in $H^2(F_v,\mathbb Q_\ell(1))$ 이다. 모듈로 $\ell^n$ 에서는 [제34장](ch034-black-box-galois-cohomology-of-number-fields.md)의 정리 34.1.1(국소 이중성과 오일러 지표)을 쓴다.

- (문제 35.2.1) $\mathrm{red}_nZ_f(L)$ 과 $\mathrm{red}_nZ_f(L')$ 은 코사이클 위의 쌍에서 서로의 정확한 소멸자이다.
- (문제 35.2.2) $\mathcal S\subseteq Z^1(F_v,M)$ 와 $L'$ 값 사상의 부분군 $\mathcal Q$ 가 있어 $\mathcal S$ 가 $\mathrm{red}_n(Z_f(L')\cap\mathcal Q)$ 와 직교하면 $[\mathcal S:\mathcal S\cap\mathrm{red}_nZ_f(L)]$ 이 $[Z_f(L'):Z_f(L')\cap\mathcal Q]$ 를 나눈다(오른쪽이 무한이면 $0$ 으로 기록). 원문은 이것이 제105장에서 쓰인다고 표시한다.

### 3.3. 유계 점프의 극한 (3절)

> **정리 35.3.1 (유한 몫에서의 결정성).** $r$ 이 양의 정수일 때, 모든 $n\ge1$ 에 대해 $L/\ell^nL$ 이 점프가 $[-r,0]$ 에 있는 결정 표현 안의 두 안정 격자의 몫과 동형이면, $L$ 은 점프가 $[-r,0]$ 에 있는 결정 격자이다.

이는 Liu의 격자 정리이며 비분기 기본 경우는 Berger에게서 온다고 원문은 밝힌다. 원문은 또 대각합 기준(trace criterion)이라 부르는 두 번째 극한 진술을 준다. 거기서는 $r$ 의 대각합이 결정 표현들의 대각합의 극한이고 점프의 중복도가 일정하게 제어되면 $r$ 이 결정적이라는 것이며, 원문은 "[GL]의 증명에서 읽어 온 것"이라 표시한다. 이 해설은 상세 진술을 생략한다.

**왜 점프 통제가 필요한가: 타테 비틀림 열.** 홀수 $\ell$ 에서 $\mathbb Z_\ell^\times=\mu_{\ell-1}\times(1+\ell\mathbb Z_\ell)$ 이다.

(문제 35.3.1) $k_n=(\ell-1)(1+\ell^2+\cdots+\ell^{2n})$ 이면 $k_n\to-1/(\ell+1)$ in $\mathbb Z_\ell$ 이고 $\mathbb Z_\ell(k_n)$ 의 점프는 어떤 유계 구간도 벗어난다. 힌트가 없지만 계산은 쉽다. 등비급수가 $\ell$-진으로 수렴하여 $1+\ell^2+\ell^4+\cdots=1/(1-\ell^2)$ 이고, $(\ell-1)/(1-\ell^2)=-1/(\ell+1)$ 이다. $\ell=5$ 에서는 $-1/6$ 이다 (문제 35.3.2).

(문제 35.3.2) $\chi_{\mathrm{cyc}}^{k_n}$ 은 비틀림 부분에서 자명하고 주단위 위에서 $y\mapsto y^{-1/(\ell+1)}$ 인 지표로 균등 수렴한다. 이 극한은 지수가 정수가 아니므로 호지-테이트가 아니다 (Sen의 계수 1 무게 기준). 곧 **점프를 통제하지 않으면 결정 표현의 극한이 결정적이 아닐 수 있다**.

### 3.4. 키신 환 위의 가군 (4절)

> **정리 35.4.1 (브로이-키신 가군).** $\mathfrak S=W(k)[[z]]$ 이고 $\mathrm{Eis}$ 는 $\varpi_v$ 의 아이젠슈타인 다항식, $\varphi$ 는 비트 벡터 프로베니우스를 $\varphi(z)=z^\ell$ 로 확장한 것이라 하자. 결정 격자 $L$ 에서 프로베니우스 동형 $\varphi^*\mathfrak M(L)[1/\mathrm{Eis}]\cong\mathfrak M(L)[1/\mathrm{Eis}]$ 를 갖는 유한 자유 $\mathfrak S$-가군 $\mathfrak M(L)$ 로 가는 충실충만(fully faithful) 텐서 함자가 있다.

이는 고전적이다 [Ki][BMS, Thm. 4.4]. 이 절의 나머지(틸트 $\mathbb C_\ell^\flat$, 인푸즈 환 $A_{\mathrm{inf}}=W(\mathcal O_{\mathbb C_\ell^\flat})$, 요소 $\tau=[\epsilon^{1/\ell}]-1$, "카트 프레임" 정리 [GL])은 "주어진 것으로 취급"된다고 원문이 밝힌다. 결론으로 쓰이는 것은 다음 세 포함 관계이다.

$$\tau^hN_A\subseteq A_{\mathrm{inf}}\otimes L,\quad\tau^h(A_{\mathrm{inf}}\otimes L)\subseteq N_A,\quad\mathrm{Eis}^h\varphi N\subseteq N.$$

($h$ 는 점프의 절댓값의 최소 상한.) 이 해설에서는 이 부분을 "대학원 수준이라 요점만 소개한다"는 선에서 마친다. 요점은 결정 격자가 "정수 계수로 쓰인 프로베니우스 행렬을 가진 대수적 대상"으로 쓰이며, 점프의 크기 $h$ 가 이 정수성이 얼마나 깨지는지를 정한다는 것이다.

### 3.5. 타테 비틀림 카트 (5절)

$B_{\mathrm{dR}}^+$ 안에서 $t_{\mathrm{cyc}}=\log[\epsilon]$ 은 $g(t_{\mathrm{cyc}})=\chi_{\mathrm{cyc}}(g)t_{\mathrm{cyc}}$ 인 균등화 원소이다.

- (문제 35.5.1) $\tau=[\epsilon^{1/\ell}]-1$ 에 대해 $j\ge1$ 이면 $\varphi^j\tau$ 가 이산 부치환 $B_{\mathrm{dR}}^+$ 에서 위수 $1$ 이다.
- (문제 35.5.2) $\mathbb Q_\ell$ 위 카트에서 $L=\mathbb Z_\ell(e)$, $e\ge0$ 이면 $N_A=\tau^{-e}(A_{\mathrm{inf}}\otimes L)$.
- (문제 35.5.3) 이 경우 $\mathrm{Eis}^e\varphi(N_A)\subseteq N_A$ 이고 $e=1$ 이면 $\mathrm{Eis}\,\varphi(\tau^{-1}y)$ 는 $\tau^{-1}y$ 의 $A_{\mathrm{inf}}^\times$ 배이다.

세 문제는 정리 35.4.1의 세 포함 관계가 가장 단순한 경우에 성립함을 점검하는 연습이다. 증명은 원문 힌트를 참조하며(힌트는 $\xi=\varphi(\tau)/\tau$ 를 쓴 곱 공식을 준다) 고등학생 수준에서는 다루기 어렵다.

### 3.6. 복습 문제 (6절)

원문 문제 35.6.1은 $L^*(1)$ 을 타테 비틀림 없는 쌍대 $\mathrm{Hom}(L,\mathbb Z_\ell)$ 로 바꾸면 영(0) 점프 하나가 곱에 어떤 영향을 주는지, 그리고 영 점프가 없어도 타테 비틀림이 필요한 증명 단계가 어디인지를 묻는다. 이 해설은 풀이하지 않는다.

## 4. 직관과 비유

결정 격자는 "정확한 시계 장치(프로베니우스)가 달린 상자"이고 점프는 "시계가 정수 눈금에서 얼마나 어긋나는가"이다. 이 장의 계수 공식은 "어긋남이 음인 눈금 하나마다 상자 안에서 $[F_v:\mathbb Q_\ell]$ 개의 자유 매개변수가 더 생긴다"는 회계 규칙이다. 지수 공식 $\ell^{3n}$ 은 "상자와 그 거울상(타테 쌍대)의 매개변수 총합이 늘 같다"는 보존 법칙이고, 이 보존 덕분에 두 환원 상이 서로의 정확한 소멸자가 된다.

## 5. 증명 전체에서의 위치

원문이 표시하는 사용처는 다음과 같다. 정의 35.1.1과 35.1.2는 제36장과 제103장에서(정의 35.1.2는 제115장에서도), 정의 35.1.3은 제115장에서, 정리 35.1.1은 제105장과 제115장(문제 115.3.5, 115.5.1)에서, 문제 35.2.2는 제105장에서 쓰인다. 곧 이 장은 사영의 분모를 다루는 뒤쪽 장들(제103, 105, 115장)에 입력을 공급한다. [제32장](ch032-pseudocharacters-and-the-length-bound.md)의 정리 32.4.1도 제105장에서 쓰이므로, 두 장의 결과가 그 장에서 함께 쓰인다. [제36장](ch036-black-box-galois-representations-of-eigenforms-ii.md)이 이 장의 정의를 이어서 쓴다.

## 6. 믿고 쓰는 것

- 정의 35.1.1~35.1.3과 정리 35.1.1(Bloch-Kato [BK, Cor. 3.8.4], Fontaine [Fo], Colmez [Co]).
- 정리 35.2.1(Bloch-Kato 이중성 [BK, Prop. 3.8]).
- 정리 35.3.1(Liu [Liu], Berger [Be]), 그리고 [GL]의 증명에서 읽어 온 대각합 기준.
- 정리 35.4.1(Kisin [Ki], Bhatt-Morrow-Scholze [BMS]), 카트 프레임 정리 [GL].
- 원문의 맺음말: "입력은 고전적 결정 주기와 점프 사실, 블로흐-카토 국소 조건, 정수 계수 진술, 브로이-키신 가군과 카트 프레임, 그리고 두 극한 진술이다." 린(Lean) 형식화 이름으로는 `crysCocycles.finrank_eq`(`BlochKato.lean`), `relIndex_dvd_of_orthogonal`(`CrystallineDuality.lean`)이다.

## 7. 여담

- 이 장의 인용문헌에는 Fontaine, Colmez, Kisin, Liu, Berger, Bhatt-Morrow-Scholze 등 $p$-진 호지 이론의 핵심 문헌들이 모여 있다. 증명이 이 이론 전체를 블랙박스로 삼는 만큼, 정리의 출처를 확인하는 것이 검증 작업의 큰 몫이 될 것이다.
- "결정적"(crystalline)이라는 이름은 대수다양체의 결정(crystalline) 코호몰로지에서 왔다. 그 이상의 배경은 이 해설에서 다루지 않는다.
