# 제23장. 정부호 세타 리프트와 그 노름

> 상위 문서: [GRH 워크북 해설](../README.md) · 제4부 크기·주기·개수
> 이전 장: [제22장. 가장 작은 경우의 지겔–베유 공식](ch022-siegel-weil-in-the-smallest-case.md) · 다음 장: [제24장. 헤케 작용소와 세타 리프트](ch024-hecke-operators-and-theta-lifts.md)

| 원제 | Definite theta lifts and their norms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T002100--definite-theta-lifts-and-norms__workbook.html) |
| 체감 난이도 | ★★★☆☆ (정의와 가장 작은 계산은 따라올 만하지만 일반론은 어렵다) |
| 증명에서의 역할 | "세타 리프트"가 정확히 무엇인지 정의하고, 가장 작은 리프트의 크기가 $a!\,(2\pi)^{-a}$ 정도임을 보인다. 체인(연쇄)의 행렬식을 곱셈으로 다루는 모형도 준다 |

## 1. 개요

증명의 중심 대상은 **세타 리프트**(theta lift)이다. 이 장은 그것을 정부호(definite) 유니터리 군, 곧 클래스 집합이 유한한 경우에 가장 구체적으로 정의한다. 이때 리프트는 그냥 **유한 행렬**이고, 그 성분은 격자 위의 가우스 합이다. 원문은 (1) 리프트의 핵(kernel)과 성질, (2) $\mathrm{U}(1)\to\mathrm{U}(1)$, $\mathrm{U}(1)\to\mathrm{U}(2)$인 가장 작은 예의 계산, (3) 그 연산자 노름이 대략 $a!\,(2\pi)^{-a}$ 이하라는 결과(정리 23.3.1), (4) 시소(seesaw) 항등식, (5) 리프트를 $m$번 이은 체인의 행렬식 곱셈 법칙을 다룬다.

왜 필요한가. 증명은 $m\approx\sqrt{x}$번 연쇄한 리프트들의 그람 행렬식을 크기로 위에서 막는다. 크기가 $a!(2\pi)^{-a}$ 꼴로 자라는 것, 체인의 행렬식이 각 단계 행렬식의 곱이라는 것이 이 장에서 나오는 기본 뼈대이다.

## 2. 배경 지식

### 2.1. 가우스 정수와 에르미트 격자

$\mathcal{O}=\mathbb{Z}[\mathrm{i}]=\{a+b\mathrm{i}: a,b\in\mathbb{Z}\}$는 **가우스 정수**이다. 복소평면 위의 정사각 격자점이고, 단위원(곱셈으로 가역인 수)은 $\pm1,\pm\mathrm{i}$ 네 개로 $\mu_4$이다. $\mathcal{O}^n$ 위에 $h(x,y)=\sum x_i\bar y_i$ 같은 에르미트 내적을 주면 **에르미트 격자**가 되고, 표준형을 $I_n$이라 쓴다. 이런 격자들의 동형류 집합이 [제21장](ch021-definite-theta-lifts.md)의 클래스 집합 $\mathrm{Cl}_n$이다.

### 2.2. "형식"이란

랭크 $n$ 클래스 집합 위의 **형식**(form)은, 클래스마다 벡터 하나를 대응시키되 자기동형군 $\Gamma_L$의 작용에 대해 불변인 것을 말한다. 여기서 벡터는 가중치 $\lambda$에 해당하는 표현 $V_\lambda(L)$의 원소이다. 가장 간단한 $\lambda=(a)$에서는 $V_{(a)}(L)=\mathrm{Sym}^a(L_\mathbb{C})$, 곧 $a$차 동차 다항식이다. 클래스가 하나뿐인 경우($n=1,2$이면 $\mathrm{Cl}_n=\{I_n\}$) 형식은 한 벡터와 같다.

### 2.3. 가우스 적분의 비유

정규분포 $e^{-\pi|z|^2}$ 종 모양 곡선으로 격자점들을 "흐리게" 센다고 생각하면 된다. 원점 가까이의 점은 크게, 먼 점은 거의 0으로 센다. 이렇게 하면 무한합이 수렴한다.

## 3. 상세

### 3.1. 세타 핵과 리프트의 정의 (23.1절)

