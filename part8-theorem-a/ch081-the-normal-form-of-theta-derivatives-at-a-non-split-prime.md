# 제81장. 비분해 소수에서 세타 도함수의 정규형

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제80장. 리프트 하나의 핵](ch080-the-kernel-of-one-lift.md) · 다음 장: [제82장. 틀과 결합: 모든 자리에서의 표준형](ch082-frames-and-couplings-the-normal-form-at-all-places.md)

| 원제 | The normal form of theta derivatives at a non-split prime |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T070800--the-normal-form-of-theta-derivatives-at-a-non-split-prime__workbook.html) |
| 체감 난이도 | ★★★★★ (타원함수와 $p$-진 해석이 섞인 대학원 수준. 소문제 몇 개는 계산으로 따라갈 수 있다) |
| 증명에서의 역할 | CM 곡선 하나에서 세타 함수 $\mathrm{th}$가 "$\widetilde W\cdot\exp(c\,\mathcal E)$" 꼴로 인수분해되고 지수부 $\mathcal E$가 $\bmod\ \pi_p$로 매우 규칙적인 꼴을 가진다는 것을 정리한다. 82장의 정규형의 재료 |

## 1. 개요

이 장은 이름 그대로 "곡선 하나"(One curve)에서 시작한다. 허수 이차체 $K=\mathbb{Q}(\sqrt{-d})$의 복소 곱셈(CM)을 갖는 격자 $\Lambda$의 세타 함수 $\mathrm{th}$를 정의하고, $K$에서 분해되지 않는 소수 $p$마다 $\mathrm{th}(\varpi z)$를 $\widetilde W(z)\exp(c_\varpi\mathcal E(z))$ 꼴로 쓴다(정리 81.1.1). 이때 $\mathcal E$는 $p$를 법으로 하면 프로베니우스 거듭제곱 $(z^{p^e}z)^{p^j}$들의 선형결합이라는 아주 단순한 꼴이 된다. 이것이 "정규형"이다. 82장은 이 정규형을 여러 자리·여러 곡선으로 확장하며, 결국 80장의 게이지 상계 $p^{-\mathcal D_j}$(나누어떨어짐)의 재료가 된다.

## 2. 배경 지식

### 2.1. 비분해 소수

소수 $p$가 $K$에서 **분해되지 않는다**(non-split)는 것은 $p$가 **불활성**(inert, 그대로 소수로 남음)이거나 **분기**(ramified, $p=d$)한다는 뜻이다. 이 증명에서 나누어떨어짐의 원천이 바로 이 소수들이다(공통 큰 그림 3번).

### 2.2. 베이어슈트라스 시그마·페 함수

