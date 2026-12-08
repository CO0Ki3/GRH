# 제88장. 합성 리프트의 크기

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제87장. 레벨 소수와 분기 형식](ch087-the-level-prime-and-the-ramified-forms.md) · 다음 장: [제89장. 정리 C](../part9-theorem-c/ch089-theorem-c.md)

| 원제 | The size of the composite lift |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T050300--the-size-of-the-composite-lift__workbook.html) |
| 체감 난이도 | ★★★★★ (대학원 수준. 지수 계산의 일부와 가우스 적분 보조문제는 따라갈 수 있다) |
| 증명에서의 역할 | 정리 A의 "크기" 쪽 증명이다. 합성 리프트 $B_{1,\Psi}\varphi$가 모든 켤레에서 $\exp(c+h_{\mathrm{main}}-m\,\mathrm{rem}+2\Sigma+O(fa\log b))$ 이하임을 보인다(정리 88.3.6) |

## 1. 개요

이 증명의 큰 틀은 "크기 대 나누어떨어짐"이다. 앞의 79~87장은 나누어떨어짐(작은 $p$-진 크기) 쪽을 다뤘다. 이 장은 **복소수로서의 크기**의 상계이다. 질문은 "입력 형식 $\varphi$가 작다면, $m$번 리프트한 합성 $B_{1,\Psi}\varphi$는 모든 켤레(복소 자기동형 $\sigma$)에서 얼마나 클 수 있는가?"이다. 답은 각 리프트의 커널이 한 좌표에서 $\sim\log l!$(인수분해 $s_\infty$)만큼 증가하고, 이를 사슬 전체에 걸쳐 합산한 뒤 레벨 소수 $N$에서 제한(restriction)하면 $-a\log N$만큼 줄어든다는 것이다. 이렇게 얻은 지수가 소수 합 $\Sigma$와 합쳐져 주 부등식의 나머지 $\mathrm{rem}$을 가두는 데 쓰인다.

## 2. 배경 지식

- **$s_\infty(j)=\log j!+j\log(M/\Omega)$**: 원문의 정의이다. $\Omega=e^{\mathrm{CS}(d)}2\pi/\mathrm{rd}_E$로, Chowla–Selberg 상수가 들어간다(20장).
- **켤레와 크기**: 복소수 형식 $F$의 값을 $\sigma(F)$로 옮기고 그 노름을 잰다. 이 증명에서는 "모든 $\sigma$"에서의 상계가 필요하다.
- **스털링 근사**: $\log l!=l\log l-l+O(\log l)$. 이것이 $s_\infty$를 "$l\log l$"꼴로 이해하게 해 준다.
- **특이값 분해**: 복소 행렬 $Z$는 $Z=PDQ^*$($P,Q$ 유니터리, $D$ 대각)로 쓰이고 $\|\wedge^hZ\|^2=\rho_0\cdots\rho_{h-1}$이다($\rho_i$는 $Z^*Z$의 고윳값).

## 3. 상세

### 3.1. 지수 (88.1절)

사용하는 기호: $\Pi$는 $p<x_1$이고 $\chi_K(p)\ne1$인 소수의 집합, $\Sigma=\sum_{p\in\Pi}\mathrm{gain}(p)\log p$, $h_{\mathrm{main}}=mk\sum_{\tau\in\Phi}(s_\infty(\kappa(\tau))-s_{\mathrm{fin}}(\kappa(\tau),\tau))$, $\mathrm{rem}=\sum_{\tau\in\Phi_a}(s_{\mathrm{fin}}(a,\tau)-s_{\mathrm{main}})$, $s_{\mathrm{main}}=a(\log a-\log\bar\kappa+c_1)$이다. 77장의 항등식에서

$$2\Sigma=m\sum_{\tau\in\Phi_a}s_{\mathrm{fin}}(a,\tau)+mk\sum_{\tau\in\Phi}s_{\mathrm{fin}}(\kappa(\tau),\tau).$$

원문은 이 $2\Sigma$가 정리 68.3.2에서의 $2\log c_B$의 선두항과 상쇄된다고 밝힌다.

