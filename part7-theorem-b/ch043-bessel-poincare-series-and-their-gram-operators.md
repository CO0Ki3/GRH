# 제43장. 정리 B: 충분히 많은 형식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제42장. 주 부등식](../part6-data/ch042-theorem-c-and-the-main-inequality.md) · 다음 장: [제44장. 두 번 펼치기: 유리점 위의 합으로서의 그람 작용소](ch044-unfolding-twice-gram-operators-as-sums-over-rational-points.md)

| 원제 | Theorem B: enough forms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T020210--bessel-poincare-series-and-their-gram-operators__workbook.html) |
| 체감 난이도 | ★★★★★ (3절의 작은 예시만 ★★☆☆☆) |
| 증명에서의 역할 | 정리 B("이동된 사본 몇 개로 목표 공간 거의 전부를 생성")의 진술과 조립. 세부 추정은 44~67장에 맡긴다. |

## 1. 개요

이 장은 7부의 문을 여는 장이다. 증명의 세 기둥 중 하나인 **정리 B**(Theorem B)를 정확히 진술하고, 그것이 어떤 재료로 조립되는지를 보여 준다. 정리 B가 말하는 바는 대략 이렇다. 목표 공간 $T$(차원 $d_T$)가 있을 때, 소스(source) 공간 $S_{\mathrm{ram}}$에서 $T$로 가는 푸앵카레 사상을 유한군 $\bar G$의 원소 $s$로 "이동"시킨 사본들을 **몇 개만** 모으면 $T$의 거의 전부(여차원 $O(d_T b^{-3})$)를 채울 수 있다. 필요한 사본의 개수 $|J|$는 $|J|\cdot\dim S_{\mathrm{ram}}\ll d_T\log b$ 로 억제된다.

왜 필요한가. 증명 전체는 그람 행렬식의 크기와 나누어떨어짐을 비교하는 것인데, 그람 행렬식이 0이 아니려면(그리고 하한을 얻으려면) 쓰는 형식들이 목표 공간을 "충분히" 생성해야 한다. 정리 B가 바로 그 "충분히 많은 형식이 있다"는 보장이다.

## 2. 배경 지식

### 2.1. 푸앵카레 급수와 내적

10장에서 보았듯, 보형형식의 푸리에 계수는 (명시적 인자를 빼면) 그 형식과 **푸앵카레 급수**(Poincaré series)의 내적이다. 푸앵카레 급수는 "기본 조각 하나를 군의 모든 원소로 옮겨서 다 더한 것"이다. 시계 문자판 위에 점 하나를 찍고 12번 회전시켜 모두 겹쳐 놓은 그림을 떠올리면 된다. 이 장에서는 같은 아이디어를 유니터리군(unitary group)과 **베셀 주기**(Bessel period)에 적용한다.[^1]

### 2.2. 그람 연산자

선형사상 $\mathcal P$가 있을 때 $\mathcal P^*\mathcal P$를 **그람 연산자**(Gram operator)라 한다. $\mathcal P$가 "길이를 보존하는 사상(등거리사상)"이면 $\mathcal P^*\mathcal P$는 항등사상이다. 이 장의 핵심 관찰은, 푸앵카레 사상의 그람 연산자가 "항등 + 나머지 이중 잉여류들의 합"이라는 점이다. 10장의 페테르손 공식에서 클루스터만 합이 하던 역할과 같다.

## 3. 상세

### 3.1. 베셀 부분군 (원문 §43.1)

