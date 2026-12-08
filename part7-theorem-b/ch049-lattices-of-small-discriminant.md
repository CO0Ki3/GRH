# 제49장. 작은 판별식의 격자: 지겔 보조정리와 높이 제타 함수

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제48장. 크기, 합동 절약, 개수: 나머지 항들](ch048-size-gain-and-count-the-remaining-terms.md) · 다음 장: [제50장. 한 층을 지나는 틀](ch050-a-frame-through-one-floor.md)

| 원제 | Lattices of small discriminant: Siegel's lemma and a height zeta function |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261201T010500--lattices-of-small-discriminant__workbook.html) |
| 체감 난이도 | ★★★★☆ (가우스 정수 위의 모형 계산은 ★★★☆☆) |
| 증명에서의 역할 | 48장의 개수 정리(정리 48.3.2)의 증명. 공통 격자의 판별식의 역거듭제곱 합을 지겔 보조정리와 높이 제타 함수로 누른다. |

## 1. 개요

[제48장](ch048-size-gain-and-count-the-remaining-terms.md)의 마지막 단계는 "쌍들을 공통 격자 $L$별로 묶어 $\sum\mathrm{dsc}(L)^{-k}$를 센다"였다. 이 장은 그 합이 작다는 것을 보인다. 아이디어는 **선형대수의 기하학**이다. 부분공간 $V$의 정수 격자 $\Lambda(V)$는 판별식(= 부피의 제곱)이 작을수록 "단순한" 공간이다. 그런 공간은 그리 많지 않다. 그 개수를 세는 것이 **높이 제타 함수**(height zeta function) $\sum_V\mathrm{dsc}(V)^{-s}$의 수렴이다. 이를 위한 도구가 **지겔 보조정리**(Siegel's lemma): 판별식이 작은 부분공간은 길이가 짧은 정수 벡터들의 수직 여공간이다.

가우스 정수 $\mathbb Z[\mathrm i]$ 위에서 먼저 모형을 풀고(49.1~49.3), 이어 CM체와 아델로 확장해(49.4) 정리 48.3.2를 끝맺는다.

## 2. 배경 지식

- **격자와 판별식**: $\mathbb Z[\mathrm i]^{k'}$ 속 격자 $L$의 기저 행렬 $B$(열이 기저)에 대해 $\mathrm{dsc}(L)=\det(B^*B)$. 이는 $L$이 펼치는 평행체 부피의 제곱이다(실제로는 복소 격자의 실 공변적, 문제 49.1.2).
- **포화**(saturation): $V\cap\mathcal O^{k'}$. 격자를 "그 공간 안에서 정수 점을 전부 채운 격자"로 키운 것. $L$이 포화에서 차지하는 지수 $I=[\Lambda(V):L]$에 대해 $\mathrm{dsc}(L)=I\,\mathrm{dsc}(V)$ (문제 49.3.3).
- **민코프스키 제2정리**: 격자의 연속 최솟값 $\lambda_1\le\dots\le\lambda_d$에 대해 $\mathrm{vol}(B_d)\prod\lambda_j\le2^d\mathrm{covol}(L)$. 공의 부피는 $\mathrm{vol}(B_{2t})=\pi^t/t!$.
- **데데킨트 제타**: $\zeta_{\mathbb Q(\mathrm i)}(s)=\zeta(s)L(s,\chi_4)$.

## 3. 상세

### 3.1. 판별식과 직교 여공간 (원문 §49.1)

**(문제 49.1.1)** 좌표들이 $\mathcal O$를 생성하는 벡터 $v$(원시 벡터)에 대해 $\Lambda(\mathbb Q(\mathrm i)v)=\mathcal Ov$이고 $\mathrm{dsc}=|v|^2$. 한 개의 열이므로 $\det(B^*B)=v^*v$.

**(문제 49.1.3 직접 풀기)** $V$를 $\mathbb Q(\mathrm i)^3$에서 $v=(1,1+\mathrm i,2)^{\mathsf T}$를 지나는 직선이라 하자. $v$는 원시 벡터이고 $|v|^2=1+2+4=7$이므로 $\mathrm{dsc}(V)=7$. 수직 공간은 $v^*x=0$, 즉 $x_1+(1-\mathrm i)x_2+2x_3=0$. 열 $a=(-1+\mathrm i,1,0)^{\mathsf T}$는 $(-1+\mathrm i)+(1-\mathrm i)=0$ 이고, $b=(0,1+\mathrm i,-1)^{\mathsf T}$는 $(1-\mathrm i)(1+\mathrm i)-2=0$이다. 원문은 이 둘이 $\Lambda(V^\perp)$의 기저라고 한다. 그람 행렬: $|a|^2=2+1=3$, $|b|^2=2+1=3$, $b^*a=1-\mathrm i$이므로

$$\mathrm{dsc}(V^\perp)=\det\begin{pmatrix}3&1+\mathrm i\\1-\mathrm i&3\end{pmatrix}=9-|1-\mathrm i|^2=9-2=7 .$$

두 판별식이 같다! 이것이 문제 49.1.4의 일반 사실이다: $\mathrm{dsc}(V)=\mathrm{dsc}(V^\perp)$. 증명은 $\mathcal O^{k'}/(M\oplus P)$가 $M^\#/M$와 $P^\#/P$ 양쪽과 동일시된다는 것이고, 두 몫의 크기가 각각 $\mathrm{dsc}(M)^2$, $\mathrm{dsc}(P)^2$이다. 즉 수직 격자가 부분공간의 "높이"를 잰다.

### 3.2. 짧은 벡터와 높이 제타 (원문 §49.2)

**(문제 49.2.1)** 격자 $L$(계수 $t$)에서 $\mathbb Q(\mathrm i)$-독립인 $X_1,\dots,X_t\in L$이 존재하여

$$\prod_j|X_j|^2\le\frac{4^tt!}{\pi^t}\mathrm{covol}(L)\le(Ct)^t\mathrm{covol}(L).$$

실수 최솟값이 $\lambda_{2j-1}=\lambda_{2j}$(복소 구조 때문에 짝지어 나타남)이고 민코프스키 제2정리를 쓴다.

**(문제 49.2.2, 지겔 보조정리)** 여차원 $t\ge1$인 부분공간 $V$는 영이 아닌 정수 벡터 $X_1,\dots,X_t$의 공통 직교 여공간이고 $\prod|X_j|^2\le(Ct)^t\mathrm{dsc}(V)$. 증명: $\Lambda(V^\perp)$에 49.2.1을 적용(그리고 $\mathrm{dsc}(V)=\mathrm{dsc}(V^\perp)$).

**(문제 49.2.3, 패킹 한계)** 서로 거리가 $\lambda$ 이상인 점들의 집합에서 반지름 $R$ 공 안의 점 수는 $(1+2R/\lambda)^d$ 이하(반지름 $\lambda/2$인 열린 공들이 겹치지 않으므로). 모든 점의 노름이 $\lambda$ 이상이면 $p>d$에서 $\sum\|x\|^{-p}\le5^d\lambda^{-p}/(1-2^{d-p})$. 특히 $\mathcal O^{k'}$의 영이 아닌 벡터의 가중치 $|x|^{-2(k'+1)}$의 합이 $5^{2(k'+1)}$ 이하.

**정리 49.2.1**(높이 제타 한계). 여차원 $t$ ($1\le t\le k'$)의 부분공간들에 대해

$$\sum_{\operatorname{codim}V=t}\mathrm{dsc}(V)^{-(k'+1)}\le(Ck')^{(k'+1)t}.$$

각 $V$에 지겔 보조정리의 벡터 $t$-쌍을 하나씩 고르면 서로 다른 $V$는 서로 다른 쌍이고, 가중치 $\mathrm{dsc}(V)^{-(k'+1)}$는 개별 벡터의 가중치 $|X_j|^{-2(k'+1)}$의 곱($\times(Ck')^{k'+1}$ 상수) 이하이므로 패킹 한계로 합이 눌린다(문제 49.2.4). "부분공간은 짧은 정수 벡터로 표현되고, 짧은 정수 벡터는 많지 않다"가 요지다.

### 3.3. 부분격자와 행 조건 (원문 §49.3)

소수 아이디얼 $\mathfrak p$(노름 $q$)에 대해 법 $\mathfrak p$로의 환원에서 "임의의 영이 아닌 행이 격자 위에서 0이 되는" 확률을 본다.

**(문제 49.3.1 직접 풀기)** $k'=2$, $\mathfrak p=(2+\mathrm i)$이면 $\mathcal O/\mathfrak p=\mathbb F_5$, $q=5$이다. 계수 1 격자 $L=\mathcal O(1,2)$는 환원이 $\mathbb F_5^2$의 한 직선이므로 $r=1$, 이를 죽이는 영이 아닌 행 $(r_1,r_2)$은 $r_1+2r_2=0$의 해로 5개 중 영을 빼 $4$개. 비율은 $(q^{k'-r}-1)/(q^{k'}-1)=(5-1)/24=4/24$. $(2+\mathrm i)L$의 환원은 0이므로 모든 $24$개 행이 죽인다. 원문의 $4$와 $24$와 일치한다.

**데데킨트 제타**: $\sum_{z\ne0}|z|^{-2s}=4\zeta(s)L(s,\chi_4)$(문제 11.3.4), 각 아이디얼이 생성원 4개를 가지므로 $\zeta_{\mathbb Q(\mathrm i)}(s)=\zeta(s)L(s,\chi_4)$.

**(문제 49.3.2)** 유한 지수 부분모듈의 제타 $Z_a(s)=\sum_L[\mathcal O^a:L]^{-s}$는 마지막 좌표로 사영하면 $Z_a(s)=Z_{a-1}(s-1)\zeta_{\mathbb Q(\mathrm i)}(s)$이고 $Z_a(s)=\prod_{j=0}^{a-1}\zeta_{\mathbb Q(\mathrm i)}(s-j)$. $a=2$에서 지수 5의 부분격자 수를 직접 구해 보자. $\zeta_{\mathbb Q(\mathrm i)}(s)=\sum a(n)n^{-s}$에서 $a(1)=1$, $a(5)=2$($5=(2+\mathrm i)(2-\mathrm i)$, 노름 5인 아이디얼 두 개). $Z_2(s)=\zeta_K(s-1)\zeta_K(s)$의 $5^{-s}$ 계수는 $(n=1,m=5)$: $1\cdot a(1)\cdot a(5)=2$, $(n=5,m=1)$: $5a(5)\cdot a(1)=10$이므로 $12$. 원문의 "12" 일치. (참고: $\mathbb Z^2$에서는 $1+5=6$개, 문제 47.3.5.)

**(문제 49.3.3)** $\mathrm{dsc}(L)=I\,\mathrm{dsc}(V)$이고 $\mathrm{dsc}(L)\le H$이면 $\mathrm{dsc}(L)^{-k'}\le H^\mu\mathrm{dsc}(V)^{-(k'+1)}I^{-(a+\mu)}$.

**정리 49.3.1**(행 평균). $a=k'-t$이고 $W$를 "임의의 영 아닌 행이 죽이는, $\mathrm{dsc}\le H$인 계수 $a$ 격자 $L$에 대한 $\mathrm{dsc}(L)^{-k'}$의 합"이라 하면

$$\mathbb E\,W\le\frac{q^t}{q^{k'}-1}H^{\mu+1}Z_a(a+\mu)(Ck')^{(k'+1)t}.$$

**연습 49.3.5** (야코비 사제곱 정리로 확인하는 예). $s>2$에서 $\sum_{x\ne0}|x|^{-2s}=8(1-4^{1-s})\zeta(s)\zeta(s-1)$이고 $\mathbb Q(\mathrm i)^2$의 직선들에 대한 $\mathrm{dsc}(V)^{-s}$ 합은 $2(1-4^{1-s})\zeta(s-1)/L(s,\chi_4)$이다. $s=3$에서 $\zeta(2)=\pi^2/6$, $L(3,\chi_4)=\pi^3/32$를 대입하면

$$2\cdot\frac{15}{16}\cdot\frac{\pi^2}{6}\cdot\frac{32}{\pi^3}=\frac{2\cdot15\cdot32}{16\cdot6}\cdot\frac1\pi=\frac{10}{\pi}$$

가 되어 원문의 값 $10/\pi$와 같다.

### 3.4. 2차 모멘트의 개수 (원문 §49.4)

CM체 $E$(복소 자리 $f$개, 판별식 $D_E$, $\mathrm{rd}_E=|D_E|^{1/(2f)}$), 유한 아델 $\mathbb A_{E,f}$로 일반화한다.

- (문제 49.4.1) 격자 $L$의 $E^k$ 부분의 실 공변적은 $2^{-fa}|D_E|^{a/2}\mathrm{dsc}(L)$. $E=\mathbb Q(\mathrm i)$이면 체 인자가 1.
- (문제 49.4.2) 민코프스키 제2정리로 $E$-독립 벡터 $X_j$가 있어 $\prod\|X_j\|^{2f}\le(fa\,\mathrm{rd}_E)^{fa}\mathrm{dsc}(L)$.

**정리 49.4.1**(아델 높이 제타 한계). 임의의 유한 아델 유니터리 $u$와 정수 $t\ge0$에 대해

$$\sum_{\operatorname{codim}V=t}\mathrm{dsc}_u(V)^{-(k+1)}\le(Cfk\,\mathrm{rd}_E)^{f(k+1)t}.$$

비영 벡터 $x\in E^k\cap u\hat{\mathcal O}_E^k$에서 $x^*x$가 전적 양 대수적 정수이므로 노름이 1 이상, 따라서 $\|x\|\ge1$이고 서로 1 이상 떨어져 있다. 문제 49.2.3을 $d=2fk$, $\lambda=1$, $p=2f(k+1)$로 쓰는 것이다.

**정리 49.4.2**(한 클래스 안의 격자 합). $0\le\ell\le k$에 대해

$$\sum_c\sum_{\substack{L\subseteq\Lambda_c,\ \mathrm{rank}\,L=k-\ell\\\mathrm{dsc}(L)\le H}}\mathrm{dsc}(L)^{-k}\le\frac{n_{\mathrm{cl}}}{N^{kf}}\,\mathrm{ts}^{\ell+1}.$$

증명 개요(원문): 행 조건 "$e_{k_0}^{\mathsf T}y^{-1}u^{-1}L\subseteq\pi\hat{\mathcal O}_E$"으로 격자 조건을 읽고, 수준군 $K$가 행군 $J$에 포함됨을 이용해 클래스 대표를 옮긴다. 허용성이 코셋이 적어도 $N^{kf}/b^f$개라고 주고, 지수 $I$인 격자는 많아야 $IN^{f\ell}$개 코셋에서 행 시험을 통과한다. 지수 합은 $\mu=2\varrho+4$에서 $2^k$ 이하. 이들을 모으면 번역 합이 $N^{f\ell}H^{2\varrho+6}(Cfk\,\mathrm{rd}_E)^{f(k+1)\ell}2^k$ 이하. 이를 코셋 수로 나누고(그래서 $N^{-kf}$가 나온다) 클래스 평균 보조정리(문제 49.4.3, 우불변성)로 마무리한다. 데이터에서는 $\log_b$를 취하면 $o(kf)(\ell+1)$이라서 $\mathrm{ts}^{\ell+1}=b^{kf(\ell+1)/4}$에 눌린다.

**정리 49.4.3**(격자 위의 항 개수). $L\subseteq\Lambda_c$가 계수 $k-\ell$이고 $\mathrm{dsc}(L)\le H$이면 $L\subseteq L_\gamma$인 항의 수는 $b^{O(n^6(\ell+1)f)}$ 이하. 원문은 이를 [GL]의 개수 추정에서 가져온다.

**문제 49.4.4**: 위를 모두 모아, 쌍의 $\mathrm{dsc}^{-k}$ 합이 $\mathrm{ts}^{\ell+2}|\bar R_0|n_{\mathrm{cl}}/N^{kf}$ 이하다. 이것이 정리 48.3.2이다. (고정된 왼쪽 클래스·레이블·공통 격자에 대해 쌍의 수는 $\mathrm{ts}$ 이하, 그 다음 공통 격자들에 대해 정리 49.4.2를 쓴다.)

### 3.5. 되돌아보기 (원문 §49.5)

49.5.1은 정리 49.4.2의 증명을 재구성하라는 문제이고, 49.5.2는 가우스 모형에서 $L=\mathfrak p\mathcal O^a\oplus0$의 죽이는 행 비율과 그 포화의 비율을 비교하라는 문제다(포화가 크면 죽이는 행이 많아지고 그 증가를 지수 $I$로 흡수한다).

## 4. 직관과 비유

도서관에서 "얇은 책(작은 판별식)"이 몇 권이나 되는지 세는 문제다. 지겔 보조정리는 "얇은 책은 반드시 짧은 열쇠(짧은 정수 벡터)로 찾을 수 있다"고 말하고, 패킹 한계는 짧은 열쇠가 많지 않다고 한다. 그러므로 얇은 책들의 가중 개수(높이 제타)는 유한하고 작다. 행 시험은 책장 한 칸(법 $\mathfrak p$)에 꽂혀 있는 책을 무작위로 확인해 평균을 내는 것이다.

## 5. 증명 전체에서의 위치

- 정리 48.3.2(개수)의 증명이며, [제48장](ch048-size-gain-and-count-the-remaining-terms.md)의 쌍 부등식(정리 48.4.1)에 들어가고 47장의 띠 추정으로 이어진다.
- 문제 49.2.3의 패킹 한계는 69장과 99장에서도 쓰인다(원문 "Used in").

## 6. 믿고 쓰는 것

- 민코프스키 제2정리: [Cassels]에서 인용.
- 정리 49.4.2의 코셋 수 하한($N^{kf}/b^f$), 행 시험 통과 횟수($IN^{f\ell}$), 지수 합 $\le2^k$, 정리 49.4.3의 항 개수 상한($b^{O(\cdot)}$), 상수 $C=200$: [GL]에서 가져옴.
- 야코비 사제곱 정리 [Hirschhorn], $\zeta(2)$ [DLMF], $L(3,\chi_4)=\pi^3/32$ [Stewart]: 고전 결과.

## 7. 여담

- 지겔 보조정리는 원래 디오판토스 근사에서 "작은 정수 계수의 비자명한 해"를 보장하는 도구로 알려져 있다. 이 장은 같은 이름을 부분공간의 높이 측정에 쓴다.
- 문제 49.1.3에서 $\mathrm{dsc}(V)=\mathrm{dsc}(V^\perp)=7$이 나오는 것은 우연이 아니라 49.1.4의 일반 사실이다.
