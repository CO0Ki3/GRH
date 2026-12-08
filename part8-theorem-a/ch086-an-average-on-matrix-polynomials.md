# 제86장. 행렬 다항식 위의 평균

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제85장. 최소항과 피에리 부등식](ch085-least-terms-and-pieris-inequalities.md) · 다음 장: [제87장. 레벨 소수와 분기 형식](ch087-the-level-prime-and-the-ramified-forms.md)

| 원제 | An average on polynomials in a matrix |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261201T010400--an-average-on-matrix-polynomials__workbook.html) |
| 체감 난이도 | ★★★★☆ (2×2 행렬 예는 따라갈 수 있으나 일반 구성은 대수적으로 두껍다) |
| 증명에서의 역할 | 84장이 가운데 행렬을 제어할 때 쓰는 평균 연산자 $\mathrm{Av}$의 한 행렬 버전(정리 86.3.3)을 구성한다 |

## 1. 개요

이 장은 이상한 질문으로 시작한다. "행렬 $X$의 성분들에 관한 다항식에서 **'높은'** 단항식들은 모두 죽이면서도, '항등행렬에서의 값(의 상수배)'은 법 $J$ 아래에서 복원하는 선형형식을 만들 수 있는가? 단 블록 대각 행렬에 의한 켤레(conjugation)에 불변이어야 한다." 답은 "그렇다"이고, 그 구성이 이 장의 내용이다(정리 86.3.3). 구성은 텐서 거듭제곱의 **대각합**(trace)을 이용한다. 이것이 84장의 쌍대 합동식 $\langle\mathrm{Av}\,h,h'\rangle\equiv p^{\Lambda_1c_0}\langle h,h'\rangle\pmod{\varpi^c}$에 들어가며, 결국 "헤케 연산자가 거의 전사"라는 결론으로 이어진다.

## 2. 배경 지식

### 2.1. 텐서 거듭제곱과 대각합

$O$-자유가군 $O^n$의 $\mathsf d$겹 텐서곱 $\mathsf V_{\mathsf d}=(O^n)^{\otimes\mathsf d}$를 생각하자. $n\times n$ 행렬 $g$는 $g^{\otimes\mathsf d}$로 이 위에 작용한다. 예를 들어 $n=2$, $\mathsf d=2$이면 $e_i\otimes e_j$ 4개가 기저이고 $g^{\otimes2}$는 $4\times4$ 행렬이다. 대각합 $\operatorname{tr}(AB)=\operatorname{tr}(BA)$는 서로 다른 크기의 사상 $A:U\to V$, $B:V\to U$에서도 성립한다(원문이 짚은 사실).

### 2.2. 블록 대각 켤레

행들을 블록으로 나눠 블록 대각 가역 행렬들의 군 $G$를 만든다. 다항식 $\mathsf f(X)$에 $(g\cdot\mathsf f)(X)=\mathsf f(\iota(g)^{-1}X\iota(g))$로 작용한다. **평균**(average)이란 $\mathrm{av}(g\cdot\mathsf f)=\mathrm{av}(\mathsf f)$인 선형형식이다.

### 2.3. 르장드르 공식

$v_p(a!)=(a-s_p(a))/(p-1)$($s_p(a)$는 $a$의 $p$진 자릿수 합). 예를 들어 $p=2$, $a=6=110_2$이면 $s=2$이고 $v_2(6!)=(6-2)/1=4$이다($720=2^4\cdot45$). 이 장은 이를 써서 $\binom{\mathsf d}{\alpha}$의 $p$-차수가 $n^2e$ 이하임을 보인다(78장 문제 78.1.3).

## 3. 상세

### 3.1. 블록 대각 행렬에서의 값 (86.1절)

