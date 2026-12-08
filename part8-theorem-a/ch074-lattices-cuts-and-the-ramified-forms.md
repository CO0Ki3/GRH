# 제74장. 단계 격자와 분기 형식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제73장. 리프트 두 개씩](ch073-two-lifts-at-a-time.md) · 다음 장: [제75장. 절단과 시소 텐서](ch075-cuts-and-the-seesaw-tensor.md)

| 원제 | Stage lattices and ramified forms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051400--lattices-cuts-and-the-ramified-forms__workbook.html) |
| 체감 난이도 | ★★★★★ (격자 개념은 쉬운 편이나 정의가 많다. 작은 계산 예제는 따라갈 수 있다) |
| 증명에서의 역할 | 시소 증명의 3단계 앞부분: 단계 함수가 0이 아닐 수 있는 유한 점의 격자를 위아래로 가두고(격자 경계), 분기 가정 덕분에 어떤 점은 기여가 없음을 보인다 |

## 1. 개요

[제73장](ch073-two-lifts-at-a-time.md)에서 유한 변수들은 무한히 많은 값을 갖는다. 시소 항등식을 유한 합으로 쓰려면 "실제로 0이 아닌 기여를 하는 유한 점"이 유한한 범위 안에 있다는 것을 보여야 한다. 이 장은 그 범위를 **격자**(lattice)의 포함 관계로 표현한다. 결론은 명제 74.2.1(지지 위의 격자 경계)이다: $\varphi\in S_{\mathrm{ram}}$이고 단계 함수가 0이 아니면, 점 $x$에 딸린 격자가 표준 격자 $\Lambda(1)$ 주변에서 변조 아델 $\mathfrak u$의 거듭제곱 정도만 벗어난다.

이 장에는 두 가지 큰 흐름이 있다. 첫째, 첫 리프트에서 전치를 $K_M/K^Y_0(\xi)$ 위에서 평균 낸다(74.1). 둘째, 격자의 경계를 귀납으로 증명하는데, 여기서 **분기 형식**의 성질(제71장의 $\sum T_w^i=0$)이 "격자가 $w\mid\pi_N$에서 갈라지면(split) 단계 함수가 0"이라는 소멸을 만든다(문제 74.2.15).

## 2. 배경 지식

### 2.1. 격자와 쌍대 격자

$\mathbb Z^n$처럼 벡터공간 $V$ 안의 "정수 좌표 점들의 모임"을 **격자**라 한다. 일반적으로 격자는 $V$의 기저 $b_1,\dots,b_n$의 정수 계수 결합 전체다. $p$진수 위에서는 $\mathbb Z_p$ 계수 결합이다. 형식 $h$에 대한 쌍대 격자는 $\{v:h(v,\Lambda)\subseteq\mathbb Z_p\}$이고, $\Lambda$가 자기쌍대이면 자기 자신이다. 원문은 [OM]을 참조한다.

### 2.2. 분기와 $T_w$

[제70장](ch070-the-good-part-and-the-ramified-forms.md)과 [제71장](ch071-the-seesaw-identity.md)에서 $S_{\mathrm{ram}}$은 $\prod(1-T_w)$의 상이고, 이 위에서 $\sum_{i=0}^{N-2}T_w^i=0$이다(원문 74.2 말미: $z_w$는 위수 $N-1$의 환원을 갖는다). 이것이 "분기 형식은 $T_w$-불변인 선형 기여가 안 보인다"의 정체다.

## 3. 상세

### 3.1. 첫 리프트 (74.1)

**문제 74.1.1**. $y$가 $K_M$-고정, $z'$가 $K^Y_0(\xi)$-고정이면

$$\int_{[U(Y_0)]}y(h)\sum_{c\in K_M/K^Y_0(\xi)}z'(hc)\,dh=[K_M:K^Y_0(\xi)]\int_{[U(Y_0)]}yz'.$$

(치환 $h\to h\tilde c^{-1}$ 그리고 $y$의 $K_M$ 불변성.) 이를 푸앵카레 사상의 정의와 문제 73.2.3에 적용하면

$$\int_{[U(Y_1)]}z\,\Theta_{\xi,1}\mathcal P_{g,\lambda}\varphi=[K^{Y\circ}_0:K_M]\sum_{c\in K_M/K^Y_0(\xi)}\int_{R_1(F)\backslash U(Y_1)(\mathbb A)}\mathcal W_1\,z.$$

