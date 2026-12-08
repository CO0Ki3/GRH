# 제94장. 정사각형과 삼각형

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 그람 행렬식의 하한
> 이전 장: [제93장. 교환 항등식](ch093-the-exchange-identity.md) · 다음 장: [제95장. 꺾임과 보조 형식](ch095-turns-and-the-auxiliary-forms.md)

| 원제 | Squares and the triangle |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050700--squares-and-the-triangle__workbook.html) |
| 체감 난이도 | ★★★★★ (삼각형 대수는 따라갈 수 있지만 정사각형 법칙의 실현은 대학원 수준) |
| 증명에서의 역할 | $m$번 리프트한 사슬의 그람 연산자가 랠리스 연산자들의 곱의 스칼라배이고, 그 스칼라의 크기가 $L$-값의 비로 쓰임을 보인다 (정리 94.4.1) |

## 1. 개요

[제91장](ch091-the-norm-of-one-lift.md)은 리프트 한 번의 노름을 계산했지만 그 계산은 사슬의 **첫 번째** 리프트에서만 통한다. 두 번째 리프트부터는 계수(rank)가 랠리스 내적 공식의 범위 밖이기 때문이다(원문 문제 94.1.1). 이 장은 그 문제를 우회하는 기하를 만든다. 리프트와 하강(descent)으로 이루어진 **삼각형** 모양의 도식을 짜고, 각 칸(정사각형)에서 성립하는 두 가지 법칙으로 사슬 전체의 그람 연산자를 첫 번째 변(edge)의 공식으로 환원한다.

결과는 정리 94.4.1이다. 사슬 $\Theta_\vartheta$의 그람 연산자가 $c(\vartheta)\,c_{Q_\vartheta}^{\,m}\,\mathcal R_\vartheta$이고, $|c(\vartheta)|$는 꼬임과 무관한 상수 곱하기 $(\mathrm{Nm}\,Q_\vartheta)^{-mrt}$ 곱하기 $\prod_{i<j}\rho_{ij}(\vartheta)$이다. 여기서 $\rho_{ij}$는 헤케 $L$-값의 비이며 [제93장](ch093-the-exchange-identity.md)의 교환 인수에서 나온다. 이것이 [제90장](ch090-the-determinant-of-a-chain.md)이 필요로 한 사슬 행렬식 몫의 마지막 부품이다.

## 2. 배경 지식

### 2.1. 그람 연산자

선형 사상 $u$의 **그람 연산자**(Gram operator)는 $u^*u$이다. $\langle uy',uy\rangle=\langle y',u^*uy\rangle$이므로 $u$가 만드는 모든 내적의 정보를 담는다. 사슬은 $m$개의 사상 $u_1,\dots,u_m$의 합성이다. 합성 $U_m=u_m\cdots u_1$의 그람 연산자는 $U_m^*U_m=U_{m-1}^*(u_m^*u_m)U_{m-1}$로 쓸 수 있다.

### 2.2. 랠리스 연산자와 교환 인수

[제91장](ch091-the-norm-of-one-lift.md)의 $\mathcal R_j$는 한 번의 리프트에서 나오는 헤케 급수이고, [제93장](ch093-the-exchange-identity.md)의 $\mathrm{ex}_h(S,\nu)$는 $L$-값들의 곱 $(\mathrm{Nm}\,S)^{h^2}\prod_{z=1}^h|L^S(z,\nu)|^2$이다. 이 장은 두 개념의 만남이다.

## 3. 상세

### 3.1. 왜 삼각형인가 (§94.1)

**원문 문제 94.1.1.** $t=5r$일 때 첫 리프트 $Y_0\to Y_1$는 $2r<r+t$를 만족하지만 이후의 리프트 $Y_{j-1}\to Y_j$($j\ge2$)는 $2(r+(j-1)t)>r+jt$라서 조건을 깨뜨린다. 직접 계산해 보자. 좌변은 $2r+10(j-1)r$, 우변은 $r+5jr$이므로 차는

$$2r+10(j-1)r-(r+5jr)=r(5j-9)$$

이다. $j=1$이면 $-4r<0$으로 조건이 성립하고 $j\ge2$이면 $r(5j-9)\ge r>0$이라 깨진다.

