# 제78장. 개수 세기: 합동, 방향, 팩토리얼

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제77장. 합성 리프트의 나누어떨어짐](ch077-divisibility-of-the-composite-lift.md) · 다음 장: [제79장. 작은 비분해 소수에서의 리프트 하나](ch079-one-lift-at-a-small-non-split-prime.md)

| 원제 | The count: congruences, directions and factorials |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050100--the-count-congruences-directions-and-factorials__workbook.html) |
| 체감 난이도 | ★★★★☆ (팩토리얼의 $p$진 값 계산은 고교 수준으로 가능. 일반 정리는 대학원 수준) |
| 증명에서의 역할 | 세타 함수의 도함수(제트)의 $p$진 값을 아래에서 막는 "개수 세기"(정리 17.5.1의 확장, 정리 78.3.3). 제80장의 한 리프트 한계와 예외적 소수의 처리에 쓰인다 |

## 1. 개요

세타 함수를 테일러 전개했을 때 어떤 계수들의 $p$진 값이 얼마나 큰지를 아래에서 막는 것이 이 장의 주제다. 계수는 **팩토리얼**에서 나오는 $p$진 값(르장드르 공식)과, **결합**(coupling) $\Gamma_e=z_1^{p^e}z_2+z_2^{p^e}z_1$ 꼴의 지수에서 나오는 분모 $p$에서 오는 손실의 차이로 결정된다. 원문의 표현: "신용(credit)은 팩토리얼에서 오고, 차변(debit)은 결합에서 온다."

[제17장](../part3-divisibility/ch017-pairings-on-a-formal-group-of-height-two.md)의 정리 17.5.1(개수의 한계)은 이미 있다. 이 장은 두 가지를 더한다. 첫째, 2개 자리·1행의 장난감 모델에서 증명 전체를 손으로 따라간다(78.1). 둘째, 예외적 소수에서 높이 1 열을 제거(erase)하고 그 쌍(pairing)의 값을 $p$의 거듭제곱으로 지불하는 **전하**(charge) 버전(정리 78.3.3)을 증명 없이 [GL]에서 가져온다.

## 2. 배경 지식

### 2.1. 르장드르 공식

$n!$의 $p$진 값은 $\mathrm{val}_p(n!)=\dfrac{n-s_p(n)}{p-1}$이다. 여기서 $s_p(n)$은 $n$을 $p$진법으로 쓴 자릿수의 합이다. 예: $p=3$, $n=27=1000_3$이므로 $s_3(27)=1$, $\mathrm{val}_3(27!)=(27-1)/2=13$. 직접 세면 $27!$에 3의 배수는 9개($9$), 9의 배수는 3개, 27의 배수는 1개이므로 $9+3+1=13$이고 공식과 일치한다. 이 공식이 이 장의 모든 "신용"의 근원이다.

### 2.2. 제트(jet)

멱급수 $G(z)=\sum c_\nu z^\nu$의 단항식 $z^\nu$를 따른 **제트**는 $(\partial^\nu G)(0)=\nu!\,c_\nu$이다. 계수 $c_\nu$가 정수적이어도 $\nu!$ 덕분에 제트는 $p$로 많이 나누어진다. 이것이 정부호 세타 도함수의 "나누어떨어짐"의 출처다([제15장](../part3-divisibility/ch015-supersingular-theta-divisibility.md) 이후).

### 2.3. 기호

$d\equiv7\pmod8$ 소수, $K=\mathbb Q(\sqrt{-d})$, $\chi_K(p)\ne1$인 소수 $p$. $c_p=\tfrac12$ ($p=d$) 또는 $1$. $I_p$는 $p=d$이거나 ($\chi_K(p)=-1$이고 $e$ 홀수)인 $e\ge1$. $\rho(d,p)=c_p/(p^2-1)$ (비분해) 또는 $c_p/(p-1)$ ($p=d$). $\gamma_p=c_p\sum_{e\in I_p}p^{-e}$.

## 3. 상세

### 3.1. 두 자리, 한 행 (78.1)

