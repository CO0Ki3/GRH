# 제90장. 사슬의 행렬식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제9부 정리 C: 하한
> 이전 장: [제89장. 정리 C](ch089-theorem-c.md) · 다음 장: [제91장. 리프트 하나의 노름](ch091-the-norm-of-one-lift.md)

| 원제 | The determinant of a chain |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T030700--the-determinant-of-a-chain__workbook.html) |
| 체감 난이도 | ★★★☆☆ (1절은 선형대수라 따라갈 수 있다. 3~4절은 앞뒤 장의 입력에 의존) |
| 증명에서의 역할 | 정리 C(89장)가 쓰는 두 입력, 곧 (c) 사슬 행렬식의 인수분해(정리 90.3.1)와 (d) 작은 비율의 높이 상계(정리 90.4.1)를 증명한다 |

## 1. 개요

이 장은 "사슬의 그람 행렬식 $Z(\vartheta)$가 $m$겹 꼬임 $\vartheta$에 따라 어떻게 변하는가"에 답한다. 사슬의 그람 항등식과 단일 리프트들의 그람 항등식은 같은 꼬임 인자를 갖기 때문에, 몫을 취하면 라리스(Rallis) 연산자의 행렬식, 곧 대상 고유계의 $L$-값들이 상쇄된다. 남는 것은 $\mathrm{Nm}\,Q_\vartheta$의 거듭제곱과 "교환 사각형"에서 오는 헤케 값의 비 $\rho_{ij}(\vartheta)$뿐이다. 이를 정리 90.3.1로 정리한다. 또한 보조 형식을 쓰기 위한 돌림 비율 $\rho'_{ij}$와 교환 비율 $\rho_{ij}$의 역수가 높이 $x^{O(1)}=o(b)$로 작다는 것이 정리 90.4.1이다. 둘 다 [제89장](ch089-theorem-c.md)에서 직접 쓰인다.

## 2. 배경 지식

### 2.1. 사상의 부피

복소 내적공간 사이의 선형사상 $u:\mathcal E\to\mathcal E'$에 대해 $Z(u):=\det_{\mathcal E}(u^*u)$를 $u$의 **부피**(volume)라 한다. 실수 위에서 보면 "$u$가 도형을 얼마나 키우는가의 제곱"이다. 예를 들어 $u=\mathrm{diag}(1,2)$이면 단위정사각형을 $1\times2$ 직사각형으로 보내고 넓이가 2배이므로 $Z(u)=2^2=4$이다.

### 2.2. 라리스 연산자와 그람 항등식

원문은 한 리프트 $\hat u_{\xi,j}$에 대해 $\hat u^*_{\xi,j}\hat u_{\xi,j}=a_jc_{Q_\xi}\mathcal R_j(\xi;W_j)$(91장 정리 91.4.1)이 성립한다고 입력한다. 이는 "리프트의 노름 = 스칼라 × 어떤 연산자($\mathcal R$)"라는 항등식이다.

### 2.3. 높이

수의 로그 크기를 모든 자리에서 재는 양이다. 곱에서 더해지고(문제 5.3.2) $|y_\iota|_\iota\le1$이면 높이가 0 이하이다(문제 5.3.3).

## 3. 상세

### 3.1. 사상의 부피 (90.1절, 직접 풀기)

**문제 90.1.1.** $\mathcal E$의 임의의 정규직교 기저 $e_1,\dots,e_d$에 대해 $Z(u)=\det(\langle ue_a,ue_b\rangle)_{a,b}$이다. $Z(u)$는 실수이고 $\ge0$이며 $Z(u)>0$일 필요충분조건은 $u$가 단사인 것이다. 이유는 $u^*u$가 에르미트 양반정치 행렬이고 그 행렬 성분이 $\langle e_a,u^*ue_b\rangle=\langle ue_a,ue_b\rangle$이기 때문이다. 단사이면 $\langle v,u^*uv\rangle=\|uv\|^2>0$이므로 양정치이다.

**문제 90.1.2.** 모든 $x,y$에 대해 $\langle ux,uy\rangle=a\langle x,\mathcal Ry\rangle$이면 $Z(u)=a^{\dim\mathcal E}\det\mathcal R$이다. 이유는 가정이 $u^*u=a\mathcal R$이라는 뜻이고 $\det(a\mathcal R)=a^{\dim}\det\mathcal R$이기 때문이다.

