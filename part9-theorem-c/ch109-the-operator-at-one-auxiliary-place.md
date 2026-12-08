# 제109장. 보조 자리 하나에서의 연산자

> 상위 문서: [GRH 워크북 해설](../README.md) · 제IX부 정리 C: 하한
> 이전 장: [제108장. 보조 소수: 비용 없는 짝수 류](ch108-auxiliary-primes-even-classes-at-no-cost.md) · 다음 장: [제110장. 합동이 적은 꼬임](ch110-twists-with-few-congruences.md)

| 원제 | The operator at one auxiliary place |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261201T010300--the-operator-at-one-auxiliary-place__workbook.html) |
| 체감 난이도 | ★★★★★ (1.1절의 군환 계산만 ★★☆☆☆) |
| 증명에서의 역할 | 각 보조 자리에서 "길들인 관성 대각합"을 "프로베니우스 대각합"으로 바꿔 주는 정수 연산자 $\partial_j$를 만들고, 그 곱으로 정리 103.1.1의 사영을 소거한다. |

## 1. 개요

[제108장](ch108-auxiliary-primes-even-classes-at-no-cost.md)은 보조 자리 $w_j$들을 골랐다. 이 장은 그 자리에서 실제로 쓸 **연산자**를 만든다. 질문은 이렇다. 자리 $w$에서 분기(관성)가 만드는 대각합 $t_j(g)$를 프로베니우스가 만드는 대각합 $r_j(g)$로 바꾸는 정수 연산자 $\partial_j$가 있는가? 원문의 답은 있다는 것이고, 그 연산자는 군 위의 일반적인 **합**(norm)을 "정수 로그 가중치"로 변형해서 얻는다. 모든 $j$에 대한 인수 $\mathrm{Nm}_j+\lambda_j\partial_j$의 곱을 전개하면, 제108장 문제 108.4.2의 곱 전개를 통해 변수 $\lambda_{\mathcal{K}}$의 계수만 뽑아낼 수 있다. 이것이 정리 103.1.1에서 사영을 지우는 데 쓰인다.

이 장은 이 시리즈에서 가장 기술적인 축에 속한다. 그래서 이 해설은 가장 쉬운 군환 계산을 끝까지 따라가고, 나머지는 설계 아이디어와 의존 관계를 정리하는 수준으로 쓴다. 논문의 핵심 "입력"들은 Lean 코드에서 가져온다고 원문이 밝힌다.

## 2. 배경 지식

### 2.1. 군환과 합

유한군 $\Gamma$에 대해 **군환**(group ring) $\mathbb{Z}[\Gamma]$은 원소들의 정수 계수 형식합 $\sum a_g g$이다. 곱셈은 군의 곱셈을 따른다. 특히 **합**(norm) $\mathrm{Nm}_\Gamma=\sum_{g\in\Gamma} g$는 어떤 $\gamma$를 곱해도 변하지 않으므로 $(\gamma-1)\mathrm{Nm}_\Gamma=0$이다. 표현에 작용시키면 $\mathrm{Nm}_\Gamma/|\Gamma|$는 불변 벡터 공간으로의 **직교 사영**이다(작용이 유니터리일 때). 3절의 "기저 수준"은 이 불변 공간이다.

### 2.2. 올린 수준과 구면 근

제36장에서, 보조 자리 $w_j$에서 수준을 "완전 컴팩트"에서 "주합동"으로 올린다. 올린 공간에는 $\Gamma=\prod_j \mathrm{GL}_{n'}(k_{w_j})$가 작용하고 불변 공간이 기저 수준이다. 구면 헤케 다항식 $F_\pi$의 근이 "사슬" $b_0\cdot\{1,q,\dots,q^{t'-1}\}$ 모양이 되는 현상이 중요하다(정의 109.3.1).

## 3. 상세

### 3.1. 정수 가중치가 붙은 합 (원문 109.1절)

$m\ge1$, $\omega(x)$를 $x\in\mathbb{Z}/m$의 대표원 $(-m/2,m/2]$로 둔다. 군 준동형 $a:\Gamma\to\mathbb{Z}/m$에 대해

$$\mathrm{Nm}_\Gamma[f]=\sum_{g\in\Gamma} f(a(g))\,g\in\mathbb{Z}[\Gamma].$$

