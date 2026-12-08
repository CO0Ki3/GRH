# 제48장. 크기, 합동 이득, 개수: 남은 항들

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제47장. 살아남는 항: 지표, 소행렬식, 합동 절약](ch047-which-terms-survive-characters-minors-and-the-gain-at-the-level.md) · 다음 장: [제49장. 판별식이 작은 격자: 지겔 보조정리와 높이 제타 함수](ch049-lattices-of-small-discriminant.md)

| 원제 | Size, congruence saving and count: the remaining terms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T080300--size-gain-and-count-the-remaining-terms__workbook.html) |
| 체감 난이도 | ★★★★★ (48.1과 48.3의 작은 예시는 ★★★☆☆) |
| 증명에서의 역할 | 47장에서 남은 항 $\Gamma^*$의 진폭 합을 "각 항의 크기의 합"으로 누르고, 쌍(pair)별로 합동 이득과 개수를 곱해 띠 추정(정리 47.3.3)의 입력인 쌍 부등식과 전체 진폭 정리를 증명한다. |

## 1. 개요

[제47장](ch047-which-terms-survive-characters-minors-and-the-gain-at-the-level.md)은 살아남은 항 $\Gamma^*$에 대해 "합동 이득을 쓰면 작다"는 결론을 **입력으로 받아** 띠 추정을 얻었다. 이 장은 그 입력의 증명 구조를 보여 준다. 흐름은 이렇다.

