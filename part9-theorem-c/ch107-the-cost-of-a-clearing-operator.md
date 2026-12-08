# 제107장. 지우기 연산자의 비용

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제106장. 길이로 제한되는 합동](ch106-congruences-bounded-by-lengths.md) · 다음 장: [제108장. 보조 소수: 비용 없는 짝수 류](ch108-auxiliary-primes-even-classes-at-no-cost.md)

| 원제 | The cost of a clearing operator |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T060450--the-cost-of-a-clearing-operator__workbook.html) |
| 체감 난이도 | ★★★★★ (작은 수치 계산 몇 개만 ★★☆☆☆) |
| 증명에서의 역할 | 하나의 지우기 연산자 $C_\ell$의 고유값을 지표 분리, 길들인 분기, 코사이클 길이의 비용으로 눌러 [제103장](ch103-denominators-of-projections-to-lifts.md)의 사영 정리에 고유값 입력을 공급한다 |

## 1. 개요

[제103장](ch103-denominators-of-projections-to-lifts.md)은 정수 형식을 리프트 공간으로 사영할 때의 분모를 지우는 연산자 $C_\ell$이 존재하고 그 고유값이 $\mathrm{val}_+(\iota\mu)\le\mathrm{sel}+2t'\mathrm{ram}+r'\mathrm{loc}_\ell+\varepsilon_\ell$을 만족한다는 정리 107.1.2를 증명 없이 인용했었다. 이 장이 그 정리의 **진술**을 제시하고 각 비용 항이 어디서 나오는지 설명한다.

비용은 세 갈래로 나뉜다. (1) **지표 분리 비용**: 정규화된 표현의 흔적에는 주 합성분에 더해 자명 지표를 포함한 $t'$개의 순환 지표 $\chi_{\mathrm{cyc}}^{-e}$가 섞여 있고, 이들을 가르는 비용이 $\ell$의 거듭제곱이다(정의 107.1.1). (2) **길들인 분기 비용**: 꼬임의 분기와 $M$ 위 자리에서의 길들인 관계. (3) **코사이클 길이**: 셀머 길이, 홀수 클래스의 길이 $o_\ell$, 결정질 여길이. 짝수 클래스의 길이는 따로 들어가지 않는다(제108장의 보조 소수가 처리).

원문은 이 장의 핵심 정리 107.1.1과 107.1.2를 "증명에서 읽은 입력"으로 받아들이고, 산술적 부분(문제 107.1.2~107.1.6)만 직접 증명한다. 아래에서도 그렇게 정리한다.

## 2. 배경 지식

### 2.1. 앞 장들에서 가져오는 것

- [제106장](ch106-congruences-bounded-by-lengths.md): 리벳 코사이클, 상대 피팅 추정, 블록 행렬식 경계, 1차 경계(정리 106.3.3).
- [제103장](ch103-denominators-of-projections-to-lifts.md): 지우기 경계 $\mathrm{cl}_\ell$과 $\varepsilon_\ell$, 정규화된 표현의 흔적 공식, $n_\ell=\mathrm{val}_\ell(\mathcal N)$.
- [제105장](ch105-the-local-loss-and-the-sparse-places.md): 국소 허용치 $\mathrm{loc}_\ell$.

### 2.2. 순환 지표 분리

