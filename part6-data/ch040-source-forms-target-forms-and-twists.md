# 제40장. 원천 형식, 목표 형식, 비틀림

> 상위 문서: [GRH 워크북 해설](../README.md) · 제6부 데이터, 공간, 주 부등식
> 이전 장: [제39장. 자리, 가중치, 틀 잡힌 공간](ch039-spaces-forms-and-twists.md) · 다음 장: [제41장. 세타 리프트와 목표 격자](ch041-theta-lifts-and-the-target-lattice.md)

| 원제 | Source forms, target forms and twists |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T040110--source-forms-target-forms-and-twists__workbook.html) |
| 체감 난이도 | ★★★★☆ (정의 위주. 문제 40.3.1, 40.2.3 등은 계산 가능) |
| 증명에서의 역할 | 비교의 두 축인 원천 형식 $S_{\mathrm{ram}}$, 목표 형식 $T$ 와, 리프트를 비트는 지표(tame character)를 정의한다 |

## 1. 개요

증명은 정부호 공간 $X_0$ 위의 형식과 부호가 섞인 공간 $Y_0$ 위의 형식을 **비교**한다. 이 장은 그 두 쪽을 정의한다. [제39장](ch039-spaces-forms-and-twists.md)이 공간과 무게를 만들었으므로 이제 그 위의 형식을 말할 차례다.

- **원천 형식**(source forms) $S$: $X_0$ 위의 대수적 모듈러 형식. 그중 분기된(ramified) 부분공간 $S_{\mathrm{ram}}$ 이 Theorem A, B에서 "이동된 사본"을 만드는 데 쓰인다(개요 §5).
- **목표 형식**(target forms) $T=H_g(Y_0)$: $Y_0$ 위의 좋은 형식. 차원 $d_T$ 가 이 증명의 핵심 수량이다.
- **비틀림**(twist): 리프트의 소수 분모를 제어하기 위해 사용하는 지표들(Theorem C에서 쓰임).

## 2. 배경 지식

### 2.1. 대수적 모듈러 형식

군 $G$ 의 **대수적 모듈러 형식**([Gr], Gross)은 아델 군 $G(\mathbb A)$ 위의 함수 중 유리점 $G(\mathbb Q)$ 에서 불변이고 어떤 열린 컴팩트 부분군 아래서 불변인 것이다. 군이 무한 소점에서 컴팩트(정부호)이면 이런 함수의 공간은 **유한 차원**이며, 그래서 "차원을 센다"는 일이 가능하다. 정부호 공간 $X_0$ 위의 원천 형식이 그런 예이다. 고등학생에게 비유하자면 "격자점 위에서 정의된 함수 중 대칭을 가진 것들"이다.

### 2.2. 이산 계열 표현과 형식적 차수

부정부호 $Y_0$ (무한 소점에서 비컴팩트 유니터리 군) 위의 형식은 **이산 계열**(discrete series) 표현과 연결된다. 매개변수 $\varsigma_\tau$ 가 정해지면 그 표현의 가장 낮은 $K$-유형의 가장 높은 가중치 벡터로부터 행렬 계수 $c_\tau(g)=\langle u_\tau,\pi_\tau(g)u_\tau\rangle$ 와 **형식적 차수**(formal degree) $d_\tau=(\int|c_\tau|^2)^{-1}$ 이 정의된다. 이 장은 이 이론의 세부에는 들어가지 않고 정의만 소개한다(원문도 "(Lean 세부 사항)"이라 표시한다).

## 3. 상세

### 3.1. 주 형식, 좋은 형식, 목표 (1절)

$V$ 는 $Y_0$ 또는 $W_j$ ($1\le j\le m$) 이다. $Y_0$ 에서 틀 지표 $i$ 의 부호가 $-1$ 인 것은 $k\le i<r$ 이고 $i-k$ 가 짝수일 때이다. $W_j$ 에서는 처음 $k-1$ 개가 양수이고 꼬리에는 $+$ 가 $j$ 개, 이어서 $-$ 가 $m-j$ 개 있다. $\kappa(\tau)\ge a/x_1>k/2$ ([제37장](ch037-the-data.md) 문제 37.3.1)를 기억한다.

