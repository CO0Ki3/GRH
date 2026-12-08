# 제102장. 시험 형식과 헤케 비의 높이

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제101장. 여러 자리에서 상한이 달성된다](ch101-the-bound-is-attained-at-many-places.md) · 다음 장: [제103장. 리프트로의 사영의 분모](ch103-denominators-of-projections-to-lifts.md)

| 원제 | Test forms and the height of a Hecke ratio |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051100--test-forms-and-the-height-of-a-hecke-ratio__workbook.html) |
| 체감 난이도 | ★★★★★ (1~2절의 작은 계산은 ★★☆☆☆) |
| 증명에서의 역할 | 헤케 비의 역수 $R_P(\theta^j_\iota)^{-1}$의 높이가 $-h_{\mathrm{dir}}+o(B)$ 이하임을 보인다 (정리 102.3.1) |

## 1. 개요

[제100장](ch100-hecke-values-as-norms-of-lifts.md)에서 헤케 값의 비 $R_P(\xi)$는 리프트의 노름 제곱의 비로 쓰였다. 정수성은 위에서의 경계($\mathrm{alg}_P(\xi)$가 정수적)만 주므로, 비의 **역수**를 누르려면 노름 $\|\phi_{P,\vartheta}\|^2$의 $\ell$-진 크기를 **아래에서** 눌러야 한다. 이 장이 그 일을 한다.

방법은 이렇다. $\phi_{P,\vartheta}$와 **시험 형식**(test form) $\Xi$를 내적한다. 내적의 크기는 [제101장](ch101-the-bound-is-attained-at-many-places.md)의 열두 벌 테일러 계수(하한이 달성된다는 정리 101.5.1)로 아래에서 잡힌다. 한편 직선 위로의 사영에서 나오는 항등식 $\langle\mathrm{pr}\,\Xi,\mathrm{pr}\,\Xi'\rangle=\langle\Xi,v\rangle\langle v,\Xi'\rangle/\|v\|^2$이, 사영의 크기 위 경계(깨끗이 하는 연산자로 얻음)와 합쳐져 $\|v\|^2$의 아래 경계를 낳는다. 결과가 정리 102.3.1이다.

## 2. 배경 지식

### 2.1. 직선 위로의 직교 사영

내적 공간 $V$에서 $0\ne v$가 정하는 직선 $\mathbb Cv$로의 직교 사영 $\mathrm{pr}$는 $\mathrm{pr}\,\Xi=\frac{\langle v,\Xi\rangle}{\|v\|^2}v$이다(원문 힌트; 첫째 자리가 켤레 선형). 고등학교에서 배우는 벡터의 정사영 $\frac{\vec a\cdot\vec v}{|\vec v|^2}\vec v$의 복소 버전이다.

### 2.2. $\ell$-진 절댓값과 사영

$\ell$-진 절댓값은 $|\ell|_\ell=1/\ell$이고, $\iota\mid\ell$는 $\mathbb C$에서 $\mathbb C_\ell$로의 동형이다. $|x|_\iota:=|\iota(x)|_\ell$로 쓴다. 정수 좌표를 가진 벡터라도 사영하면 분모(노름 제곱)가 생겨 $\ell$-진 크기가 커질 수 있다(3.1의 예).

### 2.3. 높이, 예산

제5장의 높이와 제37장의 예산 $B$ (여기서는 $B=fxbL^3/(mk)$, $L=\log b$), $h_{\mathrm{dir}}$는 앞 장들에서 정의되었다. 앞 장들의 설명을 참조하라.

## 3. 상세

### 3.1. 두 개의 시험과 한 직선 (원문 1절)

**(원문 문제 102.1.1)** $\langle\mathrm{pr}\,\Xi,\mathrm{pr}\,\Xi'\rangle=\dfrac{\langle\Xi,v\rangle\langle v,\Xi'\rangle}{\|v\|^2}$.

