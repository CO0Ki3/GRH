# 제27장. 분모와 스티켈베르거 원소

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제26장. 사슬을 따라 전해지는 나누어떨어짐](../part4-sizes/ch026-divisibility-along-the-chain.md) · 다음 장: [제28장. 홀수 테이트 꼬임](ch028-tate-twists-and-sha.md)

| 원제 | Denominators and the Stickelberger element |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T004000--denominators-and-sha__workbook.html) |
| 체감 난이도 | ★★★☆☆ (27.1은 고등학생도 가능, 27.2는 대수적 수론 기초가 필요) |
| 증명에서의 역할 | 선형 사상의 "분모"가 크기 대 나누어떨어짐의 비교에서 어떤 비용을 치르는지 정리하고, 분모를 소수마다 따로 줄이는 격자 모형과 원분체 유수 군의 스티켈베르거 소멸 정리를 소개한다 |

## 1. 개요

이 장은 두 부분이다. 27.1절은 정수 구조를 가진 $\mathbb{Q}$-벡터공간 사이의 선형 사상이 정수 구조를 보존하지 않을 때, 그 **분모**가 크기-나누어떨어짐 비교에서 얼마의 비용이 되는지 계산한다. 가장 쉬운 예가 다항식 미분이다. 소수마다 따로 격자를 고르면 비용이 최대공약수로 줄어든다는 격자 모형도 나온다. 27.2절은 원분체 $\mathbb{Q}(\zeta_p)$의 **유수 군**(ideal class group)의 $p$-부분을 스티켈베르거 원소로 분석해 베르누이 수와의 관계(헤르브란트–리베–마주르–와일스)를 소개한다.

왜 필요한가. 증명에서 그람 행렬식의 나누어떨어짐을 세려면 사영이나 사상의 분모를 지워야 한다. 원문은 이 장이 증명의 "분모 단계"에 해당하며 홀수 클래스(odd classes)는 제28, 29장에서 다룬다고 말한다. 원문이 인용하는 발표문의 표현으로는 "division이 필요함"과 "꼬임으로 죽일 수 없는 갈루아 코호몰로지 클래스"가 여기서 나온다.

## 2. 배경 지식

### 2.1. 정수 구조와 분모

$\mathbb{Q}$-벡터공간 위의 **정수 구조**란 격자(정수 계수 결합)이다. 선형 사상이 격자를 격자로 보내지 않으면 값에 분모가 생긴다. 예를 들어 $\mathbb{Z}$를 $\mathbb{Z}$로 보내는 사상 "2로 나누기"는 정수 구조를 보존하지 않는다. 비용은 대략 분모의 로그이다.

### 2.2. 유수 군

$K$가 수체일 때 정수환 $\mathcal{O}_K$의 아이디얼 집합을 "주 아이디얼"로 나눈 군이 **유수 군**(ideal class group) $\mathrm{Cl}(K)$이다. $\mathbb{Z}$에서는 모든 아이디얼이 주 아이디얼이라 자명하지만 일반 수체에서는 유일 인수분해가 깨지는 정도를 잰다. 군이 클수록 인수분해가 엉망이다.

### 2.3. 베르누이 수

$B_k$는 $\frac{t}{e^t-1}=\sum B_kt^k/k!$의 계수이다. $B_2=1/6$, $B_4=-1/30$ 등. 쿠머(Kummer)는 소수 $p$가 어떤 베르누이 수의 분자를 나누면 $\mathbb{Q}(\zeta_p)$의 유수 군이 $p$로 나뉘는 것을 보였다(원문은 이 방향 "정규 소수" 이야기를 배경으로 쓴다).

## 3. 상세

### 3.1. 선형 사상의 분모 (27.1절)

**정수값 다항식.** $\mathrm{Int}=\{f\in\mathbb{Q}[x]:f(\mathbb{Z})\subseteq\mathbb{Z}\}$이고 $\mathrm{Int}_n$은 차수 $\le n$인 것이다. (문제 27.1.1) 이항다항식 $\binom xk$ ($0\le k\le n$)가 $\mathrm{Int}_n$의 $\mathbb{Z}$-기저이다. 힌트: 차분 연산자 $\Delta f(x)=f(x+1)-f(x)$가 $\Delta\binom xk=\binom x{k-1}$을 만족한다.

**(원문 문제 27.1.2) 미분의 분모.** $D=d/dx$이면

$$D\binom xn=\sum_{k=1}^n\frac{(-1)^{k-1}}k\binom x{n-k}.$$

