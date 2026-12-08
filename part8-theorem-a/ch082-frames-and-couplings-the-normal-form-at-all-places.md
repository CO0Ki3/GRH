# 제82장. 프레임과 결합: 모든 자리에서의 정규형

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제81장. 비분해 소수에서 세타 도함수의 표준형](ch081-the-normal-form-of-theta-derivatives-at-a-non-split-prime.md) · 다음 장: [제83장. 예외 소수: 만점 표시](ch083-exceptional-primes-a-full-mark.md)

| 원제 | Frames and couplings: the normal form at all places |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T080600--frames-and-couplings-the-normal-form-at-all-places__workbook.html) |
| 체감 난이도 | ★★★★☆ (대수 계산은 고등학생도 따라갈 수 있으나 설정은 대학원 수준) |
| 증명에서의 역할 | 81장의 "곡선 하나"의 정규형을 모든 무한 자리 $\tau\in\Phi$에 걸쳐 확장하고, 표준 자료의 제트 급수가 정규형을 가진다(정리 82.4.1)와 정수적이다(정리 82.4.2)를 증명한다 |

## 1. 개요

81장은 곡선 하나의 세타 함수가 $\widetilde W\exp(c_\varpi\mathcal E)$ 꼴이고 $\mathcal E$가 $\bmod\ \pi_p$로 $(z^{p^e}z)^{p^j}$들의 합이라는 것을 보였다. 그런데 실제 증명에서 세타 함수는 CM체 $E=K(\zeta_{q_1})$의 모든 무한 자리 $\tau$에 변수 $z_{\tau,a}$를 가진다. 이 장은 변수들을 **프레임**(frame, "항등 분해")이라는 선형 형식 가족으로 섞어서, 지수부가 **결합**(coupling) $\Gamma_e=\sum_{\tau,a}z_{\tau,a}^{p^e}z_{[-p^e]\tau,a}$ 꼴, 즉 "자리 $\tau$의 $p^e$제곱 변수 × 짝 자리 $[-p^e]\tau$의 변수"의 합으로 정리된다는 것을 보인다. 이 짝짓기가 전체 증명에서 "n개의 도함수가 $\tau$에서 하나의 도함수가 파트너에서 결합된다"는 나누어떨어짐 구조를 만든다. 결론은 80장의 입력 (IV)(정규형)와 (I)(정수성)이다.

## 2. 배경 지식

### 2.1. 자리와 파트너

$E=K(\zeta_{q_1})$의 $K$ 위 무한 자리(임베딩) 집합을 $\Phi$라 하고, $(\mathbb Z/q_1)^\times$로 라벨을 붙인다. 개요 문서의 설명대로 $p$가 불활성이고 $e$가 홀수일 때, 자리 $\tau$의 **파트너**(partner)는 $[-p^e]\tau$이다. 프로베니우스가 "복소켤레 × $[-p]$"라서 마이너스 부호가 나온다.

### 2.2. 프레임이란

고등학생 눈높이로는 "직교 행렬의 일반화"이다. 열벡터들이 서로 직교하고 길이가 1이면 $AA^*=I$이다. 이 장의 **항등 분해**(resolution of the identity)는 벡터 $w_i$와 배수 $c_i$로 이루어지고

$$\sum_i c_i\,\tau(w_{i,a})\overline{\sigma(w_{i,b})}=[\tau=\sigma]\,[a=b]$$

를 만족한다. 우변은 "$\tau=\sigma$이고 $a=b$일 때만 1"이라는 크로네커 델타이다. 연관된 선형 형식은 $\mu_i(z)=\sum_{\tau,a}\eta(\overline{\tau(w_{i,a})})z_{\tau,a}$이다.

### 2.3. 합동 모듈로 $\pi_p$

$\pi_p=p$(불활성) 또는 $\pi_d=\eta(\sqrt{-d})$(분기, $p=d$)이다. $\mathbb F_p$-계수에서 $(a+b)^p=a^p+b^p$이므로 프로베니우스 거듭제곱이 선형이다.

## 3. 상세

### 3.1. 모델 프레임 (82.1절)

