# 제32장. 의사지표와 길이 하한

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제31장. 아이젠슈타인 합동과 셀머 류](ch031-eisenstein-congruences-and-selmer-classes.md) · 다음 장: [제33장. 블랙박스: 고유형식의 갈루아 표현](ch033-galois-representations-black-box.md)

| 원제 | Pseudocharacters and the length bound |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T014700--pseudocharacters-and-the-length-bound__workbook.html) |
| 체감 난이도 | ★★★★☆ (1절의 계산은 고등학생도 가능, 3~4절은 대학원 수준) |
| 증명에서의 역할 | 헤케 대수가 "행렬 전체"가 아니라 "대각합"만 알 때에도 합동의 크기를 셀머 군의 길이로 아래에서 눌러 주는 도구를 마련한다 |

## 1. 개요

앞의 [제31장](ch031-eisenstein-congruences-and-selmer-classes.md)은 "두 보형형식이 모듈로 어떤 소수 거듭제곱으로 합동이면, 그 갈루아 표현 안에 셀머 류(Selmer class)가 숨어 있다"는 리베의 방법을 다뤘다. 그런데 헤케 대수(Hecke algebra)는 표현 자체가 아니라 **대각합(trace)** 만 기억한다. 이 장은 "대각합만 있을 때 무엇이 남는가"라는 질문에 답한다.

답은 세 단계이다. (1) 대각합과 행렬식의 짝인 **의사지표**(pseudocharacter)라는 구조를 정의한다. (2) 의사지표로부터 **가약성 아이디얼**(reducibility ideal) $I$ 를 정의한다. (3) $R/I$ 가 확대류(extension class)를 만들어 내서, 합동의 크기가 셀머 군(원문 표기로 $\mathrm{Sha}$)의 길이 이하임을 보인다. 마지막 4절은 이 구성의 코사이클(cocycle)을 군 표현의 부분가군으로 실현하는 기술적 정리(정리 32.4.1)를 준비한다.

증명 전체에서 이 장은 5부 "분모와 합동"의 핵심 도구이다. 나중에 사영(projection)의 분모를 통제할 때(원문이 제103, 105, 106장을 언급) 쓰인다.

## 2. 배경 지식

### 2.1. 대각합과 행렬식

$2\times 2$ 행렬 $\begin{pmatrix} a & b\\ c& d\end{pmatrix}$ 의 **대각합**은 $a+d$, **행렬식**은 $ad-bc$ 이다. 케일리-해밀턴 정리에 따르면 행렬 $A$ 는 $A^2-(\operatorname{tr}A)A+\det A=0$ 을 만족한다. 이 장의 첫 문제(원문 문제 32.1.1)가 이 사실을 쓴다.

### 2.2. 표현이란

군 $G$ 에서 가역 행렬들의 군 $\mathrm{GL}_2(R)$ 로 가는 곱셈 보존 사상 $\rho$ 를 **표현**(representation)이라 한다. 여기서 $G$ 는 갈루아 군(해당 수체의 대칭군)이고, 보형형식 $f$ 에는 갈루아 표현 $\rho_f$ 가 딸려 있다(제33장, 제36장에서 블랙박스로 다룬다). 표현은 "대칭을 행렬로 구체화한 것"이다.

### 2.3. 합동과 길이

정수 $a,b$ 가 $a\equiv b \pmod{p^e}$ 라 함은 $a-b$ 가 $p^e$ 의 배수라는 뜻이다. 가군(module)의 **길이**(length)는, 쉽게는 "$p$ 의 몇 제곱 크기인가"를 센 값이다. 예컨대 $\mathbb{Z}/p^s$ 의 길이는 $s$ 이다. $\mathcal{O}/\pi^s$ 도 마찬가지로 길이 $s$ 이다. 여기서 $\mathcal O$ 는 계수체의 정수환, $\pi$ 는 그 **유니포마이저**(uniformizer, 소수 $p$ 의 역할을 하는 원소)다.

## 3. 상세

### 3.1. 2차원 의사지표 (1절)

