# 제103장. 리프트로의 사영의 분모

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제102장. 시험 형식과 헤케 비의 높이](ch102-test-forms-and-the-height-of-a-hecke-ratio.md) · 다음 장: [제104장. 사영 정리하기: 두 개의 류](ch104-clearing-a-projection-two-classes.md)

| 원제 | Denominators of projections to lifts |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030900--denominators-of-projections-to-lifts__workbook.html) |
| 체감 난이도 | ★★★★★ (정의의 양이 많다. 작은 계산은 ★★☆☆☆) |
| 증명에서의 역할 | 정수 형식을 리프트 공간으로 사영할 때 생기는 분모를 "지우는 연산자(clearing operator)"의 행렬식으로 재고, 그 크기를 지역 손실, 셀머 길이, 홀수 클래스, 지표 사이의 합동으로 묶어 제어한다 |

## 1. 개요

[제102장](ch102-test-forms-and-the-height-of-a-hecke-ratio.md)의 "정칙 족"(정의 102.1.3) 조건 (iii)은 두 가지를 요구한다. $W_j$에서 오는 리프트로의 사영을 **지우는**(clear) 것, 그리고 지표 리프트의 직선 위로 사영한 정수 시험 형식들의 내적을 제한하는 것이다. 이를 위해서는 정수 형식 $y$를 리프트 공간 $\mathcal F$에 직교 사영했을 때 어떤 분모가 생기는지 알아야 한다.

이 장은 분모를 **그것을 지우는 연산자의 행렬식**으로 측정하는 틀을 세우고(정의 103.1.5), 그 크기를 한 개의 수 $\mathrm{cl}_\ell$ (지우기 경계, clearing bound)로 묶는다(정리 103.1.1). 그리고 모든 소수 $\ell$에 대해 이 값들을 합해도 예산 $B/L^2$보다 훨씬 작다는 합 정리(정리 103.1.2)를 얻는다. 앞 장 마지막의 "분모" 문제를 푸는 장이다. 정의가 매우 길어서, 아래에서는 구조와 작은 계산에 집중한다. 정의들의 세부는 모두 원문에서 가져온 것이다.

## 2. 배경 지식

### 2.1. 사영과 분모

정수 좌표의 벡터를 정수 격자 위의 직선으로 직교 사영하면 분모가 생긴다. 제102장 문제 102.1.2의 예에서 $v=(1,2)$ 위로의 사영은 $\|v\|^2=5$가 분모로 나타났다. 어떤 연산자 $C$를 사영 앞에 곱해 분모를 없앨 수 있고, $C$가 "너무 크지 않은" 행렬식을 가지면 분모는 작았다고 말한다.

### 2.2. 규범화된 길이

$\mathcal O$를 $\mathbb Q_\ell$의 유한 갈루아 확대의 정수환이라 하자. $\mathcal O$-가군 $A$의 길이를 분기 지수 $e_{\mathcal O}$로 나눈 것이 **규범화된 길이**(normalized length)다. $\mathcal O/\ell$의 규범화된 길이는 1이고, $\mathcal O$를 키워도 변하지 않는다.

### 2.3. 갈루아 쪽 (셀머 군)

셀머 군은 갈루아 코호몰로지 클래스 중 국소 조건(결정적으로 $\ell$ 위에서 결정질(crystalline))을 만족하는 것들의 모임이다. 이 장에서는 그 정의의 모양과 길이만 쓴다. 크리스털린 주기와 호지-테이트 점프(정의 35.1.1, 35.1.2)가 입력이다. 이 부분은 대학원 수준이라 아이디어만 소개한다.

## 3. 상세

### 3.1. 꼬임과 무엇이 "보조"인가

**정의 103.1.1.** 길들인 지표 $\xi$의 **역 아바타**(inverse avatar) $\hat\xi:G_E\to\bar{\mathbb Q}_\ell^\times$를 $\hat\xi(\mathrm{Art}\,x)=\iota(\xi(x/\bar x))^{-1}$로 정의한다. 꼬임 $\vartheta$가 **분기가 많아야 ram인 보조 꼬임**이라는 것은 세 조건이다. 첫째, $Q_\vartheta$의 각 자리가 소수 노름을 갖고 $\ell MN$을 나누지 않는다. 둘째, $\hat\vartheta$가 국소 상수이고 적당한 이데일 지표 $\chi_0$로 쓰인다. 셋째, $\sum_{w\in Q_\vartheta}\mathrm{val}_+(\hat\vartheta(s_w)-1)\le\mathrm{ram}$.