**문제 86.1.1.** 두 개의 단일 블록(즉 $2\times2$ 대각행렬)에서 차수 $\mathsf d$인 대각 단항식 $a^ib^{\mathsf d-i}$($0\le i\le\mathsf d$)의 값을 $\mathbb F_q$의 가역 대각행렬 $\mathrm{diag}(a,b)$에서 모은 행렬의 계수(rank)는 $\min(\mathsf d+1,q-1)$이다. 이유: $b^{\mathsf d}$로 나누면 단항식은 비 $a/b\in\mathbb F_q^\times$의 거듭제곱 $t^i$($0\le i\le\mathsf d$)가 된다. 이것은 반데르몬드 행렬이고 $t$가 $q-1$개 값을 가지므로 계수는 $\min(\mathsf d+1,q-1)$이다. 열이 일차독립일 조건은 $\mathsf d+1\le q-1$, 즉 $\mathsf d+2\le q$이다.

**문제 86.1.2.** $\mathbb F_q$ 위의 $\mathsf d\le q$차 동차다항식이 $\mathbb F_q^v$ 전체에서 0이면 0다항식이다(각 변수의 지수가 $<q$로 줄어들어 한 변수씩 근의 개수 한계로 처리). 85장의 형식 $x^qy-xy^q$($\mathsf d=q+1$)는 격자 전체에서 0이므로 한계 $\mathsf d\le q$는 날카롭다. 문제 86.1.3은 $\mathsf d+n\le q$이면 블록 대각 가역행렬 전체에서 0인 블록 항 다항식이 0임을 행렬식을 곱해 86.1.2로 환원한다.

**정리 86.1.1(텐서 거듭제곱의 생성).** $\mathsf d+n\le q$이면 $\iota(g)^{\otimes\mathsf d}$($g\in G$)들은 $\mathsf S_{\mathsf d}$를 $O$ 위에서 생성한다. 여기서 $\mathsf S_{\mathsf d}$는 "단어가 블록별로 맞을 때만 0이 아닌 성분을 가지며, 성분이 쌍 $(i_\nu,j_\nu)$의 개수에만 의존하는 행렬"의 모듈이다. 계수 연산자 $E_\alpha=[z^\alpha]Z^{\otimes\mathsf d}$들이 $\mathsf S_{\mathsf d}$의 기저(문제 86.1.4)이고, $\iota(g)^{\otimes\mathsf d}=\sum_\alpha\iota(g^\alpha)E_\alpha$로 전개된다. 나카야마 보조정리를 써서 환원이 생성하면 생성한다는 논법을 쓴다.

### 3.2. 다항식을 연산자로 (86.2절)

**문제 86.2.1.** $\operatorname{tr}(E_\alpha^{\mathsf T}E_\beta)=\delta_{\alpha\beta}\binom{\mathsf d}{\alpha}$. 그래서 $A\in\mathsf S_{\mathsf d}$는 $\operatorname{tr}(AZ^{\otimes\mathsf d})$로 결정된다.

$\mathsf D<p^e$, $\mathsf D+n\le q$, $C=p^{n^2e}$로 둔다. 르장드르 공식에서 $v_p\binom{\mathsf d}{\alpha}\le n^2e$이므로 $C/\binom{\mathsf d}{\alpha}\in O$이다.

**정의 86.2.1.** 차수 $\mathsf d\le\mathsf D$인 동차다항식 $\mathsf f$에 대해

$$\mathsf f^\sharp=\sum_{|\alpha|=\mathsf d}\frac{C}{\binom{\mathsf d}{\alpha}}[x^\alpha]\mathsf f\,E_\alpha^{\mathsf T}.$$

**문제 86.2.2.** $\operatorname{tr}(\mathsf f^\sharp Z^{\otimes\mathsf d})=C\mathsf f(Z)$. 특히 $\operatorname{tr}(\mathsf f^\sharp)=C\mathsf f(1)$. 이것이 "다항식을 연산자로 바꾸면 대각합이 (상수배의) 항등행렬에서의 값을 준다"는 핵심 항등식이다.

**문제 86.2.3.** $(g\cdot\mathsf f)^\sharp=P_g\mathsf f^\sharp P_g^{-1}$($P_g=\iota(g)^{\otimes\mathsf d}$). 대각합 안에서 $P_g$를 순환적으로 옮기는 논법이다.

### 3.3. 평균 (86.3절)