두 유니모듈러 에르미트 격자 $L$ (랭크 $n$), $L'$ (랭크 $n'$)에 대해 모든 $\mathcal{O}$-선형 사상 $x:L\to L'$ 위로 합한다.

$$\vartheta_\lambda(L,L')=\sum_{x\in\mathrm{Hom}_\mathcal{O}(L,L')}\mathbb{S}_\lambda(x)\,e^{-\pi h(x,x)}:\ V_\lambda(L)\to V_\lambda(L')$$

여기서 $h(x,y)=\mathrm{tr}(y^*x)$이고 $\mathbb{S}_\lambda$는 가중치 $\lambda$의 표현이다. 리프트는 소스 클래스에 대한 가중합이다(식 23.1.1).

$$(\Theta_\lambda\varphi)(L')=\sum_{L\in\mathrm{Cl}_n}\frac1{|\Gamma_L|}\,\vartheta_\lambda(L,L')\,\varphi(L)$$

즉 "소스 격자에서 목표 격자로 가는 모든 사상을 가우스 가중치로 더한 행렬"이다. 알아 둘 성질들은 다음과 같다.

- (문제 23.1.1) $L,L'$가 유니모듈러이면 $\mathrm{Hom}(L,L')$도 랭크 $nn'$의 유니모듈러 에르미트 격자이다. 그래서 핵 $\Theta_{L,L'}$는 랭크 $nn'$ 격자의 세타 함수이다.
- (문제 23.1.3) 각 성분은 세타 함수를 미분해서 0에서 계산한 값 $P(\partial)\Theta(0)$이고 $P$의 계수는 유리수이다. 또 $4\nmid|\lambda|$이면 $\vartheta_\lambda=0$이다. (힌트: $x$를 $\mathrm{i}x$로 바꾼다. $\mathrm{i}^{|\lambda|}\neq1$이면 합이 자기 자신의 $\mathrm{i}^{|\lambda|}$배이므로 0이다.)
- (문제 23.1.4) 자기동형 $\gamma\in\Gamma_L$, $\gamma'\in\Gamma_{L'}$에 대해 $\vartheta$가 불변이므로 (23.1.1)은 정말로 목표 클래스 집합 위의 형식이다.
- (문제 23.1.5) 반대 방향 리프트 $\Theta'$는 $\Theta$의 **수반**(adjoint)이다. 이것이 노름 계산의 열쇠이다. $\|\Theta\varphi\|^2=\langle\Theta'\Theta\varphi,\varphi\rangle$이기 때문이다.

### 3.2. 가장 작은 예 (23.2절)

$\mathrm{Cl}_1=\mathrm{Cl}_2=\{I_n\}$이므로 리프트는 한 블록이다. 모든 것이 **가우스 모멘트**

$$c_a:=\sum_{\alpha\in\mathcal{O}}\alpha^a e^{-\pi|\alpha|^2}\qquad(a\ge0)$$

로 표현된다.

**(원문 문제 23.2.1) $4\nmid a$이면 $c_a=0$.** $\alpha\mapsto\mathrm{i}\alpha$는 격자를 자기 자신으로 보내고 $|\alpha|$를 안 바꾸지만 $\alpha^a$에는 $\mathrm{i}^a$가 곱해진다. 그래서 $c_a=\mathrm{i}^ac_a$이고, $\mathrm{i}^a\neq1$이면 $c_a=0$이다. 한 줄로 끝난다. 또 $c_a=\vartheta_0(\varpi/2\pi)^aF^{(a)}(0)$이며 $F^{(a)}(0)$은 유리수이다. 여기서 $\varpi,\vartheta_0,F$는 제15장에 나오는 격자 $\mathbb{Z}[\mathrm{i}]$의 렘니스케이트 상수, 세타 값, $F=\sigma^2\wp$이다. 문제 23.2.2가 $a=0,4,8,12,16$에서 $F^{(a)}(0)=1,\,4,\,272,\,-7104,\,3203328$을 준다.

**(문제 23.2.3) $n=n'=1$이면 $\Theta_{(a)}$는 $c_a/4$배.** $\Gamma_{I_1}=\mu_4$의 크기는 4이다. 사상 $x\in\mathrm{Hom}(I_1,I_1)=\mathcal{O}$는 그냥 가우스 정수 $\alpha$이고 $\mathrm{Sym}^a(\alpha)$는 $\alpha^a$배 곱셈이므로 식 (23.1.1)에서

