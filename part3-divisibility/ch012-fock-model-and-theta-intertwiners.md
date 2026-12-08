# 제12장. 폭 모형과 세타 교직 연산자

> 상위 문서: [GRH 워크북 해설](../README.md) · 제3부 비분해 소수에서의 나누어떨어짐
> 이전 장: [제11장. 복소 토러스, 세타 함수, 주기](ch011-elliptic-curves-for-the-proof.md) · 다음 장: [제13장. 복소 곱셈과 분해되지 않는 소수에서의 환원](ch013-complex-multiplication-and-inert-reduction.md)

| 원제 | The Fock model and theta intertwiners |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261125T009500--fock-model-and-theta-intertwiners__workbook.html) |
| 체감 난이도 | ★★★★☆ (개념은 낯설지만 계산은 가우스 합 수준) |
| 증명에서의 역할 | 한 격자의 세타 함수를 다른 격자의 세타 함수로 바꾸는 "번역 연산자의 유한합"과, 두 번 바꿨을 때 남는 1의 거듭제곱근 상수를 정리한다. |

## 1. 개요

이 장은 복소수 평면 $\mathbb{C}$ 위의 **세타 함수**(theta function)를 "격자가 바뀌면 어떻게 변하는가"의 관점에서 다룬다. 격자 $\Lambda_1$의 세타 함수에 번역 연산자를 유한 번 더해서 다른 격자 $\Lambda_2$의 세타 함수를 만드는 것이 **교직 연산자**(intertwiner)이다. 원문에 따르면 이후 장들의 정부호(definite) 세타 리프트의 핵(kernel)은 "호모모피즘(준동형) 격자의 세타 함수"로 만들어지므로, 이 장은 그 핵들을 서로 옮기고 합성하는 도구를 마련하는 단계이다. 핵심 결과는 정리 12.4.1로, 교직 연산자는 등거리 변환(isometry)이고 세 번 합성하면 직접 교직 연산자의 크기 1짜리 상수배가 된다는 것이다. 이 상수는 정규화된 이차 가우스 합이며, 소수 $p$에서는 4제곱근 단위, 지수 2에서는 원시 8제곱근 단위로 계산된다.

## 2. 배경 지식

### 2.1. 세타 함수와 격자

[제11장](ch011-elliptic-curves-for-the-proof.md)에서 야코비의 세타 함수 $\vartheta_\tau(z)=\sum_{n\in\mathbb{Z}} e^{\pi i n^2\tau+2\pi i n z}$를 다뤘다. 이 함수는 $z\mapsto z+1$에서 그대로이고, $z\mapsto z+\tau$에서는 "간단한 지수 인자"만 곱해진다. 이를 **준주기성**(quasi-periodicity)이라 부른다. 이 장은 같은 성질을 "격자 $\Lambda$가 주어지면 $\Lambda$만큼 평행이동할 때 정해진 인자가 곱해지는 정칙함수"라는 틀로 일반화한다.

### 2.2. 번역 연산자와 하이젠베르크 군

함수 $G$를 $x$만큼 옮기는 연산 $G(z)\mapsto G(z+x)$만 쓰면 모양이 깨끗하지 않으므로, 가우스형 인자를 곱해 $U_x$를 정의한다. 이렇게 하면 $U_xU_y$가 $U_{x+y}$와 **절댓값 1인 상수**만큼 다르다. 이런 상수가 붙는 곱셈 구조를 **하이젠베르크 군**(Heisenberg group)이라 한다.[^1]

### 2.3. 이차 가우스 합

홀수 소수 $p$와 $p\nmid a$에 대해

$$\sum_{t \bmod p} e^{2\pi i a t^2/p}=\left(\frac{a}{p}\right)\varepsilon_p\sqrt p,\qquad \varepsilon_p=\begin{cases}1&p\equiv1\pmod4\\ i&p\equiv3\pmod4\end{cases}$$

이다(원문 선행 지식에 명시). 이 장의 상수 $\mu$가 바로 이 합을 $\sqrt p$로 나눈 것이다.

## 3. 상세

### 3.1. 폭(Fock) 모형 (원문 12.1절)

$V=\mathbb{C}$에서 $H(z,w)=z\bar w$, $E=\operatorname{Im}H$로 두면 $E(x+iy,\,x'+iy')=yx'-xy'$이고 이는 **심플렉틱 형식**이다. 번역 연산자는

$$(U_xG)(z)=G(z+x)\,e^{-\pi H(z,x)-\frac{\pi}{2}H(x,x)}$$

