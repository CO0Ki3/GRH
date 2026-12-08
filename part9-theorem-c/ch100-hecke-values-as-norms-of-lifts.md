# 제100장. 헤케 값은 리프트의 노름이다

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제99장. 곱이 생성한다: 봉우리, 고립, 원 평균](ch099-products-span.md) · 다음 장: [제101장. 여러 자리에서 상한이 달성된다](ch101-the-bound-is-attained-at-many-places.md)

| 원제 | Hecke values as norms of lifts |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050900--hecke-values-as-norms-of-lifts__workbook.html) |
| 체감 난이도 | ★★★★☆ (1절 계산은 ★★☆☆☆, 나머지는 대학원 수준) |
| 증명에서의 역할 | 헤케 $L$-값의 비율을 모든 $\ell$-진 자리에서 위·아래로 눌러 "높이"를 재는 데 쓰이는 도구를 마련한다 |

## 1. 개요

이 장의 질문은 "헤케 $L$-값의 비(ratio)를 어떻게 모든 $\ell$-진 자리에서 제어하는가"이다. 원문의 답은 이렇다. 위험 쌍(critical pair)에서는 $\mathrm{U}(1)$ 위 지표의 세타 리프트의 **제곱 노름**이 부분 헤케 값에 (꼬임 $\xi$에 의존하지 않는 상수)를 곱한 것과 같다. 노름은 격자합이라 정수성을 말하기 쉽다. 그래서 비율의 정수성(분모가 어디서만 생기는가)과 크기(복소 자리의 높이)를 따로 다룰 수 있다.

이 결과(정리 100.4.1)는 [제96장](ch096-the-cost-of-one-lift.md)의 높이 추정이 쓰는 비 $Z_j(1)/Z_j(\vartheta)$ 계산에 들어간다. 원문은 이 비가 $(D_{\vartheta^j}/D_1)(\mathcal H_j(\vartheta^j)/\mathcal H_j(1))^{-d_T}$ 꼴임을 이미 보였고(문제 97.3.2), 여기서는 $\mathcal H_j$ 부분을 맡는다.

## 2. 배경 지식

### 2.1. 헤케 $L$-함수와 부분 $L$-함수

디리클레 $L$-함수는 지표 $\chi$에 대한 $\sum\chi(n)n^{-s}$였다. **헤케 지표**는 수체 $E$의 아이디얼 위로 이것을 일반화한 것이고, 그 $L$-함수는 소수(소 아이디얼)마다의 오일러 곱이다. 유한 집합 $S$의 소수 인자를 빼고 만든 것이 **부분 $L$-함수** $L^S(s,\chi)$이다.

### 2.2. 위험 쌍과 행(row)

원문은 위험 쌍 $P=(\nu,z)$를 제89장에서 정의한다. 여기서는 정수 $z$ (대략 $1\le z\le t=5r$)가 $L$-함수의 평가점이고, $\nu$는 무한 자리에서 가중치 $-\mathrm{wt}_P$를 갖는 지표라고만 알면 된다. **행**(row)은 $\lambda_P(\tau)=\mathrm{wt}_P(\tau)-z\ge0$ (정의 100.2.1)이고 $|\lambda_P|=\sum_\tau\lambda_P(\tau)$.

### 2.3. 높이

제5장의 **높이**는 어떤 수가 모든 자리에서 얼마나 큰지(분모·분자의 크기)를 합친 양이다. 이 장에서는 "복소 자리의 크기 $+$ $\ell$-진 자리의 분모"를 따로 계산한다. $|y|_\iota:=|\iota(y)|_\ell$로 쓴다.

## 3. 상세

### 3.1. 헤케 값이 제곱 노름이 되는 첫 예 (원문 1절)

[제23장](../part4-sizes/ch023-definite-theta-lifts-and-norms.md)에서 두 직선 사이의 리프트 $\Theta_{(4)}$는 $c_4/4$배 곱셈이고, 문제 23.3.4에서

$$\frac{c_4^2}{16}=2100\,\vartheta_0^2(2\pi)^{-8}L(\bar\upsilon_8,8)$$

이다. 즉 노름 제곱 $c_4^2/16$이 $L$-값 $L(\bar\upsilon_8,8)$에 비례한다.