**정의 86.3.1.** 단어 $\mathbf j$의 무게는 $\sum_\nu\mathrm{wt}_{j_\nu}$이고 무게가 $\mathsf t$를 넘으면 높다(high)고 한다. $\mathsf V^+_{\mathsf d}$는 $P_ge_{\mathbf j}$($g\in G$, $\mathbf j$ 높음)들의 $O$-생성 부분모듈이다. 문제 86.3.1: $\mathsf V^+_{\mathsf d}$는 $\mathsf S_{\mathsf d}$에 대해 안정이고 유한 자유이다(값매김 정역 위의 꼬임 없는 유한생성 가군은 자유 [DS]).

**정의 86.3.2.**

$$\mathrm{av}_{\mathsf d}(\mathsf f)=\operatorname{tr}_{\mathsf V_{\mathsf d}}(\mathsf f^\sharp)-\operatorname{tr}_{\mathsf V^+_{\mathsf d}}(\mathsf f^\sharp|_{\mathsf V^+_{\mathsf d}}).$$

켤레는 두 공간에서 기저 변환으로 작용하므로 $\mathrm{av}_{\mathsf d}(g\cdot\mathsf f)=\mathrm{av}_{\mathsf d}(\mathsf f)$이다.

- **문제 86.3.2**: $x^\alpha$가 높으면 $(x^\alpha)^\sharp$는 무게 $\le\mathsf t$인 단어를 죽이고 상이 $\mathsf V^+$에 있으므로 두 대각합이 같아져 $\mathrm{av}_{\mathsf d}(x^\alpha)=0$이다.
- **문제 86.3.3, 86.3.4**: 높은 계수가 모두 아이디얼 $J$에 있고 모든 켤레 $g\cdot\mathsf f$의 높은 계수도 $J$에 있으면 $\mathsf f^\sharp\mathsf V^+\subseteq J\mathsf V^+$이고, 따라서 제한된 대각합이 $J$ 안에 들어가 $\mathrm{av}_{\mathsf d}(\mathsf f)\equiv C\mathsf f(1)\pmod J$.
- **문제 86.3.5**: 켤레에 불변인 모든 선형형식은 행 무게와 열 무게가 다른 단항식에서 0이다(대각 켤레를 시험해 보면 된다).

**정리 86.3.3(불변 평균).** $\mathsf D<p^e$, $\mathsf D+n\le q$이면 $O[x_{ab}]$ 위의 $O$-선형형식 $\mathrm{av}$가 존재하여 (i) $\mathrm{av}(g\cdot\mathsf f)=\mathrm{av}(\mathsf f)$, (ii) 높은 단항식에서 $\mathrm{av}(x^\alpha)=0$, (iii) 아이디얼 $J$에 대해 차수 $\le\mathsf D$인 $\mathsf f$의 모든 켤레의 높은 계수가 $J$에 있으면 $\mathrm{av}(\mathsf f)\equiv p^{n^2e}\mathsf f(1)\pmod J$이다.

**84장에서의 응용.** 원문은 이 평균을 프로베니우스 순환의 각 문자 복사본에 한 번씩 적용한다. 크기 부등식 $\Lambda_1n(\ell+2)\mu+\mu+n<P^\ell$($\ell=\Lambda_1/2$)이 두 차수 가정 $\mathsf D<p^e$, $\mathsf D+n\le q$를 보장한다. 모든 복사본에서 평균을 쓰면 $\mathrm{Av}$를, 항등행렬에서의 $C$배 값을 쓰면 $C^{\Lambda_1}\mathrm{id}=p^{\Lambda_1n^2e}\mathrm{id}$를 얻는다. 공변성 $F_1(\iota_j(g)^{-1}X\iota_j(g))=\rho(g^{-1})F_g(X)$와 무게 추정은 [GL]에서 가져온 입력이다.

### 3.4. 2차 (86.4절, 직접 계산)

$n=2$, $\mathsf D=2$, $\mathrm{wt}_0=0$, $\mathrm{wt}_1=1$, $\mathsf t=1$이고 $C=p^{4e}$이다.

