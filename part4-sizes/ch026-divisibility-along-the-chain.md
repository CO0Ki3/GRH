# 제26장. 체인을 따른 나누어떨어짐

> 상위 문서: [GRH 워크북 해설](../README.md) · 제4부 크기·주기·개수
> 이전 장: [제25장. 분해되는 자리에서의 헤케 전달](ch025-hecke-transfer-at-a-split-place.md) · 다음 장: [제27장. 분모와 스티켈베르거 원소](../part5-congruences/ch027-denominators-and-sha.md)

| 원제 | Divisibility along the chain |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T016700--divisibility-along-the-chain__workbook.html) |
| 체감 난이도 | ★★★★☆ (대칭함수와 $p$진 부치는 따라올 수 있고, 체인 부분은 형식적이다) |
| 증명에서의 역할 | 체인의 시작에서 얻은 "부분 격자 위의 이득"이 합성 리프트 전체의 이득이 됨을 보인다 (정리 26.4.1). 일부 비분해 소수에서 생기는 충돌 문제를 푸는 도구이다 |

## 1. 개요

[제8장](../part2-method/ch008-the-chain-and-the-square-root.md)은 체인의 각 단계에서 전체 격자에 대해 성립하는 나누어떨어짐 지수를 더했다. 그런데 [제18장](../part3-divisibility/ch018-hecke-nondegeneracy-on-the-tree.md)의 국소 모형은 **한 격자 한 곳**에서 헥케 연산자 값의 여장(colength)을 잰다. 체인 시작에서 부분 격자 위의 이득이 어떻게 합성 리프트 전체의 이득이 되는가? 이 장이 그 답이다.

방법은 제25장의 이동 법칙이다. 소스의 헥케 연산자를 체인을 따라 이동시키면 **완전대칭다항식 $h_l$**이 부호를 달고 나타나고, 그것들의 부치(valuation)가 이득의 한계에 들어간다. 결론이 정리 26.4.1이다.

$$\operatorname{ord}(\mathcal{K}_mY^mF)\ge\sum_{j=1}^m\max\bigl(\gamma_j(0),\,A+\delta_j\bigr).$$

원문은 이를 증명의 다음 위치에 쓴다고 한다. 어떤 비분해 소수에서는 나누어떨어짐 계산의 충돌이 허용 손실보다 비쌀 수 있어서, 켤레 소수 쌍마다 하나를 골라(전체 표시, full mark) 그곳의 분해 헥케 연산자들의 곱으로 충돌을 없앤다. 이 장은 하나의 헥케 연산자를 쓰는 모형을 다룬다.

## 2. 배경 지식

### 2.1. 대칭함수

수 $x_1,\dots,x_n$이 있을 때 **기본대칭다항식** $e_l(x)$는 서로 다른 $l$개를 곱해 모두 더한 것이고, **완전대칭다항식** $h_l(x)$는 중복을 허락한 $l$개 곱의 합이다. 예: $x=(a,b)$이면 $e_1=a+b$, $e_2=ab$, $h_1=a+b$, $h_2=a^2+ab+b^2$. 생성함수는

$$E_x(X)=\prod(1+x_iX)=\sum e_lX^l,\qquad H_x(X)=\prod(1-x_iX)^{-1}=\sum h_lX^l.$$

### 2.2. $p$진 부치

$p$진 수 $a$의 **부치**(valuation) $v(a)$는 $a$가 $p$로 몇 번 나뉘는지이다($v(p)=1$, $v(0)=\infty$). 부치가 크다 = $p$로 많이 나누어떨어진다. 증명 전체의 "나누어떨어짐"을 재는 눈금이다. 합의 부치는 각 항의 부치의 최솟값 이상이다(비아르키메데스 부등식).

### 2.3. 이득

체인 속 사상 $\phi$의 **이득**(gain)은 격자 기저를 보냈을 때 좌표의 최소 부치이다. $\mathbb{Q}_p$에서 이는 $\phi(\mathrm{Int}_i)\subseteq p^n\mathrm{Int}_j$인 최대 정수 $n$이다. 곱의 이득은 이득의 합 이상이다(문제 26.4.1).