- **문제 88.1.1**: $h_{\mathrm{main}}-m\,\mathrm{rem}+2\Sigma=m|\Phi_a|s_{\mathrm{main}}+mk\sum_\tau s_\infty(\kappa(\tau))$.
- **문제 88.1.2**: $s_\infty(a)-s_{\mathrm{main}}=a(\log\bar\kappa+\log(M\mathrm{rd}_E/2\pi))+O(\log a)$. 힌트: $\log a!$를 $\int_1^a\log t\,dt$와 비교한다.
- **문제 88.1.3**: $m(s_\infty(a)-s_{\mathrm{main}})-a\log N\le O(a\log b)$. 레벨 창의 하한 $\log N\ge m(\log\bar\kappa+\log(M\mathrm{rd}_E/2\pi))-O(\log b)$가 문제 88.1.2의 $m$배를 정확히 상쇄한다.
- **문제 88.1.4**: $C_{\mathrm{ch}}:=m\bigl(|\Phi_a|s_\infty(a)+k\sum_\tau s_\infty(\kappa(\tau))\bigr)$에 대해 $C_{\mathrm{ch}}-|\Phi_a|a\log N\le h_{\mathrm{main}}-m\,\mathrm{rem}+2\Sigma+O(fa\log b)$.

### 3.2. 한 좌표의 한 커널 (88.2절)

$s_\infty$는 어디서 오는가? 이 절이 그 답이다.

#### 직접 풀어 볼 수 있는 보조문제들

**문제 88.2.1.** $\rho\ge0$, $l\in\mathbb N$, $v\in\mathbb R$에 대해 $\rho^l\le l!\,\exp(lv+\rho e^{-v})$이다. **증명**: 지수급수 $e^y=\sum y^n/n!\ge y^l/l!$에 $y=\rho e^{-v}$를 넣으면 $\exp(\rho e^{-v})\ge\rho^le^{-lv}/l!$이다. 정리하면 $\rho^l\le l!\,e^{lv}\exp(\rho e^{-v})$이다. 원문 힌트("지수급수의 한 항")와 같다. 이 부등식이 팩토리얼 $l!$이 상계에 나타나는 이유이다.

**문제 88.2.4.** (i) $\gamma_0s'/(2\gamma_0+2)-s'/2=s'\frac{\gamma_0-(\gamma_0+1)}{2\gamma_0+2}=-\frac{s'}{2\gamma_0+2}$. (ii) $\frac1\pi\int_{\mathbb C}e^{-|y|^2/c}dA(y)=c$. 극좌표로 $\frac1\pi\int_0^\infty e^{-r^2/c}\,2\pi r\,dr=\int_0^\infty e^{-u/c}du=c$이다. (iii) $\gamma_0=2$이면 $\int_0^\infty2re^{-r^2/6}dr=6=2\gamma_0+2$이다($u=r^2$ 치환).

**문제 88.2.2.** 한 좌표 모형에서 $|z|^2\le t_0(2\gamma_0+2)u$이면 $|z|^l\le\exp\bigl(\tfrac12(l/\gamma_0+\log l!+l\log t_0)+\gamma_0u\bigr)$이다. 문제 88.2.1을 $\rho=|z|^2$에 적용하되 $v$를 $(2\gamma_0+2)t_0e^{-v}\le2\gamma_0$가 되게 고른다(원문 힌트). 문제 88.2.5는 이를 가우스 가중치와 가측함수 $|H|\le1$에 대해 적분 형태로 쓴다. 이렇게 하면 $\bigl|\frac1\pi\int(\sqrt{t_0}y)^le^{-|y|^2/2}H(y)dA\bigr|\le e^{\mathrm{gr}(l)}(2\gamma_0+2)$이고 $\mathrm{gr}(l)=\tfrac12(l/\gamma_0+\log l!+l\log t_0)$이다. $t_0=M/\Omega$이면 $2\mathrm{gr}(l)=l/\gamma_0+s_\infty(l)$이다.

**문제 88.2.3(행렬판).** $Z^*Z$의 고윳값을 $\rho_0\ge\rho_1\ge\cdots$라 하면 $\|\wedge^hZ\|^2=\rho_0\cdots\rho_{h-1}$이고 $\|\mathrm{Sym}^lZ\|^2\le\rho_0^l$이다. 특이값 분해로 유니터리 부분을 걷어 내면 대각행렬만 남는다. **슈르 노름**(입력, [GL]): 모양이 주어진 슈르 행렬은 바일 노름의 제곱을 많아야 $\prod_\tau\prod_i\rho_{\tau,i}^{l_{\tau,i}}$배 하며 $\sum_i\rho_{\tau,i}$는 행렬 성분 절댓값 제곱의 합 이하이다.

