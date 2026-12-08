# 제7장. 소수마다 하나의 꼬임

> 상위 문서: [GRH 워크북 해설](../README.md) · 제2부 방법
> 이전 장: [제6장. 중복도 없는 스테파노프](ch006-stepanov-without-multiplicity.md) · 다음 장: [제8장. 사슬과 제곱근](ch008-the-chain-and-the-square-root.md)

| 원제 | A twist for each prime |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030100--a-twist-for-each-prime__workbook.html) |
| 체감 난이도 | ★★★★☆ (장난감 예는 쉽지만 일반 정리의 정의가 무겁다) |
| 증명에서의 역할 | 제5장의 부등식 $0\le c+2\delta$를, 소수마다 다른 "꼬임"으로 나누어떨어짐을 재는 형태(정리 7.3.1)로 개선한다. 이후 정리 A, B, C의 증명에서 쓰이는 기본 부등식이다. |

## 1. 개요

제5장 정리 5.4.3은 하나의 사상 $\Theta$로 크기와 나누어떨어짐을 모두 쟀다. 그런데 소수 $p$마다 다른 기저에서 나누어떨어짐이 잘 보인다면(제6장에서 $p$마다 다항식 기저 $X^t(X^p-Y)^k$가 달랐다), 소수마다 **다른 사상(꼬임, twist)** $\Theta_{\theta_\iota}$로 나누어떨어짐을 재고 크기는 모든 곳에서 $\Theta_1$로 재는 편이 더 많은 이득을 준다. 이 장은 이를 정리 7.3.1로 정식화한다.

$$0\le c+2\delta+n'(c_{\mathrm{short}}+c_{\mathrm{den}})+c_{\mathrm{vol}}.$$

$c$는 크기(공부피), $\delta$는 나누어떨어짐(지표), 나머지 항은 꼬임의 부피비와 "보충 벡터"의 비용이다. 마지막 절은 제6장의 시겔 행렬식 부등식이 이 정리의 특수 경우임을 확인한다.

## 2. 배경 지식

앞 장 5.3~5.4절의 용어를 그대로 쓴다([제5장](ch005-slope-method.md)). 요약하면 다음이다.

- **$\iota|\ell$**: 체 동형사상 $\mathbb{C}\to\overline{\mathbb{Q}}_\ell$. $|x|_\iota$는 $\iota(x)$의 $\ell$-진 크기.
- **격자 자료, 지표 $\delta$, 공부피 $c$**: 지표는 나누어떨어짐(분모)의 총량, 공부피는 그람 행렬식의 크기.
- **그람 행렬식** $\Gamma(w)=\det(\langle w_i,w_k\rangle)$.
- 새 기호: 선형사상 $\Theta_\vartheta$에 대해 $Z(\vartheta)$는 정규직교 기저의 상의 그람 행렬식. $\Theta$가 대각행렬이면 $Z=\det(\Theta^*\Theta)$.

## 3. 상세

### 3.1. $\mathbb{C}^2$ 위의 꼬임 하나 (원문 7.1절)

**왜 켤레쌍인가.** 격자 자료의 짝지움 조건은 $\Lambda_{\bar\iota}$의 벡터와 $\Lambda_\iota$의 벡터의 내적이 정수라는 것이다. $\iota$에서 정수인 벡터 두 개가 아니다. 이유는 다음 예에 있다.

**직접 확인해 보기 (원문 문제 7.1.1).** $5=(2+i)(2-i)$이므로 어떤 $\iota|5$에서는 $|2+i|_\iota=1$이다(다른 쪽 $\bar\iota$에서 $|2+i|_{\bar\iota}=1/5$). 이 $\iota$에서 $v=(2+i)^{-1}$은 $|v|_\iota=1$이라 $\mathcal{O}_\iota$에 속한다. 그러나 표준 제곱 노름 $\langle v,v\rangle=\bar v v=\dfrac1{(2-i)(2+i)}=\dfrac15$이고 $|1/5|_\iota=5>1$이라서 $\mathcal{O}_\iota$ 밖이다. 같은 $\iota$에서 정수인 두 벡터의 내적이 정수가 아닐 수 있다. 그래서 짝지움은 $\iota$와 $\bar\iota$를 엮는다.

