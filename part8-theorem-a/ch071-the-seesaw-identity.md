# 제71장. 시소 항등식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제70장. 좋은 부분과 분기 형식](ch070-the-good-part-and-the-ramified-forms.md) · 다음 장: [제72장. 세타 리프트를 통한 베셀 주기의 전달](ch072-transferring-a-bessel-period-through-a-theta-lift.md)

| 원제 | The seesaw identity |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030400--the-seesaw-identity__workbook.html) |
| 체감 난이도 | ★★★★★ (정리 자체는 대학원 수준. 도입부의 작은 예제만 고등학생이 따라올 수 있다) |
| 증명에서의 역할 | 부정부호 사슬 위의 리프트를 정부호 사슬 위의 리프트(크기·나누어떨어짐을 계산할 수 있는 쪽)로 갈아타게 해 주는 다리 |

## 1. 개요

정리 A(짧은 형식)는 "푸앵카레 사상으로 보낸 정규화된 이동 형식 $A_s$를 사슬 $Y_0\to\cdots\to Y_m$을 따라 올린 것의 크기가 작다"는 내용이다. 그런데 이 사슬은 첫 공간이 **부정부호**(indefinite)라서 크기와 나누어떨어짐을 직접 계산하기 어렵다. 반면 **정부호**(definite) 사슬 $X_0\to\cdots\to X_m$ 위의 리프트는 커널이 CM 세타 함수의 도함수이므로 크기도 나누어떨어짐도 계산할 수 있다.

이 장은 두 사슬을 이어 주는 **시소 항등식**(seesaw identity, 정리 71.4.1)을 정식화한다. 원문의 서술에 따르면, 분기 형식 $\varphi\in S_{\mathrm{ram}}$의 푸앵카레 상(像)을 부정부호 사슬로 올린 것은, 0이 아닌 스칼라 $c$ 곱하기 "정부호 리프트들의 합성을 $Y_m$에 제한한 것"과 같다. 이 때문에 이후 77장(나누어떨어짐)과 88장(크기)의 계산이 정리 A에 쓰일 수 있다.

이 장의 앞부분(71.1~71.3)은 가장 작은 경우의 손계산 예제이고, 71.4에서 일반 정의와 정리가 나오며, 증명은 72~76장에서 네 단계로 나뉘어 진행된다. 장 자체가 "정의의 더미 + 증명 개요"라서 본 해설은 큰 그림과 예제 중심으로 쓴다.

## 2. 배경 지식

### 2.1. 정부호와 부정부호

이차형식 $Q(x)$가 영벡터가 아닌 모든 $x$에서 양수이면 **정부호**, 부호가 섞이면 **부정부호**라 한다. 예컨대 $x^2+y^2$은 정부호이고 $x^2-y^2$은 부정부호다. 정부호 격자 위의 자기형식은 "유한 집합 위의 함수"에 가까워서 다루기 쉽다. 유한 개의 격자점 합이라서 크기를 직접 잴 수 있기 때문이다. 부정부호 쪽은 무한군이 관여해서 훨씬 까다롭다.

### 2.2. 시소 항등식이란

**시소**(seesaw)는 두 쌍의 군이 서로 맞물리는 구조에서, 한 쪽에서 세타 리프트한 뒤 제한하는 것과 다른 쪽에서 제한한 뒤 리프트하는 것을 맞바꾸는 일반 원리다.[^1] 여기서는 "부정부호 사슬의 리프트 + 베셀 주기" 대신 "정부호 사슬의 리프트 + 제한"을 쓸 수 있게 해 준다. 이 원리의 일반론은 대학원 교과서 수준이므로, 이 해설에서는 원문이 주장하는 결과만 소개한다.

### 2.3. 이전 장과의 관계

기본 틀은 [제21장](../part4-sizes/ch021-definite-theta-lifts.md), [제23장](../part4-sizes/ch023-definite-theta-lifts-and-norms.md)의 정부호 격자 $I_n$ 위 리프트, [제43장](../part7-theorem-b/ch043-bessel-poincare-series-and-their-gram-operators.md)의 푸앵카레 사상 $\mathcal P$, 그리고 [제37장](../part6-data/ch037-the-data.md)~[제41장](../part6-data/ch041-theta-lifts-and-the-target-lattice.md)의 데이터와 공간들이다. 이 장은 그 정의를 대량으로 끌어다 쓴다.

