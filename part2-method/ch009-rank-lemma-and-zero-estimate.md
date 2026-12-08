# 제9장. 적은 이동으로 생성된다

> 상위 문서: [GRH 워크북 해설](../README.md) · 제2부 방법
> 이전 장: [제8장. 사슬과 제곱근](ch008-the-chain-and-the-square-root.md) · 다음 장: [제10장. 푸앵카레 급수와 거의 직교성](ch010-poincare-series-and-near-orthogonality.md)

| 원제 | Few translates span |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T010000--rank-lemma-and-zero-estimate__workbook.html) |
| 체감 난이도 | ★★★☆☆ (선형대수만 쓰지만 논증이 길다) |
| 증명에서의 역할 | 정리 B의 순수 선형대수 부분. 한 사상의 이동(translate)이 이차 적률 조건을 만족하면 소수의 이동만으로 목표 공간의 거의 전부가 생성된다. |

## 1. 개요

증명의 정리 B는 "이동된 사본 몇 개로 목표 공간 거의 전부를 생성할 수 있다"는 주장이다(공통 큰 그림 5번). 이 장은 그 안의 **선형대수 부분**만 뽑아 증명한다. 유한군 $\Gamma$가 공간 $T$에 작용하고, 사상 $B:S\to T$의 이동 $\rho(s)B$들이 있을 때, (1) 이들의 상의 합의 차원을 **이차 적률**로 아래에서 눌러 주는 부등식(정리 9.1.1), (2) 이차 적률 가정에서 "퍼짐"(spreading)을 이끌어 내는 정리(정리 9.3.1), (3) 퍼짐이 있으면 탐욕적으로 몇 개만 골라도 거의 다 덮는다는 정리(정리 9.4.1)를 단계적으로 증명한다. 보형형식은 이 장에 나오지 않는다. 이후 제43장 등이 이 도구를 실제 데이터에 적용한다.

## 2. 배경 지식

### 2.1. 힐베르트-슈미트 노름과 트레이스

선형사상 $A$에 대해 $\|A\|_{\mathrm{HS}}^2=\mathrm{tr}(A^*A)$는 모든 성분의 절댓값 제곱의 합이다. 행렬이면 성분 제곱합이다. **트레이스**(trace)는 대각합이다.

### 2.2. 사영과 부분공간의 차원

부분공간 $W$로의 **직교사영**(orthogonal projection) $P_W$는 $P_W^2=P_W=P_W^*$를 만족하고 $\|P_W\|_{\mathrm{HS}}^2=\dim W$이다(원문 문제 9.2.1). 고등학교식으로, 사영 행렬의 대각합은 그것이 사영하는 공간의 차원이다.

### 2.3. 랭크와 코시-슈바르츠

양의 준정부호 행렬 $Q$의 랭크는 $0$이 아닌 고윳값의 개수이고, 코시-슈바르츠 부등식으로 $(\mathrm{tr}\,Q)^2\le\mathrm{rank}(Q)\cdot\mathrm{tr}(Q^2)$이다(원문 문제 9.1.1).

## 3. 상세

### 3.1. 그람 행렬과 랭크 하한 (원문 9.1절)

내적공간 $\mathcal{H}$ 안의 사상들 $B_i:X_i\to\mathcal{H}$ ($i\in I$)과 가중치 $\gamma_i>0$를 생각한다. $Q:=\sum_i\gamma_iB_iB_i^*$, $K_i:=\gamma_iB_i^*B_i$, 그리고 **그람 행렬** $G$의 블록 $G_{ij}=\sqrt{\gamma_i\gamma_j}B_i^*B_j$이다. 핵심 사실은 $Q$와 $G$가 같은 $0$이 아닌 고윳값을 가진다는 것이다(원문 문제 9.1.3). 그러므로 $\mathrm{tr}\,Q=\sum\mathrm{tr}K_i$, $\mathrm{tr}\,Q^2=\sum_{i,j}\|G_{ij}\|^2_{\mathrm{HS}}$이다. $Q$의 상이 $\sum_iB_i(X_i)$이므로(원문 문제 9.1.2) 랭크 부등식이 다음을 준다.

> **정리 9.1.1.** $\displaystyle\dim\sum_iB_i(X_i)\ge\frac{\bigl(\sum_i\mathrm{tr}\,K_i\bigr)^2}{\sum_{i,j}\|G_{ij}\|_{\mathrm{HS}}^2}.$