**(원문 문제 40.1.1) 반대 부호의 지표 사이의 틈.** $i<i'$ 가 $V$ 에서 서로 반대 부호이면 $\varsigma_\tau(i)-\varsigma_\tau(i')\ge\Delta$. 이유: 처음 $k-1$ 개는 모두 양의 부호라 반대 부호가 되려면 $i'\ge k-1$ 이다. $\varsigma_\tau$ 는 순감소이므로 $\varsigma_\tau(i)\ge\varsigma_\tau(i'-1)$ 이다. 그러므로 $\varsigma_\tau(i)-\varsigma_\tau(i')\ge\varsigma_\tau(i'-1)-\varsigma_\tau(i')$ 이다. $i'-1\ge k-2$ 이다. 꼬리에서는 인접 항 차가 정확히 $\Delta$ (정의: $\varsigma_\tau(k-2+l)=-\kappa-l\Delta$) 이고, $i'=k-1$ 일 때는 $\varsigma_\tau(k-2)-\varsigma_\tau(k-1)=(1-\tfrac k2)+\kappa+\Delta>\Delta$ ($\kappa>k/2$ 이므로). 곧 틈이 $\Delta=2r^8$ 이상이다. 이 틈이 이산 계열 핵의 적분 가능성과 주 형식 공간의 유한 차원성을 준다(원문: "데이터에서 틈이 $\mathcal E$ 의 적분 가능성과 ... 유한 차원성을 준다").

**주 형식**(principal form): $G_\varepsilon$ 위의 유계 연속 복소함수로, 왼쪽에서 유리점으로, 오른쪽에서 주 수준(선택된 소점에서 환원이 단위행렬인 정수 유한 아델 유니터리 행렬)으로 불변이고 $\mathcal E$ 와의 오른쪽 합성곱에 의해 변하지 않는 것이다. $H(V)$ 는 그 공간. $\bar G$ 의 작용 $(\rho(g)y)(h)=y(h\tilde g)$ ($\tilde g\in K^\circ(V)$ 는 $g$ 의 환원 원상). **좋은 형식** $H_g(V):=\rho(e_0)H(V)$. **목표 형식**의 공간은 $T:=H_g(Y_0)$, 차원 $d_T:=\dim_{\mathbb C}T$.

- (문제 40.1.2) 선택된 소점에서의 환원은 $K^\circ(V)\to\bar G$ 위로의 전사 준동형이고 핵이 주 수준이다. 따라서 $\rho(g)y$ 는 $\tilde g$ 의 선택과 무관하고 $\rho(g)\rho(g')=\rho(gg')$. 힌트: [제39장](ch039-spaces-forms-and-twists.md)의 문제 39.2.3 (분해 소점에서 $\mathrm{GL}_n$ 처럼 보임)과 선택된 소점의 켤레는 선택되지 않는다는 것(문제 39.1.1).
- **정의 40.1.1.** $H(V)$ 의 **피터슨 내적** $\langle y',y\rangle=\int\overline{y'(g)}y(g)\,dg$ ($\Gamma(V)\backslash G_\varepsilon$ 위). 유리점에 세는 측도, $K^\circ(V)$ 에 부피 $1$ 을 주는 유한 하르 측도, 무한에서 컴팩트 쌍대 하르 측도.
- (문제 40.1.3) $\rho(e_0)$ 는 피터슨 내적에 대한 직교 사영으로 $H(V)$ 를, 좋은 족 $(c_w)$ 에 대한 지표 $\bigotimes_w\Xi_{c_w}$ 의 동형 성분들의 합으로 보낸다. 힌트: $\rho$ 는 유니터리이고 $e_c$ 는 지표가 $\Xi_c$ 인 표현에서는 항등, 다른 기약 표현에서는 $0$.

