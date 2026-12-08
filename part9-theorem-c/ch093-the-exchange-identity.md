# 제93장. 교환 항등식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 그람 행렬식의 하한
> 이전 장: [제92장. 같은 중복도](ch092-equal-multiplicities.md) · 다음 장: [제94장. 제곱과 삼각형](ch094-squares-and-the-triangle.md)

| 원제 | The exchange identity |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050600--the-exchange-identity__workbook.html) |
| 체감 난이도 | ★★★★★ (정리 자체는 대학원 수준. 교환 인수의 대수와 몇 가지 수치 확인만 따라올 수 있다) |
| 증명에서의 역할 | 큰 유니터리 군의 세타 적분과 작은 군의 세타 적분 사이의 비례 상수 $c$의 제곱 크기가 $C\,\mathrm{ex}_h(S,\nu)$ 꼴임을 보여, 사슬 행렬식 비율에 헤케 $L$-값의 비가 들어오게 한다 |

## 1. 개요

[제90장](ch090-the-determinant-of-a-chain.md)의 사슬 행렬식 비율을 따져 보면 서로 같은 단일 리프트의 꼬임 인자는 지워지고, "교환 정사각형"(exchange square)이라 부르는 조각들만 헤케 $L$-값의 비로 남는다. 이 장은 그 비의 출처를 설명한다. 한 쌍의 세타 적분 $I^\sharp$(큰 군)와 $I^\flat$(작은 군)가 $I^\sharp=c\,I^\flat$ 관계에 있고, 상수 $c$는 정확한 값은 모르지만 제곱 크기가 $|c|^2=C\,\mathrm{ex}_h(S,\nu)$ 라는 것이다(정리 93.5.1). 여기서 $C>0$은 문자(character)에 의존하지 않는다.

증명의 아이디어는 세 단계다. (1) 쌍곡평면(hyperbolic plane)을 하나씩 떼어 낼 때마다 교환 인수의 지표(index)가 1씩 줄고 완비된 $L$-값 하나가 나타난다. (2) 지표가 $h$까지 내려오면 멈춘다. (3) 마지막에는 "같은 계수(equal rank)" 상황에서 정규화 상수를 따로 정한다. 원문은 이 정리를 증명에서 가져온 입력으로 쓴다(원문 표현: "We take the exchange identity from the proof"). 따라서 이 해설도 대부분 구조와 직관만 설명하고, 후반의 대수 부분(교환 인수의 정의와 성질, 몇 가지 수치 점검)은 직접 풀어 보인다.

## 2. 배경 지식

### 2.1. 디리클레·헤케 $L$-함수의 오일러 곱

수론의 기본 사실로, 자연수 위에서 $\zeta(z)=\sum n^{-z}=\prod_p(1-p^{-z})^{-1}$ ($z>1$)이다. 헤케 $L$-함수는 이 곱의 각 인자에 문자 값 $\tilde\nu_w(\varpi_w)$를 끼운 것으로,

$$L^S(z,\nu)=\prod_{w\notin S\cup\bar S}\bigl(1-\tilde\nu_w(\varpi_w)\,q_w^{-z}\bigr)^{-1}$$

이다. $S$는 "빼 두는" 유한 개의 소수 집합이다. 원문은 $z=1$에서도 극한이 존재해 0이 아님을 헤케의 비소거성(nonvanishing on $\mathrm{Re}\,s=1$)으로 쓰고 "classical"이라 표기한다.

### 2.2. 쌍곡평면과 "계수를 줄이기"

쌍곡평면 $\mathbb H$는 2차원 공간으로, 서로 쌍을 이루는 두 개의 "영벡터(isotropic)"를 갖는다. 보형형식 이론에서는 공간에 쌍곡평면을 하나 더하거나 떼어도 세타 적분이 간단한 관계로 연결된다(Rallis의 탑 성질, tower property). 이 장의 핵심은 한 평면을 뗄 때마다 $L$-값 하나가 비례 상수에 곱해진다는 점이다.

### 2.3. 앞 장들에서 가져오는 것

40장(꼬임 문자의 무게와 tame 부분), 89장(부분 헤케 값 $L^S(z,\nu)$, 정의 89.1.1), 91장(문제 91.2.1)이 배경이다. 12장(Fock 모형)은 참고만 한다.

## 3. 상세

### 3.1. 맞춰진 함수 (§93.1)