**(원문 문제 103.1.1)** 자명한 꼬임($Q_\vartheta=\emptyset$)은 ram $=0$인 보조 꼬임이다. 합이 빈 합이기 때문이다.

### 3.2. 지우기 경계 $\mathrm{cl}_\ell$ (정의 103.1.2)

원문은 다음 양들을 정의한다. $n_\ell=\mathrm{val}_\ell(\mathcal N)$, $X_{\mathrm{odd}}$는 홀수 코사이클 가군의 길이를 제한하는 정수(정리 28.3.2, $X_{\mathrm{odd}}\le2^{4(q_1d+t+3)^{27}}h_E$), 그리고

$$D_b:=M^b(2b)!\,\mathrm{Int}_b^{(\Delta/2)^3},\quad\mathrm{defect}_\ell:=10^6\tfrac mk\mathrm{val}_\ell(D_b),\quad\mathrm{loc}_\ell:=4f\,\mathrm{defect}_\ell.$$

여기에 $\mathrm{tw}_\ell:=C_{\mathrm{tw}}fr\,n_\ell+2^{-\ell}$,

$$\varepsilon_\ell:=t\,\mathrm{val}_\ell(X_{\mathrm{odd}})+8ft\,n_\ell+2n_\ell+Sn_\ell$$

를 두고 **지우기 경계**를

$$\mathrm{cl}_\ell:=\mathrm{loc}_\ell+(1+2t)\mathrm{tw}_\ell+\varepsilon_\ell+n_\ell$$

로 정의한다. 원문은 각 항이 무엇을 지불하는지 설명한다. $\mathrm{loc}_\ell$은 $\ell$ 위의 결정질 조건, $\mathrm{tw}_\ell$은 꼬인 주 합성분의 셀머 길이와(인자 $2t$와 함께) 꼬임의 분기, $\varepsilon_\ell$의 네 항은 차례로 홀수 클래스와 유수 군, $M$ 위의 자리들, 멱등원과 안정자, 지표 $\chi_{\mathrm{cyc}}^{-e}$ ($0\le e<t$) 사이의 합동, 그리고 마지막 $n_\ell$은 연산자에 $\mathcal N$을 곱해 내적을 정수로 만드는 값이다.

### 3.3. 서술 장치들 (정의 103.1.3~103.1.11)