만약 그람 연산자들을 앞 리프트들 사이로 옮길 수 있다면 일이 쉬웠을 것이다. **원문 문제 94.1.2**는 그 가상 상황의 대수를 보여준다. 선형 사상 $u_j:\mathcal V_{j-1}\to\mathcal V_j$가 수반을 갖고, $U_j:=u_j\cdots u_1$에 대해 $u_1^*u_1=a_1\mathcal E_1$이고 $u_j^*u_jU_{j-1}=a_jU_{j-1}\mathcal E_j$ ($2\le j\le m$)이면

$$U_m^*U_m=a_1\cdots a_m\,\mathcal E_1\mathcal E_2\cdots\mathcal E_m.$$

증명은 귀납법 한 줄이다. $U_m^*U_m=U_{m-1}^*(u_m^*u_mU_{m-1})=a_mU_{m-1}^*U_{m-1}\mathcal E_m$이고 귀납 가정으로 $U_{m-1}^*U_{m-1}=a_1\cdots a_{m-1}\mathcal E_1\cdots\mathcal E_{m-1}$을 대입하면 끝난다. 이 장은 실제로는 이 이상적인 교환이 성립하지 않으므로 삼각형 장치를 쓴다고 원문이 설명한다.

### 3.2. 삼각형과 두 정사각형 법칙 (§94.2)

크기 $m$의 **삼각형**(triangle)은 내적공간 $H_{i,n}$ ($i,n\ge0$, $i+n\le m$), 이들의 공통 부분공간 $H_\circ$, 리프트 $\lambda_{i,n}:H_{i,n}\to H_{i,n+1}$(가로로 한 칸), 하강 $\delta_{i,n}:H_{i,n+1}\to H_{i+1,n}$(대각선으로 내려옴)과 양의 정수 가중치 $g_0,g_1,\dots$로 이루어진다. "가중된 행"은 $\lambda_i^{(0)}=1$, $\lambda_i^{(n+1)}=g_n\lambda_{i,n}\lambda_i^{(n)}$이다. 정사각형 $(i,n)$의 네 꼭짓점은 $H_{i,n+1}$, $H_{i,n+2}$, $H_{i+1,n}$, $H_{i+1,n+1}$이다. 세 가지 조건을 요구한다.

- **(F) 첫 변**: $\langle v,\lambda_{i,0}x\rangle=\langle\delta_{i,0}v,x\rangle$ ($x\in H_\circ$). 즉 첫 변에서는 $\delta$가 $\lambda$의 수반이다. 랠리스 내적 공식이 통하는 곳이 바로 여기다.
- **(D) 직접 법칙**: $g_n\lambda_{i+1,n}\delta_{i,n}=(g_{n+2}/\bar c_{i,n})\,\delta_{i,n+1}\lambda_{i,n+1}$. 정사각형을 두 경로로 돌아간 합성이 스칼라배로 같다.
- **(A) 수반 법칙**: 또 다른 형태의 가환성으로 스칼라 $c^*_{i,n}$가 나온다.

**원문 문제 94.2.1**은 모든 $H_{i,n}=\mathbb C$이고 $(g_0,g_1,g_2)=(2,3,5)$, 사상이 곱하기 $\lambda_{0,0}=2$, $\lambda_{1,0}=3$, $\lambda_{0,1}=4$, $\delta_{0,0}=2$, $\delta_{1,0}=3$, $\delta_{0,1}=1$인 장난감 예다. 직접 확인해 보자.

- (F): $\delta_{0,0}=2=\lambda_{0,0}$, $\delta_{1,0}=3=\lambda_{1,0}$이므로 성립(실수 곱셈이라 켤레도 같음).
- (D): 정사각형 $(0,0)$에서 $g_0\lambda_{1,0}\delta_{0,0}=2\cdot3\cdot2=12$이고 우변은 $(g_2/c)\cdot\delta_{0,1}\lambda_{0,1}=(5/c)\cdot4=20/c$. 따라서 $c_{0,0}=20/12=5/3$.
- (A): $v\in H_{0,2}$에 대해 $\langle\lambda_{0,1}y,v\rangle=\langle y,4v\rangle$이므로 $x=4v$. 그러면 $\langle\delta_{0,0}x,y'\rangle=8vy'$이고 $c^*\langle\delta_{0,1}v,\lambda_{1,0}y'\rangle=c^*\cdot3vy'$. 따라서 $c^*_{0,0}=8/3$.