정규화된 표현의 흔적은 $\hat\xi(g)\mathrm{tr}R(g)+\sum_{0\le e<t'}\chi_{\mathrm{cyc}}(g)^{-e}$이다. 이 합에서 $e$번째 항만 뽑으려면 서로 다른 값 $\chi_{\mathrm{cyc}}(g)^{-e}$들을 라그랑주 보간으로 가르는데, 보간 다항식의 분모가 "값들의 차의 곱"이고 이것이 $\ell$-진으로 얼마나 큰지가 비용이다.

## 3. 상세

### 3.1. 분리 비용 (정의 107.1.1, 문제 107.1.1, 107.1.2)

**정의 107.1.1.** $y:=\Delta/2=r^8$, $h_\ell:=0$ ($\ell>\max(q_1d,t)$) 또는 $h_\ell:=n_\ell$ (그 밖), $c_{\mathrm{sep}}:=\ell^{yh_\ell}$.

**(원문 문제 107.1.1)** $\chi_{\mathrm{cyc}}(g_{\mathrm{cyc}})$가 $\chi_{\mathrm{cyc}}(G_E)$를 위상적으로 생성하고 $0<a<t$에서 $\chi_{\mathrm{cyc}}(g_{\mathrm{cyc}})^a-1\mid\ell^{h_\ell}$이 되는 $g_{\mathrm{cyc}}\in G_E$가 있다. $\ell$이 크면(컷오프 초과) 관성이 법 $\ell$ 순환 지표 위로 전사이므로 [제104장](ch104-clearing-a-projection-two-classes.md)의 문제 104.3.4(생성원 거듭제곱에서 $g^a-1$이 단위)로 $h_\ell=0$이다. 작으면 선택된 자리 $w$의 프로베니우스를 쓴다. 그 순환 값은 $|k_w|=p_i$이고 $p_i^a-1\mid\mathcal N$ ($1\le a\le rt$)이므로 문제 104.3.5로 $\mathrm{val}\le n_\ell$.

**(원문 문제 107.1.2) 직접 계산.** $\ell=3$에서 값 $1,4,16$ ($u=4$의 거듭제곱 $u^0,u^1,u^2$)를 보간한다. 라그랑주 보간의 분모(차의 곱)는 각각

- 값 1: $(1-4)(1-16)=(-3)(-15)=45$,
- 값 4: $(4-1)(4-16)=3\cdot(-12)=-36$,
- 값 16: $(16-1)(16-4)=15\cdot12=180$.

$45=9\cdot5$, $36=4\cdot9$, $180=4\cdot9\cdot5$이므로 모두 3-진 위수가 2이다. 따라서 각 보간 다항식에 $9$를 곱하면 3-진 정수 계수가 된다. 일반적으로 $\prod_{i<t',i\ne e}(u^e-u^i)$는 $c_{\mathrm{sep}}$를 나눈다. 힌트는 $u^e-u^i=u^i(u^{e-i}-1)$이고 $t-1\le\Delta/2$라는 것이다. 이 모든 조각이 비용 $\ell^{yh_\ell}$의 이유이다.

### 3.2. 길들인 분기 비용 (문제 107.1.3)

길들인 관성 원소 $\delta$에서 어떤 다항식 관계 $(U(\delta)-1)\,o(U(\delta))=0$이 성립하고 지표 $\xi(\delta)=1$이면, 지표 $\xi$에 대한 모든 리벳 코사이클 $z$가 $o(1)z(\delta)=0$을 만족한다.

**(원문 문제 107.1.3)** $(U-1)(U-\lambda)=0$이면 $o=\lambda-X$, $U^{\mathcal N}=1$이면 $o=\sum_{i<\mathcal N}X^i$이고 $o(1)=\mathcal N$이다.

**모형 계산.** $S_3$ 모형에서 $\delta$를 3-순환으로 한다. $\delta^3=1$이므로 $(X-1)(1+X+X^2)=X^3-1$이 $U_1(\delta)$와 $U_2(\delta)$를 모두 소멸시킨다. 그래서 부호 지표에 대한 모든 리벳 코사이클에서 $3z(\delta)=0$이다. 직접 확인: $\mathrm{sgn}(\delta)=1$이므로 $z(\delta^3)=z(\delta)+\rho(\delta)z(\delta^2)=\dots=3z(\delta)$이고 $\delta^3=1$에서 $z(1)=0$ ($z(1\cdot1)=z(1)+z(1)$이므로).

일반 증명에서는 꼬임의 각 자리 $w\in Q_\vartheta$에서 $s_w$와 $(s_w^c)^{-1}$에 $o=\hat\vartheta(\delta)-X$를, $M$ 위의 최대 $4f$개의 자리(단 $\ell$ 위가 아닌)에 $o=\sum_{0\le i<\mathcal N}X^i$를 부여하면 $\mathrm{val}_+(o(1))$의 합이 $2\,\mathrm{ram}+8fn_\ell$ 이하이다.

### 3.3. 보조 지수를 가진 1차 경계 (정리 107.1.1)

[제106장](ch106-congruences-bounded-by-lengths.md)의 유한군 1차 경계(정리 106.3.3)를 보조 소수(제108장)가 있는 일반 군 경우로 확장한 것이 정리 107.1.1이다. 원문은 이를 "Status: taken from the proof"로 받아들이고 구성만 설명한다.

- 각 보조 지수 $j$에 두 쌍 $(s_{jb},\mathrm{Fr}_{jb})$ ($b=0,1$)가 있고 각 쌍은 길들인 관성 생성원과 프로베니우스이다(두 번째 쌍은 복소켤레 $c$를 취한 것).
- 보조 소수 $w_j$는 제108장 정리 108.3.3에서 선택되며 짝수 클래스에 대해 $\ell^{yh}z(s_{w_j})=0$이라는 소멸 입력을 준다.
- **한 걸음의 비용**: 프로베니우스 차 행 $w$를 더할 때마다 $\mathsf C X_j$ 인자가 붙는다($\mathsf C=\ell^{yh}$). 이는 문제 106.3.2의 $a\,\mathrm{Fitt}_0(\dots)\subseteq\mathrm{Fitt}_0(\dots)$에서 $a=\mathsf CX_j$를 쓴 것이다.
- 결과: $\prod_jX_j$의 계수가 $c\in\mathcal O$의 상이고

$$\mathrm{ord}\,c\le b_{\mathrm{main}}+\sum_{0\le e<t'}b_e+t'\Bigl(\sum_w\mathrm{ord}\,o_w(1)+2n_{\mathrm{det}}\mathrm{ord}\,\mathsf C\Bigr)+(n_{\mathrm{aux}}+1)\mathrm{ord}\,\mathsf C.$$

갈루아 쪽 응용에서 $b_{\mathrm{main}}$은 $\ell$ 위의 쌍대 결함들의 합과 결정질 셀머 가군의 길이(정규화 길이 $\le\mathrm{sel}$)이고, $b_e$는 $\chi_{\mathrm{cyc}}^{-e}$에 대한 결정질 여길이와 홀수 클래스 길이(정규화 길이 $\le o_\ell$, 정리 28.3.2)이다. 앞쪽 합은 $r'\mathrm{loc}_\ell$ 이하다(제105장 문제 105.1.2). 짝수 클래스의 길이는 항으로 들어가지 않는다는 점이 이 방식의 핵심이다. 그 이유는 짝수 클래스가 $\ell^{yh}$로 죽는다(보조 소수 시험의 결과)는 것이다.

**(원문 문제 107.1.4)** 개수 가정 $n_{\mathrm{det}}\le2(n_{\mathrm{aux}}+n_{\mathrm{test}})$, $(n_{\mathrm{aux}}+n_{\mathrm{test}})yh\le y^{22}h$ 아래서 분리와 시험 비용 $(2t'n_{\mathrm{det}}+n_{\mathrm{aux}}+1)yh\ll ty^{22}n_\ell$이다. 이어서 정리 107.1.1의 오른쪽 항들의 비용 합이 $2t'\mathrm{ram}+\varepsilon_\ell$ 이하임이 나온다(여기서 $\varepsilon_\ell$의 첫 항 $t\,o_\ell$, 둘째 항 $8ft\,n_\ell$, 셋째 항 $2n_\ell$이 각각 쓰인다). 그러므로 제103장의 $\varepsilon_\ell$이 "홀수 클래스, $M$ 위 자리, 멱등원과 안정자"를 지불한다는 원문의 해설과 맞는다. 이 문제는 [제103장](ch103-denominators-of-projections-to-lifts.md)의 정의 103.1.2에서 인용된다.

### 3.4. 한 연산자의 경계 (정리 107.1.2)

**정리 107.1.2.** 꼬임 $\vartheta$가 분기 $\mathrm{ram}$ 이하의 보조 꼬임이고 $\mathcal F$가 셀머 한계 $\mathrm{sel}$의 리프트 생성자로 생성되면, 어떤 $C_\ell\in\mathrm{End}_{\mathbb C}\mathcal F$가 있어 (a) 분해되는 자리 $w$의 헤케 다항식 연산자의 고유 방향을 보존하고, (b) 모든 고유값 $\mu$가 $\mathrm{val}_+(\iota\mu)\le\mathrm{sel}+2t'\mathrm{ram}+r'\mathrm{loc}_\ell+\varepsilon_\ell$을 만족하며, (c) $y$가 $\iota$에서 정수이고 거짓 리프트에 직교하면 $C_\ell(\mathrm{pr}(y))$가 $\iota$에서 정수이다.

이것은 Lean 형식화에서 읽어 온 결과이다("Status: read from the proof; not proved here"). 연산자는 보조 수준에서 지우기로 대각 연산자를 만들고 $\mathcal N^2$을 곱해 얻는다. 한 $\mathcal N$은 유형 사영을 정수로 만들고, 다른 하나는 보조 수준의 노름 연산자에서 나오며 두 인자의 부치가 $2n_\ell$이다.

**(원문 문제 107.1.5)** 리프트 생성자들의 기저에서 각 대각 연산자 $D_j$ (제 $j$ 기저 리프트를 특별히 지정한 연산자)가 고유값 $\lambda_{jk}$를 가질 때, $C_\ell=\sum_ja_jD_j$로 고르면 제 $k$ 기저 리프트 위의 고유값 $\mu_k$가 $|\iota(\mu_k)|_\ell=\max_j|\iota(\lambda_{jk})|_\ell$이고 (b)를 만족한다. 이는 잔여체가 무한이어서 초평면 피하기가 가능하다는 사실에 의존한다.

**(원문 문제 107.1.6) 작은 예.** 환원된 고유값 행이 $(1,0,1),(0,1,1),(1,0,1)$일 때 계수 $d_1,d_2,d_3$로 결합하면 성분은 $d_1+d_3,\ d_2,\ d_1+d_2+d_3$이다. $x=d_1+d_3$, $y=d_2$로 두면 $(x,y,x+y)$. $\mathbb F_2$에서는 세 값이 모두 0이 아닐 수 없다($x=y=1$이면 $x+y=0$). 반면 $\mathbb F_4$에서 $\omega\notin\{0,1\}$이면 $(d_1,d_2,d_3)=(1,\omega,0)$이 $(1,\omega,1+\omega)$를 주어 모두 0이 아니다($1+\omega\ne0$이므로 $\omega\ne1$). 그래서 계수 잔여체가 충분히 커야(무한이어야) 한 결합이 모든 성분에서 단위가 되는 선택이 가능하다는 것을 예시한다.

### 3.5. 되돌아보기

원문 문제 107.2.1은 보조 소수 $w_j$에서 길들인 생성원과 그 켤레 역원에서의 평가 차가 $z+z^c$의 평가가 되는 이유를 묻는다. 힌트는 지표가 두 원소에서 자명하고 $\xi_e(g^c)=\xi_e(g)$이므로 $z(g)-z((g^c)^{-1})=z(g)+z(g^c)$ (코사이클 성질에서 $z(g^{-1})=-g^{-1}z(g)$이고 지표가 자명하므로)라는 것이다. 즉 $z^+=z+z^c$는 짝수 클래스이고, 이전의 소멸 조건 아래 $\mathsf Cz^+(s_{w_j})=0$.

## 4. 직관과 비유

분모 지우기는 시험지 채점과 같다. 고유값 경계는 "한 문제를 정확히 채점하려면 정정 도구가 얼마나 필요한가"에 대한 상한이다. 도구 값은 세 곳에서 나간다. 비슷한 답안(순환 지표)을 가르는 데, 이상한 답안(길들인 분기)을 보정하는 데, 해설서(코사이클)의 길이를 읽는 데. 짝수 클래스는 따로 비용을 내지 않는다. 그 몫은 시험 감독(보조 소수)이 미리 처리해 두었기 때문이다.

## 5. 증명 전체에서의 위치

- 정리 107.1.2는 [제103장](ch103-denominators-of-projections-to-lifts.md)의 정리 103.1.1의 증명에서 쓰이고(원문 "Used in: Chapter 103"), 정의 107.1.1과 정리 107.1.1은 제108장에서, 정리 107.1.1은 제109장에서도 쓰인다.
- [제105장](ch105-the-local-loss-and-the-sparse-places.md)의 국소 손실 $r'\mathrm{loc}_\ell$, [제106장](ch106-congruences-bounded-by-lengths.md)의 상대 피팅 추정, 제104장의 문제 104.3.4, 104.3.5가 입력이다.
- 결과적으로 사영의 분모(정리 103.1.1)가 $\mathrm{cl}_\ell\log\ell$ 이하라는 것이 나오고, 이것이 정리 C(그람 행렬식의 하한)의 "나누어떨어짐" 쪽 입력이 된다.

## 6. 믿고 쓰는 것

- **정리 107.1.1**: 증명에서 읽어 온 것(Status: taken from the proof [GL]). 곱 구조에서 다항 대수 위 행렬의 피팅 아이디얼 추정, 아미추르 공식, 브라우어–네스빗이 그 안에서 쓰인다.
- **정리 107.1.2**: Lean 형식화에서 읽은 것(Status: read from the proof; not proved here). 문제 106.3.6, 107.1.2~107.1.4가 그 경계의 산술을 모형화하고 증명한다.
- 짝수 클래스의 소멸 입력(정리 108.3.3(d)), 홀수 클래스의 길이 경계(정리 28.3.2).

## 7. 여담

원문 문제 107.1.5의 참고문헌 [Sim]은 Simkin의 "Lean proof of GRH의 완전한 산문화(prosification)"이다. 이 증명 시리즈가 Lean 형식화(Sernau)와 증명의 산문 재구성(Simkin, Liu 등 여러 문서)에 기대 있음을 보여 준다. 정리 107.1.2도 Lean의 `exists_operator_ellVal_le_liftValuationBound`에 대응한다.