**(원문 문제 100.1.1)** $L(\bar\upsilon_8,8)=\sum_{\mathfrak a=(\alpha)}(\bar\alpha/|\alpha|)^8\,\mathrm{Nm}\,\mathfrak a^{-4}$이고 계수의 절댓값이 1이므로 $\log L(\bar\upsilon_8,8)\le\log\zeta_{\mathbb Q(i)}(4)$. 계수가 모두 절댓값 1이라 절댓값을 취해 디데킨트 제타로 위에서 눌렀다는 한 줄이다.

**유한 자리의 세 인자** (일반 지표를 계수 길이 $n$ 열로 리프트할 때, 각 자리 $w$, 잉여체 $\mathbb F_q$):

1. $\mathbb F_q^n$에서 자료(datum)의 절댓값 제곱의 평균,
2. 목표 수준의 군 안에서의 지표(index),
3. 진공합의 분모 오일러 곱에서 복원되는 $(1-q^{-n})^{-1}$.

원문의 두 계산을 직접 해 보자.

**(원문 문제 100.1.2)** $q=3,\ n=4$. 고정된 벡터 하나는 $\mathbb F_3^4$ (원소 81개)의 $1/81$이다. $\mathrm{GL}_4(\mathbb F_3)$은 영이 아닌 벡터 80개에 추이적으로 작용하므로 지표가 80이고, $(1-3^{-4})^{-1}=81/80$이다. 곱하면

$$\frac1{81}\cdot80\cdot\frac{81}{80}=1.$$

일반적으로 $q^{-n}(q^n-1)(1-q^{-n})^{-1}=1$. 세 인자가 정확히 상쇄되어 "선택된 자리 $w\mid\pi_M$"에서는 비용이 0이다.

**(원문 문제 100.1.3)** 같은 $q=3,\ n=4$에서 꼬임의 법 $Q_\xi$ 자리. 자료는 한 좌표의 잉여 지표(영으로 확장)이므로 절댓값 제곱은 그 좌표가 0이 아닌 벡터의 지시함수, 비율 $2/3$. 초평면은 $(81-1)/2=40$개이고 추이적이다. 따라서

$$\frac23\cdot40\cdot\frac{81}{80}=27=3^3.$$

일반식은 $\frac{q-1}{q}(1+q+\cdots+q^{n-1})(1-q^{-n})^{-1}=q^{n-1}$. 이 $q^{n-1}$이 뒤에서 $(\mathrm{Nm}\,Q_\xi)^{2z-1}$ 꼴로 모인다($n=2z$이므로 $q^{2z-1}$).

### 3.2. 지표의 리프트 (원문 2절)

**정의 100.2.2.** $z\ge2$인 위험 쌍 $P$와 길들인(tame) 지표 $\xi$에 대해, $\mathrm{U}(1)$ 위 상수함수 1을 계수 $2z$인 정부호 공간으로 세타 리프트한다. 자료는 무한 자리에서 각 $\tau$마다 길이 $\lambda_P(\tau)$인 행 하나의 최고 벡터, $\mathcal M$ 자리에서는 기저벡터 하나의 지시함수, $Q_\xi$ 자리에서는 $\xi$의 잉여 지표(영으로 확장), 나머지는 진공이다. 여기에 수준 지표와 $c_{\mathrm{vac}}^{2z}(\pi_Mc_{\mathrm{jet}})^{|\lambda_P|}$를 곱한 것이 $\phi_{P,\xi}$.

**(원문 문제 100.2.1)** 푸리에-폭(Fock) 공간에서 $\prod_\tau u_{\tau,1}^{\lambda_P(\tau)}$의 제곱 노름은 $\prod_\tau\lambda_P(\tau)!$. 단항식 $u^\lambda$의 노름 제곱이 $\lambda!$라는 약속이 변수별로 곱해지는 것이다. 팩토리얼이 나타나는 것이 이 증명 전반의 "크기는 팩토리얼" 모형(개요의 $u!$)과 연결된다.

세 입력(정리 91.2.1과 문제 100.1.2, 100.1.3, 100.2.1)을 합쳐서 원문은 $\xi$에 의존하지 않는 $C_P\ne0$이 있어