환 $R$ 에서 $2$ 가 가역이라 하자. $G$ 에서 $R$ 로 가는 함수 $T$ 와 준동형 $D:G\to R^\times$ 의 짝 $(T,D)$ 가 다음을 만족하면 **2차원 의사지표**라 부른다.

$$T(1)=2,\qquad T(gh)=T(hg),\qquad T(gh)+D(g)\,T(g^{-1}h)=T(g)\,T(h).$$

원문은 이것이 Chenevier의 2차원 행렬식(determinant)과 같은 개념이며, Taylor와 Rouquier의 의사지표와도 (2가 가역일 때) 대응된다고 밝힌다. 개념의 기원은 2차원에서는 Wiles, 일반 차원에서는 Taylor로 소개된다.

**(원문 문제 32.1.1) 실제 표현은 의사지표이다.** 표현 $\rho$ 에 대해 $T=\operatorname{tr}\rho$, $D=\det\rho$ 로 놓는다. 원문 힌트는 케일리-해밀턴이다. $\rho(g)+\det\rho(g)\rho(g)^{-1}=\operatorname{tr}\rho(g)$ 이므로 양변에 $\rho(h)$ 를 곱하고 $g$ 자리에서 대각합을 취하면 된다. 구체적으로 $\rho(g)\rho(h)$ 의 대각합은 $T(gh)$ 이고, $\det\rho(g)\,\rho(g)^{-1}\rho(h)$ 의 대각합은 $D(g)T(g^{-1}h)$ 이다. 합하면 $\operatorname{tr}\bigl(\operatorname{tr}\rho(g)\cdot\rho(h)\bigr)=T(g)T(h)$ 가 되어 정의의 세 번째 식이 나온다. 특히 두 지표 $\psi_1,\psi_2$ 에 대해 $(\psi_1+\psi_2,\ \psi_1\psi_2)$ 도 의사지표이다.

**(원문 문제 32.1.3) 직접 계산.** 정의식에서 $h=g$ 를 넣으면
$$T(g^2)+D(g)T(1)=T(g)^2 \;\Rightarrow\; T(g^2)+2D(g)=T(g)^2 ,$$
따라서 $D(g)=\tfrac12\bigl(T(g)^2-T(g^2)\bigr)$ 이다. $h=1$ 을 넣으면 $T(g)+D(g)T(g^{-1})=T(g)\cdot 2$, 즉 $D(g)\,T(g^{-1})=T(g)$ 이고 $T(g^{-1})=D(g)^{-1}T(g)$ 이다. 이 두 줄이 증명의 전부이다. 결론: **$D$ 는 $T$ 로부터 결정되므로 보통 $T$ 만 쓴다.**

원문 문제 32.1.2는 "대각합이 모든 성분을 보지는 못한다"는 경고이다. $3\times3$ 행렬 단위 $e_{ij}$ 에 대해 $x=(e_{11},e_{22},e_{33},e_{12})$ 로 $\operatorname{tr}(x_iy_j)$ 를 만든 행렬의 행렬식이 $y=x$ 이면 $0$, $y=(e_{11},e_{22},e_{33},e_{21})$ 이면 $1$ 이라는 것이다. 힌트처럼 $\operatorname{tr}(e_{ij}e_{kl})$ 은 $j=k,\ i=l$ 일 때만 $1$ 이다. 위쪽 성분 $e_{12}$ 는 $e_{12}$ 자신과 짝지으면 대각합이 $0$ 이라 정보가 사라지고, 아래쪽 $e_{21}$ 과 짝지어야 보인다.

**(원문 문제 32.1.4)** 곱환 $R_1\times R_2$ 의 부분환 $R$ 안에서 값을 갖는 두 의사지표를 짝지으면 다시 의사지표이다.

### 3.2. 장난감 헤케 대수 $\mathbf T_e$

$G$ 는 profinite 군, $\chi:G\to\mathbb Z_p^\times$ 는 환원이 자명하지 않은 연속 지표, $\rho:G\to \mathrm{GL}_2(\mathbb Q_p)$ 는 대각합이 $\mathbb Z_p$ 에 있고 $\operatorname{tr}\rho\equiv 1+\chi \pmod p$, 그러나 $\operatorname{tr}\rho\ne 1+\chi$ 인 연속 표현이라 하자. 두 값이 얼마나 가까운지를