각 합항은 바깥 슬롯 0에 $(g,\tilde c)$를, 다른 슬롯에는 항등원을 쓴다. 이렇게 첫 단계에서 유한 점 $c$가 $K_M/K^Y_0(\xi)$ 위를 달리는 유한 합이 나온다. 이것이 이후 "컷"(제75장)의 출발점이다.

### 3.2. 유한 점의 격자 (74.2)

**정의 74.2.1**. $x\in U(Y_j)(\mathbb A_f)$의 격자 $\Lambda(x)$는 틀 $B_jx$에서 좌표가 정수적인 유한 아델 벡터의 모임이다. 문자열 방향 부분공간 $X_j^\perp$에 대해

$$\Lambda^-(x)=\Lambda(x)\cap X_j^\perp,\qquad\Lambda^+(x)=\mathrm{pr}\,\Lambda(x)\ (\text{$X_j^\perp$로의 사영}).$$

즉 $\Lambda^-$는 "문자열 쪽에 완전히 놓인 벡터", $\Lambda^+$는 "문자열 쪽 그림자"이다. 격자가 자기쌍대이므로 (문제 74.2.4) $\Lambda^-$와 $\Lambda^+$는 서로 쌍대다. **정의 74.2.2**: 각 벡터의 각 등급 성분을 포함하는 격자를 **등급 격자**(graded)라 한다. 표준 격자 $\Lambda(1)$은 등급 격자이다.

#### 3.2.1. 직접 해 보기: $\Lambda^+$가 $\Lambda^-$보다 큰 예 (원문 문제 74.2.3)

장난감 모델 $N=5$, $\mathbb Q_5^2=\mathbb Q_5e_1\oplus\mathbb Q_5e_2$로 하자 ($e_1$은 정부호 좌표, $e_2$는 문자열 좌표). 격자 $\Lambda=B\mathbb Z_5^2$, $B=\bigl(\begin{smallmatrix}1&0\\1/5&1\end{smallmatrix}\bigr)$는 $(1,\tfrac15)$과 $(0,1)$로 생성된다 ($\mathbb Z_5$ 계수 결합).

- $\Lambda^-$: $\Lambda$ 안의 벡터 $a(1,\tfrac15)+b(0,1)=(a,\tfrac a5+b)$ 중 $e_2$-축 위의 것은 $a=0$이다. 따라서 $\Lambda^-=\mathbb Z_5e_2$.
- $\Lambda^+$: 사영은 $e_2$ 성분 $\tfrac a5+b$ ($a,b\in\mathbb Z_5$)이고 이는 $5^{-1}\mathbb Z_5$ 전체. 따라서 $\Lambda^+=5^{-1}\mathbb Z_5e_2$.
- 몫: $|\Lambda^+/\Lambda^-|=|5^{-1}\mathbb Z_5/\mathbb Z_5|=5$.

원문의 두 번째 예 $D'=\mathrm{diag}(5,1/5)$에서는 $\Lambda^-=\Lambda^+=5^{-1}\mathbb Z_5e_2$로 둘이 같다. 원문은 일반적으로 짝수 길이 문자열에서 $\Lambda^+_j(1)=\Lambda^-_j(1)$이고, 홀수 길이에서는 중간 좌표에서만 $N$ 위의 소수에서 단순 극점만큼 다르다고 한다. 그 몫이 잔여체 $k_w$이다.

#### 3.2.2. 변조 아델 $\mathfrak u$ 와 지지 조건

**정의 74.2.6**. $\varpi_\xi,\varpi_M$을 각각 아이디얼 $(\pi_M)\prod_{w\in Q_\xi}w$와 $(\pi_M)$의 생성 아델로 두고 $\mathfrak u:=\varpi_\xi/\varpi_M$으로 정의한다. $\mathfrak u$는 $Q_\xi$의 각 소수에서 유니포마이저이고 다른 유한 소수에서는 단위이다. 단계 함수가 0이 아니면(원문이 [GL]에서 읽어 오는 지지 함의)

