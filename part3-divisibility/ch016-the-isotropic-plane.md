# 제16장. 등방 평면

> 상위 문서: [GRH 워크북 해설](../README.md) · 제3부 비분해 소수에서의 나누어떨어짐
> 이전 장: [제15장. 초특이 소수에서의 불변 미분](ch015-supersingular-theta-divisibility.md) · 다음 장: [제17장. 높이 2인 형식군 위의 쌍](ch017-pairings-on-a-formal-group-of-height-two.md)

| 원제 | The isotropic plane |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261124T214600--the-isotropic-plane__workbook.html) |
| 체감 난이도 | ★★★★★ (대학원 수준의 대수기하·$p$진 계산) |
| 증명에서의 역할 | 곱 세타 함수 $\Theta=F(Z_1)F(Z_2)$를 특별한 두 방향으로 미분하면 $p\equiv3\pmod8$에서 나누어떨어짐 하한이 생긴다는 정리 16.3.1을 보인다. |

## 1. 개요

[제15장](ch015-supersingular-theta-divisibility.md)에서 세타 함수 $F$ 하나는 도함수에서 이득을 얻지 못했다. 이 장은 변수를 둘로 늘려 $\Theta(Z_1,Z_2)=F(Z_1)F(Z_2)$를 **두 특별한 방향** $e_\pm=(1,\pm\zeta)$으로 미분하면, 소수 $p\equiv3\pmod8$에서 이득이 생김을 보인다. 결론(정리 16.3.1)은 혼합 도함수 $t(a,w)$가 $p$로 최소

$$\max\Big(\sum_{i\text{ 홀수}}\big(\lfloor a/p^i\rfloor-w\big)_+,\ \sum_{i\text{ 홀수}}\big(\lfloor w/p^i\rfloor-a\big)_+\Big)$$

번 나누어떨어진다는 것이다. 직관은 "한 방향의 이득을 다른 방향(파트너)이 값을 치른다"이다. 원문은 이것이 증명의 나누어떨어짐 평가에서 "파트너 항"의 2변수 모델이라고 설명한다.

## 2. 배경 지식

### 2.1. 등방(isotropic) 벡터

내적 비슷한 형식 $h$에서 자기 자신과의 값이 $h(v,v)=0$인 영이 아닌 벡터를 **등방 벡터**라 한다. 보통의 내적에서는 영벡터만 이런 성질이지만, 유한체 위의 에르미트 형식에서는 흔하다. 이 장의 핵심은 두 방향 $e_\pm$가 $p\equiv3\pmod8$에서 서로 마주 보는 등방 직선이 된다는 것이다.

### 2.2. 제15장의 도구

$\zeta=e^{2\pi i/8}$, 레무니스케이트 $\operatorname{sl}$, 함수 $F$, 정리 15.4.1($v_p((D^nf)(0))\ge E_p(n)$), $E_p(n)=\sum_{i\text{ 홀수}}\lfloor n/p^i\rfloor$, 모멘트 $t(a,w)$를 그대로 쓴다. 제15장 3.5절에서 $F$ 단독으로는 이득이 없음을 봤다.

## 3. 상세

### 3.1. 등방 평면 (원문 16.1절)

행렬 $\rho(\zeta)=\begin{pmatrix}0&1\\ i&0\end{pmatrix}$는 $\mathbb{Z}[\zeta]$를 $M_2(\mathbb{Z}[i])$로 보내는 환 준동형으로 확장되고 $\rho(\bar a)=\rho(a)^*$이다(문제 16.1.1). $e_\pm=(1,\pm\zeta)$는 그 고유벡터이다.

**직접 계산: 고유벡터 (원문 문제 16.1.2).** $i=\zeta^2$이므로
$$\rho(\zeta)e_+=\begin{pmatrix}0&1\\ i&0\end{pmatrix}\begin{pmatrix}1\\ \zeta\end{pmatrix}=\begin{pmatrix}\zeta\\ i\end{pmatrix}=\zeta\begin{pmatrix}1\\ \zeta\end{pmatrix},$$
$$\rho(\zeta)e_-=\begin{pmatrix}-\zeta\\ i\end{pmatrix}=-\zeta\begin{pmatrix}1\\ -\zeta\end{pmatrix}.$$
고유값이 각각 $\zeta$와 $-\zeta$, 곧 $\sigma_+(\zeta),\sigma_-(\zeta)$이다.

$p\equiv3\pmod4$에서 $\mathcal{O}=\mathbb{Z}_p[i]$ 위의 형식 $H_p$를 $\mathbb{F}_{p^2}$ 위로 줄이면 $h(z,w)=z_1w_1^p+z_2w_2^p$이다.