**원문 문제 94.2.2.** 같은 예에서 $\lambda_0^{(1)}=g_0\lambda_{0,0}=4$, $\lambda_0^{(2)}=g_1\lambda_{0,1}\lambda_0^{(1)}=3\cdot4\cdot4=48$이고 $48^2=2304$이다. 이것이 $c_{0,0}c^*_{0,0}(g_0g_1^2/g_2)(g_0\lambda_{0,0}^2)(g_0\lambda_{1,0}^2)$과 같음을 확인하면

$$\tfrac53\cdot\tfrac83=\tfrac{40}9,\quad \tfrac{2\cdot9}{5}=\tfrac{18}5,\quad 2\cdot4=8,\quad 2\cdot9=18,$$
$$\tfrac{40}9\cdot\tfrac{18}5\cdot8\cdot18=16\cdot8\cdot18=2304.$$

이 장난감 식이 일반 정리의 모양을 미리 보여준다. 일반적으로 (F), (D), (A)가 성립하면 다음이 나온다.

- **문제 94.2.3**: $\lambda_{i+1}^{(n)}\delta_{i,0}\lambda_{i,0}=\dfrac{g_{n+1}}{g_1g_0\,\overline{c_i^{[n]}}}\delta_{i,n}\lambda_i^{(n+1)}$ (직접 법칙을 $n$번 합성).
- **문제 94.2.4**: $\lambda_i^{(n)}$은 $H_\circ$ 위에서 단사이고 $H_\circ\ne0$이면 $c_i^{[n]}\neq0$.
- **문제 94.2.5**: $\langle v,\lambda_{i,n}\lambda_i^{(n)}x\rangle=c_i^{*[n]}\langle\delta_{i,n}v,\lambda_{i+1}^{(n)}x\rangle$.
- **문제 94.2.6**: 

$$\langle\lambda_i^{(n+1)}x,\lambda_i^{(n+1)}y\rangle=c_i^{[n]}c_i^{*[n]}\frac{g_0g_1g_n}{g_{n+1}}\langle\lambda_{i+1}^{(n)}x',\lambda_{i+1}^{(n)}y\rangle,\quad x'=\delta_{i,0}\lambda_{i,0}x.$$

여기서 $c_i^{[n]}=c_{i,0}\cdots c_{i,n-1}$. 이 식이 "행을 한 줄 줄이는" 단계다. 길이 $n+1$인 행의 내적이 길이 $n$인 다음 행의 내적으로 바뀐다.

사슬에서 $H_{i,n}$은 계수 $r+nt$인 에르미트 공간 위의 형식이고, 리프트 $\lambda_{i,n}$은 블록 $i+n+1$을 더하고 하강 $\delta_{i,n}$은 블록 $i+1$을 지운다. 따라서 정사각형 $(i,n)$은 쌍 $(i+1,\,i+n+2)$를 담당한다. **원문 문제 94.2.7**은 정사각형이 지나가면 이 쌍이 $1\le i'<j'\le m$을 정확히 한 번씩 훑는다는 것이고 개수는 $m(m-1)/2$이다. $m=3$이면 $(0,0),(0,1),(1,0)$이 $(1,2),(1,3),(2,3)$을 준다.

### 3.3. 사슬의 삼각형과 그 스칼라들 (§94.3)

사슬에서 $H_\circ=H(Y_0)$이고 리프트는 문자 $\mu^0_{i+n+1}\vartheta^{i+n+1}$로 만든 세타 리프트이며 가중치는 $g_n(\vartheta)=|\mathrm{GL}_{r+nt}(\mathfrak R)|$, $\mathfrak R=\mathcal O_E/\mathfrak m$이다. 하강은 전치된 세타 리프트이다.

스칼라의 크기를 기술하려고 원문은 표기 $c\doteq f$를 정한다(정의 94.3.1). 어떤 $C'\in\mathbb R$, $e'\in\mathbb Z$가 있어 모든 $m$-겹 꼬임 $\vartheta$에 대해 $|c(\vartheta)|^2=C'(\mathrm{Nm}\,Q_\vartheta)^{e'}f(\vartheta)^2$. 그리고 비율 $\rho_{ij}$를 정의한다(정의 94.3.2).

$$\rho_{ij}(\vartheta):=\prod_{z=1}^t\frac{|L^{\mathcal M\cup Q_\vartheta}(z,(\nu\vartheta^{j-i})^{-1})|}{|L^{\mathcal M}(z,\nu^{-1})|},\qquad\nu=\mu_j^0/\mu_i^0.$$