**직접 계산해 보기 (원문 문제 9.1.4).** $\mathbb{C}^2$의 단위벡터 $v,w$에서 $X_1=X_2=\mathbb{C}$, $B_1(1)=v$, $B_2(1)=w$, $\gamma=1$이다. $K_1=K_2=1$이므로 $\sum\mathrm{tr}K_i=2$이고 분자는 $4$이다. 그람 행렬 $G=\begin{pmatrix}1&\langle v,w\rangle\\\langle w,v\rangle&1\end{pmatrix}$이므로 모든 성분 제곱합은 $1+1+2|\langle v,w\rangle|^2$이다. 따라서 우변은

$$\frac{4}{2+2|\langle v,w\rangle|^2}=\frac{2}{1+|\langle v,w\rangle|^2}.$$

두 벡터가 직교($\langle v,w\rangle=0$)이면 $2$, 거의 평행($|\langle v,w\rangle|\to1$)이면 $1$이다. **거의 평행한 두 직선은 대략 한 방향으로 센다.** 이 부등식은 선(line)에 대해서는 신호처리의 웰치(Welch) 경계의 한 꼴이다. 우변이 $B_i$를 조금 흔들어도 거의 변하지 않는다는 점이 중요하다(좌변인 차원은 불연속).

### 3.2. 이동과 이차 적률 (원문 9.2절)

유한군 $\Gamma$가 $T$에 유니터리하게 작용($\rho$)하고 $B:S\to T$일 때 **이차 적률**(second moment)을 $\sum_{s\in\Gamma}\|B^*\rho(s)B\|_{\mathrm{HS}}^2$로 정의한다. 이는 "$B$의 상과 그 이동 $\rho(s)B$의 상이 서로 얼마나 겹치는가"의 제곱합이다. 모든 이동 $B_s=\rho(s)B$, $\gamma_s=1$에 위의 정리를 적용하면 $G_{st}=B^*\rho(s^{-1}t)B$이고(원문 문제 9.2.2)

$$\Bigl\|\sum_s\rho(s)BB^*\rho(s)^*\Bigr\|_{\mathrm{HS}}^2=|\Gamma|\sum_{s}\|B^*\rho(s)B\|_{\mathrm{HS}}^2.$$

$B$가 등거리이고 $\dim T\cdot(\text{이차 적률})\le|\Gamma|(1+\varepsilon)(\dim S)^2$이면 모든 이동의 상이 $\dim T/(1+\varepsilon)$ 이상을 생성한다(원문 문제 9.2.3). 이것은 **모든** $|\Gamma|$개를 쓴 결과다. 목표는 적은 개수로 같은 일을 하는 것이다.

한 부분공간 $W\subseteq T$씩 보는 부등식이 중요하다(원문 문제 9.2.4).

$$\Bigl(\sum_s\|P_W\rho(s)B\|_{\mathrm{HS}}^2\Bigr)^2\le\dim W\cdot|\Gamma|\sum_s\|B^*\rho(s)B\|_{\mathrm{HS}}^2.$$

또 사영 $p$가 $\rho$와 가환이고 $pB$가 등거리이면 이차 적률의 하한 $|\Gamma|(\dim S)^2\le\dim T_0\cdot\sum_s\|B^*\rho(s)B\|^2_{\mathrm{HS}}$이 나온다(원문 문제 9.2.5; $T_0=\mathrm{im}\,p$). 즉 적률의 평균은 $(\dim S)^2/\dim T_0$ 이상이다. 가정은 이 평균이 이 값의 $(1+\varepsilon)$배 이하라는 것이다. 한마디로 **이동의 겹침이 "무작위 수준 이하로 작다"**는 가정이다.

### 3.3. 이동 하나 (원문 9.3절)

$A:S\to T$가 오차 $\varepsilon$의 **근사 등거리**(near isometry)란 모든 부분공간 $U\subseteq S$에 대해 $\dim U-\varepsilon\dim S\le\|AP_U\|_{\mathrm{HS}}^2$인 것이다. $\|A^*A-1\|_{\mathrm{HS}}^2\le\varepsilon^2\dim S$이면 성립한다(원문 문제 9.3.1).

