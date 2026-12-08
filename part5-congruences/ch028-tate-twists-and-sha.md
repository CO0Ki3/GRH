# 제28장. 홀수 타테 꼬임

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제27장. 분모와 스티켈베르거 원소](ch027-denominators-and-sha.md) · 다음 장: [제29장. 가우스 합으로 본 홀수 류](ch029-the-minus-part-by-gauss-sums.md)

| 원제 | Odd Tate twists |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T004100--tate-twists-and-sha__workbook.html) |
| 체감 난이도 | ★★★★★ (갈루아 코호몰로지가 중심이라 정의 위주로 읽는 편이 낫다) |
| 증명에서의 역할 | 분모를 지울 때 남는 "꼬임으로 죽일 수 없는 홀수 코호몰로지 클래스"를 묶는 모듈 $\mathrm{Sha}^{\mathrm{odd}}$를 정의하고, 그 길이를 한 정수 $X_{\mathrm{odd}}$로 모든 소수에 대해 한꺼번에 위에서 누른다 (정리 28.3.2) |

## 1. 개요

[제27장](ch027-denominators-and-sha.md)에서는 베르누이 수가 유수 군의 홀수 고유공간의 위수를 결정했다. 이 장은 같은 정보를 **갈루아 코호몰로지**의 언어로 다시 쓴다. $\mathbb{Q}$ 위의 **타테 꼬임**(Tate twist) $\mathbb{Q}_\ell/\mathbb{Z}_\ell(-e)$를 계수로 하는 코호몰로지의 어떤 부분군 $\mathrm{Sha}_\ell(\mathbb{Q},e)$를 정의하고, 그 길이가 베르누이 수 분자의 $\ell$-부치와 같음을 보인다(정리 28.1.2, 마주르–와일스). 그다음 CM 체 위에서 같은 일을 하는 모듈 $\mathrm{Sha}^{\mathrm{odd}}_\ell(E,\mathcal{O};e,n)$을 **코사이클**(cocycle) 수준에서 정의하고, 정리 28.3.2로 "모든 소수 $\ell$에 대한 합"을 $\log X_{\mathrm{odd}}$로 누른다.

왜 필요한가. 증명에서 분모를 지울 때 오차가 생기는 소수 $\ell$가 있는데, 소수마다 오차가 있어도 그 총합이 $\log X_{\mathrm{odd}}$로 억제되면 체인 전체의 비용에 영향을 주지 않는다. 이는 체비쇼프식 "소수들의 합" 논법과 같은 형태이다.

## 2. 배경 지식

### 2.1. 갈루아 군과 코호몰로지

수체 $K$의 **갈루아 군**은 $K$ 위의 방정식의 해들을 서로 바꾸는 대칭들의 군이다. 갈루아 군이 작용하는 아벨 군 $M$에 대해 **코호몰로지 군** $H^i$는 이 작용을 "측정"하는 불변량이다. 이 문서에서 필요한 것은 두 가지다. $H^0$는 불변 원소들이고, $H^1$은 "코사이클"(예: $z(gh)=z(g)+g\cdot z(h)$를 만족하는 함수)을 "코바운더리"(원소 $b$로 만든 $z_b(g)=gb-b$)로 나눈 것이다. 이 장의 첫 정의는 코바운더리를 나누지 않은 코사이클 그대로를 쓰는 점이 특이하다(원문이 정의 28.3.1 다음에서 강조).

### 2.2. 타테 꼬임

**원분 지표**(cyclotomic character) $\chi_\ell:\mathrm{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})\to\mathbb{Z}_\ell^\times$는 $\ell$-거듭제곱 1의 근에 갈루아 군이 어떻게 작용하는지를 나타낸다. $\mathbb{Z}_\ell(k)$는 $\mathbb{Z}_\ell$에 $\sigma$가 $\chi_\ell(\sigma)^k$배로 작용하게 한 것이다. $k$번 "꼬은" 것이다. 비유하면 같은 노끈을 $k$바퀴 돌려 갈루아 군이 다르게 느끼게 하는 것이다.

### 2.3. Sha

**샤파레비치–타테 군**(Tate–Shafarevich group)은 "전역에서 정의되지만 모든 국소 자리에서는 자명한 클래스"의 모임이다. 이름은 러시아 문자 Ш에서 왔다. 국소적으로는 보이지 않는데 전역적으로 존재하는 숨은 클래스를 찾는 것이다.