**장난감 모델**: 두 자리 $1,2$와 변수 $z_1,z_2$, 각 자리의 짝은 다른 자리다. 결합은 $\Gamma_e=z_1^{p^e}z_2+z_2^{p^e}z_1$. 급수 $F$가 **정규형**(normal form)을 갖는다는 것은

$$F(\varpi z_1,\varpi z_2)=W(z_1,z_2)\exp\Bigl(\frac{\varpi^{p+1}}p\,\mathcal E(z_1,z_2)\Bigr)$$

이고 $W$는 정수적, $\mathcal E$는 $\Gamma_e^{p^j}$들의 정수 계수 합이라는 뜻이다. $\varpi$는 $\mathrm{val}\,\varpi=\rho(d,p)$.

#### 3.1.1. 직접 해 보기 1: $\gamma_3=3/8$ (원문 문제 78.1.1)

비분해 소수에서 $I_p$는 홀수들의 집합이므로 $\gamma_p=\sum_{e\ \mathrm{odd}}p^{-e}=p^{-1}+p^{-3}+\cdots=\dfrac{p^{-1}}{1-p^{-2}}=\dfrac p{p^2-1}$. $p=3$이면 $3/8$ (원문의 "Check: $\gamma_3=3/8$"). 또 $\rho(d,p)=1/(p^2-1)$이므로 $\gamma_p+\rho=\dfrac{p+1}{p^2-1}=\dfrac1{p-1}$. 이 항등식이 "스케일 $\varpi$를 택해 지수의 계수를 값 $1/(p-1)$ 이상으로 만든다"의 계산이다.

#### 3.1.2. 직접 해 보기 2: 제트의 값 (원문 문제 78.1.2)

$p=3$, $F_0=\exp\bigl((z_1^3z_2+z_1z_2^3)/3\bigr)$. 정규형은 $W=1$, $\mathcal E=\Gamma_1$로 성립한다. 제트 $(a,w)=(3k,k)$에서는 단항식 $z_1^{3k}z_2^k$ 계수에 $(3k)!\,k!$를 곱하는데, 이 단항식은 $(z_1^3z_2/3)^k/k!$ 항에서만 나오므로 (다른 항 $z_1z_2^3$이 섞이면 지수가 맞지 않는다) 제트는 $(3k)!\,k!\cdot\dfrac1{3^kk!}=\dfrac{(3k)!}{3^k}$이다.

- $k=1$: $6/3=2$, 3진 값 0.
- $k=2$: $720/9=80$, 3진 값 0.
- $k=3$: $362880/27=13440=3\times4480$, 3진 값 1 ($4480$의 자릿수합 16은 3의 배수가 아님).

원문의 "$2,80,13440$, 값 $0,0,1$"과 일치한다. $k$가 커질수록 팩토리얼이 이기므로 값이 올라간다.

#### 3.1.3. 신용: 팩토리얼 (원문 문제 78.1.3~78.1.4)

$\nu_1+\cdots+\nu_q=n$일 때

$$\mathrm{val}(\nu!)\ge\frac n{p-1}-q\bigl(1+\lfloor\log_pn\rfloor\bigr).$$

이유: 르장드르 공식에서 $\sum_i\mathrm{val}(\nu_i!)=\dfrac{n-\sum s_p(\nu_i)}{p-1}$이고 $s_p(\nu_i)\le(p-1)(1+\lfloor\log_pn\rfloor)$ (자릿수가 많아야 $1+\lfloor\log_pn\rfloor$개이고 각 자리가 최대 $p-1$)이다. 원문의 점검: $p=3$, $\nu=(27,1)$, $n=28$, $q=2$, 우변 $14-8=6$이고 좌변 $13$이니 성립한다 (원문은 "$13\ge14-8$"로 쓴다). 문제 78.1.4: 차수 $n$ 계수가 정수적인 $G$와 정수 계수 동차 다항식 $Q$에 대해 $\mathrm{val}\bigl((Q(\partial)G)(0)\bigr)$가 같은 하한을 갖는다.

#### 3.1.4. 차변: 결합과 방향 (원문 문제 78.1.5~78.1.7)