작은 확인($n=2$): $\binom x2=\frac{x(x-1)}2$이므로 $D\binom x2=x-\tfrac12=\binom x1-\tfrac12\binom x0$이다. 공식에서 $k=1$: $+\binom x1$, $k=2$: $-\tfrac12\binom x0$. 일치한다. 따라서 $D(\mathrm{Int}_2)$를 $\mathrm{Int}$ 안으로 보내는 최소 양의 정수는 $2=\mathrm{lcm}(1,2)$이다. 일반적으로 필요한 분모는 $c=\mathrm{lcm}(1,2,\dots,n)$이고, 이는 곧 $\log c=\sum_{p^a\le n}\log p$, 크기 $n$ 정도이다. (소수 정리와 같은 이야기이다.) 원문은 이를 발표문의 "나눗셈이 필요하다"는 항목에 대응시키고, 제30장이 전체 격자의 사영 분모를 합동 모듈로 모형화한다고 말한다.

**(문제 27.1.3) 국소-대역 원리.** $\mathbb{Z}_p$-격자 $\Lambda_p$들의 가족($p$ 거의 전부에서 $\mathbb{Z}_p^r$)이 있으면 $L_p=\Lambda_p$인 $\mathbb{Q}^r$의 격자 $L$이 **유일**하게 존재하고 $L=\bigcap_p(\Lambda_p\cap\mathbb{Q}^r)$이다. 예: $\Lambda_2=\frac12\mathbb{Z}_2\oplus\mathbb{Z}_2$, $\Lambda_3=\mathbb{Z}_3\oplus\frac13\mathbb{Z}_3$이면 $L=\frac12\mathbb{Z}\oplus\frac13\mathbb{Z}$. 소수별로 "여기선 2로 나누고 저기선 3으로 나누자"를 모아 하나의 격자를 만든다.

**(문제 27.1.4)** 유한 아벨 군 $T$는 $\log|T|=\sum_p\mathrm{len}_{\mathbb{Z}_p}(T\otimes\mathbb{Z}_p)\log p$이고, 격자 지수도 $\log[M:M']=\sum_p\mathrm{len}_{\mathbb{Z}_p}(M_p/M_p')\log p$이다. 곧 지수의 로그는 소수별 길이의 가중합이다.

**(문제 27.1.5) 비용의 형식.** $L,M$이 같은 랭크이고 $T:L_\mathbb{Q}\to M_\mathbb{Q}$가 단사이면 $M+T(L)$로 바꿀 때

$$\mathrm{covol}(M)\le[M+T(L):M]\,|\det T|\,\mathrm{covol}(L).$$

곧 분모의 로그 비용은 $\log[M+T(L):M]$이다. 이는 제5장 "크기 대 나누어떨어짐"의 비교에 직접 들어가는 항이다.

**(문제 27.1.6) 소수마다 따로 골라 최대공약수로.** 사상 $T_1,\dots,T_k$가 모두 쓸 만하다면 각 소수 $p$에서 지수 $\mathrm{len}((M_j)_p/M_p)$가 가장 작은 $j=j(p)$를 골라 격자 $M^*$를 만든다. 그러면 $\log[M^*:M]=\sum_p\min_j\mathrm{len}(\cdot)\log p$이다. $M=\mathbb{Z}$, $M_j=D_j^{-1}\mathbb{Z}$이면 $[M^*:M]=\gcd(D_1,\dots,D_k)$이다.

**작은 예.** $D_j=6,10,15$이다. 각각 따로는 $\log6$, $\log10$, $\log15$ 이상의 비용이지만 $\gcd(6,10,15)=1$이므로 함께 쓰면 **비용이 0**이다. (소수 2에서는 15를, 3에서는 10을, 5에서는 6을 쓴다.) 원문은 이를 발표문이 말하는 "헥케 지표들에 걸쳐 정수 구조를 붙여 최대공약수를 얻는 것"의 격자 모형이라고 소개한다.

### 3.2. 스티켈베르거 원소 (27.2절)

$p$는 홀수 소수, $F=\mathbb{Q}(\zeta_p)$, $G=\mathrm{Gal}(F/\mathbb{Q})\cong(\mathbb{Z}/p)^\times$, $\sigma_a(\zeta_p)=\zeta_p^a$이다. $A$를 $\mathrm{Cl}(F)$의 $p$-primary 부분이라 하고 **테이히뮐러 지표**(Teichmüller character) $\omega$로 고유공간 분해를 한다.

$$A=\bigoplus_{i\in\mathbb{Z}/(p-1)}A^{(i)},\qquad A^{(i)}=\{z:\sigma_az=\omega(a)^iz\},\quad\varepsilon_i=\frac1{p-1}\sum_a\omega(a)^i\sigma_a^{-1}.$$

