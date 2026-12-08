# 제17장. 높이 2 형식군 위의 짝짓기

> 상위 문서: [GRH 워크북 해설](../README.md) · 제3부 비분해 소수에서의 나누어떨어짐
> 이전 장: [제16장. 등방 평면](ch016-the-isotropic-plane.md) · 다음 장: [제18장. 트리 위 헤케 작용소의 비퇴화성](ch018-hecke-nondegeneracy-on-the-tree.md)

| 원제 | Pairings on a formal group of height two |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T013700--pairings-on-a-formal-group-of-height-two__workbook.html) |
| 체감 난이도 | ★★★★★ (대학원 수준의 $p$진 해석) |
| 증명에서의 역할 | 제16장의 "$p\equiv3\pmod8$일 때만 되는 논증"을, $p$에서의 국소 구조만으로 모든 비분해 소수에 되도록 일반화하고, 소행렬식 곱의 제트(jet)에 대한 나누어떨어짐 하한(정리 17.5.1)을 서술한다. |

## 1. 개요

[제16장](ch016-the-isotropic-plane.md)은 $\mathbb{Z}[\zeta]$의 전역 원소 $a$가 있어야 했고, 그것이 있는 $p\equiv3\pmod8$에서만 작동했다. 이 장은 묻는다: $p$ 한 곳에서 보이는 구조만으로, $\alpha$번 미분한 뒤 $p^{\alpha p/(p^2-1)}$ 정도($=p^{\sum_{i\text{ 홀수}}\alpha/p^i}$) 나누어떨어지게 만드는 것은 무엇인가? 답은 높이 2 형식군의 매개변수 $x,y$에 대한 **짝짓기**(pairing) $\beta(x,y)$를 쓰는 $\exp(-\beta(x,y))\,U(x,y)$ 꼴의 급수이다. 원문은 17.1~17.4절에서 변수가 둘인 가장 단순한 경우의 두 국소 부등식을 증명하고, 17.5절에서는 증명 전체가 쓰는 "정규형"으로 옮겨 놓은 뒤 소행렬식 곱의 제트 평가(정리 17.5.1)를 Lean 형식화에서 가져와 **서술**한다. 정리 17.5.1은 이후 장(78, 80장 등)에서 증명 본체의 나누어떨어짐 입력으로 쓰인다.

## 2. 배경 지식

### 2.1. 높이 2 형식군의 모형

[제13장](ch013-complex-multiplication-and-inert-reduction.md)의 루빈–테이트 모형 로그가 여기서는 $\operatorname{lg}(X)=\sum_{j\ge0}X^{p^{2j}}/p^j$이다. 분모가 $p,p^2,\dots$로 점점 커지고 지수는 $p^2$배씩 커진다. 원문은 이것이 제13장의 $\ell_p$와 같다고 적는다.

### 2.2. 계산 도구

- **드워크 보조정리**: 무상수항 급수 $\Psi$에 대해 $\exp\Psi$가 정수 계수일 필요충분조건은 $\Psi^\phi-p\Psi\in p\,\mathcal{O}[[X]]$ ($\phi$는 프로베니우스 비틂).
- **하제빙클 함수방정식 보조정리**: 로그가 어떤 합동 조건을 만족하면 형식군과 그 자기준동형의 계수가 정수가 된다.
- 기호 $f\simeq g$: $f-g$에 상수항이 없고 $\exp(f-g)$가 정수 계수라는 뜻("정수 지수만큼 같다").

## 3. 상세

### 3.1. 높이 2의 형식 모듈 (원문 17.1절)

$F(X,Y)=\operatorname{lg}^{-1}(\operatorname{lg}X+\operatorname{lg}Y)$, $[\alpha](X)=\operatorname{lg}^{-1}(\alpha\operatorname{lg}X)$로 두면 $F$는 $\mathbb{Z}_p$ 위, $[\alpha]$는 $\mathcal{O}=\mathbb{Z}_{p^2}$ 위의 급수이고 형식 $\mathcal{O}$-모듈이다(문제 17.1.1). $[p](X)\equiv X^{p^2}\pmod p$이므로 높이는 2이다(문제 17.1.2). $p\equiv3\pmod4$이면 곡선 $y^2=x^3-x$의 형식군은 $\mathbb{Z}_{p^4}$ 위에서 $F$와 동형이다(문제 17.1.3).

### 3.2. 짝짓기와 정규형 (원문 17.2절)

**짝짓기**는 급수 $\beta(X,Y)$로서 (i) 모든 단항식이 두 변수를 포함하고, (ii) 각 변수에 대해 $\simeq$ 의미로 가법적이며, (iii) 프로베니우스에 반선형: $\beta(\zeta X,Y)\simeq\beta(X,\zeta^pY)$ ($\zeta^{p^2-1}=1$)이다. 자연스러운 후보 $\operatorname{lg}(X)\operatorname{lg}(Y)$는 (iii)을 어겨서 짝짓기가 아니다(문제 17.2.3). 대신 홀수 이동 단항식만 쓰는

