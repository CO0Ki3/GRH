# 제15장. 초특이 소수에서의 불변 도함수

> 상위 문서: [GRH 워크북 해설](../README.md) · 제3부 비분해 소수에서의 나누어떨어짐
> 이전 장: [제14장. CM 행렬식 하나: 4를 법으로 한 메르텐스 정리](ch014-one-cm-determinant.md) · 다음 장: [제16장. 등방 평면](ch016-the-isotropic-plane.md)

| 원제 | The invariant derivation at a supersingular prime |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261124T214500--supersingular-theta-divisibility__workbook.html) |
| 체감 난이도 | ★★★★★ (p-진 계산과 연산자 합동식이 중심) |
| 증명에서의 역할 | 레무니스케이트 위 함수의 $n$번째 도함수가 $p^{E_p(n)}$으로 나누어떨어진다는 정리 15.4.1을 증명한다. |

## 1. 개요

이 장은 "세타 함수의 도함수가 비분해 소수 $p\equiv3\pmod4$에서 $p$로 잘 나누어떨어진다"는 증명 전체의 핵심 현상을, 한 변수에서 가장 깔끔한 모델인 **레무니스케이트**(lemniscate)로 정확히 증명한다. 결론(정리 15.4.1)은 $p\equiv3\pmod4$일 때 정칙 함수 $f$의 $n$계 불변 도함수가 $v_p\big((D^nf)(0)\big)\ge E_p(n)$을 만족한다는 것이다. 여기서 $E_p(n)=\sum_{i\text{ 홀수}}\lfloor n/p^i\rfloor$이다. 원문은 이 결과가 이후 제16·17·19장에서 쓰이며, 제13장의 합동식($D^p\equiv\lambda D$)도 여기서 증명된다고 표시한다. 또한 하나의 세타 함수 $F$ 자체는 이득이 없다는 것(14.5절)을 보여 다음 장(등방 평면)의 필요성을 만든다.

## 2. 배경 지식

### 2.1. 가우스 합과 세타 함수의 도함수

$\mathbb{Z}[i]$ 위에서 $e^{-\pi|\alpha|^2}$을 모두 더한 값이 세타 함수이고, 여기에 $(x_1+\zeta x_2)^a(x_1-\zeta x_2)^w$ 같은 다항식을 곱해 더한 것이 **모멘트** $m(a,w)$이다($\zeta=e^{2\pi i/8}$). 원문은 이들이 적절히 정규화하면 유리수가 되고, 비분해 소수 $p$로 얼마나 나누어떨어지는지가 질문이라고 한다.

### 2.2. 레무니스케이트 사인

**레무니스케이트 사인** $\operatorname{sl}$은 $\operatorname{sl}(0)=0$, $\operatorname{sl}'(0)=1$, $\operatorname{sl}'^2=1-\operatorname{sl}^4$를 만족하는 함수이다. 사인이 $\sin'^2=1-\sin^2$를 만족하는 것의 4제곱 버전이다.[^1] 곡선 $y^2=1-X^4$를 $E$로 두면 $u\mapsto(\operatorname{sl}u,\operatorname{sl}'u)$가 곡선을 매개하고 불변 미분 $du=dX/y$, 불변 도함수 $D=d/du=y\,d/dX$를 준다.

### 2.3. $p$진 값매김

$v_p(n)$은 $n$에 $p$가 몇 번 들어 있는지이다. $v_p(n!)=\sum_{i\ge1}\lfloor n/p^i\rfloor$(르장드르). 이 장의 $E_p(n)$은 같은 합에서 **홀수 $i$만** 더한 것이다. 비분해 소수의 높이가 2라서, 짝수 층이 사라진다는 직관이 있다.

## 3. 상세

### 3.1. 가우스 모멘트 (원문 15.1절)