원문은 격자 $\Lambda\subset\mathbb{C}$에 대해 홀함수 $\sigma_\Lambda$($\sigma_\Lambda'(0)=1$)와 $\wp_\Lambda$를 쓴다. 이 함수들은 11장에서 다룬다. 여기서 쓰는 사실은 $\sigma'/\sigma$를 미분하면 $-\wp$가 나온다는 것이다. 가볍게 말해 $\wp$는 "격자로 주기적인 이차 극을 가진 함수", $\sigma$는 "그것을 두 번 적분해 지수를 맞춘 함수"이다.

### 2.3. 프로베니우스 모듈로 $p$

$\mathbb{F}_p$ 계수 다항식에서는 $(a+b)^p=a^p+b^p$이다. 그래서 $(\sum z^{k})^p\equiv\sum z^{pk}\pmod p$가 성립한다. 이 장의 모듈로 $p$ 계산은 모두 이것에 기댄다.

## 3. 상세

### 3.1. 설정: 세타 함수와 $g$, $x$

$d\equiv7\pmod 8$인 소수, $K=\mathbb{Q}(\sqrt{-d})$, CM 격자 $\Lambda$(19.3절)를 잡는다. $\sigma_\Lambda$는 이동 법칙

$$\sigma_\Lambda(z+\omega)=\epsilon(\omega)\exp\bigl(H_\Lambda(\omega,z+\omega/2)\bigr)\sigma_\Lambda(z)\qquad(\omega\in\Lambda)$$

을 만족하고, 여기서 $H_\Lambda(w,z)=(\pi/A_\Lambda)\bar w z$이다. 그리고

$$\mathrm{th}(z):=\exp(-H_\Lambda(t,z))\frac{\sigma_\Lambda(z+t)}{\sigma_\Lambda(t)},\quad g:=-\log\mathrm{th},\quad x(z):=\wp_\Lambda(z+t)-\wp_\Lambda(t)$$

로 둔다($t$는 반주기). 반주기 이동 덕에 $\mathrm{th}$는 짝함수이다. 또 $g''=g''(0)+x$이다. 정수적 CM 모형에서 $a_1^2=12\wp_\Lambda(t)$이고, $x\in\mathcal O_{\mathbb C_p}[[y]]$이며 이 환은 $y'=1+3x^2-a_1y$ 아래 미분에 닫혀 있다. 입력으로 $\eta(\sqrt{-d})\,g''(0)\in\mathcal O_{\mathbb C_p}$를 [GL]에서 가져온다.

### 3.2. 문제 81.1.1: $x$의 미분 방정식 (직접 계산)

(i) 정규화 $g_2=12\wp_\Lambda(t)^2-4$ 아래에서 $x\equiv z^2\pmod{z^4}$이고

$$(x')^2=4x^3+a_1^2x^2+4x,\qquad x''=6x^2+a_1^2x+2.$$

원문은 힌트로 $\wp'^2=4\wp^3-g_2\wp-g_3$를 반주기에서 전개하라고 한다. 이 전개 자체는 11장의 일이므로 믿고, **둘째 식이 첫째 식에서 나옴**은 고등학생도 확인할 수 있다. 첫째 식을 $z$로 미분하면

$$2x'x''=(12x^2+2a_1^2x+4)\,x'$$

이고, $x'\ne0$인 곳에서 양변을 $2x'$로 나누면 $x''=6x^2+a_1^2x+2$가 된다. 또 $x(0)=0$이고 $x''(0)=2$(위 식에 $x=0$ 대입), $x$가 짝함수이므로 $x'(0)=0$ 에서 $x=z^2+O(z^4)$임이 따라 나온다.

(ii) 모든 정수 $j\ge0$에 대해 $\mathrm{th}^{(2j+1)}(0)=0$이고 $\eta(\sqrt{-d})^j\mathrm{th}^{(2j)}(0)\in\mathcal O_{\mathbb C_p}$이다. 홀수 계 도함수가 0인 것은 짝함수라서이고, 정수성은 $\exp(-g)$의 $2j$계 도함수에서 $g''(0)$ 인자의 개수를 세어 얻는다(원문 힌트).

### 3.3. 정리 81.1.1: 한 곡선의 인수분해

$p$가 비분해이고 $\pi_p=p$(불활성) 또는 $\pi_p=\pi_d:=\eta(\sqrt{-d})$(분기)라 하자. 이동 $I_p^\circ$는 불활성이면 양의 홀수 정수 전체, $p=d$이면 음 아닌 정수 전체이다. 척도 값매김은 $\rho(d,p)=1/(p-1)-\gamma_p$이다(78장).

**정리 81.1.1**: $\operatorname{val}\varpi=\rho(d,p)$인 $\varpi\in\mathbb C_p$, 정수적 급수 $\widetilde W,\mathcal E\in\mathcal O_{\mathbb C_p}[[z]]$($\mathcal E(0)=0$), 정수 계수 $\lambda_{ej}$가 존재하여 $c_\varpi:=\varpi^{p+1}/p$에 대해

$$\mathrm{th}(\varpi z)=\widetilde W(z)\exp\bigl(c_\varpi\mathcal E(z)\bigr),\qquad \mathcal E\equiv\sum_{e\in I_p^\circ}\sum_{j\ge0}\lambda_{ej}\,(z^{p^e}z)^{p^j}\pmod{\pi_p}.$$

또한 $\operatorname{val}\varpi'\ge\operatorname{val}\varpi$이면 $G(\varpi' z)$는 정수적이다. 이 정리의 증명은 [GL]과 Liu의 계산에서 가져온다("믿고 쓰는 것" 참조).

해석하면 이렇다. 세타 함수를 $p$-진으로 보면 "정수적인 부분 $\widetilde W$"와 "큰 지수의 지수함수 $\exp(c_\varpi\mathcal E)$"로 나뉘는데, 후자의 지수부가 $\bmod\ \pi_p$로 아주 규칙적인 $(z^{p^e}z)^{p^j}$ 꼴의 급수이다.

### 3.4. 문제 81.1.2: $y^{p+1}$ 합동식 (직접 계산)

불활성 소수에서 $y_\varpi:=\mathsf T(\varpi z)/\varpi$는 정수적이며 $y_\varpi\equiv\sum_{k\ge0}z^{p^{2k}}\pmod p$이다(원문). 이때

$$y_\varpi^{p+1}\equiv\sum_{\substack{e\ge1\\ e\text{ 홀수}}}\sum_{j\ge0}(z^{p^e}z)^{p^j}\pmod p,$$

그리고 서로 다른 $(e,j)$는 서로 다른 차수를 준다.

**증명.** $y_\varpi^{p+1}=y_\varpi^{p}\cdot y_\varpi$이고 프로베니우스에 의해 $y_\varpi^p\equiv\sum_k z^{p^{2k+1}}\pmod p$이다. 따라서

$$y_\varpi^{p+1}\equiv\sum_{k,l\ge0}z^{\,p^{2k+1}+p^{2l}}.$$

각 항의 차수는 "홀수 지수 거듭제곱 $p^a$"와 "짝수 지수 거듭제곱 $p^b$"의 합이고 $a\ne b$(홀짝이 다르므로)이다. 우변은 $(z^{p^e}z)^{p^j}=z^{p^{j+e}+p^j}$ 꼴이다. $j=\min(a,b)$, $e=|a-b|$로 놓으면 $e$는 홀수이고 $\ge1$이다. 거꾸로 $(e,j)$에서 $\{j,\,j+e\}$가 곧 두 지수이다. 따라서 대응이 일대일이다. 서로 다른 항의 차수가 다름은 $p$진법 전개에서 0이 아닌 두 자리가 $\{a,b\}$를 결정하기 때문이다(원문 힌트: "$p$진법의 0이 아닌 두 자리수에서 지수를 복원"). $\square$

작은 예로 $p=3$이면 $y_\varpi\equiv z+z^9+z^{81}+\cdots$이고 $y_\varpi^3\equiv z^3+z^{27}+\cdots$이다. 곱의 항 $z^{3+1}=z^4$는 $(e,j)=(1,0)$에서, $z^{9+3}=z^{12}$는 $(e,j)=(1,1)$에서($a=2$? 아니다. $a=3$은 $3^1$, $b=2$는 $3^2$이므로 $z^{3+9}$이며 $j=\min(1,2)=1$, $e=1$), $z^{27+1}$은 $a=3,b=0$이므로 $(e,j)=(3,0)$에서 나온다.

### 3.5. 문제 81.1.3: 점화식과 단위

불활성 소수에서 $h_j=[z^{p-1}]x^j$로 두면

$$(4j+6)h_{j+2}+(j+1)a_1^2h_{j+1}+(4j+2)h_j\equiv0\pmod p\quad(j\ge0).$$

특히 $[z^{p+1}]\mathcal E=-h_1/(p+1)$이 **단위**(unit)이고, 이를 81.1.2와 합치면 모든 홀수 $e$와 $j\ge0$에 대해 $\lambda_{ej}$를 그 단위로 고를 수 있다. 점화식은 $[z^{p-1}](x^jx')'$를 문제 81.1.1로 계산한 것이며, 이후는 잔여체에서 $h_0$과 $h_{(p-1)/2}$를 비교하는 대수이다(원문 힌트). 증명 세부는 원문을 참고. 여기서는 "$\mathcal E$의 첫 계수가 $p$로 나뉘지 않는다"는 결론만 기억하면 된다.

### 3.6. 문제 81.1.4: 미분에 닫힌 환

임의의 소수 $p$에 대해, $G(y(dz))$($G$ 정수적), $\mathrm{th}(dz)$, $g'(dz)$로 생성되는 $\mathbb C_p[[z]]$의 부분환은 미분에 닫혀 있고 상수항이 정수적이다. 힌트: $\mathrm{th}'=-g'\mathrm{th}$, $g''=g''(0)+x$, $d=-\eta(\sqrt{-d})^2$를 쓴다. 이 환이 닫혀 있어야 제트(도함수)의 정수성을 계속 따질 수 있다.

## 4. 직관과 비유

세타 함수를 $p$-진 현미경으로 보면, 겉으로는 복잡한 함수이지만 "정수적인 몸통"과 "$p$-진 단위 계수로 규칙적으로 반복되는 지수 부분"으로 나뉜다. 지수 부분은 DNA처럼 $z^{p^e}z$를 $p^j$제곱한 막대들로만 이루어진다. 도함수를 취하면 이 막대들이 $p$로 나뉘는 이유(나누어떨어짐)가 눈에 보인다.

## 5. 증명 전체에서의 위치

- 정리 81.1.1은 17장과 82장(문제 82.5.1)에서 쓰인다고 원문이 밝힌다. 문제 81.1.4는 82장에서 쓰인다.
- 80장의 입력 (IV)(정규형, 정리 82.4.1)는 이 장의 한 곡선 결과를 여러 자리로 확장한 것이다. 80장에서 나온 결론 [정리 80.1.5](ch080-the-kernel-of-one-lift.md)가 바로 이 정규형에서 $p^{-\mathcal D_j}$를 얻는다.
- 다음은 [제82장](ch082-frames-and-couplings-the-normal-form-at-all-places.md)에서 모든 자리로의 확장이다.

## 6. 믿고 쓰는 것

- $\eta(\sqrt{-d})\,g''(0)\in\mathcal O_{\mathbb C_p}$는 [GL]에서 가져온 입력.
- 정리 81.1.1(한 곡선 인수분해)과 스케일 매개변수 상계는 [GL]에서 가져온다. 불활성의 경우 $\mathcal E=-c_\varpi^{-1}g_\flat(\varpi z)$와 $\mathcal E\equiv\lambda_{10}y_\varpi^{p+1}\pmod p$도 [GL]에서 온다.
- 첫 계수(선두 계수)는 Liu의 계산 [Liu]을 쓴다.
- Lean: 정리는 `CMLattice.exists_exponent_tsum`.

## 7. 여담

- 원문은 고전적 베이어슈트라스 시그마 법칙도 같은 부호와 준주기 사상을 쓴다고 밝힌다(문제 11.1.4).
- 이 장은 단 하나의 절(§81.1)로만 이루어진 짧은 장이다.[^1]

[^1]: 분량은 짧지만 담긴 내용은 17장과 82장을 잇는 허리 역할이다.