## 3. 상세

### 3.1. 정부호 격자 사이의 푸앵카레 사상 (71.1)

$\mathcal O=\mathbb Z[\mathrm i]$ 위에서 $X=\mathcal O e_1$(계수 1), $Y=I_2=X\perp\mathcal O e_2$(계수 2)로 둔다. 무게 $(a)$의 형식은 $\mathrm{Sym}^a(\mathbb C^n)$의 $\Gamma_{I_n}$-고정 벡터 하나와 같다(원문이 [문제 21.1.4]를 인용). 4의 배수인 $0\le j\le a$에 대해 $\varphi_j$를 값이 $e_1^j$인 형식이라 하고

$$P\varphi:=\sum_{\gamma\in\Gamma_Y/\Gamma_{e_2}}\gamma\bigl(\varphi\,e_2^{a-j}\bigr)$$

로 정의한다. $\varphi$에 $e_2$를 $a-j$번 곱해 "무게를 맞춘" 다음 군으로 평균(합)을 내는 것이다. 원문은 $\langle\psi,P\varphi\rangle$이 $X$를 따라 적분한 주기라는 것과 $P\varphi_j=4\bigl(e_1^j e_2^{a-j}+e_1^{a-j}e_2^{j}\bigr)$임을 알려 준다.

### 3.2. 리프트 한 번 (71.2)