## 3. 상세

### 3.1. 대칭함수의 기본 성질 (26.1절)

**(원문 문제 26.1.1)** $E_x(X)H_x(-X)=1$, 곧 $r\ge1$에서 $\sum_{l=0}^r(-1)^le_{r-l}(x)h_l(x)=0$이다. 두 곱 공식이 서로 역수임을 보면 된다. $x=(a,b)$이면 $h_2=a^2+ab+b^2$이다.

**(문제 26.1.2)** 가족을 이어붙이면(concatenation) $E_{x\sqcup y}=E_xE_y$이고 $H$도 같아서 $e_r(x\sqcup y)=\sum e_l(x)e_{r-l}(y)$, $h_r$도 마찬가지이다.

**(문제 26.1.3)** 등비수열 $(1,Q,\dots,Q^t)$에서 $e_l=Q^{l(l-1)/2}\binom{t+1}{l}_Q$, $h_l=\binom{t+l}{l}_Q$. 작은 확인: $t=1$, $l=2$이면 $h_2(1,Q)=1+Q+Q^2=\binom32_Q$이고(위 $h_2$ 공식에 $a=1,b=Q$), $e_2(1,Q)=Q=Q^1\binom22_Q$이다. 이 이항계수는 [제25장](ch025-hecke-transfer-at-a-split-place.md)의 부분공간 수와 같은 것이다.

$Q=q^2$, $t=g-1$일 때 **블록**(block) $x=\beta(q^t,q^{t-2},\dots,q^{-t})$는 공비 $Q^{-1}$의 $g$개 항이다. (문제 26.1.4) $e_l(x)=\beta^lq^{-l(g-l)}\binom gl_Q$, $h_l(x)=\beta^lq^{-lt}\binom{t+l}l_Q$. 제25장의 정리 25.1.1이 정확히 이런 블록의 곱 $\prod(1+\beta q^{2l-t}U)$를 낸다고 원문이 26.3절 끝에서 확인한다.

### 3.2. 부치 계산 (26.2절)

**(문제 26.2.1)** $\binom nl_Q$는 상수항이 1인 정수 계수 다항식이다. 그래서 $v(Q)>0$이면 $v\bigl(\binom nl_Q\bigr)=0$이다. $Q\equiv0$이면 값이 상수항 1이 되어 단위원이다.

**(문제 26.2.2~26.2.3)** $a\in k^\times$, $v(Q)=v_Q>0$일 때

$$v(e_l(a,aQ,\dots,aQ^t))=l\,v(a)+v_Q\tfrac{l(l-1)}2,\qquad v(h_l(a,aQ,\dots,aQ^t))=l\,v(a).$$

블록에서는 $v(q)=\nu>0$이면 $v(h_l(x))=l(v(\beta)-t\nu)$이다. 그래서 모든 $h_l(x)$가 정수환 $\mathcal{O}$에 있을 필요충분조건은 $v(\beta)\ge t\nu$이다. 곧 $h_l$은 **음의 부치**를 가질 수 있고, 이는 나누기가 필요하다는 뜻이다. 이득이 손실로 바뀌는 지점이다.

**(문제 26.2.4) 최솟값 규칙, 그리고 충돌.** 가족 $Z$의 부치 최솟값이 $\mu$이면 $v(h_l(Z))\ge l\mu$이고 최소 부치 원소가 **하나뿐이면** 등호이다. 예 $Z=(1,1)$이면 $h_l=l+1$이고 $Z=(1,-1)$이면 $h_l=\sum_{i=0}^l(-1)^i=(1+(-1)^l)/2$이다. $h_1(1,1)=2$인데 $h_1(1,-1)=0$이므로 최솟값이 겹치는 **충돌**에서는 부치가 예측과 달라진다. $p$가 홀수이면 $v(h_l(1,1))=v(l+1)$이다.

