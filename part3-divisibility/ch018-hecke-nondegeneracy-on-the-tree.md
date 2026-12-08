# 제18장. 트리 위의 헤케 비퇴화

> 상위 문서: [GRH 워크북 해설](../README.md) · 제3부 비분해 소수에서의 나누어떨어짐
> 이전 장: [제17장. 높이 2인 형식군 위의 쌍](ch017-pairings-on-a-formal-group-of-height-two.md) · 다음 장: [제19장. 상한은 실제로 달성된다](ch019-the-bound-is-attained.md)

| 원제 | Hecke nondegeneracy on the tree |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T013500--hecke-nondegeneracy-on-the-tree__workbook.html) |
| 체감 난이도 | ★★★★☆ (이항계수와 쿠머 정리가 중심이라 의외로 초등적) |
| 증명에서의 역할 | 예외 소수에서 헤케 연산자의 상(image)이 전체에서 얼마나 작은지(여길이, colength)를 이항계수로 정확히 계산하는 모델. |

## 1. 개요

이 장은 $\mathrm{GL}_2$의 **트리**(tree) 위에서, 한 꼭짓점(격자)의 이웃들 위 값을 정규화해서 더한 **헤케 연산자**의 상(image)이 전체 공간 안에서 얼마나 작은지를 잰다. 잔여체의 크기를 $Q=p^f$라 할 때 $Q>k$(무게 $k$)이면 기초 소인수 분해 정보인 **기본 약수**(elementary divisor)가 이항계수의 $p$-값매김으로 정확히 표현되고, 쿠머 정리가 그것을 $\lfloor\log_pk\rfloor$ 이하로 잡아 준다(정리 18.5.1). 원문은 이 계산이 증명 본체의 77장에서 예외 소수 $p<x_1$에 대해 쓰이는 논증의 한 꼭짓점 모델이라고 설명한다. 증명 본체의 정리 84.4.1(기본 약수 정리)은 이 장의 정리의 "모델"이지 특수 경우가 아니다.

## 2. 배경 지식

### 2.1. 트리와 격자

국소체 $K$(여기서는 $\mathbb{Q}_p$의 불분기 확대, 정수환 $W$, 잔여체 $\mathbb{F}_Q$) 위의 **격자**(lattice)는 $K^2$ 안의 계수 2 자유 $W$-부분가군이다. 격자의 동치류(상수배 무시)를 꼭짓점으로 하고, 한 격자 $L$의 **원천**(source) $L''$($pL\subset L''\subset L$, $L/L''\cong\mathbb{F}_Q$)의 동치류를 이웃으로 하면 트리가 된다. $\mathrm{GL}_2$의 이 트리를 비유하면, 각 꼭짓점에서 $Q+1$개의 가지가 뻗어 나가는 무한한 나무이다.

**직접 계산 (원문 문제 18.1.1).** 원천은 $L/pL\cong\mathbb{F}_Q^2$의 직선과 일대일 대응한다. 직선의 개수는 영이 아닌 벡터 $Q^2-1$개를 직선 하나당 $Q-1$개씩 묶으면 $(Q^2-1)/(Q-1)=Q+1$이다. 예컨대 $Q=2$이면 직선 3개, $Q=3$이면 4개이다.

### 2.2. 기본 약수

$W$ 위 자유 가군 $H$와 같은 계수의 부분가군 $S$에는 $H$의 기저 $h_i$가 있어 $S=\bigoplus p^{e_i}Wh_i$이다($e_i$는 유일). 길이 $\operatorname{length}H/S=\sum e_i$이다. 정수의 "$\mathbb{Z}$-모듈 $\mathbb{Z}^t$의 부분군은 대각 모양 기저를 가진다"는 스미스 표준형 정리의 $p$진 버전이다.

### 2.3. 쿠머 정리

$v_p\binom nj$은 $p$진법으로 $j$와 $n-j$를 더할 때의 **올림(carry) 횟수**이다. 예컨대 $\binom63=20$에서 $p=3$: $3=10_3$, $3=10_3$을 더하면 $20_3$, 올림 없음, $v_3(20)=0$ ✓. $\binom62=15$: $2=2_3$, $4=11_3$이므로 일의 자리에서 $2+1=3$이 되어 올림이 1번 일어나고, $v_3(15)=1$ ✓.

## 3. 상세

### 3.1. 트리와 정수형 (원문 18.1절)

$V$를 $K^2$ 위의 $k$차 동차 다항함수 공간이라 하고, 격자 $L$에 대해 $H(L)=\operatorname{Sym}^k(L^\vee)=\bigoplus_{j=0}^kWx^{k-j}y^j$로 둔다. $L''\subset L$이면 $H(L)\subset H(L'')$이고(문제 18.1.2), 원천 $L''$에 대해 $H(L'')/H(L)$의 기본 약수는 $1,p,\dots,p^k$, 길이는 $k(k+1)/2$이다(18.1.3). **형식**(form)은 격자에서 $V$로 가는 함수 $F$로, $F(L)\in H(L)$이면 정수적이다. 헤케 연산자 $(TF)(L)=\sum_{L''}F(L'')$ ($Q+1$개 원천에 대한 합)와 $Y=p^kT$로 두고