**원문 문제 94.3.1**은 각 정사각형에서 [제93장](ch093-the-exchange-identity.md)의 정리 93.5.1이 쓰이는 매개변수를 읽어낸다. 중간 두 꼭짓점의 공간은 계수가 $r+(n+1)t$로 같고, 파트너들은 $r+(n+2)t$와 $r+nt$이다. 따라서 $n_0=2(r+(n+1)t)$이고 $h=t$이다. 계수의 차가 $2h=2t$이기 때문이다. 반대 방향 정사각형에서는 파트너들이 같은 계수이므로 $h=0$이고 $\mathrm{ex}_0=1$이다.

**실현.** 원문은 사슬이 (F), (D), (A)를 만족함을 증명이 제공한다고 한다. (D)에서는 행렬 데이터를 쌓아 교환 항등식을 쓰고

$$|c_{i,n}(\vartheta)|^2=C_{i,n}\,\mathrm{ex}_t(\mathcal M\cup Q_\vartheta,\nu_{i,n}(\vartheta))$$

을 얻는다. (A)에서는 푸리에 변환의 반전과 행렬 가우스 합 $G$를 쓰며 $|G|^2=|\mathfrak R|^{t^2}$이라는 Kondo의 결과를 인용한다. 이 부분은 대학원 수준이라 아이디어만 소개한다. 결론은 다음이다.

**원문 문제 94.3.3.** 각 정사각형 $(i,n)$에 대해 꼬임과 무관한 $C\ge0$이 있어서

$$|c_{i,n}(\vartheta)\,c^*_{i,n}(\vartheta)|=C\,(\mathrm{Nm}\,Q_\vartheta)^{t^2}\rho_{i+1,\,i+n+2}(\vartheta).$$

힌트에 따르면 (D)에서는 문제 93.5.5를 $S=\mathcal M$, $h=t$로 쓰고, (A)에서 세 개의 제곱 크기 지수를 더한다. $\mathrm{ex}_t$의 비가 정확히 $\rho$에 대응한다는 것이 핵심이다.

**원문 문제 94.3.4**는 유한체에서의 세기다. $\mathbb F_q$ 위에서 블록 대각 크기가 $r,t,\dots,t$($t$블록이 $j$개)인 가역 블록 상삼각행렬의 군의 위수는 $|\mathrm{GL}_r|\cdot|\mathrm{GL}_t|^j\cdot q^{jrt+t^2j(j-1)/2}$이다. 대각 블록에서 $\mathrm{GL}$의 위수가, 대각 위쪽의 블록에서 $q^{(\text{원소 수})}$가 나온다. 예컨대 $j=1$이면 $|\mathrm{GL}_r||\mathrm{GL}_t|q^{rt}$이고 위쪽에는 $r\times t$ 블록 하나(원소 $rt$개)가 자유롭다.

### 3.4. 사슬의 그람 항등식 (§94.4)

**정의 94.4.1.** $\mathcal R_\vartheta:=\mathcal R_1(\vartheta;Y_0)\,\mathcal R_2(\vartheta^2;Y_0)\cdots\mathcal R_m(\vartheta^m;Y_0)$, $T$ 위의 자기사상이다(92장 따름정리 92.4.1에서 $T$를 보존).

첫 변 공식(증명에서 가져옴): 상수 $C_i$가 있어

$$g_0\langle\lambda_{i,0}x,\lambda_{i,0}y\rangle=\frac{C_i}{c_{\mathrm{mat}}(\vartheta)}\langle x,\mathcal R_{i+1}(\vartheta^{i+1};Y_0)\,y\rangle,\quad c_{\mathrm{mat}}=|\mathfrak R^{r(r+t)}|.$$

삼각형 법칙에서 다음이 나온다.

- **문제 94.4.1**: 삼각형에서 $i+n=m$이면

$$\langle\lambda_i^{(n)}x,\lambda_i^{(n)}y\rangle=c_{(i)}\frac{g_0g_1^n}{g_n}\langle x,\mathcal E_i\mathcal E_{i+1}\cdots\mathcal E_{m-1}y\rangle,$$