$$\|\phi_{P,\xi}\|^2=C_P\,L^{\mathcal M\cup Q_\xi}\bigl(z,(\nu\xi)^{-1}\bigr)\,(\mathrm{Nm}\,Q_\xi)^{2z-1}$$

임을 얻는다. 이것이 이 장의 핵심 공식이다. 노름 제곱 = 부분 헤케 값 $\times$ ($\xi$에 무관한 상수) $\times$ $(\mathrm{Nm}\,Q_\xi)^{2z-1}$. 리프트는 모든 길들인 $\xi$에서 0이 아니다.

**(원문 문제 100.2.2)** $s\ge2$ 실수일 때 $L^S(s,\chi)\ne0$이고 $\log|L^S(s,\chi)|=O(f)$. 힌트: $\zeta_E(s)\le\zeta(s)^{[E:\mathbb Q]}$로 비교한다. $s\ge2$면 오일러 곱이 절대수렴하므로 0이 될 수 없고, 크기도 체의 차수 $2f$에 비례해서만 커진다는 뜻이다.

### 3.3. 정수성과 부등식의 방향 (원문 3절)

**정의 100.3.1.** $d_P:=M^{4fz}(Md)^{|\lambda_P|}$, $\mathcal N=\prod_{w\in\mathcal M}|\mathrm{GL}_{rt}(k_w)|$일 때 **대수적 부분**을

$$\mathrm{alg}_P(\xi):=\mathcal N\,d_P^2\,\frac{\|\phi_{P,\xi}\|^2}{(\mathrm{Nm}\,Q_\xi)^{2z-1}}$$

로 정의한다. $d_P$는 세타 핵의 분모를 없애는 수다($M^{4fz}$는 유한 자료, $Md$는 행의 칸마다 미분의 분모).

원문은 모든 $\ell\nmid\mathrm{Nm}\,Q_\xi$와 $\eta:\mathbb C\to\mathbb C_\ell$에 대해 $d_P\phi_{P,\xi}$가 $\eta$에서 정수적이라는 것을 증명에서 읽어 와 사용한다("Status: read from the proof; not proved here"). 노름 제곱은 격자 합(class sum) $\|\phi\|^2=\sum_c|\Gamma_c|^{-1}\langle\phi(g_c),\phi(g_c)\rangle$이다.

**(원문 문제 100.3.1)** 정수 에르미트 행렬 $G$, $A$의 약수인 양의 정수 $\gamma_c$에 대해 $|\eta(a_{c,i})|,|\eta(\bar a_{c,i})|\le1$이면 $|\eta(A\sum_c\gamma_c^{-1}a_c^*Ga_c)|\le1$. 각 항에서 $A/\gamma_c$가 정수이므로 $\ell$-진 크기가 1을 넘을 수 없다는 계산이다. 이 문제는 [제98장](ch098-the-comparison-operator.md)에서도 쓰인다.

**(원문 문제 100.3.2)** 위 공식, $d_P\phi_{P,\xi}$의 정수성, 그람 쌍의 정수성과 안정자 차수의 나눔을 합치면 $\ell\nmid\mathrm{Nm}\,Q_\xi$에서 $|\eta(\mathrm{alg}_P(\xi))|_\ell\le1$이고, $\xi=1$에서는 모든 소수에서 성립하며 $R_P(\xi)=\mathrm{alg}_P(\xi)/\mathrm{alg}_P(1)$이다.

즉 알려진 것은 **위에서의 경계**($\mathrm{alg}$는 정수적)뿐이다. 그러나 $R_P(\xi)^{-1}=\mathrm{alg}_P(1)/\mathrm{alg}_P(\xi)$를 눌러야 하므로 $\mathrm{alg}_P(\xi)$의 **아래에서의 경계**가 필요하다. 이 방향 문제가 장의 제목 "부등식의 방향"이다.

