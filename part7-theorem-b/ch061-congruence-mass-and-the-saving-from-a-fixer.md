# 제61장. 합동 질량과 고정자의 이득

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제60장. 유한 깊이 모멘트와 층 상한](ch060-finite-depth-moments-and-floor-bounds.md) · 다음 장: [제62장. 마지막 올과 그 그람 행렬](ch062-the-last-fiber-and-its-gram-matrix.md)

| 원제 | Congruence mass and the saving from a fixer |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261202T030500--congruence-mass-and-the-saving-from-a-fixer__workbook.html) |
| 체감 난이도 | ★★★★☆ (§61.3의 유한체 위 행렬 세기와 §61.1의 질량 계산은 고등학교 조합론 수준으로 따라갈 수 있다) |
| 증명에서의 역할 | 유한 자리 바닥 값 $J_0(Z)$를 정확히 계산·상한하고(정리 61.2.1), "고정자(fixer)"를 쓰면 $b^{-6k|\mathcal D|}$만큼 더 줄어든다는 이득을 보인다(정리 61.3.1). 환원 문자의 켤레 평균도 2 이하임을 보인다(정리 61.4.1) |

## 1. 개요

[제60장](ch060-finite-depth-moments-and-floor-bounds.md)이 유한 자리 바닥 형식의 위층 한계를 줬다면, 이 장은 **가장 아래층(바닥 0)** 의 값을 정확히 읽어 낸다. 원문의 질문은 "주합동군 위의 지수 이득(index saving)이 그 바깥의 질량까지 포함해도 얼마나 남는가?"이다. 핵심 결과는 세 가지다. (1) 바닥 값 $J_0(Z)=\mathfrak M(Z)/(\mu(Z)\mu(K_M))$이고, 주합동군 $K_M$의 기여 $\mu(Z)$ 외의 부분은 $Q_0^{-h_0}$ 이하이다(정리 61.2.1). (2) 특정 분해 소수 쌍에서 벡터를 고정하는 부분군 $Z_w$를 쓰면 바닥 값이 $b^{-6k}$배로 줄고, 고정할 쌍이 $|\mathcal D|$개면 $b^{-6k|\mathcal D|}$배이다(정리 61.3.1). (3) 환원 문자의 켤레 평균 제곱합이 2 이하이다(정리 61.4.1). 이 "지수 이득"은 증명 전체에서 그람 행렬식이 **많이 나누어떨어진다**는 사실, 곧 큰 소수 $p_0$로 잘 나뉜다는 사실의 원천이다.

## 2. 배경 지식

- **레벨과 군**: $E$는 CM체, $p_0,p_1$은 $E$에서 완전 분해되는 두 소수, $M=p_0p_1$. $K$는 격자 $\mathfrak L$의 안정군, $K_M=\{g\in K:(g-1)\mathfrak L\subseteq M\mathfrak L\}$는 "$M$을 법으로 항등"인 부분군이다. $K/K_M\cong\bar G=\prod_w\mathrm{GL}_r(k_w)$ ([제59장](ch059-free-integral-coordinates-at-the-finite-places.md)과 이 장의 문제 61.3.2).
- **질량 정리**: $\mathfrak M(Z)=\int_G|H_Z(\gamma)|^2d\mu(\gamma)$, $H_Z(\gamma)=\int_Z\chi_M(y\gamma y^{-1})d\mu(y)$. $\chi_M$은 [제59장](ch059-free-integral-coordinates-at-the-finite-places.md)의 영확장 베셀 문자.
- **고정자**(fixer): 정의 47.2.7이 정하는 것으로, 선택한 소수 쌍 $w\in\mathcal D$마다 베셀 튜플의 생성 공간 모듈로 $w$에서의 0이 아닌 벡터 $y_w$를 고르고 그 벡터를 고정하는 부분군을 쓰는 장치이다. 이 정의 자체는 47장에 있다.

## 3. 상세

### 3.1. 합동군 위의 질량 (§61.1)

**문제 61.1.1**: $\mathcal U$-등변성 덕분에 코셋 좌표의 곱 $W(g)_{K_Mc}\overline{W(g\gamma)_{K_Mc}}=\overline{\chi_M(y\gamma y^{-1})}$이고 $S_c(g)$의 측도가 $m_{\mathcal U}$이므로 $m_{\mathcal U}\overline{k_Z(\gamma)}=H_Z(\gamma)$.

**문제 61.1.2**: [제52장](ch052-descent-along-a-common-entry.md)의 한 단계 상관 항등식으로 $I_0(\varnothing,\varnothing;1)=\int_G|k_Z(\gamma)|^2d\mu$, 따라서 $J_0(Z)=\mathfrak M(Z)/(\mu(Z)\mu(K_M))$.

**문제 61.1.3(쉬운 증명)**: $\gamma\in K_M$이면 $H_Z(\gamma)=\mu(Z)$이다. 이유: $K_M$은 $K$의 정규부분군이므로 $y\in Z\subseteq K$에 대해 $y\gamma y^{-1}\in K_M$이고, $\chi_M$은 $K_M$ 위에서 상수 1이다. 그러므로 $H_Z(\gamma)=\int_Z1\,d\mu=\mu(Z)$. 이 영역 $K_M$이 $\mathfrak M(Z)$에 주는 기여는 $\mu(K_M)\cdot\mu(Z)^2$. 따라서

