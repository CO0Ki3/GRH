# 제106장. 길이로 제한되는 합동

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제105장. 국소 손실과 성긴 자리](ch105-the-local-loss-and-the-sparse-places.md) · 다음 장: [제107장. 정리 작용소의 비용](ch107-the-cost-of-a-clearing-operator.md)

| 원제 | Congruences bounded by lengths |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T060400--congruences-bounded-by-lengths__workbook.html) |
| 체감 난이도 | ★★★★☆ (1절과 행렬식 계산은 ★★☆☆☆, 피팅 아이디얼은 대학원 초입) |
| 증명에서의 역할 | 리벳 코사이클들의 길이로 헤케 대수의 한 원소의 위수(합동의 지수)를 제한하는 도구(상대 피팅 추정, 정리 106.3.3)를 마련한다 |

## 1. 개요

두 갈루아 표현(또는 두 헤케 고유계)이 법 $3$ 같은 소수 법으로 합동일 때, 그 합동이 얼마나 "깊은지"(지수)를 어떻게 측정하는가? 이 장의 답은 **합동의 지수는 정규화된 리벳 코사이클 가군의 길이로 위에서 눌린다**는 것이다. 이 길이는 갈루아 코호몰로지의 대상이고 [제103장](ch103-denominators-of-projections-to-lifts.md)의 셀머 길이, 곧 지우기 경계의 구성 요소와 같다.

가장 작은 예 $S_3$와 소수 3에서는 합동의 지수와 정규화된 코사이클의 길이가 모두 1로 일치한다. 이를 일반화하기 위해 원문은 **피팅 아이디얼**(Fitting ideal)을 도입해 가군의 길이를 행렬식 가족의 값으로 옮긴다. 결과는 증명에서 읽어 온 1차 경계(정리 106.3.3)이다.

## 2. 배경 지식

### 2.1. 이산 부치환과 길이

이산 부치환 $\mathcal O$(예: $\mathbb Z_3$)와 유한 길이 가군 $\mathsf M$의 **길이** $\mathrm{len}\,\mathsf M$은 $\mathsf M$의 합성열 길이이다. $\mathbb Z/27$은 $3$-진 길이 3이다($27=3^3$).

### 2.2. 피팅 아이디얼

가군 $\mathsf R^s/\mathsf N$에 대해 $\mathrm{Fitt}_0(\mathsf R^s/\mathsf N)$은 $\mathsf N$의 원소들을 행으로 하는 $s\times s$ 행렬들의 행렬식이 생성하는 아이디얼이다. 이산 부치환 위에서는 길이 $\ell$인 유한 가군 $\mathsf M$에 대해 $\mathrm{Fitt}_0(\mathsf M)=\varpi^{\mathrm{len}\mathsf M}\mathcal O$이다(문제 106.3.1). 직관적으로 가군의 크기(위수)를 행렬식의 크기로 읽는 장치다.

### 2.3. 리벳 코사이클

군 $G$의 표현들 $U_1,\dots,U_n$이 있을 때 $U(g)-1=(U_i(g)-1)_i$들이 만드는 가군 $\mathcal L$ 위에서, 관계 $\sum\theta(g)(U(g)-1)=0$를 보존하는 코사이클이 **리벳 코사이클**이다. 직관은 "표현들 사이의 합동이 만드는 코호몰로지 클래스"이다.

## 3. 상세

### 3.1. 가장 작은 예 (원문 1절)

$G=S_3$, $\mathcal O=\mathbb Z_3$. $U_1(g)=\mathrm{diag}(\mathrm{sgn}(g),1)$ (부호 지표 $\oplus$ 자명 지표, 곧 "리프트"), $U_2(g)$는 $\{(a,b,c):a+b+c=0\}$ 위에서 좌표를 치환하는 2차원 표현. $\mathbb T$는 이 두 표현의 특성다항식 계수쌍들이 생성하는 $\mathbb Z_3$-대수(장난감 헤케 대수)이다.

**(원문 문제 106.1.1) 직접 계산.** 항등원, 3-순환, 호환에서 $\mathrm{tr}\,U_1$과 $\mathrm{tr}\,U_2$를 구하자.

| $g$ | $\mathrm{sgn}\,g$ | $\mathrm{tr}\,U_1=\mathrm{sgn}+1$ | $\mathrm{tr}\,U_2$ |
|---|---|---|---|
| 항등원 | $+1$ | $2$ | $2$ |
| 3-순환 | $+1$ | $2$ | $-1$ |
| 호환 | $-1$ | $0$ | $0$ |