**문제 86.4.1(블록이 둘).** $\mathsf V^+_2=O(e_1\otimes e_1)$이고 2차 단항식에서 0이 아닌 값은 $\mathrm{av}(x_{00}^2)=\mathrm{av}(x_{00}x_{11})=C$뿐이다. 이유는 대각행렬의 텐서 거듭제곱이 단어 기저에서 대각이기 때문이다.

**문제 86.4.2(블록이 하나).** (i) $\mathsf V^+_2$는 $v\otimes v$($v\in O^2$)들이 생성하는 계수 3의 부분모듈로 외적 사상 $\mathsf V_2\to\bigwedge^2O^2$의 핵이고 몫은 $\bigwedge^2O^2$이다(대칭 텐서). (ii) $\mathrm{av}(x_{00}x_{11})=C/2$, $\mathrm{av}(x_{01}x_{10})=-C/2$이고 나머지 여덟 단항식에서는 0이다. (iii) 그러므로

- 행렬식 $\det=x_{00}x_{11}-x_{01}x_{10}$의 평균은 $C/2-(-C/2)=C$이고 $\det(1)=1$이므로 $C\det(1)=C$와 일치한다(계수 가정을 $J=0$에 대해 만족).
- 대각합의 제곱 $(x_{00}+x_{11})^2=x_{00}^2+2x_{00}x_{11}+x_{11}^2$의 평균은 $0+2\cdot C/2+0=C$이지만 항등행렬에서의 값은 $\operatorname{tr}(1)^2=4$이므로 $C\cdot4=4C$이다. 둘이 다르다. 이유는 높은 계수 $x_{11}^2$의 계수가 단위(1)여서 모든 진 아이디얼에 대해 계수 가정이 깨지기 때문이다.

마지막 비교가 가정의 필요성을 보여 주는 반례이다.

## 4. 직관과 비유

시험 점수 중 "너무 높은 점수"는 모두 잘라 버리면서도, 학급 전체의 평균 성적(항등행렬에서의 값)은 보존하고 싶다고 하자. 어느 반(블록)으로 학생을 섞어 뽑아도 같은 결과가 나와야 한다(켤레 불변). 이 장은 텐서 거듭제곱의 대각합이라는 "표 위의 장부 합산"을 이용해, 높은 점수 항을 장부에서 따로 빼고 나머지만 합산하면 그 요건을 만족함을 보인다. 단, 높은 점수가 어느 반에서도 법 $J$ 안에 머물러야 한다는 조건이 필요하다.

## 5. 증명 전체에서의 위치

- 정리 86.3.3은 [제84장](ch084-a-hecke-operator-is-nearly-onto.md)(원문 "Used in: Chapter 84")에서 평균 연산자 $\mathrm{Av}$를 만들 때 쓰인다. 정의 84.1.1, 84.3절의 쌍대 가중치와 결함 $d_i(\beta)$가 여기서 응용 대상이다.
- 문제 85.1.3(이진 격자 예)은 [제85장](ch085-least-terms-and-pieris-inequalities.md)에서 온다.

## 6. 믿고 쓰는 것

- 응용부의 공변성 $F_1(\iota_j(g)^{-1}X\iota_j(g))=\rho(g^{-1})F_g(X)$, 무게 추정, 모서리 시험 벡터 보조정리는 [GL]에서 가져온 입력이다.
- 값매김 정역 위의 꼬임 없는 유한생성 가군이 자유라는 사실 [DS]과 나카야마 보조정리 [Stacks]를 쓴다.
- Lean: 정리 86.3.3은 `New.Average.exists_isAverage`.

## 7. 여담

- 86.5절의 문제 86.5.2는 "$\mathsf f=x_{00}^2$는 높은 단항식이 없지만 $\mathrm{av}(\mathsf f)=0$이고 $C\mathsf f(1)=C$이다. 켤레들의 높은 계수까지 0이어야 하는 이유가 대각합 증명의 어디서 필요한가"를 묻는다. 켤레를 취하면 $x_{00}^2$이 높은 항 $x_{11}^2$를 포함하게 되기 때문으로 읽힌다(원문 힌트: "두 기저 지표를 서로 바꾸어 보라").[^1]

[^1]: 이 해석은 필자의 추정이며 원문은 위 힌트만 제공한다.