$f=1$이면 보통의 합이고 $f=\omega$이면 "로그 가중치" 합이다. 이름이 로그인 이유는 $\omega(x+y)\equiv\omega(x)+\omega(y)$ 꼴의 가법성(모듈로 $m$) 때문이다.

**문제 109.1.1(직접 계산).** $\Gamma=\mathbb{Z}/3$을 $z$로 생성하고 $a(z)=1$, $m=3$으로 둔다. $\omega(0)=0,\ \omega(1)=1,\ \omega(2)=-1$이므로 $L=\mathrm{Nm}[\omega]=z-z^2$이다. $z^3=1$을 쓰면

$$(z-1)L=z^2-z^3-z+z^2=2z^2-z-1.$$

한편 $\mathrm{Nm}=1+z+z^2$이므로 $3z^2-\mathrm{Nm}=2z^2-z-1$이다. 따라서 $(z-1)L=3z^2-\mathrm{Nm}$, 즉

$$(z-1)(-L)\equiv\mathrm{Nm}\pmod 3.$$

곱했더니 "단순한 합"이 나왔다. 일반적으로 **문제 109.1.2**가 말하듯 $\gamma$를 곱하면 $f$가 $f(\cdot-a(\gamma))$로 평행이동하므로

$$(\gamma-1)\mathrm{Nm}_\Gamma[\omega]\equiv-\omega(a(\gamma))\,\mathrm{Nm}_\Gamma\pmod{m}.$$

한 칸 평행이동한 $\omega$와 원래 $\omega$의 차이가 상수 $-\omega(a(\gamma))$라는 사실(대표원이 한 칸 밀릴 때 $m$이 한 번 어긋나는 것을 제외하면)에서 나온다. 이 계산이 "정수 로그 가중치가 평행이동을 일반 합의 배수로 바꾼다"는 장의 한 줄 요약이다.