**직접 계산: 등방성 (원문 문제 16.1.5).** $h(\bar e_+,\bar e_+)=1+\tilde\zeta\cdot\tilde\zeta^{\,p}=1+\tilde\zeta^{\,p+1}$이다. $p\equiv3\pmod8$이면 $p+1\equiv4\pmod8$이므로 $\zeta^{p+1}=\zeta^4=-1$이고 값은 $0$이다(등방). 같은 이유로 $h(\bar e_+,\bar e_-)=1-\tilde\zeta^{p+1}=2$이다. 반면 $p\equiv7\pmod8$이면 $\zeta^{p+1}=\zeta^8=1$이므로 $h(\bar e_\pm,\bar e_\pm)=2\ne0$(비등방)이고 $h(\bar e_+,\bar e_-)=0$(직교)이다. 곧 $p\equiv3\pmod8$일 때만 두 직선이 등방이고 서로를 짝짓는다. $e_-$를 $e_+$의 **파트너**(partner)라 부른다.

또 $p\equiv3\pmod8$에서는 $p=x^2+2y^2$로 쓸 수 있고($\mathbb{Z}[\sqrt{-2}]$가 PID), $a=x+y\sqrt{-2}$는 $p\mathcal{O}$에, $\bar a$는 $\mathcal{O}$의 단위에 속하도록 $y$의 부호를 고를 수 있다(문제 16.1.3). 예컨대 $p=3$이면 $x=y=1$이다. $p\equiv7\pmod8$에서는 이런 $a$가 없다(문제 16.1.4).

### 3.2. 고유직선 위의 정수성 (원문 16.2절)

$P(s)=\Theta(se_+)=F(s)F(\zeta s)$로 두면 $t(n,0)=P^{(n)}(0)$이고 $P(s)=\hat P(\operatorname{sl}s)$로 쓴다. 원문은 이 $\hat P\in\mathbb{Q}[[X]]$가 $p\equiv3\pmod8$에서 $p$-정수임을 보인다(문제 16.2.5).

핵심 아이디어는 이렇다. $a\in\mathbb{Z}[\zeta]$에 대해 비 $F_a(Z)=\Theta(\rho(a)Z)/\Theta(\rho(\bar a)Z)$는 $L^2$-주기적이므로 $E\times E$ 위의 유리함수이고 $\mathcal{O}$ 위에서 정수 계수 급수 $\hat F_a$를 갖는다(문제 16.2.1~16.2.3). 이를 $Z=se_+$에 대입하면 $\hat P([a]X)=\hat F_a(X,[\zeta]X)\,\hat P([\bar a]X)$(문제 16.2.4). 여기서 $a$는 $p$의 배수, $\bar a$는 단위이므로 $\hat P$의 계수를 차수에 대한 귀납으로 조인다. 이 부분(대수기하의 "유리함수가 한 점을 피하면 그곳에서 정칙" 보조정리를 쓰는 부분)은 대학원 수준이라 구조만 소개한다. 원문은 이것이 Bannai–Kobayashi의 정상 소수에서의 논증과 같은 꼴이라고 밝힌다.

정리 16.2.1: $p\equiv3\pmod8$이면 $\hat P\in\mathbb{Z}_{(p)}[[X]]$이고 정리 15.4.1에 의해 $v_p(t(n,0))\ge E_p(n)$. $p=7$에서는 $\hat P(X)=1-\frac1{70}X^8+O(X^{12})$이라 7-정수가 아니고 결론이 깨진다(문제 16.2.6; 계수 분모의 $70=7\cdot10$).

### 3.3. 교차항 (원문 16.3절)

축 방향을 모두 설명했으니 남는 것은 두 축에서 값이 1인 인자이다. $J=\partial_s\partial_t\log\Theta(se_++te_-)=2\operatorname{sl}^2(s+t)-2i\operatorname{sl}^2(\zeta(s-t))$는 $\mathcal{O}[[X_1,X_2]]$에 속한다(문제 16.3.1). $M=\int\!\!\int J$로 두면 $\Theta(se_++te_-)=P(s)P(t)e^{M(s,t)}$이고 $M_{\alpha\beta}\in p^{E_p(\alpha-1)}\mathcal{O}$이며 $\alpha,\beta\ge1$일 때만 0이 아니다(문제 16.3.2).

$e^M=\sum M^k/k!$를 전개해 $a+w$개의 도함수를 분배하면 $t(a,w)$는 $P$와 $M$ 항들의 합이 된다(문제 16.3.3). 각 항은 블록이 많아야 $w$개이고 값매김은 $\lfloor a/p\rfloor-w$ 이상(16.3.4). 더 정밀하게는 같은 값을 갖는 항들을 묶어 개수 $a!/(a_0!\alpha_1!\cdots\alpha_k!)$를 세고(16.3.5), 르장드르 공식으로 레벨별 부등식(16.3.6)을 얻는다. 이로부터 정리 16.3.1이 나온다.