세타 적분을 비교하려면 유한 자리에서 두 시험 함수 $\Phi,\Psi$가 서로 짝지어져야 한다. 이것을 "matched"라 부른다(정의 93.1.3): $\Phi$는 $k^{-1}$의 마지막 행들 위에서만, $\Psi$는 $k$의 첫 열들 위에서만 0이 아니고 $\Phi((k^{-1})_{\mathcal A})=\chi(\det k)\,\Psi(k_{\mathcal B})$.

**원문 문제 93.1.1**은 가장 작은 예다. $\mathbb F_3$에서 $\chi$는 이차 문자, $\Psi(a,c)=\chi(\text{첫 번째 0이 아닌 성분})$, $\Phi(x,y)=\Psi(y,-x)$로 둔다. $k=\begin{pmatrix}a&b\\c&d\end{pmatrix}$이면 $k^{-1}=\frac1{\det k}\begin{pmatrix}d&-b\\-c&a\end{pmatrix}$이므로 마지막 행은 $(\det k)^{-1}(-c,\,a)$이다. 그러면

$$\Phi\bigl((\det k)^{-1}(-c,a)\bigr)=\Psi\bigl((\det k)^{-1}(a,c)\bigr)=\chi\bigl((\det k)^{-1}\bigr)\Psi(a,c)=\chi(\det k)\,\Psi(a,c).$$

세 번째 등호에서 벡터를 상수 $t$배하면 첫 번째 0이 아닌 성분도 $t$배가 되어 $\chi$ 값에 $\chi(t)$가 곱해진다는 점을 썼고, 마지막은 $\chi$가 이차(값이 $\pm1$)라 $\chi(t^{-1})=\chi(t)$이기 때문이다. 이 등식이 $\mathrm{GL}_2(\mathbb F_3)$의 모든 48개 행렬에서 성립한다. 공통값이 $+1$인 것이 24개라는 것은 원문의 계수다.

**원문 문제 93.1.2**는 일반적으로 역행렬의 소행렬식(minor)이 원행렬의 소행렬식의 $\pm\det k$배라는 야코비 항등식이다.

### 3.2. 두 세타 적분과 교환 인수 (§93.2)

두 적분이 비교 대상이다.

$$I^\sharp(g)=\int_{[\mathrm U(V^\sharp)]}\theta^{V^0,V^\sharp}[\Phi,x](g,h_1)\,dh_1,\qquad I^\flat(g)=\int_{[\mathrm U(V^\flat)]}\theta^{V^\flat,V^0}[\Psi,v](h_2,g)\,dh_2.$$

가정으로 $n^\sharp=n^\flat+2h$ ($h\in\mathbb N$)이 있다. 큰 군이 작은 군보다 $h$개의 쌍곡평면만큼 크다. 이 $h$가 "지표"이다.

**교환 인수**(exchange factor)와 **완비값**(completed value)의 정의(정의 93.2.3):

$$\mathrm{ex}_h(S,\nu):=(\mathrm{Nm}\,S)^{h^2}\prod_{z'=1}^h|L^S(z',\nu)|^2,\qquad \hat L_S(z,\nu):=(\mathrm{Nm}\,S)^{z-1/2}\,|L^S(z,\nu)|,$$

그리고 $\mathrm{ex}_{-h}:=\mathrm{ex}_h^{-1}$이다.

**원문 문제 93.2.4**는 고등학생도 증명할 수 있다. $\mathrm{ex}_h=\prod_{j=1}^h\hat L_S(j,\nu)^2$ 임을 보이자. 우변은

$$\prod_{j=1}^h(\mathrm{Nm}\,S)^{2j-1}|L^S(j,\nu)|^2=(\mathrm{Nm}\,S)^{\sum_{j=1}^h(2j-1)}\prod_{j=1}^h|L^S(j,\nu)|^2$$

이고 홀수의 합 $1+3+5+\cdots+(2h-1)=h^2$이므로 $(\mathrm{Nm}\,S)^{h^2}$이 되어 좌변과 같다. 그래서 한 칸 올릴 때의 비는 $\mathrm{ex}_{h+1}/\mathrm{ex}_h=\hat L_S(h+1,\nu)^2$이다. $\mathrm{ex}_1=\mathrm{Nm}\,S\,|L^S(1,\nu)|^2$이고 $\mathrm{ex}_0=1$.

