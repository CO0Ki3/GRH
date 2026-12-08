# 제96장. 리프트 한 번의 비용

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 그람 행렬식의 하한
> 이전 장: [제95장. 꺾임과 보조 형식](ch095-turns-and-the-auxiliary-forms.md) · 다음 장: [제97장. 압축과 가짜 리프트](ch097-compressions-and-false-lifts.md)

| 원제 | The cost of one lift |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030800--the-cost-of-one-lift__workbook.html) |
| 체감 난이도 | ★★★★☆ (앞 장들의 정의를 알면 이 장 자체는 부등식 정리라 비교적 얇다) |
| 증명에서의 역할 | 단일 리프트의 그람 행렬식 비 $Z_j(1)/Z_j(\theta_\iota)$의 높이(height) 상한 $-d_Tkh_{\mathrm{dir}}+O(d_TkB)$를 얻는다 (정리 96.2.1) |

## 1. 개요

[제90장](ch090-the-determinant-of-a-chain.md)은 사슬 그람 행렬식의 비를 "단일 리프트의 비"들의 곱과 보정 인자로 분해했다. 이 장은 그 단일 리프트 하나의 비용을 잰다. 질문은 이렇다. 꼬임 $\theta_\iota$가 소수 $\ell$과 체 동형 $\iota:\mathbb C\to\overline{\mathbb Q}_\ell$에 따라 바뀔 때, 역수 비 $Z_j(1)/Z_j(\theta_\iota)$의 **높이**는 얼마나 큰가?

답은 정리 96.2.1이다. 높이가 $-d_Tkh_{\mathrm{dir}}+O(d_TkB)$ 이하이고, $B$는 "분모 예산"이다. 핵심은 부호이다. 예산 $B$가 방향량 $h_{\mathrm{dir}}$보다 훨씬 작아서 상한이 **음수**가 된다. 음의 높이는 "이 비 전체가 $\ell$-진으로 매우 작다(= 나누어떨어짐이 크다)"는 뜻이어서, 크기와 나누어떨어짐의 비교에서 모순을 일으킬 재료가 된다. 이 결과는 문제 89.2.4의 부피 추정에서 단일 리프트 항을 공급한다.

이 장은 이후 장들(97, 98, 100, 102)이 증명하는 결과를 입력으로 쓰고 조립만 한다. 따라서 본문이 짧고 대수적이다.

## 2. 배경 지식

### 2.1. 높이

5장 3절의 **높이**(height)는 체의 동형 $\iota$마다 정해지는 수들의 족 $y=(y_\iota)$가 "얼마나 $\ell$-진으로 크거나 작은가"를 로그 척도로 합산한 양이다. 정수 $N$이 소수 $\ell$로 많이 나누어떨어질수록 $|N|_\ell=\ell^{-v_\ell(N)}$이 작고 높이는 음수 쪽이다. 높이는 곱에 대해 더해진다(문제 5.3.2). 이는 로그의 성질 $\log(ab)=\log a+\log b$와 같은 뿌리이다.

### 2.2. 예산 $B$와 기호

원문은 $x\ggg1$에서 $L=\log b$, $B=faL^3/(mk)$를 쓴다(정의 37.4.1). 여기서 $f$는 무한 자리의 수, $a=xb$, $m$은 리프트의 수, $r$, $k$는 계수, $h_{\mathrm{dir}}$은 방향량이다. $B$를 **분모 예산**(denominator budget)이라 부르는데, 이 장에서 나오는 모든 "손해"를 $kB$ 이하로 눌러 담으려는 한도이다.

### 2.3. 앞 장들에서 가져오는 것

이 장은 5장(높이), 7장(자명한 꼬임에서의 크기와 소수마다 달라지는 꼬임에서의 값매김), 90장(분해), 89장(임계쌍), 97·98·100·102장(압축 연산자, 비교 연산자, 헤케 곱, 정칙 족)에서 결과를 가져온다. 해설에서는 이들의 정의를 다시 풀지 않는다.

## 3. 상세

### 3.1. 입력 (§96.1)

**헤케 값의 곱.** 꼬임 $\vartheta$와 $S_\vartheta=\mathcal M\cup Q_\vartheta$에 대해 세 인자로 이루어진 곱