## 3. 상세

### 3.1. $\mathbb{Q}$ 위의 타테 꼬임 (28.1절)

$\mathbb{Q}_S$는 $\ell$과 $\infty$ 밖에서 비분기인 $\mathbb{Q}$의 최대 확대이고 $G_{\mathbb{Q},\ell}=\mathrm{Gal}(\mathbb{Q}_S/\mathbb{Q})$이다. $W_e=\mathbb{Q}_\ell/\mathbb{Z}_\ell(-e)$로 두고 다음을 **정의**한다.

$$\mathrm{Sha}_\ell(\mathbb{Q},e):=\ker\bigl(H^1(G_{\mathbb{Q},\ell},W_e)\to H^1(G_\ell,W_e)\bigr),$$

$h_{\ell,e}(\mathbb{Q})$는 이 군의 $\mathbb{Z}_\ell$-길이이다.

**(원문 문제 28.1.1~28.1.2) 분모는 $H^0$.** $(\ell-1)\nmid k$이면 $H^0(G_{\mathbb{Q},\ell},\mathbb{Q}_\ell/\mathbb{Z}_\ell(k))=0$이고, $(\ell-1)\mid k$, $k\ne0$이면 위수 $\ell^{1+v_\ell(k)}$의 순환군이다. 폰슈타우트–클라우젠 정리에 의해 $B_k$($k\ge2$ 짝수)의 분모는 $(p-1)\mid k$인 소수 $p$의 곱이다. 그래서 $\zeta(1-k)=-B_k/k$의 분모의 $\ell$-부분이 $|H^0|$와 같다.

**직접 확인.** $k=2$이면 $\zeta(-1)=-B_2/2=-1/12$이다. 홀수 $\ell=3$이면 $(\ell-1)=2\mid2$이므로 $H^0$의 위수는 $3^{1+v_3(2)}=3$이고 $12=4\cdot3$의 $3$-부분과 같다. $\ell=5$이면 $4\nmid2$이므로 $H^0=0$이고 12에 5가 없다. 맞다.

분자 쪽은 $\mathrm{Sha}$가 맡는다. 이를 위해 (28.1.4~28.1.5) $(\ell-1)\nmid e$이면 $\mathrm{Sha}_\ell(\mathbb{Q},e)[\ell]$을 $\mathbb{Q}(\zeta_\ell)$의 유수 군으로 환원한다.

**정리 28.1.1.** $(\ell-1)\nmid e$이면 $\mathrm{Sha}_\ell(\mathbb{Q},e)[\ell]\cong\mathrm{Hom}(A^{(-e)},\mathbb{F}_\ell)$. 특히 $\mathrm{Sha}_\ell(\mathbb{Q},e)=0\iff A^{(-e)}=0$.

(여기서 $A^{(i)}$는 제27장의 고유공간이다. 증명 방법: 코호몰로지를 $G_F=\mathrm{Gal}(\mathbb{Q}_S/F)$로 제한하고 아르틴 사상으로 유수 군에 옮긴다.)

**(문제 28.1.6) 구체적 판정.** 홀수 $e\ge1$에서 $\mathrm{Sha}_\ell(\mathbb{Q},e)\ne0\iff\ell\mid\mathrm{num}(B_{e+1}/(e+1))$. 예: $\mathrm{Sha}_{691}(\mathbb{Q},11)\ne0$ ($B_{12}/12=-691/32760$의 분자가 691), $\mathrm{Sha}_{37}(\mathbb{Q},31)\ne0$ (제27장 문제 27.2.8의 $37\mid B_{32}$).

원문은 네 가지 입력을 블랙박스로 쓴다. 소울레(Soulé)의 $H^2$ 유한성, 푸아투–타테 쌍대성, 국소 쌍대성, 타테의 전역 오일러 지표 공식이다. 이를 이용해 (문제 28.1.7) $H^2(G_\ell,\mathbb{Z}_\ell(e+1))=0$이고 $\mathrm{Sha}_\ell(\mathbb{Q},e)$는 $H^2(G_{\mathbb{Q},\ell},\mathbb{Z}_\ell(e+1))$의 쌍대이다. (문제 28.1.8) $H^1(G_{\mathbb{Q},\ell},\mathbb{Z}_\ell(k))$은 $k$ 홀수이면 랭크 1, 짝수이면 랭크 0이고 꼬임 부분군은 $H^0(\mathbb{Q}_\ell/\mathbb{Z}_\ell(k))$와 같다.

