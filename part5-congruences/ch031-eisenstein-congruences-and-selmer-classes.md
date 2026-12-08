# 제31장. 아이젠슈타인 합동과 셀머 클래스

> 상위 문서: [GRH 워크북 해설](../README.md) · 제5부 분모와 합동
> 이전 장: [제30장. 합동 모듈](ch030-congruence-modules.md) · 다음 장: [제32장. 유사지표와 길이 상한](ch032-pseudocharacters-and-the-length-bound.md)

| 원제 | Eisenstein congruences and Selmer classes |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T014500--eisenstein-congruences-and-selmer-classes__workbook.html) |
| 체감 난이도 | ★★★★★ (31.1은 계산 가능, 31.2는 선형대수, 31.3 이후는 갈루아 표현 지식이 필요) |
| 증명에서의 역할 | 첨점 형식이 아이젠슈타인 급수와 합동이면 갈루아 표현이 법 $p$에서 가약이 되고, 격자를 잘 고르면 $\mathrm{Sha}_p(\mathbb{Q},k-1)$ 속의 0이 아닌 클래스가 나옴을 보인다(리베의 정리). 합동 길이를 셀머 군의 길이로 누르는 제32장의 선행 작업이다 |

## 1. 개요

[제28장](ch028-tate-twists-and-sha.md)은 마주르–와일스 정리를 블랙박스로 써서 $\mathrm{Sha}_p(\mathbb{Q},e)$의 길이를 베르누이 수로 계산했다. 이 장은 거꾸로 묻는다. $\mathrm{Sha}$ 속의 클래스를 **어떻게 만드는가?** 리베(Ribet)의 답: 첨점 형식 $f$가 아이젠슈타인 급수와 합동이면 $f$의 갈루아 표현 $\rho_f$가 법 $\lambda$에서 가약(reducible)이다. 안정 격자(stable lattice)를 잘 고르면 상삼각 비분할 확대가 되고, 그 우상단 성분이 **분기하지 않는 0이 아닌 클래스**를 준다. 이를 변형 이론의 언어(아이젠슈타인 점에서의 접벡터)로 다시 해석하고 마지막에 CM 체 위의 셀머 군을 지표 성분들로 분해한다.

원문은 이 장의 쓰임을 "사영의 분모 한계와 동시 꼬임 정리가 CM 체 $E=K(\zeta_{q_1})$ 위의 셀머 군을 쓴다"고 밝힌다.

## 2. 배경 지식

### 2.1. 가약 표현

갈루아 군이 2차원 벡터공간에 작용하는 방식(**표현**)을 $2\times2$ 행렬로 쓸 때, 어떤 직선을 보존하면 **가약**(reducible)이라 한다. 그러면 행렬이 $\begin{pmatrix}\chi_1&*\\0&\chi_2\end{pmatrix}$ 꼴이다. 비분할(non-split)이면 $*$를 0으로 만들 수 없다.

### 2.2. 안정 격자의 비유

같은 표현도 어떤 정수 격자(기저)로 보느냐에 따라 법 $\pi$로 줄인 모양이 달라진다. 건물 도면은 같지만 어느 층의 투시도를 그리느냐가 다른 것과 같다. 이 장의 핵심은 "어느 격자를 고르면 비분할 확대가 보이는가"이다.

### 2.3. 변형과 접벡터

법 $p$ 표현 $\rho_0$를 $\varepsilon^2=0$인 환 $\mathbb{F}_p[\varepsilon]$로 **들어 올린**(lift) 것이 1차 변형이다. 1차 변형들의 공간이 코호몰로지 $H^1(G,\mathrm{ad}\rho_0)$와 같다. 이를 점 $\rho_0$에서의 접공간이라 본다.

## 3. 상세

### 3.1. 합동 (31.1절)

$E_k=1-\frac{2k}{B_k}\sum\sigma_{k-1}(n)q^n$이고 $B_{12}=-691/2730$이다. 제30장의 문제 30.2.2에서 $691(E_4^3-E_{12})=432000\Delta$이다.

