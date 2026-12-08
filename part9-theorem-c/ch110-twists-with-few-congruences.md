# 제110장. 합동이 적은 꼬임

> 상위 문서: [GRH 워크북 해설](../README.md) · 제IX부 정리 C: 하한
> 이전 장: [제109장. 보조 자리 하나에서의 작용소](ch109-the-operator-at-one-auxiliary-place.md) · 다음 장: [제111장. 여러 다항식에 대한 1의 거듭제곱근](ch111-roots-of-unity-for-many-polynomials.md)

| 원제 | Twists with few congruences |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T031000--twists-with-few-congruences__workbook.html) |
| 체감 난이도 | ★★★★★ (군더더기 정의가 많고, 직접 계산해 볼 수 있는 예는 몇 개뿐) |
| 증명에서의 역할 | 유한 개의 셀머 자료와 스티켈베르거 계통을 한꺼번에 "작게" 만드는 꼬임 하나를 고르고(정리 110.1.1~110.1.2), 이로부터 정칙 가족(정리 110.2.1)을 얻는다. |

## 1. 개요

제103장은 "리프트로의 사영의 분모"를 꼬인 갈루아 표현의 셀머 군 길이로 누른다. 문제는 하나의 꼬임(twist) $\vartheta$가 (a) 여러 표현의 셀머 길이를 동시에 작게 하고, (b) 모든 "분기된 임계쌍"과 두 부호에 대해 $L$-값의 비율의 $\ell$-진 값매김을 작게 하며, (c) $\vartheta$의 거듭제곱 $\vartheta^1,\dots,\vartheta^m$ 전부에 대해서도 그렇게 되어야 한다는 것이다. 원문은 이 두 가지 경계를 모두 "1의 $\ell$-거듭제곱근에서 $(\zeta_w-1)$ 좌표로 평가한 다항식의 값"에 대한 경계로 환원한다(정리 110.1.1, 작은 꼬임). 그리고 이를 사용해 정리 110.1.2(꼬임 정리)와 정리 110.2.1(정칙 가족)을 낸다. 정칙 가족의 존재는 주 부등식 쪽 입력(정리 C 조립)에 쓰인다.

## 2. 배경 지식

### 2.1. $\ell$-진 값매김

$\bar{\mathbb{Q}}_\ell$의 값매김 $\mathrm{val}$은 $\mathrm{val}(\ell)=1$, $\mathrm{val}(0)=\infty$로 정규화한다. $\mathrm{val}_+=\max(\mathrm{val},0)$. 값매김이 크다는 것은 "$\ell$로 많이 나뉜다"는 뜻이고, 작다는 것은 "가깝지 않다"는 뜻이다. 1의 $\ell^h$제곱근 $\zeta$(원시)의 경우 $\mathrm{val}(\zeta-1)=1/(\ell^{h-1}(\ell-1))$이다. 예컨대 $\ell=3$, 원시 9제곱근에서는 $1/(3\cdot2)=1/6$.

### 2.2. 꼬임, 셀머 길이, 스티켈베르거 계통

- **꼬임**(twist): 표현 $T$에 지표 $\chi$를 곱해 $\chi\otimes T$를 만드는 것.
- **셀머 자료**(Selmer datum): 정의 112.3.1에서 모은, 분기와 결정(crystalline) 조건을 달고 있는 격자. $\mathrm{len}\,\mathrm{Sel}_Q$는 그 셀머 군의 정규화된 길이이다.
- **스티켈베르거 계통**(Stickelberger system): 사다리 $\mathrm{St}_Q\in\bar{\mathbb{Z}}_\ell[\mathrm{Cl}_Q]$로, 소수 $v$를 하나 더 넣을 때 인수 $\prod_{e\in L}\prod_{\epsilon=\pm1}(1-(\alpha(\mathrm{Fr}_v)[b_v])^\epsilon|k_v|^{-e})$가 곱해지는 "삽입 항등식"을 만족한다(정의 112.5.1).

## 3. 상세

### 3.1. 삽입 항등식의 고전 모형 (문제 110.1.1)