$$S(L)=\sum_{L''}p^kH(L'')\subset H(L)$$

이라 하면 $Y$는 정수형을 정수형으로 보내고 그 상이 정확히 $S(L)$이다(18.1.4). 문제 18.1.5는 $S(L)=\sum_M\operatorname{Sym}^k(M)$ ($pL^\vee\subset M\subset L^\vee$, $L^\vee/M\cong\mathbb{F}_Q$)로 바꿔 쓴다. **손실**(loss) $=\operatorname{length}H(L)/S(L)$이다. 원천 하나는 $k(k+1)/2$를 낭비하지만 $Q+1$개가 합치면 얼마나 줄어드는가가 질문이다.

**직접 계산 (원문 문제 18.1.6의 일부).** $k=1$이면 $S(L)=H(L)$, 곧 손실 0이다. 이는 정리 18.5.1의 $\varepsilon_j$ 공식에서 $k=1$일 때 $\varepsilon_0=\min(1,0)=0$, $\varepsilon_1=\min(0,\dots)=0$으로 확인된다. $Q=2,k=2$에서는 원문이 $S(L)=Wx^2+2Wxy+Wy^2$라고 적고 있다.

### 3.2. 기본 약수 계산 도구 (원문 18.2절)

문제 18.2.1: 행렬 $A$의 $l\times l$ 소행렬식의 최소 값매김이 $e_1+\cdots+e_l$이다. 18.2.2: $e_i\le D$인 개수는 "증인" $s_b\in S$와 "검사" $\varphi_a$로 $\varphi_a(s_b)=p^D\delta_{ab}$가 되는 최대 $\nu$이다. 18.2.4는 합동식 $A\equiv A'\pmod{p^T}$이면 $\min(e_i,T)$가 같다고 하여, $p^T$ 아래에서만 계산하면 충분함을 말한다.

### 3.3. 쿠머 정리 (원문 18.3절)

문제 18.3.1: $v_p\binom nj=(s_p(j)+s_p(n-j)-s_p(n))/(p-1)$. 문제 18.3.2: $1\le j\le n$이면 $v_p\binom nj\le\lfloor\log_pn\rfloor-v_p(j)$, 특히 $p^{v_p\binom nj}\le n$. 18.3.3: $\binom{Q-1}j$는 모두 $p$와 서로소이고 $v_p\binom{p^m}j=m-v_p(j)$($0<j<p^m$)라 18.3.2는 날카롭다.

### 3.4. 폭(Fock) 형식 (원문 18.4절)

$\langle F,G\rangle=\sum_mF_mG_m\,m!$로 정의한 이 형식은 [제12장](ch012-fock-model-and-theta-intertwiners.md)의 폭 공간 내적(복소 켤레만 뺀 것)과 같은 꼴이다. $\langle x_sF,G\rangle=\langle F,\partial_sG\rangle$이고 $\langle F,G\rangle=(F(\partial)G)(0)$(문제 18.4.1). 문제 18.4.2: $k$차 동차 $F$에 대해 $\langle(ax+by)^k,F\rangle=k!\,F(a,b)$이다. 확인: $k=1$, $F=cx+dy$이면 $\langle ax+by,F\rangle=ac+bd=F(a,b)$ ✓.

문제 18.4.3: $H^\sharp:=\{G:\langle G,F\rangle\in k!W\ \forall F\in H\}=\bigoplus_j\binom kjWx^{k-j}y^j$이고 $p^{\lfloor\log_pk\rfloor}H\subset H^\sharp\subset H$이다.

### 3.5. 한 꼭짓점에서의 상 (원문 18.5절)

문제 18.5.1: $Q>k$이면 $\{\lambda^k:\lambda\in L^\vee\}$의 $W$-생성 공간은 $H(L)^\sharp$이다(반데르몬드 행렬과 테이히뮐러 대표원을 씀). 문제 18.5.2는 각 $M_\alpha=W(x+\alpha y)+pL^\vee$에 대해 $\operatorname{Sym}^k(M_\alpha)$를 $(x+\alpha y)^{k-i}(py)^i$로 생성하고, 이를 모든 $\alpha$에 대해 합치면 $\bigoplus_{j\ge i}\binom{k-i}{j-i}Wx^{k-j}y^j$를 얻는다.

**정리 18.5.1.** $Q>k$이면 $S(L)=\bigoplus_{j=0}^kp^{\varepsilon_j}Wx^{k-j}y^j$이고

$$\varepsilon_j=\min\Big(k-j,\ \min_{0\le i\le j}\Big(i+v_p\binom{k-i}{j-i}\Big)\Big)$$

이다. 특히 $\varepsilon_j\le\min(j,k-j,v_p\binom kj)\le\lfloor\log_pk\rfloor$이므로 $p^{\lfloor\log_pk\rfloor}H(L)\subset S(L)$이고 손실은 $\sum_jv_p\binom kj$ 이하이다.

**직접 계산 ($p=3$, $k=6$, 원문 문제 18.5.3).** 공식에 넣는다.

