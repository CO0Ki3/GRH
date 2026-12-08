# 제73장. 두 번씩 올리기

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제72장. 세타 리프트를 통한 베셀 주기의 전달](ch072-transferring-a-bessel-period-through-a-theta-lift.md) · 다음 장: [제74장. 단계 격자와 분기 형식](ch074-lattices-cuts-and-the-ramified-forms.md)

| 원제 | Two lifts at a time |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051300--two-lifts-at-a-time__workbook.html) |
| 체감 난이도 | ★★★★★ (본문은 대학원 수준. 도입부 격자 모델의 수 계산과 몇몇 작은 문제는 가능) |
| 증명에서의 역할 | 시소 항등식 증명의 2단계: 리프트 둘을 한 쌍으로 묶어, 부정부호 사슬의 베셀 적분을 정부호 공간 사이의 리프트 계수로 바꾼다 (정리 73.4.1) |

## 1. 개요

[제72장](ch072-transferring-a-bessel-period-through-a-theta-lift.md)은 리프트 한 번에 대해 베셀 주기를 다음 공간의 주기로 옮겼다. 하지만 이것을 그냥 $m$번 반복하면 중간에 부정부호 공간의 적분이 남아서 "정부호 사슬"과 비교할 수 없다. 이 장은 리프트를 **둘씩** 묶으면 이중 적분이 하나의 "정부호 삼중 공간 $(X_{2i},X_{2i+1},X_{2i+2})$ 위의 세타 적분"으로 바뀌고, 그것이 정부호 리프트 $\Theta^X_{\xi,2i+2}\Theta^X_{\xi,2i+1}$의 계수와 같다는 것(정리 73.4.1)을 보인다.

원문의 도입부는 마지막 한 쌍을 격자 모델 $I_n=\mathbb Z[\mathrm i]^n$에서 숫자로 확인한다. 본문은 중간 쌍(문자열 길이 $s+1,s,s-1$)과 마지막 쌍(길이 $1,0,0$)을 나눠 다루고, 각 쌍 뒤의 평가된 쌍 텐서(정의 73.4.2)를 정의한다. 원문이 "Read from the proof (A)~(E)"로 표시한 다섯 가지 입력은 이 장 안에서는 증명되지 않고 Lean 증명을 참조한다.

## 2. 배경 지식

- 문자열·등급·베셀 부분군은 [제72장](ch072-transferring-a-bessel-period-through-a-theta-lift.md)에서 설명했다.
- 가우스 모멘트 $c_d=\sum_{v\in\mathbb Z[\mathrm i]}v^de^{-\pi|v|^2}$ ([제23장](../part4-sizes/ch023-definite-theta-lifts-and-norms.md)). $4\nmid d$이면 $c_d=0$ ([제71장](ch071-the-seesaw-identity.md)에서 이유를 보였다: $v\to\mathrm iv$ 대칭).
- 정부호 사슬과 쌍 텐서(pair tensor)는 [제71장](ch071-the-seesaw-identity.md) 정의 71.4.2, 변수 $\varrho=m/2-1$은 [제37장](../part6-data/ch037-the-data.md)에서 나온다. 리프트 $2i+1,2i+2$를 한 쌍(pair $i$)으로 묶는다 ($0\le i\le\varrho$).
- 에르미트 공간에서 "노름"은 $h(v,v)$, 즉 길이의 제곱이다. 허수 단위가 있어서 $|2+\mathrm i|^2=5$처럼 계산된다.

## 3. 상세

### 3.1. 마지막 쌍의 격자 모델 (73.1)

$a=8$, $j=4$, $X=\mathcal Oe_1$, $Y=I_2$, $X'=I_1$, $Y''=I_2$, $X''=I_3$로 둔다. [제71장](ch071-the-seesaw-identity.md)에서 얻은 합성은 (식 73.1.1)

$$\Theta^{(2)}P\varphi_4=\tfrac1{16}c_4^2\bigl(c_0c_8\,{e''_1}^8+70\,c_4^2\,{e''_1}^4{e''_2}^4+c_0c_8\,{e''_2}^8\bigr).$$

이를 "정부호 삼중 공간"의 말로 다시 쓰는 것이 목표다. 원문은 네 문제로 이를 확인한다.