$E_0=\mathbb Q(\sqrt{-7},\mathrm i)$를 모형으로 삼는다. $\mathbb Q(\sqrt{-7})$ 위 두 임베딩이 $\mathrm i\mapsto \mathrm i$와 $\mathrm i\mapsto-\mathrm i$이다. $n=1$, $w_1=1/2$, $w_2=\mathrm i/2$, $c_1=c_2=2$, 변수 $z_1,z_2$를 잡는다.

**문제 82.1.1 (직접 계산).** $A=\tfrac12\begin{pmatrix}1&\mathrm i\\1&-\mathrm i\end{pmatrix}$일 때 $2AA^*=I_2$이다. $M=\begin{pmatrix}1&\mathrm i\\1&-\mathrm i\end{pmatrix}$, $M^*=\begin{pmatrix}1&1\\-\mathrm i&\mathrm i\end{pmatrix}$이라 하면

$$MM^*=\begin{pmatrix}1+\mathrm i(-\mathrm i)&1+\mathrm i\cdot\mathrm i\\1+(-\mathrm i)(-\mathrm i)&1+(-\mathrm i)\mathrm i\end{pmatrix}=\begin{pmatrix}2&0\\0&2\end{pmatrix}.$$

$A=M/2$이므로 $AA^*=\tfrac14\cdot2I=\tfrac12I$이고 $2AA^*=I_2$이다. 그래서 배수 $2,2$를 가진 두 벡터는 항등 분해를 이루고, 모든 홀수 소수 위에서 정수적이다. 형식은 $\mu_1=(z_1+z_2)/2$, $\mu_2=\mathrm i(z_2-z_1)/2$이다.

**문제 82.1.2 ($p=5$, $\mathbb Q(\sqrt{-7})$에서 불활성).** $[-5]$가 두 자리를 교환하고 $2(\mu_1^6+\mu_2^6)\equiv z_1^5z_2+z_2^5z_1\pmod 5$이다. 계산: $\mu_2^6=\mathrm i^6(z_2-z_1)^6/64=-(z_1-z_2)^6/64$이므로

$$2(\mu_1^6+\mu_2^6)=\frac{(z_1+z_2)^6-(z_1-z_2)^6}{32}=\frac{12z_1^5z_2+40z_1^3z_2^3+12z_1z_2^5}{32}=\frac{6z_1^5z_2+20z_1^3z_2^3+6z_1z_2^5}{16}.$$

모듈로 5에서 $6\equiv1$, $20\equiv0$, $16\equiv1$이므로 $z_1^5z_2+z_1z_2^5$가 된다. 이것이 결합 $\Gamma_1=z_1^5z_2+z_2^5z_1$의 가장 작은 예이다.

**문제 82.1.3 ($p=7$, 분기).** $[-1]$이 두 자리를 교환하고 $2(\mu_1^2+\mu_2^2)=2z_1z_2$이다. $\mu_1^2+\mu_2^2=\tfrac14\bigl[(z_1+z_2)^2-(z_2-z_1)^2\bigr]=z_1z_2$이므로 곱하기 2를 하면 맞다.

### 3.2. 두 자리의 세타 곱 (82.2절)

곡선 $y_W^2+xy_W=x^3-x^2-2x-1$은 $\mathbb Q(\sqrt{-7})$의 정수환으로 CM을 가지며(참고 문헌 [ATAEC]), $t=(2,-1)$이 위수 2인 점이다. $\wp(t)=7/4$, $g_2=35/4$이므로 $\wp_0''=6\wp_0^2+21\wp_0+14$이다. $\mathrm{th}_0=\exp(-g_0)$, $g_0''=2+\wp_0$로 두고 $\mathrm{Th}(z_1,z_2)=\mathrm{th}_0(\mu_1)^2\mathrm{th}_0(\mu_2)^2$를 정의한다.

**문제 82.2.1**: 4차까지 $\mathrm{Th}=1-2z_1z_2+\tfrac98z_1^2z_2^2-\tfrac7{48}(z_1^4+z_2^4)$이며, $[z_1^5z_2]\mathrm{Th}=[z_1z_2^5]\mathrm{Th}=133/960$이 6차 계수 중 5에서 음의 값매김을 가지는 유일한 것이다($960=2^6\cdot3\cdot5$이므로 분모에 5가 한 번 있다). 이 계산은 기계적 전개이며 원문 힌트대로 $g_0$를 6차까지 구한 뒤 로그를 전개하면 된다. 이 장의 이론이 예고한 대로, 5에서 나누어떨어지지 않는(분모가 5인) 항이 정확히 $z_1^5z_2+z_2^5z_1$의 모양이라는 점이 눈에 띈다.