이다. **폭 공간**(Fock space) $\mathcal{F}$는 $\|G\|^2=\int_{\mathbb{C}}|G(z)|^2e^{-\pi|z|^2}\,dA(z)<\infty$인 정함수들의 공간이다. 원문 문제 12.1.1은 각 $U_x$가 유니터리이고 $U_xU_y=e^{-\pi iE(x,y)}U_{x+y}$임을 말한다.

**직접 계산: 단항식의 크기 (원문 문제 12.1.2).** $\|z^n\|^2=n!/\pi^n$임을 보이자. 극좌표 $z=re^{i\theta}$에서 $dA=r\,dr\,d\theta$이므로

$$\|z^n\|^2=\int_0^{2\pi}\!\!\int_0^\infty r^{2n}e^{-\pi r^2}\,r\,dr\,d\theta=2\pi\int_0^\infty r^{2n+1}e^{-\pi r^2}\,dr .$$

$u=\pi r^2$로 치환하면 $r\,dr=du/(2\pi)$, $r^{2n}=(u/\pi)^n$이므로

$$=2\pi\cdot\frac{1}{2\pi}\int_0^\infty\Big(\frac u\pi\Big)^ne^{-u}du=\frac{1}{\pi^n}\int_0^\infty u^ne^{-u}du=\frac{n!}{\pi^n}.$$

서로 다른 $z^n,z^m$의 내적에는 $\int_0^{2\pi}e^{i(n-m)\theta}d\theta=0$이 곱해지므로 직교한다. 고등학교 수준의 치환적분과 $\int_0^\infty u^ne^{-u}du=n!$만 쓴 것이다.

원문은 이 하이젠베르크 표현이 기약이며, 스톤–폰 노이만 정리에 의해 (중심의 작용이 정해지면) 그런 표현은 사실상 이것 하나뿐이라고 소개한다. 이 정리는 증명 없이 인용된다.

**자기쌍대 격자와 반지표.** 격자 $\Lambda\subset\mathbb{C}$가 **자기쌍대**(self-dual)라 함은 $E(\Lambda,\Lambda)\subset\mathbb{Z}$이고 $\mathbb{C}/\Lambda$의 넓이가 1이라는 뜻이다. **반지표**(semicharacter) $\alpha:\Lambda\to\{\pm1\}$는

$$\alpha(\lambda+\mu)=\alpha(\lambda)\alpha(\mu)(-1)^{E(\lambda,\mu)}$$

를 만족하는 함수이다. 이때 $\mathcal{T}(\Lambda,\alpha)$를 $\alpha(\lambda)U_\lambda G=G$인 정함수 $G$들의 공간, 곧 $G(z+\lambda)=\alpha(\lambda)e^{\pi z\bar\lambda+\frac\pi2|\lambda|^2}G(z)$를 만족하는 함수들의 공간으로 정의한다. 이것이 고전적인 세타 함수이다. $\mathbb{Z}[i]$의 반지표는 $(-1)^{mn+am+bn}$ 네 개이고 그중 $v\mapsto iv$에 불변인 것은 $\alpha_0(m+ni)=(-1)^{mn}$ 등 둘뿐이다(문제 12.1.3). 문제 12.1.5는 $\mathcal{T}(\Lambda,\alpha)\cap\mathcal{F}=0$, 즉 세타 함수는 폭 공간에 들어가지 않는다고 말한다. 그래서 $\mathbb{C}/\Lambda$ 위 적분으로 새 노름 $\|G\|_\Lambda$를 쓴다.

### 3.2. $\mathbb{Z}[i]$의 세타 함수 (원문 12.2절)

$G(z)=e^{\pi z^2/2}\vartheta_i(z)$로 두자. 원문 문제 12.2.1은 $\mathcal{T}(\mathbb{Z}[i],\alpha_0)=\mathbb{C}G$, 즉 이 공간이 **한 직선**임을 말한다. 힌트: $F$가 이 공간에 속하면 $e^{-\pi z^2/2}F$가 주기 1을 가지므로 푸리에 급수로 전개하고, $z\mapsto z+i$에 대한 법칙으로 이웃한 계수들을 연결한다. 문제 12.2.2는 $G(iz)=G(z)$, 12.2.3은 $\|G\|^2_{\mathbb{Z}[i]}=2^{-1/2}$이다. 또 $\Lambda_t=t\mathbb{Z}+t^{-1}i\mathbb{Z}$에서도 같은 방식으로 직선이 되며(문제 12.2.4), 원문은 일반적으로 차원이 $E$의 파피안(Pfaffian)의 절댓값이라고 소개한다.