- (원문 문제 73.1.1) $x=(x_1,x_2)\in\mathrm{Hom}(Y,X')$에서 $x_2(e_2)=ve'$이면 $x_2^\sharp(e')=\bar ve''_3$로 정의하고, $(x,w)\mapsto(x_1,w\oplus x_2^\sharp)$가 $\mathrm{Hom}(Y,X')\times\mathrm{Hom}(X',Y'')$에서 $\mathrm{Hom}(X,X')\times\mathrm{Hom}(X',X'')$로의 전단사이며 $h(x,x)+h(w,w)$를 보존한다. $e_2$ 쪽 성분을 $e''_3$ 방향으로 옮겨 "$Y$를 $X$와 한 줄로 나눈 것"을 "$X''=Y''\perp\mathcal Oe''_3$"로 재해석한 것이다.
- (원문 문제 73.1.2) $l\colon\mathrm{Sym}^{12}(X''_{\mathbb C})\to\mathrm{Sym}^8(Y''_{\mathbb C})$는 ${e''_3}^4$의 계수를 뽑아 $495$로 나눈 것이다. $l\bigl((we'+ue''_3)^{12}\bigr)=(we')^8u^4$.
- (원문 문제 73.1.3) $\vartheta_{12}=\sum_x(xe')^{12}e^{-\pi h(x,x)}$일 때 $l(\vartheta_{12})=c_4\bigl(c_0c_8{e''_1}^8+70c_4^2{e''_1}^4{e''_2}^4+c_0c_8{e''_2}^8\bigr)$ (원문은 기계로 수치 계산해 두 계수가 $24.7061\ldots$, $101.7310\ldots$임을 보였다).
- (원문 문제 73.1.4) $\psi=\tfrac14c_4e'^4$일 때 $\Theta^{(2)}P\varphi_4=\tfrac14\,l\bigl(\sum_x\mathrm{Sym}^{12}(x)(\psi e'^8)e^{-\pi h(x,x)}\bigr)$.

#### 3.1.1. 직접 해 보기: 숫자 495와 70

문제 73.1.2의 나눗셈 $495$는 이항계수다. $(we'+ue''_3)^{12}$의 전개에서 $u^4$ 항의 계수는 $\binom{12}{4}=495$. 그러니 ${e''_3}^4$ 계수를 뽑아 $495$로 나누면 $(we')^8u^4$만 남는다. 또 원문 문제 73.1.3의 $34650$은 다항계수 $\dfrac{12!}{4!\,4!\,4!}=\dfrac{479001600}{13824}=34650$이고, 이를 $495$로 나누면 $34650/495=70$이어서 식 (73.1.1)의 $70$이 나온다. 이렇게 보면 (73.1.1)의 가운데 항 $70\,c_4^2$은 "열둘을 4,4,4로 나누는 경우의 수" 때문이다. 마찬가지로 $495c_0c_4c_8$에서 $495/495=1$이 앞의 $c_0c_8$ 계수다 ($\tfrac{12!}{8!4!}=495$).

### 3.2. 단계 함수와 증명 속 마지막 쌍 (73.2)

**정의 73.2.1 (단계 함수)**. $\mathcal W^{\mathrm{tr}}_0=\mathcal W_{\lambda,\varphi}$ ($R_0(\mathbb A)$ 위)에서 시작해

$$\mathcal W_{j+1}(h)=\int_{[R_j]}\mathcal W^{\mathrm{tr}}_j(r)\,\mathrm{CT}_{\mathrm{st}_{j+1}}\bigl(\omega_{j+1}(r(g_j,y_j),h)\phi_{j+1}(\xi)\bigr)dr,$$

$\mathcal W^{\mathrm{tr}}_{j+1}(r)=\mathcal W_{j+1}(r(g_{j+1},y_{j+1}))$로 둔다. 곧 제72장의 "전달"을 단계마다 적용한 것이다.

**정의 73.2.2 (켤레형, 전치)**. 하위 사슬 형식의 형 커널을 복소켤레로 바꾼 것이 켤레형이고, 켤레형 $z$의 전치(transpose) $\Theta^\top_{\xi,j+1}z$는 커널 적분에 수준 지수 $[K^{Y\circ}_j:K^Y_j(\xi)]$를 곱한 것이다. (A)로 표시된 입력은 이 전치가 수반(adjoint)이라는 것, 켤레형이 자동 형식이며 급감소라는 것이다.

(원문 문제 73.2.3)은 제72장 정리를 적용해 $\int_{[R_j]}\mathcal W^{\mathrm{tr}}_j(r)(\Theta^\top z)(r(g_j,y_j))dr=[\,K^{Y\circ}_j:K^Y_j(\xi)\,]\int_{R_{j+1}(F)\backslash U(Y_{j+1})(\mathbb A)}\mathcal W_{j+1}z$를 보인다.

#### 3.2.1. 직접 해 보기: 법선 길이 1로 만들기 (원문 문제 73.2.4)

마지막 쌍에서 $f_{\mathrm{mid}}$의 노름은 $-N$이고 $\pi_N\bar\pi_N=N$이다. $\mathbb Q(\mathrm i)$의 에르미트 직선에서 노름 5인 기저 $e$를 생각하자. $2+\mathrm i$의 노름은 $|2+\mathrm i|^2=5$이므로

$$\bigl\|e/(2+\mathrm i)\bigr\|^2=\frac{5}{|2+\mathrm i|^2}=1.$$

같은 논법으로 $\|f_{\mathrm{mid}}/\pi_N\|^2=\|f_{\mathrm{mid}}\|^2/(\pi_N\bar\pi_N)=N/N$이므로, 노름 $N$의 벡터를 $\pi_N$로 나누면 노름 1이 된다 (원문의 설정에서는 $Y_{m-2}^-$ 안에서 부호가 반전된 노름 $N$이다). 이로써 $X_m=Y_m\perp E\,f_{\mathrm{mid}}/\pi_N$로 $Y_m$에 정부호 직선 하나를 붙인 정부호 공간 $X_m$이 만들어지고, $h\in U(Y_m)$는 $\mathrm{diag}(h,1)$로 작용한다.

#### 3.2.2. 마지막 쌍

마지막 쌍에서 세 문자열의 길이는 $1,0,0$이고, 이 쌍에서는 양의 차수 사상이 0이다(문제 73.2.5). 문자열 사상은 $0$이므로 $\mathrm{CT}_{\mathrm{st}}\phi=\theta(\phi)$가 되고 (73.2.1)

$$\mathcal W_m(h(g_m,y_m))=\iint\mathcal W^{\mathrm{tr}}_{m-2}(\gamma)\,\theta(\omega(\gamma,\gamma')\phi)\,\theta(\omega'(\gamma',h)\phi')\,d\gamma\,d\gamma'.$$

두 세타 함수의 곱을 "연접(join) $\boxtimes$"으로 하나의 세타로 바꾼다 ((B), 원문은 이 곱 공식을 [GL]에서 가져온 것으로 표시). $z_\theta\ne0$가 있어 $\theta(\phi\boxtimes\phi')=z_\theta\theta(\phi)\theta(\phi')$. (문제 73.2.6)은 두 커널이 $z_\theta^{-1}$를 곱한 정부호 삼중 위의 한 커널이 됨을 말한다.

### 3.3. 중간 쌍: 세 개의 문자열 (73.3)

중간 쌍(i < $\varrho$)에서는 문자열 길이가 $s+1,s,s-1$ ($s=2(\varrho-i)$)이다. **정의 73.3.1**은 쌓은(stacked) 문자열 사상 $A=\binom{\mathrm{st}_1^*}{\mathrm{st}_2}\colon V'\to V^-\oplus V''$를 정의한다.

핵심 계산은 (문제 73.3.4): $c_V=c_{V'}$이면 $\mathrm{st}_1\mathrm{st}_1^*=\mathrm{st}_2^*\mathrm{st}_2$이므로

$$A^*A=-\mathrm{st}_1\mathrm{st}_1^*+\mathrm{st}_2^*\mathrm{st}_2=0.$$

즉 $A$의 상(像)은 이 합공간의 **등방적**(isotropic) 부분공간이다. 그래서 $A$로 이동해도 하이젠베르크 연산자가 가법적으로 합쳐진다(문제 73.3.5).

원문은 구체적 예로 $E=\mathbb Q(\mathrm i)$, $N=5$, $J_V=\mathrm{antidiag}(1,-5,1)$, $J_{V'}=\mathrm{antidiag}(1,1)$, $J_{V''}=(-5)$를 준다 (문제 73.3.2~73.3.3).

#### 3.3.1. 직접 해 보기: 쌍곡평면 (원문 문제 73.3.8)

중간 쌍에서 등급 0 부분 공간에는 정부호 부분 $X^-\oplus X''_0$ 외에 쌍곡평면 하나가 더 붙는다. 이 평면은 $V^-$에서 노름 $N$인 $f_{\mathrm{mid}}$와 $V''$에서 노름 $-N$인 $f'_{\mathrm{mid}}$가 만든다. 두 벡터는 서로 직교하므로

$$\|f_{\mathrm{mid}}-f'_{\mathrm{mid}}\|^2=N+(-N)=0,\quad\|f_{\mathrm{mid}}+f'_{\mathrm{mid}}\|^2=0,$$

$$\langle f_{\mathrm{mid}}-f'_{\mathrm{mid}},\,f_{\mathrm{mid}}+f'_{\mathrm{mid}}\rangle=N-(-N)=2N.$$

그러므로 $(f_{\mathrm{mid}}-f'_{\mathrm{mid}})/2N$과 $f_{\mathrm{mid}}+f'_{\mathrm{mid}}$의 Gram 행렬은 $\bigl(\begin{smallmatrix}0&1\\1&0\end{smallmatrix}\bigr)$이다. $N=5$이면 원문의 $\tfrac1{10}(f-f')$이다. 노름이 0인 두 벡터 둘이 내적 1을 가지는 평면이 쌍곡평면이다. 직관: $x^2-y^2=(x-y)(x+y)$ 처럼 쓸 수 있는 부정부호 평면이다. $A$가 보내는 방향은 바로 이 평면의 등방선 $E(f_{\mathrm{mid}}+f'_{\mathrm{mid}})$이다.

#### 3.3.2. 두 주기 항등식

중간 쌍에서 단위 유니포텐트 군의 한 행(row)이 가법 준동형이며 유리점과 아델점 모두에서 전사라는 사실로 확률 하르 측도가 "아델 행 / 유리 행"의 확률측도로 밀려 간다 (원문은 [GL]을 인용). 이것이 영항 $\mathrm{zt}$를 평균으로 쓰게 해 준다. 결론은 (C), 식 (73.3.1)이다.

$$\int_{[R']}\!\int_{[R]}\mathcal W(r)\,\mathrm{CT}_{\mathrm{st}_1}(\omega(r,r')\phi)\,\mathrm{CT}_{\mathrm{st}_2}(\omega'(r',h)\phi')\,dr\,dr'=\frac{c_Rc_{R'}}{z_\theta}\int_{[U(X)]}\mathcal W(\gamma)\int_{[U(X')]}\theta\bigl(\omega^\triangle(\gamma,\gamma',\bar h)\mathrm{zt}\,\mathrm{Heis}(A)(\phi\boxtimes\phi')\bigr)d\gamma'd\gamma.$$

두 개의 베셀 주기가 정부호 군 위의 두 적분으로 바뀐다.

### 3.4. 쌍마다의 마무리 (73.4)

(D) 분리: 아르키메데스 부분은 실수 푸리에 벡터 $\mathbf u_i$, 유한 부분은 **평가된 쌍 텐서**

$$\phi^{\mathrm{ev}}_i(\xi,y)=\boxtimes^{-1}\mathrm{zt}_f\mathrm{Heis}_f(A_f)\bigl(\mathbf 1_{2i+1}(\xi)^y\boxtimes\mathbf 1_{2i+2}(\xi)^y\bigr)$$

로 인수분해된다 (정의 73.4.2). (E) 계수 공식: 정부호 삼중 위의 세타 적분은 연이은 두 정부호 리프트의 계수 $\mathrm{coeff}_{l''}\bigl(\sum\Theta^X_{\xi,2i+2}(v')\Theta^X_{\xi,2i+1}(v)\psi\bigr)(h)$와 같다. 원문은 다항식 푸리에 벡터가 두 번의 연속 축약(contraction)을 만든다는 격자 모델 예를 든다: 다항식 $z^4(w_1^4+2w_2^4)$는 $F\mapsto l(e_1^4)\bigl([{e''_1}^4]F+2[{e''_2}^4]F\bigr)$를 준다.

**정리 73.4.1 (두 번씩 올리기)**. $\lambda$와 아르키메데스 점 $g_k$를 고정하고 $0\le i\le\varrho$일 때, 선형형식 $l$이 있어서 모든 꼬임 지표 $\xi$, $\varphi\in S$, 유한 점 $y_k$, $h$에 대해

$$\mathcal W_{2i+2}\bigl(h(g_{2i+2},y_{2i+2})\bigr)=\mathrm{coeff}_l\Bigl(\Theta^X_\xi\bigl(\phi^{\mathrm{ev}}_i(\xi,y)\otimes\dots\otimes\phi^{\mathrm{ev}}_0(\xi,y)\bigr)\varphi\Bigr)(\bar h).$$

여기서 $\bar h=h$ ($i<\varrho$), 마지막에는 $\bar h=\mathrm{diag}(h,1)\in U(X_m)(\mathbb A)$. 증명은 문제 73.4.3(한 쌍)과 문제 73.4.1(쌍 사이의 연결)을 번갈아 반복하는 귀납이다. 매 쌍마다 정의역이 베셀 군 $R_{2i}$ 전체에서 정부호 부분군으로 줄어드는데, 문제 73.4.1이 "정부호 부분군 위의 값이 전체 베셀 군 위의 값을 결정한다"를 보장해서 귀납이 이어진다.

## 4. 직관과 비유

리프트 사슬을 계단 오르기라 하자. 제72장은 "한 계단 오를 때 짐(베셀 주기)을 옮기는 법"이었다. 이 장은 짐을 두 계단마다 한 번씩만 옮기면 그 사이에 짐이 "정부호 마당"에서 쉬게 된다는 것이다. 두 계단을 한꺼번에 오르는 구간에서는 두 문자열의 오르내림이 서로 정확히 상쇄되어($A^*A=0$), 남는 것은 쌍곡평면 하나뿐이다. 그래서 두 번에 한 번씩 부정부호의 소란을 잠재울 수 있다.

## 5. 증명 전체에서의 위치

- [제71장](ch071-the-seesaw-identity.md) 시소 항등식 증명의 두 번째 단계이다. 정의 73.2.1과 73.4.2, 정리 73.4.1이 이후 장에서 인용된다. 원문에 따르면 [제74장](ch074-lattices-cuts-and-the-ramified-forms.md)은 정의 73.2.1, 73.2.2, 73.4.2, 문제 73.2.3과 정리 73.4.1을 쓴다. [제75장](ch075-cuts-and-the-seesaw-tensor.md)도 단계 함수와 평가된 쌍 텐서를 쓰고, [제76장](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md)은 쌍 텐서를 전개한다.
- 정부호 사슬이 [제77장](ch077-divisibility-of-the-composite-lift.md)(나누어떨어짐)과 [제88장](../part8-theorem-a/ch088-the-size-of-the-composite-lift.md)(크기)로 이어지는 입구가 이곳이다.

## 6. 믿고 쓰는 것

원문이 "Read from the proof"로 명시한 입력은 다음 다섯 가지다. 이 시트는 이들을 증명하지 않고 Lean 증명 [GL]에서 읽어 온다.

- (A) 단계 함수의 등변성, 켤레형의 자동성·급감소, 전치의 수반 성질.
- (B) 연접의 곱 공식 $\theta(\phi\boxtimes\phi')=z_\theta\theta(\phi)\theta(\phi')$와 영항의 성질.
- (C) 두 주기 항등식 (73.3.1).
- (D) 실수 푸리에 벡터와 유한 텐서의 분리.
- (E) 계수 공식 (정부호 삼중 세타 적분 = 연이은 리프트의 계수).
- 그 밖에 등급 상수, 하이젠베르크 법칙, 유한 인수 항등식.

원문은 "What has been proved" 칸에서 위 항목들을 증명 없이 사용했다고 명시한다.

## 7. 여담

- 원문 Lean 쪽에서 정리 73.4.1은 `Data.exists_unfoldStage_eq_algFormCoeff`에 대응한다고 적는다.
- 격자 모델의 수 $34650$은 12개의 문자를 4개씩 세 묶음으로 나누는 가짓수로, 조합론 책에서 "다항계수"로 소개되는 값이다.[^1]

[^1]: 확인: $12!=479{,}001{,}600$, $4!^3=13{,}824$이고 $479001600/13824=34650$. 계산기를 두드려 보면 안다.