**직접 확인 (원문 값).** 원문은 $t(11,1)=-2^9\cdot3^6$이고 $p=3$에서 정리의 하한은 $2$라고 말한다. 하한 계산: $i=1$에서 $\lfloor11/3\rfloor-1=2$, $i=3$에서 $\lfloor11/27\rfloor-1<0$이므로 0. 합 2이다. 실제 값 $v_3=6$이므로 하한이 항상 날카롭지는 않다. 한편 제15장 표(p=11, $a=16$, $w=0$)에서는 $\lfloor16/11\rfloor=1$로 하한이 실제와 일치한다.

**연습 문제 (원문).** $M=s^pt/p$일 때 $\partial_s^{pw}\partial_t^we^M(0,0)=(pw)!/p^w$이다. 실제로 $e^M$에서 $s^{pw}t^w$의 계수는 $\frac1{w!}\cdot\frac1{p^w}$이므로 도함수는 $(pw)!\,w!\cdot\frac{1}{w!\,p^w}=(pw)!/p^w$. 르장드르로 $v_p((pw)!)=w+v_p(w!)$이므로 값매김은 $v_p(w!)$이고, $0\le w<p$이면 0이다.

### 3.4. 질문 (원문 16.4절)

정리 16.3.1은 $p\equiv7\pmod8$에서 깨진다(방향 $e_\pm$가 전역 고유직선인데 그 모듈로 $p$ 환원이 비등방이기 때문). 국소적으로는 모든 $p\equiv3\pmod4$에서 $H_p(f,f)=H_p(f',f')=0$, $H_p(f,f')=1$인 기저가 있다고 원문은 쓴다. 원문은 일반 CM 유형, 야코비안 $y^2=x^5-1$ 등에 대한 열린 질문들도 제기한다.

또 이 장이 섬기는 단계: 제17장 정리 17.5.1이 "정해진 정규형 급수의 곱 소행렬식의 제트(jet) 값매김"을 다루며, 응용에서 $d\equiv7\pmod8$인 소수 $d$에 대해 파트너 $r_e(\tau)=[-p^e]\tau$가 쓰인다. 정리 17.5.1은 $p$ mod 8에 대한 별도 조건 없이 $p$가 $\mathbb{Q}(\sqrt{-d})$에서 분해되지 않는다고만 가정한다. Lean의 `predictedDivisibility`, `positivePartnerExponents` 등이 대응한다.

### 3.5. 되돌아보기 (원문 16.5절)

문제 16.5.1은 혼합 도함수 한계의 증명 재구성, 16.5.2는 "왜 손실이 $w$로 유계인가"를 묻는다.

## 4. 직관과 비유

한 사람(방향 $e_+$)이 혼자서는 나누어떨어짐 보너스를 받지 못하는데, 짝(파트너 $e_-$)과 함께 하면 "내가 받는 보너스는 짝의 부담으로 계산한다"는 장부가 맞아떨어진다. $a$번 미분한 쪽이 받는 이득 $\lfloor a/p^i\rfloor$에서 짝이 낸 미분 횟수 $w$만큼 깎인다. 두 방향이 서로를 짝짓는(pairing) 관계가 되는 때가 정확히 $p\equiv3\pmod8$이다.

## 5. 증명 전체에서의 위치

원문은 정리 16.3.1이 제17장, 제19장, 제23장, 제77장, 101장에서 쓰인다고 표시한다. 본 증명에서는 이것을 높이 2 형식군 위의 일반 정리(제17장)로 일반화해 그람 행렬식의 나누어떨어짐 하한을 얻는다.

## 6. 믿고 쓰는 것

- 제15장의 정리 15.4.1과 $F$의 성질.
- Chow 정리(GAGA), 추상 아벨 스킴 위 유리함수의 정칙성 보조정리(Bannai–Kobayashi 인용).
- $\sigma$ 함수의 준주기와 르장드르 관계(Silverman 인용).
- 16.4절의 야코비안 $A_5$ 관련 슈무라–다니야마 공식(질문 서술에 인용).

## 7. 여담

- $p=x^2+2y^2$ 표현은 $\mathbb{Z}[\sqrt{-2}]$가 PID이기 때문에 가능하며, 예컨대 $3=1+2\cdot1$, $11=9+2\cdot1$이다.
- 원문은 이 방향 선택이 "소수 $p\equiv3\pmod8$에서만" 작동한다고 명시하며, 응용에서 $d\equiv7\pmod8$이라는 별개 조건이 쓰이는 이유는 제17장에서 해소된다고 안내한다.
