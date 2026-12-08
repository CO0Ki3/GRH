# 제113장. 묶인 소수

> 상위 문서: [GRH 워크북 해설](../README.md) · 제IX부 정리 C: 하한
> 이전 장: [제112장. 다항식 값으로서의 길이](ch112-lengths-as-values-of-polynomials.md) · 다음 장: [제114장. 헤케 값의 스티켈베르거 계](ch114-a-measure-for-hecke-values.md)

| 원제 | Tied primes |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T060700--tied-primes__workbook.html) |
| 체감 난이도 | ★★★★★ (113.2.2의 선형대수 예만 ★★☆☆☆) |
| 증명에서의 역할 | 지표 수준 $\ell^{h_1}$에 무관한 개수의 "묶인 소수"를 골라, 묶인 셀머 모듈의 길이를 $\mathrm{glob}+\mathrm{plc}$로 누른다(정리 113.4.1). 제112장의 명제 112.3.1의 증명이다. |

## 1. 개요

제112장에서 셀머 군의 길이를 다항식으로 쓰기 위해, 허용 가능한 소수 $Q$를 골라 거기서 분기(길들인 생성원 $s_w$)가 프로베니우스 $\mathrm{Fr}_w$에 "묶이게" 했다. 이 장은 그런 소수들이 실제로 존재하고, 그 개수가 지표 수준 $\ell^{h_1}$에 의존하지 않는 상수 $n_Q$로 눌린다는 것을 증명한다. 방법은 (1) 소수를 하나씩 더하면서 묶인 모듈의 총 길이를 줄여 나가는 "최소성" 논증, (2) 최소성이 말하는 것은 두 평가 사상 $\mathrm{ev}_{\mathrm{Fr}},\mathrm{ev}_s$ 사이의 포함 관계이고, (3) 이 포함 관계가 **쌍대 셀머 군**과 **거울 형식**(mirror form)을 통해 $\mathrm{glob}$로 길이를 눌러 준다는 것이다. 이 장은 **정리 113.4.1** 하나가 결과이다.

## 2. 배경 지식

- 제112장의 정의 112.2.1(허용 가능한 자리, 지표), 정의 112.3.1(셀머 자료), 정의 112.3.4(묶인 소수).
- **그린버그–와일즈 공식**(Greenberg–Wiles, 정리 34.1.3), 국소 쌍대성, 상호법칙(정리 34.1.4), 체보타레프(정리 34.3.1).
- $g^+=g$, $g^-=(g^c)^{-1}$.

## 3. 상세

### 3.1. 지표가 있는 소수 하나 (원문 113.1절)

문제 113.1.1~113.1.4는 소수 $w$와 지표 $\lg_w:G_E\to\mathbb{Z}/\ell^{h_1}$를 하나 고르는 일이다. 요구는 $|k_w|\equiv1\pmod{\ell^{h_1}}$, $\lg_w(s_w)=1$, $\lg_w(\mathrm{Fr}_w)=0$이다. 비결은 두 가지다.