$\mathbb{Q}$ 위에서는 $\theta_u=\sum_{1\le a<u,(a,u)=1}\{a/u\}\sigma_a^{-1}$(스티켈베르거 원소)가 모형이다. 비자명 지표 $\chi$ mod $u$와 소수 $v\nmid u$에 대해

$$\chi(\theta_{uv})=(1-\chi(v)^{-1})\,\chi(\theta_u).$$

**직접 확인.** $u=5$, $\chi(2)=i$ (그러면 $\chi(4)=-1$, $\chi(3)=\chi(2)^3=-i$), $v=3$. $\chi(\theta_5)=\sum_a \tfrac a5\chi(a)^{-1}$에서 $\chi^{-1}$의 값은 $a=1,2,3,4$에서 $1,-i,i,-1$이므로

$$\chi(\theta_5)=\frac{1\cdot1+2(-i)+3(i)+4(-1)}{5}=\frac{-3+i}{5}.$$

인수 $1-\chi(3)^{-1}=1-(-i)^{-1}=1-i$이므로 $\chi(\theta_{15})=(1-i)\dfrac{-3+i}{5}=\dfrac{-3+i+3i-i^2}{5}=\dfrac{-2+4i}{5}$. 원문의 값과 일치한다. 삽입 항등식의 "$L=[0]$, 한 부호, $\alpha$ 자명" 사례이다.

### 3.2. 작은 꼬임 정리 (정리 110.1.1)

주어진 것은 유한 개의 셀머 자료, 유한 개의 스티켈베르거 계통, 토션 수준 $c_{\mathrm{tor}}$, 정수 $m\ge1$, 실수 $\varepsilon>0$이다. 결론은 허용 가능한 자리 집합 $Q$와 지표 $\chi$가 있어서, 모든 $1\le n\le m$에 대해

1. $\chi^n$이 $Q$의 지표이고 $\ell$-거듭제곱 위수이며 $Q$의 모든 자리에서 분기하고,
2. $\mathrm{len}\,\mathrm{Sel}_Q(T_{\mathrm{Sel}}\chi^n)\le \mathrm{bd}(T_{\mathrm{Sel}})+\varepsilon$, 그리고 $\mathrm{val}(\chi^n(\mathrm{St}_Q))\le \mathrm{bd}(\mathrm{St})+\varepsilon$,
3. 길들인 생성원 $s_{w'}$에서 $\sum \mathrm{val}(\chi^n(s_{w'})-1)\le\varepsilon$.

즉 "꼬임을 꽤 크게 분기시키되(필수), 그 분기가 길이와 값에 거의 영향을 주지 않는다". 증명은 세 단계이다.

- **다항식 입력**(정리 112.6.1, 증명 없이 "증명에서 읽은 것"): 정수 $s_0$, 그리고 $\rho$와 충분히 큰 $h_1$에 대해 $2|Q|\le s_0$인 $Q$, 반(反)원분 준동형 $\lg_w:G_E\to\mathbb{Z}/\ell^{h_1}$, 그리고 다항식 $F$와 점 $x_F$를 준다. $x_F$의 좌표 값매김은 $\rho$ 이상이고 $\mathrm{val}(F(x_F))\le \mathrm{bd}+s_0\rho$.
- **지표 구성**(문제 110.1.2): $\chi_\zeta=\prod_{w\in Q}\zeta_w^{\lg_w}$. 그러면 $\chi_\zeta^n=\prod(\zeta_w^n)^{\lg_w}$, $\chi_\zeta^{\ell^{h_1}}=1$, 각 $w$의 관성의 어떤 원소 $g$에서 $\chi_\zeta(g)=\zeta_w$.
- **스칼라 경계와 동시 평가**(문제 110.1.3, 제111장): $\mathrm{val}(\zeta-1)\le\rho/m$이면 $1\le n\le m$에 대해 $\mathrm{val}(\zeta^n-1)\le\rho$. 이유: 위수 $\ell^h$에서 값매김이 $1/(\ell^{h-1}(\ell-1))$이고 $m<\ell^h$이므로, 거듭제곱 $n$은 값매김을 $\ell^{\mathrm{val}_\ell(n)}\le n$배 할 뿐이다. 이를 이용해 모든 $F$에 대해 한 벌의 $\zeta_w$가 $\mathrm{val}(F((\zeta_w^j-1)_w))\le\mathrm{val}(F(x_F))+\delta$를 만족하게 한다(제111장의 따름정리 111.2.2).