스케일된 급수를 정수적으로 만들려면 $\exp(H)$가 $H(0)=0$이고 계수의 값이 $\ge1/(p-1)$일 때 정수적이라는 사실(문제 17.3.3)을 쓴다. 변수에 정수 방향 $y_1,y_2$를 곱해 $G(u_1,u_2)=F(\varpi y_1u_1,\varpi y_2u_2)$로 치환하면 제트가 $\varpi^{a+w}y_1^ay_2^w$배가 된다 (문제 78.1.5). $y_1^{p^e}y_2\equiv y_2^{p^e}y_1\equiv0\pmod p$이면 차수 $n$ 이하 계수가 정수적이다 (문제 78.1.6). 이 합동을 만족하는 방향의 비용(문제 78.1.7)은 $a\,\mathrm{val}\,y_1+w\,\mathrm{val}\,y_2$이고, 후보 $(1,p)$는 $w$, $(p,1)$은 $a$, $(p^{1/p^e},p^{1/p^e})$는 $(a+w)/p^e$이며, 이 중 쓸 만한 정수 쌍의 비용은

$$\min\bigl(a/p^e,\ w\bigr)+\min\bigl(w/p^e,\ a\bigr).$$

원문의 점검: $p=3$, $(a,w)=(27,1)$에서 $e=1$이면 $\min(9,1)+\min(\tfrac13,27)=1+\tfrac13=\tfrac43$, $e=3$이면 $\min(1,1)+\min(\tfrac1{27},27)=1+\tfrac1{27}=\tfrac{28}{27}$. 원문의 $4/3$, $28/27$과 일치한다.

#### 3.1.5. 결과 (원문 문제 78.1.8~78.1.9)

신용에서 차변을 빼면 정규형 $F$에 대해

$$\mathrm{val}\bigl((\partial_1^a\partial_2^wF)(0)\bigr)\ge\gamma_p(a+w)-\!\!\sum_{e\in I_p,\,p^e\le a+w}\!\!\Bigl[\min\Bigl(\tfrac a{p^e},w\Bigr)+\min\Bigl(\tfrac w{p^e},a\Bigr)\Bigr]-2\bigl(1+\lfloor\log_p(a+w)\rfloor\bigr).$$

이 우변은 $\mathcal D(a,w)-2(1+\log_p(a+w))$ 이상이다. 여기서

$$\mathcal D(a,w)=\sum_{e\in I_p}\Bigl[\Bigl(\tfrac a{p^e}-w\Bigr)_++\Bigl(\tfrac w{p^e}-a\Bigr)_+\Bigr]$$

는 "예측된 나누어떨어짐"이다 ([제17장](../part3-divisibility/ch017-pairings-on-a-formal-group-of-height-two.md) 문제 17.5.3). 점검: $p=3$에서 $\mathcal D(27,1)=(9-1)+(1-1)+\ldots=8$ (홀수 $e$: $e=1$에서 $9-1=8$, $e=3$에서 $1-1=0$, $w/p^e-a$ 항은 모두 음수), $\mathcal D(54,2)=16$, $\mathcal D(243,1)=88$ (원문). 오차 $2(1+\log_p(a+w))$는 상자 수에 대해 로그적으로만 커진다. 원문 문제 78.1.10은 $F_1=F_0/(1-z_1)$이 정규형을 가지며 $(\partial_1^a\partial_2F_1)(0)=a!/3$이고 $a=27$에서 값 12, $a=243$에서 120으로 모두 $\mathcal D$를 넘는다고 확인한다.

### 3.2. 도형, 방향, 비용 (78.2)

일반 설정은 [제17장](../part3-divisibility/ch017-pairings-on-a-formal-group-of-height-two.md) 17.5와 같다. **도형**(diagram) $\beta\colon\Phi\times\{1,2,\ldots\}\to\mathbb N$는 "자리 $\tau$에서 높이 $h$인 열의 개수"를 센다 (정의 78.2.1). $|\beta|$는 상자 수. **정의 78.2.2**: 지움 $\beta\smallsetminus\Phi'$은 $\tau\in\Phi'$에서 높이 1 열을 0으로 만든 것. **정의 78.2.3**: 예측 나누어떨어짐 $\mathcal D(\beta)$은 장난감 공식의 일반화로 자리·짝·높이별 항의 합이며 $p=d$일 때는 반쪽 합이 추가된다.