쌍 $(2,2),(2,-1),(0,0)$이 원문과 일치한다. 3-순환에서 $2\equiv-1\pmod3$이므로 모든 $g$에서 두 특성다항식이 법 3으로 같다. 그러므로 $\mathbb T=\{(a,b):a\equiv b\pmod3\}$.

**(원문 문제 106.1.2)** $U_2$에서 0이 되는 $\mathbb T$의 원소는 $(3u,0)$ ($u\in\mathbb Z_3$)이다. 둘째 성분이 0이고 $a\equiv b=0\pmod3$이어야 하기 때문이다. 이 아이디얼 $3\mathbb Z_3$이 두 계 $U_1,U_2$ 사이의 **합동**이고 지수는 1이다. $U_2\otimes\mathbb Q_3$은 기약이지만, 법 3 환원의 반단순화는 $1\oplus\mathrm{sgn}$ (법 3에서 $U_1$과 같은 구성 요소)이다.

### 3.2. 리벳 코사이클 (원문 2절)

**정의 106.2.1.** 표현 $\rho:G\to\mathrm{GL}_s(\mathcal O)$과 $\mathcal O$-가군 $\mathsf B$에 대해 값이 $\mathsf B^s$에 있는 **리벳 코사이클**은 $z(gh)=z(g)+\rho(g)z(h)$를 만족하고, $\sum_g\theta(g)(U(g)-1)=0$이면 $\sum_g\theta(g)z(g)=0$인 함수이다. $z(g_*)=0$이면 $g_*$에서 **정규화**되었다고 한다.

**(원문 문제 106.2.1)** $\rho(g_*)=y\cdot1$이고 $y-1$이 단위이면, $g_*$에서 0이 되는 코바운더리 $g\mapsto\rho(g)m-m$은 0이고, 모든 리벳 코사이클은 코바운더리 하나만큼의 차이로 $g_*$에서 정규화된 코사이클이 된다. 첫 부분의 계산: $g=g_*$에서 $\rho(g_*)m-m=(y-1)m=0$이고 $y-1$이 단위이므로 $m=0$. 그래서 정규화된 코사이클이 "클래스"를 대표한다.

모형에서는 $\rho=\mathrm{sgn}$, $g_*=\tau=(1\,2)$이고 $\mathrm{sgn}(\tau)-1=-2$가 3-진 단위이다.

**(원문 문제 106.2.2, 106.2.3)** $\mathcal L\subseteq M_2(\mathbb Z_3)^2$는 계수 5의 자유 가군이고 기계 계산으로 $\mathcal L/\mathcal L'\cong\mathbb Z/3$이다. 이로부터 $\mathbb Z/3^n$ 값의 부호 지표 리벳 코사이클은 모두 $3^{n+1}$개이고, $\tau$에서 정규화된 것은 3개이다. $U_1$만 쓰면 정규화된 코사이클은 0뿐이다. $\mathbb Q_3/\mathbb Z_3$ 값으로 보면 정규화된 코사이클의 길이가 1이다. 이것이 문제 106.1.2의 합동의 지수와 같다.

### 3.3. 길이는 피팅 아이디얼을 제한한다 (원문 3절)

**(원문 문제 106.3.1)** 유한 길이 $\mathsf M=\mathcal O^n/\mathsf N$에서 $\mathrm{Fitt}_0(\mathsf M)=\varpi^{\mathrm{len}\mathsf M}\mathcal O$. 예: 행 $(3,0),(1,9)$인 $\mathbb Z_3$ 위의 $\mathsf M$은 $\mathbb Z/27$.

직접 계산하자. 행렬식은 $3\cdot9-0\cdot1=27$이고, 둘째 행 $(1,9)$에 단위인 성분 1이 있으므로 $\mathsf M$은 순환가군이다. 그래서 $\mathsf M\cong\mathbb Z/27$이고 길이 3 ($27=3^3$)이다. 피팅 아이디얼은 $27\mathbb Z_3=3^3\mathbb Z_3$이다.

**(원문 문제 106.3.2)** 자유 가군 $\mathsf F$의 부분가군 $\mathsf L$, 원소 $w$와 $a$에 대해 $aw\in\mathsf L$이면 $a\,\mathrm{Fitt}_0(\mathsf F/(\mathsf L+\mathsf Rw))\subseteq\mathrm{Fitt}_0(\mathsf F/\mathsf L)$. 행렬식을 행으로 전개하면 $w$에 비례하는 행은 한 번만 기여한다는 것이 힌트이다.

