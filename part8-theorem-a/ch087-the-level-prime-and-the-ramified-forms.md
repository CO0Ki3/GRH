# 제87장. 레벨 소수와 분기 형식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제86장. 행렬 다항식 위의 평균](ch086-an-average-on-matrix-polynomials.md) · 다음 장: [제88장. 합성 리프트의 크기](ch088-the-size-of-the-composite-lift.md)

| 원제 | The level prime and the ramified forms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T051600--the-level-prime-and-the-ramified-forms__workbook.html) |
| 체감 난이도 | ★★★★★ (설정이 매우 두껍다. 작은 수치 예 몇 개만 직접 확인 가능) |
| 증명에서의 역할 | 레벨 소수 $N$에서는 이득이 0이므로, 합성 리프트가 $N$-진으로 얼마나 잃는지(값매김 $\ge-O(mfb)$)와 그 손실이 어느 크기의 형식 가군에서 일어나는지(여길이)를 정리 87.3.1로 정한다 |

## 1. 개요

증명 전체에서 소수 $p$는 나누어떨어짐(이득)을 준다. 그러나 형식들의 **레벨**(level)을 정하는 특별한 소수 $N$에서는 이득이 0이다. 이 장은 거기서 합성 리프트가 얼마나 손해를 보는지를 상계한다. 아이디어는 다음과 같다. $N$에서 분기된(ramified) 형식에 대해서는 "짝지어 붙인(glued) 이중 리프트"가 두 개의 **직접 리프트**(direct lift)와 오른쪽 평행이동들의 가중합 $\mathrm{Up}$로 바뀐다(정리 87.1.4). 기저점을 바꾸면 $\mathrm{Up}^{m/2}$가 작은 여길이의 부분가군 위에서 정수적이다(정리 87.3.1(a)). 직접 리프트의 푸리에 전개는 $N$에 극을 가지므로 $K$의 원소로 분모를 지워야 하는데, 이 비용이 값매김 손실 $O(mfb)$가 된다(정리 87.3.1(b)).

## 2. 배경 지식

- **레벨 소수 $N$**: $N\equiv1\pmod{q_2^2}$이고 $q_1d\mid q_2$이므로 $N$은 $E$에서 완전 분해된다(원문). 그래서 $\Phi\to\Sigma_N$, $\tau\mapsto\bar w_\tau$가 일대일 대응이고 각 잔여체는 $\mathbb F_N$이다.
- **잔여 벡터와 원시성**: $X_j$ 위의 잔여 벡터는 $y=(y_w)_{w\in\Sigma_N}$, $y_w\in\mathbb F_N^{n_j}$. 모든 $y_w\ne0$이면 원시적(primitive).
- **여길이**: 가군 $M'\subseteq M$의 여길이가 $z$를 나눈다는 것은 $M$의 유한 가족을 $\mathcal O_\eta$ 위 정방행렬(행렬식이 $z$를 나눔)로 $M'$로 보낼 수 있다는 뜻이다(5.4절).
- **게이지**: 80장에서 본, 좌표 최댓값 노름이다.

## 3. 상세

### 3.1. $N$ 위의 자리들과 직접 리프트 (87.1절)

**정의 87.1.1.** $\mathrm{diag}_N=\mathrm{diag}(1,\dots,1,N)$을 $\Sigma_N$의 모든 자리에 놓는다. 기저점 $\delta_j$는 $N$ 위에 지지된 유한 아델 유니터리 점으로, $w\mid\pi_N$이면 $\mathrm{diag}(1,\dots,1,N)$, 아니면 1이다. $\delta_j^\vee:=\delta_j\delta_{j,\Sigma}^{-1}$로 둔다. $\mathrm{Rt}_j(g_1)$은 $\delta_jg_1\delta_j^{-1}$에 의한 오른쪽 평행이동이다.

**정의 87.1.2.** 직접 자료는 $\mathrm{dir}=\mathrm{col}_{e_{\mathrm{last}}}$이다. 여기서 $\mathrm{col}_y(T)=1$은 $T$가 정수적이고 마지막 열이 $y$로 환원될 때이다. $\Theta^X_j[\mathrm{dir},v]$가 직접 리프트 $j$이다.

