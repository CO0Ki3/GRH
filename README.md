# GRH 워크북 해설

> 원문: [GRH via exercises](https://ultronozm.github.io/grh-workbook/) (엮은이 Paul D. Nelson)
> 이 문서 모음은 원문 115개 장과 부록 3개를 **고등학교 미적분 수준**에서 읽을 수 있게 한국어로 풀어 쓴 해설이다.

| 대상 | 디리클레 L-함수에 대한 일반화된 리만 가설(GRH) |
|---|---|
| 증명 주장 | L. Alpöge, 2026년 11월 20일 발표 |
| 원문 형식 | 연습문제 시트 115장 + 부록 3장 (PDF 829쪽) |
| 원문 작성 | AI 에이전트가 쓰고 검토한 초안을 Paul D. Nelson이 엮음 |
| 검증 상태 | **검증 진행 중**. Lean 4 형식화가 공개되어 있으나, 사람이 쓴 재구성 중에는 "불완전하다"고 밝힌 것도 있다 |
| 해설 작성 | AI(Claude)가 원문을 장별로 읽고 작성. 오역·오류가 있을 수 있다 |

## 목차
- [1. 개요](#1-개요)
- [2. 배경: 리만 가설이란](#2-배경-리만-가설이란)
- [3. 증명의 큰 그림](#3-증명의-큰-그림)
- [4. 세 정리](#4-세-정리)
- [5. 어디가 어려운가](#5-어디가-어려운가)
- [6. 검증 현황과 논란](#6-검증-현황과-논란)
- [7. 읽는 법](#7-읽는-법)
- [8. 장별 문서](#8-장별-문서)
- [9. 여담](#9-여담)
- [10. 관련 문서](#10-관련-문서)

## 1. 개요

**일반화된 리만 가설**(Generalized Riemann Hypothesis, GRH)은 소수가 "얼마나 고르게" 퍼져 있는지에 관한 정수론 최대의 미해결 문제 중 하나다. 그 원조인 [리만 가설](https://ko.wikipedia.org/wiki/리만_가설)은 클레이 수학연구소가 2000년에 선정한 7개의 [밀레니엄 문제](https://ko.wikipedia.org/wiki/밀레니엄_문제) 중 하나로, 상금 100만 달러가 걸려 있다.[^1]

2026년 11월 20일, 수학자 L. Alpöge가 디리클레 L-함수에 대한 GRH의 증명을 담은 짧은 노트와 Lean 4 형식화 코드를 공개했다. 원문 워크북은 그 증명을 러시아식 문제집[^2]처럼 "작은 문제를 하나씩 풀다 보면 증명 전체가 손에 잡히도록" 115개 장으로 쪼갠 것이다.

이 해설은 그 115개 장을 다시 한 장씩, 고등학생도 **무엇을 왜 하는지**는 따라올 수 있도록 풀어 쓴 것이다. 솔직히 말하면 대부분의 장은 대학원 이상의 수학을 요구하므로 모든 증명을 고등학생 수준으로 내릴 수는 없다. 대신 각 장마다 (1) 그 장이 전체 증명에서 맡는 역할, (2) 필요한 개념의 직관, (3) 고등학생이 손으로 따라갈 수 있는 가장 쉬운 문제 몇 개의 풀이를 담았다.

## 2. 배경: 리만 가설이란

### 2.1. 소수는 얼마나 고르게 퍼져 있나

소수 2, 3, 5, 7, 11, 13, …은 하나하나 보면 불규칙하지만, 멀리서 보면 놀랍도록 규칙적이다. $x$ 이하의 소수 개수 $\pi(x)$는 대략

$$\pi(x) \approx \int_2^x \frac{dt}{\ln t}$$

이다(**소수 정리**, 1896년 증명). 리만 가설은 이 근사의 **오차**가 대략 $\sqrt{x}$ 정도로 작다는 주장과 같다. 정확히는 모든 $\varepsilon>0$에 대해

$$\left|\pi(x) - \int_2^x \frac{dt}{\ln t}\right| \le C_\varepsilon\, x^{1/2+\varepsilon}.$$

동전을 $x$번 던지면 앞면 개수가 기댓값 $x/2$에서 보통 $\sqrt{x}$ 정도 벗어난다. 리만 가설은 "소수는 동전 던지기만큼 무작위적으로, 그리고 그 이상으로 치우치지 않게 퍼져 있다"는 말이다.

### 2.2. 제타 함수와 영점

리만은 1859년에 이 문제를 함수 하나의 문제로 바꿨다.

$$\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s} = \prod_{p\ \text{소수}} \frac{1}{1-p^{-s}}.$$

오른쪽 곱(**오일러 곱**)이 소수와 제타 함수를 잇는 다리다. $s$를 복소수로 확장하면 $\zeta(s)=0$이 되는 점(**영점**)들이 생기는데, 이 영점의 실수부가 소수 개수 공식의 오차 크기를 정한다. 영점이 실수부 $\tfrac12$인 직선(**임계선**) 위에만 있으면 오차가 $\sqrt{x}$ 정도, 어떤 영점의 실수부가 $\beta>\tfrac12$이면 오차가 $x^\beta$만큼 커진다. 그래서

> **리만 가설**: $\zeta(s)$의 자명하지 않은 영점은 모두 실수부가 $\tfrac12$이다.

### 2.3. "일반화된" 리만 가설

"끝자리가 1인 소수", "4로 나눠 3이 남는 소수"처럼 **등차수열 속의 소수**를 세려면 제타 함수 대신 **디리클레 L-함수**

$$L(s,\chi) = \sum_{n=1}^\infty \frac{\chi(n)}{n^s}$$

를 쓴다. 여기서 $\chi$는 **디리클레 지표**라는, 나머지에 따라 정해지는 주기적인 수열이다.[^3] GRH는 모든 디리클레 L-함수에 대해 같은 주장(영점은 모두 임계선 위)을 하는 것이고, 원조 리만 가설은 $\chi\equiv1$인 특수한 경우다. 즉 이 워크북이 다루는 증명이 옳다면 원조 리만 가설도 함께 증명된다.

GRH는 그 자체로도 중요하지만, 수많은 정리가 "GRH를 가정하면"이라는 조건을 달고 있어서 이것이 풀리면 그 조건들이 한꺼번에 사라진다.

## 3. 증명의 큰 그림

원문 [개요](https://ultronozm.github.io/grh-workbook/20261127T100000--overview__workbook.html)의 "한 문단 요약"을 풀면 다음과 같다.

### 3.1. 1단계: 한쪽만 막으면 된다

먼저 문제를 "소수 위의 합 하나가 **위쪽으로만** 너무 크지 않다"는 부등식으로 바꾼다. 허수 이차체 $K=\mathbb{Q}(\sqrt{-d})$의 지표 $\chi_K$를 써서 나머지 항

$$R_{q_0}(y) = \sum_{\substack{n\le y\\ n\equiv 1\ (\mathrm{mod}\ q_0)}} \Lambda(n)\bigl(1-\chi_K(n)\bigr)\left(\frac1n-\frac1y\right) - \frac{\log y}{\varphi(q_0)} - c$$

를 정의하고, 목표를

$$R_{q_0}(y) \le y^{-1/2+\varepsilon}\qquad(\text{충분히 큰 } y)$$

로 잡는다. 양쪽이 아니라 **한쪽** 부등식만으로 충분한 이유는 **란다우 정리**(Landau's theorem) 덕분이다. 계수가 결국 양수인 함수의 변환은 실수축에서 먼저 특이점을 가져야 한다는 정리인데, 이것을 쓰면 임계선 밖의 영점이 있을 때 모순이 생긴다. ([제1장](part1-target/ch001-zeros-to-ramp-sums.md), [제2장](part1-target/ch002-inert-primes-and-estimate-b.md))

### 3.2. 2단계: 크기 대 나누어떨어짐

증명의 엔진은 아주 오래된 원리다.

> 0이 아닌 정수가 $D$의 배수이면, 그 절댓값은 $D$ 이상이다.

체비쇼프는 1850년경 이 원리로 소수 개수를 제한했다. 이항계수 $\binom{2n}{n}$은 $4^n$보다 작지만 $n$과 $2n$ 사이의 모든 소수로 나누어떨어지므로

$$\prod_{n<p\le 2n} p \;\le\; \binom{2n}{n} \;\le\; 4^n \quad\Longrightarrow\quad \sum_{n<p\le 2n}\log p \le n\log 4.$$

Alpöge의 증명은 이 원리를 거대하게 확장한다. $\binom{2n}{n}$ 자리에 **보형형식들의 그람 행렬식**을 놓고, 그 크기의 상한과 소수 $p$로 나누어떨어지는 정도를 비교한다. ([제5장](part2-method/ch005-slope-method.md), [제6장](part2-method/ch006-stepanov-without-multiplicity.md))

### 3.3. 3단계: 나누어떨어짐은 어디서 오나

$u!$의 소인수분해(르장드르 공식)가 모델이다.

$$\log u! = \sum_{n\le u}\Lambda(n)\left\lfloor\frac un\right\rfloor.$$

이 증명에서 $u!$ 역할을 하는 것은 **복소 곱셈**(complex multiplication, CM)을 갖는 **세타 함수의 도함수**다. 이 도함수들은 $K$에서 분해되지 않는 소수로 아주 잘 나누어떨어지고, 그 나누어떨어지는 정도를 모두 더하면 정확히 위의 $R_{q_0}$에 나오는 소수 합이 된다. 소수가 증명에 들어오는 통로가 바로 여기다. (3부, [제13장](part3-divisibility/ch013-complex-multiplication-and-inert-reduction.md)~[제19장](part3-divisibility/ch019-the-bound-is-attained.md))

### 3.4. 4단계: 사슬과 제곱근

행렬식 하나로는 나머지 항 $R$이 한 번만 나와서 약하다. 그래서 **세타 리프트**(theta lift)라는 변환을 $m$번 이어 붙인 **사슬**을 쓴다. 그러면 나머지가 $m$번 쌓이고($m\cdot\mathrm{rem}$), 대신 오차 비용은 대략 $m^2/x$에 비례해 늘어난다. 둘의 균형은

$$\min_{m>0} A\left(\frac1m + \frac mx\right) = \frac{2A}{\sqrt x}\quad(m=\sqrt x\text{일 때})$$

에서 맞춰지고, 이것이 지수 $-\tfrac12$, 즉 $\sqrt{x}$의 정체다. 산술-기하 평균 부등식 한 줄로 리만 가설의 "1/2"이 나오는 셈이다. ([제8장](part2-method/ch008-the-chain-and-the-square-root.md))

### 3.5. 5단계: 주 부등식

세 정리 A, B, C를 합치면 **주 부등식**

$$(m\,\mathrm{rem})_+ \ll f\,a\,(\log b)^4$$

을 얻고, 양변을 $m\approx\sqrt x$로 나누면 $R_{q_0}(x)\ll x^{-1/2+o(1)}$, 즉 1단계의 목표가 된다. ([제42장](part6-data/ch042-theorem-c-and-the-main-inequality.md))

## 4. 세 정리

| 정리 | 별명 | 하는 일 | 원문 부 |
|---|---|---|---|
| **A** | 짧은 형식 | 리프트한 결과의 "길이"가 작은 정수 형식들이 충분히 있다 (크기의 **상한**) | 8부 (68~88장) |
| **B** | 충분한 형식 | 하나의 사상을 몇 번만 이동시켜도 목표 공간을 거의 다 채운다 (2차 모멘트) | 7부 (43~67장) |
| **C** | 하한 | 목표 공간을 거의 채우는 가족은 행렬식이 너무 작을 수 없다 (크기의 **하한**, "0 아닌 정수는 절댓값 1 이상"의 대용품) | 9부 (89~115장) |

A와 B로 "작은데 많은" 벡터들을 얻고, C가 "많으면 작을 수 없다"고 말한다. 이 충돌에서 나머지 항 $\mathrm{rem}$이 클 수 없다는 결론이 나온다.

## 5. 어디가 어려운가

원문 개요에 따르면 비교 단계(주 부등식에서 목표로 가는 것)는 초등적이고, 어려움은 세 정리에 몰려 있다.

- **C**에서: 각 소수마다 고른 꼬임(twist)이 $m$개 리프트 전부에 대해 사영의 분모와 헤케 L-값의 비를 동시에 통제해야 한다.
- **B**에서: 2차 모멘트가 "대충 맞는 크기"인 것으로는 부족하고, 차원이 강제하는 값과 **거의 같아야** 한다.
- **A**와 **C**에서: 도함수의 나누어떨어짐을 여러 변수에서 동시에 제한해야 하고, 그 제한이 **실제로 달성되는** 형식이 존재해야 한다.
- **C**에서: 사슬의 행렬식을 인수분해해 주는 리프트 사이의 항등식들(시소, 교환, 삼각형 항등식).

또한 원문은 상당수의 입력을 "믿고 쓰는 것"(taken on trust)으로 명시한다. 갈루아 표현, 갈루아 코호몰로지, 실수 유니터리 군의 이산 계열 등 고전적 결과도 있고, Lean 코드에서 읽어 온 진술도 있다.

## 6. 검증 현황과 논란

- 증명에는 Lean 4 형식화가 딸려 있다. Lean 커뮤니티가 관리하는 저장소가 있고, 2026년 11월 25일부터 그 main 브랜치는 L. Sernau가 Anthropic·Claude와 함께 만든 **더 짧은 재작성본**을 기반으로 한다. 원문 6~9부는 이 재작성본을 따른다.
- 여러 사람이 자연어 해설을 내놓았다. 그중 **R. Di의 재구성은 "증명이 불완전하다"고 명시**하고 있고, 부록 시리즈에서 인용하는 한 자료는 "사람이 확인한 적 없다"고 밝힌다.
- 원문 워크북 자체도 "AI 에이전트가 쓰고 검토한 초안"이다.

**형식 검증(Lean)이 통과했다는 것**과 **진술이 원래 문제를 정확히 표현했는지, 공리 외의 가정이 숨어 있지 않은지**는 별개의 문제다. 이 해설은 증명이 옳은지 판정하지 않으며, 각 장의 내용을 "원문이 이렇게 주장한다"는 관점에서 설명한다.

## 7. 읽는 법

- **빠르게 전체를 보고 싶다면**: 원문 개요가 제안하는 "직행 경로"를 따른다. [제1장](part1-target/ch001-zeros-to-ramp-sums.md) → [제2장](part1-target/ch002-inert-primes-and-estimate-b.md) → [제3장](part1-target/ch003-galois-fourier-and-averaging.md) → [제37장](part6-data/ch037-the-data.md) → [제42장](part6-data/ch042-theorem-c-and-the-main-inequality.md) → 정리 A([제68장](part8-theorem-a/ch068-theorem-a-short-forms.md)), B([제43장](part7-theorem-b/ch043-bessel-poincare-series-and-their-gram-operators.md)), C([제89장](part9-theorem-c/ch089-theorem-c.md)).
- **고등학생이 가장 즐길 만한 장**: [제5장](part2-method/ch005-slope-method.md)(체비쇼프의 트릭), [제8장](part2-method/ch008-the-chain-and-the-square-root.md)(왜 $\sqrt x$인가), [제14장](part3-divisibility/ch014-one-cm-determinant.md)(4로 나눈 나머지별 소수), [제1장](part1-target/ch001-zeros-to-ramp-sums.md)(영점과 소수 합).
- **블랙박스 장**(33~36, 45장)은 "이런 걸 믿고 쓴다" 정도로 훑고 넘어가도 된다.
- 7부(43~67장)는 해석학적 계산이 매우 길다. 정리 B의 진술만 확인하고 넘어가도 전체 흐름에는 지장이 없다.

## 8. 장별 문서

각 장의 체감 난이도와 자세한 내용은 해당 문서에 있다.



### 제1부. 목표

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제1장 | [영점에서 한쪽 부등식으로](part1-target/ch001-zeros-to-ramp-sums.md) | 소수 합의 한쪽 상한이 GRH를 함의하는 환원 |
| 제2장 | [분해되지 않는 소수와 d의 선택](part1-target/ch002-inert-primes-and-estimate-b.md) | 꼬인 L-함수에 영점이 없는 소수 d의 존재 |
| 제3장 | [자리, 가중치, 그리고 나머지](part1-target/ch003-galois-fourier-and-averaging.md) | 자리 위의 합을 나머지 R(x)로 환원하는 항등식 |
| 제4장 | [구에서 고른 자리들](part1-target/ch004-columns-from-a-sphere.md) | Behrend식 구 구성으로 고른 빽빽하고 성긴 자리 |

### 제2부. 방법

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제5장 | [크기 대 나누어떨어짐](part2-method/ch005-slope-method.md) | 크기 대 나누어떨어짐: 체비쇼프에서 높이까지 |
| 제6장 | [중복도 없는 스테파노프](part2-method/ch006-stepanov-without-multiplicity.md) | 행렬식 하나로 지겔 영점을 배제하는 모형 |
| 제7장 | [소수마다 다른 꼬임](part2-method/ch007-a-twist-for-each-prime.md) | 소수마다 다른 꼬임으로 재는 행렬식 비교 |
| 제8장 | [사슬과 제곱근](part2-method/ch008-the-chain-and-the-square-root.md) | 사슬 길이 m의 예산 x/m+m에서 나오는 제곱근 |
| 제9장 | [몇 개의 이동만으로 생성하기](part2-method/ch009-rank-lemma-and-zero-estimate.md) | 2차 모멘트로 몇 개의 이동이 공간을 생성함 |
| 제10장 | [푸앵카레 급수와 거의 직교성](part2-method/ch010-poincare-series-and-near-orthogonality.md) | 푸앵카레 급수의 거의 직교성과 페테르손 공식 |

### 제3부. 분해되지 않는 소수에서의 나누어떨어짐

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제11장 | [복소 토러스, 세타 함수, 주기](part3-divisibility/ch011-elliptic-curves-for-the-proof.md) | 렘니스케이트 격자, 세타 함수, 주기 |
| 제12장 | [포크 모형과 세타 얽힘 사상](part3-divisibility/ch012-fock-model-and-theta-intertwiners.md) | 격자를 바꾸는 얽힘 사상과 가우스 합 상수 |
| 제13장 | [복소 곱셈과 분해되지 않는 소수에서의 환원](part3-divisibility/ch013-complex-multiplication-and-inert-reduction.md) | CM 곡선이 비분해 소수에서 초특이가 되는 과정 |
| 제14장 | [CM 행렬식 하나: 4를 법으로 한 메르텐스 정리](part3-divisibility/ch014-one-cm-determinant.md) | 행렬식 하나로 증명하는 4를 법으로 한 메르텐스 정리 |
| 제15장 | [초특이 소수에서의 불변 미분](part3-divisibility/ch015-supersingular-theta-divisibility.md) | 렘니스케이트 도함수의 p-나누어떨어짐 |
| 제16장 | [등방 평면](part3-divisibility/ch016-the-isotropic-plane.md) | 등방 평면과 p≡3 (mod 8)에서의 추가 이득 |
| 제17장 | [높이 2인 형식군 위의 쌍](part3-divisibility/ch017-pairings-on-a-formal-group-of-height-two.md) | 높이 2 형식군의 쌍과 나누어떨어짐 계산 |
| 제18장 | [트리 위 헤케 작용소의 비퇴화성](part3-divisibility/ch018-hecke-nondegeneracy-on-the-tree.md) | 트리 위 헤케 작용소의 여길이를 이항계수로 |
| 제19장 | [상한은 실제로 달성된다](part3-divisibility/ch019-the-bound-is-attained.md) | 나누어떨어짐 상한은 더 개선될 수 없다 |

### 제4부. 크기, 주기, 개수

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제20장 | [크로네커 극한 공식과 촐라–셀베르그](part4-sizes/ch020-kronecker-limit-and-chowla-selberg.md) | 크로네커 극한 공식과 촐라–셀베르그 공식 |
| 제21장 | [질량과 형식의 개수](part4-sizes/ch021-definite-theta-lifts.md) | 에르미트 격자의 질량과 형식의 개수 |
| 제22장 | [가장 작은 경우의 지겔–베유 공식](part4-sizes/ch022-siegel-weil-in-the-smallest-case.md) | 격자 평균의 세타 급수는 아이젠슈타인 급수 |
| 제23장 | [정부호 세타 리프트와 노름](part4-sizes/ch023-definite-theta-lifts-and-norms.md) | 정부호 세타 리프트의 정의와 노름 |
| 제24장 | [헤케 작용소와 세타 리프트](part4-sizes/ch024-hecke-operators-and-theta-lifts.md) | 이웃 격자 합과 헤케 작용소의 교환 관계 |
| 제25장 | [분해되는 자리에서의 헤케 전달](part4-sizes/ch025-hecke-transfer-at-a-split-place.md) | 분해 자리에서 리프트가 헤케 다항식을 옮긴다 |
| 제26장 | [사슬을 따라 전해지는 나누어떨어짐](part4-sizes/ch026-divisibility-along-the-chain.md) | 사슬 시작의 이득이 합성 리프트 전체로 전해진다 |

### 제5부. 분모와 합동

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제27장 | [분모와 스티켈베르거 원소](part5-congruences/ch027-denominators-and-sha.md) | 분모의 비용과 스티켈베르거 원소 |
| 제28장 | [홀수 테이트 꼬임](part5-congruences/ch028-tate-twists-and-sha.md) | 홀수 테이트 꼬임과 홀수 코사이클 모듈 |
| 제29장 | [가우스 합으로 본 홀수 류](part5-congruences/ch029-the-minus-part-by-gauss-sums.md) | 가우스 합으로 홀수 류의 길이를 누른다 |
| 제30장 | [합동 모듈](part5-congruences/ch030-congruence-modules.md) | 사영의 분모를 합동 모듈로 잰다 (691) |
| 제31장 | [아이젠슈타인 합동과 셀머 류](part5-congruences/ch031-eisenstein-congruences-and-selmer-classes.md) | 아이젠슈타인 합동에서 셀머 류를 만든다 |
| 제32장 | [유사지표와 길이 상한](part5-congruences/ch032-pseudocharacters-and-the-length-bound.md) | 대각합만으로 합동의 길이를 셀머 길이로 제한 |
| 제33장 | [블랙박스: 고유형식의 갈루아 표현](part5-congruences/ch033-galois-representations-black-box.md) | 고유형식의 갈루아 표현이라는 블랙박스 입력 |
| 제34장 | [블랙박스: 수체의 갈루아 코호몰로지](part5-congruences/ch034-black-box-galois-cohomology-of-number-fields.md) | 갈루아 코호몰로지 고전 정리와 그린버그-와일스 |
| 제35장 | [블랙박스: 결정 격자와 ℓ 위의 조건](part5-congruences/ch035-black-box-crystalline-lattices-and-the-condition-above-l.md) | 결정 격자의 코사이클 계수와 쌍대성 |
| 제36장 | [블랙박스: 고유형식의 갈루아 표현 II](part5-congruences/ch036-black-box-galois-representations-of-eigenforms-ii.md) | ℓ 위 비교와 테일러-와일스 자리 |

### 제6부. 데이터, 공간, 주 부등식

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제37장 | [데이터](part6-data/ch037-the-data.md) | 사슬 길이 √x를 위한 모든 매개변수 정의 |
| 제38장 | [데이터의 존재](part6-data/ch038-existence-of-the-data.md) | 데이터가 모든 큰 x에 존재함 |
| 제39장 | [자리, 가중치, 틀 잡힌 공간](part6-data/ch039-spaces-forms-and-twists.md) | 에르미트 공간·틀·가중치·게이지의 정의 |
| 제40장 | [원천 형식, 목표 형식, 꼬임](part6-data/ch040-source-forms-target-forms-and-twists.md) | 원천 형식, 목표 형식, 꼬임의 정의 |
| 제41장 | [세타 리프트와 목표 격자](part6-data/ch041-theta-lifts-and-the-target-lattice.md) | 세타 리프트 사슬과 목표 격자 |
| 제42장 | [주 부등식](part6-data/ch042-theorem-c-and-the-main-inequality.md) | 정리 A·B·C로 주 부등식, 그리고 GRH |

### 제7부. 정리 B: 충분한 형식

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제43장 | [정리 B: 충분한 형식](part7-theorem-b/ch043-bessel-poincare-series-and-their-gram-operators.md) | 정리 B: 몇 개의 이동 사본으로 목표 공간 생성 |
| 제44장 | [두 번 펼치기: 유리점 위의 합으로서의 그람 작용소](part7-theorem-b/ch044-unfolding-twice-gram-operators-as-sums-over-rational-points.md) | 푸앵카레 급수를 두 번 펼쳐 그람 작용소 계산 |
| 제45장 | [블랙박스: 이산 계열과 대각합 비교](part7-theorem-b/ch045-black-box-discrete-series-and-the-comparison-of-traces.md) | 이산 계열과 대각합 비교 (블랙박스) |
| 제46장 | [실수 자리의 베셀 함수](part7-theorem-b/ch046-a-bessel-function-at-a-real-place.md) | 실수 자리 베셀 함수의 구성과 정규화 |
| 제47장 | [살아남는 항: 지표, 소행렬식, 합동 절약](part7-theorem-b/ch047-which-terms-survive-characters-minors-and-the-gain-at-the-level.md) | 지표가 어긋나는 항의 소거와 합동 절약 |
| 제48장 | [크기, 합동 절약, 개수: 나머지 항들](part7-theorem-b/ch048-size-gain-and-count-the-remaining-terms.md) | 남은 항의 크기·절약·개수 |
| 제49장 | [판별식이 작은 격자: 지겔 보조정리와 높이 제타 함수](part7-theorem-b/ch049-lattices-of-small-discriminant.md) | 지겔 보조정리로 작은 판별식 격자 세기 |
| 제50장 | [한 층을 지나는 틀](part7-theorem-b/ch050-a-frame-through-one-floor.md) | 한 층 궤도의 불변 측도와 푸리에 부등식 |
| 제51장 | [이차 곡면 단면과 층 궤도](part7-theorem-b/ch051-quadric-slices-and-descent.md) | 이차 곡면 단면의 푸리에 감쇠 |
| 제52장 | [공통 성분을 따른 하강](part7-theorem-b/ch052-descent-along-a-common-entry.md) | 공통 성분을 푸리에 변환하면 한 층 아래 형식이 된다 |
| 제53장 | [두 틀의 깊이와 변위](part7-theorem-b/ch053-depth-and-two-frames.md) | 두 틀에 공통 짧은 리프트가 있으면 위치 차이가 작다 |
| 제54장 | [한 틀·두 틀 모멘트](part7-theorem-b/ch054-one-and-two-frame-moments.md) | 두 틀 상관의 곱 적분을 한 틀 노름으로 누른다 |
| 제55장 | [한 위치에서의 푸리에 이득과 깊이 이득](part7-theorem-b/ch055-gains-and-shells.md) | 한 위치에서 깊이·푸리에 이득 세 가지를 공급한다 |
| 제56장 | [껍질 합과 머리 가중치](part7-theorem-b/ch056-shell-sums-and-head-weights.md) | 위치를 껍질로 나눠 이득이 합에서 살아남게 한다 |
| 제57장 | [실수 차트와 깊이 모멘트](part7-theorem-b/ch057-the-real-place-from-a-sphere-to-the-bessel-degree.md) | 실수 자리에서 크기·모멘트·컷 가정을 확인한다 |
| 제58장 | [실수 층 상한과 최종 그람 행렬](part7-theorem-b/ch058-real-floor-bounds-and-terminal-gram-matrix.md) | 실수 바닥 한계와 종단 그람 행렬의 양의 준정부호성 |
| 제59장 | [유한 자리의 자유 정수 좌표](part7-theorem-b/ch059-free-integral-coordinates-at-the-finite-places.md) | 유한 자리 정수 좌표 확보, 상관 비소멸은 합동을 함의 |
| 제60장 | [유한 깊이 모멘트와 층 상한](part7-theorem-b/ch060-finite-depth-moments-and-floor-bounds.md) | 유한 자리 깊이 모멘트와 정규화 바닥 한계 |
| 제61장 | [합동 질량과 고정자로 얻는 절약](part7-theorem-b/ch061-congruence-mass-and-the-saving-from-a-fixer.md) | 바닥 질량 계산과 고정자가 주는 절약 |
| 제62장 | [마지막 올과 그 그람 행렬](part7-theorem-b/ch062-the-last-fiber-and-its-gram-matrix.md) | 마지막 성분의 푸리에 적분이 앞 층을 되살린다 |
| 제63장 | [마지막 성분을 고정한 유리 블록](part7-theorem-b/ch063-rational-blocks-at-a-fixed-last-entry.md) | 유리 블록 제곱합을 그람 행렬로 누른다 |
| 제64장 | [열린 세포와 지겔 공식](part7-theorem-b/ch064-the-open-cell-siegels-formula-and-poisson-summation.md) | 지겔 공식으로 열린 세포의 모멘트 계산 |
| 제65장 | [성분들에 대한 체](part7-theorem-b/ch065-the-sieve-over-the-entries.md) | 푸아송 합산으로 머리 합의 점화식 |
| 제66장 | [양의 형과 부트스트랩: 2차 모멘트](part7-theorem-b/ch066-positive-type-and-the-bootstrap-the-second-moment.md) | 양의 형과 부트스트랩으로 2차 모멘트 완성 |
| 제67장 | [좋은 형식과 목표 공간의 개수](part7-theorem-b/ch067-good-forms-and-the-count-of-the-target.md) | 좋은 형식의 거의 등거리성과 목표 차원 상한 |

### 제8부. 정리 A: 짧은 형식

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제68장 | [정리 A: 짧은 형식](part8-theorem-a/ch068-theorem-a-short-forms.md) | 정리 A: 짧은 리프트를 갖는 형식이 생성한다 |
| 제69장 | [자유 레벨과 짧은 기저](part8-theorem-a/ch069-free-levels-and-short-bases.md) | 자유 레벨과 짧은 기저로 짧은 형식 생성 |
| 제70장 | [좋은 부분과 분기 형식](part8-theorem-a/ch070-the-good-part-and-the-ramified-forms.md) | 좋은 부분의 정수성과 분기 형식의 차원 손실 |
| 제71장 | [시소 항등식](part8-theorem-a/ch071-the-seesaw-identity.md) | 정부호 사슬로 갈아타는 시소 항등식 |
| 제72장 | [세타 리프트를 통한 베셀 주기의 전달](part8-theorem-a/ch072-transferring-a-bessel-period-through-a-theta-lift.md) | 리프트 한 번이 베셀 주기를 옮긴다 |
| 제73장 | [리프트 두 개씩](part8-theorem-a/ch073-two-lifts-at-a-time.md) | 리프트를 두 개씩 묶어 정부호 계수로 |
| 제74장 | [단계 격자와 분기 형식](part8-theorem-a/ch074-lattices-cuts-and-the-ramified-forms.md) | 단계 격자의 상한과 분기 형식의 소멸 |
| 제75장 | [절단과 시소 텐서](part8-theorem-a/ch075-cuts-and-the-seesaw-tensor.md) | 절단과 중복도로 시소 텐서를 만든다 |
| 제76장 | [시소 텐서: 이동된 진공, 붙이기, 단위](part8-theorem-a/ch076-the-seesaw-tensor-translated-vacua-gluing-and-the-unit.md) | 시소 텐서의 분모와 0이 아닌 스칼라 |
| 제77장 | [합성 리프트의 나누어떨어짐](part8-theorem-a/ch077-divisibility-of-the-composite-lift.md) | 소수별 이득과 손실로 본 합성 리프트의 나누어떨어짐 |
| 제78장 | [개수 세기: 합동, 방향, 계승](part8-theorem-a/ch078-the-count-congruences-directions-and-factorials.md) | 계승의 이득 대 결합의 손실로 제트 값 하한 |
| 제79장 | [작은 비분해 소수에서의 리프트 하나](part8-theorem-a/ch079-one-lift-at-a-small-non-split-prime.md) | 리프트 하나의 단계 상한과 평균 이득 비교 |
| 제80장 | [리프트 하나의 핵](part8-theorem-a/ch080-the-kernel-of-one-lift.md) | 세타 핵 하나의 게이지 상한을 제트로 증명 |
| 제81장 | [비분해 소수에서 세타 도함수의 표준형](part8-theorem-a/ch081-the-normal-form-of-theta-derivatives-at-a-non-split-prime.md) | CM 곡선 하나에서 세타 함수의 인수분해 |
| 제82장 | [틀과 결합: 모든 자리에서의 표준형](part8-theorem-a/ch082-frames-and-couplings-the-normal-form-at-all-places.md) | 틀로 모든 자리의 표준형과 결합을 구성 |
| 제83장 | [예외 소수: 만점 표시](part8-theorem-a/ch083-exceptional-primes-a-full-mark.md) | 예외 소수의 충돌을 헤케 작용소로 제거 |
| 제84장 | [헤케 작용소는 거의 전사다](part8-theorem-a/ch084-a-hecke-operator-is-nearly-onto.md) | 헤케 작용소가 거의 전사임을 여길이로 증명 |
| 제85장 | [최소항과 피에리 부등식](part8-theorem-a/ch085-least-terms-and-pieris-inequalities.md) | 다항식 최소항에 대한 피에리 부등식 |
| 제86장 | [행렬 다항식 위의 평균](part8-theorem-a/ch086-an-average-on-matrix-polynomials.md) | 높은 항을 죽이는 불변 평균 구성 |
| 제87장 | [레벨 소수와 분기 형식](part8-theorem-a/ch087-the-level-prime-and-the-ramified-forms.md) | 레벨 소수에서의 손실과 분기 형식 |
| 제88장 | [합성 리프트의 크기](part8-theorem-a/ch088-the-size-of-the-composite-lift.md) | 합성 리프트의 크기 상한 |

### 제9부. 정리 C: 하한

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 제89장 | [정리 C](part9-theorem-c/ch089-theorem-c.md) | 그람 행렬식의 하한, 정리 C |
| 제90장 | [사슬의 행렬식](part9-theorem-c/ch090-the-determinant-of-a-chain.md) | 사슬 행렬식의 인수분해 |
| 제91장 | [리프트 하나의 노름](part9-theorem-c/ch091-the-norm-of-one-lift.md) | 리프트 하나의 노름은 헤케 급수다 |
| 제92장 | [같은 중복도](part9-theorem-c/ch092-equal-multiplicities.md) | 헤케 대각합이 같으면 차원과 특성다항식이 같다 |
| 제93장 | [교환 항등식](part9-theorem-c/ch093-the-exchange-identity.md) | 두 세타 적분의 비는 L-값의 곱 |
| 제94장 | [제곱과 삼각형](part9-theorem-c/ch094-squares-and-the-triangle.md) | 사슬의 그람 작용소를 삼각형으로 환원 |
| 제95장 | [꺾임과 보조 형식](part9-theorem-c/ch095-turns-and-the-auxiliary-forms.md) | 경로를 꺾어 보조 형식을 만든다 |
| 제96장 | [리프트 하나의 비용](part9-theorem-c/ch096-the-cost-of-one-lift.md) | 리프트 하나의 행렬식 비는 높이가 작다 |
| 제97장 | [압축과 가짜 리프트](part9-theorem-c/ch097-compressions-and-false-lifts.md) | 압축 행렬식과 가짜 리프트 |
| 제98장 | [비교 작용소](part9-theorem-c/ch098-the-comparison-operator.md) | 붙이기 사상으로 만드는 비교 작용소 |
| 제99장 | [곱이 생성한다: 봉우리, 고립, 원 평균](part9-theorem-c/ch099-products-span.md) | 곱이 생성한다: 공통 주기로 좋은 형식을 감지 |
| 제100장 | [리프트 노름으로서의 헤케 값](part9-theorem-c/ch100-hecke-values-as-norms-of-lifts.md) | 헤케 값은 리프트의 노름이다 |
| 제101장 | [여러 자리에서 상한이 달성된다](part9-theorem-c/ch101-the-bound-is-attained-at-many-places.md) | 나누어떨어짐 상한이 모든 소수에서 달성됨 |
| 제102장 | [시험 형식과 헤케 비의 높이](part9-theorem-c/ch102-test-forms-and-the-height-of-a-hecke-ratio.md) | 시험 형식으로 헤케 비의 높이를 제한 |
| 제103장 | [리프트로의 사영의 분모](part9-theorem-c/ch103-denominators-of-projections-to-lifts.md) | 리프트로의 사영의 분모와 정리 상한 |
| 제104장 | [사영 정리하기: 두 개의 류](part9-theorem-c/ch104-clearing-a-projection-two-classes.md) | 류가 둘인 모형: 분모 5와 합동 |
| 제105장 | [국소 손실과 성긴 자리](part9-theorem-c/ch105-the-local-loss-and-the-sparse-places.md) | 국소 손실의 소수 합은 예산보다 훨씬 작다 |
| 제106장 | [길이로 제한되는 합동](part9-theorem-c/ch106-congruences-bounded-by-lengths.md) | 코사이클 길이로 합동 지수를 제한 |
| 제107장 | [정리 작용소의 비용](part9-theorem-c/ch107-the-cost-of-a-clearing-operator.md) | 정리 작용소 고유값의 비용 상한 |
| 제108장 | [보조 소수: 비용 없는 짝수 류](part9-theorem-c/ch108-auxiliary-primes-even-classes-at-no-cost.md) | 보조 소수 삼각형으로 짝수 류를 비용 없이 처리 |
| 제109장 | [보조 자리 하나에서의 작용소](part9-theorem-c/ch109-the-operator-at-one-auxiliary-place.md) | 보조 자리 하나에서의 작용소 구성 |
| 제110장 | [합동이 적은 꼬임](part9-theorem-c/ch110-twists-with-few-congruences.md) | 셀머 길이와 L-값 비를 함께 줄이는 꼬임 선택 |
| 제111장 | [여러 다항식에 대한 1의 거듭제곱근](part9-theorem-c/ch111-roots-of-unity-for-many-polynomials.md) | 여러 다항식을 1의 거듭제곱근에서 동시에 작게 |
| 제112장 | [다항식 값으로서의 길이](part9-theorem-c/ch112-lengths-as-values-of-polynomials.md) | 셀머 길이를 다항식 값으로 환원 |
| 제113장 | [묶인 소수](part9-theorem-c/ch113-tied-primes.md) | 레벨과 무관한 개수의 묶인 소수와 길이 상한 |
| 제114장 | [헤케 값의 스티켈베르거 계](part9-theorem-c/ch114-a-measure-for-hecke-values.md) | 헤케 L-값 비를 군환 원소의 값으로 변환 |
| 제115장 | [표현에서 셀머 자료로](part9-theorem-c/ch115-from-a-representation-to-a-selmer-datum.md) | 표현에서 셀머 자료로, 꼬임 정리 조립 |

### 부록

S1·S2는 유한체 위에서 같은 아이디어를 보여 주는 동기 부여용 시트로 증명에 쓰이지 않는다. S3는 CM 행렬식 계열의 곁가지로, 제14장에서 참고로 인용된다.

| 장 | 제목 | 한 줄 요약 |
|---|---|---|
| 부록 S1 | [곡선에 대한 리만 가설의 부호만 쓰는 증명](side-series/s1-sign-only-proof-for-curves.md) | 부호만으로 곡선의 리만 가설을 보이는 모형 |
| 부록 S2 | [부호만 쓰는 방법으로 얻는 들리뉴 상한](side-series/s2-deligne-bound-by-the-sign-only-method.md) | 부호 방법을 들리뉴 상한으로 확장 |
| 부록 S3 | [렘니스케이트 사인의 한켈 행렬식](side-series/s3-hankel-determinants-of-the-lemniscatic-sine.md) | 한켈 행렬식으로 L'/L(1,χ)의 상한을 얻는 모형 |

## 9. 여담

- 원문 워크북의 형식은 오니시크(Onishchik)와 빈베르크(Vinberg)의 『리 군과 대수군』(1990)의 문제 연쇄 방식에서 영감을 받았다고 밝힌다. 정리를 바로 증명하는 대신, 작은 문제들을 차례로 풀다 보면 정리가 저절로 증명되어 있는 구성이다.
- 증명의 핵심 원리인 "크기 대 나누어떨어짐"은 체비쇼프(1850년경)까지 거슬러 올라가는 고전적 아이디어다. 유한체 위 곡선의 리만 가설에 대한 **스테파노프 방법**(1969)과 그것을 다듬은 **봄비에리**의 증명도 같은 계열이며, 원문 제8장과 부록 S1에서 다룬다.
- 리만 가설의 지수 $\tfrac12$이 이 증명에서는 산술-기하 평균 부등식 $\frac1m+\frac mx\ge\frac{2}{\sqrt x}$로 나온다. 물론 그 앞뒤에 829쪽이 붙어 있다.
- 원문 사이트는 각 문제마다 풀이를 적고 AI 피드백을 받을 수 있는 기능을 제공한다.

## 10. 관련 문서

- [원문: GRH via exercises](https://ultronozm.github.io/grh-workbook/)
- [원문 개요(Overview)](https://ultronozm.github.io/grh-workbook/20261127T100000--overview__workbook.html)
- [원문 흐름도(Flowchart)](https://ultronozm.github.io/grh-workbook/flowchart.html)
- [리만 가설 (위키백과)](https://ko.wikipedia.org/wiki/리만_가설)
- [밀레니엄 문제 (위키백과)](https://ko.wikipedia.org/wiki/밀레니엄_문제)

[^1]: 단, 클레이 연구소의 규정상 상금은 증명이 출판되고 일정 기간 학계의 검증을 거친 뒤에야 지급된다. 이 증명은 2026년 12월 현재 검증 중이다.
[^2]: 원문은 오니시크와 빈베르크의 문제 연쇄 방식을 직접 언급한다.
[^3]: 예를 들어 4를 법으로 하는 지표는 $\chi(n)=1$ ($n\equiv1$), $-1$ ($n\equiv3$), $0$ ($n$ 짝수)이다. $L(s,\chi)=1-\frac1{3^s}+\frac1{5^s}-\frac1{7^s}+\cdots$이고, $s=1$에서 이 값은 라이프니츠 급수 $\pi/4$다.
