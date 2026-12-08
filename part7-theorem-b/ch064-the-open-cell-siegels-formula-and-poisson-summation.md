# 제64장. 열린 세포와 지겔 공식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제7부 정리 B: 충분한 형식
> 이전 장: [제63장. 마지막 성분을 고정한 유리 블록](ch063-rational-blocks-at-a-fixed-last-entry.md) · 다음 장: [제65장. 성분들에 대한 체](ch065-the-sieve-over-the-entries.md)

| 원제 | The open cell and Siegel's formula |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T052200--the-open-cell-siegels-formula-and-poisson-summation__workbook.html) |
| 체감 난이도 | ★★★★★ (앞 두 절의 작은 계산만 고등학생 수준) |
| 증명에서의 역할 | "링크 이차 모멘트"(판별식이 0이 아닌 열린 환원 항들)를 $(1+O(b^{-6}))\,b^{-6k|\mathcal D|}D_{\rm main}\nu^2$ 이하로 누르는 정리 64.3.2 |

## 1. 개요

앞 장들은 유리수 쪽 블록들의 제곱 노름 합을 유한 자리의 그람 행렬 값으로 눌렀다(정리 63.1.1). 이 장은 그 우변, 즉 이차곡면 위 **유리점에 대한 시험 함수의 합**을 실제로 계산해서 주된 크기(주항, main term)와 오차를 분리한다. 도구는 **지겔 공식**(Siegel's formula)이다. "주어진 노름을 갖는 격자점들의 합은 평균적으로 노름 밀도와 같다"는 공식으로, 자세히 말하면 (류별 합) $=$ (질량) $\times$ (실수 쪽 밀도) $\times$ (유한 쪽 밀도)이다.

결론은 정리 64.3.2이다. 판별식이 0이 아닌 열린 환원(open reduction)들 위의 링크 이차 모멘트가 $(1+O(b^{-6}))\,b^{-6k|\mathcal D|}\,D_{\rm main}\,\nu^2$ 이하이다. 이 값은 증명이 쓰는 "크기" 쪽의 상한을 이룬다. 제목의 "푸아송 합산"은 머리(head) 합을 위한 점화식(정리 65.5.1, [제65장](ch065-the-sieve-over-the-entries.md)에서 증명)에서 오는 것이다.

이 장도 대학원 수준(CM체 위의 에르미트 격자 유한 속, 아델 적분)이라 아래에서는 직접 계산할 수 있는 세 문제를 풀어 보이고 나머지는 구조만 소개한다.

## 2. 배경 지식

### 2.1. 열린 세포

행렬의 선행 소행렬식 $\langle\gamma\rangle_j$가 모두 0이 아닌 원소들은 "일반적인 위치"에 있고, 이 집합은 열려 있어서 **열린 세포**(open cell)라 부른다(브뤼아 분해의 가장 큰 세포와 같은 발상). 63장에서 설명한 LU 분해와 피벗이 가능한 영역이다. 이 영역의 항들은 머리(피벗) $\mathrm{hd}(\gamma)$와 마지막 성분 $\mathrm{le}(\gamma)$를 가진다.

### 2.2. 지겔 공식의 감각

정수 격자에서 "노름이 $\beta$인 점의 개수"는 들쭉날쭉하지만 평균하면 $\beta$ 근방 얇은 껍질의 부피와 같아진다. 예를 들어 $\mathbb Z^2$에서 $x^2+y^2\le R^2$인 점은 $\pi R^2$개 정도이다. 지겔 공식은 이것의 정밀한 버전으로, 같은 종류(속, genus)의 모든 격자를 질량 가중으로 평균하면 **정확히** 같아진다. 원문은 예로, $\mathbb Z[\mathrm i]$ 위 랭크 4 속에서 노름 1인 벡터가 16개임을 든다(문제 22.3.3, 22.3.4와 일치한다고 언급).

## 3. 상세

### 3.1. 머리와 마지막 성분 (§64.1, 문제 64.1.1)

잔여 등장사상(residual isometry) $\omega$는 $v_a,v'_a$를 고정하는 $V$의 등장사상이다. $\omega z=y+c_\omega z$ ($y\in X$)라 쓰자. $h(z,z)=-N$이고 $y\perp z$이므로 $h(\omega z,\omega z)=h(z,z)$는

$$-N=h(y,y)-N|c_\omega|^2\quad\Longrightarrow\quad h(y,y)=N(|c_\omega|^2-1).$$

한편 $h$가 첫째 슬롯에 선형이므로 $h(z,\omega z)=\overline{c_\omega}\,h(z,z)=-N\overline{c_\omega}$이고 $|h(z,\omega z)|^2=N^2|c_\omega|^2$이다. 따라서

$$N\,h(y,y)=|h(z,\omega z)|^2-N^2 .$$

$X$가 완전 양의 정부호이므로 $h(y,y)\ge0$이고, 모든 무한 자리 $\tau$에서 $|\tau h(z,\omega z)|\ge N$ (등호는 $y=0$일 때)이다. 이것이 63장의 "$|\tau(t)|>N$"의 출처이다. 이 계산은 평면 위 쌍곡선 $|c|^2-\text{(어떤 양수)}=1$을 쓴 정도의 계산이다.

머리와 마지막 성분의 정의(정의 64.1.1):

$$\mathrm{hd}(\gamma)=\Bigl(\frac{\langle\gamma\rangle_{a+1}}{\langle\gamma\rangle_a}\Bigr)_{0\le a<\varrho},\qquad \mathrm{le}(\gamma)=\frac{\langle\gamma\rangle_{\varrho+1}}{\langle\gamma\rangle_\varrho}.$$

그리고 $\mathrm{disc}(\gamma)=|\langle\gamma\rangle_\varrho|^2(|\mathrm{le}(\gamma)|^2-N^2)$이므로, 판별식이 0이 아닌 것은 정확히 $\omega z$의 $X_0$ 성분 $y$가 0이 아닐 때이다. 블록은 서로 다른 $(c,c',s,\omega)$마다 다르고, 마지막 성분들과 머리들은 높이 한계가 있는 유한 집합 $\mathcal E$에 속한다.

### 3.2. 한 벡터에 대한 지겔 공식 (§64.2)

**문제 64.2.1 (국소 개수 세기).** 비아르키메데스 국소체의 정수환 $O_v$, 유니포마이저 $\varpi_v$, 잔여체 크기 $q$. 단위 목표 $\beta\in O_v^\times$에 대해 $(O_v/\varpi_v^h)^{2k}$에서 $x\cdot y\equiv\beta \pmod{\varpi_v^h}$ 의 해의 수를 $q^{h(2k-1)}$로 나누면 $1-q^{-k}$임을 보이자. 여기서 $x,y\in(O_v/\varpi_v^h)^k$.

- $x\cdot y=\sum x_iy_i\equiv\beta$가 단위이므로 $x$의 좌표 중 **적어도 하나는 단위**여야 한다(모두 $\varpi_v$의 배수면 합도 배수라서 단위가 될 수 없다).
- 모든 좌표가 $\varpi_v$의 배수인 $x$는 $q^{(h-1)k}$개이므로 단위 좌표가 있는 $x$는 $q^{hk}-q^{(h-1)k}=q^{hk}(1-q^{-k})$개이다.
- 그런 $x$를 고정하면, 단위인 좌표 $x_i$를 하나 잡을 때 $y_i=x_i^{-1}(\beta-\sum_{j\ne i}x_jy_j)$이므로 $y$는 나머지 $k-1$개 좌표를 자유롭게 고르면 정해진다: $q^{h(k-1)}$개.

합하면 $q^{hk}(1-q^{-k})\cdot q^{h(k-1)}=q^{h(2k-1)}(1-q^{-k})$이다. $\blacksquare$ (이 값이 지겔 공식의 유한 자리 국소 밀도, 즉 오일러 인자 $1-q^{-k}$이다.)

**문제 64.2.2 (아르키메데스 쪽 밀도).** $\mathbb C^k=\mathbb R^{2k}$에서 반지름 $\sqrt\beta$인 공의 부피는 $\dfrac{\pi^k}{k!}(\sqrt\beta)^{2k}=\dfrac{\pi^k\beta^k}{k!}$이다(원문이 주어진 사실로 쓴다; $k=1$이면 원의 넓이 $\pi\beta$). $\beta$로 미분하면 노름 값 밀도

$$\frac{\pi^k\beta^{k-1}}{(k-1)!}$$

를 얻는다. 지겔 공식에는 각 무한 자리 $\tau$마다 $\pi^k(\tau\beta)^{k-1}/(k-1)!$이 곱해진다.

**정리 64.2.1 (한 벡터에 대한 지겔 공식).** CM 확대 $E/F$가 갈라지는 유한 자리를 갖고 $k>2$라 하자. $K'$-불변이고 국소 상수이며 콤팩트 지지인 $\phi$와 완전 양수 $\beta$에 대해

$$\sum_{[g]}\frac{1}{|\mathrm{Aut}(g)|}\sum_{y^*y=\beta}\phi(g^{-1}y)=\Bigl(\sum_{[g]}\frac1{|\mathrm{Aut}(g)|}\Bigr)\prod_\tau\frac{\pi^k(\tau\beta)^{k-1}}{(k-1)!}\,\mathcal D_f(\phi,\beta).$$

증명은 Weil의 한 벡터 공식 [We65]을 그대로 가져온 것이다("state Weil's one-vector formula"). 이 해설도 증명하지 않는다.

### 3.3. 블록을 곡면 합으로 (따름정리 64.2.1, 문제 64.2.3-64.2.5)

63장의 정리 63.1.1 비교에 정리 64.2.1을 적용한다. 류 수는 (64.2.1)

$$n_{\rm cl}=|\bar H|(N^k-1)^f\,\mathrm{mass}_k$$

이다(전체 준위에서 소스 준위로 가면 속의 질량에 준위 지수가 곱해지고 소스 안정자가 자명하다는 것에서 온다). 따라서

$$\sum_c\sum_{h(y,y)=\beta_t}\phi_t(h_c^{-1}y)=n_{\rm cl}A_t\Bigl(\frac{\pi^k}{(k-1)!N^{k-1}}\Bigr)^f\mathcal D_f(\phi_t,\beta_t).$$

유한 적분 $\mathcal D_f$는 푸리에 반전으로 $|d_E|^{1/4}G_{\mathsf P^c}(\beta_t)\int\Psi_t\,d\sigma_{\beta_t}$로 쓰이고(문제 64.2.4), 보완 인자는 $\zeta_F(k-1)=1+O(b^{-6})$으로 눌린다(문제 64.2.5). 여기서 $\mathsf P$ 밖의 국소 적분은 껍질별로 $|I_{\mathcal L}(\xi)|\le q_v^{-hk}$ 같은 가우스합 상계로 평가된다. 결과(따름정리 64.2.2):

$$r_{\rm norm}^2\sum_{\mathcal B}\|B_{\mathcal B}\|^2\le(1+O(b^{-6}))\,C_*\,\mathrm{Re}\sum_{t\in U}\sum_{\mathfrak h,\mathfrak h'}R_t(\mathfrak h,\mathfrak h')\frac{L_t(\mathfrak h,\mathfrak h')}{m_Z}.$$

여기서 $A_t$가 약분되는 것이 핵심이다. 아르키메데스 노름 밀도가 블록 비교의 마지막 성분 인자 $A_t$를 정확히 상쇄한다(원문 문제 64.4.1의 질문).

### 3.4. 주항과 오차 (§64.3)

정규화 상수 $C=C_*P_n/r_{\rm norm}^2$와 점화식 $\Sigma_i/P_i\le c_{\rm bot}+2i\,c_{\rm wt}c_{\rm fr}$(문제 64.3.1, 정리 65.5.1에서 옴)을 써서 블록 제곱합이 $(1+O(b^{-6}))\,C\,\Sigma_n/P_n$ 이하임을 얻는다.

**주항.** 연속한 랭크의 질량 비 (64.3.2)

$$\Bigl|\log\frac{\mathrm{mass}_{j+1}}{\mathrm{mass}_j}-f\bigl((j+\tfrac12)\log\mathrm{rd}_E+\log j!-(j+1)\log2\pi\bigr)\Bigr|=O(2^{-u})$$

를 랭크 $k$에서 $r$까지 망원합하면(문제 64.3.2) 공식 (64.3.3)의 공변적(covolume) 평가와 합쳐져 명제 64.3.1이 된다.

$$\frac{C}{D_{\rm main}\deg\nu^2}=\frac{(\prod_\tau\mathrm{fr}_\tau)\,\mathrm{mass}_r}{(N^k-1)^f\mathrm{mass}_k}\le1+O(b^{-9}).$$

**오차.** $Cc_{\rm dec}\le b^{O(n^8f)}d_BD_{\rm id}\nu^2$ (64.3.4)와 모멘트 창 $b^{11kf}D_{\rm id}\le D_{\rm main}$을 비교하여 누적 체 오차가 $b^{(-3+o(1))kf}Y$ ($Y=b^{-6k|\mathcal D|}D_{\rm main}\nu^2$) 이하임을 보인다(문제 64.3.4). 그래서 유한 블록 합은 $(1+O(b^{-6}))Y$ 이하이고, 모든 유한 합에 대한 상한이 곧 링크 이차 모멘트이므로 정리 64.3.2를 얻는다.

## 4. 직관과 비유

체육관에 서로 다른 모양의 격자 바닥재(속)가 깔린 방이 여러 개 있다고 하자. 방마다 "반지름 $\sqrt\beta$ 껍질 위에 놓인 타일 모서리의 수"는 들쭉날쭉하지만, 방의 면적 가중으로 평균하면 이상적인 연속 밀도와 일치한다(지겔). 이 장은 그 평균 공식으로 유리점 합을 "연속 밀도 $\times$ 질량"으로 바꾸고, 남는 오차(주파수 $\ne0$ 부분)가 질량 크기에 비해 $b$의 음의 거듭제곱임을 확인하는 정산 작업이다.

## 5. 증명 전체에서의 위치

- 입력: 정리 58.2.1·60.2.1(실수·유한 일반 형식), 61.3.1(고정자), 62.4.1, 63.1.1, 65.5.1(점화식).
- 출력: 정리 64.3.2는 [제66장](ch066-positive-type-and-the-bootstrap-the-second-moment.md)의 문제 66.2.4, 66.4.1에서 쓰인다. 정리 B의 2차 모멘트 중 판별식이 0이 아닌 열린 부분의 크기 상한을 준다.
- 판별식이 0인 부분(문제 64.4.2의 극단적 경우: $\omega z\in Ez$)은 이 장에서 다루지 않고, 원문은 정리의 가정("disc $\ne0$")이 이를 배제한다고 한다.

## 6. 믿고 쓰는 것

- **Weil의 한 벡터 지겔 공식**(Acta Math. 1965)을 증명 없이 인용(정리 64.2.1).
- 질량 비 추정 (64.3.2), 코볼륨 계산 (64.3.3)의 "출처는 형식화 주석(formalization remark)"이라고 원문이 밝힌다. 즉 이 해설도 이 두 식은 증명 없이 받아들인다.
- 푸리에 역변환과 적분 가능 조건은 Tate의 논문 [Ta]에서 온다.
- Lean 형식화(`linkSecondMoment_isOpenElement_le`, `sieve_constant_le` 등)와 대응된다고 원문이 상세히 적는다.

## 7. 여담

- 지겔 공식은 칼 루트비히 지겔(Carl Ludwig Siegel)이 이차형식의 표현 수에 대해 증명한 것을 일반 군으로 확장한 것이 앙드레 베유(André Weil)의 1965년 논문이다. 원문이 인용하는 그 논문이다.
- 문제 64.2.1의 인자 $1-q^{-k}$는 리만 제타 함수의 오일러 인자 $(1-p^{-s})$와 같은 모양이다. 실제로 보완 인자가 $\zeta_F(k-1)$로 묶인다.[^1]

[^1]: 원문 문제 64.2.5가 $\zeta_F(k-1)=1+O(b^{-6})$을 보이라고 한다. $k$가 크기 때문에 $\zeta_F(k-1)$이 1에 매우 가깝다는 이야기이다.