**원문 문제 93.2.5**: 모든 정수 $d$에 대해 $z_d:=d+1\ (d\ge0)$, $z_d:=-d\ (d\le-1)$로 두면 $z_d\ge1$이고 $\mathrm{ex}_{d+1}/\mathrm{ex}_d=\hat L_S(z_d,\nu)^2$이다. $d\le-1$인 경우는 $\mathrm{ex}_{-h}=\mathrm{ex}_h^{-1}$을 써서 $\mathrm{ex}_{d+1}/\mathrm{ex}_d=\mathrm{ex}_{|d|-1}^{-1}\cdot\mathrm{ex}_{|d|}=\hat L_S(|d|,\nu)^2$으로 확인된다. 요점은 "음수 지표에서도 $z\ge1$의 값만 쓴다"는 것이다.

### 3.3. $\mathbb Q(\mathrm i)$에서의 구체적 계산 (§93.3)

가우스 정수 $\mathbb Z[\mathrm i]$ 위에서 헤케 문자 $\tilde\nu((\alpha))=(\alpha/\bar\alpha)^4$의 $L$-함수는

$$L(z)=\tfrac14\sum_{\alpha\ne0}\alpha^8|\alpha|^{-2z-8},\qquad z>1.$$

원문은 푸아송 합산(Poisson summation)으로 이를 모든 실수 $z$로 연장하는 식을 준다(원문 문제 93.3.1)고 하며 기계 계산으로 $L(1)\approx1.5012$, $L(2)\approx1.2577$을 얻었다고 적는다. 이어서 13을 법으로 하는 세제곱 지표 $\psi$로 꼬아서 $S=\{\mathfrak p\}$, $\mathrm{Nm}\,S=13$인 예를 만든다. 기계 계산: $|L^S(1)|\approx3.3364$, $|L^S(2)|\approx1.4581$. 이로부터 (원문 문제 93.3.2)

$$\mathrm{ex}_1=13\cdot|L^S(1)|^2\approx13\cdot11.1316\approx144.709,\qquad \frac{\mathrm{ex}_2}{\mathrm{ex}_1}=13^3|L^S(2)|^2\approx2197\cdot2.126\approx4670.7.$$

비의 지수 $3$은 $h^2$가 $1\to4$로 변하는 차 $4-1=3$이다. 이 구체적 값은 이후 5절의 함수방정식 점검에 다시 쓰인다.

### 3.4. 평면 하나 떼기 (§93.4)

원문의 §93.4는 증명의 세 이동(move)을 개요로 설명한다.

1. **꼭대기 비교.** 공통 공간 $\mathbb H^{n^\flat}\oplus V^0_+$와 그 짝들에서 상수 $\lambda$(문자와 무관)와 문자마다의 $c$로 $T_{\mathrm L}=c\,T_{\mathrm S}$를 얻는다. 여기서 $\lambda|c|^2=\mathrm{ex}_{n_0/2+1}(S,\nu)\cdot\mathrm{er}$이고 $\mathrm{er}$("equal rank의 비")는 아래 3.5절에서 다룬다. 이 단계는 푸리에 계수와 특이형식(singular forms)의 소멸 판정법을 쓰는데(Freitag의 기준을 변형), 원문은 정밀한 벡터와 정규화를 증명 쪽에 맡긴다.
2. **평면을 $n^\flat+1$개 제거.** 작은 짝 $(V^\flat)^-$는 고정한 채, 매 단계에서 등방(isotropic) 직선을 따라 상수항을 취한다. 지표가 한 칸씩 줄어 $n_0/2+1$에서 $h$까지 내려온다.
3. **상수가 0이 아닌 벡터를 찾는다.**

한 단계의 핵심은 **원문 문제 93.4.1**의 톄이트(Tate) 펼침이다. 전체 이델 가군에서 $E^\times$ 위로 합한 것을 펼치면

$$\int_{\mathbb A_E^\times/E^\times}\sum_{a\in E^\times}f(ay)\,\tilde\nu(y)|y|^z\,d^\times y=\int_{\mathbb A_E^\times}f(y)\,\tilde\nu(y)|y|^z\,d^\times y$$

이고 우변은 자리별 곱이어서 $L^S(z,\nu)$에 $S\cup\bar S$에서의 가우스 합 인자를 곱한 꼴이 된다. 즉 **한 평면을 뗄 때마다 $L^S(z_d,\nu)$ 하나가 나타난다**. 원문 문제 93.4.2는 이로부터 $\lambda|c|^2=\mathrm{ex}_{d+1}\mathrm{er}$가 한 칸 아래에서 $\lambda'|c'|^2=\mathrm{ex}_d\mathrm{er}$로 바뀐다고 한다. 원문 문제 93.2.5의 $\mathrm{ex}_{d+1}/\mathrm{ex}_d=\hat L_S(z_d,\nu)^2$와 맞물리는 계산이다. 가우스 합의 크기가 $|g_w|=q_w^{-1/2}$라서 완비값 $\hat L_S$의 인자 $(\mathrm{Nm}\,S)^{z-1/2}$가 정확히 나온다.