$$\mathcal H_j(\vartheta)=\prod_{i\in\{\varnothing,+,-\}}\Bigl[\Bigl(\prod_{w\in S_\vartheta}q_w\Bigr)^{z_i^2}\prod_{n=1}^{z_i}\bigl|L^{S_\vartheta}(n,(\nu_i\vartheta^{\epsilon_i})^{-1})\bigr|^2\Bigr]$$

가 나온다(정의 97.3.1). [제93장](ch093-the-exchange-identity.md)의 교환 인수 $\mathrm{ex}_h$와 같은 모양($(\mathrm{Nm}\,S)^{h^2}\prod|L^S(n,\cdot)|^2$)이 세 번 곱해진 것임을 알 수 있다.

**비교 연산자.** 원문은 목표 공간 위의 연산자 족 $(\Upsilon_\vartheta)$를 다음 성질로 정의한다(정의 97.3.3).

1. $\mathcal H_j(\vartheta)/\mathcal H_j(1)$이 정의되고 0이 아니다.
2. 좋은 원천 형식 위의 양의 연산자 $\Upsilon^\circ$가 있어 $\langle u_{\vartheta,j}y',\Upsilon_\vartheta u_{\vartheta,j}y\rangle=\frac{\mathcal H_j(\vartheta)}{\mathcal H_j(1)}\langle y',\Upsilon^\circ y\rangle$.
3. $\Upsilon_\vartheta$는 이미지 $R_{\vartheta,j}$를 "가짜 리프트"(false lifts)에 직교하게 보낸다.
4. $\ell\nmid\mathrm{Nm}\,Q_\vartheta$이면 $\Upsilon_\vartheta$가 정수적인 형식을 보존한다.
5. 자명한 꼬임에서 $N_\sigma(\Upsilon_1y)\le\exp(CfmbL^2)N_\sigma(y)$.

**압축 행렬식.** $D_\vartheta:=\det(\mathrm{pr}_{\vartheta,j}\Upsilon_\vartheta|_{R_{\vartheta,j}})$이다. 여기서 $\mathrm{pr}$는 상(image) $R_{\vartheta,j}$로의 직교사영이다. 실수 $\mathrm{cl}(\ell)$이 사영을 "지운다"(clears)는 것은 분모를 정리해 주는 자기사상 $\Lambda$가 $|\iota(\det\Lambda)|_\ell\ge e^{-(\dim R)r\,\mathrm{cl}(\ell)}$을 만족하는 것이다.

**정칙 족.** $\ell\nmid\mathrm{Nm}\,Q_{\theta_\iota}$이고 역비 족의 높이가 $x^{O(1)}$이면 "작은 비"(small ratios)를 갖는다. 거기에 허용치 $\mathrm{cl}(\ell)$의 합이 $O(B/L^2)$이면 **정칙**(regular)이다(정의 102.1.2, 102.1.3). 정리 110.2.1이 정칙 족의 존재를, 정리 98.5.1이 각 $j$의 비교 연산자의 존재를 준다.

**입력 정리들.**

- (정리 97.3.1) 모든 비교 연산자에서 $D_\vartheta\ne0$이고 $|\iota(D_\vartheta)|_\ell\le e^{d_Tr\,\mathrm{cl}(\ell)}$, $\log|\sigma(D_1)|\le O(d_TfmbL^2)$.
- (문제 97.3.2) 꼬임 $\xi$에 대해 
$$\frac{Z_j(1)}{Z_j(\xi)}=\frac{D_{\xi^j}}{D_1}\Bigl(\frac{\mathcal H_j(\xi^j)}{\mathcal H_j(1)}\Bigr)^{-d_T}.$$
- (문제 100.5.1) $\mathcal H_j(\vartheta)/\mathcal H_j(1)$은 $(\mathrm{Nm}\,Q_\vartheta)^e$에 "$k/2$개의 main 임계쌍 $P$에서 $R_P(\vartheta,1)$"과 "$5m$개의 ramified 임계쌍에서 $R_P(\vartheta,\epsilon)$"를 곱한 것의 **제곱**이다.
- (정리 102.3.1) 정칙 족과 main 쌍 $P$에 대해 $\iota\mapsto R_P(\theta_\iota^j)^{-1}$의 높이는 $-h_{\mathrm{dir}}+o(B)$ 이하.