사상족 $C_\theta:V\to Y$가 오차 $\eta$로 **퍼진다**(spreads)란, 모든 부분공간 $F\subseteq Y$ ($\alpha=\dim F/\dim Y$)에 대해 어떤 $\theta$가 있어서

$$\dim C_\theta^{-1}(F)\le\Bigl(\frac{1+\alpha}2+\eta\Bigr)\dim V$$

인 것이다. 직관: $F$가 $Y$의 $\alpha$ 비율을 차지할 때, 어떤 이동은 $V$의 $\frac{1+\alpha}{2}$ 이하만 $F$로 보낸다. 즉 $F$에 "완전히 몰리는" 이동만 있지는 않다. 무작위라면 $\alpha$ 정도겠지만 $\frac{1+\alpha}2$는 그보다 훨씬 약한 요구다.

> **정리 9.3.1.** $p$가 이동과 가환인 직교사영, $pB$가 오차 $\varepsilon$의 근사 등거리, 이차 적률 가정 (9.3.1) $\dim T_0\sum_s\|B^*\rho(s)B\|^2\le|\Gamma|(1+\varepsilon)(\dim S)^2$이 성립하면, 사상 $p\rho(s)B:S\to T_0$ ($s\in\Gamma$)은 오차 $\frac32\varepsilon$으로 퍼진다.

증명 요지: 문제 9.2.4와 산술-기하 평균 $\sqrt{ab}\le(a+b)/2$로 $\|P_W\rho(s)B\|^2_{\mathrm{HS}}\le\frac12(1+\alpha+\varepsilon)\dim S$인 $s$가 존재하고(원문 문제 9.3.2), 그 $s$에서 $\dim C_s^{-1}(W)\le(\frac{1+\alpha}{2}+\frac32\varepsilon)\dim S$이다(원문 문제 9.3.3). 계산이 길지만 새로운 아이디어는 평균과 부분집합의 비교뿐이다.

### 3.4. 탐욕적 선택 (원문 9.4절)

퍼짐이 있으면 하나씩 골라 코차원을 줄일 수 있다. $F\subseteq Y$의 **여차원**(codimension) $c(F)=\dim Y-\dim F$로 둔다. 차원 정리(원문 문제 9.4.1)는 $\dim(F+A(V))+\dim A^{-1}(F)=\dim F+\dim V$이다. 따라서 $\dim A^{-1}(F)$가 작으면 $F+A(V)$가 크다. 퍼짐을 이용하면 $c(F)>16\varepsilon\dim Y$일 때 어떤 $\theta$가

$$c\bigl(F+C_\theta(V)\bigr)\le(1-c_0)\,c(F),\qquad c_0=\frac{2\dim V}{5\dim Y}$$

를 만족한다(원문 문제 9.4.2). 이것을 $\ell$번 반복하면 여차원이 $\max(16\varepsilon,e^{-\ell c_0})\dim Y$ 이하로 줄고(문제 9.4.3, $1-c_0\le e^{-c_0}$), $\ell$을 $\log(1/16\varepsilon)/c_0$ 정도로 잡으면 다음이다.

> **정리 9.4.1.** $0<\varepsilon<1/16$이고 족이 $\frac32\varepsilon$로 퍼지면, 유한 집합 $t\subseteq\Theta$로서
> $$|t|\cdot\dim V\le\frac52\Bigl(1+\log\frac1{16\varepsilon}\Bigr)\dim Y,\qquad(1-16\varepsilon)\dim Y\le\dim\sum_{\theta\in t}C_\theta(V)$$
> 를 만족하는 것이 존재한다.

**직접 확인해 보기 (원문 문제 9.5.2).** $\Gamma=\mathbb{Z}/12$, $T=\mathbb{C}^{12}$이고 $\rho(s)$는 이동, $S=\mathbb{C}^3$, $Be_j=\delta_j$ ($j=0,1,2$)이다. $B$의 상은 점 $0,1,2$의 지시함수가 만드는 3차원 공간이고 $\rho(s)B$는 점 $s,s+1,s+2$의 것이다. 이차 적률은 $\sum_s|I\cap(I+s)|=M^2=9$로 $(9.3.1)$이 $\varepsilon=0$으로 등호이다(원문 문제 9.5.1). $\varepsilon=1/128$이면 $16\varepsilon=1/8$이므로 $(1-\frac18)\cdot12=10.5$차원 이상이 필요하고, 한 이동이 새로운 3점을 주므로 $3$개로는 $9$차원, $4$개이면 $12$차원이다. 최소 개수는 $4$이다. 정리 9.4.1의 경계는 $\frac52(1+\log8)\cdot\frac{12}{3}=10(1+\log8)\approx30.79$로 훨씬 크다. 일반 정리는 일반성의 대가로 상수를 낭비한다.