**정리 106.3.1(상대 피팅 추정).** 선형 사상 $\Phi:\mathcal O^n\to\mathsf R^s$, $\mathsf N\subseteq\mathsf R^s$, $A=\mathcal O^n/\Phi^{-1}\mathsf N$, $A^\vee=\mathrm{Hom}(A,\mathcal O/p)$에서 $A^\vee$의 부분가군 $V$와, $\mathsf N$과 $V$의 소멸자의 $\Phi$-상으로 생성된 $\mathsf K$에 대해

$$\varpi^{\mathrm{len}(A^\vee/V)}\,\mathrm{Fitt}_0(\mathsf R^s/\mathsf K)\subseteq\mathrm{Fitt}_0(\mathsf R^s/\mathsf N).$$

즉 $V$가 작을수록($A^\vee/V$가 길수록) 손실이 커진다. 원문은 이를 문제 106.3.2와 106.3.3(소멸자를 순환 가군들로 분해)으로 증명한다.

**명제 106.3.2(블록 행렬식 경계).** 리벳 코사이클의 길이가 $b_{\mathrm{main}}$ 이하이면 어떤 $m\times m$ 행렬이 있어, 그 행들이 $\mathsf N_0$ 안에 있고 $\rho$를 성분별로 취해 펴면 행렬식의 위수가 $b_{\mathrm{main}}$ 이하이다. (정규화된 코사이클의 길이가 기본 경계가 되는 지점이 정확히 여기다.)

**(원문 문제 106.3.4)** 정사각 행렬 $\mathsf B$의 행렬식은 $\mathsf B$의 여핵(cokernel)을 죽인다. 수반행렬(adjugate) 항등식 $\mathsf B\cdot\mathrm{adj}(\mathsf B)=\det\mathsf B\cdot1$ 때문이다. 이로써 행렬식이 지우는 스칼라가 된다. 제104장의 "분모를 지우는 연산자"와 같은 발상이다.

**약한 리프트(정의 106.3.1).** $\det(1-U(g))=0$ ($\forall g$)이면 $U$를 **약한 리프트**(weak lift)라 한다. 이는 $U$가 자명 지표 $1$을 직합 성분으로 가진다는 것의 특성다항식 버전이다.

**(원문 문제 106.3.5)** $U=\rho\oplus1$이면 약한 리프트이고 모든 유한 지지 함수 $\omega$에 대해 $\det\sum_g\omega(g)(U(g)-1)=0$ ($U(g)-1$의 한 열이 영이므로 행렬식이 0). 모형에서 $U_2$는 약한 리프트가 아니다. 예: $\tau$에서 $\det(1-U_2(\tau))$: $\tau$는 $(1,-1,0)$ 방향에서 $-1$, $(1,1,-2)$ 방향에서 $+1$이므로 $U_2(\tau)$의 고유값은 $-1,1$이고 $1-U_2(\tau)$의 고유값은 $2,0$이어서 행렬식이 0이다. 호환 $\tau$ 하나만 보면 0이 되므로, 약한 리프트임을 반증하려면 3-순환 $\sigma$를 보아야 한다. $U_2(\sigma)$의 고유값은 원시 3제곱근 $\omega_3,\omega_3^2$이고 $\det(1-U_2(\sigma))=(1-\omega_3)(1-\omega_3^2)=3\ne0$이다. 따라서 $U_2$는 약한 리프트가 아니다.

**정리 106.3.3(유한군에서의 1차 경계, 증명에서 읽어 옴).** $G$가 유한하고 $U_1,\dots,U_n$, $\mathcal S$ (특성다항식 계수 가족을 포함하는 $\mathcal O$-부분대수), $\mathcal J$ ($p\,\mathrm{tr}U_i(g)$ 가족을 포함하는 $\mathcal S$-부분가군), $\mathcal X\ni1$에서 $U_i=\rho_i\oplus1$ 등의 가정이 있으면, 족 $\delta_\omega=(\det\sum_g\omega(g)(U_i(g)-1))_i$는 $\mathcal S$에 있고 $\mathcal X$에서 소멸하며, 어떤 $\mathfrak f\in\mathcal S$가 모든 $\omega$에 대해 $\mathfrak f\delta_\omega\in\mathcal J$이고 $\mathrm{ord}\,\mathfrak f_1\le b_{\mathrm{main}}+b_0$.