**정리 28.1.2 (Mazur–Wiles).** 홀수 $e\ge1$에서

$$h_{\ell,e}(\mathbb{Q})=v_\ell\bigl(\mathrm{num}(B_{e+1}/(e+1))\bigr).$$

(원문은 이를 바이벨(Weibel)이 정리한 마주르–와일스 주 추측의 유한 레벨 결과로 쓴다.) 문제 28.1.9는 짝수 $k$에서 $|H^2|/|H^1|=|\zeta(1-k)|_\ell^{-1}$을 말하며 $k=12$, $\ell=691$에서 양변이 691이라 한다. 원문은 이것이 블로흐–카토 추측의 가장 단순한 경우라고 적는다.

### 3.2. 홀수 지표 (28.2절)

$E\subseteq\mathbb{Q}(\zeta_\ell)$이면 $\Delta_E=\mathrm{Gal}(E/\mathbb{Q})$가 $\mathrm{Sha}_\ell(E,e)$에 작용하고 지표 $\eta$별로 분해된다. $\eta(-1)=(-1)^{e+1}$이면 $\eta$를 $e$에 대해 **임계**(critical)라 하고, 임계 지표들의 합이 **마이너스 부분**이다(복소 켤레가 $(-1)^{e+1}$로 작용). (문제 28.2.1~28.2.3) $\mathrm{Sha}_\ell(\mathbb{Q}(\zeta_\ell),e)$의 마이너스 부분의 $\ell$-랭크는 $A^-$의 $\ell$-랭크와 같다.

그리고 한 정수가 모든 $\ell$을 통제한다.

**(문제 28.2.4)** 0이 아닌 정수 $Y$에 대해 $\sum_\ell v_\ell(Y)\log\ell\le\log|Y|$. (소인수분해 $Y=\prod\ell^{v_\ell}$의 로그가 $\sum v_\ell\log\ell=\log|Y|$이므로 자명하다.) 그래서 홀수 $e\ge1$에서

$$\sum_{\ell\text{ 홀수}}h_{\ell,e}(\mathbb{Q})\log\ell\le\log\Bigl|\mathrm{num}\frac{B_{e+1}}{e+1}\Bigr|.$$

**(문제 28.2.5)** $\log|\mathrm{num}(B_{2k}/2k)|\le2k\log(2k)+3$. 오일러의 $|B_{2k}|=2(2k)!\zeta(2k)/(2\pi)^{2k}$와 체비쇼프 $\prod_{p\le x}p\le4^x$를 쓴다. 곧 한 정수의 로그가 $k\log k$ 정도로 억제된다. 이것이 "소수별 오차의 총합이 작다"는 근거이다.

### 3.3. 홀수 코사이클 (28.3절)

이제 $\ell$은 임의의 소수이고 $E$는 CM 체(총실체의 순허수 이차 확대)이다. $c$는 복소 켤레, $\mathcal{O}$는 $\mathbb{Q}_\ell$의 유한 확대의 정수환, $\mathcal{O}_n=\mathcal{O}/\ell^n\mathcal{O}$이다.

**정의 28.3.1.** $\mathrm{Sha}^{\mathrm{odd}}_\ell(E,\mathcal{O};e,n)$는 다음을 만족하는 함수 $z:G_E\to\mathcal{O}_n$들의 $\mathcal{O}$-모듈이다.

(a) $z$는 국소 상수이고 $z(gh)=z(g)+\chi(g)^{-e}z(h)$.
(b) $\ell$ 밖의 소수 위의 모든 $\mathfrak{P}$에서 관성군 $I_\mathfrak{P}$ 위에서 $z=0$.
(c) $\ell$ 위의 모든 $\mathfrak{P}$에서, $e=0$이면 $I_\mathfrak{P}$ 위에서, $e>0$이면 $D_\mathfrak{P}\cap\ker\chi$ 위에서 $z=0$.
(d) $e>0$이면 $z(cgc)=-z(g)$ (홀수 조건).