이를 반복한 것이 **명제 93.4.1**이다: $\lambda|c|^2=\mathrm{ex}_h(S,\nu)\cdot\mathrm{er}$.

### 3.5. 같은 계수의 상수 (§93.5)

남은 것은 $\mathrm{er}$가 문자에 의존하지 않음을 보이는 것이다. 이를 위해 두 가지를 쓴다.

- **연속성(continuation).** $z\ge1$에서 정의된 $L^S(z,\nu)$는 $(-k_0,\infty)$로 실해석적으로 연장되고 정수점에서 0이 아니다. 비양수 정수 $j$는 함수방정식으로 $1-j\ge1$에 연결되고 거기서는 비소거성이 쓰인다.
- **소거의 하강.** 한 문자에서 모든 슈워츠 벡터에 대해 비가 0이면 평면들을 따라 내려가 $(J,0)$에서도 0이 되어 모순. 원문은 이것을 "read from the proof and not developed"라 한다.

**원문 문제 93.5.3**은 함수방정식을 수치로 확인하는 쉬운 계산이다. 위의 13을 법으로 하는 예에서 $|L^S(0)|/|L^S(1)|=13\cdot4/\pi$ 이므로

$$\mathrm{ex}_1=13|L^S(1)|^2=\frac\pi4\,|L^S(0)L^S(1)|.$$

실제로 $\frac\pi4|L^S(0)|\,|L^S(1)|=\frac\pi4\cdot\frac{52}{\pi}|L^S(1)|^2=13|L^S(1)|^2$이다. 수치로는 $|L^S(0)|\approx55.2242$, $|L^S(1)|\approx3.3364$에서 $(\pi/4)\cdot55.2242\cdot3.3364\approx144.709$로 위와 같다. 같은 방식으로 $\mathrm{ex}_2=(\pi^4/240)\prod_{j=-1}^2|L^S(j)|$이다. 이처럼 교환 인수는 $L$-값을 $z\ge1$에서 쓰든 $z\le0$로 연장해서 쓰든 일관된다.

**같은 계수 상수의 핵심 논법.** 고정된 슈워츠 벡터 $v$에서 두 교환(파트너 $(J,0)$과 $(0,J)$)이 스칼라 $c_+,c_-$를 주고

$$\lambda_+|c_+|^2=\mathrm{ex}_{k_0}\mathrm{er}(v),\qquad\lambda_-|c_-|^2=\mathrm{ex}_{-k_0}\mathrm{er}(v).$$

두 식을 곱하면 $\mathrm{ex}_{k_0}\mathrm{ex}_{-k_0}=1$이므로 $\mathrm{er}(v)^2=\lambda_+\lambda_-|c_+c_-|^2$이다. $c_+c_-=\zeta(v)$가 문자에 의존하지 않으므로(원문은 [Liu]를 인용) $\mathrm{er}(v)$ 자체가 문자와 무관한 상수가 된다. 한 쪽 교환만으로는 $\mathrm{er}$가 문자에 어떻게 의존하는지 알 수 없으나, 두 교환의 인수가 서로 역수라는 사실이 이를 지운다. 이것이 원문 문제 93.6.2가 묻는 내용이다.

최종 정리는 이렇다.

**정리 93.5.1 (교환 항등식).** 93.2절의 가정 아래, 슈워츠 벡터 $v$마다 실수 $C>0$과 슈워츠 벡터 $x$가 있어서, 각 모듈러스 $\mathfrak m$와 문자 $\nu$에 대해 $c\in\mathbb C$가 존재하여

$$|c|^2=C\,\mathrm{ex}_h(S_{\mathfrak m},\nu)\neq0,\qquad I^\sharp(g)=c\,I^\flat(g)$$

가 모든 호환되는 문자 쌍과 모든 맞춰진 $(\Phi,\Psi)$에서 성립한다.