$\wp=\operatorname{sl}^{-2}$(문제 15.1.1), $F:=\sigma^2\wp$로 둔다. $F$는 정함수이고 짝함수이며 $F(iu)=F(u)$, $F(u)=1+\tfrac16u^4+\tfrac{17}{2520}u^8+O(u^{12})$이다(문제 15.1.2). 문제 15.1.3은 $\sum_\alpha e^{-\pi|\alpha|^2+z\alpha}=\vartheta_0F\!\big(\frac{\varpi z}{2\pi}\big)$이라 하여 세타 합과 $F$를 연결한다. $\Theta(Z_1,Z_2)=F(Z_1)F(Z_2)$의 방향 도함수 $t(a,w)$는 유리수이고 $t(a,w)=0$ unless $a+5w\equiv0\pmod 8$(문제 15.1.4, 15.1.5)이다. 예: $t(3,1)=8$, $t(4,4)=448$, $t(8,0)=-576$.

원문은 $p=11$에서의 $v_{11}(t(a,w))$ 표를 제시하고 이 범위에서 $v_{11}=\max(\lfloor a/11\rfloor-w,0)$처럼 보인다고 관찰한다(두 번째 방향의 도함수 하나가 $11$ 하나를 먹는다). 반면 $t(8,0)=-576$은 7과 서로소이다. 이 장은 한 변수만 다루고, 등방 평면 장이 이 패턴의 하한을 $p\equiv3\pmod8$에서 증명한다.

### 3.2. 레무니스케이트와 형식군 (원문 15.2절)

**직접 계산: 사인의 급수 (원문 문제 15.2.1).** $\operatorname{sl}'^2=1-\operatorname{sl}^4$를 미분하면 $2\operatorname{sl}'\operatorname{sl}''=-4\operatorname{sl}^3\operatorname{sl}'$, 즉 $\operatorname{sl}''=-2\operatorname{sl}^3$이다. $\operatorname{sl}=u+au^5+\cdots$로 두면 좌변 $\operatorname{sl}''=20au^3+\cdots$, 우변 $-2u^3+\cdots$이므로 $a=-\tfrac1{10}$이다. 원문의 $\operatorname{sl}u=u-\tfrac1{10}u^5+\tfrac1{120}u^9-\cdots$와 일치한다.

덧셈 공식 $\operatorname{sl}(u+v)=\dfrac{\operatorname{sl}u\operatorname{sl}'v+\operatorname{sl}v\operatorname{sl}'u}{1+\operatorname{sl}^2u\operatorname{sl}^2v}$에서 형식군의 계수가 $\mathbb{Z}[\tfrac12]$에 있고 $\mathbb{Z}[\tfrac12,i]$에서 $X\mapsto iX$라는 자기준동형을 갖는다(문제 15.2.2). $D$는 $\mathbb{Z}[\tfrac12][[X]]$를 자기 자신으로 보낸다(15.2.3). $p\equiv3\pmod4$이면 $E$는 $y^2=x^3-x$와 동종이고 초특이이며 형식군의 높이가 2이다(원문은 [Si1]을 인용).

### 3.3. $D^p$ (원문 15.3절)

$p=3$인 가장 작은 경우를 직접 보자. $DX=y$이고 $y^2=1-X^4$를 $D$로 미분하면 $2yDy=-4X^3y$, 즉 $Dy=-2X^3$이므로

$$D^2X=-2X^3,\qquad D^3X=-6X^2y .$$

원점에서 $D^3X(0)=0$이고 이것은 $3$의 배수이다. 정리 15.4.1이 말하는 $p^{\lfloor n/p\rfloor}=3^1$과 합치한다. (원문이 이 세 식을 적어 놓았다.)