**꼬인 격자**(twisted lattice)는 벡터공간 $V$ 위에서 꼬임의 집합 $\mathrm{Tw}$ ($1\in\mathrm{Tw}$)와, 각 꼬임 $\vartheta$마다 내적공간 $W_\vartheta$, 선형사상 $\Theta_\vartheta:V\to W_\vartheta$, 각 $\iota$마다 $\mathcal{O}_\iota$-부분가군 $\Lambda_{\vartheta,\iota}$, 그리고 각 소수 $\ell$에서 "허용되는 꼬임"의 집합으로 이루어진다. 벡터 $y$가 $\iota$에서 **정수적**이란 $\ell$에서 허용된 모든 $\vartheta$에 대해 $\Theta_\vartheta y\in\Lambda_{\vartheta,\iota}$인 것이다. 크기는 $\Theta_1$로만 잰다.

**장난감.** $V=\mathbb{C}^2$, $\Theta_1=\mathrm{id}$, $\Theta_\vartheta=\mathrm{diag}(p^{-1},1)$, 모든 $\Lambda=\mathcal{O}_\iota^2$, 꼬임 $\vartheta$는 $r$ ($\ne p$)를 제외한 모든 소수에서 허용된다. 그러면 $\iota|p$에서 $\Theta_\vartheta y=(y_1/p,y_2)\in\mathcal{O}_\iota^2$이려면 $y_1\in p\mathcal{O}_\iota$이므로 정수 벡터는 $M_\iota=p\mathcal{O}_\iota\oplus\mathcal{O}_\iota$이다(원문 문제 7.1.2).

**직접 계산해 보기 (원문 문제 7.1.3~7.1.5).** $n=\dim U$이면 $\Gamma(u\circ w)=\det(u^*u)\,\Gamma(w)$이다(정사각행렬의 행렬식 곱셈성). 장난감에서 $\det(\Theta_\vartheta^*\Theta_\vartheta)=p^{-2}$이므로 $\Gamma_\vartheta(w)=p^{-2}\Gamma_1(w)$, 즉

$$\Gamma_1(w)=p^2\,\Gamma_\vartheta(w).$$

$w_1,w_2$가 모든 $\iota|p$에서 $M_\iota$에 있으면 $\Theta_\vartheta w_i\in\Lambda_{\vartheta,\iota}$이므로 짝지움 조건으로 $|\Gamma_\vartheta(w)|_\iota\le1$이다. 따라서 $|\Gamma_1(w)|_\iota\le|p^2|_\iota=p^{-2}$이다. 구체적으로 $w=(pe_1,e_2)$이면 $\Gamma_1(w)=p^2$이고 $|p^2|_\iota=p^{-2}$로 등호이다. 꼬임이 $p^2$의 나누어떨어짐을 정확히 찾아낸다. 이는 5.1.1의 "$p^{e_p}$가 $\Delta$를 나눈다"를 격자 언어로 쓴 것이다.

### 3.2. 소수마다 하나의 꼬임 (원문 7.2절)

둘째 장난감은 꼬임 $\vartheta'=\mathrm{diag}(1,r^{-1})$을 더한다($p$를 제외한 모든 소수에서 허용). 그러면 $\iota|p$에서는 $M_\iota=p\mathcal{O}\oplus\mathcal{O}$, $\iota|r$에서는 $M_\iota=\mathcal{O}\oplus r\mathcal{O}$, 나머지에서는 $\mathcal{O}^2$이다. $\theta_\iota$를 $p$ 위에서 $\vartheta$, $r$ 위에서 $\vartheta'$, 그 외에서 $1$로 고르면 부피비 $Z(1)/Z(\theta_\iota)$의 높이는 $-2\log(pr)$ 이하이고, $y=(pe_1,re_2)$는 모든 $\iota$에서 $M_\iota$에 속하며 $\Gamma_1(y)=(pr)^2$이다(원문 문제 7.2.1). 한 가지 꼬임 $\{1,\vartheta\}$만으로는 $-2\log p$ 이상만 가능하다(원문 문제 7.2.2). **소수 $p$가 $p^2$를, 소수 $r$이 $r^2$을 각각 따로 찾아내려면 소수마다 다른 사상이 필요하다.**

### 3.3. 지표, 공부피, 부등식 (원문 7.3절)

