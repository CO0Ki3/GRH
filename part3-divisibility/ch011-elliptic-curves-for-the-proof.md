# 제11장. 복소 토러스, 세타 함수, 주기

> 상위 문서: [GRH 워크북 해설](../README.md) · 제3부 비분해 소수에서의 나누어떨어짐
> 이전 장: [제10장. 푸앵카레 급수와 거의 직교성](../part2-method/ch010-poincare-series-and-near-orthogonality.md) · 다음 장: [제12장. 포크 모형과 세타 얽힘 사상](ch012-fock-model-and-theta-intertwiners.md)

| 원제 | Complex tori, theta functions and periods |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261124T223000--elliptic-curves-for-the-proof__workbook.html) |
| 체감 난이도 | ★★★★☆ (복소해석 배경이 필요하지만 정의와 결과는 구체적) |
| 증명에서의 역할 | $\mathbb{Z}[i]$로 복소 곱셈을 하는 타원곡선(렘니스케이트 격자), 가우스 정수 세타 함수 $\Theta$, 주기 $\varpi$와 $\Omega$를 준비한다. 제3부의 도함수 계산의 구체적 기초이다. |

## 1. 개요

제3부는 "허수 이차체 $K$에 의한 복소 곱셈(CM)을 갖는 세타 함수의 도함수가 비분해 소수로 잘 나누어떨어진다"는 증명의 나누어떨어짐 원천을 다룬다. 이 장은 그 첫 번째 준비로, 가장 단순한 경우 $K=\mathbb{Q}(i)$에 대한 도구를 만든다. (11.1) 복소 토러스와 바이어슈트라스 함수 $\wp,\zeta,\sigma$, (11.2) 세타 함수와 가우스 정수에서 만든 $\Theta$, (11.3) 주기 $\varpi$(렘니스케이트 상수)와 그 값들(감마 함수, 허르비츠 수, 디리클레 $L$-함수의 로그 미분). 마지막 결과 정리 11.3.1은 $L'(1,\chi)/L(1,\chi)=\gamma+2\log2+3\log\pi-4\log\Gamma(\frac14)$이며, 제1장의 상수 $c_{d,q}$에 나오는 양의 구체적 값이다.

## 2. 배경 지식

### 2.1. 격자와 복소 토러스

복소평면에서 $\Lambda=\mathbb{Z}\omega_1+\mathbb{Z}\omega_2$ (두 복소수의 정수 결합)를 **격자**라 한다. 몫공간 $\mathbb{C}/\Lambda$는 도넛 모양의 **복소 토러스**(complex torus)이다. 모든 타원곡선은 이렇게 쓰인다. 격자의 모든 점으로 평행이동해도 같은 함수가 **타원함수**(elliptic function)이다.

### 2.2. 바이어슈트라스 함수

$\wp(u)=\frac1{u^2}+\sum'_{\omega\in\Lambda}\bigl(\frac1{(u-\omega)^2}-\frac1{\omega^2}\bigr)$는 $\Lambda$-주기 함수이고, 다음 미분방정식을 만족한다(원문 문제 11.1.1).

$$\wp'^2=4\wp^3-g_2\wp-g_3,\qquad g_2=60G_4,\ g_3=140G_6,\quad G_k=\sum'_{\omega}\omega^{-k}.$$