**(문제 26.2.5)** 두 블록 $x_i=\beta_i(q,q^{-1})$를 합친 $Z$에서 $h_1(Z)=(\beta_1+\beta_2)(q+q^{-1})$이므로 $v(h_1(Z))=v(\beta_1+\beta_2)-\nu$이다. 이것이 $-\nu$를 초과하는 것은 $\beta_1\equiv-\beta_2$일 때뿐이다. 이런 충돌이 앞에서 말한 "허용 손실보다 비싼" 사례의 원형이다.

### 3.3. 헥케 연산자를 체인을 따라 옮기기 (26.3절)

설정은 문제 25.1.3과 같다. 관계 (26.3.1)은 목표 연산자를 소스 연산자로 표현한다.

$$\mathcal{E}^{(j+1)}_iK_j=K_j\sum_{l=0}^ie_l(x_{j+1})\,\mathcal{E}^{(j)}_{i-l}.$$

우리는 반대, 소스 연산자를 목표로 표현하는 것을 원한다.

**(문제 26.3.1)** $r=1$이면 $K_0\mathcal{E}^{(0)}_1=(\mathcal{E}^{(1)}_1-e_1(x_1))K_0$ 이고, 두 단계를 거치면 $\mathcal{K}_2\mathcal{E}^{(0)}_1=(\mathcal{E}^{(2)}_1-h_1(Z_2))\mathcal{K}_2$. 여기서 $e_1=h_1$이 된다는 사실로 $Z_2=x_1\sqcup x_2$의 합이 나온다. 단계별로 $\mathcal{E}_1$에서 $x_j$를 하나씩 빼는 것이다.

**(문제 26.3.2)** $r=2$이면 $K_0\mathcal{E}_2^{(0)}=(\mathcal{E}_2^{(1)}-h_1(x_1)\mathcal{E}^{(1)}_1+h_2(x_1))K_0$. 부호 교대와 $h$의 등장은 $E(X)H(-X)=1$ 때문이다.

**정리 26.3.1.** $1\le j\le m$에 대해

$$\mathcal{K}_j\,\mathcal{E}^{(0)}_r=\sum_{l=0}^r(-1)^lh_l(Z_j)\,\mathcal{E}^{(j)}_{r-l}\,\mathcal{K}_j.$$

즉 [제25장](ch025-hecke-transfer-at-a-split-place.md)의 문제 25.1.3을 처음 $j$개 사상에 적용한 결과이다. 원문은 분해 자리에서 $\mathcal{E}_i^{(j)}=q^{-i(N_j-i)}T_i^{(j)}$로 놓고, $N_{j+1}-N_j=t+1$일 때 제25장의 정리가 블록 (26.1.1)의 형태의 (26.3.1)을 준다고 적는다.

### 3.4. 부분 격자에서의 이득 (26.4절)

각 $j$에 대해 $\mathrm{Int}_j\subset F_j$는 전격 $\mathcal{O}$-격자이다. $\operatorname{ord}(w)$는 $w$의 좌표 부치의 최소이고 $\operatorname{gain}(\phi)$는 위에서 정의한 대로이다.

**(문제 26.4.1)** 기본 부등식: $\operatorname{ord}(\phi w)\ge\operatorname{ord}(w)+\operatorname{gain}(\phi)$, $\operatorname{gain}(\phi\psi)\ge\operatorname{gain}\phi+\operatorname{gain}\psi$, $\operatorname{gain}(\phi+\psi)\ge\min$, $\operatorname{gain}(c\phi)=v(c)+\operatorname{gain}(\phi)$.

단계 $j$의 이득을 $\gamma_j(i)=\operatorname{gain}(\mathcal{E}^{(j)}_iK_{j-1})$로 정의한다. $\gamma_j(0)$는 이 단계의 전체 격자 이득, $\gamma_j(r)$은 목표에서 헥케 연산자 $\mathcal{E}^{(j)}_r$를 건 후의 이득이다. $Y=c\,\mathcal{E}^{(0)}_r$가 $\mathrm{Int}_0$를 자기 안으로 보내고 $A=v(c)$이다. 그리고

