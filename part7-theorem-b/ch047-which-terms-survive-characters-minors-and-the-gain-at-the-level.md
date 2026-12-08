# 제47장. 어떤 항이 살아남는가: 지표, 소행렬식, 합동 이득

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제46장. 실수 자리의 베셀 함수](ch046-a-bessel-function-at-a-real-place.md) · 다음 장: [제48장. 크기, 합동 절약, 개수: 나머지 항들](ch048-size-gain-and-count-the-remaining-terms.md)

| 원제 | Which terms survive: characters, minors and the congruence saving |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T052000--which-terms-survive-characters-minors-and-the-gain-at-the-level__workbook.html) |
| 체감 난이도 | ★★★★★ (47.1의 유한체 예시와 47.3의 작은 문제만 ★★★☆☆) |
| 증명에서의 역할 | 블록 항등식의 진폭 합에서 어떤 유리점 항이 살아남는지(지표 상쇄), 살아남은 항의 환원에 걸리는 합동 조건("이득")을 정리한다. 정리 47.3.3(띠 추정)으로 귀결된다. |

## 1. 개요

[제44장](ch044-unfolding-twice-gram-operators-as-sums-over-rational-points.md)의 블록 항등식은 그람 연산자의 한 성분을 유리점 $\gamma$ 전체에 걸친 진폭 합으로 쓴다. 이 합에는 항이 무한히 많다. 이 장은 두 가지를 한다. 첫째, **지표가 서로 어긋나는 항은 합에서 사라진다**는 것을 보인다. 둘째, 살아남은 항들 중 "환원이 특정 조건을 만족하는 $s$"에 대해서는 **합동 조건 때문에** 해당 항들이 정수적으로 큰 수로 나뉘어 크기가 줄어든다(합동 이득, congruence saving)는 것을 정리한다.

이 두 가지로부터 마지막에 "띠(strip)" 추정 $\sum_{s\in\mathcal B_j}\|\mathcal K_s-\rho_{\mathrm{Bes}}(s)\|^2\ll b^{-8}D_{\mathrm{id}}$가 나온다. 이것이 $\mathcal P^\circ$가 근사 등거리라는 주장([제43장](ch043-bessel-poincare-series-and-their-gram-operators.md) 정리 B의 입력)에 쓰인다.

## 2. 배경 지식

- **지표가 어긋나면 0**: 합이 군의 이중 잉여류 위에서 정의된 함수 $\phi(ugu')=\psi(u)\phi(g)\psi'(u')$ 꼴일 때, $ugu'=g$ 인데 $\psi(u)\psi'(u')\ne1$이면 $\phi(g)=\psi(u)\psi'(u')\phi(g)$이므로 $\phi(g)=0$이다. 원문 문제 47.1.1이 이것이다. 한 줄 증명이니 외워 두자.
- **정수와 크기**: 영이 아닌 정수의 절댓값은 1 이상, $p$의 배수이면 $p$ 이상. 이 증명의 근본 원리(2장 해설)의 아주 작은 판본이 47.3절에 나온다.
- **브뤼아 분해**(Bruhat decomposition): $\mathrm{GL}_n(\mathbb F_p)$의 모든 이중 잉여류 $U\backslash G/U$는 순열 행렬 $w$와 대각 행렬 $t$로 $UwtU$ 꼴이다[Ca72].

## 3. 상세

### 3.1. 지표가 어긋나는 경우 (원문 §47.1)