**켤레 제트 적분(입력)**. 켤레 $\sigma$를 취한 제트는

$$\sigma(\mathcal J_F(Q))=\int_{\mathbb C^{n_{\mathrm c}}}Q^\sigma\bigl((\sigma(\pi_M)t_\sigma\overline{y_\tau})_\tau\bigr)e^{-\sum_\tau\|y_\tau\|_{\mathrm F}^2/2}H_\sigma(y)\pi^{-n_{\mathrm c}}dA(y)$$

꼴이다. $|t_\sigma|^2=1/\Omega$이고 $\pi_M\bar\pi_M=M$이므로 $t_0=|\sigma(\pi_M)t_\sigma|^2=M/\Omega$이다. 이 비율 $M/\Omega$의 로그가 $s_\infty$의 둘째 항 $j\log(M/\Omega)$이다. **초크라-셀베르크 단위** $u_{\mathrm{CS}}$가 면적 항등식 $\text{(면적)}\cdot|\sigma(u_{\mathrm{CS}})|^2=\pi e^{\mathrm{CS}(d)}2\pi/\sqrt d$를 주고 이를 통해 $|t_\sigma|^2=1/\Omega$가 계산된다(원문 입력, 정리 20.3.1과 문제 20.4.6).

**정의 88.2.6.** $j<m$, $\tau\in\Phi$, $0\le i<n_j$에 대해 행 길이 $\mathrm{row}_\tau(i)=\sum_{i<h<n_{j+1}}\beta(\tau,h)$이고 $\mathrm{rs}_j=\sum_\tau\sum_{i<n_j}s_\infty(\mathrm{row}_\tau(i))$이다.

**명제 88.2.7.** $0\le j<m$, 이동 $\mathfrak t$, $g\in G_f(X_j)$, $g'\in G_f(X_{j+1})$에 대해 자명한 꼬임에서 리프트 $j$의 커널(자료 $v_j(\mathfrak t)$를 $(g,g')$로 옮긴)의 바일 연산자 노름은 모든 켤레에서 많아야 $\exp(\mathrm{rs}_j/2+x^{O(1)})$이다. 즉 노름의 로그가 행 길이의 $s_\infty$ 합의 절반이다. $\gamma_0=a+1$로 두면 $l/\gamma_0\le2$이고($l\le2a$) 나머지 오차는 다항식 크기 $x^{O(1)}$이다.

### 3.3. 사슬 (88.3절)

**문제 88.3.1.** $l\le l_0+l_1$이면 $s_\infty(l)\le s_\infty(l_0)+l_1(\log(l_0+l_1+1)+\log(M/\Omega))$. **문제 88.3.2.** 행 길이: $\mathrm{row}_\tau(0)\le a_\tau+b+x^{O(1)}$, $0<i<k$에서 $\mathrm{row}_\tau(i)\le\kappa(\tau)+x^{O(1)}$, $i\ge k$에서 $\le x^{O(1)}$. **문제 88.3.3.** $\sum_{j<m}\mathrm{rs}_j\le C_{\mathrm{ch}}+O(mfb\log b)$.

**문제 88.3.4.** 제한은 $\tau(\bar\pi_N)$의 거듭제곱을 곱한다. $N$ 위 소 $\pi_N\bar\pi_N=N$이므로 임의의 복소 임베딩 $\psi$에서 $|\psi(\bar\pi_N)|^2=N$이고

$$|\sigma(\mathrm{res}\,F)(h)|^2\le\exp\Bigl(-\log N\sum_\tau(a_\tau-mr^8)+x^{O(1)}\Bigr)|\sigma F(\mathrm{diag}(h,1))|^2.$$

**직접 확인**: 원문의 형식 예로, 한 자리에서 $a_\tau-mr^8=1$이고 $\pi_N=1+2\sqrt{-1}$이면 $N=\pi_N\bar\pi_N=(1+2i)(1-2i)=1+4=5$이고 스칼라의 기여는 $|1/\bar\pi_N|^2=1/5$이다. 원문이 이 $N=5$가 실제 자료의 레벨이 아니라고 덧붙인다. **문제 88.3.5**: $x^C+fmr^8\log N=o(fa\log b)$.