**(원문 문제 31.1.1) $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$.** 위 식을 법 691로 줄이면 $E_4^3$의 계수가 정수이므로 좌변은 $-691E_{12}=-691-65520\sum\sigma_{11}(n)q^n$ 법 691로 $-65520\sum\sigma_{11}(n)q^n$이다. 그래서 $432000\,\tau(n)\equiv-65520\,\sigma_{11}(n)$. 그런데 $432000+65520=497520=720\cdot691$이므로 $-65520\equiv432000$이다. $432000$은 691과 서로소이므로 소거되어 $\tau(n)\equiv\sigma_{11}(n)$이다. (힌트 "$432000+65520=720\cdot691$"가 이 계산이다.)

**작은 값으로 확인.** $\tau(2)=-24$, $\sigma_{11}(2)=1+2048=2049$이고 $2049+24=2073=3\cdot691$. $\tau(3)=252$, $\sigma_{11}(3)=177148$이고 차이 $176896=256\cdot691$.

**(문제 31.1.2~31.1.3) 일반 소수.** 짝수 $k\ge4$이고 $p$가 $B_k/k$의 분자를 나누면 $\mathbb{Z}_{(p)}$ 계수의 레벨 1 첨점 형식 $g$가 있어 $a_n(g)\equiv\sigma_{k-1}(n)\pmod p$이고 모든 소수 $\ell$에서 $a_n(T_\ell g)\equiv(1+\ell^{k-1})a_n(g)$이다. 델리뉴–세르의 올림 보조정리로 정규화 고유 형식 $f$와 $p$ 위의 소수 $\lambda$가 존재해

$$a_\ell(f)\equiv1+\ell^{k-1}\pmod\lambda\ \ (\text{모든 소수 }\ell).\tag{31.1.1}$$

특히 $a_p(f)\equiv1$이므로 $f$는 $\lambda$에서 **정상**(ordinary)이다. $k=12$이면 $f=\Delta$이고 $\tau(691)\equiv1\pmod{691}$이다.

### 3.2. 격자 (31.2절)

$K$는 $\mathbb{Q}_p$의 유한 확대, $\mathcal{O}$는 정수환, $\pi$는 uniformizer, $\mathbb{F}$는 잔여체이다. $\rho:G\to\mathrm{GL}(V)$는 연속 기약 2차원 표현이다.

**(문제 31.2.1)** $G$-안정 격자가 존재한다. ($G$가 컴팩트하므로 격자의 궤도가 유한하다.) 브라워–네스빗 정리에 의해 한 안정 격자의 법 $\pi$ 줄임의 반단순화가 $\chi_1\oplus\chi_2$ ($\chi_1\ne\chi_2$)이면 모든 안정 격자에서 그렇다.

**(문제 31.2.2~31.2.3) 안정 격자들은 선분을 이룬다.** $\chi_1(\sigma_0)\ne\chi_2(\sigma_0)$인 $\sigma_0$를 골라 고유값 $\lambda_1,\lambda_2$의 고유기저 $e_1,e_2$를 잡는다 (헨젤 보조정리). 기저에서 $\rho=\begin{pmatrix}a&b\\c&d\end{pmatrix}$이고 $m=\min v(b)$, $n=\min v(c)$이면 $L_r=\pi^r\mathcal{O}e_1\oplus\mathcal{O}e_2$가 안정 $\iff-n\le r\le m$이고 모든 안정 격자는 정확히 하나의 $L_r$와 닮음이다. 곧 $\mathrm{PGL}_2(K)$의 트리 위에서 길이 $m+n$의 선분이다.

**(문제 31.2.4)** $m+n\ge1$이고 양 끝점에서는 비분할 확대가 보이며($L_m$에서 $\begin{pmatrix}\chi_1&*\\0&\chi_2\end{pmatrix}$, $L_{-n}$에서 $\begin{pmatrix}\chi_1&0\\ *&\chi_2\end{pmatrix}$), 안쪽 점 $-n<r<m$에서는 $\chi_1\oplus\chi_2$로 분할된다.

**정리 31.2.1 (리베의 보조정리).** $G$-안정 격자로서 그 법 $\pi$ 줄임에서 $G$가 비분할 확대 $\begin{pmatrix}\chi_1&*\\0&\chi_2\end{pmatrix}$로 작용하는 것이 존재한다.

### 3.3. 분기하지 않는 클래스 (31.3절)