계산: $\mathrm{pr}\,\Xi=\frac{\langle v,\Xi\rangle}{\|v\|^2}v$이고 첫째 자리가 켤레 선형이므로 $\langle\mathrm{pr}\,\Xi,\mathrm{pr}\,\Xi'\rangle=\overline{\tfrac{\langle v,\Xi\rangle}{\|v\|^2}}\cdot\tfrac{\langle v,\Xi'\rangle}{\|v\|^2}\|v\|^2=\frac{\langle\Xi,v\rangle\langle v,\Xi'\rangle}{\|v\|^2}$. ($\|v\|^2$이 실수이고 $\overline{\langle v,\Xi\rangle}=\langle\Xi,v\rangle$.)

**(원문 문제 102.1.2) 직접 해 보기.** $V=\mathbb C^2$, $v=(1,2)$, $\Xi=(1,0)$, $\Xi'=(0,1)$이면 $\langle\Xi,v\rangle=1$, $\langle v,\Xi'\rangle=2$이므로 곱은 $2$. $\|v\|^2=1+4=5$이므로 $\langle\mathrm{pr}\,\Xi,\mathrm{pr}\,\Xi'\rangle=2/5$. 5-진 절댓값은 $|2/5|_5=5$이다. $v,\Xi,\Xi'$의 좌표가 모두 정수인데도 사영의 내적은 5-진으로 큰 값이 될 수 있다. 이것이 "사영은 분모를 만든다"는 구체적 예이다. 분모의 정체가 $\|v\|^2$이므로, 사영의 크기에 위 경계가 있으면 $\|v\|^2$는 너무 작을 수 없다.

이를 바탕으로 사영의 상한과 $\langle\Xi,v\rangle\langle v,\Xi'\rangle$의 하한에서 $|\|v\|^2|_\iota$의 하한이 나온다. $v=\phi_{P,\vartheta}$를 쓴다.

**정의 102.1.1(시험 형식).** $z\ge2$인 위험 쌍 $P$, 꼬임 $\vartheta$, 소수 $\ell$에 대해 $\phi_{P,\vartheta}$의 형식 공간의 형식 $\Xi$가 **$\ell$에 대한 시험 형식**이라는 것은 (1) 모든 $\eta:\mathbb C\to\mathbb C_\ell$에서 정수적이고, (2) 계수 1 리프트의 **거짓 리프트**(false lifts)와 직교하는 것이다(제97장 정의 97.3.2의 헤케 다항식으로 죽는 형식들). 시험 값은 $\dfrac1{\nu_wq_w^{2z-2}}$.

**정의 102.1.2(작은 비율).** 꼬임의 족 $\theta=(\theta_\iota)$이 **작은 비율**을 갖는다: (i) $\ell\nmid\mathrm{Nm}\,Q_{\theta_\iota}$, (ii) $R_P(\theta^j_\iota,\epsilon)^{-1}$의 족이 모든 $j$, 모든 분기 위험 쌍, 두 부호에서 공통 높이 경계 $x^{O(1)}$.

**정의 102.1.3(정칙).** 작은 비율에 더해, 모든 $j$에 대해 음이 아닌 실수 $\mathrm{cl}(\ell)$ ($\sum_{\ell\in P_0}\mathrm{cl}(\ell)=O(B/L^2)$)가 사영을 정리하고(제97장 정의 97.3.4), $j$에 대해 주인 모든 $P$와 시험 형식 $\Xi,\Xi'$에 대해 $|\langle\mathrm{pr}_{P,\vartheta}\Xi,\mathrm{pr}_{P,\vartheta}\Xi'\rangle|_\iota\le e^{\mathrm{cl}(\ell)}$. 이 경계는 제110장 정리 110.2.1이 준다.

### 3.2. 문자들에서 오는 큰 내적 (원문 2절)

**(원문 문제 102.2.1)** 유한 아벨 군 $\mathrm{Cl}$(위수 $N_c$)과 $\mathrm{kn}:\mathrm{Cl}\to\mathbb C$에 대해 $\mathrm{av}_\psi:=N_c^{-1}\sum_g\psi(g)\mathrm{kn}(g)$이면 $\sum_\psi\mathrm{av}_\psi=\mathrm{kn}(1)$이다. 지표의 직교성에서 $\sum_\psi\psi(g)$는 $g=1$이면 $N_c$, 아니면 $0$이기 때문이다. $\mathbb C_\ell$이 초거리(ultrametric)이므로 합의 크기가 가장 큰 항 이하이다. 따라서 어떤 $\psi$가 $|\eta(\mathrm{av}_\psi)|\ge|\eta(\mathrm{kn}(1))|$. 작은 예: $N_c=2$, $\mathrm{kn}$이 1의 지시함수면 두 $\mathrm{av}_\psi$가 모두 $1/2$이고 2-진 절댓값은 $2\ge|\mathrm{kn}(1)|_2=1$.

**(원문 문제 102.2.2)** 유한 군 $G$와 $\mathcal A_3,\mathcal A_1:G\to\mathbb C$, $L_*^{|G|}=\prod_\chi\mathcal A_3(\chi)\mathcal A_1(\chi)$이면 모든 $\psi\in G$에 대해 $\chi_3\chi_1=\psi$인 $\chi_3,\chi_1$이 있어 $|\eta(\mathcal A_3(\chi_3)\mathcal A_1(\chi_1))|\ge|\eta(L_*)|$. 곱의 크기는 가장 큰 인자 이상이라는 기하평균-최댓값 논법이다. 작은 예: $G=\{1,\psi\}$, $\mathcal A_3=(1,9)$, $\mathcal A_1=(9,1)$, $L_*=9$. $\psi$의 분해는 $(\chi_3,\chi_1)=(1,\psi)$와 $(\psi,1)$ 두 가지인데 $\mathcal A_3(1)\mathcal A_1(\psi)=1\cdot1=1$, $\mathcal A_3(\psi)\mathcal A_1(1)=9\cdot9=81$. 3-진으로 $|1|_3=1$, $|81|_3=3^{-4}$이고 $|9|_3=1/9$. 기준 $|L_*|_3=1/9$에 대해 $1\ge1/9$이므로 첫째 분해만 부등식을 만족하고 둘째는 $3^{-4}<3^{-2}$로 만족하지 않는다. 정확히 하나만 만족.

**블록 분할.** 주 쌍에서 $4\le2z-20\le t$이므로 $2z$ 좌표를 크기 $12,4,4,2z-20$ 블록으로 나눈다. 제트(jet)는 첫 블록, 꼬임은 둘째, 나머지 둘은 보조 리프트를 담는다.

**(원문 문제 102.2.3)** $T_{\mathbf h}:=\prod_\tau\dfrac{\lambda(\tau)!}{\prod_{i=1}^{12}h_{\tau,i}!}$는 $\prod_\tau(X_{\tau,1}+\cdots+X_{\tau,12})^{\lambda(\tau)}$에서 $X^{\mathbf h}$의 계수(다항정리)이므로 정수이다. 폭(Fock) 내적에서 $\|X^{\mathbf h}\|^2=\prod h_{\tau,i}!$이고 단항식들은 직교하므로 $\langle T_{\mathbf h}X^{\mathbf h},f\rangle=\prod_\tau\lambda(\tau)!\cdot a_{\mathbf h}$. 한 자리에서 $\lambda=13$, $\mathbf h=(2,1,\dots,1)$ (합 $2+11=13$)이면 $T_{\mathbf h}=13!/(2!\cdot1!^{11})=13!/2$.

**정리 102.2.1(시험 형식의 내적).** 증명에서 읽어 온 입력(정수 벡터와 점별 핵 항등식)으로 정확한 내적 공식

$$N_c^2\langle\Xi,\phi_{P,\vartheta}\rangle=c_{\mathrm{att}}\,\mathrm{alg}_{P'}(1)\,\mathrm{alg}_{\psi_3,\psi_1}R_{P'}(\vartheta)\,c_{\mathrm{kn}}\,\mathrm{av}_{\psi,g_0}$$

(식 102.2.1)을 얻고, 이로부터 $c_{\mathrm{test}}:=c_{\mathrm{att}}\mathrm{alg}_{P'}(1)L_*$에 대해 $c_{\mathrm{test}}\ne0$, $\log|\sigma(c_{\mathrm{test}})|\le o(B)$, 그리고 (102.2.2)

$$|\eta(c_{\mathrm{test}}R_{P'}(\vartheta))|\cdot\ell^{-s^{\mathrm{tot}}_{\mathrm{fin},\ell}}\le|\eta\langle\Xi,\phi_{P,\vartheta}\rangle|.$$

원문 문제 102.2.4가 이 부등식을 증명한다. 아이디어는 위의 두 보조 정리를 쓰는 것이다. (a) 정리 101.5.1에 의해 $|\eta(c_{\mathrm{kn}}\mathrm{kn}(1))|\ge\ell^{-s^{\mathrm{tot}}_{\mathrm{fin},\ell}}$이고, (b) 문제 102.2.1로 어떤 지표 $\psi$에서 $\mathrm{av}$가 $\mathrm{kn}(1)$ 이상, (c) 문제 102.2.2로 $\psi=\psi_3\psi_1$ 분해에서 $\mathrm{alg}_{\psi_3,\psi_1}$이 $|L_*|$ 이상, (d) $|\eta(N_c)|\le1$이어서 $N_c^2$ 인자를 처리. 세부는 원문을 보라.

### 3.3. 헤케 비의 높이 (원문 3절)

**(원문 문제 102.3.1)** 유한 소수 집합 $P_0$에 대해 $\sum_{p\in P_0}2s^{\mathrm{tot}}_{\mathrm{fin},p}\log p\le\sum_\tau s_{\mathrm{fin}}(\kappa(\tau),\tau)$. $p$-거듭제곱 항들이 $2s_{\mathrm{fin},p}(y,\tau)\log p$로 합산되고(문제 77.1.4) 모든 항이 음이 아니므로 일부 소수만 더한 것이 전체 이하라는 뜻이다.

**(원문 문제 102.3.2)** 정칙인 족에서는 유한 소수 집합 위의 정리 허용치 합과 공통 높이 경계가 $o(B)$이다. $B$는 $x$의 모든 거듭제곱보다 훨씬 크므로(문제 100.4.3) 다항식 크기 $x^{O(1)}$이 $o(B)$에 들어간다.

**(원문 문제 102.3.3)** 각 $\iota\mid\ell$에 대해 시험 형식 $\Xi_\iota,\Xi'_\iota$가 있어 $y_\iota:=\langle\Xi_\iota,\phi\rangle\langle\phi,\Xi'_\iota\rangle$가 $|c_{\mathrm{test}}\overline{c_{\mathrm{test}}}R_{P'}(\vartheta_\iota)^2|_\iota\ell^{-2s^{\mathrm{tot}}_{\mathrm{fin},\ell}}\le|y_\iota|_\iota$를 만족한다. 켤레 $\bar\iota=\iota\circ(\text{복소켤레})$로 두 번째 내적을 처리하므로 $|\bar u|_\iota=|u|_{\bar\iota}$ (힌트: 내적의 두 순서에 대응하는 두 사상).

**(원문 문제 102.3.4)** 문제 102.1.1의 사영 공식을 두 시험에 적용하면 $|y_\iota|_\iota=|\langle\mathrm{pr}\Xi,\mathrm{pr}\Xi'\rangle|_\iota\cdot|\|\phi\|^2|_\iota\le e^{\mathrm{cl}(\ell)}|\|\phi\|^2|_\iota$. 위 하한과 합치고 $\|\phi_{P,\vartheta}\|^2\sim R_P(\vartheta)\|\phi_{P,1}\|^2$(정리 100.4.1(i))를 쓰면

$$|H_0c_{\mathrm{test}}\overline{c_{\mathrm{test}}}R_P(\vartheta_\iota)^{-1}|_\iota\le e^{\mathrm{cl}(\ell)}\ell^{2s^{\mathrm{tot}}_{\mathrm{fin},\ell}}|\rho_\iota^{-1}|_\iota^2.$$

공통 배수 $H_0c_{\mathrm{test}}\overline{c_{\mathrm{test}}}H_\rho^2$가 높이 $-h_{\mathrm{dir}}+o(B)$ 이하를 준다. 여기서 $-h_{\mathrm{dir}}$는 문제 100.4.4의 $-\sum_\tau s_\infty(\kappa(\tau))$(복소 쪽의 크기)와 $2\sum_p s^{\mathrm{tot}}\log p$ 쪽 합이 $\sum_\tau s_{\mathrm{fin}}$로 눌린 것(문제 102.3.1)이 합쳐진 결과다. 정확한 부호와 배분은 원문을 보라.

**정리 102.3.1.** $\theta$가 정칙이고 $P$가 $j$에 대해 주이면 $\iota\mapsto R_P(\theta^j_\iota)^{-1}$의 높이는 $-h_{\mathrm{dir}}+o(B)$ 이하이다.

**(원문 문제 102.3.5)** 문제 37.4.6에서 $mkh_{\mathrm{dir}}/(UL)\to+\infty$이고 $B=U/(mk)$이므로 $B/h_{\mathrm{dir}}\to0$, 즉 $B=o(h_{\mathrm{dir}})$. 따라서 $-h_{\mathrm{dir}}+o(B)<0$. 헤케 비의 역수가 "음의 높이", 즉 실제로 작다는 결론이다.

### 3.4. 되돌아보기

원문 문제 102.4.2는 한 시험을 두 자리에 모두 쓰면 어떤 하한이 사라지는지를 묻는다. 힌트는 두 내적 중 하나를 켤레한 뒤에 $\iota$를 적용해야 한다는 것이다(그래서 $\iota$와 $\bar\iota$ 양쪽에서의 정수성이 필요하다).

## 4. 직관과 비유

어떤 소리의 크기를 직접 잴 수 없을 때, 같은 소리를 두 마이크(시험 형식 둘)로 녹음해 곱을 보고, 녹음기의 최대 감도(사영의 상한)로 나눠 원래 소리의 하한을 알아내는 방식이다. 마이크는 아무 데나 놓을 수 없고(정수성), 잡음(거짓 리프트)에는 반응하지 않도록(직교) 맞춰야 한다.

## 5. 증명 전체에서의 위치

- 정리 102.3.1은 [제96장](ch096-the-cost-of-one-lift.md)의 리프트 하나의 비용 추정에 쓰인다.
- 정의 102.1.1은 제103장([제103장](ch103-denominators-of-projections-to-lifts.md))과 제110장에서, 정의 102.1.2·102.1.3은 제89, 90, 96, 103, 110장에서 쓰인다(원문 "Used in").
- 정리 101.5.1(하한이 달성됨)과 정리 100.4.1(노름의 크기)을 잇는 다리다.

## 6. 믿고 쓰는 것

- 폭 정수 벡터와 $T_{\mathbf h}X^{\mathbf h}$ 폭 다항식(Status: read from the proof).
- 군 $G_{\mathcal M}$, 보조 쌍 $P^{(4)}_\psi$, $P^{(2z-20)}_\psi$의 존재와 알대수 부분의 크기 상한(증명에서 읽음).
- 점별 핵 항등식, 부분 클래스 합이 시험 조건을 보존한다는 사실.
- 정칙 족의 사영 경계는 제110장이 공급한다. "line estimate"는 Liu의 preprint를 인용한다.

## 7. 여담

원문 참고문헌에는 Liu의 증명 preprint와, 이 문서가 읽는 Lean 형식화(Sernau)가 있다. 정리 이름이 Lean의 `Data.heightLe_inv_ratio` 등으로 대응된다.