**정리 88.3.6.** 자명한 꼬임에 대한 사슬 자료 $\Psi$, $\sigma\in\mathrm{Aut}(\mathbb C)$, $\varphi\in S$, 모든 $g\in G_f(X_0)$에서 $|\sigma\varphi(g)|^2\le e^c$이면 모든 $y\in G_f(Y_m)$에서

$$|\sigma(B_{1,\Psi}\varphi)(y)|^2\le\exp\bigl(c+h_{\mathrm{main}}-m\,\mathrm{rem}+2\Sigma+O(fa\log b)\bigr).$$

증명 구조(원문): 정리 77.3.4로 $B_{1,\Psi}=R_{1,\Psi'}$인 약한 사슬 자료 $\Psi'$를 고른다. 계수 합은 $\exp(x^{O(1)})$ 이하이다. 사슬을 이동 $\mathfrak t$와 각 단계의 잉여류 튜플에 대해 전개하면 잉여류 튜플 수가 $\exp(x^{O(1)})$이고(70.2절), 각 항은 $m$개 커널의 노름 곱이므로 지수가 $c+\sum_j\mathrm{rs}_j+x^{O(1)}$이다. 제한이 $-|\Phi_a|a\log N+fmr^8\log N+x^{O(1)}$를 더하고 문제 88.1.4, 88.3.3, 88.3.5가 마무리한다.

## 4. 직관과 비유

여러 단계의 확성기를 연결한 방송 장비를 생각하자. 각 단계의 확성기는 입력의 "자릿수"(행 길이)에 따라 $l!$만큼 소리를 키운다(팩토리얼이 나오는 것은 $z^l$의 푸리에-포크 노름 $\|z^l\|^2=l!$ 때문이다). 단계를 다 곱한 총 증폭은 $\sum_j\mathrm{rs}_j$이다. 마지막에 방(레벨 소수 $N$)의 흡음재가 $a\log N$만큼 소리를 줄인다. 이 장은 총 증폭에서 흡음량을 뺀 순 증폭이 거의 $h_{\mathrm{main}}-m\,\mathrm{rem}+2\Sigma$임을 보인다. 나누어떨어짐 쪽은 이 합에서 $\Sigma$를 정확히 상쇄하는 방향으로 쓰인다.

## 5. 증명 전체에서의 위치

- 정리 88.3.6은 68장 문제 68.4.1과 개요 장(Overview)에서 쓰인다(원문 "Used in").
- 이 장은 정리 A의 상계이며 87장의 레벨 소수 손실([제87장](ch087-the-level-prime-and-the-ramified-forms.md))과 짝을 이룬다. 크기와 나누어떨어짐의 비교는 정리 A, B, C의 결합에서 이루어진다. 다음 부(9부)는 크기의 하한 쪽인 [제89장 정리 C](../part9-theorem-c/ch089-theorem-c.md)이다.
- 80장의 커널과 제트 스케일 $c_{\mathrm{jet}}$([제80장](ch080-the-kernel-of-one-lift.md))를 복소수 크기 쪽에서 다시 쓴다.

## 6. 믿고 쓰는 것

원문이 [GL]에서 가져오는 입력: 특이값 분해에 의한 슈르 노름 상계(`weylNormSq_schur_le`), 켤레 제트 적분, 켤레된 이동 세타 함수에 대한 복소곱셈의 주정리(Shimura [Sh]), 초크라-셀베르크 단위(`CMLattice.chowla_selberg`), 잉여류 수의 상계(70.2절), 분기 행렬(branching matrix)의 존재. 원문은 이들을 증명하지 않고 "입력"으로 명시한다.

## 7. 여담

- 문제 88.4.2는 "각 행의 특이값 제곱을 프로베니우스 노름 제곱으로 따로따로 억제하면, 한 자리에서 양의 길이 행이 둘 이상일 때 가우스 우세 함수의 이차 지수가 어떻게 되는가?"를 묻는다. 행들의 합을 쓰는 것이 필요한 적분 단계가 어디인지를 묻는 문제이다.
- 변수 이름 $\Omega$는 초크라-셀베르크 상수를 가진 기간(period) 크기이다. 20장의 크로네커 극한 공식과 연결된다.[^1]

[^1]: 초크라-셀베르크 공식(Chowla–Selberg formula)은 허수 이차체의 타원곡선의 주기를 감마 함수 값으로 표현한다. 원문 참고문헌에는 Selberg–Chowla의 Epstein 제타 논문이 올라 있다.