**(원문 문제 106.3.6) 모형.** $\mathcal S=\mathbb T$, $p=3^\nu$, $\mathcal J=3^\nu\mathbb T$, $\mathcal X=\{1\}$, $\rho_1=\mathrm{sgn}$, $g_1=\tau$이면 가정이 $b_{\mathrm{main}}=1$, $b_0=0$으로 성립하고 모든 $\delta_\omega$는 $(0,d)$, $d\in3\mathbb Z_3$, $d=3$이 나타난다. $\mathfrak f=(3,0)$이 조건을 만족하고, 모든 가능한 $\mathfrak f$의 첫 성분의 위수는 1 이상이다. 이유(원문 힌트): $\mathrm{Hom}(S_3,\mathbb Z/3^\nu)=0$이고, $\mathfrak f\cdot(0,3)\in3^\nu\mathbb T$이면 $3^\nu\mid\mathfrak f_2$이다. 따라서 경계 $b_{\mathrm{main}}+b_0=1$이 **정확히 달성**된다. $\mathfrak f=(3,0)$은 $U_2$에서 0이고 리프트($U_1$)에서 값이 3이며, 이 값이 합동 아이디얼 $3\mathbb Z_3$을 생성한다(문제 106.1.2).

### 3.4. 되돌아보기

원문 문제 106.4.2는 $S_3$ 모형에서 호환에서 소멸한다는 조건을 빼면 코사이클 가군이 무한 길이가 됨을 확인하라는 문제이다. 정규화가 코바운더리의 자유도($\mathbb Q_3/\mathbb Z_3$ 전체)를 죽이는 행이므로, 그 행을 빼면 무한 길이가 나온다는 취지다.

## 4. 직관과 비유

두 악기(표현)가 거의 같은 음(합동)을 내는데, 얼마나 "거의 같은지"(지수)를 재려면 직접 소리를 비교하는 대신 두 악기를 이어 주는 줄(코사이클)의 길이를 잰다. 줄이 길수록(코사이클 가군이 클수록) 합동은 깊다. 피팅 아이디얼은 줄의 길이를 행렬식이라는 숫자로 번역하는 변환기이다.

## 5. 증명 전체에서의 위치

- 정리 106.3.1, 106.3.3, 명제 106.3.2, 문제 106.2.1, 106.3.2, 106.3.6은 [제107장](ch107-the-cost-of-a-clearing-operator.md)에서 쓰인다(지우기 연산자의 고유값 경계). 정의 106.2.1과 106.3.1은 제108장에서, 정의 106.3.1은 제109장에서 쓰인다.
- [제103장](ch103-denominators-of-projections-to-lifts.md)의 지우기 경계 $\mathrm{cl}_\ell$ 안의 셀머 길이와 합동 항($\varepsilon_\ell$의 마지막 항)의 정확한 값이 이 장의 1차 경계에서 나온다.
- 모형은 [제104장](ch104-clearing-a-projection-two-classes.md)의 $a_\ell\equiv1+\ell\pmod5$ 합동과 같은 계열이다.

## 6. 믿고 쓰는 것

- **정리 106.3.3**은 증명에서 가져온 입력이다. 원문은 "[GL]에서 가져온 1차 보조정리를 유한군, 보조 소수 없음, 길들인 원소 없음, 자명 지표 하나로 특수화한 것"이라 밝히고 그대로 받아들인다.
- 정리 32.4.1(코사이클의 격자 실현)과 문제 30.1.4(합동 가군의 두 좌표 모형).
- Lean에서는 `fittingIdeal.exists_addVal_le_relLength`, `exists_block_rows`가 상대 피팅 추정과 블록 경계에 대응한다.

## 7. 여담

- 피팅 아이디얼은 한스 피팅(Hans Fitting)이 도입한 가환대수의 도구로, 가군의 "크기"를 행렬식으로 포착한다. 유한 아벨군의 위수를 가환환 위로 일반화한 것으로 이해할 수 있다.
- 이 장의 "합동 $\Rightarrow$ 코호몰로지 클래스" 구조는 리벳(Ribet)이 데데킨트 대수와 모듈러 형식의 합동에서 갈루아 확대를 얻은 논법(1976)과 같은 계통이다. 제31장에서 다룬 리벳 보조정리가 바로 그것이다.