일반적으로 문제 15.3.1: $D^p$는 $\mathcal{O}/p$ 위 멱급수에서 **미분**(derivation)이다(라이프니츠 법칙에서 이항계수 $\binom pk$가 $p$의 배수로 사라짐). 문제 15.3.2: 형식군의 덧셈과 교환하는 연속 미분은 $(\delta X)(0)\,D$ 꼴이다. 따라서 $D^p\equiv\lambda_pD$, $\lambda_p\equiv(D^pX)(0)=p!\,[u^p]\operatorname{sl}u$. 문제 15.3.3: $p\equiv3\pmod4$이면 $\operatorname{sl}$의 지수가 $1\bmod4$뿐이라는 점(15.2.1)을 이용해 $\lambda_p\equiv0$, 즉 $D^p\mathcal{O}[[X]]\subseteq p\mathcal{O}[[X]]$. 문제 15.3.4는 두 변수로 확장하여 $(D_1^aD_2^wf)(0)\in p^{\lfloor a/p\rfloor}\mathcal{O}$이다.

$p\equiv1\pmod4$에서는 이득이 없다: $\lambda_p$가 단위이다. 예컨대 $(D^5X)(0)=-12$이다. 원문은 카츠의 일반화를 인용한다.

### 3.4. 더 높은 홀수 층 (원문 15.4절)

$p=3$에서 $(D^{29}X)(0)$은 정확히 $3^{10}$으로 나누어떨어지는데 $\lfloor29/3\rfloor=9$보다 1 크다. 이유는 $E_3(29)=\lfloor29/3\rfloor+\lfloor29/27\rfloor=9+1=10$이기 때문이다(홀수 지수 $i=1,3$). 정리 15.4.1의 증명 순서는 다음과 같다.

1. 로그 $\ell(X)=\int_0^X(1-v^4)^{-1/2}dv$의 계수: $[X^{4m+1}]\ell=\binom{2m}m/(4^m(4m+1))$이고 차수 $q=p^2$ 미만에서 $p$-정수(문제 15.4.1).
2. **직접 계산 ($p=3$, 문제 15.4.2).** $q=9=4m+1$에서 $m=2$이고 $[X^9]\ell=\binom42/(16\cdot9)=6/144=1/24$. 분모에 $3$이 들어가고 $3\cdot\frac1{24}=\frac18\equiv\frac12\equiv2\equiv-1\pmod 3$이다. 원문이 쓴 $[X^9]\ell=1/24$와 일치하고, 일반적으로 $p[X^q]\ell\equiv-1\pmod p$이다. 제13장 정리 13.3.1의 레무니스케이트 버전이다.
3. 이것으로 매개변수를 $T$로 바꾸면 $\ell=T-T^q/p+O(T^{q+1})$이고 역함수는 $g(z)=z+z^q/p+\cdots$. 번역 공식 $f(T\oplus g(z))=\sum_n(D^nf)(T)z^n/n!$(15.4.3)로부터 $D^p=p!\Delta_p$, $D^q=q!(\Delta_q+D/p)$이다.
4. $\varepsilon=q!/p^{p+1}$는 단위이고 $D^q=p^p\varepsilon H$, $H=D+p\Delta_q$(15.4.4). 가환 연산자 $A,B$가 $(A-B)V\subseteq pV$이면 $(A^p-B^p)V\subseteq p^2V$(15.4.5).
5. $e_j=E_p(p^j)$에 대해 귀납적으로 $D^{p^j}\equiv0\pmod{p^{e_j}}$, $H^{p^j}\equiv D^{p^j}\pmod{p^{e_j+1}}$(15.4.6)이고, $n$을 $p$진법으로 써서 정리 15.4.1을 얻는다(15.4.7).

이 계층 구조(층 $q=p^2$에서 $p^p$, 홀수 층에서만 이득)의 세부는 연산자 합동식이 전부라 이 해설에서는 구조만 소개한다. 원문은 $n=q$에서 짝수 층이 $\lfloor q/q\rfloor=1$을 더할 것이나 실제로는 다음 이득이 $p^3$에서 온다고 쓴다.

### 3.5. 하나의 세타 함수 (원문 15.5절)