$$\delta_j:=\min_{0\le l\le r}\bigl(v(h_l(Z_j))+\gamma_j(r-l)\bigr),\qquad \mathrm{Pr}_j:=\gamma_j(r)-\delta_j\ge0\ (\text{단계의 "가격"}).$$

**(문제 26.4.2)** $\operatorname{ord}(\mathcal{K}_j\mathcal{E}_r^{(0)}w)\ge\operatorname{ord}(\mathcal{K}_{j-1}w)+\delta_j$. 증명: 정리 26.3.1을 $w$에 적용하고 $\mathcal{K}_j=K_{j-1}\mathcal{K}_{j-1}$로 쓴 뒤 문제 26.4.1을 쓴다.

**(문제 26.4.3~정리 26.4.1)** 단계 집합 $S\subseteq\{1,\dots,m\}$에서 연산자 $Y$를 쓰는 단계는 $A+\delta_i$를, 쓰지 않는 단계는 $\gamma_i(0)$을 얻는다. 단계마다 더 큰 쪽을 고르면

$$\operatorname{ord}(\mathcal{K}_mY^mF)\ge\sum_{j=1}^m\max(\gamma_j(0),A+\delta_j)\qquad(F\in\mathrm{Int}_0).$$

여기서 $Y^m\mathrm{Int}_0$ 위에서 이득을 얻고, $Y$가 단사이면 이 상이 전격 부분 격자이며 [제5장](../part2-method/ch005-slope-method.md)에서 그런 부분 격자 위의 이득은 **여장만큼의 비용**이 붙는다. 문제 26.4.4는 $Y$가 단사이면 $\mathrm{length}(\mathrm{Int}_0/Y^m\mathrm{Int}_0)=m\cdot\mathrm{length}(\mathrm{Int}_0/Y\mathrm{Int}_0)$임을 말하고, 힌트는 $Y^i\mathrm{Int}_0/Y^{i+1}\mathrm{Int}_0\cong\mathrm{Int}_0/Y\mathrm{Int}_0$이다. 증명 자체는 $Y$가 단사라고 가정하지 않고 제77장 77.4절의 여장 한계를 쓴다고 원문이 밝힌다.

### 3.5. 단계별 최댓값은 과대평가한다 (26.5절)

정리 26.4.1은 $\delta_j$를 쓴다. $\delta_j$ 대신 $\gamma_j(r)$을 쓴 $\sum\max(\gamma_j(0),A+\gamma_j(r))$가 성립할까? 아니라는 반례가 두 체인으로 주어진다. $m=2,r=1,F_j=\mathbb{Q}_p^2$, $K_0=K_1=K$ 대각행렬, $Y=\mathrm{diag}(p,1)$, $\mathcal{E}^{(j)}_1=Y+h_1(Z_j)$, $A=0$.

**(문제 26.5.2)** $K=\mathrm{diag}(1,p)$, $\alpha_1=\alpha_2=p$. $\mathcal{K}_2Y^2=K^2Y^2=\mathrm{diag}(1,p^2)\mathrm{diag}(p^2,1)=\mathrm{diag}(p^2,p^2)$이므로 이득은 2이다. 한편 $\gamma_j(0)=0$, $\gamma_j(1)=1$, 가격 $\mathrm{Pr}_j=0$이고 $\delta_1=\min(\gamma_1(1),\,v(\alpha_1)+\gamma_1(0))=\min(1,1)=1$이다.

**(문제 26.5.3)** $K=\mathrm{diag}(p,1)$, $\alpha_1=p-1$, $\alpha_2=-2p$. $\mathcal{K}_2Y^2=\mathrm{diag}(p^2,1)\mathrm{diag}(p^2,1)=\mathrm{diag}(p^4,1)$이므로 이득은 **0**이다. 여기서는 $\alpha_1=p-1$이 단위원이라 $\delta_1=\min(1,0+0)=0$, 가격이 1이다.