이는 코사이클이고 **클래스가 아니다**(코바운더리로 나누지 않음). 원문은 $e>0$에서 이 모듈이 모든 자리에서의 국소화의 핵의 홀수 부분을 본뜬 것이고, 증명은 둘을 비교하지는 않는다고 적는다. 문제 28.3.1~28.3.2는 정의의 모양을 설명한다. 코바운더리 $z_b(g)=(\chi(g)^{-e}-1)b$는 (a)~(c)를 만족하지만 (d)는 $z_b=0$일 때만 만족한다. 또 $(c\cdot z)(g):=(-1)^ez(cgc)$를 정의하면 (d)는 $c\cdot z=(-1)^{e+1}z$와 동치이다.

**$e=0$인 경우.** (a)는 연속 준동형이고 (b),(c)는 모든 관성군에서 사라짐을 말한다. 그래서 (문제 28.3.3) 아르틴 사상에 의해 $\mathrm{Sha}^{\mathrm{odd}}_\ell(E,\mathcal{O};0,n)=\mathrm{Hom}(\mathrm{Cl}(E),\mathcal{O}_n)$이다. **(문제 28.3.4)** 유한 아벨 군 $C\cong\bigoplus\mathbb{Z}/m_i$에 대해 $\mathrm{len}\,\mathrm{Hom}(C,\mathcal{O}_n)=\sum_i\min(v_\mathcal{O}(m_i),n\,v_\mathcal{O}(\ell))\le v_\mathcal{O}(|C|)$이고, $n$이 크면 등호이다.

**(문제 28.3.5) 직접 계산.** $E=\mathbb{Q}(\sqrt{-23})$, 판별식 $-23$의 기약 원시 양정부호 이차형식은 $(1,1,6)$, $(2,\pm1,3)$으로 세 개이므로 유수 $h_E=3$이다. $\ell=3$, $\mathcal{O}=\mathbb{Z}_3$이면 $\mathrm{Hom}(\mathbb{Z}/3,\mathbb{Z}/3^n)$의 길이는 $\min(1,n)$이다 ($n=0$이면 0, $n\ge1$이면 1). $\ell\ne3$이면 $\mathrm{Hom}(\mathbb{Z}/3,\mathbb{Z}/\ell^n)=0$이다.

**정리 28.3.1.** 이로부터 $\mathrm{len}\,\mathrm{Sha}^{\mathrm{odd}}_\ell(E,\mathcal{O};0,n)\le v_\mathcal{O}(h_E)$.

**$\mathbb{Q}(\zeta_\ell)$를 $\ell$로 줄인 경우.** $E=F=\mathbb{Q}(\zeta_\ell)$, $n=1$, $e>0$이면 $\chi(g)\equiv1\pmod\ell$이어서 $z$는 준동형 $G_F\to\mathbb{F}_\ell$이고 $e$에 의존하지 않는다(문제 28.3.6). 원분 준동형 $z_{\mathrm{cyc}}(g)=(\chi(g)-1)/\ell\bmod\ell$은 (b),(c)를 만족하고 $\ell$ 위의 분해군에서 0이 아니며 $z_{\mathrm{cyc}}(cgc)=z_{\mathrm{cyc}}(g)$이므로 (d)를 위반한다(문제 28.3.7). 그래서 (문제 28.3.8~28.3.9) (d)가 $\ell$ 위의 국소 성분을 죽이고, 아르틴 사상이 $\mathrm{Sha}^{\mathrm{odd}}_\ell(F,\mathbb{Z}_\ell;e,1)\cong\mathrm{Hom}(A^-,\mathbb{F}_\ell)$를 준다.

**모든 $\ell$을 위한 하나의 정수.** 양의 꼬임 지수에 대한 한계를 원문은 입력으로 쓴다.

**정리 28.3.2.** $N\ge1$, $t\ge0$, $E\subset\mathbb{Q}(\zeta_N)$ CM 체이면 정수 $X_{\mathrm{odd}}$가 있어

$$1\le X_{\mathrm{odd}}\le2^{4(N+t+3)^{27}}h_E,$$

모든 소수 $\ell$, 모든 $\mathcal{O}$, $0\le e<t$, 모든 $n\ge0$에 대해 $\mathrm{len}\,\mathrm{Sha}^{\mathrm{odd}}_\ell(E,\mathcal{O};e,n)\le v_\mathcal{O}(X_{\mathrm{odd}})$.