$$(\bar{\mathfrak u}/\mathfrak a)\,\mathrm{st}_{j+1}\Lambda^+_j(r_1x)\subseteq\Lambda^-_{j+1}(r_2x'),\qquad\mathrm{st}_{j+1}\Lambda^+_j(1)=\mathfrak a\Lambda^-_{j+1}(1).$$

**정의 74.2.8 (격자 경계)**. $x$가 단계 $j$에서 격자 경계를 갖는다는 것은

$$\bar{\mathfrak u}^{\,j}\Lambda^-_j(1)\subseteq\Lambda^-_j(x),\qquad\mathfrak u^{\,j}\Lambda^-_j(x)\subseteq\Lambda^-_j(1).$$

한 단계 올라갈 때마다 $\mathfrak u$의 거듭제곱이 하나씩 늘어나는 "바깥 울타리"이다. 두 포함은 서로 쌍대(문제 74.2.4)다: $\varpi\Lambda^-(x)\subseteq\Lambda^-(x')\Rightarrow\bar\varpi\Lambda^+(x')\subseteq\Lambda^+(x)$.

원문 문제 74.2.9는 귀납의 한 걸음을 준다. 단계 $j$의 위쪽 경계와 지지 함의로부터 단계 $j+1$의 아래쪽 경계 $\bar{\mathfrak u}^{\,j+1}\Lambda^-_{j+1}(1)\subseteq\Lambda^-_{j+1}(r_2x')$를 얻는다.

### 3.3. 갈라진 격자에서 소멸: 분기 형식의 쓸모 (74.2)

**정의 74.2.10**. 소수 $w$에서 $1_w\Lambda^+(x)\subseteq\Lambda^-(x)$이면 $\Lambda(x)$는 $w$에서 **갈라졌다**(split)고 한다. 문제 74.2.11은 위쪽 경계가 깨질 때 그 원인이 정확히 "홀수 문자열 + 짝수 $j$ + $\pi_N$을 나누는 소수에서 갈라진 격자"임을 보인다.

반대로 갈라진 격자에서는 정부호 부분에 작용하는 스칼라 $z_w$가 $x^{-1}z_wx$로 정수적이고 $K^Y_j(\xi)$에 속한다. 그러면 문제 74.2.14에 의해 연산자 $T_w$의 불변성으로 사슬이 $S_{\mathrm{ram}}$ 위에서 사라진다:

- (문제 74.2.14) $\omega^X(z_w,z_w)$가 모든 리프트의 데이터에 자명하게 작용하고 $\omega^X(1,z_w)$가 텐서 $v$를 고정하면 $\Theta^X_\xi(v)T_w=\Theta^X_\xi(v)$이고, 따라서 $S_{\mathrm{ram}}$ 위에서 0이다 (제71장 문제 71.5.4).
- (문제 74.2.15) $\varphi\in S_{\mathrm{ram}}$, $2\le j\le m-1$ 짝수이고 $\Lambda(x)$가 어떤 $w\mid\pi_N$에서 갈라졌으면 $\mathcal W_j(\gamma(g_\infty,x))=0$.

#### 3.3.1. 직접 해 보기: 순환 이동과 $1+\mathrm{sh}+\mathrm{sh}^2+\mathrm{sh}^3$ (원문 문제 74.2.13)

$\mathbb C^4$에서 순환 이동 $\mathrm{sh}\,e_k=e_{k+1\bmod 4}$를 보자. $(1-\mathrm{sh})e_0=e_0-e_1=(1,-1,0,0)$. 여기에 $1+\mathrm{sh}+\mathrm{sh}^2+\mathrm{sh}^3$를 적용하면

$$(e_0+e_1+e_2+e_3)-(e_1+e_2+e_3+e_0)=0.$$

바로 "$(1-F)$의 상은 $\sum F^i$의 핵에 들어간다"의 가장 작은 예다([제71장](ch071-the-seesaw-identity.md) 3.5.1의 $n=4$ 판). $F=T_w$ ($n=N-1$)을 대입하면 $S_{\mathrm{ram}}$ 위에서 합이 0이 된다.

#### 3.3.2. 작은 격자 계산 한 가지 더 (원문 문제 74.2.12)

$z=\mathrm{diag}(2,1)$(정부호 좌표를 $(\mathbb Z/5)^\times$의 생성원 2로 스케일)에 대해, 위의 $B$로 $B^{-1}zB=\bigl(\begin{smallmatrix}2&0\\-1/5&1\end{smallmatrix}\bigr)$는 정수적이지 않다. $-1/5\notin\mathbb Z_5$이기 때문이다. 반면 갈라진 $D'$에서는 $D'^{-1}zD'=z$로 정수적이다. 요약: 갈라진 격자에서만 $z_w$를 격자 안에서 정수적으로 켤레할 수 있고, 그래서 불변성 논법이 시작된다. 이 구분이 $\Lambda^+\ne\Lambda^-$(홀수 문자열)과 $\Lambda^+=\Lambda^-$ 의 차이와 연결되어 있다.

### 3.4. 명제 74.2.1과 두 가지 사실 (74.2)

**명제 74.2.1(지지 위의 격자 경계)**. $\varphi\in S_{\mathrm{ram}}$, $y_0\in K_M$, $1\le j\le m-1$이고 $\mathcal W_j(g_\infty,x)\ne0$이면, $\Lambda(r_2x)$가 등급 격자인 모든 $r_2\in R_j(\mathbb A_f)$에 대해 $r_2x$는 단계 $j$의 격자 경계를 갖는다.

증명은 $j$에 대한 강한 귀납이다. 0단계에서는 $y_0\in K_M$의 표준 격자를 쓰고, 이후 단계에서는 (i) 이와사와 분해의 격자 판(모든 점이 유니포텐트 이동으로 등급 격자가 됨, [Ti]), 앞 단계의 경계, 그리고 문제 74.2.9, 74.2.11, 74.2.15를 쓴다. 갈라진 경우는 소멸(74.2.15)로 제외된다.

원문은 추가로 사실 (ii)를 준다: $Q_\xi\cup\bar Q_\xi$ 밖에서는 항등원인 유한 점들의 유한 집합 $\mathcal Z_j$가 있어서, $R_j(\mathbb A_f)$-궤도가 경계를 만족하는 등급 점을 포함하면 $rx\in\mathcal Z_jK^{Y\circ}_j$인 $r$이 있다. 원문은 이 (ii)를 "증명에서 읽어 온 것으로 여기서는 증명하지 않는다"고 명시한다. 쓰는 고전적 사실은 "고정된 두 완전 격자 사이의 격자는 유한 개뿐"이라는 것과 "격자는 국소 성분으로 결정된다"는 것이다.

## 4. 직관과 비유

창고(공간) 안에 상자(격자)가 쌓여 있고, 실제로 일하는 상자들은 표준 상자에서 $\mathfrak u$의 거듭제곱만큼만 크거나 작은 것들뿐이다. 단계가 올라갈 때마다 허용 오차가 $\mathfrak u$ 한 겹씩 늘어나 "울타리"가 조금씩 넓어진다. 유한한 상자만 의미가 있으므로 합을 유한하게 만들 수 있다. 그리고 두 칸으로 갈라진(split) 상자는 분기 형식의 "합이 0이 되는 성질" 때문에 알아서 사라진다.

## 5. 증명 전체에서의 위치

- 시소 항등식([제71장](ch071-the-seesaw-identity.md)) 중 "유한 변수를 유한 집합 위의 합으로"의 근거이다. 원문의 71.4 서술에서 지지 경계의 이름이 "Proposition 74.2.1"로 인용되고, 컷은 이 경계를 만족하는 등급 점을 지나도록 고른다.
- 다음 [제75장](ch075-cuts-and-the-seesaw-tensor.md)에서 컷과 가중치가 정의되고, 시소 텐서가 조립된다.
- 분기 형식이 쓰이는 지점은 문제 74.2.14, 74.2.15 (제71장 문제 71.5.4의 응용)이다. 이것이 정리 A에서 $S_{\mathrm{ram}}$ 가정이 쓰이는 곳이다.

## 6. 믿고 쓰는 것

- 지지 함의 $(\bar{\mathfrak u}/\mathfrak a)\mathrm{st}_{j+1}\Lambda^+_j(r_1x)\subseteq\Lambda^-_{j+1}(r_2x')$와 $\mathrm{st}_{j+1}\Lambda^+_j(1)=\mathfrak a\Lambda^-_{j+1}(1)$ ([GL]에서 읽어 옴).
- 한 단계의 유한 데이터가 $\varpi_\xi v$ 이동에 불변이라는 사실 ([GL]).
- 이와사와 분해의 격자 판 (i)과 유한 집합 $\mathcal Z_j$의 존재 (ii) (원문이 증명하지 않는다고 명시).
- 평가된 쌍 데이터가 $z_w$ 불변이라는 사실의 일부는 Lean 코드의 `conjugation into the lattice stabilizer`, `unramified character` 등을 참조한다.

## 7. 여담

- 원문 74.3.1은 "분기 대신 $T_w$ 고정 성분이 있는 $\varphi$를 허용하면 어디서 증명이 깨지는가"를 묻는다. 깨지는 곳은 갈라진 격자에서의 소멸(문제 74.2.15)로 짐작되지만, 원문은 답을 주지 않으므로 이 해설도 단정하지 않는다.
- 문제 74.2.5(법 25 위 함수가 5의 배수 평행이동에 불변이면 푸리에 변환의 지지가 $5\mathbb Z/25$에 있다)는 이 장에서 쓰인 푸리에 논법의 가장 작은 모형이다.