문제 78.2.1: 정수 벡터에 대해 $\det g\mid\varpi'$인 행렬 $g$가 있어 $gv$의 모든 성분이 $\varpi'$로 나누어진다 (예: $\mathbb Z_3$에서 $v=(1,2)^t$, $\varpi'=3$이면 $gv=(3,0)^t$, $\det g=3$). 이 "동시 소거"로 방향을 바꾸는 행렬 $g_{\tau h}$를 구성한다.

문제 78.2.3: $c_p\sum_{e\in I_p^\circ}\sum_\tau\mathrm{ded}_{e,\tau}(\beta)=\gamma_p|\beta|-\mathcal D(\beta)$. 즉 결합 때문에 발생한 총 차변이 곧 신용 $\gamma_p|\beta|$에서 예측 $\mathcal D$를 뺀 것이다. 이를 모으면 정리 17.5.1의 도형 판이 된다.

### 3.3. 전하 (78.3)

예외적 소수 $p<x_1$에서는 $e=1$의 충돌이 $\Phi_a$의 모든 자리에서 일어나 총 손실이 허용치를 넘는다 ([제77장](ch077-divisibility-of-the-composite-lift.md) 문제 77.2.6). 해법은 높이 1 열을 일부 자리 집합 $\Phi'$에서 예측에서 빼고, 그 쌍의 비용을 행 위의 $p$ 인수로 지불하는 것이다.

**정의 78.3.1**. 도형 $\beta$와 $\Phi'\subseteq\Phi$에 대한 **전하**는 $\mathfrak c(\tau,h,i)\in\mathbb N$인데, 모든 $e,\tau,h,i$에 대해 ($\tau'=[-p^e]\tau$) "$\beta(\tau,1)\ne0$이고 $\beta(\tau',h)\ne0$이며 $\tau\in\Phi'$ 또는 ($h=1$이고 $\tau'\in\Phi'$)이면 $\mathfrak c(\tau,1,i)+\mathfrak c(\tau',h,i)>0$"을 만족한다. 이 쌍들을 **면제**(exempt)라 부른다.

#### 3.3.1. 직접 해 보기: 장난감 모델의 전하 (원문 문제 78.3.1(i))

두 자리 모델에서 $y_1=1$, $y_2=p$를 택하면 문제 78.1.6의 합동이 $e$마다 성립한다. 두 조건 $y_1^{p^e}y_2=p\equiv0$, $y_2^{p^e}y_1=p^{p^e}\equiv0\pmod p$. 비용은 $a\,\mathrm{val}\,y_1+w\,\mathrm{val}\,y_2=w$. 그러므로 문제 78.1.3~78.1.6에서

$$\mathrm{val}\bigl((\partial_1^a\partial_2^wF)(0)\bigr)\ge\gamma_p(a+w)-w-2\bigl(1+\lfloor\log_p(a+w)\rfloor\bigr).$$

(ii)는 빈 행을 하나 두고 자리 1을 지우며 $\mathfrak c(2,1,i)=1$을 택하면 같은 값이 나온다고 한다. 즉 "높이 1 열을 지우고 한 행에 인수 $p$를 두면 해당 쌍의 값을 $w$만큼 지불한다".