### 3.3. 교직 연산자 (원문 12.3절)

두 쌍 $(\Lambda_1,\alpha_1),(\Lambda_2,\alpha_2)$가 **양립**(compatible)한다는 것은 두 격자가 통약(commensurable)이고 교집합 $\Lambda_{12}$ 위에서 $\alpha_1=\alpha_2$라는 뜻이다. 두 격자의 공면적이 같으므로 $n_{12}=[\Lambda_2:\Lambda_{12}]=[\Lambda_1:\Lambda_{12}]$이고,

$$I_{12}G:=n_{12}^{-1/2}\sum_{y\in\Lambda_2/\Lambda_{12}}\alpha_2(y)\,U_yG$$

로 정의한다. 문제 12.3.1~12.3.3은 이것이 잘 정의되고 $\mathcal{T}(\Lambda_1,\alpha_1)\to\mathcal{T}(\Lambda_2,\alpha_2)$로 가며, $I_{21}I_{12}=1$이고 노름을 보존한다고 말한다. 따라서 $(\mathbb{Z}[i],\alpha_0)$와 양립하는 모든 쌍에서 세타 공간은 직선이다.

**직접 계산: 소수 $p$ 경우 (원문 문제 12.3.4).** 이 교직 연산자는 사실 "$\vartheta_i(z)$를 $n \bmod p$로 쪼개기"이다. 대표원을 $s/p$($0\le s<p$)로 잡으면 $\sum_s e^{2\pi i ns/p}$는 $p\mid n$일 때 $p$, 아니면 $0$이다(등비급수). 그러므로 $n$에 대한 급수 $\sum_n e^{-\pi n^2+2\pi i nz}$에 이 합을 곱하면 $p\mid n$인 항만 살아남아 $n=pk$로 쓴 급수가 되고, 원문이 말하는 $\sqrt p\,e^{\pi z^2/2}\vartheta_{p^2 i}(pz)$ 꼴이 나온다. (정규화 상수까지의 세부 계산은 원문 힌트를 따른다.)

### 3.4. 합성 (원문 12.4절)

$I_{23}I_{12}$는 $I_{13}$과 같은가? 두 연산자는 같은 두 직선 사이의 사상이므로 **비례**하고, 비례상수가 $\mu$이다. 원문은

$$\mu=\Big(\frac{n_{13}}{n_{12}n_{23}}\Big)^{1/2}\sum_{\substack{z\in S_3,\;y\in S_2\\ z+y\in\Lambda_1}}\psi(z,y),\qquad \psi(z,y)=\alpha_3(z)\alpha_2(y)\alpha_1(z+y)e^{-\pi iE(z,y)}$$

로 쓴다(문제 12.4.1, 정리 12.4.1). 또 $|\mu|=1$, $\mu(\Lambda_1,\Lambda_2,\Lambda_1)=1$, 순서를 바꾸면 켤레(12.4.2), 네 격자에 대한 코사이클 관계(12.4.3)가 성립한다. 원문은 이 구조가 베유의 사영 표현의 인자계(factor system)에 해당하며, 리옹–베르뉴가 이를 마슬로프 지수로 표현했다고 소개한다.

### 3.5. 지수 $p$와 $2$인 이웃 (원문 12.5절)

**홀수 $p$.** $N=\mathbb{Z}+p\mathbb{Z}i$를 포함하는 자기쌍대 격자는 정확히 $p+1$개이며 $\Lambda^{(\infty)}=\mathbb{Z}[i]$와 $\Lambda^{(c)}=N+\mathbb{Z}(\frac1p+ci)$($c\in\mathbb{Z}/p$)이고 둘씩 $N$에서 만난다(문제 12.5.2). 이는 $N^\perp/N\cong(\mathbb{Z}/p)^2$의 직선이 $p+1$개라는 사실에 대응한다. 문제 12.5.3은 $b\ne c$일 때

$$\mu(\Lambda^{(\infty)},\Lambda^{(b)},\Lambda^{(c)})=\frac1{\sqrt p}\sum_{t \bmod p}e^{2\pi i\,\bar 2(c-b)t^2/p}=\Big(\frac{2(c-b)}{p}\Big)\varepsilon_p$$