목표 형식의 차원 $d_T$ 는 이후 **정리 B**(충분한 형식)에서 위아래로 제한된다(개요 §5).

### 3.2. 원천 형식 (2절)

**원천 형식 $S$**: $X_0$ 의 유니터리 군 위의 대수적 모듈러 형식으로 값이 $\bigotimes_\tau A_\tau$ ($A_\tau$ 는 $X_0$ 의 $\tau$ 에서의 무게의 와일 가군, [제39장](ch039-spaces-forms-and-twists.md) 문제 39.3.2). $\tau\notin\Phi_a$ 이면 $A_\tau=\mathbb C$. 수준은 선택된 소점에서 환원이 단위행렬이고 마지막 행이 $\pi_N$ 을 법으로 $(0,\dots,0,1)$ 과 합동인 정수 유한 아델 유니터리 행렬이다. $D_X:=\dim_{\mathbb C}S$.

(문제 40.2.1) $\varphi\in S$, $\eta:\mathbb C\to\mathbb C_p$ 에 대해 유리점 $\gamma$, 유한 아델 유니터리 $g$, 수준의 원소 $k$ 로 $\|\varphi(\gamma gk)\|_{\gamma gk}=\|\varphi(g)\|_g$. 따라서 $\varphi$ 가 $\eta$ 에서 정수적인 것은, 유리점과 수준에 대한 유한 개의 이중 코세트의 대표 $g_c$ 마다 $\|\varphi(g_c)\|_{g_c}\le1$ 인 것과 동치이다. 곧 **무한히 많은 $g$ 를 유한 개 점검으로 줄인다**.

**분기된 형식.** $N\equiv1\pmod{q_1d}$ 이므로 $N$ 은 $E$ 에서 완전 분해된다(문제 37.2.3). $\pi_N\bar\pi_N=N$ 이 켤레 쌍 중 하나를 고르고 거기서 $k_w=\mathbb F_N$. $w\mid\pi_N$ 마다 잔여체 단위의 생성원을 국소 단위로 올려 $w$ 에서 그 단위, 그 밖에서 $1$ 인 아델을 만들고 그 켤레로 나눠서 정수 노름 $1$ 아델 $z_w$ 를 얻는다. $z_w$ 의 $w$ 에서 환원의 위수는 $N-1$. $T_w$ 는 $z_w$ 에 의한 오른쪽 평행이동이다.

$$S_{\mathrm{ram}}=\bigcap_{w\mid\pi_N}\ker\Bigl(\sum_{\nu=0}^{N-2}T_w^\nu\Bigr).$$

(문제 40.2.2) $z_w^i$ 가 원천 수준에 속할 필요충분조건은 $(N-1)\mid i$. 따라서 $T_w^{N-1}=1$. 힌트: $z_w$ 가 $w,\bar w$ 밖에서 $1$ 이고 $\bar w\nmid\pi_N$.

**(원문 문제 40.2.3) 가장 작은 예: $N=3$.** $T_w^{N-1}=T_w^2=1$ 이므로 $T_w$ 의 고유값은 $\pm1$ 뿐이다. $\sum_{\nu=0}^{N-2}T_w^\nu=1+T_w$ 이다. 이 연산자의 핵은 $T_w\varphi=-\varphi$ 인 $\varphi$ 들이다. 곧 $N=3$ 이면 $S_{\mathrm{ram}}=\{\varphi\in S:T_w\varphi=-\varphi,\ \forall w\mid\pi_N\}$ 이다(원문과 같다). 일반 $N$ 에서는 $T_w^{N-1}=1$ 의 고유값 $\zeta$ 가 $(N-1)$ 제곱근이고 $\sum_{\nu=0}^{N-2}\zeta^\nu$ 는 $\zeta=1$ 에서 $N-1$, 다른 $\zeta$ 에서 $0$ (원문 힌트). 따라서 $S_{\mathrm{ram}}$ 은 $T_w$ 의 고유값 $1$ 을 갖지 않는 공간의 합이다(문제 40.2.3). "고유값 $1$ 이 아닌 부분"을 남기는 것이 **분기**라는 이름의 의미이다.