$F$는 곡선 위의 함수가 아니다. 이득이 있을까? $p=3$에서 $v_3(F^{(k)}(0))$ ($k=4,8,\dots,60$)이 $0,0,1,1,2,2,4,4,4,4,4,5,5,7,7$로 $\lfloor k/3\rfloor$보다 훨씬 작다. 이유는 문제 15.5.1~15.5.3: $(\log F)''=2\operatorname{sl}^2$이고 $b_n=(D^nX^2)(0)$에 대해 $b_{p-1}$이 $p$-단위이므로(예: $p=3$에서 $b_2=2$) $F^{(p+1)}(0)\equiv2b_{p-1}\pmod p$. $p=3$이면 $F^{(4)}(0)=4$이다. 따라서 $F$는 $X$의 멱급수로서 $p$-정수 계수를 갖지 않는다. 15.5.5는 $v_p(F^{(k)}(0))\approx k/(p^2-1)$임을 보인다. 곡선 위의 함수가 $k/p$를 얻는 것과 크게 다르다. 원문은 다음 장에서 두 변수 곱 $\Theta=F(Z_1)F(Z_2)$를 특정 방향으로 제한하면 이 문제가 풀린다고 안내한다.

### 3.6. 연습과 되돌아보기

연습: $g=\exp(cu^{p+1}/p)$이면 $v_p(k!\,[u^k]g)=\frac{k}{p^2-1}+\frac{s_p(m)-s_p(k)}{p-1}$($k=(p+1)m$, $s_p$는 $p$진 자릿수합). 되돌아보기 문제 15.6.2는 왜 $v_p((p^2)!)=p+1$ 전체가 아니라 $p$만 얻는지 묻는다.

## 4. 직관과 비유

도함수는 "한 번 미분할 때마다 계수에 $1,2,3,\dots$이 곱해지는" 연산이다. 일반적으로는 $n!$이 쌓여 $p$가 $n/p+n/p^2+\cdots$번 들어가지만, 형식군의 높이가 2인 소수에서는 짝수 층이 상쇄되어 **홀수 층만** 남는다. 비유하면, 계단을 $p^i$칸마다 한 번씩 "보너스"를 받는 게임에서 짝수 번째 보너스만 취소된다.

## 5. 증명 전체에서의 위치

정리 15.4.1은 제13장, [제16장](ch016-the-isotropic-plane.md), [제17장](ch017-pairings-on-a-formal-group-of-height-two.md), 제19장(문제 19.5.1 등), 101장, S3장에서 쓰인다고 원문이 표시한다. 이는 증명 전체의 "나누어떨어짐" 입력(정리 C의 그람 행렬식 하한을 만드는 재료)이다. 문제 15.2.4와 15.3.x도 후속 장 일부에서 쓰인다.

## 6. 믿고 쓰는 것

- 실버만의 형식군·초특이 결과(높이 2, 동종 곡선).
- 루빈–테이트 형식 $\mathcal{O}$-모듈이라는 해석(여기서는 문제 15.2.4만 사용).
- 쿠머 정리, 윌슨 정리, 라그랑주 역함수 공식 등 고전 도구.
- 15.1절의 표는 계산 관찰이며 증명이 아니다(원문도 "seems"라고 한다).

## 7. 여담

- 레무니스케이트 호의 길이를 적분한 $\varpi=2\int_0^1(1-t^4)^{-1/2}dt$는 가우스가 사랑한 상수로 알려져 있다. 원문은 이를 격자 $\varpi\mathbb{Z}[i]$의 크기로 쓴다.
- 카츠의 논문(1981)이 일반 높이에 대한 유사한 합동식을 다룬다고 원문이 소개한다.

[^1]: $\sin$ 쪽은 $\sin'^2=1-\sin^2$이다. 지수를 2에서 4로 올렸을 뿐인데 주기가 둘(실수·허수 방향)로 늘고 곡선이 타원곡선이 된다.