$$\Theta_{(a)}\varphi=\frac14\sum_\alpha\alpha^ae^{-\pi|\alpha|^2}\varphi=\frac{c_a}{4}\varphi .$$

**(문제 23.2.4) $\mathrm{U}(1)\to\mathrm{U}(2)$.** 열 $x=(x_1,x_2)\in\mathcal{O}^2$이고 $\mathrm{Sym}^a(x)$는 $1$을 $(x_1e_1+x_2e_2)^a$로 보낸다. 이항정리로 전개하면 합이 두 좌표로 분리되어

$$(\Theta_{(a)}\varphi)(I_2)=\frac{\varphi(I_1)}4\sum_j\binom aj c_jc_{a-j}\,e_1^je_2^{a-j}.$$

**직접 확인 ($a=8$).** $c_0=\vartheta_0$, $c_4=\vartheta_0(\varpi/2\pi)^4\cdot4$, $c_8=\vartheta_0(\varpi/2\pi)^8\cdot272$이고 $c_j=0$ ($j=1,2,3,5,6,7$)이므로 $j=0,4,8$만 남는다. 계수는

- $e_1^8$ : $\tfrac14\cdot1\cdot c_0c_8=\tfrac14\cdot272\,\vartheta_0^2(\varpi/2\pi)^8=68\,\vartheta_0^2(\varpi/2\pi)^8$
- $e_1^4e_2^4$ : $\tfrac14\cdot70\cdot c_4^2=\tfrac14\cdot70\cdot16\,\vartheta_0^2(\varpi/2\pi)^8=280\,\vartheta_0^2(\varpi/2\pi)^8$

이를 $4\vartheta_0^2(\varpi/2\pi)^8$로 묶으면 $17,\ 70$이 된다. 원문의 $4\varphi(I_1)\vartheta_0^2(\varpi/2\pi)^8(17e_1^8+70e_1^4e_2^4+17e_2^8)$과 일치한다.

**(문제 23.2.6) 크기.** $|c_a|\le\sum_\alpha|\alpha|^ae^{-\pi|\alpha|^2}$이고 $f(z)=|z|^ae^{-\pi|z|^2}$는 $|z|^2=a/2\pi$에서 최대이다. 최댓값은 $(a/2\pi)^{a/2}e^{-a/2}$이므로 제곱하면 $(a/2\pi)^ae^{-a}$, 곧

$$\log c_a^2\le a\log a-a(1+\log2\pi)+O(\log a).$$

원문은 이것이 수치적으로 거의 등호이고, 정말로 점근적으로 날카로운지는 모른다고 밝히며, 그것이 필요하지도 않다고 한다. 이어서 $\varpi^2/2\pi=\Omega/4$와 제11장의 정리 11.3.1을 결합해 $F^{(a)}(0)$의 크기 한계(23.2.1)를 얻는다. 여기서 오일러 상수 $\gamma$와 $L'(1,\chi)/L(1,\chi)$가 선형항에 들어온다.

### 3.3. 가우스 노름과 리프트의 노름 (23.3절)

**파르크(Fock) 공간** $\mathcal{F}_m$: 노름 $\|f\|^2=\pi^{-m}\int|f|^2e^{-|z|^2}dA$를 가진 정칙 함수 공간이다. 단항식은 직교하고 $\|z^\nu\|^2=\nu!$이다 ($m=1$이면 $\|z^a\|^2=a!$). 이것이 "팩토리얼이 나오는 이유"이다.

**(문제 23.3.2) $\mathrm{U}(1)\to\mathrm{U}(2)$ 리프트의 노름.**

$$\frac{\|\Theta_{(a)}\varphi\|^2}{\|\varphi\|^2}=\frac1{128}\sum_{x,y\in\mathcal{O}^2}h(x,y)^ae^{-\pi(|x|^2+|y|^2)}=\frac1{128}\sum_j\binom ajc_j^2c_{a-j}^2.$$

