# TurboQuant × WhatAp 모니터링: POC 기획

> **목표**: TurboQuant의 벡터 양자화 기술을 WhatAp 모니터링 데이터에 적용하는 방법을 정리하고, whatapCli를 이용해 POC를 진행한다.

---

## 1. WhatAp 데이터에서 "벡터"는 뭐가 될 수 있을까?

TurboQuant은 **고차원 벡터를 압축**하는 기술이야. 그러면 WhatAp 모니터링에서 "벡터"로 만들 수 있는 게 뭐가 있을까?

### 시나리오 A: 서버 상태 스냅샷 벡터

특정 시점에 서버 하나의 상태를 벡터 하나로 만들 수 있어:

```
서버 상태 벡터 = [TPS, 응답시간, CPU, 메모리, 에러수, SQL수, SQL시간, 액티브TX, ...]
```

whatapCli의 `spot` 명령으로 실시간으로 가져올 수 있는 데이터:
```bash
whatap spot --pcode <P> --keys tps,resp_time,cpu,mem_usage,active_txn,error_count,sql_count,sql_time
```

**벡터 차원**: 8~50차원 (메트릭 수에 따라)
**데이터 양**: 서버 1000대 × 5초 간격 × 하루 = 1,728만 벡터/일

### 시나리오 B: 시계열 윈도우 벡터

최근 N초(예: 60초)의 메트릭 시계열을 하나의 벡터로 만들어:

```
시계열 벡터 = [TPS_t1, TPS_t2, ..., TPS_t60, CPU_t1, ..., CPU_t60]
```

whatapCli의 `stat query`로 가져올 수 있어:
```bash
whatap stat query --pcode <P> --category app_counter --field tps --duration 1m
```

**벡터 차원**: 메트릭 5개 × 60초 = 300차원
**용도**: 패턴 매칭, 이상 탐지

### 시나리오 C: 트랜잭션/네트워크 요청 벡터

개별 HTTP 요청의 타이밍 정보를 벡터로:

```
요청 벡터 = [dns_time, connect_time, ssl_time, waiting_time, receive_time,
             duration, status_code, resource_size]
```

모바일 앱의 네트워크 span 데이터에서 추출 가능.

**벡터 차원**: 8~20차원
**데이터 양**: 앱 사용자 10만명 × 하루 요청 100회 = 1,000만 벡터/일

### 시나리오 D: 로그/에러 임베딩 벡터

에러 메시지나 스택트레이스를 텍스트 임베딩 모델로 벡터화:

```bash
whatap log search --pcode <P> --level ERROR --duration 1h
```

**벡터 차원**: 768~1536차원 (임베딩 모델에 따라)
**용도**: "이 에러랑 비슷한 과거 에러 찾기"

---

## 2. 어디에 TurboQuant을 쓸 수 있을까?

### 활용 1: 이상 탐지 (Anomaly Detection) - 가장 임팩트 큼

**문제**: 서버 1000대의 상태를 매초 모니터링하면서 "비정상"을 찾고 싶어.

**기존 방식**: 임계치 기반 ("CPU > 80%면 알림")
- 한계: "CPU 70% + 메모리 90% + TPS 급감"처럼 **복합 패턴**을 잡기 어려움

**TurboQuant 방식**:
1. 정상 상태 벡터들을 수집 (과거 1주일 데이터)
2. TurboQuant으로 **3.5비트로 압축**해서 저장
3. 실시간으로 들어오는 벡터와 **nearest neighbor** 비교
4. 가장 가까운 정상 벡터와의 거리가 임계치 이상이면 → 이상!

**TurboQuant의 장점**:
- 정상 패턴 DB 크기 **4.5배 축소** (RAM 절약)
- 새로운 서버가 추가돼도 **재학습 없이 바로 적용** (온라인!)
- 내적 기반 비교가 **편향 없음** → 오탐/미탐 줄어듦

### 활용 2: 유사 장애 검색 - 빠른 원인 파악

**문제**: "지금 장애 패턴이 과거에 있었나? 그때 원인이 뭐였지?"

**흐름**:
1. 현재 장애 상태를 시계열 벡터로 만들어 (최근 5분)
2. 과거 장애 시점들의 벡터 DB에서 **가장 비슷한 패턴** 검색
3. "2주 전 화요일 오후 3시에 비슷한 패턴 발생, 원인: DB 커넥션 풀 고갈"

**TurboQuant의 장점**:
- 과거 장애 벡터 수만 개를 **메모리에 상주** 가능 (압축 덕분)
- 검색 속도: 즉시 (준비 시간 0)

### 활용 3: 메트릭 저장 압축 - 비용 절감

**문제**: 서버 1000대 × 메트릭 100개 × 5초 간격 = 하루 17억 데이터포인트

**TurboQuant 적용**:
- 시계열 윈도우(60초)를 벡터로 만들어서 3.5비트로 압축
- 16비트 → 3.5비트 = **저장 비용 78% 절감**
- 압축 후에도 패턴 비교(내적)가 정확하니 분석에 문제 없음