**문제 109.1.3**은 이것의 추상 버전이다. 덧셈 사상 $\mathcal{E}$가 평행이동 차분에서 0이면 $2k\,\mathcal{E}(\omega)\in mA$이다. 정밀도를 $2k$ 배 잃는다(정의 109.4.1의 $\eta=\ell^\nu/(2(n')!)$가 이 손실이다).

### 3.2. 직선의 안정자에서의 이행 (원문 109.2절)

$G=\mathrm{GL}_{n'}(\mathbb{F}_q)$, $P$를 직선 $\mathbb{F}_q e_1$의 안정자, $\chi(p)=p_{11}$로 둔다. 각 직선 $L$에 대해 $s_L$을 $e_1$의 직선을 $L$로 보내는 원소로 잡는다. $\chi$의 **이행**(transfer)은 $\prod_L\chi(p(g,L))$이고 **문제 109.2.1**은 이것이 $\det:G\to\mathbb{F}_q^\times$임을 보인다. 예컨대 $\mathbb{F}_3$에서 $g=\mathrm{diag}(-1,1)$이면, 첫 열이 $e_1$인 직선만 $-1$ 인수를 준다. 이 예시가 보여 주듯 "첫 대각 성분의 로그"가 "행렬식의 로그"가 된다.

**문제 109.2.2**는 $C=\sum_L s_L$, $C'=\sum_L s_L^{-1}$로 샌드위치해서

$$C\,\mathrm{Nm}_P[\omega]\,C'\equiv\mathrm{Nm}_G[\omega]\pmod{m\mathbb{Z}[G]}$$

을 보인다. 즉 $P$ 위의 가중 합을 $G$ 위의 가중 합으로 끌어올린다.

### 3.3. 올린 수준과 구면 근 (원문 109.3절)

이 절은 설정이 길다. 요점은 다음 둘이다.

1. 가중치 $a_w:k_w^\times\to\mathbb{Z}/m$를 $a_w(z)=1$이 되게 고르고, $b_0=\iota^{-1}(a(\mathrm{Fr}_w))^{-1}$로 두면, "약한 올림"(모든 $U_\pi(g)$가 고유값 1을 가짐)에서 구면 헤케 다항식이 길이 $t'$의 근 사슬을 갖는다(문제 109.3.1). 그 여인수(cofactor)들의 곱 $H$는 정수 계수이고 $H(1)=1$이 되도록 정규화한다.
2. 그러면 다항식 $p_j(X)=(X-q_w^{t'-1})H_j(X)$를 정의하고 $B_j(f)=p_j(\widetilde{\mathrm{U}_w})\mathrm{Nm}_P[f]$로 둔다. $(X-q^{t'-1})H_j$ 형태는 수반(adjoint) 사슬 항등식에서 $B_j(1)$의 기저 수준 사영이 0이 되게 하는 역할을 한다(문제 109.3.3).

원문은 사슬 항등식과 "소수 선택", 파라호릭 불변량 보존을 모두 "코드에서 읽어 온 것"(Lean)으로 표시한다.

### 3.4. 한 자리에서의 연산자 (원문 109.4절)

**두 개의 대각합 비교**가 입력이다(코드에서 가져옴). $T_u=\mathrm{tr}[(s-1)g\,u(\phi)]$, $R_u=\mathrm{tr}[u(\phi)g]$ 로 둘 때:

- $\Gamma_j$가 $\psi\circ a_w\circ\det$로 작용하는 벡터에서 $T_u=(\rho(d)-1)R_u$ (행렬식 지표).
- $P$가 $\psi\circ a_w\circ\chi$로 작용하는 벡터에서 $T_u=u(\widetilde{\mathrm{U}_w})T_1$ (직선 지표).

두 번째 비교는 직선 지표에서 길들인 관성 대각합이 프로베니우스 다항식으로 곱해진 것으로 쓰이고, 첫 번째는 행렬식 지표에서 $T$와 $R$을 잇는다. 이 둘을 샌드위치 $C\cdots C'$와 문제 109.1.3의 로그 가중치로 엮으면 다음 명제가 나온다.

**명제 109.4.1(국소 보조 연산자).** 정수 연산자 $\partial_j=-C\,B(\omega)\,C'$가

$$\partial_j\,t_j(g)\equiv\mathrm{Nm}_j\,r_j(g)\quad(\text{모든 }g\in G_E)$$

를 만족한다. 또 모든 $h\in\Gamma_j$에 대해 정수 연산자 $Z=\Psi_P B(1)A_h$가 $n_{\mathrm{st}}\partial_j(\rho(h)-1)\equiv\mathrm{Nm}_jZ$, $\delta'\mathrm{Nm}Z=0$을 만족한다. 합동은 $\mathcal{R}/\eta\mathcal{R}$에서이다.

증명의 구성은 문제 109.4.1~109.4.5로 쪼개져 있고, 핵심은 (i) 평행이동 차분 $\Delta_kf=f(\cdot-k)-f$에서 두 비교의 좌변이 서로 같아지는 것(문제 109.4.2), (ii) $q_w\equiv1\pmod m$을 써서 $a_w(\det d)=1$ 처리(힌트 109.4.3), (iii) $L\mapsto hL$ 재색인(문제 109.4.4)이다. 이 해설은 계산 전체를 재현하지 않고 흐름만 전한다.

### 3.5. 묶인 이데알과 소거 (원문 109.5절)

**정의 109.5.1.** $\mathbb{T}[\lambda_j]$의 **묶인 이데알**(tied ideal) $\mathfrak{a}$는 $m\,\mathrm{tr}[g]$와 $t_j(g)-\lambda_jr_j(g)$들이 생성한다. 즉 관성 대각합과 프로베니우스 대각합이 $\lambda_j$ 배로 "묶여" 있다는 관계이다.

곱 $\mathcal{N}=\prod_j(\mathrm{Nm}_j+\lambda_j\partial_j)=\sum_S\lambda_S\mathbf{N}_S$를 잡으면 (문제 108.4.2)

- $\mathcal{N}G=0$ ($G\in\mathfrak{a}$, $\lambda_j^2=0$인 몫에서; 문제 109.5.2). 각 생성원에 먼저 그 자리의 인수를 곱하면 명제 109.4.1에 의해 사라진다.
- $\delta^i\mathbf{N}_S\equiv Y\mathrm{Nm}$ (문제 109.5.3). 즉 $\mathbf{N}_S$는 어느 정도의 곱 뒤에 $\mathrm{Nm}$으로 인수분해된다.

이로부터 **정리 109.5.1(보조 자리의 가족)**이 나온다. (i) 모든 $G\in\mathfrak{a}$에 대해 $\sum_S\mathbf{N}_{\mathcal{K}\setminus S}[\lambda_S]G\equiv0$, (ii) $\delta^{|\mathcal{K}|}\mathbf{N}_S\equiv Y_S\mathrm{Nm}$, $Y_\varnothing=\delta^{|\mathcal{K}|}$.

이것을 정리 107.1.1의 1차 원소 $\mathfrak{f}$($\det$ 검사를 묶인 대각합 모듈로 보내는 곱셈자)와 결합해, 기저 수준 벡터 $v$에 대해 $d_0n_{\mathrm{st}}A^{i_0}\mathfrak{f}_{\mathcal{K}}y$가 정수임을 이끈다. 증명의 마지막 결론은 진부분집합 $S\subsetneq\mathcal{K}$의 계수 $[\lambda_S]\mathfrak{f}$가 선택된 올림 계통에서 0이라는 사실이 나머지 항을 모두 죽이고 $S=\mathcal{K}$만 남게 한다는 것이다.

### 3.6. 되돌아보기 (원문 109.6절)

문제 109.6.1은 $\partial_j$의 구성을 재구성하는 문제이고 힌트는 "수준 이동 차분에 직선 비교 적용 → 로그 가중치를 행렬식으로 이행 → 행렬식 비교 적용 → 다시 이동"이다. 문제 109.6.2는 왜 $p_j=(X-q_w^{t'-1})H_j$여야 하는지를 묻는다. 힌트는 기저 사영 $B_j(1)$이 사라져야 하는 지점과 그 정밀도를 보라는 것이다.

## 4. 직관과 비유

회전 초밥 레일(군 $\mathbb{Z}/m$)을 생각하자. "합"은 접시를 전부 한 번씩 먹는 것, 로그 가중치 합은 위치 $x$의 접시를 $\omega(x)$번 먹는 것이다. 한 칸 돌려서(곱 $z$) 같은 규칙으로 먹으면 먹은 양의 차이는 대략 "$\omega$를 한 칸 민 차이" 즉 접시 하나씩의 일정량이라서 결국 전체 한 바퀴 합의 배수가 된다. 이렇게 "한 칸 돌림"이라는 국소 정보를 "전체 한 바퀴"라는 대역 정보로 바꾸는 것이 이 연산자의 역할이다.

## 5. 증명 전체에서의 위치

- 입력: 제33장(구면 헤케 다항식), 제36장(올린 수준, 길들인 비교), 정의 106.3.1(약한 올림), 정리 107.1.1(1차 한계), 정리 108.3.3과 문제 108.4.2/108.4.3([제108장](ch108-auxiliary-primes-even-classes-at-no-cost.md)).
- 출력: 정리 109.5.1은 정리 103.1.1에서 사영을 소거하는 데 쓰인다고 원문이 쓴다(문제 109.6.2, 정리 109.5.1의 "Used in").
- 다음 장들([제110장](ch110-twists-with-few-congruences.md) 이하)은 꼬임과 합동 수 센기로 이어진다.

## 6. 믿고 쓰는 것

원문이 "코드에서 읽은 것"(Status: read from the code)으로 표기한 입력은 다음과 같다.

- 근 사슬을 갖는 소수 선택과 정규화 $H_j(1)=1$.
- 파라호릭 불변량 보존, $\mathrm{U}_w$가 $P$-불변 이미지를 만든다는 것.
- 수반 사슬 항등식(`pairing_aeval_heckeCoset_eq_zero`).
- 두 개의 대각합 비교(행렬식 지표, 직선 지표)와 $[X^i]\det(X-U_\pi(g))\in\mathbb{T}$.
- 편극(polarization) $\mathrm{tr}[g]=\mathrm{cyc}(g)^{1-t'}\mathrm{tr}[g^\sharp]$, 정리 107.1.1에서 나오는 $\mathfrak{f}$의 존재와 계수 성질.

## 7. 여담

- 로그 가중치 $\omega$는 이산 로그를 "가장 작은 절댓값 대표원"으로 정수화한 것이다. 이 정수화가 법 $m$에서 가법성을 잃는 만큼이 정밀도 손실 $2k$이다.
- 원문은 참고문헌에 Tadić의 구면 유니터리 쌍대에 관한 논문을 인용한다(근 사슬 구조).