**(원문 문제 100.3.3) 왜 정수적이라는 것만으로는 부족한가.** $y_n=(2+i)^n$은 모든 $\iota$에서 정수적이고 $\mathrm{Aut}(\mathbb C)$의 모든 $\sigma$에서 $|\sigma(y_n)|=5^{n/2}$이다. 그래도 $5$ 위의 $\iota$에서 $|2+i|_\iota=1/5$이므로 $|y_n^{-1}|_\iota=5^n$으로 역수는 크다. 직접 확인하면, $\sigma(2+i)$는 $2+i$ 또는 $2-i$이고 둘 다 절댓값 $\sqrt5$라서 $|\sigma(y_n)|=5^{n/2}$이다. $5=(2+i)(2-i)$에서 $2+i$는 5 위의 한 자리에서 "5-진 크기 $1/5$"인 수이고 그 거듭제곱 역수는 $5^n$으로 커진다. 요컨대 "정수적이고 모든 켤레의 크기도 같다"고 해서 역수가 작은 것은 아니다. 그래서 분모를 직접 센다.

### 3.4. 꼬임 없는 노름의 크기 (원문 4절)

**정의 100.4.1.** 위험 쌍 $P=(\nu,z)$가 $j$에 대해 **주(main)**이다: $m<z\le r$, $1\le j\le m$, $\nu$의 길들인 부분이 $\omega^j$, 그리고 $\kappa_j(\tau)+r-t\le\mathrm{wt}_P(\tau)\le\kappa_j(\tau)$. **빈 행**은 $z\ge2$이고 모든 $\lambda_P(\tau)=0$.

**(원문 문제 100.4.1)** $s_\infty(y)=\log y!+y\log(M/\Omega)$이면 $s_\infty(y+1)\ge s_\infty(y)$. 힌트처럼 한 칸 차이를 보면 $\log(y+1)+\log(M/\Omega)$이고 $\log(M/\Omega)>0$(문제 37.4.3)이므로 $y\ge0$에서 $\log(y+1)\ge0$과 합쳐 비음이다. 단조성이다.

**(원문 문제 100.4.2)** $P$가 $j$에 대해 주이면 $(j+\tfrac12)\Delta-t\le\lambda_P(\tau)-\kappa(\tau)\le(j+\tfrac12)\Delta$. 정의 100.4.1의 두 부등식에서 $z$를 빼고 $\kappa_j=\kappa+(j+\frac12)\Delta$를 대입하는 것이다(원문 힌트). $\Delta=2r^8$이고 $t=5r=o(\Delta)$.

**변환된 노름의 공식 (100.4.1).** $\sigma\in\mathrm{Aut}(\mathbb C)$가 $K$를 고정할 때,

$$\log\bigl|\sigma(\|\phi_{P,1}\|^2)\bigr|=c_{\sigma,z}+\delta_{\sigma,P}+\sum_\tau s_\infty(\lambda_P(\tau))+O(f).$$

이것은 증명에서 읽어 온 것이다(촐라-셀버그 공식과 CM 이론으로 격자의 공통 넓이를 계산). 팩토리얼 항 $\prod\lambda_P(\tau)!$(문제 100.2.1)과 $M^{|\lambda_P|}$, $\Omega^{-|\lambda_P|}$가 $s_\infty$ 속에 들어 있다.

**(원문 문제 100.4.3)** 모든 고정된 $c$에 대해 $x^c=o(B)$. $mk=x^{O(1)}$이고 $b$는 $x$의 모든 거듭제곱보다 크다.

**(원문 문제 100.4.4)** $P$가 $j$에 대해 주이고 $H:=\mathrm{alg}_{P_0}(1)/\|\phi_{P,1}\|^2$이면 모든 $\sigma,\iota$에서

$$\log|\sigma H|\le-\sum_\tau s_\infty(\kappa(\tau))+x^{O(1)},\qquad\bigl|H\|\phi_{P,1}\|^2\bigr|_\iota\le1.$$

따라서 상수족 $\iota\mapsto\|\phi_{P,1}\|^2$의 높이는 $-\sum_\tau s_\infty(\kappa(\tau))+o(B)$ 이하다. 아이디어: 같은 $z$에서 빈 행 쌍 $P_0=(\upsilon^{-z},z)$와 주 쌍 $P$의 변환된 로그 노름 공식을 빼면 $c_{\sigma,z}$가 소거되고, 남는 것은 $s_\infty(\lambda_P(\tau))-s_\infty(0)$ 같은 항들이다. 단조성(100.4.1)과 $\lambda_P\ge\kappa$ (100.4.2)로 이를 $s_\infty(\kappa(\tau))$로 아래서 누르면 음의 항 $-\sum s_\infty(\kappa(\tau))$가 나온다. 이 배분은 원문 힌트에 따른 구조 설명이고, 세부 부등식은 원문을 보라.