### 3.2. 연역 (§96.2)

등식 97.3.2가 핵심이다. 높이는 곱에 더해지므로 높이를 세 덩어리로 나눈다. $D$의 비(압축), 지수 $-d_T$의 헤케 곱, 그리고 $(\mathrm{Nm}\,Q)$의 거듭제곱(이건 정칙성에서 높이가 0 이하).

**원문 문제 96.2.1.** 압축비 $\iota\mapsto D_{\vartheta_\iota}/D_1$의 높이는 $O(d_T(fmbL^2+rB/L^2))$이다. 아르키메데스 쪽 비용이 $O(d_TfmbL^2)$이고 국소(소수들) 쪽 비용의 합이 $O(d_TrB/L^2)$이다. 후자는 $\sum_\ell\mathrm{cl}(\ell)=O(B/L^2)$와 $|\iota(D)|_\ell\le e^{d_Tr\,\mathrm{cl}(\ell)}$에서 나온다.

**원문 문제 96.2.2.** 역 헤케 곱의 비 $\bigl(\mathcal H_j(\vartheta_\iota)/\mathcal H_j(1)\bigr)^{-1}$의 높이는 $-kh_{\mathrm{dir}}+o(kB)$ 이하이다. 이유는 다음과 같다. 곱은 "제곱"이므로 각 쌍이 두 번씩 센다. main 쌍은 $k/2$개이고 각각 $-h_{\mathrm{dir}}+o(B)$이므로 기여는

$$2\cdot\tfrac k2\cdot(-h_{\mathrm{dir}}+o(B))=-kh_{\mathrm{dir}}+o(kB).$$

ramified 쌍은 $5m$개이고 각각 $x^{O(1)}$ 이하라서 총 $2\cdot5m\cdot x^{O(1)}=x^{O(1)}$이며 이것이 $o(kB)$에 흡수된다는 것이 원문 논지다(데이터에서 $m^2=O(x)$, $r\asymp k$, $L\to\infty$이고, 아래 3.3 참고). 이 항에서 음수 $-kh_{\mathrm{dir}}$이 나온다는 점이 중요하다.

**원문 문제 96.2.3.** $fmbL^2+rB/L^2=o(kB)$를 보이자. $kB=faL^3/m=fxbL^3/m$ ($a=xb$)이다. 두 항을 각각 $kB$로 나누면

$$\frac{fmbL^2}{kB}=\frac{fmbL^2\cdot m}{fxbL^3}=\frac{m^2}{xL},\qquad\frac{rB/L^2}{kB}=\frac{r}{kL^2}.$$

데이터에서 $m^2=O(x)$ (문제 37.3.3)이므로 첫째 비는 $O(1/L)\to0$, $r\asymp k$이므로 둘째 비는 $O(1/L^2)\to0$이다($L=\log b\to\infty$). 따라서 합은 $o(kB)$이다.

여기서 $m^2/x$가 $kB$ 안에서 "작다"는 조건이 곧 **리프트 수 $m$이 $\sqrt x$ 정도를 넘지 못한다**는 제약이다. [제8장](../part2-method/ch008-the-chain-and-the-square-root.md)이 설명한 제곱근 지수 $-1/2$의 바로 그 뿌리다.

**정리 96.2.1.** 정칙 족 $\theta$와 $1\le j\le m$에 대해

$$\iota\longmapsto\frac{Z_j(1)}{Z_j(\theta_\iota)}\quad\text{의 높이}\ \le\ -d_Tkh_{\mathrm{dir}}+O(d_TkB).$$

증명은 조립이다. 식 97.3.2에서 압축비의 높이는 $O(d_T\cdot o(kB))$(문제 96.2.1, 96.2.3), 헤케 곱 부분은 지수 $-d_T$를 곱하면 $d_T\cdot(-kh_{\mathrm{dir}}+o(kB))$이 된다(문제 96.2.2). 합치면 정리.