$S_{\mathrm{ram}}^{\mathrm{int}}$ 는 모든 소수 $\ell$ 과 체 동형 $\iota:\mathbb C\to\overline{\mathbb Q}_\ell$ 에 대해 게이지가 $1$ 이하인 분기 형식이다(정수 분기 형식).

### 3.3. 길들여진 지표와 비틀림 (3절)

노름 $1$ 아델의 지표가 **무게 $\lambda:\Phi\to\mathbb Z$** 를 갖는다는 것은 무한 부분이 $u_\infty\mapsto\prod_\tau u_\tau^{\lambda(\tau)}$ 라는 뜻이다.

**길들여진 지표**(tame character) $\xi$: $E$ 의 노름 $1$ 아델에 대한 연속 유니터리 지표(노름 $1$ 원소에서 자명), 유한 소점의 유한 집합 $Q_\xi$, 모든 유한 소점 $w$ 의 $k_w^\times$ 지표 $\psi_w$ 의 모임으로서, (i) 무게가 $0$ 이고 길들여진 부분이 $(\psi_w)$ ($\xi(u)=\prod_w\psi_w(u_w\bmod w)$), (ii) $w\notin Q_\xi$ 이면 $\psi_w=1$, (iii) $w\in Q_\xi$ 이면 $\bar w\notin Q_\xi$, (iv) $\mathrm{Nm}\,Q_\xi=\prod_{w\in Q_\xi}|k_w|$ 이 $MN$ 과 서로소.

**비틀림** $\vartheta$ 는 모든 $w\in Q_\vartheta$ 에서 $\psi_w\ne1$ 인 길들여진 지표이고 **$m$-겹**은 모든 $w\in Q_\vartheta$, $1\le n\le m$ 에서 $\psi_w^n\ne1$ 일 때이다. 자명한 비틀림 $1$ 은 $Q=\varnothing$.

**(원문 문제 40.3.1) 직접 계산.** $k_w=\mathbb F_{13}$ 에서 $\psi$ 가 $1\le n\le3$ 에서 $\psi^n\ne1$ 인 것은 $\psi$ 의 위수가 $3$ 을 넘을 때뿐이다(위수가 $d\le3$ 이면 $n=d$ 에서 $\psi^d=1$). $\mathbb F_{13}^\times$ 는 위수 $12$ 인 순환군이므로 지표 $\psi_j$ ($j=0,\dots,11$) 의 위수는 $12/\gcd(j,12)$ 이다.

| $j$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 위수 | 1 | 12 | 6 | 4 | 3 | 12 | 2 | 12 | 3 | 4 | 6 | 12 |

위수가 $3$ 을 넘는 것은 $j=1,2,3,5,7,9,10,11$ 의 $8$ 개이다. 원문의 "12개 중 정확히 8개"와 같다.

### 3.4. 리프트의 지표 (4절)

증명은 노름 $1$ 아델의 지표 두 개를 쓴다(유리점에서 자명). $\mu^\flat$ 는 무게 $-\kappa_0$, 길들여진 부분이 자명. $\chi_M$ 은 무게 $0$ 이고 길들여진 부분 $(\omega_w)$ 이 $\mathcal M$ 밖에서 자명하며 각 $w\in\mathcal M$ 에서 위수가 $q_2$. $\widetilde\upsilon$ 는 Weil 표현의 분할을 위해 고정되는 $E$ 의 헤케 지표이고 $\upsilon$ 는 그 노름 $1$ 아델로의 제한으로, 무게 $1$ 에 길들여진 부분이 자명하다. 리프트 $j$ 의 지표는

$$\mu_j^0:=\mu^\flat(\upsilon^{-\Delta}\chi_M)^j,$$