라고 한다($\bar2=(p+1)/2$). **직접 계산: $p=3,\ b=0,\ c=1$.** $\bar 2=2$이므로 $\mu=\frac1{\sqrt3}\sum_{t=0}^{2}e^{2\pi i\cdot 2t^2/3}=\frac1{\sqrt3}\big(1+2e^{4\pi i/3}\big)$. $e^{4\pi i/3}=-\tfrac12-\tfrac{\sqrt3}{2}i$이므로 $1+2e^{4\pi i/3}=-\sqrt3\,i$이고 $\mu=-i$이다. 원문의 값 $\big(\tfrac{2}{3}\big)\varepsilon_3=(-1)\cdot i=-i$와 일치한다. 일반 $a,b,c$에 대해서는 문제 12.5.4가 $\big(\frac{2(b-a)(c-b)(c-a)}p\big)\varepsilon_p$를 준다.

**지수 2.** 반지표 $\alpha_R$을 쓸 수 없으므로 반지표를 직접 골라야 한다. $\mathbb{Z}[i]$, $\Lambda'=\tfrac12\mathbb{Z}+2i\mathbb{Z}$, $\Lambda''=\mathbb{Z}(\tfrac12+i)+\mathbb{Z}$가 $N_2=\mathbb{Z}+2i\mathbb{Z}$를 포함하는 자기쌍대 격자이다(문제 12.5.5). 문제 12.5.6의 계산은 직접 확인할 수 있다.

$$\mu=\frac1{\sqrt2}\sum_{t=0}^{1}e^{\pi it^2/2}=\frac{1+i}{\sqrt2}=e^{\pi i/4}.$$

다른 반지표를 고르면 $e^{-\pi i/4}$가 된다. 따라서 지수 2에서는 반지표의 선택이 두 8제곱근을 구분한다.

### 3.6. 유니터리 변수변환과 Lean (원문 12.5절 끝)

$\mathbb{Z}[i]$에서 $z\mapsto iz$의 상수는 문제 12.2.2에 의해 1이다. 원문은 또 Lean 형식화(Sernau의 저장소)에서 이 구조가 `liftKernel`, `finitePart`, `compositeLift` 등으로 대응된다고 적고 있다. 해당 파일 위치는 원문에 적혀 있다.

### 3.7. 되돌아보기 (원문 12.6절)

문제 12.6.1(구성의 재현)과 12.6.2(원본 격자가 $E(\Lambda_1,\Lambda_1)\subseteq\mathbb{Z}$만 만족할 때 어떤 류가 살아남나)는 연습용이다.

## 4. 직관과 비유

격자는 "모눈종이의 격자 패턴"이고, 세타 함수는 그 패턴에 맞춰 반복되는 파동이다. 교직 연산자는 한 모눈종이의 파동을 약간 다른 모눈종이에 맞는 파동으로 바꾸는 **번역기**이다. 둘 다 "직선(1차원 공간)"이라서 번역은 상수배일 수밖에 없고, 번역기를 두 번 거치면 직통 번역과 **위상(각도)만 다른** 결과가 나온다. 그 위상이 가우스 합에서 나온 1의 거듭제곱근이다.

## 5. 증명 전체에서의 위치

원문은 이 장 결과가 후속 장에서 "정부호 세타 리프트의 핵"을 만들고 합성할 때 쓰인다고 설명하며, 정리 12.4.1 등이 제76장에서 쓰인다고 표시한다. 이 장 자체는 나누어떨어짐 논증의 앞단 준비이며, 이어지는 [제13장](ch013-complex-multiplication-and-inert-reduction.md)에서 복소 곱셈으로 넘어간다.

## 6. 믿고 쓰는 것

- 스톤–폰 노이만 정리(인용만 함).
- 세타 공간의 차원이 파피안의 절댓값이라는 일반 사실(참고문헌 인용).
- 이차 가우스 합의 값(고전 결과).
- 베유 및 Adriazola의 인자계 공식(출처로만 언급).

## 7. 여담

- 베유(André Weil)는 이 종류의 연산자 군의 사영 표현을 1964년 논문에서 다뤘고, 리옹–베르뉴는 마슬로프 지수로 상수를 표현했다고 원문이 적고 있다.
- Lean 형식화의 해설은 Claude가 쓴 글이라고 참고문헌에 명시되어 있다.

[^1]: 정확히는 $e^{is}U_x$($s\in\mathbb{R}$) 전체가 군을 이룬다. 위상 인자 $e^{is}$를 같이 들고 다녀야 곱셈이 닫힌다. 군이 위상을 질질 끌고 다닌다고 보면 된다.