원문 문제 9.5.3은 반대 극단이다. $Be_j(x)=N^{-1/2}e^{2\pi ijx/N}$이면 모든 이동이 같은 $B(S)$를 생성하여 아무리 많이 써도 $M$차원뿐이고, 이때는 (9.3.1)이 $N\le(1+\varepsilon)M$일 때만 성립한다. 즉 이차 적률 가정이 이런 병적인 경우를 걸러 낸다.

**실제 증명에서의 대응.** 원문에 따르면 정리 B에서 $\Gamma$는 유한군 $\bar G$, $p$는 좋은 멱등원 $e_0$의 작용, $T_0$는 목표 형식의 공간(차원 $d_T$)이다(제43장). 허용 오차는 $\varepsilon=b^{-3}$이고, 얻는 이동의 개수는 $|J|\dim S\ll d_TL$ ($L=\log b$)이며 상은 여차원 $O(d_Tb^{-3})$ 이하를 남기고 $T_0$를 생성한다. $\log(1/16\varepsilon)\approx3\log b$라서 $L$이 나오는 것이다. 이 적용의 세부 추정($b^{-6}$, $b^{-4}$)은 제43장의 몫이다.

## 4. 직관과 비유

손전등 여러 개로 어두운 방을 비춘다고 하자. 손전등 하나가 비추는 영역($B(S)$)이 있고, 방향을 돌려 가며($\rho(s)$) 여러 번 비춘다. 이차 적률은 "서로 겹치는 정도의 총합"이다. 겹침이 무작위 수준 이하로 작다면, 첫 몇 번은 대부분 새 구역을 비춘다. 매번 남은 어두운 구역의 일정 비율을 밝히면 어두운 구역은 지수적으로 줄고($e^{-\ell c_0}$), $\log$ 번만 비추면 $16\varepsilon$ 정도만 남는다. 탐욕 알고리즘이 $\log$ 인수만 손해 보고 거의 최적인 이유다.

## 5. 증명 전체에서의 위치

- 정리 9.3.1과 9.4.1은 원문에서 제10장, 제43장(문제 43.5.1), 제67장, 개요에서 쓰인다고 표시되어 있다.
- 문제 9.2.2, 9.2.5, 9.3.1은 제43, 44, 66, 67장에서 쓰인다.
- 정리 B가 요구하는 "이동 개수 $\ll d_TL/\dim S$"는 최종 주 부등식 $(m\,\mathrm{rem})_+\ll faL^4$에서 $L$의 거듭제곱 인수 일부를 이룬다고 개요가 말한다.
- 이 장은 선형대수일 뿐이므로 이전 장들과 독립적이다(원문: "The rank arguments require no earlier chapter").

## 6. 믿고 쓰는 것

선형대수(스펙트럼 정리, 트레이스, 사영)만 쓴다. 외부 인용은 웰치의 경계(1974)와 단조 부분모듈러 피복에서의 탐욕 알고리즘(Wolsey 1982, 관련 참고)이다. 원문은 Lean 형식화에서 정리 9.3.1이 `New.isSpread_of_second_moment`, 정리 9.4.1이 `New.IsSpread.exists_few_le_finrank_iSup_range`에 대응한다고 밝힌다.

## 7. 여담

- 웰치의 경계는 신호 집합의 최대 교차 상관(cross-correlation)에 대한 하한으로 알려져 있다. 이 장은 그 증명 기술(랭크 대 트레이스의 코시-슈바르츠)을 그대로 쓴다.
- 원문 각주처럼 탐욕적 피복의 로그 인수는 부분모듈러 집합 피복의 고전 결과(Wolsey)와 같은 형태다.[^1]

[^1]: 매 단계 "남은 것의 일정 비율을 해결한다"는 논증은 알고리즘 분석에서 가장 흔한 로그 인수의 출처이다. 이 증명에서는 그 $\log$가 $L=\log b$로 나타난다.