**문제 90.1.3.** 차원이 같은 공간 사이의 사상 $u_j:\mathcal E_{j-1}\to\mathcal E_j$의 합성에서는 $Z(u_m\circ\cdots\circ u_1)=\prod Z(u_j)$. 정규직교 기저에서 $Z(u)=|\det u|^2$이므로 행렬식이 곱셈적이어서 성립한다.

**문제 90.1.4 (차원이 늘어나면 곱셈이 깨짐).** $u_2=\mathrm{diag}(1,2):\mathbb C^2\to\mathbb C^2$, $u_1:x\mapsto(x,0)$, $u_1':x\mapsto(0,x)$ ($\mathbb C\to\mathbb C^2$)이라 하자.

- $Z(u_1)=\det(u_1^*u_1)=|1|^2=1$이고 $Z(u_1')=1$이다.
- $Z(u_2)=\det\mathrm{diag}(1,4)=4$.
- $u_2u_1:x\mapsto(x,0)$이므로 $Z(u_2u_1)=1$, 그러나 $u_2u_1':x\mapsto(0,2x)$이므로 $Z(u_2u_1')=4$.

따라서 $Z(u_1)=Z(u_1')$인데 합성의 부피 $1$과 $4$가 다르다. 곱 $Z(u_2)Z(u_1)=4$와도 일치하지 않는 경우가 있으므로 "한 단계씩의 그람 행렬식을 곱한다"는 직관은 차원이 커질 때 성립하지 않는다. 원문은 이를 문제 90.5.2에서 활용한다.

**문제 90.1.5.** $4\mid a$일 때 23장의 두 리프트, 곧 $\mathrm U(1)\to\mathrm U(1)$(스칼라 $c_a/4$)과 $\mathrm U(1)\to\mathrm U(2)$(노름 제곱이 $\lambda_a:=\frac1{128}\sum_j\binom ajc_j^2c_{a-j}^2$ 배)의 합성은 차수 $a$에서 부피 $\lambda_ac_a^2/16$이고 이는 두 부피의 곱이다. 부피 $(c_a/4)^2=c_a^2/16$이므로 곱이 $\lambda_ac_a^2/16$이다.

### 3.2. 리프트 하나 (90.2절)

단일 리프트 $\hat u_{\xi,j}$와 그 $H_g(W_j)$로의 제한 $u_{\xi,j}$를 생각한다. 트위스트 인자는

$$c_Q:=(\mathrm{Nm}\,Q)^{rt}\prod_{w\in Q}\prod_{v=t+1}^{t+r}(1-q_w^{-v}),\quad c_\varnothing=1$$

이다. 입력: 91.4.1에서 $\hat u^*_{\xi,j}\hat u_{\xi,j}=a_jc_{Q_\xi}\mathcal R_j(\xi;W_j)$, 92.4.1에서 $\dim H_g(W_j)=d_T$이고 $\det(\mathcal R_j(\xi;W_j)|H_g(W_j))=\det(\mathcal R_j(\xi;Y_0)|T)$.

**문제 90.2.1.** $Z(u_{\xi,j})=(a_jc_{Q_\xi})^{d_T}\det(\mathcal R_j(\xi;Y_0)|T)>0$. 문제 90.1.2를 $H_g(W_j)$에 적용하고 행렬식의 동치와 $\dim=d_T$를 쓴다. 양수임은 문제 90.1.1과 단사성에서 나온다.

### 3.3. 인수분해 (90.3절)

$m$겹 꼬임 $\vartheta$에 대해 $Z(\vartheta)=Z(\Theta_\vartheta|_T)$, $Z_j(\vartheta)=Z(u_{\vartheta^j,j})$이다. 교환 비율 $\rho_{ij}(\vartheta):=\prod_{z=1}^tR_{(\mu_j^0/\mu_i^0,z)}(\vartheta^{j-i},1)$이고 $\rho_{ij}(1)=1$이다. 정리 94.4.1(입력)의 사슬 그람 항등식은

$$\langle\Theta_\vartheta x,\Theta_\vartheta y\rangle=c(\vartheta)\,c_{Q_\vartheta}^m\,\langle x,\mathcal R_\vartheta y\rangle,\quad\mathcal R_\vartheta=\mathcal R_1(\vartheta;Y_0)\cdots\mathcal R_m(\vartheta^m;Y_0),$$

$|c(\vartheta)|=C(\mathrm{Nm}\,Q_\vartheta)^{-mrt}\prod_{i<j}\rho_{ij}(\vartheta)$이다.

**문제 90.3.1(정규화 보조정리).** 점 $1$이 있는 집합 $\Sigma$에서 $\nu>0$, $f\ge0$, $\nu(1)=f(1)=1$이고 $|c(x)|^2=C'\nu(x)^{e'}f(x)^2$이며 $c(1)\ne0$이면 $C'=|c(1)|^2$이고 $|c(x)/c(1)|=\nu(x)^{e'/2}f(x)$이다. **증명**: $x=1$에서 $|c(1)|^2=C'\cdot1\cdot1=C'$. 일반 $x$에서는 $|c(x)|^2/|c(1)|^2=\nu(x)^{e'}f(x)^2$이고 제곱근을 취하면 된다. 이 보조정리가 $C$ 같은 $\vartheta$와 무관한 상수를 "$\vartheta=1$에서 규격화해 지운다".

**문제 90.3.2.** 사슬 그람 항등식과 90.2.1에서 라리스 행렬식 $\det(\mathcal R_\vartheta|T)=\prod_j\det(\mathcal R_j(\vartheta^j;Y_0)|T)$가 $Z(\vartheta)$와 $\prod_jZ_j(\vartheta)$ 양쪽에 공통으로 나타나므로 나누면 상쇄된다. 이 상쇄가 목표 고유계의 $L$-값을 지운다. 결과:

$$\frac{Z(\vartheta)}{\prod_jZ_j(\vartheta)}\cdot\frac{\prod_jZ_j(1)}{Z(1)}=\Bigl((\mathrm{Nm}\,Q_\vartheta)^{-mrt}\prod_{i<j}\rho_{ij}(\vartheta)\Bigr)^{d_T}.$$

**정리 90.3.1.** $e_Z:=-2mrt$로 두면 모든 $m$겹 꼬임에서 $Z(\vartheta)>0$, $Z_j(\vartheta)>0$이고

$$\frac{Z(\vartheta)}{Z(1)}=\Bigl((\mathrm{Nm}\,Q_\vartheta)^{e_Z/2}\prod_{1\le i<j\le m}\rho_{ij}(\vartheta)\Bigr)^{d_T}\prod_{j=1}^m\frac{Z_j(\vartheta)}{Z_j(1)}.$$

문제 90.3.2를 재배열하면 곧바로 나온다. 의미: 사슬 전체의 부피 비는 "각 단일 리프트의 부피 비의 곱"에 "교환에서 오는 보정 인자"와 노름 거듭제곱을 곱한 것이다.

### 3.4. 보조 형식과 작은 비율 (90.4절)

보조 형식은 $T$를 완성하는 데 쓰인다(89장). **돌림 비율**은 $\rho'_{ij}(\vartheta):=\prod_{z=1}^tR_{(\mu^0_{i+1}\mu^0_{j+1},z)}(\vartheta^{j+1},1)$이다. 정리 95.4.1(입력)이 $|\gamma(\vartheta)|=(\mathrm{Nm}\,Q_\vartheta)^{e_\gamma/2}\prod_{0\le i,j<m}\rho'_{ij}(\vartheta)$인 $\gamma$를 준다.

**문제 90.4.1.** 꼬임 가족 $\theta=(\theta_\iota)$에서 각 비율의 역수 $R_P(\theta_\iota^n,1)^{-1}$이 공통 높이 상계 $x^{O(1)}$를 가지면, $\rho_{ij}$의 역수 곱은 $\binom m2t$개 인자를, $\rho'_{ij}$의 역수 곱은 $m^2t$개 인자를 가지며 높이는 각각 $x^{O(1)}=o(b)$ 이하이다. 이유: 높이는 곱에서 더해지고(문제 5.3.2) $m^2t=x^{O(1)}$이므로 인자 수에 비례해도 여전히 $x^{O(1)}$이다. **문제 90.4.2**: $\ell\nmid\mathrm{Nm}\,Q_{\theta_\iota}$이면 $(\mathrm{Nm}\,Q_{\theta_\iota})^{-e/2}$의 높이는 0 이하이므로 이 노름 인자를 곱해도 위 두 높이 상계가 보존된다.

**정리 90.4.1(작은 비율).** 작은 비율을 가진 꼬임 가족 $\theta$(정의 102.1.2)에서 임의의 정수 $e$에 대해 $\iota\mapsto\bigl((\mathrm{Nm}\,Q_{\theta_\iota})^{e/2}\prod_{1\le i<j\le m}\rho_{ij}(\theta_\iota)\bigr)^{-1}$과 $\iota\mapsto\bigl((\mathrm{Nm}\,Q_{\theta_\iota})^{e/2}\prod_{0\le i,j<m}\rho'_{ij}(\theta_\iota)\bigr)^{-1}$의 높이는 $x^{O(1)}=o(b)$ 이하이다.

원문의 용도 설명: 돌림 한계는 소거 스칼라를, 교환 한계는 사슬 보정을 제어한다(정리 C의 문제 89.2.3, 89.2.4).

## 4. 직관과 비유

여러 단의 확대 복사기를 거친 사진의 최종 확대율을 알고 싶다. 각 복사기 단독의 확대율을 곱하면 되지만, 복사기들이 서로 다른 크기의 종이 사이를 오가면(차원이 변하면) 단순 곱이 틀릴 수 있다(문제 90.1.4). 그러나 각 단계에 공통으로 붙은 "라리스 인자"를 상쇄하고 나면 남은 보정은 단계들 사이의 "교환 비용"과 노름 거듭제곱뿐이어서, 사슬 전체의 확대율이 단계별 확대율의 곱에 정확히 계산 가능한 보정을 곱한 것이 된다.

## 5. 증명 전체에서의 위치

- 정리 90.3.1은 8장, 23장, 89장(문제 89.3.1)과 개요에서 쓰이고, 정리 90.4.1은 89장, 95장과 개요에서 쓰인다(원문 "Used in").
- 문제 90.3.2는 91, 93, 94장에서도 쓰인다. 입력의 출처는 91장(리프트 그람, 정리 91.4.1), 92장(대응 다중도, 따름정리 92.4.1), 94장(사슬 그람, 정리 94.4.1), 95장(정리 95.4.1)이다.
- 정리 C([제89장](ch089-theorem-c.md))가 이 장의 두 정리를 직접 사용한다.

## 6. 믿고 쓰는 것

본문에서 "주어진 것으로 사용"하는 입력: 한 리프트의 그람 항등식(정리 91.4.1), 라리스 연산자의 존재(정의 91.3.2), 라리스 연산자의 행렬식 일치(따름정리 92.4.1), 사슬의 그람 항등식(정리 94.4.1), 보조 형식의 존재(정리 95.4.1), 단일 리프트와 하부 사슬의 단사성, 부분 헤케 값의 0이 아님(93.2절). 원문은 Liu [Liu, Prop. 44.1]의 계산을 따랐다고 밝힌다.

## 7. 여담

- 문제 90.5.2는 "사슬 $\Theta_\vartheta|_T$를 리프트들의 합성으로 보고, 90.1.4를 써서 왜 사슬의 각 단계의 그람 행렬식이 곱해지지 않을 수 있는지 설명하라. 두 그람 항등식 중 어떤 스칼라가 규격화 후 $(\mathrm{Nm}\,Q_\vartheta)^{-mrt}\prod_{i<j}\rho_{ij}(\vartheta)$를 만들며 어떤 인자가 상쇄되는가?"를 묻는다.
- 정리 90.4.1의 "작은 비율"은 [제89장](ch089-theorem-c.md)의 (d)와 같은 문장이므로 두 장을 함께 읽으면 흐름이 이어진다.[^1]

[^1]: 부록: 문제 90.1.1은 고등학교에서 배우는 "그람 행렬의 행렬식은 항상 0 이상이고 일차종속이면 0"이라는 사실의 복소수 판이다.