### 활용 4: 모바일 앱 크래시 분류

**문제**: 크래시 리포트가 하루 수천 건. 같은 원인끼리 묶고 싶어.

**흐름**:
1. 크래시 스택트레이스를 임베딩 벡터로 변환 (1536차원)
2. TurboQuant으로 4비트 압축
3. 클러스터링: 비슷한 벡터끼리 그룹화
4. "이 10개 크래시는 다 같은 NullPointerException이야" 자동 분류

---

## 3. POC 계획: whatapCli로 해보자

### POC 범위: 시나리오 A + 활용 1 (이상 탐지)

가장 빠르게 결과를 볼 수 있고, 임팩트가 큰 조합.

### Step 1: 데이터 수집

```bash
# 프로젝트 목록 확인
whatap projects

# 실시간 메트릭 수집 (서버 상태 벡터)
whatap spot --pcode <PCODE> --keys tps,resp_time,cpu,mem_usage,active_txn,error_count,sql_count,sql_time

# 시계열 데이터 수집 (1시간)
whatap stat query --pcode <PCODE> --category app_counter --field tps --duration 1h
whatap stat query --pcode <PCODE> --category app_counter --field resp_time --duration 1h
whatap stat query --pcode <PCODE> --category app_counter --field cpu --duration 1h
```

### Step 2: 벡터화

수집된 JSON 데이터를 Python에서 벡터로 변환:

```python
import numpy as np
import json
import subprocess

# whatapCli로 데이터 수집
result = subprocess.run(
    ['whatap', 'spot', '--pcode', PCODE, '--keys', 'tps,resp_time,cpu,mem_usage,error_count'],
    capture_output=True, text=True
)
data = json.loads(result.stdout)

# 벡터로 변환
vector = np.array([data['tps'], data['resp_time'], data['cpu'],
                   data['mem_usage'], data['error_count']])

# 정규화 (단위 구 위로 매핑 - TurboQuant 입력 조건)
vector = vector / np.linalg.norm(vector)
```

### Step 3: TurboQuant 구현 (Python)

```python
import numpy as np
from scipy.stats import norm

class TurboQuantMSE:
    def __init__(self, d, b):
        """
        d: 차원 수
        b: 비트 수
        """
        self.d = d
        self.b = b

        # 준비 1: 랜덤 회전 행렬 (QR 분해)
        random_matrix = np.random.randn(d, d)
        self.Pi, _ = np.linalg.qr(random_matrix)

        # 준비 2: 코드북 (최적 대표값)
        self.codebook = self._build_codebook(b)

    def _build_codebook(self, b):
        """논문의 Eq.(4) - 최적 스칼라 양자화 대표값"""
        n_centroids = 2 ** b
        # 가우시안 분포에 대한 Lloyd-Max 양자화
        # 논문에서 제공한 값들:
        if b == 1:
            return np.array([-0.7979, 0.7979]) / np.sqrt(self.d)
        elif b == 2:
            return np.array([-1.51, -0.453, 0.453, 1.51]) / np.sqrt(self.d)
        else:
            # b >= 3: 균등 분위수 초기화 후 Lloyd-Max 반복
            quantiles = np.linspace(0, 1, n_centroids + 2)[1:-1]
            centroids = norm.ppf(quantiles) / np.sqrt(self.d)
            # Lloyd-Max iteration (간략화)
            for _ in range(100):
                # 경계 계산
                boundaries = (centroids[:-1] + centroids[1:]) / 2
                boundaries = np.concatenate([[-np.inf], boundaries, [np.inf]])
                # 각 구간의 조건부 기댓값으로 centroid 갱신
                for i in range(n_centroids):
                    lo, hi = boundaries[i], boundaries[i+1]
                    lo_c = np.clip(lo * np.sqrt(self.d), -5, 5)
                    hi_c = np.clip(hi * np.sqrt(self.d), -5, 5)
                    if norm.cdf(hi_c) - norm.cdf(lo_c) > 1e-10:
                        centroids[i] = (norm.pdf(lo_c) - norm.pdf(hi_c)) / \
                                       (norm.cdf(hi_c) - norm.cdf(lo_c)) / np.sqrt(self.d)
            return centroids

    def quant(self, x):
        """압축: 벡터 → 인덱스 배열"""
        # Step 1: 회전
        y = self.Pi @ x
        # Step 2: 각 좌표를 가장 가까운 대표값으로
        indices = np.argmin(np.abs(y[:, None] - self.codebook[None, :]), axis=1)
        return indices

    def dequant(self, indices):
        """복원: 인덱스 배열 → 벡터"""
        # Step 1: 인덱스 → 대표값
        y_hat = self.codebook[indices]
        # Step 2: 역회전
        x_hat = self.Pi.T @ y_hat
        return x_hat


class TurboQuantProd:
    def __init__(self, d, b):
        """내적용: MSE(b-1비트) + QJL(1비트)"""
        self.d = d
        self.b = b
        self.mse = TurboQuantMSE(d, b - 1)

        # QJL 랜덤 행렬
        self.S = np.random.randn(d, d)

    def quant(self, x):
        """압축: 벡터 → (인덱스, QJL부호, 잔차크기)"""
        # Step 1: MSE 압축
        indices = self.mse.quant(x)
        # Step 2: 잔차 계산
        x_hat_mse = self.mse.dequant(indices)
        residual = x - x_hat_mse
        gamma = np.linalg.norm(residual)
        # Step 3: QJL - 부호만 저장
        qjl = np.sign(self.S @ residual).astype(np.int8)
        return indices, qjl, gamma

    def dequant(self, indices, qjl, gamma):
        """복원: (인덱스, QJL부호, 잔차크기) → 벡터"""
        x_hat_mse = self.mse.dequant(indices)
        x_hat_qjl = np.sqrt(np.pi / 2) / self.d * gamma * (self.S.T @ qjl)
        return x_hat_mse + x_hat_qjl
```