$a=4$이면 $j=0,4$만 살아 $c_0^2c_4^2+c_4^2c_0^2=2\vartheta_0^2\cdot16\vartheta_0^2(\varpi/2\pi)^8=32\vartheta_0^4(\varpi/2\pi)^8$이고, $128$로 나누면 $\tfrac14\vartheta_0^4(\varpi/2\pi)^8$이다. 원문과 일치한다. 가운데 식은 이중화 방법, 즉 리프트 노름을 쌍 $(x,y)$ 위의 합으로 쓰는 랠리스 내적 공식의 가장 작은 경우이다.

**정리 23.3.1.** $n'=1$이면 $\|\Theta_{(a)}\|^2=c_a^2/16$이고 $n'=2$이면 위의 합이며, 둘 다

$$\log\|\Theta_{(a)}\|^2\le a\log a-a(1+\log2\pi)+O(\log a).$$

즉 리프트 노름의 제곱은 (거의) $a!\,(2\pi)^{-a}$ 이하이다. 스털링 공식으로 $a!\approx a^ae^{-a}$이고 $\binom aj j!(a-j)!=a!$을 쓰면 나온다. 이것이 체인에서 **비용**이 얼마나 되는가의 척도다.

원문은 또 $c_a^2/16$이 헥케 지표 $\upsilon_n((\alpha))=\alpha^n$의 $L$-값에 유리수와 $\vartheta_0^2(2\pi)^{-2a}$를 곱한 것임을 보인다(문제 23.3.4, $\kappa_4=2100$, $\kappa_8=22992840000$). 즉 가장 작은 리프트의 노름 제곱은 $L$-값이다. 유리수 인자 $\kappa_a$의 정체는 원문도 이 문제에서 설명하지 않는다고 적는다.

### 3.4. 시소 (23.4절)

**시소**(seesaw)는 한 주기(period)를 두 방식으로 계산하는 요령이다. 큰 군으로 올려서 부분군으로 제한하거나, 제한한 뒤 작은 군 사이에서 올린다. 격자 모형에서는 $L'=L_1\perp L_2$로 쪼개면 핵이 곱으로 인수분해된다(문제 23.4.1).

$$\Theta_{L,L_1\perp L_2}(Z_1,Z_2)=\Theta_{L,L_1}(Z_1)\,\Theta_{L,L_2}(Z_2).$$

문제 23.4.2는 $I_2=Y\perp\mathcal{O}z$로 쪼개어 $P(\Theta_{(a)}\varphi,\xi)=\langle\varphi,(\Theta_{(j)}\xi)(I_1)\theta_z\rangle$를 보이며, 양변이 $\varphi(I_1)\overline{\xi(I_1)}c_jc_{a-j}/16$이다. 문제 23.4.3은 $(a,j)=(8,4)$에서 $c_4c_4/16=\vartheta_0^2(\varpi/2\pi)^8$임을 확인시킨다. 실제로 $c_4^2=16\vartheta_0^2(\varpi/2\pi)^8$이다. 원문은 증명에서 같은 항등식이 $m$번 연쇄에서 성립한다고(정리 71.4.1) 예고한다.

### 3.5. 체인 (23.5절)

**(문제 23.5.1)** 두 리프트의 합성은 핵 $K(L,L'')=\sum_{L'}|\Gamma_{L'}|^{-1}\vartheta(L',L'')\vartheta(L,L')$를 가진 같은 꼴의 리프트이다. 식 (23.1.1)을 자기 자신에 대입하면 된다.