**정리 100.4.1.** $z\ge2$인 위험 쌍 $P$에 대해 (i) $R_P(\xi)=\bigl(\|\phi_{P,\xi}\|^2/(\mathrm{Nm}Q_\xi)^{2z-1}\bigr)/\|\phi_{P,1}\|^2$, (ii) $\ell\nmid\mathrm{Nm}\,Q_\xi$이면 $|\eta(\mathrm{alg}_P(\xi))|_\ell\le1$, (iii) $P$가 주이면 상수족 $\iota\mapsto\|\phi_{P,1}\|^2$의 높이는 $-\sum_\tau s_\infty(\kappa(\tau))+o(B)$ 이하이고 국소 비용은 0이다.

### 3.5. 헤케 곱은 비의 곱이다 (원문 5절)

**(원문 문제 100.5.1)** 세 교환 인자($\varnothing,+,-$; $z_\varnothing=(7m+k)/2$, $z_+=m$, $z_-=m/2$)에 대해

$$\frac{\mathcal H_j(\vartheta)}{\mathcal H_j(1)}=(\mathrm{Nm}\,Q_\vartheta)^{z_\varnothing^2+z_+^2+z_-^2}\Bigl(\prod_i\prod_{v=1}^{z_i}R_{(\nu_i,v)}(\vartheta,\epsilon_i)\Bigr)^2.$$

(b) 이 쌍들은 모두 분기(ramified)이고, $7m/2<v\le z_\varnothing$인 $k/2$개의 쌍은 $j$에 대해 주이며 나머지 지표는 $5m$개이다. 이로써 헤케 곱이 정리 100.4.1이 다루는 비들의 곱으로 환원된다. 모든 $v=1$ 자리에서 $L^S(1,\mu)\ne0$이라는 고전 사실(Lang)을 쓴다.

## 4. 직관과 비유

비율을 재려면 두 수를 같은 저울에 올려야 한다. $L$-값은 저울에 올리기 힘든 초월수 같은 것이지만, 그것이 "리프트의 길이 제곱"으로 바뀌면 격자점의 합이 되어 소수별 분모를 셀 수 있고, 복소 자리에서는 팩토리얼로 크기를 잰다. 이 장은 같은 물건을 두 개의 눈금(정수성, 크기)으로 읽을 수 있게 하는 환산표다.

## 5. 증명 전체에서의 위치

- 정리 100.4.1은 [제102장](ch102-test-forms-and-the-height-of-a-hecke-ratio.md)(헤케 비의 높이)에서 쓰이고, 정의 100.2.2는 제96장과 [제110장](ch110-twists-with-few-congruences.md)에서 인용된다. 정리 100.4.1은 제114장 보조정리 114.2.2에서도 인용된다.
- 문제 100.5.1은 제96장 문제 96.3.1에서 쓰인다.
- 상위 구조: 정리 C(그람 행렬식 하한)의 "나누어떨어짐" 쪽에 속하는 입력이다.

## 6. 믿고 쓰는 것

- $d_P\phi_{P,\xi}$의 정수성(Status: read from the proof).
- 변환된 노름의 공식 (100.4.1)(증명에서 읽음, 촐라-셀버그와 CM 이론).
- 그람 쌍의 정수성, 안정자 차수가 $\mathcal N$을 나눈다는 사실.
- $L^S(1,\mu)\ne0$ (Status: classical, Lang).
- 정리 91.2.1(노름을 와일 행렬 계수의 적분으로 표현), 빈 행 쌍 $P_0$의 존재와 분모 비용 $x^{O(1)}$.

원문은 Lean 정리 이름들(예: `ratio_eq_algPart_div`)과 대응도 길게 나열한다.

## 7. 여담

- 문제 100.3.3의 $2+i$는 가우스 정수 $\mathbb Z[i]$에서 $5=(2+i)(2-i)$로 분해되는 가장 작은 예이다.
- 촐라-셀버그 공식은 CM 타원곡선의 주기를 감마 함수 값으로 쓰는 고전 결과다.