$y$가 **지표 $\delta$ 이하**라는 정의는 제5장과 같다. $u\in M_n(\mathcal{O}_\iota)$가 $y$를 $M_\iota$로 손실 $\lambda$로 나르는 것은 $\sum_ku_{ik}y_k\in M_\iota$, $|\det u|_\iota\ge\ell^{-\lambda}$이다. 벡터족이 공간 전체를 생성하지 못하면 보충 벡터 $z_1,\dots,z_{n'}$로 기저 $y\sqcup z$를 완성한다. 비용은 스칼라 $\gamma_\iota$로 $z$를 정수화하는 것과 $z$의 크기 $c_{\mathrm{short}}$이다.

> **정리 7.3.1.** 유한차원 꼬인 격자에서 $y_1,\dots,y_n,z_1,\dots,z_{n'}$이 일차독립이고 $\dim V=n+n'$이라 하자. 각 $\iota|\ell$에서 $\ell$에 허용된 $\theta_\iota$, $\gamma_\iota\ne0$을 잡고 다음을 가정한다.
> (1) $\gamma_\iota\Theta_{\theta_\iota}z_i\in\Lambda_{\theta_\iota,\iota}\cap\Lambda_{\theta_\iota,\bar\iota}$.
> (2) $N(z_i,\sigma)\le e^{c_{\mathrm{short}}}$ (모든 $\sigma\in\mathrm{Aut}(\mathbb{C})$).
> (3) $\iota\mapsto(|\gamma_\iota|^2)^{-1}$의 높이가 $c_{\mathrm{den}}$ 이하.
> (4) $\iota\mapsto Z(1)/Z(\theta_\iota)$의 높이가 $c_{\mathrm{vol}}$ 이하.
> $y$의 공부피가 $c$, 지표가 $\delta$ 이하이면 $0\le c+2\delta+n'(c_{\mathrm{short}}+c_{\mathrm{den}})+c_{\mathrm{vol}}$.

**증명 구조.** $\Gamma_1(y\sqcup z)$를 세 개의 인수로 쪼갠다(원문 문제 7.3.5의 항등식 $\Gamma_1=\Gamma_\vartheta\cdot Z(1)/Z(\vartheta)$).

$$\Gamma_1(y\sqcup z)=\Bigl((|\gamma|^2)^{n'}\Gamma_\vartheta(y\sqcup z)\Bigr)\cdot(|\gamma|^{-2})^{n'}\cdot\frac{Z(1)}{Z(\vartheta)}.$$

첫째 인수는 지표 때문에 높이 $2\delta$ 이하(원문 문제 7.3.1~7.3.3: 국소적으로는 $\iota$와 $\bar\iota$에서의 두 번의 기저 변환 행렬식이 $|\Gamma|_\iota$를 눌러 준다), 둘째와 셋째는 가정 (3), (4)가 높이를 준다. 한편 크기는 공부피 $c$와 보충 벡터의 노름(피셔·아다마르 부등식, 원문 문제 7.3.4)에서 $c+n'c_{\mathrm{short}}$로 나온다. 곱 공식(정리 5.3.1)이 두 쪽을 맞붙인다. 증명의 세부는 대학원 수준이므로 구조만 소개한다.

**직접 확인해 보기 (원문 정리 7.3.1 뒤의 주).** 둘째 장난감에서 $y=(pe_1,re_2)$이고 보충 벡터가 없다($n'=0$). 이때 $c=2\log(pr)$ (그람 행렬식 $(pr)^2$), $\delta=0$, $c_{\mathrm{vol}}=-2\log(pr)$이므로 $c+2\delta+c_{\mathrm{vol}}=0$으로 부등식이 **등식**이다. 꼬임을 소수마다 쓰면 손실이 전혀 없다. 만일 상수 꼬임 $\theta=1$만 쓰면 $c_{\mathrm{vol}}=0$이고, $c+2\delta\ge0$이라는 약한 정보만 얻는다(원문 문제 7.3.7).

원문 문제 7.3.6은 보충 벡터가 있는 예이다. $y_1=p^ke_1$, $z_1=s^{-1}e_2$, $\gamma_\iota=s$일 때 가정이 모두 성립하고 $c=2k\log p$, $\delta=\max(1-k,0)\log p$ 등이다. 예를 들어 $p=3$, $k=-1$, $s=2$이면 $c=-2\log3$, $\delta=2\log3$이다. 검산: $y_1=3^{-1}e_1$이므로 $\Gamma=3^{-2}$, $c=-2\log3$ ✓. 정수화에 필요한 $\ell=3$에서의 손실은 $u=3^2$ 정도의 곱, 즉 $\delta=2\log 3$ ✓ ($y_1\in M_\iota$이려면 $\Theta_\vartheta y_1=e_1/9$를 정수로 만들어야 한다.)

### 3.4. 시겔 행렬식은 꼬인 비교의 한 예 (원문 7.4절)

제6장의 부등식 (6.2.1)이 이 정리의 특수 경우임을 보인다. 소수 $p\in P_H$에서 다항식 기저 $g_{p,a,b}=X^{a-p\lfloor a/p\rfloor}(X^p-Y)^{\lfloor a/p\rfloor}Y^b$는 $X^aY^b$에 낮은 $a$의 정수 결합을 더한 것이다(단위삼각). 이 변환 $\Theta_p$의 행렬식 크기는 $p^{-k_p}$이므로 $Z(1)/Z(p)=p^{2k_p}$이다(원문 문제 7.4.1). 소행렬식의 행 $y_1,\dots,y_T$는 모든 곳에서 정수적이라 지표 $0$이고, 공부피는 $2(\sum(a+b)\log B+T\log T+T(J-1)\log t)$ 이하이다(원문 문제 7.4.2). $\theta_\iota=p$ ($\iota|p$)로 고르면 높이 $-2\sum k_p\log p$를 얻고, 정리 7.3.1이 (6.2.1)을 준다(원문 문제 7.4.3). **소수 $p$마다 기저가 달랐던 제6장의 사정이 꼬임으로 정식화된 것이다.**

## 4. 직관과 비유

한 화물을 여러 나라의 세관이 검사한다. 한 나라의 세관은 단위 포장을 박스로, 다른 나라는 팔레트로 센다. 모든 나라가 같은 방법으로 세도록 강제하면 일부 나라의 단위를 놓친다(보통 지표). 나라마다 가장 좋은 셈법을 쓰게 허용하면(꼬임) 각 나라의 포장 단위를 모두 찾아낼 수 있다. 다만 모든 셈법에서 물건의 부피는 같은 저울($\Theta_1$)로 잰다. 두 방식의 부피비($Z(1)/Z(\theta)$)가 곧 환율이다.

## 5. 증명 전체에서의 위치

- 제5장 정리 5.4.3은 정리 7.3.1에서 $\mathrm{Tw}=\{1\}$, $n'=0$, $\gamma_\iota=1$로 두어 회복된다(원문 지적).
- 원문은 정리 7.3.1이 제8장, 제42장, 제89장(정리 C의 증명), 제97장과 개요에서 쓰인다고 표시한다. 문제 7.2.1은 제27장, 문제 7.1.3은 제41장에서 쓰인다.
- 정리 C는 "그람 행렬식의 하한"에 해당한다(제9부). 그 증명에서 "모듈러스와 서로소인 소수에서만 꼬임이 허용되는" 형태로 이 정리가 쓰인다.

## 6. 믿고 쓰는 것

이 장은 제5장의 도구 위에서 자기 완결적이다. 외부에서는 아다마르와 피셔 부등식(Horn–Johnson)만 쓴다. 원문은 Lean 형식화에서 이 정리가 `New.TwistedLattice.covolume_add_index_nonneg`에 대응한다고 밝힌다.

## 7. 여담

- $5=(2+i)(2-i)$는 가우스 정수가 소수를 쪼개는 대표 예다. 같은 수 $2+i$가 한 $\iota$에서는 단위처럼, 켤레 $\bar\iota$에서는 $5$의 인수처럼 행동한다. 이 비대칭이 이 장 전체의 이유이다.[^1]
- 이름 "꼬임"(twist)은 같은 대상을 바라보는 사상을 소수마다 바꿔 끼운다는 의미다. 제5부의 갈루아 표현의 꼬임(Tate twist)과는 다른 개념이다.

[^1]: 비유하자면 같은 사람이 한 도시에서는 "무료 입장", 다른 도시에서는 "5배 요금"인 셈이다.