$F(X)=\chi_\zeta^j(\mathrm{St}_Q)$이고, $\mathrm{val}(F(X))<\mathrm{bd}(T_{\mathrm{Sel}})+1$이면 $\mathrm{len}\,\mathrm{Sel}_Q\le \mathrm{val}(F(X))$가 나온다(정리 112.6.1). 매개변수의 선택 순서는 힌트 110.1.4가 알려 준다. $\rho$는 $s_0$ 이후, $h_1$ 이전에 고르고, 다항식마다 예산 $\mathrm{bd}+1$을 쓴다.

### 3.3. 꼬임 정리 (정리 110.1.2)

작업 데이터(제37, 39, 103장)에 정리 110.1.1을 $\varepsilon=2^{-\ell}$로 적용한다. 원문이 주는 입력은 다음과 같다.

- $\mathrm{tw}_\ell=C_{\mathrm{tw}}fr\,\mathrm{val}_\ell(\mathcal{N})+2^{-\ell}$이 공통 허용량(정의 103.1.2).
- 정리 115.3.1이 각 "주 합 유사" 표현에 셀머 자료 $T_{\mathrm{Sel}}$을 주고 $\mathrm{bd}(T_{\mathrm{Sel}})\le C_{\mathrm{tw}}fr'\mathrm{val}_\ell(\mathcal{N})$.
- 정리 114.3.1이 분기된 임계쌍 $P=(\nu,z)$과 부호 $\epsilon$마다 스티켈베르거 계통을 주고 $\mathrm{val}(\hat\xi(\mathrm{St}_{Q_\xi}))=\mathrm{val}(a_{\mathrm{St}})+n_z\,\mathrm{val}(\iota(R_P(\xi,\epsilon)))$.

결론(정리 110.1.2)은 $m$겹 꼬임 $\vartheta$로서 모든 $1\le j\le m$에 대해 (1) $\vartheta^j$는 분기가 $\mathrm{tw}_\ell$ 이하인 보조 꼬임, (2) 꼬인 표현의 셀머 한계가 $\mathrm{tw}_\ell$, (3) 모든 분기 임계쌍과 부호에서 $\mathrm{val}_+(\iota(R_P(\vartheta^j,\epsilon)))\le\mathrm{tw}_\ell$.

**예(문제 110.1.5).** $\mathrm{val}_\ell(\mathcal{N})$에서 $\mathrm{GL}_n$ 인수가 기여하는 모양을 보자. $|\mathrm{GL}_3(\mathbb{F}_7)|=(7^3-1)(7^3-7)(7^3-7^2)=342\cdot336\cdot294=33784128=2^6\cdot3^4\cdot7^3\cdot19$. 3-진 값매김 $\mathrm{val}_3(7^e-1)$은 $e=1,2,3$에서 $6\to1$, $48\to1$, $342=2\cdot3^2\cdot19\to2$이고 합은 $4=\mathrm{val}_3(|\mathrm{GL}_3(\mathbb{F}_7)|)$이다. 군의 위수의 $\ell$-값매김이 $\prod_e(q^e-1)$의 값매김 합이라는 일반 사실의 구체 예이다.

### 3.4. 정칙 가족 (원문 110.2절)

정칙 가족(정의 102.1.2, 102.1.3)은 (i) 역비율의 높이가 작고, (ii) 좋은 형식 사영의 분모를 청소하는 예산 $\mathrm{cl}(\ell)$이 $\sum_{\ell\in P_0}\mathrm{cl}(\ell)\ll B/L^2$를 만족하는 꼬임들의 가족이다. 예산은 $B=U/(mk)$, $U=faL^3$, $L=\log b$이다.

세 쉬운 문제는 다음과 같다.