**명제 78.3.2** (원문은 [GL]을 인용): 전하가 있으면 방향 변환 $g_{\tau h}$를 골라 면제가 아닌 쌍들에 합동 $\pi_p\mid\sum_l(y'_{\tau hk,l})^{p^e}y'_{\tau'h'k',l}$을 만들 수 있고, 행렬식의 비용은 지운 도형 $\beta\smallsetminus\Phi'$ 의 $\mathrm{ded}$ 합으로 한정된다. 그리고 치환 $z_{\tau il}=\varpi\sum p^{\mathfrak c(\tau,h,i)}u_{\tau hk i}y'_{\tau hk,l}$이 면제된 쌍을 지불하고 승수에 $p^{\sum_{\text{boxes}}\mathfrak c}$를 곱한다.

**정리 78.3.3**. 정규형 $F$, 도형 $\beta$, $\Phi'$, 전하 $\mathfrak c$에 대해 모든 채우기 $\mathbf i$와 정수 방향 $y$에서

$$\mathrm{val}\bigl((P_y(\partial)F)(0)\bigr)+\sum_{\text{boxes}}\mathfrak c\ \ge\ \mathcal D(\beta\smallsetminus\Phi')+\gamma_p\bigl(|\beta|-|\beta\smallsetminus\Phi'|\bigr)-fn^3\bigl(1+\log_p\max(|\beta|,1)\bigr).$$

$\Phi'=\varnothing$, $\mathfrak c=0$이면 정리 17.5.1이다. 오차는 고정된 $f,n,p$에서 상자 수에 대해 로그적으로만 커진다. 이 정리는 원문이 "[GL]에서 가져온 것(read from the proof)"으로 명시하며, "어떤 급수가 정규형을 갖는지는 별개의 명제"라고 덧붙인다.

원문 문제 78.3.2는 기계로 확인한 구체 값($q_0=18480$, $d=138599$, $p=13$, $f=\varphi(4490640)=933120$)에서 $F=(z/\varpi)^A$ ($A=13^{12}$)로 한계가 만족됨을 보인다. 이 해설에서는 이 큰 수 계산을 재확인하지 않았다.

## 4. 직관과 비유

장부에 두 열이 있다. 대변(신용)은 "팩토리얼이 만들어 내는 $p$진 가치", 차변은 "정수성을 맞추기 위해 변수들을 $p$로 눌러야 하는 비용"이다. 결합 $\Gamma_e$는 서로 다른 두 자리의 변수가 섞이는 곳인데, 섞임을 수용하려면 한쪽 변수를 $p^{1/p^e}$ 정도 눌러야 하고 이 비용이 $\min(a/p^e,w)+\min(w/p^e,a)$다. 대변에서 차변을 빼고 남은 것이 "예측된 나누어떨어짐 $\mathcal D$"이고, 오차는 로그 크기의 거스름돈이다. 예외적 소수에서는 대출(전하)을 받아 일부 열의 차변을 다른 장부(행 위의 $p$ 인수)로 넘긴다.

## 5. 증명 전체에서의 위치

- 한 리프트의 한계 정리 80.1.5가 정리 17.5.1을 써서 제트를 막는다 ([제80장](ch080-the-kernel-of-one-lift.md)). [제79장](ch079-one-lift-at-a-small-non-split-prime.md)이 이 한계와 이득의 비교를 담당한다 (정리 79.3.1).
- 예외적 소수 $p<x_1$의 정리 77.4 추정은 높이 1 열을 지우고 전하를 쓰는 이 장의 정리 78.3.3 판을 쓴다 ([제83장](ch083-exceptional-primes-a-full-mark.md) 문제 83.5.1에서 인용).
- 최종적으로 [제77장](ch077-divisibility-of-the-composite-lift.md)의 정리 77.6.2의 입력 (iii)에 쓰인다.

## 6. 믿고 쓰는 것

- 정리 78.3.3과 명제 78.3.2의 방향 구성: 원문이 [GL]에서 "가져온다(take from [GL])"고 명시한다.
- 급수가 정규형을 갖는가는 별개의 명제이다 (제80장 이후에서 확인).
- 방향 구성의 행렬식 한계(문제 78.2.2의 두 번째 부분)는 [GL]의 방향 구성을 쓴다.

## 7. 여담

- 원문 Lean 쪽 이름은 정리 78.3.3이 `New.Parameters.norm_jet_minorProd_le_of_charges`이고, 높이 1 열 지우기는 `eraseHeightOne`이다.
- 르장드르 공식의 이름은 1808년의 아드리앵마리 르장드르에서 온다. 이 공식의 간단한 정수 판(자릿수합)이 이 장의 모든 신용의 근원이라는 것이 인상적이다. 체비쇼프가 쓴 $\binom{2n}n$ 의 소인수 분해([제5장](../part2-method/ch005-slope-method.md))도 같은 공식을 쓴다.