세 입력을 쓴다. (D) 갈루아 표현 $\rho_f$의 존재(델리뉴), 프로베니우스 대각합이 $a_\ell(f)$이고 행렬식이 $\chi^{k-1}$. (I) $\rho_f$는 기약(리베). (O) $a_p(f)$가 $\lambda$-단위이면 $\rho_f|_{G_p}$가 한 직선을 안정화하고 그 위에서 관성군이 $\chi^{k-1}$로, 몫에서 비분기 지표로 작용(와일스). 제33장이 (D)에 해당하는 블랙박스를 CM 체 위에서 설명한다.

이제 $k$ 짝수, $4\le k\le p-3$, $p\mid B_k$이고 $f$, $\lambda$는 (31.1.1)을 만족한다.

**(문제 31.3.1)** 브라워–네스빗과 체보타레프로 $\rho_f$의 법 $\lambda$ 반단순화가 $1\oplus\omega^{k-1}$이고 $1\ne\omega^{k-1}$이다. (프로베니우스에서 $x^2-a_\ell x+\ell^{k-1}\equiv(x-1)(x-\ell^{k-1})$.) 정리 31.2.1을 $\chi_1=1$, $\chi_2=\omega^{k-1}$에 적용해 $\bar\rho=\begin{pmatrix}1&\bar b\\0&\omega^{k-1}\end{pmatrix}$를 얻는다.

**(문제 31.3.2~31.3.3)** $\kappa(\sigma)=\bar b(\sigma)\omega^{1-k}(\sigma)$는 $\mathbb{F}(\omega^{1-k})$ 계수의 코사이클이고 클래스가 0이 아니며, $G_p$ 위에서 클래스가 0이다. 마지막 사실은 정리 31.3.2에서 나온다. 정상 직선 $V^+$에 대해 $L\cap V^+$는 포화된 $G_p$-안정 rank-1 부분 모듈이고 그 상은 $I_p$가 $\omega^{k-1}$로 작용하는 직선이며 주어진 불변 직선과 보완적이다. 따라서 국소적으로 분할되어 $\kappa|_{G_p}$가 코바운더리이다.

제28장의 문제 28.1.4와 정리 28.1.1에서 $\mathbb{Z}/p(1-k)$ 계수의 $G_{\mathbb{Q},p}\to G_p$ 제한의 핵이 $\mathrm{Sha}_p(\mathbb{Q},k-1)[p]\cong\mathrm{Hom}(A^{(p-k)},\mathbb{F}_p)$이므로

**정리 31.3.1 (Ribet).** $k$ 짝수, $4\le k\le p-3$, $p\mid B_k$이면 $\mathrm{Sha}_p(\mathbb{Q},k-1)\ne0$이고 $A^{(p-k)}\ne0$.

이는 헤르브란트 정리의 **역**이다. $k=12$, $p=691$이면 입력이 $\Delta$이고, $\mathbb{Q}(\zeta_{691})$의 비분기 순환 691차 확대가 있고 켤레 작용이 $\omega^{-11}=\omega^{679}$로 이루어진다. ($p-k=679$이다.) 따라서 $\mathrm{Sha}_{691}(\mathbb{Q},11)\ne0$이다. 아이젠슈타인 합동은 헥케 대수의 아이젠슈타인 아이디얼로 측정되고 마주르가 무게 2, 소수 레벨에서 도입했다고 원문이 적는다. 정리 28.1.2는 정확한 길이 $v_p(B_k/k)$를 준다(주 추측의 귀결).

### 3.4. 아이젠슈타인 점에서의 접벡터 (31.4절)

아이젠슈타인 급수 $E_k$의 표현 $1\oplus\chi^{k-1}$의 법 $p$ 줄임 $\rho_0=1\oplus\omega^{k-1}$를 **아이젠슈타인 점**이라 한다.

**(문제 31.4.1~31.4.2)** $\rho_\varepsilon=(1+\varepsilon M)\rho_0$로 쓰면 1차 변형들은 $H^1(G_{\mathbb{Q},p},\mathrm{ad}\rho_0)$와 일대일이다. $\mathrm{ad}\rho_0=\mathbb{F}_pE_{11}\oplus\mathbb{F}_pE_{22}\oplus\mathbb{F}_p(\omega^{1-k})E_{12}\oplus\mathbb{F}_p(\omega^{k-1})E_{21}$이고 토러스 $T=\{\mathrm{diag}(1,t)\}$가 네 성분에 무게 $0,0,-1,+1$로 작용한다. 클래스 $\kappa\in H^1(\mathbb{F}_p(\omega^{1-k}))$는 비분할 $\rho_\kappa=\begin{pmatrix}1&\kappa\omega^{k-1}\\0&\omega^{k-1}\end{pmatrix}$를 주고 $\mathrm{diag}(t,1)$로 켤레하면 $\kappa\to t\kappa$이므로 모든 $\rho_{t\kappa}$가 동형이고, $t\to0$에서 $\rho_0$에 접근한다. 1차에서는 무게 $-1$인 변형 $(1+\varepsilon\kappa E_{12})\rho_0$가 된다. 곧 클래스 = 아이젠슈타인 점의 접벡터이다.