- **하강 쌍**(descent pair, 정의 103.1.3): 에르미트 공간 $W$(계수 $r'$)를 정부호 공간 $V$ (계수 $n'>r'$) 안에 넣는 데이터와 $\mathrm{U}(1)$의 지표 $\mu$. 그 형식 공간이 $\mathcal A(\mathfrak O)$.
- **거짓 리프트**(정의 103.1.4): 헤케 다항식으로 죽는 형식 중 실제 리프트가 아닌 것. 시험 형식은 이것들과 직교해야 한다(제102장).
- **분모의 정의 (정의 103.1.5)**: 사영 $\mathrm{pr}$이 $\mathcal F$ 위로의 사영일 때, $\mathcal F$ 위의 연산자 $C_\ell$이 $|\iota(\det C_\ell)|_\ell\ge\exp(-\dim\mathcal F\cdot r'\cdot\mathrm{den})$를 만족하고, 정수이면서 거짓 리프트에 직교하는 모든 $y$에 대해 $C_\ell(\mathrm{pr}(y))$가 정수이며 정수 $y'$와의 내적이 $\le1$이면 사영의 분모가 $\mathrm{den}$ 이하이다.
- **주 합성분과 비슷함**(정의 103.1.7)과 **주 합성분**(정의 103.1.8): 갈루아 표현 $R$이 만족해야 하는 조건들(결정질 조건, 호지-테이트 점프가 허용 가능 정의 103.1.6, 분기 조건 등)과 흔적 공식.
- **셀머 한계**(정의 103.1.9), **리프트 설정**(103.1.10), **리프트 생성자**(103.1.11).

계수 1 ($r'=1$) 경우 $R=\rho$는 지표이고(문제 103.1.2), 이것이 제102장의 직선 $\mathbb C\phi_{P,\vartheta}$ (지표 리프트)에 해당한다.

### 3.4. 정리 103.1.1

고정된 소수 $\ell$, 꼬임 $\vartheta$가 분기 $\mathrm{tw}_\ell$ 이하의 보조 꼬임이고 $\mathcal F$가 셀머 한계 $\mathrm{tw}_\ell$의 리프트 생성자들이 생성하는 공간에 들어 있다면, $\mathcal F$로의 사영은 **분모가 $\mathrm{cl}_\ell\log\ell$ 이하**이다.

원문이 증명 입력으로 쓰는 정리 107.1.2는 다음을 준다. 지우기 연산자 $C_\ell$이 있어 $C_\ell(\mathrm{pr}(y))$이 정수이고, 모든 고유값 $\mu$가

$$\mathrm{val}_+(\iota\mu)\le\mathrm{sel}+2t'\mathrm{ram}+r'\mathrm{loc}_\ell+\varepsilon_\ell.$$

원문 문제들은 이로부터 정리를 유도한다.

**(원문 문제 103.1.3)** $\mathrm{sel},\mathrm{ram}\le\mathrm{tw}_\ell$이면 $\mathrm{sel}+2t'\mathrm{ram}+r'\mathrm{loc}_\ell+\varepsilon_\ell+n_\ell\le r'\mathrm{cl}_\ell$. 이유(힌트: $r'\ge1$, $t'\le t$): 좌변은 최대 $\mathrm{tw}_\ell(1+2t)+r'\mathrm{loc}_\ell+\varepsilon_\ell+n_\ell$이고, $r'\ge1$이므로 우변 $r'\mathrm{cl}_\ell=r'\mathrm{loc}_\ell+r'(1+2t)\mathrm{tw}_\ell+r'\varepsilon_\ell+r'n_\ell$이 각 항에서 같거나 크다.

**(원문 문제 103.1.4)** $r'=1$, $1\le t'\le t$, $\mathrm{sel}=\mathrm{ram}=\mathrm{tw}_\ell$이면 두 변의 차는 정확히 $2(t-t')\mathrm{tw}_\ell$. 직접 계산: 좌변 $=\mathrm{tw}_\ell+2t'\mathrm{tw}_\ell+\mathrm{loc}_\ell+\varepsilon_\ell+n_\ell$, 우변 $=\mathrm{cl}_\ell=\mathrm{loc}_\ell+(1+2t)\mathrm{tw}_\ell+\varepsilon_\ell+n_\ell$. 차 $=(1+2t)\mathrm{tw}_\ell-(1+2t')\mathrm{tw}_\ell=2(t-t')\mathrm{tw}_\ell$. 맞다.

**(원문 문제 103.1.5)** 선형 대수. $\mathrm{val}_+(n_0\iota(\mu))\le u_0$이면 $|\iota(\det(n_0C))|_\ell\ge\exp(-\dim\mathcal F\cdot u_0\log\ell)$. 행렬식은 고유값의 곱이고 각 고유값의 $\ell$-진 크기가 $\ell^{-u_0}$ 이상이기 때문이다.

**(원문 문제 103.1.6)** 위 둘과 세 가지 사실(안정자 차수가 $\mathcal N$을 나눔, 단순한 계수 조건들, 정수 형식의 클래스 합이 정수라는 것)을 합쳐 $\mathcal N C_\ell$을 연산자로 택하면 정리가 나온다. 인자 $\mathcal N$이 내적을 정수로 만들고 그 비용이 $n_\ell$이다.

### 3.5. 소수 위에서 합하기 (정리 103.1.2)

**(원문 문제 103.1.7) 직접 계산할 수 있는 부분.** $\sum_{\ell\text{ 소수}}2^{-\ell}\log\ell<1$이다. 처음 몇 항을 보면 $\ell=2$에서 $0.25\times0.693\approx0.173$, $\ell=3$에서 $0.125\times1.099\approx0.137$, $\ell=5$에서 $0.031\times1.609\approx0.050$, $\ell=7$에서 $0.0078\times1.946\approx0.015$, 이후는 더 작다. 엄밀한 증명은 힌트처럼 $\log\ell\le\ell-1$을 써서 $\sum_{n\ge2}(n-1)2^{-n}=1$과 비교하는 것인데, 소수가 모든 정수가 아니므로 부등식이 엄격하다. 따라서 $\sum_{\ell\in P_0}\mathrm{tw}_\ell\log\ell\le C_{\mathrm{tw}}fr\sum n_\ell\log\ell+1$이고 $\sum_\ell n_\ell\log\ell=\log\mathcal N=x^{O(1)}$이므로 전체가 $x^{O(1)}$.

**(원문 문제 103.1.8)** $\sum_{\ell\in P_0}\varepsilon_\ell\log\ell\le x^{O(1)}$이고, 이 결과와 $\mathrm{loc}$ 쪽의 합 경계(정리 105.4.1: $\sum\mathrm{loc}_\ell\log\ell\ll B/L^2$)를 합쳐서

**정리 103.1.2.** 모든 유한 소수 집합 $P_0$에 대해

$$\sum_{\ell\in P_0}\varepsilon_\ell\log\ell\le x^{O(1)},\qquad\sum_{\ell\in P_0}(\mathrm{cl}_\ell+\mathrm{val}_\ell(C_1))\log\ell\ll B/L^2.$$

여기서 $C_1$은 $\mathrm U(1)$의 선택된 수준에서의 유수(class number)이다. 원문은 $B/L^2$ 예산을 쓰는 것이 $\mathrm{loc}_\ell$ 부분뿐이고 나머지는 모두 $x^{O(1)}=o(B/L^2)$ 안에 들어간다고 설명한다.

### 3.6. 되돌아보기: 왜 $\iota$와 켤레 $\bar\iota$ 양쪽 정수성이 필요한가

원문 문제 103.2.2의 계산을 직접 해 보자. $\langle u,v\rangle=u\bar v$, $\iota$는 5 위의 자리이고 $\iota(2+i)$의 부치가 양수이다. 그러면 $5=(2+i)(2-i)$에서 $2-i$는 단위이고 $\mathrm{val}(2+i)=1$. 따라서 $u=1$은 정수, $v=(2+i)/5$는 부치 $1-1=0$이므로 정수이다. 그런데 $\langle u,v\rangle=\bar v=(2-i)/5$의 부치는 $0-1=-1<0$으로 정수가 아니다. 두 형식이 $\iota$에서 모두 정수여도 내적이 정수가 아닐 수 있다. 내적의 둘째 인자는 켤레되어 들어가므로 $y'$는 $z\mapsto\iota(\bar z)$에서도 정수여야 한다. 그래서 정의 103.1.5는 $y'$가 **모든** $\mathbb C\to\mathbb C_\ell$ 사상에서 정수라고 요구한다.

## 4. 직관과 비유

사진을 확대하면 화소가 깨진다. 분모는 "확대하면 생기는 깨짐"이고, 지우기 연산자는 "깨짐을 없앨 만큼만 키우는 렌즈"이다. 렌즈의 두께(행렬식)가 얇을수록 확대 비용이 작다. 이 장은 렌즈 두께의 상한을 소수 $\ell$마다 재고, 모든 소수에서 두께의 로그를 합해도 예산 안에 든다는 것을 보인다.

## 5. 증명 전체에서의 위치

- 정칙 족(제102장 정의 102.1.3)의 사영 조건과, 제97장 정의 97.3.4의 "사영을 정리한다(clear)"의 구체적 값 $\mathrm{cl}(\ell)\ge\mathrm{cl}_\ell\log\ell$을 공급한다.
- 정리 103.1.2는 제110장(꼬임 선택)에서 쓰이고, 정의 103.1.5는 [제104장](ch104-clearing-a-projection-two-classes.md)(두 클래스 예시)에서 쓰인다. 문제 103.1.5의 형태는 제98장에서도 쓰인다(원문 "Used in").
- 정의 103.1.1, 103.1.2는 제105, 107, 108, 110, 112~115장에서 쓰이고, 정의 103.1.3은 제98장에서 쓰인다.
- 관련 연산자 $C_\ell$의 고유값 경계는 [제107장](ch107-the-cost-of-a-clearing-operator.md)에서 얻는다.

## 6. 믿고 쓰는 것

- 정리 107.1.2(지우기 연산자 $C_\ell$의 존재와 고유값 경계): 증명에서 가져온 입력이다.
- 세 가지 사실: 리프트 생성자가 0이 아니면 $1\le r'\le r$, $t'\le t$, $n'\le2n_m$. 수준 안의 클래스 합에서 안정자 차수가 $\mathcal N$을 나눔. 정수 형식의 클래스 합 항들의 정수성.
- $\log X_{\mathrm{odd}},\log C_1=x^{O(1)}$ (Lean 코드의 FitTwistsExist에서 읽음).
- 정리 105.4.1의 $\mathrm{loc}$ 합 경계.

## 7. 여담

장의 말미에서 원문은 Selmer.denominatorLe_clearingBound 같은 Lean 정리 이름들과의 대응을 길게 나열한다. 정의 103.1.2의 $D_b=M^b(2b)!\,\mathrm{Int}_b^{(\Delta/2)^3}$는 팩토리얼 $(2b)!$를 포함하는데, 이는 개요 문서가 말하는 "팩토리얼로 크기와 나누어떨어짐을 잰다"는 모형 그대로이다.