사슬의 각 정사각형에서 쓰이는 것은 이 인수의 비율, 즉 $S=\mathcal M\cup Q_\vartheta$에서 꼬인 문자의 값을 $S=\mathcal M$에서 꼬이지 않은 문자의 값으로 나눈 것이다. **원문 문제 93.5.5**가 그 비를 준다. $S$와 $Q$가 서로소이면

$$\mathrm{ex}_h(S\cup Q,\nu')=\mathrm{ex}_h(S,\nu)\,(\mathrm{Nm}\,Q)^{h^2}\prod_{z=1}^h\frac{|L^{S\cup Q}(z,\nu')|^2}{|L^S(z,\nu)|^2}.$$

증명은 정의에서 $\mathrm{Nm}(S\cup Q)^{h^2}=\mathrm{Nm}\,S^{h^2}\mathrm{Nm}\,Q^{h^2}$로 분해하고 $L$-값의 곱을 분모와 분자로 나누면 끝난다(힌트: "Split the product over $S\cup Q$").

## 4. 직관과 비유

큰 건물(큰 유니터리 군)과 작은 건물(작은 군)의 면적을 비교한다고 하자. 두 건물 사이에는 정확히 $h$개의 "층"(쌍곡평면)만큼 차이가 난다. 한 층을 철거할 때마다 건물의 총 가치(제곱 크기)는 $L$-값 하나만큼 정해진 비율로 달라진다. $h$층을 모두 철거하면 두 건물이 같은 높이가 되고, 두 건물의 비율은 $\prod L$-값들(교환 인수)에 문자와 상관없는 상수 $C$를 곱한 것이다. 마지막의 "같은 계수" 단계는 높이가 같을 때 두 건물을 맞추는 기준자를 정해 주는 일이다.

## 5. 증명 전체에서의 위치

- 사슬의 각 정사각형에서 행렬식 몫에 곱해지는 교환 인수를 공급한다. 이 인수들은 [제94장](ch094-squares-and-the-triangle.md)에서 사용된다(원문 "Used in: Chapter 94: Problem 94.3.1; Chapter 95: Problem 95.2.3; Chapter 98").
- 정의 93.2.3의 $\mathrm{ex}_h$는 97장에서도 쓰이고, 정의 93.2.1(모듈러스와 tame 문자)은 94장·101장·102장에서 쓰인다.
- 큰 그림에서 이 장은 정리 C(그람 행렬식 하한)를 위해 크기 쪽에서 나오는 $L$-값의 비를 책임진다. 여기 나오는 부분 헤케 값 $L^S(z,\nu)$의 정의는 [제89장](ch089-theorem-c.md)(정의 89.1.1)에 있다.

## 6. 믿고 쓰는 것

원문이 증명 없이 가져다 쓰는 것은 다음과 같다.

- **교환 항등식 자체(정리 93.5.1)**: "We take the exchange identity from the proof." 일차 근거는 [Liu]의 증명 논문과 그것의 Lean 형식화 [GL]이다.
- 한 평면의 상수항 공식(문제 93.4.1 다음의 단락): Rallis의 탑 성질 [Ra84]과 Wu의 유니터리 탑 성질 [Wu]이 선행 결과로 인용되나, 인용된 선행 결과 위에서 증명이 개별 문자와 ramified 데이터에 대해 직접 계산한다고 적혀 있다.
- 소거의 하강(descent of vanishing): "read from the proof and not developed".
- 특이형식의 소멸 판정법(Freitag의 기준을 변형한 것).
- 헤케의 비소거성과 함수방정식(classical).

## 7. 여담

- 이 장의 "교환"(exchange)이라는 이름은 큰 군의 적분과 작은 군의 적분을 서로 바꿔 놓는 비례 관계에서 왔다.
- 완비값 $\hat L_S(z,\nu)=(\mathrm{Nm}\,S)^{z-1/2}|L^S(z,\nu)|$의 $z-\tfrac12$ 지수는 함수방정식이 $z\leftrightarrow1-z$ 대칭축 $\mathrm{Re}\,z=1/2$을 중심으로 대칭이 되게 하는 정규화이다. 이 대칭이 리만 가설의 임계선과 같은 곳이라는 점은 우연이 아니다. 이 장의 인수에서 $z=1/2$ 자체가 쓰이지는 않는다.
- 정리 93.5.1을 둘러싼 참고문헌에는 Kudla–Rallis의 정칙화된 Siegel–Weil 공식과 Gan–Qiu–Takeda 등이 있다. 자명한 문자인 경우는 그들의 결과를 보라고 원문이 안내한다.