**원문 문제 96.2.4.** $BL=o(h_{\mathrm{dir}})$ (문제 37.4.6의 $mkh_{\mathrm{dir}}/(UL)\to+\infty$로부터), 특히 $BL<h_{\mathrm{dir}}$. 따라서 $d_T>0$일 때 정리 96.2.1의 상한 $-d_Tkh_{\mathrm{dir}}+O(d_TkB)=d_Tk(-h_{\mathrm{dir}}+O(B))$은 $x\ggg1$에서 **음수**이다. 힌트는 $mkBL$과 $mkh_{\mathrm{dir}}$을 비교하라는 것이다.

### 3.3. 문제 96.3.2의 변형: 예산이 정말 빠듯함을 보기

원문은 마지막에 $m=x^\theta$ ($\theta>1/2$)로 바꿔 보라고 묻는다. 위 계산을 재사용하면, 첫째 비용의 비는

$$\frac{m^2}{xL}=\frac{x^{2\theta-1}}{L},\qquad L=x^{o(1)},$$

이므로 $\theta>1/2$면 $x^{2\theta-1-o(1)}\to\infty$ 이다. 곧 아르키메데스 압축 비용 $fmbL^2$이 예산 $kB$를 $x^{2\theta-1-o(1)}$배만큼 넘어서서 증명이 깨진다. 이것이 사슬의 길이를 $m\approx\sqrt x$로 잡는 이유를 이 장의 언어로 다시 말해 준다(원문 문제 96.3.2의 질문이 정확히 이것이다).

## 4. 직관과 비유

가계부에 비유해 보자. 수입 $-d_Tkh_{\mathrm{dir}}$(헤케 값에서 오는 나누어떨어짐, 큰 음수)이 있고 지출은 압축 비용 두 종류(아르키메데스 쪽과 소수들 쪽)다. 예산 $B$는 "지출 상한"으로 정해져 있다. 이 장은 지출이 예산 안에 들어간다는 것을 확인하는 가계부 정리 작업이다. 지출이 수입의 아주 작은 일부($o(1)$배)이므로 순이익이 확실히 음수 쪽(= 큰 나누어떨어짐)에 남는다.

## 5. 증명 전체에서의 위치

- 정리 96.2.1은 문제 89.2.4의 부피 추정에서 단일 리프트 항으로 쓰인다(원문: "Used in: Chapter 89: Problem 89.3.1; Chapter 98; Chapter Overview"). 문제 96.2.1은 [제8장](../part2-method/ch008-the-chain-and-the-square-root.md)에서도 인용된다.
- 입력은 [제97장](ch097-compressions-and-false-lifts.md)(압축 연산자의 정리 97.3.1), [제98장](ch098-the-comparison-operator.md)(비교 연산자의 존재), 100장(헤케 곱 분해), 102장(정칙 족)에서 온다.
- 큰 그림에서는 "$m$번 리프트한 사슬의 나누어떨어짐 이득"이 단일 리프트 이득의 $m$배($\sum_j$)로 더해지는 부분이다.

## 6. 믿고 쓰는 것

- 정리 97.3.1, 문제 97.3.2, 문제 100.5.1, 정리 102.3.1, 정리 98.5.1, 정리 110.2.1 등 앞뒤 장들의 결과(원문: "We recall the needed statements from Chapters 97, 98, 100 and 102").
- 정칙 족의 존재는 정리 110.2.1이 준다.
- Lean 형식화 [GL]에서 이 장의 정리는 `Data.heightLe_liftDeterminant_ratio`로 표시되어 있으며 상한은 $d_Tk(BL-h_{\mathrm{dir}})$ 꼴이다.

## 7. 여담

- 이 장은 본문(§96.2)이 짧은 반면 입력 목록(§96.1)이 길다. 다른 장의 정리를 조립하는 장이기 때문이다.
- 로그 높이에서 음수는 나쁜 것이 아니라 오히려 "소수 $\ell$로 많이 나누어떨어진다"는 좋은 소식이다. 체비쇼프의 $\binom{2n}{n}$이 $(n,2n]$의 모든 소수로 나누어떨어진다는 사실과 같은 방향의 정보다.