$$J_0(Z)\ge\frac{\mu(Z)^2\mu(K_M)}{\mu(Z)\mu(K_M)}=\mu(Z).$$

### 3.2. 레벨 바깥의 질량 (§61.2)

$K_M$ 바깥의 위치 $\gamma\notin K_M$에서 활성점은 안정 상 $\mathfrak d_a$가 완전 정수 아이디얼이므로 깊이가 지표와 같다. $Q_0\ge2$를 "유한 지표 진아이디얼의 지표의 하한"이라 하면(고등학교 대응물: 2 이상의 소수가 있으니 $Q_0=2$는 늘 통한다), 문제 56.2.3에 의해 어떤 깊이가 $Q_0$ 이상이고, 유한 꼬리 부등식으로

$$\int_{G\setminus K_M}|H_Z|^2d\mu\le\mu(Z)\mu(K_M)Q_0^{-h_0}$$

($h_0\le k-C_{\rm fin}n^4$, $C_{\rm fin}=2\cdot10^9$). 전 곱에서 $\mu(K)\le1+2^{-n}$([Liu]), $Q_0=2$, $h_0=n$으로 $\mathfrak M(K)\le(1+O(b^{-6}))\mu(K)\mu(K_M)$.

**정리 61.2.1(유한 바닥 질량)**: $J_0(Z)=\mathfrak M(Z)/(\mu(Z)\mu(K_M))$, $0\le J_0(Z)-\mu(Z)\le Q_0^{-h_0}$이고 특히 $0\le J_0(K)\le1+O(b^{-6})$.

### 3.3. 고정자의 이득 (§61.3)

**모형 계산 (문제 61.3.1)**: 잔여체 $\mathbb F_3$ 위 $2\times2$ 가역행렬 $\mathrm{GL}_2(\mathbb F_3)$를 센다. 첫 열 $(a,c)^{\mathsf T}\neq0$은 $3^2-1=8$가지, 둘째 열은 첫 열의 상수배가 아닌 벡터이므로 $3^2-3=6$가지이다. $|\mathrm{GL}_2(\mathbb F_3)|=8\cdot6=48$. $\mathbf e_1=(1,0)^{\mathsf T}$를 고정하는 행렬은 첫 열이 $(1,0)^{\mathsf T}$로 정해지고 둘째 열이 $(a,d)^{\mathsf T}$, $d\ne0$이므로 $3\cdot2=6$개. 지표는 $48/6=8$. $\mathrm{GL}_2(\mathbb Z/9)$로 올리면 각 잔여 행렬이 $3^4=81$개의 올림을 가지므로 전체 $48\cdot81=3888$, 안정자의 역상 $6\cdot81=486$, 지표 $3888/486=8$. 즉 **지표가 올림에 대해 유지된다**.

**선택된 분해 쌍 (문제 61.3.2)**: $K_w\simeq\mathrm{GL}_r(\mathbb Z_{p_i})$이고 환원은 전사이며 핵이 $K_{M,w}$이다. 잔여 공간에서 0이 아닌 벡터의 궤도는 $p_0^r-1$개이므로 $[K_w:Z_w]=p_0^r-1$, $\mu_w(Z_w)=\mu_w(K_w)/(p_0^r-1)$. 또 $\mathbb Z_{p_0}\times\mathbb Z_{p_0}$의 진 유한 지표 아이디얼 중 지표가 가장 작은 것은 $p_0\mathbb Z_{p_0}\times\mathbb Z_{p_0}$ 꼴로 지표 $p_0$이므로 이 쌍 위에서는 $Q_0=p_0$를 쓸 수 있다. 전체 곱에서는 $Q_0=2$밖에 보장되지 않는다.

**콤팩트 부피 (문제 61.3.3)**: 랭크 $\ell$에서 노름 0인 콤팩트 궤도의 질량 $(1-p_i^{-\ell})(1-p_i^{-(\ell-1)})$, 노름 $-N$에서 $1-p_i^{-\ell}$. 결과 $\mu_w(K_w)=\prod_{\ell=k+1}^{r}(1-p_i^{-\ell})\ge1/2$.

**한 쌍의 이득 (문제 61.3.4)**: $K_w$를 $Z_w$로 바꾸면 $\mathfrak M_w$에서 $K_{M,w}$의 기여가 $[K_w:Z_w]^{-2}$배, $J_{0,w}$에서 $[K_w:Z_w]^{-1}$배가 된다. $Q_0=p_0$, $h_0=\lceil3k/4\rceil$와 정리 61.2.1을 쓰면 $J_{0,w}(Z_w)\le b^{-6k}J_{0,w}(K_w)$. 여기서 $p_0\ge b^{10}$(정의 37.3.1)이 쓰인다.

