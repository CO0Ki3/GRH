# 제115장. 표현에서 셀머 자료로

> 상위 문서: [GRH 워크북 해설](../README.md) · 제IX부 정리 C: 하한
> 이전 장: [제114장. 헤케 값의 스티켈베르거 계](ch114-a-measure-for-hecke-values.md) · 다음 장: [부록 S1. 곡선에 대한 리만 가설의 부호만 쓰는 증명](../side-series/s1-sign-only-proof-for-curves.md)

| 원제 | From a representation to a Selmer datum |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T081300--from-a-representation-to-a-selmer-datum__workbook.html) |
| 체감 난이도 | ★★★★★ (115.1절의 수치 예만 ★★☆☆☆) |
| 증명에서의 역할 | 주 합 유사(main-summand-like) 표현에 셀머 자료를 입히고 세 항의 크기를 $fr'n_\ell$로 눌러(정리 115.3.1), 작은 꼬임 정리(정리 110.1.1)에서 꼬임 정리(정리 110.1.2)를 조립한다. |

## 1. 개요

[제110장](ch110-twists-with-few-congruences.md)의 꼬임 정리를 증명하려면 (i) 각 갈루아 표현에 셀머 자료(제112장 정의 112.3.1)를 붙이고 그 한계 $\mathrm{bd}$를 계산해야 하고, (ii) 그 자료들과 제114장의 스티켈베르거 계통에 작은 꼬임 정리를 적용해야 한다. 이 장은 둘 다 한다. 115.1절은 계수 1의 경우에 길이 계산을 예시하고, 115.2~115.3절은 일반 격자에서 세 항 $\mathrm{glob},\mathrm{plc},\mathrm{inr}$을 위에서 눌러 정리 115.3.1을 증명하며, 115.4절은 모든 조각을 이어 붙여 정리 110.1.2를 완성한다.

## 2. 배경 지식

- **주 합 유사 표현**(main-summand-like, 정의 103.1.7): 정리 C의 입력으로 등장하는 $\ell$-진 표현의 부류. 랭크 $r'$, 무한 자리 수 $f$, 가능한 $t'$, 호지–테이트 무게 등이 붙는다. 이 해설은 정의를 풀지 않고 이 장이 쓰는 성질만 언급한다.
- **격자**: $\mathcal{O}$-자유 가군으로 $G_E$-안정한 것. 연속 표현의 상은 콤팩트하므로 충분히 큰 $\mathcal{O}$ 위에서 안정 격자를 항상 가진다(원문이 [BGP]를 인용).
- **결정(crystalline) 코사이클**과 그 계수(제35장). $\ell$ 위의 국소 조건을 준다.
- **$\mathcal{N}$**: 선택한 자리들에서 $\prod|\mathrm{GL}_{rt}(k_w)|$ (제39장). $n_\ell=\mathrm{val}_\ell(\mathcal{N})$.

## 3. 상세

### 3.1. 계수 1 계산 (원문 115.1절)

$\ell=3$, $\mathcal{O}\supseteq\mathbb{Z}_3[i]$에서 연속 지표 $\chi:G_E\to\mathcal{O}^\times$를 계수 1 격자로 본다. **문제 115.1.1**은 켤레 쌍대로의 동변 사상이 $\chi(g)-\chi_{\mathrm{cyc}}(g^c)\chi((g^c)^{-1})$ 모든 차이로 죽는 $\mathcal{O}/a$의 원소에 대응한다고 한다. **문제 115.1.2**는 $\chi(g^c)\chi(g)=\chi_{\mathrm{cyc}}(g)^{-(j_0-1)}$이면 이 길이의 상한이 $\min_g\mathrm{val}_3(\chi_{\mathrm{cyc}}(g)^{j_0}-1)$임을 보인다.

**직접 계산(문제 115.1.3).** $\chi_{\mathrm{cyc}}(G_E)=\mathbb{Z}_3^\times$일 때 $\min_{u\in\mathbb{Z}_3^\times}\mathrm{val}_3(u^{j_0}-1)$을 $j_0=1,2,3,4,6$에서 구하자.