- $j=0$: $\min(6,\ 0+v_3\binom60)=\min(6,0)=0$.
- $j=1$: $i=0$이면 $v_3\binom61=v_3(6)=1$, $i=1$이면 $1+v_3\binom50=1$. $\min(5,1)=1$.
- $j=2$: $i=0$: $v_3(15)=1$, $i=1$: $1+v_3(5)=1$, $i=2$: $2+0=2$. $\min(4,1)=1$.
- $j=3$: $i=0$: $v_3(20)=0$이므로 0.
- 대칭($\varepsilon_j=\varepsilon_{k-j}$, 문제 18.5.3)으로 $j=4,5,6$은 $1,1,0$.

결과 $0,1,1,0,1,1,0$으로 원문과 같고, 손실은 합 $4$이다. 반면 $\sum_jv_3\binom6j=0+1+1+0+1+1+0=4$로 이 경우에는 일치한다. $p=2$, $k=8$에서는 $\varepsilon_j=0,1,1,1,1,1,1,1,0$이라 손실이 7이고 $\sum_jv_2\binom8j=17$이 되어 훨씬 작다(원문). 즉 지수는 이항계수 값매김보다 strictly 작을 수 있다.

**$Q\le k$일 때** (문제 18.5.4): 이웃이 너무 적어 손실이 $k-Q$ 이상이고 고정된 $Q$에서는 $k$에 대해 이차로 커진다(원문의 수치: $Q=2,k=15$의 스미스 표준형 지수열 $0,0,0,1,1,1,\dots,5$, 손실 35).

### 3.6. 상이 어디에 "올라 있나" (원문 18.6절)

**$p^u$를 법으로 $c$ 여길이까지 전사**("onto modulo $p^u$ up to colength $c$")라는 개념을 정의한다. 문제 18.6.2: $Q>k$이고 $UH(L)=S(L)$이면 $U$가 $H(L)$에 법 $p^u$로 여길이 $c$까지 전사일 필요충분조건은 $c\ge\sum_j\min(\varepsilon_j,u)$이다. $p=3,k=6$이면 최소 $c$는 4. 문제 18.6.3: 이런 연산자 둘의 곱은 여길이가 더해진다. 이로써 $Y_{\mathfrak M}^m$의 거듭제곱 상의 여길이를 $m\sum l_v$로 통제하는 방법이 준비된다.

### 3.7. 기본 약수 정리와의 관계 (원문 18.7절)

기본 약수 정리(정리 84.4.1)는 84장에서 서술되며 증명은 예외 소수에서만 필요하다. 원문은 정리 18.5.1이 그것의 모델이라고 한다. Lean의 `IsOntoUpToColength` 등과 대응한다. 이 장 이후(제20장부터)는 주기, 질량, 세타 리프트의 노름 등으로 넘어간다.

## 4. 직관과 비유

각 꼭짓점의 이웃 $Q+1$명이 각자 "제한된 정보"를 갖고 있다. 한 명의 이웃이 주는 부분 공간은 전체에서 $p$의 제곱들로 크게 쪼그라든다($1,p,\dots,p^k$). 그러나 이웃이 충분히 많으면($Q>k$) 서로 다른 방향의 정보가 합쳐져서 쪼그라든 정도가 이항계수의 올림 횟수 정도(로그 수준)로 줄어든다. 여러 사람이 각자 흐릿한 사진을 갖고 있어도 겹쳐 보면 선명해지는 것과 비슷하다. 이웃이 모자라면($Q\le k$) 겹쳐도 여전히 흐리다.

## 5. 증명 전체에서의 위치

원문은 정리 18.5.1이 84장과 이 장의 되돌아보기 문제에서 쓰인다고 표시한다. 본 증명에서 세타 리프트 사슬은 $Y_{\mathfrak M}^m S_\eta$와 $p^{j_p}S_\eta$ 위에서의 값매김 하한과 이 둘의 합에 대한 여길이 평가를 필요로 하고(77장 예외 소수 $p<x_1$), 이 장은 단일 인자 $Y_v$에 대한 평가의 모델이다. 이 장은 제3부(비분해 소수에서의 나누어떨어짐)의 마지막 기술적 부품이다.

## 6. 믿고 쓰는 것

- 기본 약수 정리, 쿠머 정리(인용).
- 트리에 대한 세르의 책.
- 기본 약수 정리 84.4.1은 이 장에서 쓰지 않는다. 원문이 "모델이지 특수 경우가 아니다"라고 명시한다.

## 7. 여담

- 쿠머(Ernst Kummer)의 1852년 논문이 출처로 인용된다. 올림 횟수로 이항계수의 소인수를 센다는 아이디어는 학부 정수론 수업에서도 자주 나오는 단골 메뉴이다.
- 폭 공간의 내적 $\langle x^m,x^{m'}\rangle=m!\delta_{mm'}$는 [제12장](ch012-fock-model-and-theta-intertwiners.md)의 $\|z^n\|^2=n!/\pi^n$과 같은 정체이다. 이 장에서는 $\pi$를 떼 낸 형태다.