**(문제 23.5.2~23.5.3) 분모 문제.** 표준 격자의 핵 성분은 모두 $\vartheta_0^{nn'}(\varpi/2\pi)^a\mathbb{Q}$에 있다. 합성하면 유리수들의 곱이 되는데, 분모를 지우는 데 필요한 정수 $D_j$를 곱하면 최종 값이 환 $S$에 남는다는 일반 보조정리(23.5.3)가 있다. 이 "나누어떨어짐" 계산이 제26장 이후의 주제이다.

**(문제 23.5.4) 체인의 행렬식.** 같은 차원의 내적 공간 사이의 선형 사상 $u_j$들을 합성하면 $u=u_m\circ\cdots\circ u_1$이고

$$\det(u^*u)=\prod_{j=1}^m\det(u_j^*u_j).$$

이유: 정규직교 기저에서 $\det(u^*u)=|\det u|^2$이고 행렬식은 곱셈적이다. $4\mid a$이면 $\mathcal{A}_{(a)}(1)$이 직선이므로, $m$번 리프트 체인의 값은 $(c_a^2/16)^m$이다 (23.2.3에서 각 단계가 $c_a/4$배).

**(문제 23.5.5)** 매개변수 $\omega$에 대해 $\langle u x,uy\rangle=a(\omega)\langle Sx,y\rangle$이면 $\det(u^*u)=a(\omega)^{\dim H}\det S$이다. 따라서 트위스트에 무관한 상수 $c$는 $\omega$ 값의 **비**를 취하면 사라진다. 원문은 이것이 정리 90.3.1에서 "자명한 트위스트에서의 값으로 나누어" 공통 상수를 지우는 방식이라고 설명한다.

원문은 체인 일반에서는 클래스 집합이 커지고(21.2절), 노름은 랠리스 내적 공식(정리 91.2.1)에서 나오며, 상수는 정확할 필요가 없다고(시소 상수 하나로 모든 트위스트가 해결, 정리 71.4.1) 덧붙인다.

### 3.6. 돌아보기 (23.6절)

복습 문제 23.6.1은 "$\mathcal{A}_{(a)}(1)\to\mathcal{A}_{(a)}(2)$ 리프트의 구성과 노름이 $a!(2\pi)^{-a}\times$(고정된 $a$의 거듭제곱) 이하임의 증명 개요"이고, 23.6.2는 유니모듈러가 아닌 격자에서 수반이 쌍대 격자로 가는 것을 묻는다.

## 4. 직관과 비유

리프트는 "두 도시 사이의 모든 길을 가우스 모양으로 가중해서 합친 환승표"이다. 길이 길수록(격자점이 멀수록) 가중치가 급격히 줄어든다. $a$가 커지면 $x^a$가 큰 점이 중요해지고, 그 균형점이 $|x|^2=a/2\pi$이다. 이 점에서의 크기가 $a!\,(2\pi)^{-a}$이다. 체인은 이 환승을 $m$번 이어 타는 것이라서 비용은 곱해진다.

## 5. 증명 전체에서의 위치

- 정리 23.3.1은 [제97장](../part9-theorem-c/ch097-compressions-and-false-lifts.md)에서 쓰인다.
- 문제 23.2.1, 23.2.3, 23.2.4, 23.4.2는 [제71장](../part8-theorem-a/ch071-the-seesaw-identity.md), [제73장](../part8-theorem-a/ch073-two-lifts-at-a-time.md), [제98장](../part9-theorem-c/ch098-the-comparison-operator.md)에서 쓰이고, 23.3.2와 23.5.1은 [제90장](../part9-theorem-c/ch090-the-determinant-of-a-chain.md), [제91장](../part9-theorem-c/ch091-the-norm-of-one-lift.md)에서 쓰인다. 23.3.3~23.3.4는 [제100장](../part9-theorem-c/ch100-hecke-values-as-norms-of-lifts.md)에서 쓰인다.
- 체인의 행렬식은 [제41장](../part6-data/ch041-theta-lifts-and-the-target-lattice.md)에서 정의되고, 정리 A(크기 상한)와 정리 C(하한)에 모두 관여한다.
- 나누어떨어짐 쪽은 [제26장](ch026-divisibility-along-the-chain.md)에서 이어진다.

## 6. 믿고 쓰는 것

- 제11, 15장의 결과(예: $c_a$의 $\varpi,\vartheta_0,F^{(a)}(0)$ 표현, 정리 11.3.1)와 스털링 공식을 가져온다.
- 랠리스 내적 공식과 지겔–베유 항등식은 [제22장](ch022-siegel-weil-in-the-smallest-case.md)에서 설명한 입력이다.
- 원문은 Lean 증명에서 `New.LValueData.inner_trivialLift_self_eq_L`가 문제 23.3.4의 노름 공식에 해당한다고 적는다.

## 7. 여담

- 가우스 정수 $\mathbb{Z}[\mathrm{i}]$의 단위원이 네 개라서 모든 것이 "4의 배수"에서만 0이 아니다. 군의 크기 $|\Gamma_{I_1}|=4$가 계수 $1/4$로 나타난다.
- 원문은 $a=40,80,\dots,240$에서 수치로 크기 부등식을 점검했다고 적는다. 부등식 좌변과 우변의 차이가 $1.7$에서 $4.8$ 사이이다.