- $j_0=1$: $u=2$이면 $u-1=1$, 값매김 0. 최소 0.
- $j_0=2$: 3으로 나뉘지 않는 $u$는 $u\equiv\pm1\pmod3$이므로 $u^2\equiv1\pmod3$, 값매김 $\ge1$. $u=2$에서 $3$이므로 정확히 1.
- $j_0=3$: $u=2$에서 $2^3-1=7$, 값매김 0.
- $j_0=4$: $u=2$에서 $15=3\cdot5$, 값매김 1. ($u^4-1=(u^2-1)(u^2+1)$에서 앞 인수가 이미 3으로 나뉘고, $u^2+1\equiv2\pmod 3$이라 더 나뉘지 않으므로 하한도 1.)
- $j_0=6$: $u=2$에서 $63=9\cdot7$, 값매김 2. ($u^6-1=(u^3-1)(u^3+1)$이고 $u\equiv1$이면 $u^3-1$은 3으로 한 번 이상, $u\equiv-1$이면 $u^3+1$이 한 번 이상 나뉘며 다른 인수는 3과 서로소이므로 최소 1, 한편 $u^6-1=(u^2-1)(u^4+u^2+1)$이고 $u^4+u^2+1\equiv3\equiv0\pmod 3$이어서 추가 1을 얻어 최소 2.)

결과가 순서대로 $0,1,0,1,2$로, 원문과 같다. $u=7$에서는 $6,48,342,2400,117648$의 3-값매김이 $1,1,2,1,2$, $u=19$에서는 $2,2,3,2,3$이다. 이 최솟값은 원문이 지적하듯 유한위수 꼬임의 셀머 한계에서의 Zhang의 수 $\nu_\ell$과 같은 형태이다.

**문제 115.1.4~115.1.5.** $\mathbb{Q}_7$ 위 계수 1 격자 $\mathbb{Z}/9$에서 $s$가 4로, $\mathrm{Fr}$가 $u\in\{1,4,7\}$로 작용할 때, 코사이클 값 쌍 $(z(s),z(\mathrm{Fr}))$은 $(1-4^7)z(\mathrm{Fr})=(1+4+\dots+4^6-u)z(s)$의 해이고, 각각 27쌍이어서 $\mathbb{Z}_3$ 위 길이 $3=2+\mathrm{val}_3(4-1)$이다. 이는 제112장의 "길이는 $\min(\cdot,\cdot)$ 같은 값매김"이라는 감각의 구체화이다.

**문제 115.1.6**은 일반 격자 $L$에서 분해군으로의 제한 코사이클 모듈 $C_v(a)$의 길이가 $\mathrm{len}(L/aL)+\mathrm{ord}\det(L(\delta)-1)$ 이하임을 보인다. 이 부등식이 $\mathrm{plc}$ 항(국소 항)의 근거이다. **문제 115.1.7**은 $(\mathbb{Z}/9)^2$에서 6을 곱한 사상의 핵이 9개 원소이고 길이 $2=2\mathrm{val}_3(6)$임을 보이는 간단한 예이다.

### 3.2. 세 항 (원문 115.2절)