두 체인의 $\gamma_j(i)$ 값은 같고 단계별 최댓값의 합은 둘 다 $2$이지만, 실제 이득은 2와 0이다. 곧 단계별 최댓값 합은 과대평가이고, $h_l(Z_j)$의 부치를 반영한 $\delta_j$가 필요하다. 이것이 $h_l$을 정의에 넣은 이유이다.

원문은 연습문제(뉴턴 다각형, 단위원 $u_j$가 끼는 변형)도 소개한다. 요지는 변형에서도 $Z_j$가 $Z_j'$로 바뀌지만 최소 부치 원소가 하나뿐이면 $\delta_j$가 같다는 것이고, $r=1$, $x_1=(1)$, $x_2=(-1)$, $u_1=-1$인 경우에는 달라진다는 반례이다.

### 3.6. 증명에서의 단계 (26.6절)

$x_1$을 제3.2절의 더 큰 소수 합 절단점이라 하자. $p<x_1$인 비분해 소수 $p$가 전체 표시를 필요로 하면, 정리 83.4.1([제83장](../part8-theorem-a/ch083-exceptional-primes-a-full-mark.md))이 각 리프트의 데이터에 헥케 연산자 곱 한 벌씩을 넣는다. 이는 문제 26.4.3에서 $S=\{1,\dots,m\}$로 고르는 것에 해당한다. 이 정리의 일반 형태는 제83장이고, 이 장의 나머지는 그것을 쓰지 않는다고 원문이 적는다.

### 3.7. 돌아보기 (26.7절)

26.7.1은 정리 26.4.1의 증명 재구성이고, 26.7.2는 $A+\delta_j$가 $\gamma_j(0)$을 넘는 단계가 정확히 $s$개일 때 여장 $s\cdot\mathrm{colength}(Y\mathrm{Int}_0)$의 부분 격자 위에서 하한이 성립함을 보이라는 문제이다. 이 경우 나머지 $m-s$번의 $Y$는 쓰지 않아도 된다.

## 4. 직관과 비유

체인은 $m$개의 관문을 지나는 길이다. 각 관문에서 "통행세를 크게 줄이는 쿠폰"(헥케 연산자 $Y$)을 쓰면 어떤 관문은 이득이 크고 어떤 관문은 오히려 손해를 본다. 쿠폰을 쓰는 단계의 실제 효과는 쿠폰 자체의 값뿐 아니라 앞 관문들에서 이월된 계수 $h_l$의 크기에 달려 있다. 계수들이 서로 상쇄(충돌)하면 예상보다 이득이 작아진다. 각 관문마다 더 좋은 쪽을 고르되 이월분을 정직하게 계산한 것이 정리 26.4.1이다.

## 5. 증명 전체에서의 위치

- 정리 26.4.1은 이후 [제77장](../part8-theorem-a/ch077-divisibility-of-the-composite-lift.md) 77.4절의 합성 리프트의 나누어떨어짐과 [제83장](../part8-theorem-a/ch083-exceptional-primes-a-full-mark.md)의 예외 소수 처리에 쓰인다. 이는 정리 A(짧은 형식)의 짝인 "나누어떨어짐" 쪽의 부품이다.
- 입력은 [제25장](ch025-hecke-transfer-at-a-split-place.md)의 정리 25.1.1, 문제 25.1.3, [제5장](../part2-method/ch005-slope-method.md)의 여장 비용, [제8장](../part2-method/ch008-the-chain-and-the-square-root.md) 8.6절, [제18장](../part3-divisibility/ch018-hecke-nondegeneracy-on-the-tree.md)의 손실이다.

## 6. 믿고 쓰는 것

원문은 이 장의 증명에서 특별히 외부에서 가져온 입력을 따로 표시하지 않는다. 대칭함수와 가우스 이항계수의 기본 항등식은 맥도널드(Macdonald)의 책(Mac)을 인용한다.

## 7. 여담

- 완전대칭다항식과 기본대칭다항식의 역수 관계 $E(X)H(-X)=1$은 대칭함수론의 가장 오래된 항등식 중 하나이고, 이 장에서는 "소스 연산자를 목표로 뒤집는" 단계에서 쓰인다.