따라서 $u\mapsto(\wp(u),\wp'(u))$는 $\mathbb{C}/\Lambda$를 곡선 $y^2=4x^3-g_2x-g_3$로 보낸다. 이것이 "타원곡선"이다. 한편 **$\sigma$ 함수**는 격자의 점에서 단순 영점을 갖는 전해석 함수이며 주기적이지는 않으나 격자 이동에서 지수 인수만큼만 변한다(원문 문제 11.1.4). $\zeta'=-\wp$, $\sigma'/\sigma=\zeta$이다.

### 2.3. 감마 함수

$\Gamma(s)=\int_0^\infty t^{s-1}e^{-t}dt$이고 $\Gamma(n)=(n-1)!$이다. 베타 적분과 반사 공식 $\Gamma(z)\Gamma(1-z)=\pi/\sin\pi z$를 쓴다. 이 장에서는 $\Gamma(\frac14)\Gamma(\frac34)=\pi\sqrt2$가 쓰인다.

## 3. 상세

### 3.1. 복소 토러스 (원문 11.1절)

**준주기성.** $\zeta(u+\omega)=\zeta(u)+\eta(\omega)$ ($\eta$는 $\mathbb{Z}$-선형, 원문 문제 11.1.2). 기저 $\omega_1,\omega_2$ ($\mathrm{Im}(\omega_2/\omega_1)>0$)에서 **르장드르 관계** $\eta(\omega_1)\omega_2-\eta(\omega_2)\omega_1=2\pi i$이다(원문 문제 11.1.3). 증명은 $\zeta$를 기본 평행사변형 둘레에서 적분하는 것이다. 또 $\sigma(u+\omega)=\psi(\omega)e^{\eta(\omega)(u+\omega/2)}\sigma(u)$ ($\psi=1$이면 $\omega\in2\Lambda$, 아니면 $-1$)이다.

**덧셈 공식 (원문 문제 11.1.5~11.1.6).**

$$\frac{\sigma(u+v)\sigma(u-v)}{\sigma(u)^2\sigma(v)^2}=\wp(v)-\wp(u),\qquad \wp(u+v)=\frac14\Bigl(\frac{\wp'(u)-\wp'(v)}{\wp(u)-\wp(v)}\Bigr)^2-\wp(u)-\wp(v).$$

두 번째 식은 타원곡선 위 점의 덧셈(현-접선 법칙)을 해석적으로 쓴 것이다. 제13장에서 환원(reduction)을 다룰 때 쓰인다고 원문이 표시한다.

**정사각 격자.** $i\Lambda=\Lambda$이면 $\wp(iu)=-\wp(u)$, $g_3=0$, $\eta(i\omega)=-i\eta(\omega)$이다(원문 문제 11.1.7).

**직접 확인해 보기 ($g_3=0$).** $G_6(i\Lambda)=\sum(i\omega)^{-6}=i^{-6}G_6(\Lambda)=-G_6(\Lambda)$이다. 그런데 $i\Lambda=\Lambda$이므로 $G_6(i\Lambda)=G_6(\Lambda)$이다. 따라서 $G_6=-G_6$, 즉 $G_6=0$이고 $g_3=140G_6=0$이다.

$g_2(\lambda\mathbb{Z}[i])=4$인 양의 실수 $\lambda$가 정확히 하나 있고(원문 문제 11.1.8), 그것이 **렘니스케이트 상수**

$$\varpi=2\int_0^1\frac{dt}{\sqrt{1-t^4}}=2.62205\ldots=\frac{\Gamma(\frac14)^2}{2\sqrt{2\pi}}$$

이다(원문 문제 11.1.9). 이 장 이후 $\varpi\mathbb{Z}[i]$를 **렘니스케이트 격자**라 부른다. 대응하는 곡선은 $y^2=x^3-x$이다($x=\wp$, $y=\wp'/2$). 렘니스케이트 곡선의 호의 길이를 다루던 오일러·가우스의 상수가 이 곡선의 격자 크기를 정한다.

### 3.2. 세타 함수 (원문 11.2절)

$\mathrm{Im}\,\tau>0$에 대해 $\vartheta(z)=\sum_{n\in\mathbb{Z}}e^{\pi in^2\tau+2\pi inz}$는 $\vartheta(z+1)=\vartheta(z)$, $\vartheta(z+\tau)=e^{-\pi i\tau-2\pi iz}\vartheta(z)$를 만족한다(원문 문제 11.2.1). 합의 지수에서 $n$을 $n+1$로 바꾸는 한 줄 계산이다. 이를 **세타 함수**라 부르고, 이 법칙을 만족하는 전해석 함수를 모두 세타 함수라 한다. 법칙이 바이어슈트라스의 $\sigma$와 같은 모양이다. 실제로 $\sigma(u)=c\,e^{\eta(1)u^2/2+\pi iu}\vartheta(u+\frac{1+\tau}2)$이다(원문 문제 11.2.3).

**증명에서 쓰는 세타 함수.** 가우스 정수에서 만든

$$\Theta(z)=\sum_{\lambda\in\mathbb{Z}[i]}e^{-\pi|\lambda|^2+\lambda z},\qquad\theta(z)=\sum_{a\in\mathbb{Z}}e^{-\pi a^2+az}$$

이다. $|\lambda|^2=a^2+b^2$ ($\lambda=a+bi$)이므로 지수가 분리되어 $\Theta(z)=\theta(z)\theta(iz)$이고(원문 문제 11.2.4) $\Theta(iz)=\Theta(z)$, $\beta\in\mathbb{Z}[i]$에 대해 $\Theta(z+2\pi\beta)=e_\beta(z)\Theta(z)$, $e_\beta(z)=e^{\pi|\beta|^2+\bar\beta z}$이다.

$T$를 $f(z+2\pi\beta)=e_\beta(z)f(z)$를 만족하는 전해석 함수의 공간이라 하자. 원문은 다음을 보인다.

- $\dim T=2$이고 모든 $f\in T$는 짝함수 (원문 문제 11.2.5; $e^{-z^2/4\pi}f$를 푸리에 급수로 전개해 계수 점화식을 푼다).
- 영이 아닌 $f\in T$는 $2\pi\mathbb{Z}[i]$ 법에서 정확히 두 개의 영점을 가진다(원문 문제 11.2.6; 편각 원리).
- $f(iz)=f(z)$를 만족하는 $f$는 직선 $\mathbb{C}\Theta$를 이룬다(원문 문제 11.2.7; $z^{4k}$ 꼴 항만 남고 $\Theta(0)>0$).

마지막은 세제곱 정리와 관련된 시그마 몫 $\Xi(x,y,w)=\frac{\sigma(x+y+w)\sigma(x)\sigma(y)\sigma(w)}{\sigma(x+y)\sigma(y+w)\sigma(w+x)}$이 $\Lambda$-주기적이며 $1/\Xi=\zeta(x)+\zeta(y)+\zeta(w)-\zeta(x+y+w)$임을 보인다(원문 문제 11.2.8). 원문은 제15장에서 $\Theta$를 $\sigma$와 $\wp$로 표현하면, $0$에서 $n$차 도함수가 $\Theta(0)$ 곱하기 $(\varpi/2\pi)^n$의 유리수배가 된다고 예고한다.

### 3.3. 주기 (원문 11.3절)

렘니스케이트 격자에서 $\wp$의 로랑 계수는 유리수이다. 허르비츠 수를 $\sum'_\mu\mu^{-4k}=\dfrac{(2\varpi)^{4k}}{(4k)!}H_{4k}$ ($\mu\in\mathbb{Z}[i]$)로 정의하면 $H_4=\frac1{10}$, $H_8=\frac3{10}$이다(원문 문제 11.3.1).

**직접 검산 ($H_4=1/10$).** $g_2=60G_4(\varpi\mathbb{Z}[i])=4$이므로 $G_4=\frac1{15}$이다. 한편 $G_4(\varpi\mathbb{Z}[i])=\varpi^{-4}\sum'\mu^{-4}=\varpi^{-4}\cdot\frac{(2\varpi)^4}{4!}H_4=\frac{16}{24}H_4=\frac23H_4$이다. 따라서 $H_4=\frac32\cdot\frac1{15}=\frac1{10}$이다.

$\bar\mu$가 함께 나오면 $\pi$가 등장한다. 아이젠슈타인 급수의 변환 $G_2(-1/\tau)=\tau^2G_2(\tau)-2\pi i\tau$에서 $G_2(i)=\pi$이다(원문 문제 11.3.2). 담럴(Damerell)의 정리에 의하면 $S(j,k)=\sum'\bar\mu^j\mu^{-k}$는 $\varpi^{j+k}\pi^{-j}$의 대수적 배수이다. 예: $S(1,7)=\frac2{315}\varpi^8/\pi$.

**$\varpi$를 고전 상수로.** 두 가지를 쓴다.

(1) $\sum'_\mu|\mu|^{-2s}=4\zeta(s)L(s,\chi)$ ($\chi$는 법 4의 비자명 지표, 원문 문제 11.3.4). **직접 확인해 보기:** 노름이 $n$인 가우스 정수의 개수 $r_2(n)$이 $4\sum_{d|n}\chi(d)$라는 뜻이다. $n=1$: $4$개($\pm1,\pm i$), 식은 $4\cdot1$. $n=2$: $\pm1\pm i$로 $4$개, 식은 $4(\chi(1)+\chi(2))=4(1+0)$. $n=5$: $\pm1\pm2i$, $\pm2\pm i$로 $8$개, 식은 $4(\chi(1)+\chi(5))=4\cdot2$ ✓.

(2) 크로네커의 제1극한공식(원문이 인용, 제20장에서 증명)을 $\tau=i$에 적용하고 $\zeta(s)=\frac1{s-1}+\gamma+\cdots$와 비교하면 $L'(1,\chi)/L(1,\chi)=\gamma-2\log2-4\log\eta(i)$이다(원문 문제 11.3.5; 이때 $L(1,\chi)=\pi/4$).

또 데데킨트 에타 함수의 값은 $\eta(i)^2=\varpi/(\sqrt2\pi)$, 즉 $\eta(i)=\Gamma(\frac14)/(2\pi^{3/4})$이다(원문 문제 11.3.6; 판별식 $\Delta(\varpi\mathbb{Z}[i])=64$와 $\Delta(\mathbb{Z}+\mathbb{Z}\tau)=(2\pi)^{12}\eta(\tau)^{24}$를 비교). 합치면 다음이다.

> **정리 11.3.1.** $\displaystyle\frac{L'(1,\chi)}{L(1,\chi)}=\gamma+2\log2+3\log\pi-4\log\Gamma(\tfrac14)=0.24560\ldots$

**수치 검산.** $\gamma=0.57722$, $2\log2=1.38629$, $3\log\pi=3.43418$, $\Gamma(\frac14)=3.62561$이므로 $4\log\Gamma(\frac14)=4\times1.28802=5.15208$. 합: $0.57722+1.38629+3.43418-5.15208=0.24561$ ✓. 유도의 마지막 단계: $\log\eta(i)=\log\Gamma(\frac14)-\log2-\frac34\log\pi$를 대입하면 $-4\log\eta(i)=-4\log\Gamma(\frac14)+4\log2+3\log\pi$이고, $\gamma-2\log2$와 더하면 위 식이 된다.

**주기의 일반화.** 쵸울라-셀버그 공식이 일반 허수 이차체 $K$로의 확장이고, 그로스(Gross)는 CM 타원곡선의 영이 아닌 주기가 감마 값의 곱 $\Omega_K$의 대수적 배수임을 보였다. $K=\mathbb{Q}(i)$에서 이 곱은 $\sqrt\pi\,\Gamma(\frac14)/\Gamma(\frac34)=2\varpi$이고(원문 문제 11.3.7; $\Gamma(\frac14)\Gamma(\frac34)=\pi\sqrt2$ 사용),

$$\Omega:=\frac{2\varpi^2}\pi=\frac{\Gamma(\frac14)^4}{4\pi^2}=4\pi\eta(i)^4.$$

원문은 증명의 주기 상수 $\Omega=\exp\bigl(\gamma-\mathrm{Re}\frac{L'(1,\chi_K)}{L(1,\chi_K)}\bigr)\cdot2\pi/\mathrm{rd}_E$ (제37장)가 $E=K=\mathbb{Q}(i)$에서 위의 $\Omega$와 같다고 지적한다($\mathrm{rd}_E=2$). 또 $s_\infty(j)=\log(j!)+j\log(M/\Omega)$는 $j$차 도함수의 크기를 재는 양이다. 이로써 이 장의 값들이 제3부의 크기 평가에 직접 쓰인다.

## 4. 직관과 비유

도넛 표면 위의 모든 계산을 하나의 함수 $\wp$와 그 미분 $\wp'$ 두 개로 해결하는 것이 타원곡선 이론이다. 도넛 크기를 재는 자(주기 $\varpi$)가 곧 "렘니스케이트 호의 길이"로 읽힌다. 가우스 정수 격자는 정사각형 그물이라서 90도 회전해도 같은 모양(복소 곱셈 $i$)이다. 이 대칭 때문에 계산이 유리수와 감마 함수 값만으로 닫힌다. 세타 함수는 "정사각 그물 위에서 가우스 종 모양을 겹쳐 놓은 것"이고, 이 장은 그 함수의 크기와 도함수가 $\varpi$와 $\pi$로 어떻게 쓰이는지를 정리한다.

## 5. 증명 전체에서의 위치

- 제12장이 이 세타 함수들을 푸크 모형(Fock model)으로 읽고, [제13장](ch013-complex-multiplication-and-inert-reduction.md)이 CM 곡선의 비분해 소수에서의 환원을 다룬다(원문: "Chapter 13 continues this one").
- 문제 11.1.6(덧셈 공식)은 제13장, 문제 11.1.9($\varpi$)는 제15, 20, 101, 114장, 문제 11.2.4와 11.2.7($\Theta$)은 제15장에서 쓰인다고 표시된다.
- 정리 11.3.1과 문제 11.3.7은 제14, 20, 23장에서 쓰인다. 제20장이 일반 허수 이차체에서 크로네커 극한공식과 쵸울라-셀버그를 증명한다.
- 문제 11.3.4($\sum'|\mu|^{-2s}=4\zeta L$)는 제23, 49장에서 쓰인다.

## 6. 믿고 쓰는 것

이 장은 이전 장들을 쓰지 않는다. 외부 입력으로 타원곡선 이론의 기본 정리(Silverman), 크로네커 제1극한공식(Siegel 강의록, Chowla–Selberg), 담럴의 정리(Damerell 1970), 그로스의 주기 공식(Gross 1978, 제20장에서 진술), 아이젠슈타인 급수 $G_2$의 변환 공식(Weil)을 원문이 인용한다.

## 7. 여담

- 렘니스케이트 상수 $\varpi=2.62205\ldots$는 렘니스케이트(8자 곡선)의 둘레 길이와 관련된 상수로 오일러와 가우스가 연구한 것이다. 가우스는 $1/\varpi$를 산술-기하 평균과 연결한 것으로 유명하다.
- 원문이 보이듯 $\Gamma(\frac14)$는 $\pi$, $2$의 거듭제곱과 함께 나오는 상수이며 대응하는 CM 곡선 $y^2=x^3-x$의 주기를 지배한다.[^1]
- 르장드르 관계 $\eta_1\omega_2-\eta_2\omega_1=2\pi i$는 타원 적분의 고전적 항등식이다.

[^1]: $\Gamma(\frac14)\approx3.6256$이고 $\Gamma(\frac14)\Gamma(\frac34)=\pi\sqrt2$이므로 $\Gamma(\frac34)\approx1.2254$이다.