(문제 27.2.1) $\varepsilon_i$는 직교 멱등원이고 복소 켤레 $\sigma_{-1}$은 $A^{(i)}$에 $(-1)^i$로 작용한다. 그래서 $i$ 짝수 부분 $A^+$와 홀수 부분 $A^-$로 나눈다. (문제 27.2.2) $A^{(0)}=0$이고 $A^+$는 실수 부분체 $F^+$의 유수 군 $p$-부분이다.

**스티켈베르거 원소**는 $\theta=\frac1p\sum_{a=1}^{p-1}a\,\sigma_a^{-1}\in\mathbb{Q}[G]$로 분모 $p$를 가진다. 원문은 다음을 블랙박스로 쓴다.

**정리 27.2.1 (Stickelberger).** $\beta\in\mathbb{Z}[G]$이고 $\beta\theta\in\mathbb{Z}[G]$이면 $\beta\theta$는 $\mathrm{Cl}(F)$를 소멸시킨다.

**(문제 27.2.3) 정수 꼬임.** $c$가 $p$와 서로소이면 $(c-\sigma_c)\theta=\sum_b\lfloor cb/p\rfloor\sigma_b^{-1}\in\mathbb{Z}[G]$이다. 분모 $p$를 "$c-\sigma_c$"를 곱해 지운 것이다.

**(문제 27.2.4)** $\varepsilon_i\theta=B_{1,\omega^{-i}}\varepsilon_i$ ($i\not\equiv0$)이고, $i$가 짝수이면 $B_{1,\omega^{-i}}=0$이다. ($a$와 $p-a$를 짝지으면 상쇄.) 곧 $\theta$는 짝수 부분을 보지 못하고 홀수 $i$만 본다. 여기서 $B_{1,\chi}=\frac1p\sum\chi(a)a$이다.

**직접 계산 ($p=3$).** $\theta=\frac13(1\cdot\sigma_1^{-1}+2\sigma_2^{-1})$이다. $\omega$는 $\omega(1)=1$, $\omega(2)=-1$이므로 $B_{1,\omega^{-1}}=\frac13(1\cdot1+2\cdot(-1))=-\frac13$이다. 이 값의 $3$진 부치가 $-1$이다. 이것이 **문제 27.2.5**의 주장 $v_p(B_{1,\omega^{-1}})=-1$의 가장 작은 경우이다.

**(문제 27.2.5)** 수 $c-\omega(c)^i$ ($c$는 $p$와 서로소)가 생성하는 $\mathbb{Z}_p$의 아이디얼은 $i\not\equiv1$이면 $\mathbb{Z}_p$, $i\equiv1$이면 $p\mathbb{Z}_p$이다. 이유: $c\equiv\omega(c)\pmod p$이므로 $c-\omega(c)^i\equiv c-c^i$이다. $i\not\equiv1$이면 $c^{i-1}\not\equiv1$인 $c$를 고를 수 있어 단위원이 나오고, $i\equiv1$이면 항상 $p$의 배수이다. 그래서 $i\ne1$인 홀수 $i$에서는 단위 고유값을 가진 정수 꼬임을 고를 수 있어 $A^{(i)}$가 $B_{1,\omega^{-i}}$의 분자로 소멸한다. $i=1$이면 $c=1+p$를 써서 인자 $pB_{1,\omega^{-1}}$이 단위원이 되어 $A^{(1)}=0$이다. 원문은 인자 $p$가 $\mu_p$의 위수이고 $G$가 $\omega$로 작용하는 사실에 해당한다고 설명한다.

**쿠머 합동 (27.2.1)과 문제 27.2.6.** 홀수 $i$, $3\le i\le p-2$에서 $B_{1,\omega^{-i}}\equiv B_{p-i}/(p-i)\pmod p$. 확인: $p=7$, $i=3$이면 $\omega^{-3}$은 르장드르 기호이고 $B_{1,\omega^{-3}}=\frac17(1+2\cdot1+3\cdot(-1)+4\cdot1+5\cdot(-1)+6\cdot(-1))$ 에서 르장드르 기호 값 $(1,1,-1,1,-1,-1)$이므로 $\frac17(1+2-3+4-5-6)=\frac{-7}7=-1$이다. 한편 $B_4/4=-1/120$이고 $120=7\cdot17+1\equiv1\pmod7$이므로 $-1/120\equiv-1$이다. 일치한다.