$$A(X,Y)=\sum_{0\le i\le j}\frac{X^{p^{2i}}Y^{p^{2j+1}}}{p^{\,i+j+1}},\qquad Q_{c,c'}=cA(X,Y)-c'A(Y,X)$$

를 쓰고, 정리 17.2.1은 모든 $c\in\mathcal{O}$에 대해 $Q_{c,\sigma c}$가 짝짓기이며 $c$가 $\simeq$ 동치류에서 유일하게 정해지고 $c\equiv p\cdot[XY^p]\beta\pmod p$라고 말한다. 증명은 문제 17.2.5~17.2.10의 긴 합동식 계산이므로 이 해설에서는 구조만 소개한다.

### 3.3. 홀수 이동과 크레딧 (원문 17.3절)

$\varpi_p^{p^2-1}=p$인 $\varpi_p$를 잡으면 $v(\varpi_p)=\rho=\frac1{p^2-1}$이고 $\gamma_p=\frac p{p^2-1}$이다.

**직접 확인 (원문 문제 17.3.1의 첫 부분).** 등비급수로
$$\sum_{e\ge0}p^{-(2e+1)}=\frac{1/p}{1-1/p^2}=\frac{p}{p^2-1}=\gamma_p,$$
그리고 $\gamma_p+\rho=\frac{p+1}{p^2-1}=\frac1{p-1}$. 이 $\gamma_pn=\sum_{i\text{ 홀수}}n/p^i$가 $n$번 미분했을 때 얻는 **크레딧**이다. 원문은 $v(n!)-\rho n\le E_p(n)\le\gamma_pn$도 보인다.

정리 17.3.1: $\beta\simeq Q_{c,\sigma c}$ ($c\in\mathcal{O}$), $U\in\mathcal{O}[[x,y]]$, $\Theta=\exp(-\beta)U$이면 $\Theta(\varpi_px,\varpi_py)\in\mathcal{C}(h)$, $h=\sigma(c)x^py-cxy^p$. 즉 $\Theta$의 분모는 가장 낮은 차수의 혼합 다항식 $h$의 거듭제곱 $p^{-k}h^k$ 꼴로 통제된다.

### 3.4. 두 국소 평가 (원문 17.4절)

$x$를 "위(top)", $y$를 "파트너"라 부른다. 정리 17.4.1은 모든 $a,w\ge0$에 대해

- (A) $v\big((\partial_x^a\partial_y^w\Theta)(0)\big)\ge v(a!)+v(w!)-\rho(a+w)-\min\big(w,\lfloor a/p\rfloor+\lfloor w/p\rfloor\big)$,
- (B) $v\big(p^w(D_x^aD_y^w\Theta)(0)\big)\ge v(a!)+v(w!)-\rho(a+w)$

이라고 한다. 원문은 둘 다 $\gamma_pa-w-(s_p(a)+s_p(w))/(p-1)$ 이상이라고 해석한다. "위쪽은 크레딧 $\gamma_pa$를 받고, 파트너는 미분 하나당 $p$ 하나를 낸다." (B)에서 그 지불은 파트너 위의 $[p]$ 작용이 만드는 인자 $p^w$이다. 이 부등식들은 제16장처럼 CM 원소를 쓰지 않고 $\beta\simeq Q_{c,\sigma c}$, $U$의 정수성, 형식 $\mathcal{O}$-모듈 $F$만 쓴다.

**직접 확인 (원문 문제 17.4.4의 수치 예).** $p=3$, $w=1$, $e=1$이면 $a=p^{2e+1}w=27$이고 값은 $27!\,\sigma(c)/9$이다. 르장드르: $v_3(27!)=9+3+1=13$, $9=3^2$이므로 $13-2=11$, 원문의 "valuation 11"과 일치한다. 일반식은 $v(a!)-(e+1)w$이고 홀수 층 $1,3,\dots,2e+1$ 각각에서 $w$만큼 손실이 난다는 것이 제16장 정리 16.3.1의 $(\lfloor a/p^i\rfloor-w)_+$ 형태와 닮았다.

### 3.5. 결합과 개수 (원문 17.5절)

증명 본체의 정규형에서는 변수 $z_{\tau i}$($\tau$는 무한소 자리, $i$는 지표)와 **결합**(coupling) $\Gamma_e=\sum z_{\tau i}^{p^e}z_{r_e(\tau)i}$를 쓴다. $r_e$는 파트너 규칙이다. 예: $\Phi=(\mathbb{Z}/8)^\times$, $p=3$, $r_e(\tau)=-3^e\tau$이면 $\Gamma_1=z_1^3z_5+z_5^3z_1+z_3^3z_7+z_7^3z_3$ (문제 17.5.1). 정규형은 $\Theta(\varpi z)=W(z)\exp\big(\frac{\varpi^{p+1}}p\sum_{e\in S}\sum_j\lambda_{ej}\Gamma_e^{p^j}\big)$ 꼴이다. 문제 17.5.2는 단위 $c$에 대해 파트너 좌표를 $\epsilon y$($\epsilon^{p-1}=-\sigma(c)/c$)로 바꾸면 2변수 예가 정규형이 되고, $c+\sigma(c)$가 단위인 경우에는 그냥으로는 안 된다고 한다.

**소행렬식 곱과 예상 나누어떨어짐 $\Delta(\kappa)$.** 모양(shape) $\kappa$는 각 자리 $\tau$에서 높이 $t$인 열의 개수이다. 원문은 $d$가 소수일 때 $\Delta(\kappa)$를 $c_p\sum_{e\in I_p}\sum_\tau[\dots]$ 꼴로 정의한다(구체식은 원문 참조). 높이 1인 열 $a_\tau$개와 다른 열의 합이 위쪽 크레딧이고 파트너 쪽의 열 수만큼 깎인다.

**직접 확인 (원문 문제 17.5.3).** $\chi_K(p)=-1$, 자리 두 개 $\{1,2\}$, $\kappa(1,1)=a$, $\kappa(2,1)=w$이면 $\Delta(\kappa)=\sum_{e\text{ 홀수}}\big[(a/p^e-w)_++(w/p^e-a)_+\big]$이다. $p=13$, $a=200$, $w=1$을 넣으면 $e=1$: $200/13-1=187/13$, $e=3$: $200/2197-1<0$이므로 0, 반대편 항은 모두 0. 합은 $187/13$이다(원문과 일치). 이는 제16장 정리 16.3.1에서 내림 $\lfloor\cdot\rfloor$를 뗀 연속 버전이다.

**정리 17.5.1.** (Lean 형식화에서 가져온 것) $q_0$는 $18480$의 배수, $d$는 $q_0\mid2(d+1)$, $q_0\nmid d+1$인 소수, $\Phi$는 $\mathbb{Q}(\sqrt{-d},\zeta_{q_1})$의 무한소 자리 전체이고 $p$는 $K=\mathbb{Q}(\sqrt{-d})$에서 쪼개지지 않는 소수이다. 정규형 급수 $\Theta$와 표준 채움에 대해 소행렬식 곱 $P_\mu$의 제트는

$$v\big((P_\mu(\partial)\Theta)(0)\big)\ge\Delta(\kappa)-fN^3\big(1+\log_p\max(B,1)\big),\qquad f=|\Phi|$$

를 만족한다. 이 부등식은 오차 항이 $\log$ 차수로 작다는 점이 중요하다. 원문은 열 하나짜리 모양에서는 우변이 음수라 비자명한 정보가 없음을 솔직히 지적한다. 이 정리의 증명은 이 장에 없고, 정규형 도출은 82장(정리 82.3.1, 82.4.1)과 81.1.1에서 한다고 안내한다.

### 3.6. 되돌아보기 (원문 17.6절)

문제 17.6.1은 정리 17.4.1의 재구성, 17.6.2는 $c+\sigma(c)\in p\mathcal{O}$일 때 원래 파트너 좌표로 정규형이 되는지를 묻는다.

## 4. 직관과 비유

제16장이 "두 사람이 짝을 이뤄 이자를 나눈다"면, 이 장은 그 짝짓기를 "한 소수 안에서의 국소 규칙"으로 바꾼다. 짝짓기 $\beta$는 두 변수가 서로 곱해지는 가장 낮은 단위(분모에 $p$가 붙는 항)를 정하고, 위쪽은 미분 횟수의 $\sum_{i\text{ 홀수}}p^{-i}$배만큼 크레딧을 받고, 파트너는 미분 하나당 $p$ 하나를 낸다. 은행 계좌에서 한쪽이 이자를 받으면 다른 쪽이 수수료를 내는 구조라고 보면 된다.

## 5. 증명 전체에서의 위치

정리 17.5.1은 원문 표기에 따라 제16장, 78장(문제 78.3.2), 80장(문제 80.2.1)에서 쓰이며, 증명 본체의 정리 C(그람 행렬식 하한)의 "나누어떨어짐" 부분의 핵심 입력이다. 정리 17.4.1의 변형은 78장(문제 78.1.9, 78.1.10, 78.4.1)에서 쓰인다. 이 장은 정리 13.3.1과 15.4.1, 16.3.1에 의존한다.

## 6. 믿고 쓰는 것

- **정리 17.5.1**: "read from the Lean code"로 가져온 것이며 이 장에서 증명되지 않는다(원문이 Lean 형식화에서 가져온 부등식이라고 밝힘).
- 하제빙클 함수방정식 보조정리, 드워크 보조정리(인용).
- 슈어 모듈과 표준 채움의 기저성(원문이 사실로 서술).
- 82장의 정규형 존재 정리(참조만).

## 7. 여담

- 원문 표기상 같은 문자 $\kappa,\iota,N,r,\Delta$ 등이 책의 다른 곳에서는 다른 뜻으로 쓰인다고 17.2절 처음에 따로 경고한다. 문자 부족은 수학 문서의 고질병이다.
- Lean 형식화에서는 `New.coupling`, `New.HasNormalForm`, `New.predictedDivisibility` 등의 이름으로 대응한다(원문 기재).