### Step 4: 이상 탐지 실험

```python
# 1. 정상 데이터 수집 (whatapCli → 벡터)
normal_vectors = collect_normal_data(pcode, duration='1h')  # 720개 (5초간격)

# 2. TurboQuant으로 압축
tq = TurboQuantProd(d=5, b=4)  # 5차원, 4비트
compressed_db = [tq.quant(v) for v in normal_vectors]

# 3. 실시간 이상 탐지
def detect_anomaly(current_vector, threshold=0.3):
    """현재 벡터와 정상 DB에서 가장 가까운 벡터의 거리 계산"""
    min_dist = float('inf')
    for comp in compressed_db:
        restored = tq.dequant(*comp)
        dist = 1 - np.dot(current_vector, restored)  # 코사인 거리
        min_dist = min(min_dist, dist)

    if min_dist > threshold:
        return f"ANOMALY! distance={min_dist:.4f}"
    return f"normal (distance={min_dist:.4f})"

# 4. 실시간 모니터링 루프
while True:
    current = get_current_vector(pcode)
    result = detect_anomaly(current)
    print(f"[{time.now()}] {result}")
    time.sleep(5)
```

### Step 5: 압축률 & 정확도 측정

```python
# 원본 크기 vs 압축 크기
original_bits = len(normal_vectors) * 5 * 32    # float32
compressed_bits = len(normal_vectors) * 5 * 4   # 4비트
print(f"압축률: {original_bits / compressed_bits}x")  # 8x

# 내적 정확도 측정
errors = []
for i in range(100):
    x = normal_vectors[i]
    y = normal_vectors[(i+50) % len(normal_vectors)]

    # 원본 내적
    true_ip = np.dot(x, y)

    # 압축 후 내적
    comp = tq.quant(x)
    restored = tq.dequant(*comp)
    approx_ip = np.dot(restored, y)

    errors.append(abs(true_ip - approx_ip))

print(f"평균 내적 오차: {np.mean(errors):.6f}")
print(f"최대 내적 오차: {np.max(errors):.6f}")
```

---

## 4. 예상 결과 & 성공 기준

| 지표 | 목표 | 근거 |
|------|------|------|
| 압축률 | 4~8x | 16비트 → 2~4비트 |
| 내적 오차 | < 0.05 | 논문 Theorem 2 (b=4일 때 0.047/d) |
| 이상 탐지 정확도 | > 95% | 오차가 작으면 nearest neighbor 순위가 보존됨 |
| 준비 시간 | < 0.01초 | 논문 Table 2 (온라인, 학습 불필요) |
| 추가 장점 | 새 서버 즉시 적용 | data-oblivious 특성 |

---

## 5. 확장 가능성

### Phase 2: MXQL 연동

```bash
# MXQL로 복합 쿼리 → 더 풍부한 벡터
whatap mxql --pcode <P> "
  TIME-RANGE { duration:5m }
  CATEGORY app_counter
  TAGLOAD
  SELECT [tps, resp_time, cpu, mem_usage, error_count, sql_count, active_txn]
"
```

### Phase 3: 모바일 크래시 분류

```bash
# 크래시 로그 수집
whatap log search --pcode <P> --level ERROR --duration 24h

# 스택트레이스 → 임베딩 → TurboQuant 압축 → 클러스터링
```

### Phase 4: 알림 시스템 연동

```bash
# 이상 탐지 결과를 WhatAp 알림으로
whatap alert create --pcode <P> --title "TurboQuant Anomaly Detected" \
  --category app_counter --critical "anomaly_score > 0.3"
```

---

## 6. 필요한 것

| 항목 | 상태 | 비고 |
|------|------|------|
| whatapCli 설치 & 로그인 | 확인 필요 | `whatap login` |
| 테스트용 프로젝트(pcode) | 확인 필요 | APM 프로젝트 |
| Python 환경 | 로컬 | numpy, scipy |
| 실시간 데이터 접근 | whatapCli spot | Open API |

---

> **다음 단계**: whatapCli 로그인 상태 확인 → 프로젝트 선택 → 데이터 수집 시작