**헤르브란트(문제 27.2.7).** 홀수 $i$, $3\le i\le p-2$에서 $p\nmid B_{p-i}$이면 $A^{(i)}=0$. 증명 아이디어: 정리 27.2.1을 $\beta=c-\sigma_c$에 적용하고 $\varepsilon_i$로 사영하며 문제 27.2.5로 단위인 $c$를 고르고 (27.2.1)을 쓴다. 증명 없이 쓰는 두 입력으로 리베의 역(Ribet)과 마주르–와일스의 정확한 위수 공식이 있다.

**정리 27.2.2 (Herbrand, Ribet, Mazur–Wiles).** 홀수 $i$, $3\le i\le p-2$에서 $A^{(i)}\ne0\iff p\mid B_{p-i}$이고 $|A^{(i)}|=|B_{1,\omega^{-i}}|_p^{-1}$.

**(문제 27.2.8) 작은 소수.** $p<100$에서 $p\mid B_k$ ($k$ 짝수, $2\le k\le p-3$)인 쌍은 $(37,32),(59,44),(67,58)$뿐이다. 따라서 $A^-\ne0$인 $p<100$은 $37,59,67$이고 각각 $A^{(5)},A^{(15)},A^{(9)}$ 하나만 0이 아니다 ($i=p-k=5,15,9$).

원문은 $A^+$는 $\theta$로 보이지 않으며, 그 위수는 실수 부분체의 단위 중 원분 단위의 지수이고, $A^+=0$이라는 반디버(Vandiver) 추측이 증명되지 않았으나 $p<2^{31}$에서 확인되었다고 적는다. 증명이 홀수 부분에 집중하는 이유와 연결된다.

### 3.3. 돌아보기 (27.3절)

27.3.1은 "$p\nmid B_{p-i}$이면 $A^{(i)}=0$"를 정리 27.2.1과 쿠머 합동으로 재증명하는 문제이고, 27.3.2는 $c\equiv1\pmod p$로 제한하면 꼬임의 고유값이 어떻게 되는지를 묻는다. (그 경우 $c-\omega(c)^i\equiv1-1=0$이므로 스칼라 인자가 $p$의 배수가 되어 단위원이 될 수 없다고 예상할 수 있으나, 원문은 이를 독자의 문제로 남긴다.)

## 4. 직관과 비유

분모는 "거스름돈"이다. 한 가게(소수 $p$)가 거스름돈을 주지 못해 손해(비용)를 내는데, 여러 가게가 서로 다른 단위의 거스름돈을 가지고 있다면 가게마다 가장 유리한 쪽을 골라 쓸 수 있다. 6, 10, 15원 거스름돈은 따로는 쓸모없지만 합치면 1원 단위(비용 0)가 된다. 스티켈베르거 원소는 "분모 $p$를 정수 꼬임으로 지워서 유수 군을 죽이는 약"이다. 단위원 인자를 만들 수 있는 고유공간만 죽고, 나머지는 베르누이 수가 알려 주는 만큼 남는다.

## 5. 증명 전체에서의 위치

- 27.1절은 [제30장](ch030-congruence-modules.md)(합동 모듈과 사영의 분모), [제103장](../part9-theorem-c/ch103-denominators-of-projections-to-lifts.md) 계열의 분모 처리의 모형이다.
- 정리 27.2.2와 문제 27.2.8은 [제28장](ch028-tate-twists-and-sha.md), [제30장](ch030-congruence-modules.md), [제31장](ch031-eisenstein-congruences-and-selmer-classes.md), 문제 27.2.5는 제31장에서, 문제 27.2.3은 [제29장](ch029-the-minus-part-by-gauss-sums.md)에서, 정리 27.2.1은 [제112장](../part9-theorem-c/ch112-lengths-as-values-of-polynomials.md)에서 쓰인다.

## 6. 믿고 쓰는 것

- 스티켈베르거 정리(정리 27.2.1): 블랙박스.
- 쿠머 합동, 헤르브란트 정리, 리베의 역, 마주르–와일스 위수 공식(정리 27.2.2): 입력으로 쓴다.
- Lean 형식화의 대응: `New.Data.ClearsProjection`, `HasDenominatorsLe`, `IsDenominatorBound`는 `New/Determinant/Twist/FitTwists.lean`에 있고, `New.exists_length_shaOdd_le`는 `Lib/Cyclotomic/OddSha.lean`에 있다고 원문이 적는다.

## 7. 여담

- 스티켈베르거 정리는 1890년의 결과이고, 이 장이 쓰는 것은 현대 문헌(워싱턴의 *Introduction to Cyclotomic Fields* [Wa])의 형태이다.
- 가장 작은 비정규(irregular) 소수는 37이다(문제 27.2.8: $37\mid B_{32}$). 이 장의 표에서 가장 먼저 나오는 비정규 소수이다.