### 3.3. 거듭제곱에서 결합으로 (82.3절)

$p$가 비분해이면 $q_1$을 나누는 모든 소수가 $K$에서 분해되므로 $p\nmid q_1$이다. $e\in I_p^\circ$에 대해 $\tau_e:=[-p^e]\tau$, $\Gamma_e:=\sum_{\tau,a}z_{\tau,a}^{p^e}z_{\tau_e,a}$로 둔다.

- **문제 82.3.1**: $p$ 위에서 정수적인 $b\in E$에 대해 $\eta(\overline{\tau(b)})^{p^e}\equiv\eta(\tau_e(b))\pmod{\pi_p}$. 프로베니우스가 복소켤레와 $[-p]$의 곱임을 쓴 것이다.
- **문제 82.3.2**: $p$ 위에서 정수적인 항등 분해에 대해
$$\sum_ic_i\,\eta(\tau_e(w_{i,a}))\mu_i(z)=z_{\tau_e,a},\qquad \sum_ic_i(\mu_i^{p^e+1})^{p^j}\equiv\Gamma_e^{p^j}\pmod{\pi_p}.$$
항등 분해의 정의식을 $z$와 축약한 것이고, $\bmod\ \pi_p$에서 $p=0$, $c_i^{p^j}=c_i$를 쓴다. $p=d$이면 $e=0$에서 2차 결합 $\Gamma_0=\sum z_{\tau,a}z_{[-1]\tau,a}$가 나온다.
- **문제 82.3.3**: 정수적 항등 분해에 대해 $\sum_ic_i\mathcal E(\mu_i(z))\equiv\sum_{e,j}\lambda_{ej}\Gamma_e^{p^j}\pmod{\pi_p}$. 양변에 $c_\varpi$를 곱한 차는 정수적인 지수함수를 준다.
- **문제 82.3.4**: $F=(\prod_i\mathrm{th}(\mu_i(z))^{c_i})H$이면 $F(\varpi z)\exp(-c_\varpi\sum_ic_i\mathcal E(\mu_i(z)))$가 정수적이다.

**정리 82.3.1(세타 곱)**: $\operatorname{val}\varpi=1/(p-1)-\gamma_p$인 $\varpi$와 정수 배열 $\lambda$($\lambda_{e0}$는 불활성 $p$에서 모든 홀수 $e$에 대해 단위)가 있어, 모든 $n\ge0$, $E^n$ 위의 정수적 항등 분해와 모든 $H$에 대해 $(\prod_i\mathrm{th}(\mu_i)^{c_i})H$가 $(I_p^\circ,([-p^e]\cdot)_e,\varpi,\lambda)$에 대한 정규형을 가진다(17장에서 쓰임).

### 3.4. 표준 자료의 제트 급수 (82.4절)

항등 행렬 그람 행렬을 가진 $V=E^n$에서, 분모 $\delta$인 표준 자료는 80.1.2의 정의와 같다. 원문이 [GL]과 [Mu](Mumford)에서 증명 없이 가져오는 입력은 다음이다.

**입력(표준 자료의 세타 곱)**: 분모 $0\ne\delta\in\mathcal O_K$인 표준 자료 $\varphi$의 스케일 $\bar\delta\sqrt{2\pi/\sqrt d}/\Omega_0$에서의 제트 급수는

$$\Bigl(\prod_i\mathrm{th}(\mu_i(z))^{c_i}\Bigr)^{\delta\bar\delta}H,\qquad H\in\mathcal O_{\mathbb C_p}[[y(\mu_i(z)):i]]$$

꼴이다. 증명에는 세타 함수의 푸리에 반전을 쓴다.

