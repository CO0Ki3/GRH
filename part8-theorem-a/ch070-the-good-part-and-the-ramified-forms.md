# 제70장. 좋은 부분과 분기 형식

> 상위 문서: [GRH 워크북 해설](../README.md) · 제8부 정리 A: 짧은 형식
> 이전 장: [제69장. 자유 레벨과 짧은 기저](ch069-free-levels-and-short-bases.md) · 다음 장: [제71장. 시소 항등식](ch071-the-seesaw-identity.md)

| 원제 | The good part and the ramified forms |
|---|---|
| 원문 | [링크](https://ultronozm.github.io/grh-workbook/20261126T080200--the-good-part-and-the-ramified-forms__workbook.html) |
| 체감 난이도 | ★★★☆☆ (장난감 $S_3$ 예는 쉬움, 나머지는 군 표현론) |
| 증명에서의 역할 | 정리 A의 두 보조 입력: "좋은 이동"이 정수성을 보존하고 크기를 $\exp(o(U))$만 키운다(정리 70.2.2), 분기 형식 공간의 차원 손실이 작다(정리 70.3.1) |

## 1. 개요

정리 A의 정규화된 이동 $A_s$는 주 형식에 $|\bar G|\,\rho(e_0)\rho(s)$를 작용시킨다. 이 장이 답하는 질문은 두 가지다.

1. 인자 $|\bar G|$가 정수성을 보장하기에 충분한가, 그리고 이 연산이 노름을 얼마나 키우는가? (§70.1-70.2, 정리 70.2.2)
2. 분기 조건 $f$개(각 $w\mid\pi_N$마다 하나)를 걸면 $S$의 차원이 얼마나 줄어드는가? (§70.3, 정리 70.3.1)

답: (1) $|\bar G|\cdot e$가 정수 계수를 가지므로 정수성이 보존되고 노름은 $\exp(x^{O(1)})=\exp(o(U))$배밖에 안 커진다. (2) 손실은 $\dfrac{f}{N-1}D_X$ 이하로 거의 없다.

## 2. 배경 지식

### 2.1. 군환의 중심 멱등원

유한군 $G$의 군환 $\mathbb C[G]$에서 기약 표현 $\mathsf V$마다 중심 멱등원 $\frac{\dim\mathsf V}{|G|}\sum_u\mathrm{tr}(u^{-1}\mid\mathsf V)\,u$가 있다(Serre). 그 합이 일반 중심 멱등원이다. 계수에 분모 $|G|$가 있어서 정수 계수가 아니다. 여기에 $|G|$를 곱하면 정수성이 살아난다는 것이 70.1절의 아이디어이다.

### 2.2. 게이지

형식의 값이 $p$-진 정수적인지는 **게이지**(gauge) $\|\omega\|_g$로 잰다. 정수 기저에서의 $p$-진 상한 노름이며, 스칼라 곱 $\|\lambda\omega\|_g=|\eta(\lambda)|_p\|\omega\|_g$, 초거리 부등식 $\|\omega+\omega'\|_g\le\max$, 그리고 $K^\circ$ 작용 불변이다(문제 70.2.2).

## 3. 상세

### 3.1. 중심 멱등원의 정수성 (§70.1)

**문제 70.1.1 (직접 계산).** $S_3$가 $\mathbb C^3$에서 좌표를 치환하고, $\mathbb C^3_0$는 좌표합이 0인 평면(차원 2), $e$는 이 표현의 중심 멱등원이다. 치환 $u$가 $\mathbb C^3$에서 고정하는 좌표 수가 지표이고, $\mathbb C^3_0$에서의 지표는 그보다 1 작다. 항등원은 $3-1=2$, 호환(두 좌표를 바꿈)은 $1-1=0$, 3-사이클은 $0-1=-1$이다. 공식에 $\dim\mathsf V/|G|=2/6$을 곱하면 $6e$의 계수는

$$6e(1)=2\cdot2=4,\qquad6e(\text{transposition})=0,\qquad6e(3\text{-cycle})=2\cdot(-1)=-2.$$

이다. 벡터 $(1,0,0)$에 작용하면 $6e(1,0,0)=4(1,0,0)-2\bigl[(0,1,0)+(0,0,1)\bigr]=(4,-2,-2)$ (3-사이클 두 개가 좌표를 각각 $(0,1,0)$, $(0,0,1)$로 보낸다). 따라서 $e(1,0,0)=(\tfrac23,-\tfrac13,-\tfrac13)$이고 $6e(1,0,0)$의 제곱 길이는 $16+4+4=24$이다. $e$의 계수 $2/3,-1/3$은 3-진 절댓값이 $|1/3|_3=3$으로 정수적이지 않지만, $6e$는 계수가 정수라 절댓값이 1 이하이다.

**문제 70.1.2.** 일반적으로 $u\mapsto|G|e(u)$는 $\dim\le|G|$인 표현의 지표이다. 이 예에서는 $\mathbb C^3_0\oplus\mathbb C^3_0$ (차원 4)의 지표이다($6e(1)=4$ ✓).

**문제 70.1.3.** 중심 멱등원 $e$와 $u\in G$에 대해 모든 $p$와 $\eta:\mathbb C\to\mathbb C_p$에서 $|\eta(|G|e(u))|_p\le1$ (지표 값은 1의 거듭제곱근의 합이므로 대수적 정수), 그리고 모든 $\sigma\in\mathrm{Aut}(\mathbb C)$에서 $|\sigma(e(u))|\le1$ ($|\mathrm{tr}(u\mid\mathsf V)|\le\dim\mathsf V$; $\sigma$를 계수에 적용해도 중심 멱등원이다).

### 3.2. 좋은 이동 (§70.2)

**정의 70.2.1.** $\mathsf p_s:=|\bar G|\,\rho(e_0)\rho(s):H(Y_0)\to T$를 **좋은 이동**(good translate)이라 한다. 정의 68.3.1에 의해 $A_s\varphi=c_Bc_{\rm ss}^{-1}\mathsf p_s(\mathcal P\varphi)$이다. 이동 법칙으로

$$(\Theta_\xi\mathsf p_sz)(g)=\sum_{u\in\bar G}|\bar G|\,e_0(u)\,(\Theta_\xi z)(g\,\widetilde{us}_\xi)$$

(문제 70.2.1; $\rho(e_0)\rho(s)=\sum_ue_0(u)\rho(us)$로 전개).

**정수성(문제 70.2.3).** 각 항 $(\Theta_\xi z)(g\widetilde{us}_\xi)$의 게이지는 $(\Theta_\xi z)(g)$의 게이지와 같고(문제 70.2.2의 $K^\circ$ 불변성), 계수 $|\bar G|e_0(u)$는 문제 70.1.3으로 정수적이다. 초거리 부등식으로 합도 정수적이다. 그래서 $\lambda\Theta_\xi z$가 정수적이면 $\lambda\Theta_\xi\mathsf p_sz$도 정수적이다.

**크기(문제 70.2.4).** $|\sigma(\Theta_1z)(g)|^2\le e^c$이면 삼각부등식과 $|\sigma(e_0(u))|\le1$로 $|\sigma(\Theta_1\mathsf p_sz)(g)|\le\sum_u|\bar G|\cdot|e_0(u)|\cdot e^{c/2}\le|\bar G|^2e^{c/2}$이므로 $\exp(c+O(\log|\bar G|))$이다. 장난감 예(문제 70.2.4의 후반)에서는 $z=(1,0,0)$, $c=0$으로 $6e\,s(1,0,0)$의 좌표가 $\sum_u|6e(u)|=4+0+2\cdot2=8\le|G|^2=36$ 이하이고 최대는 4이다.

**류 수(문제 70.2.5).** 최종 준위 $K_{\rm last}(1)$는 $\pi_M\pi_N$의 주 합동 부분군을 포함하므로 지수가 $(MN)^{2fn^2}$ 이하이고, 정리 69.2.11의 류 수 상계와 합쳐 $\log c(K)\ll fn^2(\log x+\log MN)$이다. 그래서 류 수는 $\exp(x^{O(1)})$이다. 제곱 노름은 류별 점별 제곱 노름의 합(가중치 $\le1$)이므로 $\|\Theta_1y\|_\sigma^2\le\exp(c+x^{O(1)})$.

**$|\bar G|$의 크기(문제 70.2.6).** $|\bar G|$는 $\mathcal N$을 나누고 $\log\mathcal N=x^{O(1)}=o(U)$.

**정리 70.2.2 (좋은 부분).** $|\sigma(\Theta_1z)(g)|^2\le e^c$이면

$$\|\Theta_1\mathsf p_sz\|_\sigma^2\le\exp(c+x^{O(1)})=\exp(c+o(U)),$$

그리고 $\lambda\Theta_\xi z$가 $\eta$에서 정수적이면 $\lambda\Theta_\xi\mathsf p_sz$도 정수적이다.

### 3.3. 분기 형식 (§70.3)

원천 준위 $K_0^X$에 $w\mid\pi_N$마다 스칼라 $z_w$를 붙여 $K^+=\langle K_0^X,z_w\rangle$를 만든다. $N\equiv1\pmod{q_2^2}$이므로 $N$은 $E$에서 완전히 갈라지고 켤레 쌍마다 한 자리 $w$가 있다(Liu의 개수).

**문제 70.3.1.** $K^+$는 자유이고 $C_N=K^+/K_0^X\cong\prod_{w\mid\pi_N}\mathbb F_N^\times$이며 $z_w$의 류가 $w$ 인자를 생성한다.

**문제 70.3.2.** 각 $K^+$-류 위에서 $K_0^X$-류들은 $C_N$-집합으로서 자유이고 추이적이다. 그 위의 원천 형식은 정규 표현 $\otimes$ 원천 가중치 공간이다. 분기 조건은 각 $T_w$에 대해 $(1-T_w)$를 걸어 이 정규 표현에서 자명 지표 성분을 제거하는 것이다. 정규 표현에서 $w$-인자 $\mathbb F_N^\times$ ($N-1$개 지표) 중 자명 지표만 빼므로 비율이 $1-\frac1{N-1}$이다. 그래서

$$\dim S_{\rm ram}=\Bigl(1-\frac1{N-1}\Bigr)^fD_X.$$

**문제 70.3.3.** $f\asymp x^{11}\log x$, $\log N\asymp m\log b$이고 $m\asymp\sqrt x$이므로 $N$이 $b$의 큰 거듭제곱이어서 $f/(N-1)=o(b^{-A})$ (모든 고정된 $A$).

**정리 70.3.1 (분기 형식).** 베르누이 부등식 $(1-t)^f\ge1-ft$로

$$0\le D_X-\dim S_{\rm ram}\le\frac{f}{N-1}D_X=o(b^{-A}D_X).$$

$|J|D_X\ll d_T\log b$인 $J\subseteq\bar G$에 대해 차원 손실 $|J|(D_X-\dim S_{\rm ram})$은 $o(b^{-A}d_T)$이다. 이 결과는 43장 문제 43.4.4에서 번역된 손실을 통제한다. 결론 문제 70.3.3과 문제 68.3.5("$\dim S_{\rm ram}\sim D_X$")를 연결한다.

## 4. 직관과 비유

회사 장부가 어떤 연산으로 "분수" 숫자가 나오면(분모 $|G|$) 정수만 허용하는 서류에서는 문제가 된다. 모든 숫자에 미리 $|G|$를 곱해 두면(좋은 이동) 분수가 사라져 서류가 합법이 되고, 곱한 만큼 금액이 커지지만(노름 증가) 그것은 $\exp(x^{O(1)})$ 정도라 기준 단위 $U$에 비해 무시할 수 있다. 두 번째 이야기는 학생 명단에서 "각 반 번호표 $w$마다 자명 지표 학생 1명씩만" 제외하는 것과 같아서 전체 인원 대비 손실이 $f/(N-1)$로 아주 작다.

## 5. 증명 전체에서의 위치

- 정리 70.2.2는 [제68장](ch068-theorem-a-short-forms.md)의 문제 68.3.4(정리 A(a))에서 사용되고, 95장 문제 95.5.1에서도 쓰인다.
- 정리 70.3.1은 43장(정리 B의 증명), [제68장](ch068-theorem-a-short-forms.md)의 문제 68.3.5(차원 $\sim D_X$)에서 쓰인다.
- 앞 장 [제69장](ch069-free-levels-and-short-bases.md)(자유 준위, 류 수 상계)를 입력으로 하고, 다음 [제71장](ch071-the-seesaw-identity.md)의 시소와 함께 정리 A를 조립한다.

## 6. 믿고 쓰는 것

원문이 "taken as given"으로 명시한 것: 하위 사슬이 이동과 호환된다는 것("읽어 낸 증명"), 정수 바일 가군(고전; [DEP],[Fu]), 69장의 자유 준위 결과. 또 Liu [Liu, Prop. 6.2]의 스칼라 첨가에 의한 개수 결과도 인용한다. Lean 형식화로 `goodProjTranslate`, `normSqAt_goodProjTranslate_le`, `le_finrank_ramifiedSourceForms` 등이 대응한다고 원문이 적는다.

## 7. 여담

- 문제 70.1.1의 $S_3$ 예는 대칭군 $S_3$가 정삼각형의 대칭군이라는 점에서, 좌표합이 0인 평면 $\mathbb C^3_0$이 바로 정삼각형 위에서 작용하는 2차원 표현이다. 그래서 지표가 $(2,0,-1)$ (항등원, 호환, 3-사이클)이고 이 값이 정삼각형의 회전·반사의 자취와 같다.