**정상 변형.** 변형이 **정상**(ordinary)이라 함은 $G_p$-안정 직합 인자 $L$이 $\mathbb{F}_pe_2$로 줄고 $I_p$가 $\omega^{k-1}$로, 몫에서 자명하게 작용하는 것이다. $t_{\mathrm{ord}}$를 정상 변형 클래스들의 집합이라 한다. 민코프스키 한계로 $p$에서 비분기인 유한 지표는 자명하다는 사실을 쓰면 (문제 31.4.3) $t^{(0)}_{\mathrm{ord}}=0$, $t^{(+1)}_{\mathrm{ord}}=H^1(G_{\mathbb{Q},p},\mathbb{F}_p(\omega^{k-1}))$이다.

**정리 31.4.1.** $t_{\mathrm{ord}}=t^{(-1)}_{\mathrm{ord}}\oplus t^{(+1)}_{\mathrm{ord}}$이고 $t^{(-1)}_{\mathrm{ord}}\cong\mathrm{Sha}_p(\mathbb{Q},k-1)[p]\cong\mathrm{Hom}(A^{(p-k)},\mathbb{F}_p)$.

(문제 31.4.4) $\dim t^{(+1)}_{\mathrm{ord}}\ge1$이고 (31.4.5) 모든 정상 변형의 대각합은 $1+\omega^{k-1}$이다.

**가약성 아이디얼.** 기저 $e_1,e_2$에서 $b,c$를 비대각 성분, $m=\min v(b)$, $n=\min v(c)$로 두고 $I$를 $b(\sigma)c(\tau)$들이 생성하는 아이디얼이라 하면 (문제 31.4.6) $I=\pi^{m+n}\mathcal{O}$이고 $a,d$는 $I$를 법으로 지표이다. (문제 31.4.7) $a\equiv1$, $d\equiv\chi^{k-1}\pmod I$이므로 $v(a_\ell(f)-1-\ell^{k-1})\ge m+n$ ($\ell\ne p$). 곧 대각합의 합동이 높은 거듭제곱으로 성립하면 $m+n$이 크다는 방향(합동이 길이를 위로 누름)이다. 이는 제32장에서 쓰인다.

**(문제 31.4.8) $\Delta$와 $p=691$.** $m+n=1$이어서 닮음을 제외하면 안정 격자가 꼭 둘이다. 또 모든 소수 $\ell\le37$에서 $v_{691}(\tau(\ell)-1-\ell^{11})=1$이다. $\ell=2$로 확인: $\tau(2)-1-2^{11}=-24-1-2048=-2073=-3\cdot691$이므로 691-부치 1이다. 원문은 정리 28.1.2가 $\mathrm{length}\,\mathrm{Sha}_{691}(\mathbb{Q},11)=1$을 준다고 비교한다.

### 3.5. CM 체에서 지표로 (31.5절)

사영의 분모 한계와 동시 꼬임 정리는 제37장의 CM 체 $E=K(\zeta_{q_1})$ 위의 셀머 군을 쓰고 $E\subseteq\mathbb{Q}(\zeta_{q_1d})$이므로 $\mathbb{Q}$ 위에서 아벨이다. $\Gamma=\mathrm{Gal}(E/\mathbb{Q})$의 위수가 $p$와 서로소이면, $\mathcal{O}=\mathbb{Z}_p[\mu_{|\Gamma|}]$에서

**(문제 31.5.1~31.5.3)** 샤피로 보조정리로 $H^1(G_E,W)\cong H^1(G_\mathbb{Q},\mathcal{O}[\Gamma]\otimes W)$이고 $\mathcal{O}[\Gamma]\otimes W\cong\bigoplus_\psi W\otimes\psi$이다. 국소 조건도 성분별이므로