**문제 82.4.1**: $F$가 정규형 $(\varpi,\lambda)$를 가지고 $c'\in\mathcal O_{\mathbb C_p}$이면 $F(c'z)$는 같은 파트너·지수·$\varpi$에 계수 $(c')^{(p^e+1)p^j}\lambda_{ej}$를 가진 정규형이다(동차성: $(z^{p^e}z)^{p^j}$의 차수가 $(p^e+1)p^j$이므로 $z\to c'z$에서 $c'$의 그 거듭제곱이 나온다).

**정리 82.4.1(정규형)**: $\chi_K(p)\ne1$, 분모 1인 표준 자료 $\varphi$, $|\eta c|\le1$이면 스케일 $cc_{\mathrm{jet}}$의 제트 급수는 17.5절의 정규형을 가진다. 이것이 80장 입력 (IV)이다.

**문제 82.4.2**: 계수가 정수인 선형 형식 $\nu_i$에 대해 $\mathcal O_{\mathbb C_p}[[y(d\nu_i(z))]]$와 $\mathrm{th}(d\nu_i(z))$, $g'(d\nu_i(z))$로 생성된 환은 편미분에 닫히고 상수항이 정수적이다(81.1.4의 다변수판, 연쇄법칙 사용).

**정리 82.4.2(정수성)**: $\delta\ne0$인 표준 자료의 스케일 $\bar\delta d\,c_{\mathrm{jet}}$ 제트는 $\mathcal O_\eta$ 계수 다항식을 따라 정수적이다. 이것이 80장 입력 (I)이다.

## 4. 직관과 비유

여러 사람(자리 $\tau$)이 각자의 노래(변수 $z_{\tau,a}$)를 부르는 합창단이 있다고 하자. 프레임은 이 노래들을 직교하게 섞는 믹서이다. 믹서를 거치고 프로베니우스(모듈로 $p$의 거듭제곱)를 걸면, 잡음이 모두 상쇄되어 "$\tau$가 $p^e$번 부르면 짝 $[-p^e]\tau$가 한 번 응답한다"는 2인 이중창 $\Gamma_e$만 남는다.

## 5. 증명 전체에서의 위치

- 정리 82.4.1과 82.4.2는 [제80장](ch080-the-kernel-of-one-lift.md)의 입력 (IV)와 (I)로 쓰이며, 정리 82.3.1은 17장에서 쓰인다(원문).
- 정의 82.1.1은 문제 82.5.2에 쓰이고, 80장 정의 80.1.2의 표준 자료는 [제83장](ch083-exceptional-primes-a-full-mark.md), [제87장](ch087-the-level-prime-and-the-ramified-forms.md)에서 다시 쓰인다.

## 6. 믿고 쓰는 것

- 정리 81.1.1(한 곡선 인수분해)는 [제81장](ch081-the-normal-form-of-theta-derivatives-at-a-non-split-prime.md)에서 온다.
- 표준 자료의 제트 급수가 세타 곱이라는 "입력"은 [GL]과 Mumford 논문 [Mu]에서 가져온다.
- 원문은 Lean 형식화에서 `Parameters.exists_hasNormalForm`, `Parameters.exists_hasNormalForm_jetSeries`, `Parameters.norm_jet_jetSeries_le_one`이 정리들에 대응한다고 밝힌다.
- $\mathcal O_E=\mathcal O_K[\zeta_{q_1}]$는 $K$와 $\mathbb Q(\zeta_{q_1})$의 판별식이 서로소라는 사실에서 나온다(Neukirch [Ne], 명제 I.2.11).

## 7. 여담

- 82.5절은 되돌아보기이다. 문제 82.5.2는 "만약 항등 분해 식이 $\tau=\sigma$일 때만 성립하고 $\tau\ne\sigma$에 아무 조건이 없다면, 결합 $\Gamma_e$ 말고 어떤 항이 더 나타나며 증명이 어디서 막는가?"를 묻는다.[^1]

[^1]: 원문 힌트는 "프레임 형식의 프로베니우스 거듭제곱을 전개해서 프로베니우스 파트너와 다른 임베딩을 짝짓는 계수를 살펴보라"이다. 직교 조건($\tau\ne\sigma$이면 0)이 바로 그런 엉뚱한 짝을 지워 준다는 취지로 읽힌다.