$Y$에서 $L'=I_{n'}$($n'\in\{1,2\}$)로 한 번 올리면 놀랍도록 깔끔한 분해가 나온다.

- (원문 문제 71.2.1) $\mathrm{Sym}^a(x)(\varphi e_2^{a-j})=(\mathrm{Sym}^j(x_1)\varphi)\,x_2^{a-j}$. 곱은 대칭대수에서 취하므로 $x$를 각 성분에 따로 적용하면 된다.
- (원문 문제 71.2.2) $\Theta_{(a)}(P\varphi)=(\Theta_{(j)}\varphi)\cdot\mathrm{th}_{L'}$. 여기서

$$\mathrm{th}_{L'}=\sum_{v\in L'}v^{a-j}e^{-\pi h(v,v)}.$$

즉 $e_1$ 쪽에서는 보통의 리프트가, $e_2$ 쪽에서는 "격자점 합"(세타 함수) 하나가 곱해진다.

#### 3.2.1. 직접 해 보기: $L'=I_1$일 때 $\mathrm{th}$ 구하기 (원문 문제 71.2.3의 일부)

$L'=I_1=\mathbb Z[\mathrm i]e'_1$이면 $v=\alpha e'_1$($\alpha\in\mathbb Z[\mathrm i]$)이고 $h(v,v)=|\alpha|^2$이므로

$$\mathrm{th}_{I_1}=\sum_{\alpha\in\mathbb Z[\mathrm i]}\alpha^{a-j}e^{-\pi|\alpha|^2}\,{e'_1}^{a-j}=c_{a-j}\,{e'_1}^{a-j}.$$

여기서 $c_d=\sum_{\alpha}\alpha^d e^{-\pi|\alpha|^2}$는 가우스 **모멘트**다. 원문은 이를 이용해 $\Theta_{(a)}(P\varphi_j)=\tfrac14 c_jc_{a-j}\,{e'_1}^a$라고 적는다.

한 가지 덤: $c_k=0$이 $4\nmid k$일 때 성립한다. 격자 합에서 $\alpha\mapsto\mathrm i\alpha$로 치환해도 $|\alpha|$는 같고 $\alpha^k$는 $\mathrm i^k$배가 되므로 $c_k=\mathrm i^kc_k$. $\mathrm i^k\ne1$이면 $c_k=0$이다. 그래서 $j$를 4의 배수로 한정한 것이다(원문 힌트도 "$c_k=0$ for $4\nmid k$"라 한다).

#### 3.2.2. 원문이 보여 주는 구체 값

$L'=I_2$, $a=8$, $j=4$일 때 원문은 다음을 준다.

$$\Theta_{(8)}(P\varphi_4)=\tfrac14c_0^2c_4^2\bigl({e'_1}^8+2{e'_1}^4{e'_2}^4+{e'_2}^8\bigr)=\tfrac14c_0^2c_4^2\,({e'_1}^4+{e'_2}^4)^2.$$

(괄호가 완전제곱이라는 것은 위 식에서 바로 읽힌다.) 또 (원문 문제 71.2.4)는 리프트의 수반(adjoint)이 $\langle\Theta'_{(a)}\psi,P\varphi\rangle=\langle\psi,(\Theta_{(j)}\varphi)\mathrm{th}_{L'}\rangle$임을 말한다. 72장에서 주기를 한 칸씩 옮길 때 이 식이 모델이 된다.

### 3.3. 사슬, 가중합, 진공의 이동 (71.3)

리프트를 두 번 이은 합성 $\Theta^{(2)}$의 경우 (원문 문제 71.3.1)은

$$\Theta^{(2)}P\varphi_4=\tfrac1{16}c_4^2\bigl(c_0c_8\,{e'_1}^8+70\,c_4^2\,{e'_1}^4{e'_2}^4+c_0c_8\,{e'_2}^8\bigr)$$

라고 한다. 사슬의 데이터는 리프트마다 한 칸씩 갖는 **텐서**를 이루고, 시소가 만들어 내는 것은 그중 특정한 텐서다.

#### 3.3.1. 직접 해 보기: 유한 모델의 가중합 (원문 문제 71.3.2)

증명에서는 유한 변수를 "수준(level)의 잉여류"의 유한 집합, 즉 **컷**(cut)에서 역수 중복도를 가중치로 하여 합한다. 유한 모델은 이렇다. 유한군 $G_0$가 유한집합 $\mathcal X$에 작용하고, 부분집합 $\mathrm{Cut}$이 모든 궤도를 지난다. $\mathrm{mult}(y):=|\{\gamma\in G_0:\gamma^{-1}y\in\mathrm{Cut}\}|$로 두면

$$\sum_{y\in\mathcal X}f(y)=\sum_{\gamma\in G_0}\sum_{c\in\mathrm{Cut}}\frac{f(\gamma c)}{\mathrm{mult}(\gamma c)}.$$

원문의 구체 예 $G_0=(\mathbb Z/5)^\times$, $\mathcal X=\mathbb Z/5$, $\mathrm{Cut}=\{0,1,2\}$, $f=1$을 직접 계산해 보자.

- $y=0$: 모든 $\gamma$에 대해 $\gamma^{-1}\cdot0=0\in\mathrm{Cut}$이므로 $\mathrm{mult}(0)=4$.
- $y=1$: $\gamma^{-1}\in\{1,2\}$일 때만 $\gamma^{-1}\cdot1\in\mathrm{Cut}$이므로 $\mathrm{mult}(1)=2$. $y=2$도 ($\gamma^{-1}\cdot2\in\{1,2\}$인 $\gamma^{-1}$이 두 개) $\mathrm{mult}=2$. 원문이 말한 대로 중복도는 $4,2,2$다.
- 오른쪽 합: 각 $\gamma$에 대해 $\gamma c$는 $c=0,1,2$에 대해 $0,\gamma,2\gamma$이다. $y=3,4$도 마찬가지로 중복도가 2이므로 $\gamma$ 하나당 합은 $\tfrac14+\tfrac12+\tfrac12=\tfrac54$. $\gamma$가 4개이므로 합은 $4\cdot\tfrac54=5=|\mathbb Z/5|$.

왼쪽도 $\sum_y1=5$이므로 두 쪽이 같다. 요점: 궤도를 대표하는 점을 중복도로 나눠 가중하면 전체 합을 정확히 되살린다.

#### 3.3.2. 격자의 지시함수 (원문 문제 71.3.3)

국소 모델에서 진공(vacuum)은 격자 $\Lambda_0\subset\mathbb Q_p^n$의 지시함수 $\mathbf 1_{\Lambda_0}$이고, 기본 이동 연산은 평행이동 $f(v)\mapsto f(v-x)$와 덧셈 지표 곱하기다. $\Lambda\subset\Lambda_0$, $[\Lambda_0:\Lambda]=p^e$이면

$$\mathbf 1_{\Lambda_0}=\sum_{x\in\Lambda_0/\Lambda}\mathbf 1_{x+\Lambda},\qquad \mathbf 1_\Lambda=p^{-e}\sum_\chi\chi\,\mathbf 1_{\Lambda_0}.$$

첫 식은 "큰 격자를 작은 격자의 잉여류로 쪼갠 것", 둘째 식은 지표의 직교성이다. 결과적으로 $\Lambda_0$와 가환(commensurable)한 모든 격자의 지시함수는 $\mathbb Z[1/p]$ 계수의 이동·지표곱 조합이다. 76장에서 이것이 "이동된 진공들의 유한 합"으로 전개하는 근거가 된다.

### 3.4. 시소 항등식 (71.4)

다음은 정의들이다. 모두 대학원 수준의 객체이므로 역할만 요약한다.

- **정의 71.4.1(아랫 사슬)**. 부정부호 공간 $Y_0=X_0\perp S_0$에서 시작해 정부호 $Y_m$에서 끝나는 리프트 사슬 $\Theta_{\xi}=\Theta_{\xi,m}\cdots\Theta_{\xi,1}$. 각 단계는 특정 데이터를 가진 세타 리프트에 지수 $[K^{Y\circ}_{j-1}:K^Y_{j-1}(\xi)]$를 곱한 것이다.
- **정의 71.4.2(정부호 사슬)**. $X_0\to X_1\to\cdots\to X_m$. 단계마다 쓰는 유한 데이터는 "정수적 진공을 하이젠베르크 연산자로 이동한 것" $v_j(\mathfrak t)$이다. 커널은 CM 세타 함수의 슈어 제트(Schur jet)로 쓰인다.
- **정의 71.4.3(붙임·제한·합성 리프트)**. 이동된 진공들을 이웃한 두 리프트끼리 $N$으로 나눈 잉여 $y$에 대해 합하며 "붙이고"(gluing $\mathrm{Gl}_i$), 마지막에 $X_m$의 형식을 $\mathrm{diag}(h,1)$에서 평가해 $Y_m$ 위의 형식으로 제한(res)한다. 합성 리프트는 $B_{\xi,\Psi}(\varphi):=\mathrm{res}\,\Theta^X_\xi(\Psi^{\mathrm{gl}})\varphi$.
- **정의 71.4.4(사슬 데이터)**. $\Psi\colon\mathcal T\to\mathbb C$이 유한 지지이고, (i) 이동량의 분모 제한, (ii) 계수가 $\mathrm{Nm}\,Q_\vartheta$ 밖에서 정수적, (iii) 자명한 꼬임이면 모든 체 자기동형 $\sigma$에 대해 $\log(1+\sum|\sigma\Psi(\mathfrak t)|)\le x^{A_0}$, (iv) 레벨군의 하이젠베르크 작용에 불변, 이 조건들을 만족하는 것.

**정리 71.4.1(시소 항등식)**. 충분히 큰 $x$에 대해, 선형형식 $\lambda$와 아르키메데스 점 $g$를 잡으면 $c\in\mathbb C^\times$가 있어, 모든 꼬임 $\vartheta$마다 $\vartheta$에 대한 사슬 데이터 $\Psi$가 있어서

$$\Theta_\vartheta(\mathcal P_{g,\lambda}\varphi)=c\,B_{\vartheta,\Psi}(\varphi)\qquad(\varphi\in S_{\mathrm{ram}})$$

가 $Y_m$ 위의 대수적 형식의 등식으로 성립한다. $c$는 꼬임 $\vartheta$와 무관하다.

#### 3.4.1. 증명 개요 (네 단계)

원문이 제시하는 흐름은 다음과 같다.

1. 양변을 $Y_m$ 위의 형식 $x$와 짝짓는다. 적분 안에서 전치(transposed) 리프트가 $\bar x$에 차례로 작용한다 (문제 71.2.4가 모델).
2. 리프트 하나는 유리 사상류에 대해 베셀 주기를 펼쳐(unfold) 다음 베셀 부분군의 주기를 남긴다 ([제72장](ch072-transferring-a-bessel-period-through-a-theta-lift.md), 정리 72.4.4).
3. 이 전달을 **두 개씩** 묶어 진행한다 ([제73장](ch073-two-lifts-at-a-time.md), 정리 73.4.1).
4. 유한 변수를 컷 위에서 합하고(제74~75장) 시소 텐서가 이동된 진공의 "붙임 텐서"들의 합으로 전개됨을 보인다 ([제76장](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md), 정리 76.5.1).

원문은 스칼라를 $c'\cdot c_{\mathrm{gl}}/c_{\mathrm{res}}^{2m}$으로 모으고(제75장에서 $c'$, 제76장에서 $c_{\mathrm{gl}}$), 곱이 0이면 $c=1,\Psi=0$으로 둔다고 쓴다. 그러므로 **정리는 $c\ne0$만 주장하고 어느 쪽 변도 0이 아니라고는 주장하지 않는다** (원문: "asserts that $c\ne0$, but not that either side is nonzero").

### 3.5. 분기 형식과 주장하지 않는 것 (71.5)

"$\varphi$가 분기(ramified)라는 가정은 어디에 쓰이는가?" 답은 선형대수다.

#### 3.5.1. 직접 해 보기: 순환 이동의 핵 (원문 문제 71.5.1)

$F^n=1$인 선형 변환 $F$에 대해 $\ker\bigl(\sum_{i=0}^{n-1}F^i\bigr)=\mathrm{im}(1-F)$이고, $\mathbb C^n$의 순환 이동에서는 차원이 $n-1$이다. 가장 작은 경우 $n=3$으로 보자. $F(x_1,x_2,x_3)=(x_3,x_1,x_2)$이면

$$(1+F+F^2)(x_1,x_2,x_3)=(x_1+x_2+x_3)(1,1,1).$$

핵은 $x_1+x_2+x_3=0$인 평면이므로 차원 $3-1=2$다. 한편 $(1-F)x=(x_1-x_3,\,x_2-x_1,\,x_3-x_2)$의 성분을 더하면 항상 0이므로 $\mathrm{im}(1-F)$도 같은 평면(차원 2)이다. 일반적으로는 $F$가 대각화 가능하고 고유값이 $n$제곱근이므로, 고유값 1이 아닌 고유공간에서 $1+\zeta+\dots+\zeta^{n-1}=0$이 성립한다는 것이 이유다 (원문 힌트).

이를 가환 $F_1,\dots,F_l$로 확장하면(문제 71.5.2), 모든 $\sum_iF_k^i$의 핵의 교집합이 $\mathrm{im}\prod_k(1-F_k)$이다. $F_k=T_w$($w\mid\pi_N$의 우평행이동), $n=N-1$을 대입하면:

- (원문 문제 71.5.3) $S_{\mathrm{ram}}$은 $S$ 위에서 $\prod_{w\mid\pi_N}(1-T_w)$의 상(像)이다.
- (원문 문제 71.5.4) 어떤 $k$에 대해 $\Lambda F_k=\Lambda$인 선형사상 $\Lambda$는 그 교집합 위에서 0이다.

바로 이 사실이 "$T_w$ 불변인 선형 기여는 $S_{\mathrm{ram}}$ 위에서 소멸한다"는 것이고, 그 덕분에 유한 변수를 컷 위에서만 합할 수 있게 된다. 74장([제74장](ch074-lattices-cuts-and-the-ramified-forms.md))에서 본격적으로 쓰인다.

#### 3.5.2. 나머지 문제

- (원문 문제 71.5.5) $A=c'A'$일 때 $c'\ne0$이면 $u=c'^{-1}$, 아니면 $u=1$로 두면 $u\ne0$이고 $A=u^{-1}(uc'A')$. 스칼라가 0이어도 "0이 아닌 스칼라" 꼴로 정리하기 위한 기술적 장치다.
- (원문 문제 71.5.6) $\lambda=0$이면 정리는 $c=1,\Psi=0$으로 성립한다. 그리고 [정리 43.4.2](../part7-theorem-b/ch043-bessel-poincare-series-and-their-gram-operators.md)로부터 $\mathcal P(S_{\mathrm{ram}})\ne0$이 나온다 — 시소 항등식 단독으로는 양변이 0일 수 있으므로, 이 비소멸성은 별도의 입력이다.

### 3.6. 되돌아보기 (71.6)

원문은 스스로 풀어 볼 문제로 정리를 재구성(71.6.1)하게 하고, 붙임에서 두 인수에 같은 잉여를 쓰는 이유(71.6.2), 그리고 분기 조건이 필요한 이유(71.6.3)를 묻는다. 71.6.2의 핵심은 유한 모델 $A=\mathbb Z/N$, 비자명 지표 $\chi$에서 $(x,y)\mapsto\chi(x)\chi(y)$가 $(-u,u)$ 이동의 평균에는 고정되고, $(-u,v)$ 이동의 평균에는 0이 된다는 것이다. 후자에서는 $\sum_u\chi(-u)=0$이 나오기 때문이다.

## 4. 직관과 비유

부정부호 사슬은 "진짜 일이 벌어지는 현장인데 계기판이 없는 곳"이고, 정부호 사슬은 "같은 일을 계량할 수 있는 실험실"이다. 시소 항등식은 둘을 연결하는 통역사다. "현장 일의 결과는 실험실 결과에 상수 $c$를 곱한 것과 같다"고 번역해 준다. 번역에 쓰이는 어휘는 이동된 진공(대본)을 붙이고(gluing) 제한(res)한 것이다. 통역사가 "0이 아닌 상수"라고만 보증하므로, 번역 대상 문장이 0이 아니라는 것은 따로 확인해야 한다.

## 5. 증명 전체에서의 위치

- 정리 A의 증명 ([제68장](ch068-theorem-a-short-forms.md), 정리 68.3.2)이 시소 항등식, 합성 리프트의 크기와 나누어떨어짐(정리 88.3.6과 77.6.2), 좋은 부분과 분기 형식의 차원([제70장](ch070-the-good-part-and-the-ramified-forms.md)), 짧은 생성 형식([제69장](ch069-free-levels-and-short-bases.md))을 합친다. 오버뷰도 이 목록을 쓴다.
- 정리 B(충분한 형식)의 이동된 사본 비교에서는 이 항등식의 0 아닌 스칼라가 사용된다 (오버뷰).
- 이후 장: 증명은 [제72장](ch072-transferring-a-bessel-period-through-a-theta-lift.md)~[제76장](ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md), 합성 리프트의 성질은 [제77장](ch077-divisibility-of-the-composite-lift.md), [제80장](ch080-the-kernel-of-one-lift.md) 등.

## 6. 믿고 쓰는 것

- 푸앵카레 사상의 정의와 차원 추정 (제43장).
- 데이터·공간·꼬임의 구성 (제37~41장).
- 정수적 분지 사상(integral branching map)과 CM 곡선의 쇼울라-셀베르그(Chowla–Selberg) 단위: 원문은 이를 Lean 증명 [GL]에서 가져온다고 쓴다.
- 증명의 네 단계 자체는 이 장에서는 인용만 하고 72~76장에서 전개한다.

## 7. 여담

- 원문의 Lean 형식화 목록에 따르면 정리 71.4.1은 `Data.seesaw_identity`에 해당하며, 모든 정의는 Lean 코드의 이름이 대응된다. 이 시트는 AI가 쓴 "읽기 쉬운 판"이라서 검증 상태는 학계 검토에 달려 있다.
- 원문의 참고문헌에는 [GL]이 "L. Sernau, GRH for Dirichlet L-functions, in Lean 4"로 되어 있다.

[^1]: "시소"라는 이름은 두 쌍의 군을 위아래로 어긋나게 그린 그림이 놀이터 시소를 닮아서 붙었다고 흔히 설명된다. 정확한 어원은 이 해설에서 확인하지 않았다.