**정의 87.1.3.** $\psi_N(c):=\psi_0(-c/N)$이고

$$\mathrm{Up}:=\mathrm{Rt}_0(\mathrm{diag}_N^{-1})\sum_y\psi_N(y_{\mathrm{last}})\,\mathrm{Rt}_0(\mathfrak g_y).$$

형식 $\varphi=\psi-\mathrm{Rt}_j(c)\psi$ 꼴이면 $\Sigma_N$에서 **분기**(ramified)되었다고 한다. 문제 87.1.1은 $S_{\mathrm{ram}}$의 모든 원소가 분기 형식임을 보이며, 문제 71.5.3에 의해 $S_{\mathrm{ram}}$은 $\prod_{w\mid\pi_N}(1-T_w)$의 상이다.

**문제 87.1.3 (작은 수치 확인).** $\mathrm{GL}_n(\mathbb F_N)$은 $\mathbb F_N^n\smallsetminus0$($N^n-1$개 원소)에 추이적으로 작용한다. 따라서 원시 잔여 벡터는 $(N^n-1)^f$개이고 $N$과 서로소이다. 원문의 예: $N=3$, $n=2$, $f=1$이면 $3^2-1=8$개 벡터가 한 궤도를 이룬다. 이 사실이 합 $\sum_y\Theta[\mathrm{ch}_y,v']\Theta[\mathrm{col}_y,v]\varphi$를 $|\mathrm{Prim}_{n_{j+1}}|$배의 한 항으로 줄인다.

**정리 87.1.4 (사슬 항등식).** $v_j$($0\le j<m$)가 $N$ 위 진공에 대한 사영으로 고정되고 $\varphi\in S_{\mathrm{ram}}$이면

$$G_{m/2-1}\cdots G_0\varphi=c_{\mathrm{dir}}\,D_{m-1}\cdots D_0\,\mathrm{Up}^{m/2}\varphi,$$

여기서 $G_i$는 붙인 이중 리프트, $D_j=\Theta^X_j[\mathrm{dir},v_j]$, $c_{\mathrm{dir}}=\prod_{i<m/2}\bigl(\varepsilon_i|\mathrm{Prim}_{n_{2i+1}}|\prod_{l<2i+2}\varepsilon'_l\bigr)$이다. 증명은 "한 쌍 항등식" $G_i=\varepsilon_i|\mathrm{Prim}|\varepsilon'_{2i+1}\varepsilon'_{2i}D_{2i+1}D_{2i}\mathrm{Up}_{2i}$와 교환 관계 $\mathrm{Up}_{j+1}D_j=\varepsilon'_jD_j\mathrm{Up}_j$로 $\mathrm{Up}$를 앞쪽으로 모은다([GL] 입력).

**문제 87.1.4.** 스칼라 상계: $|\eta(\varepsilon_i)|\le N^{2fb}$, $|\eta(\varepsilon'_l)|\le1$, $|\eta(|\mathrm{Prim}_n|)|\le1$이므로 $|\eta(c_{\mathrm{dir}})|\le N^{mfb}$이다. 이 값 $N^{mfb}$가 최종 손실 $O(mfb)$의 크기를 정한다.

### 3.2. $\mathrm{Up}^{m/2}$가 정수적인 형식의 여길이 (87.2절)

형식 $\varphi$가 점 $h$에서 **정수적**이라 함은 모든 $g$에서 $\|\varphi(g)\|_{gh}\le1$이라는 뜻이다. $S_\eta(h)$가 그런 형식들의 $\mathcal O_\eta$-가군이다.

**문제 87.2.1 (직접 계산).** $k=a=2$, 한 자리, $N=3$. 단항식 $z_1^2,z_1z_2,z_2^2$의 마지막 변수 $z_2$에서의 차수는 $0,1,2$이고, 격자를 바꾸면 이들이 $\mathrm{diag}(1,3,9)$배 된다. 행렬식은 $1\cdot3\cdot9=27=3^3$이므로 $\{3^{\alpha_2}z^\alpha\}$의 생성 부분가군의 $\mathbb Z_3$ 위 여길이는 $3^3$을 나눈다. 차수의 평균은 $(0+1+2)/3=1=a/k$이다(문제 87.2.2의 대칭성: 변수를 서로 바꾸면 단항식이 치환되므로 모든 변수에서의 차수 합이 같다).

일반적으로 소스 형식은 이중잉여류의 대표원에서의 값으로 결정되고 쌍 $(c,I)$의 수가 $D_X=\dim_{\mathbb C}S$이다. $D_{\mathrm{last}}:=\sum_{(c,I)}e_I$($e_I$는 $I$의 마지막 변수에서의 차수)로 두면 문제 87.2.3이 $kD_{\mathrm{last}}=|\Phi_a|aD_X\le faD_X$를 준다.

**정의 87.2.1.** $S_N$은 $\mathrm{Up}^{m/2}\varphi$가 $\delta_0$에서 정수적인 소스 형식인 $X_0$ 위 형식 $\varphi$들의 $\mathcal O_\eta$-가군이다.

**문제 87.2.4~87.2.6.** (1) $S_\eta\subseteq S_\eta(\delta_0^\vee)$이고 $S_\eta(\delta_0)$의 $S_\eta(\delta_0^\vee)$ 안에서의 여길이는 $N^{D_{\mathrm{last}}}$를 나눈다. (2) $(\mathrm{Up}\varphi)(g)=\sum_y\psi_N(y_{\mathrm{last}})\varphi(g\delta_0^\vee\mathfrak g_y\delta_0^{-1})$이므로 $\mathrm{Up}$는 $S_\eta(\delta_0)$를 $\delta_0^\vee$에서 정수적인 형식으로 보낸다. 귀납법으로 $\mathrm{Up}^i\varphi\in S_\eta(\delta_0)$인 $\varphi$의 여길이는 $N^{(i+1)D_{\mathrm{last}}}$를 나눈다. (3) $(m/2+1)D_{\mathrm{last}}\ll mfaD_X/k$이고 $mfa/k=o(mfb)$이다.

### 3.3. 직접 리프트는 조금만 잃는다 (87.3절)

직접 자료의 푸리에 전개는 $N$에 단순극을 가지므로, 극을 지울 분모 $\delta_K\in\mathcal O_K$가 필요하다.

**문제 87.3.1 (직접 계산).** $K=\mathbb Q(\sqrt{-7})$, $\theta_K=(1+\sqrt{-7})/2$, $N=11$. $\theta_K$는 $z^2-z+2=0$의 근이다. mod 11에서 $z=5$: $25-5+2=22\equiv0$, $z=7$: $49-7+2=44\equiv0$이므로 근은 $5,7$이다. $c_0=7$로 잡으면

$$(1-2c_0)^2=(-13)^2=169\equiv4\equiv-7\pmod{11},\qquad(1-2c_0)\cdot7=-91\equiv8\pmod{11}.$$

따라서 $\delta_K:=\theta_K-c_0$는 소 아이디얼 $\mathfrak p=(11,\delta_K)$에 속하고 $\bar\delta_K\cdot7$은 $\mathfrak p$에서 단위이다. **문제 87.3.2**는 일반 $d$에서 $\delta_K\in w_\tau$이고 $|\eta(\bar\delta_Kd)|=1$임을 보인다($(1-2\theta_K)^2=-d$이고 $N\nmid d$).

**푸리에 입력** [GL]: $j<m$, 사슬 자료의 지지 안의 $\mathfrak t$, $w_\tau$에 모두 속하는 $\delta_K$에 대해 $N^{2fn_jn_{j+1}}\mathrm{Sch}(\mathrm{dir})v_j(\mathfrak t)$는 분모 $\delta_K$인 표준 자료이다(80장의 정의 80.1.2).

**문제 87.3.3.** $|\eta\pi_M|\le|\eta(\bar\delta_Kd)|$이면 직접 리프트 $j$의 자료는 게이지를 $\delta_j$에서 $\delta_{j+1}$로 많아야 $N^{2fn_jn_{j+1}}$배 한다. 80장의 문제 80.1.1(스케일 변환)과 입력 (II)(슈르 성분)로 증명한다.

**문제 87.3.4.** $\varphi\in S_{\mathrm{ram}}\cap S_N$이면 $B_{\vartheta,\Psi}\varphi=c_{\mathrm{dir}}\,\mathrm{res}(\sum_{\mathfrak t}\Psi(\mathfrak t)D_{m-1}^{\mathfrak t}\cdots D_0^{\mathfrak t}\mathrm{Up}^{m/2}\varphi)$의 값매김은 $-O(mfb)$ 이상이다. 사슬의 이득 합이 $N^{r_0+\cdots+r_{m-1}}$로 쌓이고 $r_j=2fn_jn_{j+1}$, $n_m=x^{O(1)}$, $n_m^2=o(b)$, $\log N\ll m\log b$를 쓴다. 대응하는 로그 손실은 $O(fa\log b)$이다.

**정리 87.3.1.** $\eta:\mathbb C\to\mathbb C_N$에 대해 (a) $S_N\cap S_\eta$의 $S_\eta$ 안에서의 여길이는 $N^e$($e=(m/2+1)D_{\mathrm{last}}\ll mfbD_X$)를 나눈다. (b) 모든 꼬임 $\vartheta$, 사슬 자료 $\Psi$, $\varphi\in S_{\mathrm{ram}}\cap S_N$에서 $B_{\vartheta,\Psi}\varphi$의 값매김은 $-O(mfb)$ 이상이다.

## 4. 직관과 비유

시험 감독관(레벨 소수 $N$)이 있는 교실에서는 이득이 안 난다. 그래서 두 번에 걸쳐 걷던 계단을 한 번에 걷는 방법(직접 리프트 + 가중 평균 $\mathrm{Up}$)으로 걷고, 이때 새는 비용을 센다. 비용은 한 번 건너가는 비용 $N^{mfb}$ 정도이고, 비용이 새지 않는 방(정수적 부분가군)은 전체에서 작은 여길이만 빼면 된다.

## 5. 증명 전체에서의 위치

- 정리 87.3.1은 77장(77.6.1의 $p=N$ 경우)에서 쓰인다. 정의 87.2.1과 80장의 정의 80.1.2, 80.1.3의 표준 자료도 77장에서 쓰인다.
- 앞 장 [제80장](ch080-the-kernel-of-one-lift.md)의 문제 80.1.1과 입력 (II)가 87.3.3에서 쓰인다.
- 합성 리프트 $B_{\vartheta,\Psi}$의 크기는 [제88장](ch088-the-size-of-the-composite-lift.md)에서 이어진다.

## 6. 믿고 쓰는 것

원문이 [GL]에서 가져오는 입력: 리프트 법칙(87.1절), 붙임 항등식(gluing identity), 한 쌍 항등식과 교환 관계, 리프트 지표값의 $N$-진 상계($N^{2b|\Sigma'|}$), $\mathrm{Up}$가 $S$를 보존함, 표현 대표원 $r_c$의 존재, 푸리에 전개 입력, 제한(restriction)의 값매김 보조정리. 분기 이론의 고전 결과(Goodman–Wallach [GW])와 Young 표 이론 [Fu]도 참조된다.

## 7. 여담

- 문제 87.4.3은 "푸리에 전개는 모든 $w_\tau$에 속하는 분모 $\delta_K$를 요구하지만 커널 추정은 $\bar\delta_Kd$를 쓴다. $N$에서의 분해가 어떻게 첫째 조건을 $\bar\delta_Kd$가 $\eta$에서 단위인 채로 만족시키는가"를 묻는다. 힌트는 $\theta_K$의 이차방정식의 두 켤레근을 $w_\tau$ 아래의 소수에서 환원해 보라는 것이다. 위 문제 87.3.1이 $N=11$에서 그 환원을 직접 보여 준 예이다.[^1]

[^1]: 11에서 $z^2-z+2$의 근이 5와 7인 것은 두 근의 합이 1, 곱이 2여서 $5+7=12\equiv1$, $5\cdot7=35\equiv2$로도 확인된다.