**여러 쌍 (문제 61.3.5~61.3.6)**: $Z=(\prod_{w\in\mathcal D}Z_w)\times K_{\rm rem}$로 두면 문자와 $H_Z$, $\mathfrak M(Z)$가 블록별로 인수분해된다. 하르 스칼라가 $J_0(Z)/J_0(K)$에서 약분되어 비가 블록별 비의 곱이 된다.

**정리 61.3.1(유한 고정자 이득)**: 선택된 쌍에서 $0\le J_{0,w}(Z_w)\le b^{-6k}J_{0,w}(K_w)$이고, 모든 고정자에 대해 $Z\supseteq K_M$이며

$$0\le J_0(Z)\le b^{-6k|\mathcal D|}J_0(K)\le(1+O(b^{-6}))\,b^{-6k|\mathcal D|}.$$

### 3.4. 환원 문자 (§61.4)

환원 $\bar{\psi}_{\mathcal U}$를 $\bar G=\prod\mathrm{GL}_r(k_w)$ 위에서 정의하고($\bar\psi_{\mathcal U}(\bar u)=\psi_f(-\sigma_{\mathcal U}(u)/(M\delta_E))$), 켤레 평균 $\bar\psi_{\mathcal U}^\natural(s)=\frac1{|\bar G|}\sum_{\bar g}\bar\psi_{\mathcal U}(\bar gs\bar g^{-1})$를 만든다. 문제 61.4.1은 $\chi_M(g)=\bar\psi_{\mathcal U}(s)$ ($s$는 $g$의 환원)이고 $H_K(g)=\mu(K)\bar\psi_{\mathcal U}^\natural(s)$임을 보이고, 문제 61.4.2는 이를 정리 61.2.1($Q_0=2$, $h_0=n$)에 넣어

$$\sum_{s\in\bar G}|\bar\psi_{\mathcal U}^\natural(s)|^2\le1+\frac{2^{-n}}{\mu(K)}\le2$$

를 얻는다(정리 61.4.1, $x\ggg1$). 마지막 "2 이하"는 쌍이 늘어나도 $\mu(K)$ 하한을 문제 61.3.3(ii)의 정확한 곱 공식이 통제하기 때문이다.

## 4. 직관과 비유

시험에서 "법 $M$으로 0인 답"만이 만점 영역(주합동군)이라 하자. 이 영역이 전체에서 차지하는 비율이 $1/[K:K_M]$로 작아질수록, 만점 영역 바깥의 오답이 만드는 질량은 상대적으로 얼마나 클 수 있는지를 따진다. 고정자는 시험 범위를 "특정 문제 하나에 관한 정답 유형"으로 더 좁히는 장치여서, 범위 자체가 $p_0^r-1$배로 작아진다. 범위가 좁아질수록 만점 영역 비율이 더 작아지므로 이득이 곱해진다. 그런데 바깥 오차의 상한은 전 곱에서는 $Q_0=2$에서만 약하게 나오므로 이 비교가 직접 통하지 않는다. 그래서 이 장은 선택한 쌍에서만 $Q_0=p_0$를 쓴 뒤 곱한다(원문 문제 61.5.2의 문제의식).

## 5. 증명 전체에서의 위치

- 정리 61.2.1은 원문 "Used in"에 따라 61.3, 61.4, 61.5에서 쓰인다. 정리 61.3.1은 63장, 64장, 65장(명제 65.5.1)과 문제 61.5.2에서 쓰이고, 정리 61.4.1은 67장(문제 67.4.1)에서 쓰인다.
- 이 장의 $b^{-6k|\mathcal D|}$가 정리 B에서 그람 행렬식(혹은 그 사영)의 **나누어떨어짐** 쪽 정보를 준다고 해석할 수 있으나, 구체적 연결은 63장 이후를 확인해야 한다. 앞 장: [제60장](ch060-finite-depth-moments-and-floor-bounds.md); 다음 장: [제62장](ch062-the-last-fiber-and-its-gram-matrix.md).

## 6. 믿고 쓰는 것

- 콤팩트 군의 부피 상한 $\mu(K)\le1+2^{-n}$과 단계 측도, 콤팩트 궤도의 정확한 구조(Lemma 10.2, §14.2)는 [Liu]에서 가져온다.
- 고정자의 정의(47.2.7), 선택된 장소(39.1), 분해 소수 $p_0,p_1$(정의 37.3.1), 문제 37.3.x의 데이터 사실, 문제 39.1.1($p_i$ 위에 $f$개의 켤레쌍)이 입력이다.
- 궤도-안정자 정리, 하르 유일성, 몫 적분(Folland 정리 2.20, 2.51)은 표준 이론이다.

## 7. 여담

Lean 대응에는 index_comap_vectorFixer, exists_intermediateGroup_norm_floorForm_div_le, sum_norm_reducedCharMean_sq_le 등이 있다.[^1] 참고문헌 [Liu]에는 링크된 PDF가 v2 식별자를 달고 있다는 메모가 있다.

[^1]: $\mathrm{GL}_2(\mathbb F_3)$의 위수 48은 $(3^2-1)(3^2-3)$으로 바로 셀 수 있다. 일반 $\mathrm{GL}_n(\mathbb F_q)$의 위수도 같은 방식으로 열을 하나씩 고르면 나온다.