**(문제 47.1.1 직접 풀기)** $\phi(ugu')=\psi(u)\phi(g)\psi'(u')$, 그리고 $ugu'=g$이면 $\phi(g)=\phi(ugu')=\psi(u)\psi'(u')\phi(g)$. $\psi(u)\psi'(u')\ne1$이므로 $\phi(g)=0$.

이제 $G=\mathrm{GL}_n(\mathbb F_p)$, $U$를 상삼각 단위 행렬군, $\psi_U(u)=\psi(\sum u_{i,i+1})$로 두고, 이중 잉여류 $UgU$가 **지지한다**(supports)고 하자: $ugu'=g$이면 항상 $\psi_U(u)\psi_U(u')=1$. 문제 47.1.1에 의해 $\phi(ugu')=\psi_U(u)\phi(g)\psi_U(u')$를 만족하는 함수는 지지하지 않는 이중 잉여류에서 0이다. 지지하는 이중 잉여류의 개수는 겔판트–그레이브(Gelfand–Graev) 표현 $\mathrm{Ind}_U^G\psi_U$의 기약 성분 수와 같다(원문은 [Ca85]를 인용하며 이 표현이 중복도 없음을 쓴다). 원문의 네 예에서 이 수는 $p^{n-1}(p-1)$이다.

**(문제 47.1.2 직접 풀기, $\mathrm{GL}_2$)** 이중 잉여류는 $U\,\mathrm{diag}(t_1,t_2)\,U$ ($(p-1)^2$개)와 큰 세포(big cell) $U w\,\mathrm{diag}(t_1,t_2)U$ ($(p-1)^2$개)로, 모두 $2(p-1)^2$개다. 대각형 $g=\mathrm{diag}(t_1,t_2)$에서 $u=\begin{pmatrix}1&x\\0&1\end{pmatrix}$, $u'=\begin{pmatrix}1&y\\0&1\end{pmatrix}$이면 $ugu'=\begin{pmatrix}t_1&t_1y+xt_2\\0&t_2\end{pmatrix}$이므로 $ugu'=g$는 $t_1y+t_2x=0$, 즉 $x=-t_1y/t_2$일 때이다. 이때 $\psi_U(u)\psi_U(u')=\psi(x+y)=\psi\bigl(y(1-t_1/t_2)\bigr)$이 모든 $y$에 대해 1이려면 $t_1=t_2$여야 한다. 큰 세포에서는 $U\cap wUw^{-1}=1$이라 어긋나는 $u$가 없어서 모두 지지한다. 그러므로

$$(p-1)+(p-1)^2=p(p-1)$$

개가 지지한다. $p=3$이면 $8$개 중 $6$개, $p=5$이면 $32$개 중 $20$개다. 이것은 원문의 값과 같다.

문제 47.1.3은 기계 확인용이다. $\mathrm{GL}_3(\mathbb F_2)$에서는 6개 중 4개(크기 $8,32,32,64$), $\mathrm{GL}_3(\mathbb F_3)$에서는 48개 중 $18=2+8+8$개가 지지한다. 문제 47.1.4: $\mathbb F_p^2$ 위에서 $h(y,y')=y_1y'_2+y_2y'_1$, $\langle g\rangle_1=h(g\mathbf e_1,\mathbf e_1)=g_{21}$이고, $\langle g\rangle_1=0$이면서 지지하는 $g$는 $U$의 원소의 스칼라 배뿐이다.

### 3.2. 베셀 튜플, 판별식, 연결 (원문 §47.2)

위 유한체 예시는 증명에서 $U\to\mathcal U$, $\psi_U\to\psi_{\mathcal U}$로 대응된다.

**정의 47.2.1.** 베셀 튜플 $(v_1,\dots,v_\varrho,v_{\varrho+1}=z)$에 대해 $\gamma\in U(Y_0)(F)$의 **쌍 행렬**(pairing matrix)은 $\bigl(h(\gamma v_b,v_a)\bigr)_{a,b}$, 그 선행 소행렬식은 $\langle\gamma\rangle_j$ ($\langle\gamma\rangle_0=1$).

**정의 47.2.2.** 판별식 $\mathrm{disc}(\gamma)=\langle\gamma\rangle_{\varrho+1}\overline{\langle\gamma\rangle_{\varrho+1}}-N^2\langle\gamma\rangle_\varrho\overline{\langle\gamma\rangle_\varrho}$.

**정의 47.2.3.** $\gamma$의 **연결**(link): $\mathrm{lk}(\gamma)=\{([y],[\gamma^{-1}y]):y\perp\mathrm{Fl},\ y\perp\gamma\mathrm{Fl}\}\subseteq(X_0\oplus Ez)^2$.

남는 항들의 집합은

$$\Gamma^*=\{\gamma:\mathrm{disc}(\gamma)\ne0\}\cup\{\gamma:\text{지표가 일치},\ \mathrm{disc}(\gamma)=0,\ \gamma\mathrm{Fl}\ne\mathrm{Fl}\}.$$

**정의 47.2.4~47.2.7**은 스칼라 잉여류 $\zeta\bar R_0$, 만남 노름(meet norm) $\mathrm{mt}(s)$(각 자리에서 $s$가 "만나면" $|k_w|$씩 곱함), 소행렬 조건, 고정자(fixer)를 정의한다. 전부 기술적 정의라 요지만 적는다. "$s$가 $w$에서 만난다"는 것은 법 $w$로 베셀 튜플이 펼치는 공간과 그 상 $s\cdot$(튜플)이 영 아닌 공통 벡터를 갖는다는 뜻이다.

**정리 47.2.1**(살아남는 항). $\mathcal B\subseteq\bar G$가 스칼라 잉여류를 피하고 $s\in\mathcal B$이면 모든 클래스 $c,c'$에 대해

$$\mathrm{Amp}\bigl(U(Y_0)(F)\smallsetminus R(F);c,s,c'\bigr)=\mathrm{Amp}(\Gamma^*;c,s,c').$$

원문은 입력으로 (i) 좌우 $\mathcal U(F)$-안정 집합에서 지표가 어긋나면 진폭 합이 0이고, (ii) 지표가 일치하고 $\mathrm{disc}=0$이며 $\gamma\mathrm{Fl}=\mathrm{Fl}$이면 $\gamma$가 노름 1인 정수 스칼라 $\zeta$와 유리 베셀 원소의 곱이라 환원이 $\zeta\bar R_0$에 속한다는 것을 든다. 이 정리는 [GL]에서 가져온 것이다.

**(문제 47.2.1)** 3차원 모형($\varrho=1$, $X_0=0$, 기저 $v_1,z,v_1'$)에서 $v_1\leftrightarrow v'_1$를 교환하고 $z\mapsto\pm z$인 두 등장사상 $\gamma_\pm$는 $\langle\gamma_\pm\rangle_1=1$, $\langle\gamma_\pm\rangle_2=\mp N$이므로 $\mathrm{disc}(\gamma_\pm)=0$이다(원문). 직접 확인: $\langle\gamma\rangle_2\overline{\langle\gamma\rangle_2}=N^2$이고 $N^2\langle\gamma\rangle_1\overline{\langle\gamma\rangle_1}=N^2$이므로 차가 0. 지표가 일치하고 $\gamma\mathrm{Fl}\ne\mathrm{Fl}$이므로 둘 다 $\Gamma^*$에 속한다.

**문제 47.2.2, 47.2.3**: 정수 노름 1 스칼라에서 환원은 단사이며(그런 스칼라는 1의 거듭제곱근), 띠 $\mathcal B_j$ ($\bar G_j$ 성분이 $\bar R_0$의 원소와 같은 $s$들)의 모든 원소는 $\mathcal M_j$의 모든 $w$와 $\bar w$에서 만나므로 $\mathrm{mt}(s)\ge p_j^{2f}\ge(M/b)^f$이고 스칼라 잉여류를 피한다.

### 3.3. 합동 이득 (원문 §47.3)

핵심 원리는 "정수의 분모가 $p$의 배수이면 크기가 줄어든다"는 것이다. 페테르손 공식에서 분모는 왼쪽 아래 성분이고, $|J_\alpha(t)|\le(t/2)^\alpha/\Gamma(\alpha+1)$(문제 10.3.2)이므로 분모가 클수록 항이 작다.

**(문제 47.3.1 직접 풀기)** $\gamma\in\mathrm{SL}_2(\mathbb Z)$가 법 $p$로 상삼각이고 $\gamma_{21}\ne0$이면 $p\mid\gamma_{21}$이므로 $|\gamma_{21}|\ge p$. 그러면 $J_{k'-1}$의 인자 $4\pi\sqrt{m'n'}/|\gamma_{21}|\le4\pi\sqrt{m'n'}/p$이므로

$$\bigl|J_{k'-1}(4\pi\sqrt{m'n'}/|\gamma_{21}|)\bigr|\le\frac{(2\pi\sqrt{m'n'}/p)^{k'-1}}{(k'-1)!}.$$

**(문제 47.3.2)** $\mathbb Z^2$의 열 $\mathbf e_1$과 $\mathbf e_1+p\mathbf e_2$는 법 $p$로 같다. 이들이 펼치는 격자의 행렬식은 $\det\begin{pmatrix}1&1\\0&p\end{pmatrix}=p$이고 그람 행렬식은 $p^2$이다. 이것이 47.3.1 명제의 모형이다. 법 $p$로 같은 두 열은 그람 행렬식이 $p^2$의 배수가 된다. 증명의 "그람 행렬식 크기 대 나누어떨어짐"과 연결된다.

**정의 47.3.1**: 2차 모멘트 $\nu^{-2}\sum_{c,c'}\sum_{s\in\mathcal B}\|\mathrm{Amp}(\mathfrak S;c,s,c')\|^2$, 그리고 연결별로 쪼갠 **연결 2차 모멘트**.

**문제 47.3.3**: $\|\mathcal K_s-\rho_{\mathrm{Bes}}(s)\|^2=\nu^{-2}\sum_{c,c'}\|\mathrm{Amp}(U(Y_0)(F)\smallsetminus R(F);c,s,c')\|^2$ (블록 항등식에서 $R(F)$ 항이 $\rho_{\mathrm{Bes}}$).

**문제 47.3.4**: $\int_{\mathbb C^k}(1+|y|^2)^{-k-1}dy=\pi^k/k!$. $k=1$이면 극좌표로 $\pi\int_0^\infty(1+r)^{-2}dr=\pi$. 일반 $k$는 구면의 부피 $2\pi^k/(k-1)!$를 쓴다. $k\ge7$이면 $\pi^7/7!\approx0.6$이라 1 이하다. **문제 47.3.5**: $\mathbb Z^2$의 지수 $n'$ 부분격자 수는 $\sum_{e\mid n'}e$ (예: $n'=p$ 소수이면 $1+p$)이고 따라서 $\sum_{L'}[\mathbb Z^2:L']^{-\omega}=\zeta(\omega)\zeta(\omega-1)$ ($\omega>2$).

**명제 47.3.1**(만나는 자리에서의 나누어떨어짐): $s$가 지표가 일치하고 노름 $p$인 자리에서 만나면, 격자 보존 유한 아델 점 $g_f$가 $s$로 환원될 때 어떤 잔여체 계수 $x_a,y_a$($(x_{\varrho+1},y_{\varrho+1})\ne(0,0)$)로 $\sum x_a[v_a]=\sum y_a[g_fv_a]$가 되고, 따라서 정수 선형형식으로 만든 행렬식이 법 그 자리로 0이다. 증명은 "공통 벡터에서 시작해 최고 지표의 계수를 따라 올라가기(climb)"이며 47.3.2 문제가 모형이다.

**정리 47.3.1**(만남 환원에서의 연결): $z_0\le\mathrm{mt}(s)$ ($s\in\mathcal B$)이면 $\mathrm{disc}\ne0$인 항들의 연결 2차 모멘트는 $(b^{2f}/z_0)^kD_{\mathrm{main}}\nu^2$ 이하. 인자 $z_0^{-k}$가 합동 이득이다. 증명은 48장(정리 48.3.1, 48.4.1)에 있다. **정리 47.3.2**(절단 한계): 연결 2차 모멘트가 $A\nu^2$ 이하이면 $R(F)$ 밖의 2차 모멘트의 제곱근은 $\sqrt A+O(b^{-4})\sqrt{D_{\mathrm{id}}}$ 이하.

**정리 47.3.3**(띠). $j=0,1$에 대해

$$\sum_{s\in\mathcal B_j}\|\mathcal K_s-\rho_{\mathrm{Bes}}(s)\|^2\ll b^{-8}D_{\mathrm{id}}.$$

원문의 유도: $\mathcal B_j$에서 $z_0=p_j^{2f}\ge(M/b)^f$이고 모멘트 창의 상한 $D_{\mathrm{main}}\le(M/b^6)^{kf}D_{\mathrm{id}}$를 쓰면 연결 2차 모멘트는 $((b^{2f}/z_0)^k(M/b^6)^{kf})D_{\mathrm{id}}\nu^2\le b^{-3kf}D_{\mathrm{id}}\nu^2$ 정도(분자의 $M^{kf}$이 분모의 $z_0^k\ge(M/b)^{kf}$와 상쇄되어 $b$의 거듭제곱만 남는 것이 핵심: $b^{2kf}\cdot b^{kf}\cdot b^{-6kf}=b^{-3kf}$). 정리 47.3.2로 제곱근이 $(b^{-3kf/2}+O(b^{-4}))\sqrt{D_{\mathrm{id}}}$이고, $k\to\infty$이므로 제곱하면 $b^{-8}$이 된다. 따라서 문제 47.3.6: $\|\mathcal P^{\circ*}\mathcal P^\circ-1\|^2\ll b^{-8}D_X$이고 $\|\mathcal K_1\|^2\ll D_X$.

### 3.4. 되돌아보기 (원문 §47.4)

47.4.1은 이 유도를 재구성하라는 것, 47.4.2는 "지표 일치"가 어떤 만남을 막는지, 즉 $z\mapsto z+x$인 환원이 영이 아닌 행렬식을 줄 수 있음에도 지표 일치가 이를 배제하는 이유를 묻는다.

## 4. 직관과 비유

파티에서 짝을 짓는 춤을 상상하자. 각 사람(항)은 자기 이름표(지표)를 가졌고, 이름표가 맞지 않는 짝끼리 춤을 추면 소리(기여)가 서로 상쇄되어 0이 된다(지표 어긋남). 남은 짝들도 같은 층(법 $p$)에서 만나면 서로 부딪쳐 크기가 $p$의 거듭제곱으로 줄어든다(합동 이득). 정말 큰 소리를 내는 것은 신분 확인이 필요한 소수의 쌍(항등과 스칼라 잉여류)뿐이다.

## 5. 증명 전체에서의 위치

- 정리 47.3.3은 정리 B의 근사 등거리 입력(67장)과 [제48장](ch048-size-gain-and-count-the-remaining-terms.md)의 남은 항 계산, 66장의 전체 군 모멘트에서 쓰인다.
- 판별식·연결·만남 노름은 48, 49, 63, 64, 66장에서 반복 쓰인다(원문 "Used in").

## 6. 믿고 쓰는 것

- 정리 47.2.1(살아남는 항), 47.3.2(절단 한계): Lean 형식화에서 가져옴 [GL].
- 정리 47.3.1의 증명은 48장(정리 48.5.2)이 데이터에서 유도한다고 원문이 밝힌다.
- 명제 47.3.1: "계수 오르기(coefficient climb)"로 Lean 증명에서 가져옴.
- Gelfand–Graev 표현의 중복도 1, 브뤼아 분해: 고전([Ca72], [Ca85]).
- 모멘트 창은 44장에서 [GL]에서 가져온 것이다.

## 7. 여담

- 원문은 지표 일치·스칼라 입력을 Liu의 논문(Hexagon 프리프린트 2611.01218)에서 가져온다고 표기한다. 참고문헌에 이름이 있는 것으로만 말하고, 그 논문의 내용은 여기서 평가하지 않는다.
- 문제 47.1.3은 기계 확인용이다. 작은 군에서 직접 세어 보는 것도 좋은 연습이다.