- **문제 110.2.2**: $\mathrm{val}_+(\iota(y))\le c$이면 $y\ne0$이고 $\|\iota(y^{-1})\|\le\ell^c$. $\mathrm{val}_+\ge\mathrm{val}$이니 $y\ne0$이고 $\|y^{-1}\|=\ell^{\mathrm{val}(y)}\le\ell^c$.
- **문제 110.2.3**: $Q$가 허용 가능하면 $\ell$은 $Q$의 자리 노름들의 곱을 나누지 않는다($Q$의 자리는 소수 노름이고 $\ell$ 위가 아니므로).
- **문제 110.2.5**: $\|\iota(C_1y)\|\le e^c$이면 $\|\iota(y)\|\le e^{c+\mathrm{val}_\ell(C_1)\log\ell}$. $\|\iota(C_1)\|=\ell^{-\mathrm{val}_\ell(C_1)}$이므로.

높이와 분모 경계는 정리 103.1.1을 두 번(좋은 형식의 리프트, 상수함수의 꼬인 리프트의 직선) 적용해서 $\mathrm{cl}(\ell)=(\mathrm{cl}_\ell+\mathrm{val}_\ell(C_1))\log\ell$로 모은다. 여기서 $C_1$은 $U(1)$의 류수이고 중심 이동 입력(Lean)이 정수 합 $\Xi''$를 준다. **정리 110.2.1**: 높이 경계 $x^{O(1)}$이 공통인 $m$겹 꼬임의 정칙 가족이 존재하고 $\mathrm{cl}(\ell)$이 두 비용을 모두 누른다.

### 3.5. 되돌아보기 (원문 110.3절)

문제 110.3.1은 정리 110.1.1의 증명을 재구성하는 문제, 110.3.2는 "각 다항식 가족마다 수준이 계수에 의존해도 괜찮은가"를 묻는다. 힌트는 $h_1$ 이전에 정해지는 것(자리와 다항식의 계수)이 무엇인지 따져 보라는 것이다. 이 해설은 답을 쓰지 않는다.

## 4. 직관과 비유

여러 자물쇠(셀머 자료와 계통들)를 한 번에 열 수 있는 마스터키 하나를 찾는 문제이다. 그 열쇠 $\chi$와 그 거듭제곱 $\chi^2,\dots,\chi^m$ 모두가 "너무 많이 갈리지(분기하지) 않으면서도 자물쇠가 열리는" 성질을 가져야 한다. 열쇠의 이빨은 1의 거듭제곱근이고, "이빨이 1에 너무 가깝지 않다"는 조건(값매김이 $\rho/m$ 이하)이 거듭제곱에서도 유지되는 것이 핵심이다.

## 5. 증명 전체에서의 위치

- 입력: 제103장(정리 103.1.1), 제111장(정리 111.2.1, 따름정리 111.2.2, 문제 111.2.5), 제112장(정리 112.6.1), 제114장(정리 114.3.1), 제115장(정리 115.3.1).
- 출력: 정리 110.2.1은 제89, 96, 102장과 개요에서 쓰이는 정칙 가족의 존재이다. 정리 110.1.1은 제115장 문제 115.4.6에서 쓰인다.

## 6. 믿고 쓰는 것

- 다항식 입력 정리 112.6.1("증명에서 읽은 것").
- 임계쌍마다 스티켈베르거 계통이 있다는 정리 114.3.1, 셀머 자료의 존재(정리 115.3.1).
- 중심 이동 입력과 쌍 경계(Lean, `norm_card_mul_inner_starProjection_le`), 주 합 유사 표현의 두 가족.
- 이 장의 Lean 대응: 정리 110.1.1은 `exists_anticyclotomic_twist`, 정리 110.1.2는 `exists_mFoldTwist_hasDivisibleSelmerLengthLe`, 정리 110.2.1은 `New.exists_isRegularFamily`.

## 7. 여담

- 스티켈베르거 원소는 이름이 이 정리를 증명한 Ludwig Stickelberger에서 온 것이다(제27장 참고). 원문이 고전 모형으로 $\theta_u=\sum\{a/u\}\sigma_a^{-1}$를 둔 것과 같다.

[^1]: 위의 해설은 정의가 길고 연쇄적이어서, 원문 정의를 하나하나 풀지 않고 "무엇을 한 번에 작게 만드는가"에 초점을 맞췄다.