격자 $L$에서 $g$와 $(g^c)^{-1}$이 스칼라 $\alpha,\alpha'$로 작용하면 모든 동변 사상은 $\alpha-\chi_{\mathrm{cyc}}(g^c)\alpha'$로 죽고, 따라서 $\mathrm{glob}\le r'\,\mathrm{ord}(\alpha-\chi_{\mathrm{cyc}}(g^c)\alpha')$이다(문제 115.2.1). $\chi_{\mathrm{cyc}}(g)=p_i^{r'}$인 $g$를 잡으면 이 차이는 $\alpha(1-p_i^{r'(\max(t'-1,0)+1)})$이다(문제 115.2.2). 선택한 자리들의 노름이 $p_i$이므로 $p_i^{r'\max(1,t')}-1$이 $|\mathrm{GL}_{rt}(\mathbb{F}_{p_i})|$를, 따라서 $\mathcal{N}$을 나눈다. 그래서 $\mathrm{glob}/e_{\mathcal{O}}\le r'n_\ell$.

- 문제 115.2.3: $M$을 나누는 자리가 많아야 $4f$개이고 $\mathrm{plc}/e_{\mathcal{O}}\le4fr'n_\ell$.
- 문제 115.2.4: $\mathrm{inr}/e_{\mathcal{O}}\le2r'n_\ell$. 따라서 $(\mathrm{glob}+\mathrm{plc}+\mathrm{inr})/e_{\mathcal{O}}\ll fr'n_\ell$.

### 3.3. 국소 조건과 격자 (원문 115.3절)

**문제 115.3.1.** $\ell=3$일 때 제곱 단위 조건을 시험해 보자. 정의의 스칼라 $\lambda$는 $\lambda^2-1\in\mathcal{O}^\times$여야 한다. 잔여류가 $\mathbb{F}_3^\times=\{1,2\}$에 속하는 단위 $\lambda$는 $\lambda^2\equiv1\pmod3$이므로 $\lambda^2-1$이 극대 이데알에 들어가 단위가 아니다. 반면 $\lambda=i\in\mathbb{Z}_3[i]$이면 $\lambda^2-1=-2$로 단위이다. 그래서 계수환에 $i$를 포함시킬 이유가 생긴다(원문이 $\mathcal{O}\supseteq\mathbb{Z}_3[i]$를 요구한 이유).

$\ell$ 위의 자리 $w$에서는 $\mathcal{Z}_w=Z_f(L|_{G_w})$ (결정 코사이클). 문제 115.3.2~115.3.5는 제35장 정리 35.1.1(결정 코사이클의 계수 $\mathrm{rk}\,Z_f(L)=\mathrm{rk}\,L+[F_v:\mathbb{Q}_\ell]n^-$)을 $\mathcal{O}$-계수로 번역해 $\mathrm{rk}_{\mathcal{O}}\mathcal{Z}_w=r'+\sum_{\sigma\mapsto w}h^-_\sigma$를 보인다($h^-_\sigma$는 음의 호지–테이트 점프의 수). $h^-_\sigma+h^-_{\bar\sigma}\le r'$이므로 합하면 문제 115.3.6의 $\sum_{w|\ell}(\mathrm{rk}\,\mathcal{Z}_w-r')\le fr'$이 되어 정의 112.3.1의 조건이 확인된다.

**정리 115.3.1.** 주 합 유사 표현 $R$(랭크 $r'$)과 $\ell$을 나누지 않는 $w_0\in\mathcal{M}$에 대해, 충분히 큰 $\mathcal{O}$ 위에서 $R$의 어떤 격자가 $(\Sigma_0,s_{w_0})$의 셀머 자료를 갖고, $\mathrm{bd}(T_{\mathrm{Sel}})\ll fr'n_\ell$이다.

### 3.4. 모든 한계를 위한 하나의 지표 (원문 115.4절)

**문제 115.4.1.** 공통 토션 수준 $c_{\mathrm{tor}}=C_{\mathrm{tw}}frn_\ell+2$를 잡는다. 수치 모형 $\ell=3$, $r=e_{\mathcal{O}}=1$, $c_{\mathrm{tor}}=2$에서 잔여체 부등식 $2\mathrm{rk}\,T\cdot\mathrm{ord}(\ell^{c_{\mathrm{tor}}})+1<|k_{\mathcal{O}}|$는 (랭크 1이면 $2\cdot1\cdot2+1=5$) 잔여체가 5개 초과의 원소를 가져야 함을 뜻한다.

**문제 115.4.2~115.4.4.** 작은 꼬임 정리가 준 지표 $\chi$의 증인 $\chi_0$로 $\vartheta(u)=\iota^{-1}(\chi_0(u_f)^{-1})$를 정의하면, $\vartheta$는 유한군 $\mathrm{Cl}_Q$를 통과하는 유니터리 지표이고 $\prod_w\psi_w(u_w\bmod w)$ 꼴의 가중치 0 길들인 지표이며 역아바타가 $\chi$이다.

**문제 115.4.5.** $\ell$ 위에서 $\chi$가 분해군에서 자명하면 $\mathcal{O}'\otimes Z_f(L)\to Z_f(L')$가 동형이다. 그래서 결정 관계가 꼬임 뒤에도 성립한다. (여기서 "분해군 전체에서 자명"이 쓰인다는 점을 문제 115.5.2가 묻는다. 비자명 비분기 지표를 곱하면 코바운더리가 $z(\mathrm{Fr}^2)=2z(\mathrm{Fr})$을 깨뜨린다.)

**문제 115.4.6, 115.4.7.** 이들이 **정리 110.1.2**를 증명한다. $\varepsilon=2^{-\ell}$로 정리 110.1.1을 적용해 $Q$와 $\chi$를 얻고, (2) 각 자료와 각 $1\le j\le m$에서 제103.1.9의 셀머 모듈이 제112.3.2의 모듈의 부분 모듈이므로 정규화 길이가 $\mathrm{bd}+2^{-\ell}\le\mathrm{tw}_\ell$, (3) 제112장 문제 112.5.4로 비율의 값매김이 $4\mathrm{val}_\ell(|k_{w_0}|-1)+2^{-\ell}\le\mathrm{tw}_\ell$ ($|k_{w_0}|-1$이 $\mathcal{N}$을 나눈다), (1) $\vartheta^j$는 분기가 $2^{-\ell}$ 이하인 보조 꼬임.

### 3.5. 되돌아보기 (원문 115.5절)

문제 115.5.1은 정리 115.3.1의 구성을 재구성하는 문제이고, 115.5.2는 위의 비분기 지표 반례 문제이다. 해설은 답을 쓰지 않는다.

## 4. 직관과 비유

이 장은 조립 공장이다. 부품(각 표현의 셀머 자료, 각 임계쌍의 스티켈베르거 계통)을 만들고, 그 값을 모두 같은 단위($fr'n_\ell$)로 재서 규격(공통 토션 수준)에 맞춘 다음, 한 개의 마스터키(작은 꼬임 정리)로 전부 열린다는 것을 확인한다.

## 5. 증명 전체에서의 위치

- 정리 115.3.1은 [제110장](ch110-twists-with-few-congruences.md)의 정리 110.1.2 증명에 쓰이는 데이터이다. 문제 115.4.6, 115.4.7이 정리 110.1.2를 증명한다.
- 제110장의 정리 110.1.2는 정리 103.1.1과 정칙 가족(정리 110.2.1), 제114장에서 사용된다. 이 장 이후 제IX부는 끝나고, 주 부등식은 제X부 이후에서 조립된다.

## 6. 믿고 쓰는 것

- 안정 격자의 존재([BGP]), 호지–테이트와 결정 코사이클의 계수 공식(정리 35.1.1, 제35장 블랙박스), 정리 114.3.1(제114장), 정리 110.1.1.
- Lean 대응: `IsMainSummandLike.eventually_exists_selmerDatum`, `congruenceTerm_le`, `finrank_crysCocycles_eq_add_neg_jumps`, `exists_mFoldTwist_hasDivisibleSelmerLengthLe`.

## 7. 여담

- 원문은 계수 1 최솟값의 형태가 Zhang의 유한위수 꼬임 셀머 한계의 수 $\nu_\ell$과 같다고 지적한다. 이 장의 세 항 계산은 그런 선행 연구와 닮은 구조이다.

[^1]: 문제 115.1.3의 $j_0=4,6$ 하한 논증은 원문에 풀이가 없어 이 해설이 직접 적었다.