$$e:=\min_{g\in G} v_p\bigl(\operatorname{tr}\rho(g)-1-\chi(g)\bigr)$$

로 잰다($v_p$ 는 $p$-진 부가치). 그리고 $\mathcal T(g):=(1+\chi(g),\ \operatorname{tr}\rho(g))\in\mathbb Z_p\times\mathbb Z_p$ 로 둔다.

(원문 문제 32.1.5) $\mathcal T(g)$ 들이 생성하는 $\mathbb Z_p$-부분대수는
$$\mathbf T_e=\{(u,v):u\equiv v\pmod{p^e}\}$$
이고, $x\mapsto(0,p^e)$ 로 $\mathbb Z_p[x]/(x(x-p^e))\cong\mathbf T_e$ 이다. 두 성분 "$u$"(아이젠슈타인 점)와 "$v$"(첨점형식 점)가 $p^e$ 만큼 겹쳐 붙어 있는 환이다. $e$ 가 클수록 두 점이 가깝다. 원문은 이를 "장난감 헤케 대수"라 부르며 $x=0$ 이 아이젠슈타인 점, $x=p^e$ 가 첨점 점이라 설명한다.

**실제 예(원문 문제 32.1.6).** 가중치 12, 수준 1 보형형식에서 $\mathbb Z_{691}$ 위의 헤케 대수는 $\mathbb Z_{691}[x]/(x(x-691))$ 이다. 즉 $e=1$ 이다. 원문 힌트에 따라 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$ 임을 $n=2$ 로 점검해 보자. 라마누잔 $\tau(2)=-24$, $\sigma_{11}(2)=1+2^{11}=2049$ 이다. 차이 $2049-(-24)=2073=3\times 691$ 이므로 정말 $691$ 의 배수이다. 그리고 $691^2$ 의 배수는 아니므로 $e=1$ 이 이 한 값과 모순되지 않는다. (원문은 모든 $n$ 에서의 합동을 제31장 문제 31.1.1에서 가져온다.)

### 3.3. 가약성 아이디얼 (2절)

$R$ 은 극대아이디얼 $\mathfrak m$, 잉여체 $\mathbb F$ (표수 $\ne2$)를 가진 완비 국소 뇌터 환이다. $(T,D)$ 가 $T\equiv\chi_1+\chi_2\pmod{\mathfrak m}$ (서로 다른 두 지표 $\chi_1\ne\chi_2$)을 만족하고, $\chi_1(\sigma_0)\ne\chi_2(\sigma_0)$ 인 $\sigma_0\in G$ 를 고정한다.