무게 $-\kappa_j$, 길들여진 부분 $(\omega_w^j)$. 원문은 이 지표가 무게 $-\kappa_j$, 길들여진 부분 $(\omega_w^j)$ 를 갖는다고 서술한다. (무게의 정확한 산술은 $\mu^\flat$ 의 정의에 쓰이는 $\kappa_0$ 와 [제39장](ch039-spaces-forms-and-twists.md)의 $\kappa_j=\kappa+(j+\tfrac12)\Delta$ 를 맞춰야 하는데, 이 해설은 그 대조를 하지 않고 원문 서술만 인용한다.)

### 3.5. 복습 문제 (5절)

원문 문제 40.5.1: 하부 사슬의 $j$ 번째 단계에서 어느 공간에 붙은 지표의 길들여진 부분이 $\mu_j^0\xi^j$ 의 그것이다. $\xi$ 가 $m$-겹 비틀림이면 $\mathcal M\cup Q_\xi$ 의 모든 소점에서 모든 $j$ 에 대해 길들여진 부분이 자명하지 않게 하는 두 조건은 무엇이고 두 소점 집합이 서로 간섭하지 않는 이유는? 원문 힌트: $\chi_M$ 의 길들여진 부분의 위수 $q_2$ 와 $m$ 을 비교하고 $\mathrm{Nm}\,Q_\xi$ 의 조건을 상기하라. 이 해설은 풀지 않는다.

## 4. 직관과 비유

원천 형식 $S_{\mathrm{ram}}$ 은 **소품(재료)** 이고 목표 형식 $T$ 는 **완성품이 담길 틀**이다. 사슬(리프트의 연쇄)은 소품을 틀 안으로 옮겨 놓는 컨베이어 벨트이다. 비틀림은 벨트를 통과할 때 붙이는 **색깔 스티커**이다. 스티커의 색(길들여진 부분의 위수)을 잘 고르면 어떤 소수에서 분모가 생기는지를 통제할 수 있다. 정리 B는 소품들을 옮기면 틀이 거의 꽉 찬다는 것(이동한 사본들이 $T$ 의 거의 전부를 생성)을, 정리 A는 옮겨 놓은 소품이 짧다는 것을, 정리 C는 그 결과를 하한으로 마무리한다.

## 5. 증명 전체에서의 위치

- 정의 40.1.1은 [제41장](ch041-theta-lifts-and-the-target-lattice.md), 제43, 45, 90, 91, 92장에서 쓰인다(원문 표기). 이는 이후 정리 B(제43장), 정리 C(제89, 90장)에서 피터슨 내적이 필요하기 때문이다.
- $S_{\mathrm{ram}}$ 은 정리 A(제68장), 정리 B(제43장)에서 이동의 대상이다. 개요 §5에서 "분기 원천 $S_{\mathrm{ram}}$, 목표 $T$, 이동한 푸앵카레 급수의 사상"이 소개된다.

## 6. 믿고 쓰는 것

- 이산 계열의 핵(kernel) 결과와 주 형식 공간의 유한 차원성(틈 $\Delta$ 에서 따라 나옴): 원문이 "(Lean 세부 사항)"으로 표시한 입력.
- 대수적 모듈러 형식의 이론([Gr]).
- 린 대응: `Data.principalForms`, `Data.goodForms`, `Data.targetForms`, `Space.petersson`, `Data.SourceForm`, `Data.ramifiedSourceForms`, `Data.integralRamified`, `Data.TameChar`, `Data.Twist`, `Data.MFoldTwist`, `Data.untwistedLiftChar` 등.

## 7. 여담

- 대수적 모듈러 형식은 벤 그로스(Benedict Gross)가 1999년 논문 "Algebraic modular forms"에서 체계화했다. 이 장의 참고문헌 [Gr]이다.
- 목표 형식 공간의 차원 $d_T$ 는 이 증명에서 "주 부등식에 곱해져 나오는 크기"이다. 정리 B가 $d_T>0$ 임과 $d_T$ 의 상한을 보인다고 개요가 말한다.
