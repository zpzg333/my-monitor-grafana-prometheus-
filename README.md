# my-monitor

> Kubernetes 기반 네트워크 모니터링 스택.
> Prometheus/Grafana(kube-prometheus-stack)와 SNMP Exporter, gNMI(gnmic) 스트리밍 텔레메트리를 결합해
> Arista cEOS 랩 장비의 상태를 실시간으로 수집·시각화합니다.

---

## 개요

`c9s`(Containerlab/cEOS) 랩 환경과 실제 네트워크 장비의 상태를 한 곳에서 관찰하기 위한 모니터링 스택입니다.
SNMP(폴링 방식)와 gNMI(스트리밍 방식) 두 가지 수집 경로를 함께 사용해 지연이 다른 지표를 상호 보완합니다.

## 아키텍처

```
Arista cEOS (leaf1, leaf2)
   │                     │
   │ gNMI (5~10s stream) │ SNMP (polling)
   ▼                     ▼
 gnmic                snmp-exporter
   │                     │
   └────────┬────────────┘
            ▼
        Prometheus (kube-prometheus-stack)
            ▼
         Grafana
```

## 수집 항목

| 수집 방식 | 항목 |
|---|---|
| gNMI (gnmic) | 인터페이스 카운터/상태, BGP 네이블러, CPU, 메모리, 부팅 시간, 하드웨어 정보 |
| SNMP (snmp-exporter) | if_mib, system 모듈 기반 인터페이스/시스템 지표 |
| Prometheus | 위 두 Exporter를 scrape하여 통합 저장 (retention 12h) |
| Grafana | 통합 대시보드 시각화 |

## 기술 스택

| 항목 | 기술 |
|---|---|
| 메트릭 저장/조회 | Prometheus (kube-prometheus-stack Helm chart) |
| 시각화 | Grafana |
| SNMP 수집 | prometheus-snmp-exporter |
| gNMI 스트리밍 수집 | gnmic (OpenConfig) |
| 배포 | ArgoCD (Helm chart 기반 Application) |

## 구조

```
my-monitor/
└── manifests/
    ├── gnmic-deployment.yaml
    ├── gnmic-service.yaml
    └── gnmic-configmap.yaml
```

Prometheus/Grafana/snmp-exporter는 공식 Helm 차트로 배포되며, 해당 Application 정의는
[my-argocd](https://github.com/zpzg333/my-argocd)의 `monitor-app.yaml`, `snmp-exporter-app.yaml`에서 관리합니다.

## 실행 방법

```bash
kubectl create namespace monitor

# gnmic 배포
kubectl apply -f manifests/gnmic-configmap.yaml
kubectl apply -f manifests/gnmic-deployment.yaml
kubectl apply -f manifests/gnmic-service.yaml

# Prometheus/Grafana/snmp-exporter는 my-argocd Application으로 배포
```

## 사용 기술 포인트

- **폴링 + 스트리밍 이중화**: SNMP(폴링)와 gNMI(스트리밍)를 함께 운용해 수집 지연과 부하를 상호 보완
- **YANG 기반 경로 구독**: gnmic이 OpenConfig/EOS Native YANG 경로를 구독해 인터페이스, BGP, 하드웨어 상태를 초 단위로 수집
- **리소스 제약 하 튜닝**: 마스터 노드 자원 한계를 고려해 Prometheus retention/memory limit, Alertmanager 비활성화 등으로 경량화

## ArgoCD 연동

Prometheus/Grafana/snmp-exporter는 [my-argocd](https://github.com/zpzg333/my-argocd)에 등록된 Helm 기반 Application으로 배포되며,
gnmic은 이 리포지토리의 매니페스트를 통해 별도 관리됩니다.

## 배경

cEOS 랩에서 장애 상황(인터페이스 다운, BGP 세션 변화 등)을 재현했을 때 이를 즉시 관측할 수 있는
모니터링 파이프라인을 구성하기 위한 프로젝트입니다.