$t=1$이면 $X_{\mathrm{odd}}=h_E$를 쓸 수 있다(정리 28.3.1). 가우스 합 논법은 [제29장](ch029-the-minus-part-by-gauss-sums.md)이 전개한다.

**(문제 28.3.10)** 이를 문제 28.2.4와 같은 형태로 쓰면 유한 소수 집합 $T$에 대해

$$\sum_{\ell\in T}\frac{\mathrm{len}\,\mathrm{Sha}^{\mathrm{odd}}_\ell}{v_{\mathcal{O}_{(\ell)}}(\ell)}\log\ell\le\log X_{\mathrm{odd}}\le4(N+t+3)^{27}\log2+\log h_E.$$

원문은 목표 랭크 $r$에서 증명이 $t=5r$을 취하며, 소수 $\ell$에서의 분모 오차 항이 $t\,v_\ell(X_{\mathrm{odd}})$이고 그 가중합이 $t\log X_{\mathrm{odd}}$ 이하라 적는다.

### 3.4. 돌아보기 (28.4절)

28.4.1은 아르틴 사상으로 $\mathrm{Sha}^{\mathrm{odd}}_\ell(F,\mathbb{Z}_\ell;e,1)\cong\mathrm{Hom}(A^-,\mathbb{F}_\ell)$를 증명하라는 것이고, 28.4.2는 홀수 조건 (d)를 빼면 $\ell$ 위의 분해군으로의 제한의 상이 1차원이 되고 핵이 $\mathrm{Hom}(A,\mathbb{F}_\ell)$가 됨을 보이라는 문제이다.

## 4. 직관과 비유

분모를 지우려고 약(꼬임)을 쓰면 일부 환자(코호몰로지 클래스)는 낫지 않고 남는다. 그 남은 환자의 수가 $\mathrm{Sha}$의 크기이다. 이 장은 (1) 남는 환자의 수가 베르누이 수 분자로 정확히 얼마인지 알려 주고, (2) 모든 소수 $\ell$의 병원을 합쳐도 환자 총수의 로그가 한 정수 $X_{\mathrm{odd}}$의 로그 이하라고 알려 준다.

## 5. 증명 전체에서의 위치

- 정의 28.3.1은 [제29장](ch029-the-minus-part-by-gauss-sums.md), [제104장](../part9-theorem-c/ch104-clearing-a-projection-two-classes.md), [제107장](../part9-theorem-c/ch107-the-cost-of-a-clearing-operator.md), [제108장](../part9-theorem-c/ch108-auxiliary-primes-even-classes-at-no-cost.md) 등에서 쓰인다 (원문의 "Used in" 목록).
- 정리 28.3.2는 제29장, [제103장](../part9-theorem-c/ch103-denominators-of-projections-to-lifts.md)의 정의 103.1.2 등에서 쓰이고, 정리 28.1.1과 28.1.2는 [제30장](ch030-congruence-modules.md), [제31장](ch031-eisenstein-congruences-and-selmer-classes.md), [제32장](ch032-pseudocharacters-and-the-length-bound.md)에서 쓰인다.
- 문제 28.1.1은 제32장, 28.1.2는 제29장에서 쓰인다.

## 6. 믿고 쓰는 것

- 소울레의 $H^2$ 유한성, 푸아투–타테 쌍대성, 국소 쌍대성, 타테의 오일러 지표 공식, $\ell$-코호몰로지 차원 $\le2$: 블랙박스.
- 마주르–와일스 주 추측의 유한 레벨 결과(정리 28.1.2)와 쿠머 합동.
- 정리 28.3.2는 원문이 "입력으로 쓴다"고 명시하고 가우스 합 증명은 제29장에 있다.
- Lean 대응: `New.exists_length_shaOdd_le`(정리 28.3.2), `New.length_shaOdd_zero_le_addVal_classNumber`(정리 28.3.1)는 `Lib/Cyclotomic/OddSha.lean`에 있다고 원문이 적는다.

## 7. 여담

- Ш(Sha)는 러시아 문자로, 샤파레비치(I. R. Shafarevich)를 기리는 기호이다.
- 691은 $B_{12}/12$의 분자로 나타나는 유명한 소수이고, 라마누잔의 $\tau$ 함수의 합동 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$과도 연결된다(원문 밖의 상식이다).