$c_{(i)}$는 $C_i,\dots,C_{m-1}$과 $c_{i',n'}c^*_{i',n'}$ ($i'\ge i$)의 곱이다. 증명은 문제 94.2.6을 $n$에 대해 귀납적으로 적용한다.
- **문제 94.4.2**: 사슬에서 $\langle\lambda_0^{(m)}x,\lambda_0^{(m)}y\rangle=c_\triangle(\vartheta)\frac{g_0g_1^m}{g_mc_{\mathrm{mat}}^m}\langle x,\mathcal R_\vartheta y\rangle$이고 $|c_\triangle|=C(\mathrm{Nm}\,Q_\vartheta)^{t^2\binom m2}\prod_{i<j}\rho_{ij}(\vartheta)$.

마지막 레벨의 비교에서는 $\langle\Theta_\vartheta x,\Theta_\vartheta y\rangle=c_{\mathrm{wt}}[K^\circ(Y_m):K_{\mathrm{last}}(\vartheta)]\langle\lambda_0^{(m)}x,\lambda_0^{(m)}y\rangle$이다. 지수 $[K^\circ:K_{\mathrm{last}}]$를 계산해 행 가중치와 합치면(원문 문제 94.4.4) $c_{Q_\vartheta}^m$이 나오고 나머지가 정리의 스칼라 $c(\vartheta)$가 된다.

**정리 94.4.1.** $m$-겹 꼬임 $\vartheta$마다 $c(\vartheta)\in\mathbb C$가 있어 모든 $x,y\in T$에서

$$\langle\Theta_\vartheta x,\Theta_\vartheta y\rangle=c(\vartheta)\,c_{Q_\vartheta}^m\,\langle x,\mathcal R_\vartheta y\rangle,\qquad|c(\vartheta)|=C(\mathrm{Nm}\,Q_\vartheta)^{-mrt}\prod_{1\le i<j\le m}\rho_{ij}(\vartheta).$$

참고로 이 정리가 보여주는 것은 사슬의 단사성(문제 94.4.3)도 포함한다. 한편 문제 94.4.5에서는 $\rho_{ij}(1)=1$(꼬임이 없으면 비가 1)이고 각 $(\mu_j^0/\mu_i^0,z)$가 "ramified critical pair"라는 것이 확인된다.

## 4. 직관과 비유

계단식 폭포를 상상해 보자. 첫 번째 계단에서는 물이 어떻게 떨어지는지(랠리스 공식)를 알지만 그 아래 계단은 물의 양을 직접 못 잰다. 하지만 각 사각형 연못(정사각형)에서 위쪽 물이 아래쪽 물과 일정 비율로 이어진다는 법칙만 알면, 맨 위 계단에서 잰 값으로 맨 아래까지 환산할 수 있다. 환산 비율은 연못마다 헤케 $L$-값의 비로 정해지고 연못의 총수가 $m(m-1)/2$이라서 비율은 $\prod_{i<j}\rho_{ij}$이다.

## 5. 증명 전체에서의 위치

- 정리 94.4.1은 [제90장](ch090-the-determinant-of-a-chain.md)의 문제 90.5.1에서 쓰인다(원문 "Used in: Chapter 90: Problem 90.5.1"). 또 41장, 89장, Overview에서도 인용된다.
- 정의 94.3.2의 $\rho_{ij}$는 89장에서 쓰이는 비율이다.
- 큰 그림에서는 "크기" 쪽 정보인 그람 행렬식의 정확한 형태를 준다. 그 이후 [제95장](ch095-turns-and-the-auxiliary-forms.md) 등에서 $\rho_{ij}$의 크기를 다룬다.

## 6. 믿고 쓰는 것

- 사슬이 (F), (D), (A)를 만족한다는 것("The proof supplies (F), (D) and (A)"), 하강 사상의 선택, 마지막 레벨의 비교 식.
- 첫 변 공식과 지수 $[K^\circ(Y_m):K_{\mathrm{last}}(\vartheta)]$의 곱 공식.
- 가우스 합 $|G|^2=|\mathfrak R|^{t^2}$(Kondo [Ko63]), 공동 조화함수와 seesaw 원리([Li90; Ho89; Ku84]).
- Lean 형식화 [GL]에서 정리 94.4.1은 `New.Data.exists_inner_chain_eq`에 대응한다고 원문이 적었다.

## 7. 여담

- 이 장은 [GL]에서 Claude가 쓴 Lean 증명의 읽기 판을 따른다고 원문 참고문헌에 표기되어 있다. 수학 증명 자체는 학계 검증 중이다.
- "삼각형" 구조는 쌍 $(i,j)$, $1\le i<j\le m$이 정확히 $\binom m2$개라는 단순한 세기에서 나온다. $m$명 중 두 명을 뽑는 경우의 수와 같다.