- (문제 32.2.1) 다항식 $X^2-T(\sigma_0)X+D(\sigma_0)$ 의 근 $\lambda_1,\lambda_2\in R$ 가 있고 $\lambda_i\equiv\chi_i(\sigma_0)$, $\lambda_1-\lambda_2\in R^\times$ 이다. 이유는 **헨젤 보조정리**(Hensel's lemma): 모듈로 $\mathfrak m$ 에서 서로 다른 두 근이 있으면 "뿌리를 정확히 끌어올릴 수" 있다.
- 그러면 다음처럼 대각 성분을 "흉내" 낼 수 있다.

$$a(g):=\frac{T(\sigma_0g)-\lambda_2T(g)}{\lambda_1-\lambda_2},\qquad d(g):=T(g)-a(g).$$

(문제 32.2.2) 만약 $T=\operatorname{tr}\rho$ 이고 $\rho(\sigma_0)=\mathrm{diag}(\lambda_1,\lambda_2)$ 이면, $\rho=\begin{pmatrix}a'&b\\c&d'\end{pmatrix}$ 에서 실제로 $a=a'$, $d=d'$ 이고
$$a(gh)-a(g)a(h)=b(g)c(h).$$
$\rho(gh)$ 의 $(1,1)$ 성분이 $a'(g)a'(h)+b(g)c(h)$ 이기 때문이다. 표현이 없어도 $a(gh)-a(g)a(h)$ 는 정의되므로, 이것이 "$b(g)c(h)$ 의 대역"이 된다.

**가약성 아이디얼** $I$ 는 모든 $a(gh)-a(g)a(h)$ 가 생성하는 아이디얼이다. 곧 "행렬이 위삼각 또는 아래삼각으로 가약(reducible)이 되려면 필요한 정도"를 잰다. 그러면(문제 32.2.5) $I$ 로 나눈 환에서 $a,d$ 는 지표가 되고 $T\equiv a+d$ 이다. 다음 정리가 핵심이다.

> **정리 32.2.1.** $I$ 는 "$T$ 가 $\chi_1,\chi_2$ 를 올린 두 지표의 합과 합동이 되는" 아이디얼 $J$ 중 **가장 작은 것**이다.

그래서 $I$ 는 $\sigma_0$ 선택에 의존하지 않는다.

**토이 모델에서 읽기(문제 32.2.7).** $\rho$ 가 기약이고 안정 격자 선분의 길이가 $m+n$ 이면 $m+n\ge e$ 이고 가약성 아이디얼은 $\{0\}\times p^{m+n}\mathbb Z_p=p^{m+n-e}x\mathbf T_e$ 이다. 즉 $e=m+n$ 일 때 $I=x\mathbf T_e$ 로 아이젠슈타인 성분이 "가장 큰 가약 몫"이다.

**아이젠슈타인 아이디얼과의 비교(문제 32.2.8).** $T(g)-\psi_1(g)-\psi_2(g)$ 가 생성하는 아이디얼 $I_{\mathrm{Eis}}$ 에 대해 정리 32.2.1로부터 $I\subseteq I_{\mathrm{Eis}}$ 이다. 제31장의 설정(가중치 $k$, 소수 $p$, 보형형식 $f$)에서는 둘이 같고

$$m+n=\min_{\ell\ne p} v\bigl(a_\ell(f)-1-\ell^{k-1}\bigr)$$

이다. 이는 "헤케 고유값 $a_\ell$ 이 아이젠슈타인 급수의 고유값 $1+\ell^{k-1}$ 과 $\pi$ 의 몇 제곱까지 일치하는가"의 최솟값이다. $\Delta$ 와 $p=691$ 에서는 양변이 $1$ 이다.

### 3.4. $R/I$ 와 $\mathrm{Ext}^1$ (3절)

[제31장](ch031-eisenstein-congruences-and-selmer-classes.md)의 격자 설정에서 $\rho$ 를 기저 $\pi^me_1,e_2$ 로 쓰면 $\begin{pmatrix}a&b\\c&d\end{pmatrix}$ 이다. $b$ 의 값들은 $\mathcal O$ 를 생성하고 $c$ 의 값들은 $I=\pi^{m+n}\mathcal O$ 를 생성한다.

- (문제 32.3.1) $\kappa(g):=b(g)d(g)^{-1}\bmod I$ 는 $(\mathcal O/I)(\psi)$ ($\psi=\psi_1\psi_2^{-1}$) 값의 코사이클이다. 힌트: $I$ 로 나누면 행렬이 위삼각이 되고, 두 위삼각 행렬을 곱하면 된다.
- (문제 32.3.2) $\kappa$ 의 류가 생성하는 부분가군은 $\mathcal O/I$ 와 동형이다. 힌트: $\sigma_0$ 에서 계산한다.
- (문제 32.3.3) $\kappa$ 는 $G_p$ 에서 사라지고, 따라서 $\mathrm{Sha}_p(\mathbb Q,k-1)\otimes\mathcal O$ 의 길이가 $m+n$ 이상이다.

이를 종합한 결론이 이 장의 주 정리이다.

> **정리 32.3.1.** $p$ 는 홀수 소수, $k$ 는 $4\le k\le p-3$ 인 짝수, $f$ 는 가중치 $k$ 수준 1의 정규화된 첨점 고유형식이고 모든 소수 $\ell$ 에 대해 $a_\ell(f)\equiv1+\ell^{k-1}\pmod\lambda$ 라 하자. 그러면 $\mathrm{Sha}_p(\mathbb Q,k-1)\otimes\mathcal O$ 는 $\mathcal O/\pi^s\mathcal O$ 와 동형인 부분가군을 가지며 $s=\min_{\ell\ne p}v(a_\ell(f)-1-\ell^{k-1})$ 이다. 특히 길이는 $s$ 이상이다.

**구체적 사례.** $f=\Delta$, $p=691$: 길이 $\ge1$ 이다. 원문은 제28장 정리 28.1.2로 등호가 성립한다고 덧붙인다. (이 부분의 $\mathrm{Sha}$ 와 $G_p$ 국소 조건의 정확한 정의는 제28, 31장에 있으며, 여기서는 그 결과만 쓴다. 지표 $\psi$ 가 $\chi^{1-k}$ 와 합동이라는 점이 쓰이고, 국소 조건은 "정상 직선(ordinary line)"의 단위성에서 나온다.)

### 3.5. 관계를 따르는 코사이클 (4절)

이 절은 가장 추상적이며 아이디어만 소개한다. 설정은 다음과 같다. $\Lambda$ 는 가환환, $G$ 는 군, $X$ 는 유한집합이고 각 $i\in X$ 에 대해 모노이드 준동형 $U_i:G\to M_q(\Lambda)$ 가 있다. $\varrho:G\to M_s(\Lambda)$ 도 하나 있고 $\alpha\in\Lambda$ 이다. $\gamma:G\to(\Lambda/\alpha)^s$ 가 코사이클 ($\gamma(gh)=\gamma(g)+\varrho(g)\gamma(h)$)이고, 다음 조건을 만족하면 "**$U(g)-1$ 사이의 관계를 따른다**"고 한다.

$$\sum_g\theta(g)\bigl(U(g)-1\bigr)=0\ \Longrightarrow\ \sum_g\theta(g)\gamma(g)=0 .$$

즉 $U(g)-1$ 들 사이에 선형 관계가 있으면 $\gamma(g)$ 들도 같은 관계를 만족한다. 그러면 $U(g)-1\mapsto\gamma(g)$ 가 **일차 사상** $\phi$ 로 잘 정의된다(문제 32.4.2). 문제는 $\phi$ 의 정의역 $\mathcal M$ 이 너무 작을 수 있다는 점이다. 원문은 $\mathbb Z_p$ 위에서도 $\mathcal M$ 이 어떤 $p^j\mathcal N$ 도 포함하지 않을 수 있다고 한다. 해법이 **아르틴-리스 보조정리**(Artin-Rees lemma)이다. 이 보조정리가 $\mathcal M\cap\alpha^\nu\mathcal N\subseteq\alpha\mathcal M$ 인 $\nu$ 를 보장하며, 이를 써서 $\mathcal N$ 를 $\alpha^\nu$ 만큼 "넓힌" 그래프 $Y$ 를 만든다(문제 32.4.3).

**(원문 문제 32.4.4) 작은 예.** $\Lambda=\mathbb Z_p$, $\alpha=p$, $G=\mathbb Z$, $U(j)=\begin{pmatrix}1&jp\\0&1\end{pmatrix}$, $\varrho=1$, $\gamma(j)=j\bmod p$. $U(j)-1=\begin{pmatrix}0&jp\\0&0\end{pmatrix}$ 이므로 $\mathcal M$ 은 $p$ 의 배수를 오른쪽 위에 둔 행렬들, 즉 $p\mathbb Z_p\cdot e_{12}$ 이다. 이 위에서 $\phi(jp\,e_{12})=j\bmod p$ 이다. 이 $\phi$ 는 정의역이 $p\,e_{12}$ 의 $\mathbb{Z}_p$-배수에 한정되어 있어, 그 밖 성분(예: $e_{12}$ 자체)에서는 정의되지 않는다. 원문은 가장 작은 $\nu$ 가 $2$ 이며, $\nu=1$ 이면 $Y$ 가 $(0,0)$ 뿐 아니라 $(0,1)$ 도 포함하여(첫 투영이 단사가 아니게 되어) 실패한다고 한다.

> **정리 32.4.1.** 위 설정에서(단 $\Lambda$ 는 뇌터 환), $\nu\ge0$ 와 $G$-안정 부분가군 $Y\subseteq M_q(\Lambda)^X\times(\Lambda/\alpha)^s$ 가 있어서, 첫 투영이 $Y$ 위에서 단사이고 모든 $g$ 와 $v$ 에 대해 $\bigl((U_i(g)-1)_i+\alpha^\nu v,\ \gamma(g)\bigr)\in Y$ 이다.

$\Lambda$ 가 이산부치환이고 $\alpha\ne0$ 이면 $Y$ 의 첫 투영 상은 $\alpha^\nu M_q(\Lambda)^X$ 를 포함하는 격자이며, $g\mapsto(U(g)-1,\gamma(g))$ 는 이 격자 값의 코사이클이 된다.

## 4. 직관과 비유

표현 $\rho$ 는 "건물 도면 전체"이고 대각합은 "각 층의 총합 요약표"이다. 요약표만 있어도 어느 정도 건물의 구조는 복원된다. 의사지표는 요약표가 지켜야 할 최소 규칙들(정의의 세 식)이다. 가약성 아이디얼 $I$ 는 "요약표만 봐도 건물이 두 채로 쪼개져 보이는 정도"를 재는 눈금이고, 그 눈금만큼의 접착 부위($R/I$)가 곧 두 채를 잇는 다리(확대류)이다. 다리가 길수록(합동이 깊을수록) 셀머 군도 크다.

## 5. 증명 전체에서의 위치

- 정리 32.3.1은 "합동이 깊으면 셀머 군이 크다"는 **아래에서의 길이 하한**이다. 앞 장들([제27장](ch027-denominators-and-sha.md), [제28장](ch028-tate-twists-and-sha.md), [제30장](ch030-congruence-modules.md))이 다룬 분모/$\mathrm{Sha}$ 문제와 이어진다. 원문은 "제30장; 제106장"에서 이 정리를 쓴다고 밝힌다.
- 문제 32.2.5의 아이디어(정리 32.2.1)는 제32.5.1에서 복습 문제로 재조립된다.
- 정리 32.4.1은 "제105장; 제106장"에서 쓰인다. 원문은 또한 엄밀한 셀머 길이가 사영을 지우는 비용의 한 항을 제한한다고 말한다(제103장).
- 원문은 다음 장들([제33장](ch033-galois-representations-black-box.md) 이하)의 블랙박스들과 함께 5부를 이룬다.

## 6. 믿고 쓰는 것

이 장은 대부분 증명을 직접 준다. 외부에서 가져오는 것은 다음과 같다.

- 의사지표와 Chenevier 행렬식의 동치 ([Ch, Lemma 1.9, Prop. 1.29]), Bellaïche-Chenevier [BC]의 관련 결과(헨젤 환에서의 가약성 아이디얼, $\mathrm{Hom}(B,R/I)$ 에서 확대군으로의 단사).
- 아르틴-리스 보조정리 [AM, Cor. 10.10].
- 제28장의 $\mathrm{Sha}_p$ 정의와 정리 28.1.2, 제31장의 입력 (D), (I), (O), 정상 직선(정리 31.3.2)과 리베의 방법.
- 원문은 린(Lean) 형식화에서 정리 32.4.1이 `ribetCocycles.exists_graph_subrepresentation` 이라고 알린다.

## 7. 여담

- 의사지표 아이디어의 기원은 원문 기준으로 Wiles(2차원)와 Taylor(일반 차원)이다.
- 가중치 12, 소수 691의 합동은 라마누잔이 알아낸 합동 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$ 이다.[^1]
- 마지막 복습 문제(원문 문제 32.5.2)는 "$1$ 과 $\omega^{k-1}$ 이 $I_p$ 에서도 구별된다"는 사실이 증명의 세 단계 중 어디에 쓰이는지 묻는다. 원문 힌트는 코바운더리를 대각 원소에서 평가하는 것과 $p$ 에서의 국소 조건을 비교하는 것이다.

[^1]: 691은 베르누이 수 $B_{12}=-\tfrac{691}{2730}$ 의 분자로도 나타나는 소수이다. 이 연결은 원문의 "아이젠슈타인 합동" 맥락의 고전적 배경이다.