$$\mathrm{Sha}_p(E,e)_\mathcal{O}\cong\bigoplus_\psi\mathrm{Sha}_p(\mathbb{Q},e;\psi)_\mathcal{O}.$$

$\psi$ 성분에서 $p$로 죽는 클래스들은 $H^1(G_\mathbb{Q},\mathbb{F}(\omega^{-e}\bar\psi^{-1}))$로 올라가 $1\oplus\omega^e\bar\psi$의 상삼각 변형을 준다. $E\subseteq\mathbb{Q}(\zeta_p)$이면 $\psi$를 $\omega^j$로 쓰고 $i\equiv-e-j\not\equiv0$일 때 이 성분의 $p$-꼬임은 $\mathrm{Hom}(A^{(i)},\mathbb{F}_p)$이다 (문제 28.2.2). 홀수 $3\le i\le p-2$에서 정리 27.2.2가 $A^{(i)}$의 위수와 비소멸 판정을 주고, $i=1$에서는 $A^{(1)}=0$이다.

### 3.6. 돌아보기 (31.6절)

31.6.1은 "합동과 리베의 격자 선택(정리 31.2.1), 정상 직선(정리 31.3.2)으로 $G_p$에서 0인 0이 아닌 클래스를 구성하는 개요"를 묻고, 31.6.2는 반대 끝점(부분지표 $\omega^{k-1}$, 몫 1)을 쓰면 어떤 국소 분할 단계가 정상성만으로는 안 되는지를 묻는다.

## 4. 직관과 비유

한 표현이 법 $\lambda$에서 두 얼굴(자명 지표 $1$과 $\omega^{k-1}$)로 비친다. 격자의 선택은 카메라 각도다. 두 끝점의 각도에서는 두 얼굴이 "서로 겹쳐 하나로 이어진(비분할) 모습"으로 보인다. 겹침의 정도가 선분의 길이 $m+n$이다. 이 겹침 자체가 $p$에서 분기하지 않는 비자명한 클래스, 곧 $\mathrm{Sha}$의 원소이다. 합동이 높을수록 겹침이 길어지고 $\mathrm{Sha}$ 클래스도 늘어난다.

## 5. 증명 전체에서의 위치

- 문제 31.1.1과 정리 31.3.1, 31.3.2는 [제32장](ch032-pseudocharacters-and-the-length-bound.md)의 길이 한계의 입력이다. 문제 31.1.1은 [제36장](ch036-black-box-galois-representations-of-eigenforms-ii.md)의 문제 36.1.6에서도 쓰이고, 문제 31.2.2, 31.2.4와 정리 31.2.1은 [제104장](../part9-theorem-c/ch104-clearing-a-projection-two-classes.md)에서 쓰인다.
- 31.5절은 [제37장](../part6-data/ch037-the-data.md)의 데이터와 [제110장](../part9-theorem-c/ch110-twists-with-few-congruences.md)(동시 꼬임), [제29장](ch029-the-minus-part-by-gauss-sums.md)(홀수 클래스의 한계)로 이어진다.
- 입력: 제27장의 정리 27.2.2와 문제 27.2.5, 제28장의 정리 28.1.1과 문제 28.1.4, 28.2.1, 제30장의 문제 30.2.2.

## 6. 믿고 쓰는 것

- (D) 델리뉴의 갈루아 표현 존재, (I) 리베의 기약성, (O) 와일스의 정상 표현의 국소 구조는 입력이다.
- 델리뉴–세르의 올림 보조정리, 브라워–네스빗, 체보타레프, 민코프스키 한계, 샤피로 보조정리는 고전이다.
- 정리 28.1.2의 정확한 길이는 마주르–와일스(주 추측)이다.
- Lean 대응: `Selmer.denominatorLe_clearingBound`(사영 분모 한계)와 `Selmer.exists_mFoldTwist_hasDivisibleSelmerLengthLe`(동시 꼬임 정리) 등이라고 원문이 적는다.

## 7. 여담

- 리베의 이 결과(1976)는 쿠머–헤르브란트 방향의 마지막 퍼즐이었던 헤르브란트 정리의 역을 첨점 형식과 합동으로 푼 것으로 유명하다. 원문은 이를 "헤르브란트 정리의 역"이라 부른다.
- 마주르는 무게 2, 소수 레벨에서 **아이젠슈타인 아이디얼**을 도입했다(원문 31.3절).