1. 한 블록의 절단 진폭 합의 노름은 각 "근사 대표원"의 **크기** $\mathrm{sz}(\gamma)$의 합으로 위에서 눌린다(정리 48.2.1).
2. 제곱하면 **쌍**의 곱 $\mathrm{sz}(\gamma)\mathrm{sz}(\gamma')$에 대한 합이 된다.
3. 쌍의 곱은 **공통 격자의 판별식** $\mathrm{dsc}(\gamma,\gamma')$의 음의 $k$-제곱으로 눌린다(합동 이득, 정리 48.3.1).
4. 판별식의 역제곱 가중합은 **개수 정리**(48.3.2, 증명은 49장)로 눌린다.

즉 "크기를 위에서 누르는 것 = 크기 대 나누어떨어짐"의 큰 그림이 여기서 구체적 부등식으로 나타난다.

## 2. 배경 지식

- **코시-슈바르츠**: $(\sum x_jy_j)^2\le(\sum x_j^2)(\sum y_j^2)$. 가중치를 넣은 버전을 이 장에서 쓴다.
- **격자 합의 평균**: 격자 $L$ 위에서 점 $a$를 임의로 평행이동할 때 $\sum_{v\in L}\mathsf h(a+v)$의 평균은 $\int\mathsf h/\mathrm{covol}(L)$. "격자가 성글수록(covolume이 클수록) 점이 적게 걸린다."
- **그람 행렬식**: 벡터들의 내적 행렬의 행렬식은 평행체 부피의 제곱이다. 내적이 모두 정수이면 그람 행렬식은 양의 정수이므로 1 이상이다.

## 3. 상세

### 3.1. 한 자리에서의 크기 (원문 §48.1)

**(문제 48.1.1 직접 풀기)** 가중 코시-슈바르츠: $x_j,y_j\ge0$, $v_j>0$에 대해

$$\Bigl(\sum_jx_jy_j\Bigr)^2\le\Bigl(\sum_j\frac{x_j^2}{v_j}\Bigr)\Bigl(\sum_jy_j^2v_j\Bigr).$$

$x_j/\sqrt{v_j}$와 $y_j\sqrt{v_j}$에 보통의 코시-슈바르츠를 쓴 것이다. $x=(1,2)$, $y=(3,1)$, $v=(2,\tfrac12)$이면 좌변은 $(3+2)^2=25$. 우변은 $\sum x_j^2/v_j=\tfrac12+\tfrac{4}{1/2}=\tfrac{17}2$, $\sum y_j^2v_j=18+\tfrac12=\tfrac{37}2$이므로 $\tfrac{629}4=157.25$. $25\le157.25$로 성립.

**(문제 48.1.2)** 평균값 공식과 문제 47.3.4를 합쳐 $\mathsf h(y)=(1+|y|^2)^{-k'-1}$이면 평균은 $\pi^{k'}/(k'!\,\mathrm{covol}(L))$. $L=(2+\mathrm i)\mathbb Z[\mathrm i]^2$이면 $\mathbb Z[\mathrm i]^2$의 covolume이 1이고 $(2+\mathrm i)$배는 복소 한 차원당 넓이를 $|2+\mathrm i|^2=5$배 하므로 covolume $=25$, 평균은 $\pi^2/(2\cdot25)=\pi^2/50\approx0.197$.

**(문제 48.1.3)** 내적이 모두 정수인 계수 $n'$ 격자의 covolume은 1 이상이다(covolume의 제곱이 양의 정수인 그람 행렬식이므로).

**(문제 48.1.4)** 한 행의 경우 $\int_{\mathbb C^{k'}}\det(A+v^*v)^{-k'-1}dy=|\alpha|^{-2k'}(\det A)^{-k'}\pi^{k'}/k'!$ ($v=\alpha y+y_0$). 원문은 일반 $i'$행에 대해서는 Hua의 고전 부등식을 상태 "classical"로 인용한다.

### 3.2. 항 하나의 크기 (원문 §48.2)

수 많은 정의가 나열된다. 요약하면 다음과 같다.

- **안정 집합, "합의(agrees)"**: 지표가 일치하는 $s$. (47장)
- **셀 계수**(cell rank) $\mathrm{cr}(\gamma)\in\{0,\dots,\varrho+1\}$: $\gamma$가 베셀 깃발을 얼마나 높이까지 "올려 보내는가"를 나타내는 정수. $\mathrm{cr}(\gamma)=\varrho+1\iff\mathrm{disc}(\gamma)\ne0$.
- **근사 대표원**(near representatives): 이중 잉여류의 대표원 중 아르키메데스 점 $y$와 $\gamma_\infty^{-1}y$가 둘 다 "상자 안"(boxed; 베셀 길이가 $b^{6(\varrho+1)+2}$ 이하)에 있는 것.
- **구경**(caliber): $\mathrm{cal}(\gamma)=M^{2f\min(\varrho,\mathrm{cr})}\dfrac{\max(\ldots,\prod_\tau|\tau(\mathrm{disc}\,\gamma)|)}{I(\gamma)I'(\gamma)}$. 레벨 $M$의 거듭제곱과 소행렬식·판별식의 크기를 한 번에 담는 양이다.
- **크기** $\mathrm{sz}(\gamma)=\mathrm{ts}^2\bigl(D_{\mathrm{cell}}(\gamma)/(\mathrm{pc}\cdot\mathrm{cal}(\gamma)^k)\bigr)^{1/2}$. 여기서 $\mathrm{ts}=b^{kf/4}$(꼬리 척도), $\mathrm{pc}=|\bar R_0|n_{\mathrm{cl}}/N^{kf}$(쌍 척도).

크기 정리의 증명은 슈어 시험(Schur test)에 코시-슈바르츠(문제 48.1.1)를 적용해 $\gamma$의 궤도 합과 $\gamma^{-1}$의 궤도 합을 짝지어 $I(\gamma)$와 $I'(\gamma)$를 얻는 식이며, 국소 우세함수에 Hua 부등식을 쓴다. 원문은 이 부분의 상세를 [Sim]에 돌린다.

**정리 48.2.1**(크기; **입력**): 안정 집합 $\mathfrak S\subseteq\Gamma^*$에 대해

$$\|\mathrm{Amp}^\flat(\mathfrak S;c,s,c')\|\le\nu\sum_{\gamma\in\mathrm{Rep}(\mathfrak S;c,s,c')}\mathrm{sz}(\gamma).$$

### 3.3. 합동 이득과 개수 (원문 §48.3)

**(문제 48.3.1)** 두 벡터 $i$-쌍의 내적 행렬의 행렬식에 대해 $|\det\langle x_a,y_b\rangle|^2\le\det\langle x_a,x_b\rangle\det\langle y_a,y_b\rangle$ (그람 행렬이 양의 준정부호). 내적이 모두 $M'\mathbb Z[\mathrm i]$에 속하고 행렬식이 0이 아니면 $|\det|\ge M'^i$이므로 두 그람 행렬식의 곱이 $M'^{2i}$ 이상이다. 이것이 **합동 이득의 핵심 원리**다. "내적이 $M'$의 배수이면 두 그람 행렬식의 곱이 크다."

**(문제 48.3.2 직접 풀기)** $\zeta_1\in\mathbb Q(\mathrm i)$, $\zeta_1\bar\zeta_1=1$, $\zeta_1\neq1$이고 $D'(1-\zeta_1)\in M'\mathbb Z[\mathrm i]$이면 $D'\ge M'/2$. 이유는 $D'(1-\zeta_1)\ne0$이 $M'\mathbb Z[\mathrm i]$의 영이 아닌 원소라 절댓값이 $M'$ 이상이고 $|1-\zeta_1|\le2$이기 때문이다. 예: $\zeta_1=(-12+5\mathrm i)/13$, $|\zeta_1|^2=(144+25)/169=1$. $M'=5$, $D'=13$: $13(1-\zeta_1)=13+12-5\mathrm i=25-5\mathrm i=5(5-\mathrm i)\in5\mathbb Z[\mathrm i]$. $|5-\mathrm i|^2=26$이므로 $|1-\zeta_1|=5\sqrt{26}/13\approx1.961\le2$. $D'=13\ge5/2$.

**(문제 48.3.3)** $17$ 위의 두 자리에서 행렬식의 노름이 얼마나 나뉘는지 보는 예다. $h=\mathrm{diag}(1,-5)$, $\gamma=\begin{pmatrix}g_1&5g_2\\g_2&g_1\end{pmatrix}$, $g_1+g_2\sqrt5=(9+4\sqrt5)^3$. 직접 계산하면 $(9+4\sqrt5)^2=161+72\sqrt5$, $\times(9+4\sqrt5)$는 $1449+644\sqrt5+648\sqrt5+1440=2889+1292\sqrt5$. $\det(e_2,\gamma e_2)=-5g_2=-6460=-4\cdot5\cdot17\cdot19$이므로 $17$로 나뉜다. $17=(4+\mathrm i)(4-\mathrm i)$이므로 두 소 자리 모두에 속하고, 노름 $6460^2=289\cdot144400$은 $17\cdot17$로 나뉜다(원문 일치). 이것이 "$s$가 두 자리에서 만난다 $\Rightarrow$ 행렬식이 $|k_w|^2$으로 나뉜다"는 47장 만남 노름의 구체 예다.

**정의 48.3.1**(공통 링크, 항 격자, 공통 격자, 판별식 $\mathrm{dsc}(\gamma,\gamma')$, 여차원 $\mathrm{crk}$, 링크 여차원 $\mathrm{lcr}$)은 기술적이다. 두 항 $\gamma,\gamma'$이 같은 블록에 있을 때 둘이 공유하는 $X_0$의 부분공간과 그 위의 격자를 정의하고 그 판별식이 "공통 격자의 크기"를 잰다.

**정리 48.3.1**(합동 이득; **입력**): $i=\mathrm{lcr}$, $\ell=\mathrm{crk}$일 때

- (a) $0\le t_0\le\mathrm{mt}(s)$에 대해 $(\mathrm{dsc}\cdot X)^2\le(2/M)^{2if}\mathrm{cal}(\gamma)\mathrm{cal}(\gamma')$ ($i=0$이고 $\mathrm{cr}(\gamma)=\varrho+1$이면 $X=t_0$, 아니면 $X=1$).
- (b) $\ell\le i+(\mathrm{cr}(\gamma)-\varrho)_+$. (c) $i=0$이면 $\mathrm{disc}(\gamma)=0\iff\mathrm{disc}(\gamma')=0$. (d) $\mathrm{dsc}\ge1$이고 근사 대표원 쌍에서 $\ell\le(\varrho+1)^3$, $\mathrm{dsc}\le b^{(\varrho+1)^3f}$.

(a)의 $(2/M)^{2if}$가 합동 이득이다. 링크가 다르면 $i\ge1$이고 $M^{-2if}$ 거듭제곱이 큰 절감을 준다. 링크가 같으면 $i=0$이므로 이 절감이 없고 대신 $t_0\le\mathrm{mt}(s)$의 만남 이득만 쓴다.

**정리 48.3.2**(개수; **입력**, 증명은 49장): $0\le\ell\le(\varrho+1)^3$에 대해 쌍의 $\mathrm{dsc}^{-k}$ 합은 $\mathrm{ts}^{\ell+2}\mathrm{pc}$ 이하.

### 3.4. 쌍 (원문 §48.4)

**(문제 48.4.1)** $(\mathrm{dsc}\cdot\eta)^2\le\mathrm{cal}(\gamma)\mathrm{cal}(\gamma')$이고 $D_{\mathrm{cell}}\le D$이면 $\mathrm{sz}(\gamma)\mathrm{sz}(\gamma')\le\mathrm{ts}^4D/(\mathrm{pc}\,\eta^k\mathrm{dsc}^k)$. 크기의 정의에서 곱을 하면 $\mathrm{ts}^4\bigl(D_{\mathrm{cell}}(\gamma)D_{\mathrm{cell}}(\gamma')\bigr)^{1/2}/(\mathrm{pc}\,(\mathrm{cal}\,\mathrm{cal}')^{k/2})\le\mathrm{ts}^4D/(\mathrm{pc}(\mathrm{dsc}\,\eta)^k)$ 이므로 한 줄이다.

**(문제 48.4.2)** 쌍을 여차원 $\ell$별로 분류하면 합이 $\mathrm{ts}\cdot B$ 이하 ($\ell$의 가능한 값이 $\mathrm{ts}$개 이하).

**문제 48.4.3**: $D_{\mathrm{main}}$의 상한 $(M/b^6)^{kf}D_{\mathrm{id}}$를 써서 $\mathrm{ts}^8D_{\mathrm{main}}(2/M)^{kf}\le(2b^{-4})^{kf}D_{\mathrm{id}}$ 등을 확인한다(레벨 $M$이 상쇄되고 $b$의 음의 거듭제곱이 남는다).

**문제 48.4.4, 48.4.5**: 링크는 같지만 같은 링크 클래스가 아닌 쌍은 $\mathrm{disc}=0$, $\ell=0$으로 $\mathrm{ts}^{-10}D_{\mathrm{id}}$. 같은 링크 클래스인 쌍은 $\ell\le1$, $\eta=z_0$, $D=D_{\mathrm{main}}$으로 $(b^{2f}/z_0)^kD_{\mathrm{main}}$.

**정리 48.4.1**(쌍): (a) 같은 링크 클래스가 아닌 쌍의 $\mathrm{sz}\,\mathrm{sz}$ 합은 $b^{-\epsilon kf}D_{\mathrm{id}}$ 이하. (b) 같은 링크 클래스이고 $z_0\le\mathrm{mt}(s)$인 쌍의 합은 $(b^{2f}/z_0)^kD_{\mathrm{main}}$ 이하.

### 3.5. 절단에서 전체 진폭으로 (원문 §48.5)

절단 진폭과 전체 진폭의 차는 **꼬리 정리 48.5.1**로 막는다. 모든 $\mathfrak S$, $\mathcal B$에 대해 정규화한 차의 제곱합이 $n_{\mathrm{cl}}|\mathcal B|b^{-2k^3f}/4$ 이하이고, 데이터에서는 $|\bar G|\le M^{fr^2}$, $M\le b^{22}$, $r=k+2\varrho+1$이므로 $b^{-(2k^3-22r^2)f}D_{\mathrm{id}}$로 모든 고정된 $A$에 대해 $b^{-A}D_{\mathrm{id}}$ 이하다($k\asymp x^5$이므로 $k^3$이 $r^2$을 압도한다).

**정리 48.5.2**(전체 진폭): $C\subseteq\bar G$가 스칼라 잉여류를 피하면

$$\Bigl(\sum_{s\in C}\|\mathcal K_s-\rho_{\mathrm{Bes}}(s)\|_{HS}^2\Bigr)^{1/2}\le\sqrt{\mathcal J(C)}+O(b^{-4})\sqrt{D_{\mathrm{id}}},$$

$z_0\le\mathrm{mt}(s)$ ($s\in C$)이면 $\mathcal J(C)\le(b^{2f}/z_0)^kD_{\mathrm{main}}$. 띠 $\mathcal B_j$에서 $\mathrm{mt}\ge(M/b)^f$이므로 $\mathcal J(\mathcal B_j)\le b^{-3kf}D_{\mathrm{id}}$ (문제 48.5.4)이고, **따름정리 48.5.3**(띠 추정) $\sum_{s\in\mathcal B_j}\|\mathcal K_s-\rho_{\mathrm{Bes}}(s)\|^2\ll b^{-8}D_{\mathrm{id}}$를 얻는다. 원문은 Lean 쪽에서는 $b^{-12}D_{\mathrm{id}}$가 나온다고 덧붙인다.

### 3.6. 되돌아보기 (원문 §48.6)

문제 48.6.1은 쌍 부등식의 증명 개요를 재구성하라는 것(합동 인자가 두 크기의 곱에 어떻게 들어가는지, 여차원 합을 어떻게 누르는지). 48.6.2: 같은 링크 클래스인 쌍은 정리 48.4.1(b)만으로는 $D_{\mathrm{main}}$ 크기의 양이라 버릴 수 없고, 서로 다른 링크 쌍을 무시할 수 있게 해 주는 것이 합동 추정의 인자 $(2/M)^{2if}$라는 것을 설명하라는 문제다.

## 4. 직관과 비유

공사장에서 수많은 트럭(항)이 짐(진폭)을 나른다. 전체 무게는 트럭 한 대씩의 무게의 합 이하다(정리 48.2.1). 무게를 제곱해서 따지면 "트럭 두 대씩 짝"의 곱이 되고, 두 트럭이 같은 도로(같은 블록)를 달릴 때 도로의 규칙(합동)이 두 트럭의 합쳐진 무게에 상한을 건다. 그 상한은 도로가 얼마나 겹치는지(공통 격자의 판별식)에 반비례한다. 마지막으로 가능한 경로(쌍)의 수를 세어서(개수 정리) 합을 눌러 이긴다.

## 5. 증명 전체에서의 위치

- 정리 48.5.2, 따름정리 48.5.3은 [제47장](ch047-which-terms-survive-characters-minors-and-the-gain-at-the-level.md) 정리 47.3.3의 증명을 채우며, 이후 66장(전체 군 모멘트)에서 쓰인다.
- 개수 정리 48.3.2의 증명은 [제49장](ch049-lattices-of-small-discriminant.md)(작은 판별식 격자)에서 나온다.

## 6. 믿고 쓰는 것

- 정리 48.2.1(크기): 입력. 증명은 [Sim] 원고(Schur 한계와 안정 블록의 2차 모멘트)에 있다고 원문이 밝힌다.
- 정리 48.3.1(합동 이득)과 그 보조 추정(공통 격자의 판별식 상한, 비틀림 지수 등): 입력.
- 정리 48.3.2(개수): [GL]에서 가져온 것이며 문제 49.4.4(ii)가 증명한다.
- Hua 부등식(일반 행 수): 고전 [Hua].
- 꼬리 정리 48.5.1의 일부(꼬리 $\le\nu b^{-k^3f}/2$): [GL].

## 7. 여담

- 이 장의 이름 "구경(caliber)"은 총기의 구경처럼 항의 "굵기"를 한 숫자로 나타내는 양이라는 느낌이다. 원문이 정한 용어다.
- 한 가지 수학적 구경거리: 문제 48.3.3의 $(9+4\sqrt5)$는 펠 방정식 $x^2-5y^2=1$의 기본해 $9^2-5\cdot4^2=81-80=1$이다.