- **문제 113.1.2**: $\mathrm{Fr}$가 프로베니우스이고 $\lg_w(\mathrm{Fr})=e'\bmod\ell^{h_1}$이면, $\mathrm{Fr}\,s_w^{-e'}$도 같은 자리의 프로베니우스이고 $\lg_w(\mathrm{Fr}\,s_w^{-e'})=e'-e'=0$. $s_w$가 관성에 있으므로 프로베니우스 성질이 바뀌지 않기 때문이다.
- **문제 113.1.3**: 체보타레프로 노름이 소수이고 $|k_w|\equiv1\pmod{\ell^{h_1}}$, $w\ne\bar w$인 자리를 찾는다. 지표 $\lg_w(\mathrm{Art}\,x)=\omega(x/\bar x)$의 $\omega$는 문제 113.1.1이 준다(원문은 [Liu]의 "distinguished auxiliary prime"의 커머 구성을 따른다고 밝힌다).

**문제 113.1.4.** 임의의 $h_1>c$에 대해 기울기가 모두 0인 $Q=\{w_*\}$가 있다(문제 113.1.3에 $g=g_0$을 대입).

### 3.2. 소수 더하기 (원문 113.2절)

**정의 113.2.1(후보).** 후보 $v$는 노름이 소수이고 $v\ne\bar v$, $\Sigma_0\cup Q$ 밖이며 $|k_v|\equiv1\pmod{\ell^{h_1}}$인 자리와 그 자료($s_v,\mathrm{Fr}_v,\lg_v$)로, $\lg_w(\mathrm{Fr}_v)$가 $w=w_*$에서 1, 그 밖에서 0이고 $T_i(\mathrm{Fr}_v^\pm)\equiv1\pmod{\ell^c}$인 것이다. $v$를 더한 묶인 모듈은 $Z^v_Q(T_i,a)\cap\ker(\mathrm{ev}_s-\mathrm{sl}_i(v)\mathrm{ev}_{\mathrm{Fr}})$이다(문제 113.2.1). 여기서 $\mathrm{ev}_s(z)=(z(s_v^+),z(s_v^-))$, $\mathrm{ev}_{\mathrm{Fr}}(z)=(z(\mathrm{Fr}_v^+),z(\mathrm{Fr}_v^-))$(정의 113.2.2).

**길들인 국소 코사이클**의 사실: 길들인 생성원에서 0이면 모든 관성에서 0이고, 프로베니우스에서도 0이면 분해군 전체에서 0이다(야생 관성은 pro-$p$, 길들인 몫은 procyclic).

**문제 113.2.2(직접 계산, 핵심 아이디어의 작은 모형).** $C=\mathbb{F}_5^2$, $\mathrm{ev}_s(u_1,u_2)=(u_1,0)$, $\mathrm{ev}_{\mathrm{Fr}}(u_1,u_2)=(2u_1,u_2)$이라 하자. $\alpha\,\mathrm{ev}_s-\mathrm{ev}_{\mathrm{Fr}}$는 $(u_1,u_2)\mapsto((\alpha-2)u_1,\,-u_2)$이고, 그 핵은 $u_2=0$이며 $(\alpha-2)u_1=0$을 만족하는 것이다. 따라서

- $\alpha\ne2$: 핵은 $\{0\}$, 원소 1개.
- $\alpha=2$: $u_1$이 자유, 원소 5개.

그래서 $\alpha=0,\dots,4$에서 $1,1,5,1,1$개이다. 한편 옛 모듈 $\ker\mathrm{ev}_s=\{u_1=0\}$은 5개 원소이고, $\ker\mathrm{ev}_s\cap\mathrm{ev}_{\mathrm{Fr}}^{-1}(\mathrm{ev}_sC)$는 ($\mathrm{ev}_{\mathrm{Fr}}(u)\in\{(a,0)\}$이려면 $u_2=0$, $\ker\mathrm{ev}_s$이려면 $u_1=0$이므로) $\{0\}$이다.

이 예가 문제 113.2.3의 요점이다. "나쁜 기울기 $\alpha$"는 유한 개(여기서는 $\alpha\equiv2$ 하나)뿐이고, 그 밖의 $\alpha$에서는 새 모듈의 길이가 $\ker\mathrm{ev}_s\cap\mathrm{ev}_{\mathrm{Fr}}^{-1}(\mathrm{ev}_sC)$의 길이 이하다. 일반 정리(문제 113.2.3): 길이 유한 모듈 $C$와 선형 사상들에 대해, $\pi$를 법으로 하는 잔여류 최대 $n'$개를 제외하면 $\mathrm{len}\ker(\alpha\,\mathrm{ev}_s-\mathrm{ev}_{\mathrm{Fr}})\le\mathrm{len}(\ker\mathrm{ev}_s\cap\mathrm{ev}_{\mathrm{Fr}}^{-1}(\mathrm{ev}_sC))$. 이것이 "기울기를 일반적으로 고르면 총 길이가 준다"의 근거다.

**총 길이.** $\mathrm{tot}(Q)=\sum_{j}\sum_{k=1}^{ce_{\mathcal{O}}}\mathrm{len}\,Z_Q(T_j,\pi^k)$로 정의한다. 문제 113.2.4는 평가 조건이 깨지면(즉 $\mathrm{ev}_{\mathrm{Fr}}(z)\notin\mathrm{ev}_sZ^v_Q$) 소수 $v$를 하나 더 넣어서 $\mathrm{tot}$를 엄격히 줄일 수 있다고 한다. 따라서 $|Q|+\mathrm{tot}(Q)\le1+\mathrm{tot}(\{w_*\})$인 것 중 $\mathrm{tot}$이 최소인 $Q$를 잡으면(문제 113.2.5), $|Q|\le1+\mathrm{tot}_\varnothing$이고 이는 $h_1$과 $w_*$에 의존하지 않는다. 그리고 최소성에서 모든 후보 $v$에 대해

$$\mathrm{ev}_{\mathrm{Fr}}Z_Q(T_i,\pi^k)\subseteq\mathrm{ev}_sZ^v_Q(T_i,\pi^k)$$

가 나온다(**명제 113.2.1**). $n_Q=1+\mathrm{tot}_\varnothing$으로 두면 된다는 것이 정리 113.4.1 아래 원문의 설명이다. 이 논증은 "하강법": 총 길이가 정수이므로 무한히 줄일 수 없고, 소수를 하나 더할 때마다 소수 개수 한 개의 비용으로 총 길이가 최소 1 줄어든다.

### 3.3. 쌍대 셀머 군 (원문 113.3절)

묶인 모듈을 코호몰로지 $H^1_{\mathcal{L}}(E,V)$에 넣고($V=\bar T_a$), 국소 조건 $\mathcal{L}_v$를 정의해서 **쌍대 셀머 군** $D=H^1_{\mathcal{L}^\perp}(E,V^*)$를 만든다. 그린버그–와일즈 공식은

$$\frac{|H^1_{\mathcal{L}}(E,V)|}{|D|}=\frac{|H^0(E,V)|}{|H^0(E,V^*)|}\prod_v\frac{|\mathcal{L}_v|}{|H^0(E_v,V)|}$$

이다. 복소 자리 하나는 $1/|V|$를 준다. 이를 계산해 $\ell$ 위의 자리에서는 $(\#\{v\mid\ell\}+f_E)\mathrm{len}V$, 원래 자리에서는 $\mathrm{plc}$ 이하, $Q'\cup\bar Q'$의 자리에서는 프로베니우스 값이 길들인 값을 정하므로 증가가 없다. 전역 불변군은 $\lambda-1$이 단위여서 사라진다. 결과: **문제 113.3.3** $\mathrm{len}Z_Q(T,a)\le\mathrm{len}D+\mathrm{plc}(T)$.

### 3.4. 거울 (원문 113.4절)

이제 $\mathrm{len}D\le\mathrm{glob}(T)$를 보여야 한다. $\mathcal{K}$를 교환자 $[g,\gamma],[g,\gamma^c]$가 생성하는 부분군이라 하자(정의 113.4.1). $z(\gamma)=0$인 코사이클에서 $z([g,\gamma])=(1-\lambda)z(g)$이고 $1-\lambda$가 가역이어서 $z(\mathcal{K})$가 $\bar T_a$를 생성한다(문제 113.4.1). **거울 형식**을

$$\mathrm{Mir}_t(h,h')=y(h')(t\,z(h))-y(h^c)(t\,z(h'^c))\in\mathbb{Q}/\mathbb{Z}$$

로 정의한다(정의 113.4.2). 후보 $v$의 프로베니우스를 $s_{w_*}h$ 근처에서 고를 수 있고(문제 113.4.2), 상호법칙이 $y(\mathrm{Fr}_v)(tz'(s_v))+y(\mathrm{Fr}_v^c)(tz'(s_v^-))=0$을 준다(문제 113.4.3). 최소성(명제 113.2.1)이 있으면 $\mathrm{Mir}_t(h,h)=0$(문제 113.4.4)이고, 그러면 $\mathrm{Mir}_t$ 전체가 0이다(문제 113.4.5. 힌트: $\mathrm{Mir}_t(hh',hh')$를 전개하고 $\lambda^2-1\in\mathcal{O}^\times$ 사용). 거울 형식이 0이면 $[b]\mapsto\eta_b$가 $D$에서 $V\to(V^*)^c$의 $G_E$-동변 사상으로의 단사 선형사상이 되어 $\mathrm{len}D\le\mathrm{glob}(T)$이다(문제 113.4.6).

**정리 113.4.1.** $c\ge0$, $2\mathrm{rk}T_i\,\mathrm{ord}_{\mathcal{O}}(\ell^c)+1<|k_{\mathcal{O}}|$이고 $W$가 $g_0$의 근방이면, 상수 $n_Q$가 있어서 모든 $h_1>c$에 대해 레벨 $\ell^{h_1}$의 묶인 소수 $Q$가 $|Q|\le n_Q$이고 $\mathrm{len}\,Z_Q(T_i,\ell^c)\le\mathrm{glob}(T_i)+\mathrm{plc}(T_i)$를 만족한다.

### 3.5. 되돌아보기 (원문 113.5절)

문제 113.5.1은 구성을 재구성하는 문제이고, 113.5.2는 왜 총 길이를 모든 깊이 $\pi^k$에 걸쳐 최소화하는지를 묻는다(힌트: 단위 좌표를 가진 코사이클이 있는 깊이를 찾을 것). 해설은 답을 쓰지 않는다.

## 4. 직관과 비유

미로(코호몰로지)에 출구(소수)를 하나씩 뚫어서 갇힌 방(셀머 군의 길이)의 수를 줄이는 게임이다. 출구 하나를 뚫는 데 비용 1이 들고, 최소성은 "더 뚫어도 방이 안 준다"는 상태이다. 방의 총수가 유한하므로 뚫는 횟수에 $h_1$과 무관한 상한이 있다. 그리고 "더 뚫어도 안 준다"는 상태에서는 거울에 비춘 두 면이 완전히 일치해서(거울 형식이 0) 남은 방의 수가 이미 전역 불변량 $\mathrm{glob}$으로 눌린다.

## 5. 증명 전체에서의 위치

- 정리 113.4.1은 제112장 명제 112.3.1(유계 묶인 소수)과 정리 112.6.1의 셀머 자료 부분, 그리고 제114장에서 쓰인다(원문 "Used in").
- 제110장의 $|Q|\le s_0/2$는 이 장의 $n_Q$로부터 $s_0=2c'(1+n_Q)$로 결정된다. [제110장](ch110-twists-with-few-congruences.md) 참고.

## 6. 믿고 쓰는 것

원문은 이 장의 증명을 다음 외부 입력 위에서 한다.

- 국소 쌍대성, 그린버그–와일즈 공식, 상호법칙, 체보타레프, 유한성 정리(NSW 정리 8.3.20)는 표준 정리로 인용한다.
- 두 핵심 논증(커머 구성에 의한 소수 선택, 쌍대 셀머 논증)은 [Liu]의 논문("distinguished auxiliary prime", "duality for the final local representation")을 따른다고 원문이 밝힌다. Lean 대응은 `exists_isTiedPrimes_card_le_and_length_le`, `New.Selmer.tilting`.

## 7. 여담

- 원문이 [Liu]로 인용하는 논문은 "GRH의 완전한 서면 증명에 관하여"라는 제목의 Hexagon 프리프린트이다.

[^1]: 문제 113.2.2의 예는 원문에 계산 결과만 있고 풀이가 없어서, 이 해설이 풀이를 직접 적었다.