CM 확장 $E/F$와 유한 길이 홀수 문자열 $f_0,\dots,f_{\ell-1}$($\ell=2\varrho+1$)을 갖는 에르미트 공간 $V$를 잡는다. 쌍대 쌍들이 $h(v_a,v'_c)=\delta_{ac}$, 가운데 벡터는 $h(z,z)=-N$($N$은 소수)이다. $V$의 계수(rank)는 $r=k+\ell$이다.

군 $\mathcal U$는 "옆으로 쌓인 대각 위삼각 행렬"의 단위 근기(unipotent radical)다. 쉽게 말해 대각 블록이 모두 항등인 블록 상삼각 행렬들의 군이다. 여기에 **초대각 합**

$$\lambda(n)=\sum_{a=1}^{\varrho}h(nv_{a+1},v'_a)$$

을 정의하면 $\psi_{\mathcal U}(n)=\psi_F(\mathrm{Tr}_{E/F}\lambda(n))$이 $\mathcal U$의 지표(character)가 된다(원문 문제 43.1.2). $\lambda$가 준동형이라는 이유는 간단하다. $nv_{a+1}=v_{a+1}+\sum_{c\le a}x_c(n)v_c$ 꼴이므로 두 원소의 곱에서 $v_a$ 성분은 $x_a(n)+x_a(n')$로 더해진다(힌트 참조). 이것이 "덧셈 지표 $\psi$를 군 지표로 끌어오는" 장치다.

**베셀 부분군**은 $R=\mathcal U\rtimes U(X)$이다. 베셀 주기는 $y$를 $\overline{\psi_{\mathcal U}}$와 함께 $\mathcal U$ 위에서, 그다음 $U(X)$ 위에서 적분한 값이다. 차원은 $\dim\mathcal U=\varrho(r+k)$이며, $(\varrho,k)=(1,0)$이면 $V$의 계수가 3이고 $\mathcal U$는 보렐 부분군의 3차원 단위 근기다(원문 문제 43.1.3).

### 3.2. 푸앵카레 사상 (원문 §43.2)

원문은 구체적 자료(실수 자리마다 베셀 함수 $W_\tau$, 재조정된 틀, 측도 등)를 길게 늘어놓은 뒤 정의를 내린다.

**정의 43.2.1** (푸앵카레 사상). $\varphi\in S$에 대해, 리스 표현 정리에 의해 $H(Y_0)$의 유일한 원소 $\mathcal P_{g,\lambda}\varphi$가

$$\langle\mathcal P_{g,\lambda}\varphi,y\rangle=\int_{R(F)\backslash R(\mathbb A_F)}\mathcal W_{\lambda,\varphi}(x)\,\overline{y(xg)}\,dx$$

를 만족한다. 즉 "$\varphi$의 베셀 주기를 표현하는 형식"이다. 이 사상은 $\varphi$에 선형, $y$에 켤레선형이다.

그 구체적 모습은 "시드(seed) $u_c(y)W_i(y)\mathbf 1_{h_cK_M}(x_f)$들의 선형결합을 $\gamma\in G(F)$ 전체에 걸쳐 옮겨 더한 급수"다. 원문은 증명이 $g$와 $\lambda$를 적절히 골라 $\mathcal P_{g,\lambda}$가 정확히 이 급수가 되게 한다고 서술한다. 소스 $S$는 $U(X_0)$ 위의 대수적 보형형식 공간이다.

### 3.3. 유한군 모형: 문제 43.2.1~43.2.3

복잡한 설정에서 한 발 물러나, 유한군 $\Gamma$가 단위적으로 작용하는 공간 $V_\pi$로 모형을 만든다. 부분군 $\Gamma_X$, 표현 $W$, 등변 사상 $\jmath:W\to V_\pi$($\|\jmath\xi\|^2=c_0\|\xi\|^2$)에 대해

$$P\xi=\sum_{\gamma\in\Gamma/\Gamma_X}\gamma\,\jmath\xi,\qquad \mathrm{Per}(\psi,\xi)=|\Gamma_X|^{-1}\langle\psi,\jmath\xi\rangle .$$

- (문제 43.2.1) $P\xi$는 잘 정의되며 $V_\pi^\Gamma$에 속하고 $\langle\psi,P\xi\rangle=\mathrm{Per}(\psi,\xi)$. 이유: $\jmath\xi$가 $\Gamma_X$-불변이므로 $\gamma\jmath\xi$가 코셋 대표원 선택에 무관하고, $\langle\psi,\gamma v\rangle=\langle\gamma^{-1}\psi,v\rangle=\langle\psi,v\rangle$이 성립한다.
- (문제 43.2.3) 두 번째 쌍이 있을 때

$$\langle P\xi,P'\xi'\rangle=\sum_{\delta\in\Gamma_X\backslash\Gamma/\Gamma_X}\frac{\langle\delta\jmath\xi,\jmath'\xi'\rangle}{|\Gamma_X\cap\delta\Gamma_X\delta^{-1}|}$$

이고 $\delta=1$ 항은 $c_0\langle\xi,\xi'\rangle$이다. 따라서 $\mathcal K=c_0^{-1}P^*P$는 "항등 + 비자명한 이중 잉여류들의 합"이다. 원문은 이것이 10장의 페테르손 공식(정리 10.2.1)의 유한 버전이라고 쓴다.

### 3.4. 가장 작은 경우: 직접 계산해 보기 (원문 §43.3)

가우스 정수 $\mathbb Z[\mathrm i]$ 위의 계수 2 격자를 잡는다. $\Gamma$는 성분이 $\mu_4=\{1,-1,\mathrm i,-\mathrm i\}$의 원소인 **단항 행렬**(각 행·열에 0이 아닌 성분이 하나)의 군이고 위수는 32다. 이 위수는 센 것으로 확인할 수 있다. 영이 아닌 성분 위치를 정하는 방법이 2가지(항등형/반대각형), 각 성분이 4가지이므로 $2\cdot4\cdot4=32$.

$z=\mathbf e_2$의 안정화군은 $\Gamma_X=\{\mathrm{diag}(u,1):u\in\mu_4\}$(위수 4). $V_\pi=\mathrm{Sym}^a(\mathbb C^2)$, $W=\mathrm{Sym}^j(\mathbb C\mathbf e_1)$, $\jmath(\xi)=\xi\,\mathbf e_2^{a-j}$로 둔다. $4\mid j$일 때 $\xi_j$는 값이 $\mathbf e_1^j$인 형식이다.

**(원문 문제 43.3.1 직접 풀기)** $\Gamma/\Gamma_X$의 대표원은 8개다. $\mathrm{diag}(1,u)$ 4개와 $\begin{pmatrix}0&u\\1&0\end{pmatrix}$ 4개이다. 각각을 $\jmath\xi_j=\mathbf e_1^j\mathbf e_2^{a-j}$에 작용시킨다.

- $\mathrm{diag}(1,u)$: $\mathbf e_2\mapsto u\mathbf e_2$이므로 $u^{a-j}\mathbf e_1^j\mathbf e_2^{a-j}$.
- 반대각 행렬: $\mathbf e_1\mapsto\mathbf e_2$, $\mathbf e_2\mapsto u\mathbf e_1$이므로 $u^{a-j}\mathbf e_1^{a-j}\mathbf e_2^{j}$.

$u$에 대해 합하면 $\sum_{u\in\mu_4}u^{k}$는 $4\mid k$일 때 4, 아니면 0이다. 그래서 $4\mid a-j$이면 (즉 $4\mid j$일 때 $4\mid a$이면)

$$P\xi_j=4\bigl(\mathbf e_1^j\mathbf e_2^{a-j}+\mathbf e_1^{a-j}\mathbf e_2^{j}\bigr),$$

아니면 0이다. $a=8$이면 $P\xi_0=4(\mathbf e_1^8+\mathbf e_2^8)$, $P\xi_4$는 두 항이 같아져 $8\,\mathbf e_1^4\mathbf e_2^4$.

**(그람 연산자 확인)** 원문 문제 43.3.2는 $\mathcal K_{jj'}=4(\delta_{jj'}+\delta_{j',a-j})$라고 한다. $a=8$에서 대각 성분 두 개를 검산해 보자. 단항식 $\mathbf e_1^j\mathbf e_2^{a-j}$의 제곱 노름은 $\binom aj^{-1}$이고, 형식의 노름은 $|\Gamma|^{-1}=1/32$배를 한다(원문 §43.3, §21.3).

- $j=0$: $\|P\xi_0\|_V^2=16(1+1)=32$이므로 형식 노름 제곱은 $32/32=1$. $c_0=1$이고 $\|\xi_0\|^2=1/4$(여기서 $W$에서 $\mathbf e_1^j$의 노름은 1; $c_0=\binom aj^{-1}$이라는 원문 서술과 일관된다). 따라서 $\mathcal K_{00}=1/(1/4)=4$. 공식의 $4(1+0)=4$와 일치한다.
- $j=4$: $P\xi_4=8\mathbf e_1^4\mathbf e_2^4$이고 $\|\cdot\|_V^2=64/70$, 형식 노름 제곱은 $64/(70\cdot32)=2/70$. $c_0=1/70$, $\|\xi_4\|^2=1/4$. $\mathcal K_{44}=70\cdot(2/70)\cdot4=8$. 공식의 $4(1+1)=8$과 일치한다.

두 값의 차이 $4$ vs $8$이 곧 반대각 클래스의 기여 $4\delta_{j',a-j}$다($j=4=a-j$일 때만 켜짐). 원문은 항등 클래스가 $\delta_{jj'}$, $\mathrm{diag}(1,u)$ ($u\ne1$) 세 클래스가 합쳐 $3\delta_{jj'}$를 준다고 분해해 준다.

**(원문 문제 43.3.3)** $4\mid a$일 때 $P\xi_j$($4\mid j$, $2j\le a$)들은 단일 클래스 위의 가중 $(a)$ 형식 공간의 직교기저이고 개수는 $\lfloor a/8\rfloor+1$이다. 이것은 "질량항" $(a+1)/8$을 최대 $7/8$만큼 넘는다. $a=8$이면 2 대 $9/8$이다.

원문은 이어서 이렇게 경고한다. 수준 1에서 그람 연산자가 항등에 가깝지 않을 수 있다(문제 44.1.7). 그래서 실제 증명은 "주 수준 모형"을 쓰고 유한 수준군이 푸앵카레 사상 하나를 평행이동시킨다.

### 3.5. 푸앵카레 사상 하나의 이동들 (원문 §43.4)

이 절이 정리 B의 본체다. 설정은 추상적이다. 유한군 $\bar G$가 $\mathcal Y$에 유니터리하게 작용하고, 선형사상 $\mathcal P^\circ:\mathcal X\to\mathcal Y$가 있을 때

$$\mathcal K_s:=\mathcal P^{\circ*}\rho(s)\mathcal P^\circ\quad(s\in\bar G)$$

를 $\mathcal P^\circ$와 그 이동 $\rho(s)\mathcal P^\circ$ 사이의 그람 연산자로 둔다. 9장의 두 사실을 쓴다. (i) $s\mapsto\|\mathcal K_s\|^2$는 양의 정부호형이다. (ii) $\mathcal Y_0$로의 사영이 등거리이면 $\dim\mathcal Y_0\sum_s\|\mathcal K_s\|^2\ge|\bar G|(\dim\mathcal X)^2$이다. (ii)는 "하한이 도달되면 거의 등거리"라는 방향의 역으로 쓰인다.

**스케일 푸앵카레 사상**(정의 43.4.1): $\mathcal P^\circ:=(\mathrm{vol}(K_M)\nu)^{-1/2}\mathcal P\circ C^{-1}$. **베셀 표현**(정의 43.4.2): $\bar R_0\subseteq\bar G$에 대해 $\rho_{\mathrm{Bes}}$가 유니터리 표현이며, 증명은 $\mathcal K_{st}=\mathcal K_s\rho_{\mathrm{Bes}}(t)$를 이끌어 낸다(원문이 "증명에서 읽어 옴, 여기서는 증명 안 함"이라 명시). **채움**(filling, 정의 43.4.3): CM체, 계수들, 소수 $N$, 레벨 소수 $p_i$ 등을 묶은 자료다.

**이동이 적을 때(Few translates).** $x\ggg1$에서, 9장의 정리 9.3.1·9.4.1과 함께 다음 두 부등식이 입력이다.

$$d_T\sum_{s\in\bar G}\|\mathcal K_s\|^2\le|\bar G|\,(1+O(b^{-6}))D_X^2,\qquad \|e_0\mathcal P^\circ\mathrm{pr}_Z\|^2\ge\dim Z-O(b^{-4}D_X).$$

첫째는 2차 모멘트(정리 66.3.1, 67.3.1에서 나온 $d_T\le|\bar G|\deg\mathrm{mass}_r$ 포함), 둘째는 근사 등거리성(정리 67.2.2)이다.

**(원문 문제 43.4.1 직접 풀기)** $\varepsilon=b^{-3}$으로 두자. 모멘트 초과분을 $|\bar G|D_X^2$으로 나눈 값은 $O(b^{-6})$이고 $o(b^{-3})$이다. 근사 등거리의 결손을 $D_X$로 나눈 값은 $O(b^{-4})=o(b^{-3})$이다. $b\ge1000$이므로 $\varepsilon\le10^{-9}<1/16$. 마지막으로 $1+\log(1/\varepsilon)=1+3\log b\ll L=\log b$. 이것이 "알맞은 허용치 $\varepsilon$"이다.

**정리 43.4.1** (한 번의 이동). 임의의 부분공간 $\mathcal F\subset T$($\omega=\dim\mathcal F/d_T$)에 대해, $e_0\rho(s)\mathcal P$에 의한 $\mathcal F$의 원상 차원이 $\bigl(\tfrac{1+\omega}{2}+O(b^{-3})\bigr)D_X$ 이하가 되는 $s\in\bar G$가 있다. 해석하면, 한 번 이동할 때마다 $\mathcal F$가 소스의 절반 이상을 못 가리게 되는 이동이 존재한다는 뜻이다. 이를 반복(탐욕적으로)하면 여차원이 줄어든다.

**분기 형식(ramified forms).** 정리 A가 다루는 $S_{\mathrm{ram}}=\bigcap_w\ker\bigl(\sum_{i=0}^{N-2}T_w^i\bigr)$로 소스를 제한해야 한다. 이것은 $T_w^{N-1}=1$이므로 $T_w$의 고윳값 $\ne1$인 고유공간의 합이다(문제 43.4.2; $T_w$가 대각화 가능이라는 사실을 쓴다). 줄어드는 차원은 $0\le D_X-\dim S_{\mathrm{ram}}\le fD_X/(N-1)$이고, $f/(N-1)=o(b^{-A})$ (원문 정리 70.3.1, 문제 70.3.3 인용).

**문제 43.4.3** (직접 풀기). 선형사상 $B_s$와 부분공간 $Z\subset\mathcal X$에 대해 $\dim\sum_{s\in J}B_s(\mathcal X)\le\dim\sum_{s\in J}B_s(Z)+|J|(\dim\mathcal X-\dim Z)$. 이유: $\mathcal X=Z\oplus Z'$로 쓰면 $B_s(\mathcal X)=B_s(Z)+B_s(Z')$이고 $\dim B_s(Z')\le\dim Z'=\dim\mathcal X-\dim Z$. 합공간의 차원은 각 부분의 차원의 합 이하다.

**정리 43.4.2 (정리 B).** 위 자료에 대해 $d_T>0$이고 유한 집합 $J\subseteq\bar G$가 존재하여

$$|J|\cdot\dim S_{\mathrm{ram}}\ll d_TL,\qquad d_T-\dim\sum_{s\in J}e_0\rho(s)\mathcal P(S_{\mathrm{ram}})=O(d_Tb^{-3}).$$

조립: (1) 전체 소스에 대해 탐욕 단계가 여차원을 $1-2D_X/(5d_T)$배씩 줄이고 (문제 9.4.2), 정리 9.4.1이 $|J|D_X\ll d_TL$과 결손 $O(d_Tb^{-3})$을 준다. (2) 소스를 $S_{\mathrm{ram}}$으로 제한하는 비용은 문제 43.4.3·43.4.4로 $|J|fD_X/(N-1)=o(d_Tb^{-3})$ 차원 이하다. (3) $e_0\rho(s)\mathcal P$와 68장의 $A_s$는 영이 아닌 스칼라 차이뿐이라 상(image)이 같다.

### 3.6. 되돌아보기 (원문 §43.5)

문제 43.5.1은 위 조립 과정을 가정에서 다시 증명하라는 연습이다. 문제 43.5.2는 순환군(위수 $h$)이 직합의 성분들을 순환 이동시키는 예로, 소스를 여차원 1 부분공간으로 제한하면 모든 이동의 합공간에서 $h$ 차원을 잃을 수 있음을 보이라는 것이다. 이것이 "다른 이동의 손실은 더해진다"는 문제 43.4.3의 부등식이 실제로 날카로울 수 있다는 설명이다. (원문은 힌트만 있다.)

## 4. 직관과 비유

푸앵카레 사상은 "스탬프"다. 스탬프 하나($\mathcal P^\circ$)를 군 원소들로 돌려 가며 종이 $T$ 위에 찍는다. 스탬프 자국이 서로 겹치지 않을수록(그람 연산자 $\mathcal K_s$, $s\ne1$이 작을수록) 같은 면적을 덮는 데 필요한 도장 횟수가 적다. 정리 B는 "도장이 충분히 서로 안 겹쳐서, $d_T/D_X$에 로그를 곱한 정도의 횟수로 종이 거의 전부를 채울 수 있다"는 말이다.

## 5. 증명 전체에서의 위치

- 정리 B는 서문의 "세 정리" 중 하나이며 [제42장](../part6-data/ch042-theorem-c-and-the-main-inequality.md)의 주 부등식 조립에 쓰인다(원문 "Used in: Chapter 42: Problem 42.3.1").
- 입력되는 두 부등식은 44장(그람 연산자를 유리점 합으로 표현), 46~49장 이후(항 평가·계수), 59~67장(모멘트와 근사 등거리 추정)에서 증명된다. 원문은 "44~67장에서 전개된다"고 쓴다.
- 짧은 형식(정리 A, 68장 이후)과의 연결이 마지막 문단의 $A_s$ 비교다.

## 6. 믿고 쓰는 것

- 베셀 주기의 정의: GGP [GGP] "정의 수준에서".
- $\mathcal K_{st}=\mathcal K_s\rho_{\mathrm{Bes}}(t)$: "증명에서 읽어 옴(read from the proof; not proved here)".
- 정리 9.3.1, 9.4.1, 44.3.x, 66.3.1, 67.2.2, 67.3.1, 70.3.1, 71.4.1 등 다른 장의 결과를 인용한다.
- 모든 $x\ggg1$에 대해 허용 가능한 채움(filling)이 존재한다는 사실: 원문은 "증명이 공급한다"고 쓰고 Lean 쪽 `Parameters.instWeilDataE`를 가리킨다.

## 7. 여담

- 원문은 Lean 형식화의 대응 이름(`Data.enough_forms`, `Data.isSpread_goodPoincare` 등)을 밝혀 두었다. 정리 B의 "수치 버전"이 `enough_forms`라는 이름으로 있다.
- 푸앵카레 급수는 앙리 푸앵카레(Henri Poincaré)의 이름을 딴 것이다. 페테르손 공식은 이 급수들의 내적을 클루스터만 합으로 푸는 고전 도구다.

[^1]: "기본 조각을 군으로 퍼뜨려 합한다"는 발상은 푸리에 급수 대신 "궤도 합"을 쓰는 방식이라고 이해하면 된다.
