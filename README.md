# aws-3-deploy

VitaPet EKS 배포 저장소입니다. **WEB(React SPA + Nginx)** · **WAS(Spring Boot)** Helm 차트와 외부 입구 **Envoy Gateway**, 그리고 이를 배포하는 **ArgoCD** 매니페스트가 있습니다.
DB는 클러스터 밖 RDS(Multi-AZ)를 쓰고, WAS는 Secrets Manager의 RDS 관리형 비밀번호로 직접 접속합니다.

요청 흐름: 브라우저 → NLB → Envoy(2a · 2b) → `/api`는 was → RDS, 나머지는 web(Nginx)

## 구성

| 앱 | 경로 | 소스 저장소 | 네임스페이스 |
|---|---|---|---|
| was | `apps/was` (Helm) | `aws-3-final-project/aws-3-was` | vitapet |
| web | `apps/web` (Helm) | `aws-3-final-project/aws-3-web` | vitapet |
| dr-web (AKS) | `apps/web` (Helm) + `apps/dr-web/values-aks.yaml` | `aws-3-final-project/aws-3-dr-web` | vitapet (DR 대시보드 화면) |
| dr-was (AKS) | `apps/dr-was` (Helm) | `aws-3-final-project/aws-3-dr-was` | vitapet (DR 대시보드 API) |
| redis | `apps/redis` (Helm) | - (공식 `redis` 이미지) | vitapet (WAS 로그인 세션 저장소) |
| vitapet-cluster | `cluster` (Helm) | - | 클러스터 범위 (NodeClass `vitapet`, NodePool `vitapet` · `monitoring`) |
| vitapet-base | `apps/base` (Helm) | - | vitapet (namespace) |
| vitapet-secrets | `apps/secrets` (Helm) | - | vitapet (Secrets Manager → Secret `was-keys` · `redis-auth` · `was-db-credentials`) |
| external-secrets | Helm `external-secrets` 2.15.0 | - | external-secrets (External Secrets Operator) |
| vitapet-gateway | `apps/gateway` (Helm) | - | vitapet, envoy-gateway-system (NLB → Envoy) |

```
.
├── argocd/                       # ArgoCD 가 읽는 폴더 (App of Apps)
│   ├── root.yaml                 # 참고용 정의 (등록은 helm-bootstrap)
│   ├── project-*.yaml            # AppProject
│   ├── repo-envoyproxy.yaml      # Envoy Gateway OCI Helm 저장소 등록
│   └── app-*.yaml                # Application
├── argocd-aks/                   # AKS 의 ArgoCD 가 읽는 폴더 (모니터링 · Envoy Gateway · cert-manager · DR 스위치)
├── argocd-aks-dr/                # 차트: AKS 의 Gateway · 인증서 · DR 대시보드와 DR 때만 띄우는 Application (스위치는 aks-values.yaml)
├── cluster/                      # 차트: NodeClass · NodePool
├── cluster-aks/                  # 차트: AKSNodeClass · NodePool (존 1, 2)
├── apps/
│   ├── base/                     # 차트: Namespace vitapet
│   ├── secrets/                  # 차트: SecretStore · ExternalSecret
│   ├── secrets-aks/              # 차트: Key Vault SecretStore · ExternalSecret
│   ├── gateway/                  # 차트: NLB · Envoy Gateway · HTTPRoute · 요청 제한
│   ├── was/                      # 차트: WAS (values.yaml + values-eks.yaml)
│   ├── web/                      # 차트: WEB (values.yaml + values-eks.yaml, AKS 는 values-aks.yaml 추가)
│   ├── dr-web/                   # DR 대시보드 화면 값 (차트는 web 을 같이 쓴다)
│   ├── dr-was/                   # 차트: DR 대시보드 API (values.yaml + values-aks.yaml)
│   └── redis/                    # 차트: 로그인 세션 (values.yaml + values-eks.yaml, AKS 는 values-aks.yaml 추가)
├── addons/                       # 업스트림 차트에 넣는 values
│   ├── kube-prometheus-stack/
│   │   ├── values/               # 구성 요소별 values
│   │   ├── secrets/              # 차트: SecretStore · ExternalSecret
│   │   ├── dashboards/           # 차트: files/*.json 을 Grafana 대시보드로 등록
│   │   ├── values-aks/           # AKS 에서 다른 값만 덮어쓰는 values
│   │   ├── secrets-aks/          # 차트: Key Vault SecretStore · ExternalSecret
│   │   └── dashboards-aks/       # 차트: Azure Monitor 대시보드
│   ├── external-secrets/external-secrets-aks-values.yaml
│   ├── loki/                     # loki-values.yaml, loki-aks-values.yaml
│   ├── fluent-bit/fluent-bit-values.yaml
│   └── metrics-server/metrics-server-values.yaml
└── .github/workflows/lint.yaml   # 차트 · ArgoCD 매니페스트 검사
```

## CI/CD (GitHub Actions + ArgoCD)

```
aws-3-web / aws-3-was  main push
  └─ GitHub Actions: lint · docker build → Trivy(CRITICAL) → ECR push (GitHub OIDC)
       └─ 이 저장소 apps/{web,was}/values-eks.yaml 의 image.tag 커밋 (Deploy key)
            └─ lint.yaml 검사
            └─ ArgoCD 가 main 변경 감지 → EKS rolling update
```

- 이미지 태그는 앱 저장소 커밋의 short SHA입니다. 어떤 커밋이 떠 있는지 바로 추적할 수 있습니다.
- CI는 클러스터에 접근하지 않습니다. 클러스터 변경은 ArgoCD만 합니다.
- web · was CI가 같은 저장소에 push하므로, push가 겹치면 rebase 후 다시 시도합니다.

### ArgoCD Application

| sync-wave | 이름 | 내용 | project |
|---|---|---|---|
| -3 | AppProject `vitapet` | 소스는 이 저장소만, 대상은 `vitapet` · `envoy-gateway-system` | - |
| -2 | Secret `repo-envoyproxy-oci` | Envoy Gateway OCI Helm 저장소 등록 | - |
| -2 | `vitapet-cluster` | `cluster`. prune 끔 · finalizer 없음 (지워도 노드는 남음) | default |
| -2 | `external-secrets` | External Secrets Operator + CRD | default |
| -1 | `vitapet-secrets` | `apps/secrets`. prune 끔 · finalizer 없음 (지워도 Secret 은 남음) | vitapet |
| -1 | `envoy-gateway` | Envoy Gateway 컨트롤러 + CRD (`helm install eg ...` 대신) | default |
| -1 | `vitapet-base` | `apps/base`. prune 끔 | vitapet |
| 0 | `was` | `apps/was` + `values-eks.yaml` | vitapet |
| 0 | `web` | `apps/web` + `values-eks.yaml` | vitapet |
| 0 | `redis` | `apps/redis` + `values-eks.yaml` | vitapet |
| 1 | `vitapet-gateway` | `apps/gateway`. 지우면 NLB도 삭제 | vitapet |

### AKS (모니터링)

AKS의 root Application은 `argocd-aks/`를 읽습니다. EKS와 같은 values 위에 AKS 파일을 덮어쓰므로, 공통 설정은 EKS 파일만 고치면 양쪽에 반영됩니다. Helm은 목록을 합치지 않고 통째로 바꾸므로, 아래 목록을 EKS에서 고치면 `values-aks/`도 함께 고칩니다: Alertmanager `receivers`, Grafana `additionalDataSources`, 알림 규칙 `logging`.

| 항목 | EKS | AKS |
|---|---|---|
| 비밀 값 | Secrets Manager + Pod Identity | Key Vault + Workload Identity |
| Prometheus 디스크 | `monitoring-gp3` | `managed-csi` |
| 로그 저장 | S3 | Azure Disk 20Gi |
| 클라우드 지표 | CloudWatch | Azure Monitor |
| Grafana 접속 | `https://vitapet.site/grafana` | port-forward |

`aws-3-terraform`에 `external-secrets`/`external-secrets`와 `monitoring`/`grafana`의 federated credential이 있어야 합니다. 앞의 것이 없으면 Secret `grafana-admin`이 만들어지지 않아 Grafana가 뜨지 않습니다.

```bash
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80   # http://localhost:3000/grafana
```

### AKS (DR)

`argocd-aks-dr/aks-values.yaml`의 `drEnabled`를 바꿔 main에 push하면 AKS의 ArgoCD가 반영합니다.

| 값 | AKS에 있는 것 |
|---|---|
| `false` (평상시) | 모니터링, ArgoCD, External Secrets, cert-manager, namespace `vitapet`, Gateway(Azure LB, 존 3에 Envoy 1개), 인증서, DR 대시보드(dr-web, dr-was) |
| `true` (DR) | 위 항목 + 앱 노드, Secret `redis-auth`, redis, web, Envoy 1개 추가(존 1), 인증서에 `vitapet.site` 추가 |

- `true`에서 `false`로 바꾸면 추가된 항목을 노드까지 모두 지웁니다. redis의 로그인 세션도 사라집니다. namespace `vitapet`, Gateway, 인증서, DR 대시보드는 남습니다.
- 앱 노드는 `cluster-aks`의 NodePool이 존 1, 2에 만듭니다. 모니터링과 ArgoCD는 `role=monitoring` 노드에 뜨고, 이 노드의 존은 `aws-3-terraform`의 AKS `default_node_pool`에서 정합니다(존 3).
- web 이미지 태그는 EKS와 같은 `values-eks.yaml` 값을 씁니다. 같은 태그가 ACR에도 있어야 합니다.
- WAS는 아직 배포하지 않습니다. Nginx가 기동할 수 있게 Pod가 없는 Service `was`만 만들며, `/api`는 실패합니다. WAS를 추가할 때 `apps/web/values-aks.yaml`의 `was.placeholderService`를 지웁니다.
- DR 대시보드는 `drEnabled`와 관계없이 `https://azure.vitapet.site/admin`으로 엽니다. API는 `/drapi`이고 dr-web을 거쳐 dr-was로 갑니다. 이 도메인에는 두 경로만 연결합니다. 서비스용 web은 `vitapet.site`로 확인합니다.

### DR 대시보드 (dr-web, dr-was)

`role=monitoring` 노드에 1개씩 항상 띄웁니다. dr-was는 전환 상태를 메모리에 두므로 2개 이상 띄우지 않습니다. Pod가 다시 뜨면 초기화됩니다.

로그인이 없어 주소를 아는 사람은 누구나 조작할 수 있습니다. `apps/dr-was/values.yaml`의 `drMode`를 `LIVE`로 바꾸기 전에 Gateway에서 접속 IP를 제한해야 합니다.

CI는 GHCR에 push한 이미지를 ACR로 복사하고, `apps/dr-web/values-aks.yaml` · `apps/dr-was/values-aks.yaml`의 `image.tag`를 커밋합니다. AWS 장애 때도 배포할 수 있게 ECR은 쓰지 않습니다.

처음 배포할 때는 아래 순서를 지킵니다. 이미지가 없으면 Pod가 뜨지 않습니다.

1. `aws-3-bootstrap/azure-bootstrap`의 `app_repos`에 두 저장소를 추가합니다 (ACR push 관리 ID가 main 브랜치를 신뢰).
2. 두 저장소에 `vars.AZURE_ACR_PUSH_CLIENT_ID` · `AZURE_TENANT_ID` · `AZURE_SUBSCRIPTION_ID`와 `secrets.DEPLOY_REPO_SSH_KEY`를 등록합니다.
3. 두 저장소를 main에 push해 ACR에 이미지를 올립니다.
4. 올라간 태그를 `values-aks.yaml` 두 개에 적고 이 저장소를 push합니다.
5. 두 저장소에 `vars.DEPLOY_ENABLED=true`를 등록합니다. 이후 태그는 CI가 바꿉니다.

### AKS HTTPS 인증서

HTTPS 인증서는 1장(Secret `vitapet-tls`)이고, 도메인은 `drEnabled`가 정합니다. cert-manager가 80 포트(HTTP-01)로 발급하므로, 도메인의 A 레코드가 Azure LB 고정 IP를 가리키고 NSG가 80을 허용해야 합니다.

| `drEnabled` | 인증서의 도메인 |
|---|---|
| `false` | `azure.vitapet.site` (관리자용) |
| `true` | `azure.vitapet.site`, `vitapet.site` (서비스용) |

- `true`로 바꾸면 Route 53이 Azure를 가리킬 때까지 발급을 기다립니다. 그동안 `azure.vitapet.site`는 기존 인증서를 그대로 씁니다.
- 스위치를 바꿀 때마다 인증서를 다시 발급합니다. `letsencrypt-prod`는 같은 도메인 조합을 7일에 5장까지만 발급하므로, 연습을 반복할 때는 `issuer`를 `letsencrypt-staging`으로 바꿉니다.

```bash
kubectl -n vitapet get gateway,certificate,challenge   # certificate 의 READY 가 True
```

### 처음 설정

1. 이 저장소에 쓰기 허용 Deploy key를 등록합니다. 개인 키는 `aws-3-web` · `aws-3-was`의 `secrets.DEPLOY_REPO_SSH_KEY`에 넣습니다.
2. ECR 저장소 `aws-3-web` · `aws-3-was`는 `aws-3-terraform`이 만듭니다. EKS 노드 IAM Role에 `AmazonEC2ContainerRegistryPullOnly` 정책이 있어야 이미지를 받을 수 있습니다.
3. `aws-3-terraform`(platform)에 Pod Identity 연결이 있어야 합니다.
   - `external-secrets`/`external-secrets` → `kdt6-aws3-final-prod-iamrole-external-secrets`: 없으면 Secret `was-keys` · `redis-auth` · `was-db-credentials` · `grafana-admin`이 만들어지지 않습니다. RDS 관리형 Secret 읽기 권한도 필요합니다.
4. ArgoCD보다 먼저 노드풀을 직접 적용합니다. 클러스터에 기본 노드풀이 없어, 이것 없이는 ArgoCD Pod도 뜨지 않습니다. API가 프라이빗이라 platform-admin 역할과 SSM 터널로 접속합니다.

   ```bash
   helm template vitapet-cluster ./cluster | kubectl apply -f -
   kubectl get nodeclass,nodepool   # READY 가 True
   ```

5. Secrets Manager 에 비밀 값을 넣습니다 (아래 "비밀 값 준비"). 값이 있어야 WAS 와 Redis 가 뜹니다.
6. `aws-3-bootstrap/helm-bootstrap`(Git에 없는 로컬 전용 Terraform)으로 ArgoCD와 root Application `vitapet-root`를 함께 설치합니다. EKS 클러스터가 먼저 있어야 하며, 사전 조건과 접속 방법은 `aws-3-bootstrap/README.md`의 helm-bootstrap 항목에 있습니다.

```bash
cd aws-3-bootstrap/helm-bootstrap
terraform init -reconfigure -backend-config=env.dev.backend.hcl
terraform apply -var-file=env.dev.tfvars
```

`argocd/root.yaml`은 `kubectl apply` 하지 않습니다. 같은 이름의 Application을 Terraform(Helm)이 등록하므로 설치가 충돌로 실패합니다. root 설정은 `helm-bootstrap/values/argocd-apps.yaml`에서 바꿉니다.

이후 `argocd/` 변경은 main에 머지하기만 하면 반영됩니다.

> 예전 `aws-3-deploy-web` · `aws-3-deploy-was`의 root(`petclinic-web-root` 등)가 클러스터에 남아 있다면, `helm-bootstrap`을 apply하기 전에 cascade 없이 지웁니다. 두 root가 같은 Application을 서로 다르게 관리하지 않게 하기 위해서입니다.
>
> ```bash
> kubectl -n argocd delete application petclinic-web-root --cascade=orphan
> ```

### 비밀 값 준비

비밀 값의 원본은 AWS Secrets Manager 에 둡니다. Secret 은 `aws-3-terraform`(shared)이 빈 상태로 만들고, 값은 처음 한 번 CLI 로 넣습니다. Terraform 으로 값을 만들면 state 에 평문으로 남고, 다시 만들어지면 암호화 키가 바뀌기 때문입니다.
클러스터에는 External Secrets Operator 가 같은 값을 K8s Secret 으로 옮깁니다 (`apps/secrets`, `addons/kube-prometheus-stack/secrets`, 1시간마다 다시 읽음. `was-db-credentials`는 1분).

| Secrets Manager | 값 (JSON) | K8s Secret | 쓰는 곳 |
|---|---|---|---|
| `kdt6-aws3-final-prod-secret-was-keys` | `VITAPET_ENCRYPTION_KEY` (AES-256-GCM), `VITAPET_PHONE_KEY` (전화번호 검색 HMAC) | `was-keys` | was (`keysSecret`) |
| `kdt6-aws3-final-prod-secret-redis-auth` | `password` | `redis-auth` | redis (`requirepass`), was (`SPRING_DATA_REDIS_PASSWORD`) |
| `rds!db-...` (RDS가 만들고 관리) | `username`, `password` | `was-db-credentials` | was (`/etc/secrets/db/credentials.json`) |
| `kdt6-aws3-final-prod-secret-grafana-admin` | `admin-user`, `admin-password` | `grafana-admin` (monitoring) | Grafana 관리자 로그인 |

```bash
aws secretsmanager put-secret-value --secret-id kdt6-aws3-final-prod-secret-was-keys \
  --secret-string "{\"VITAPET_ENCRYPTION_KEY\":\"$(openssl rand -base64 32)\",\"VITAPET_PHONE_KEY\":\"$(openssl rand -base64 32)\"}"
aws secretsmanager put-secret-value --secret-id kdt6-aws3-final-prod-secret-redis-auth \
  --secret-string "{\"password\":\"$(openssl rand -hex 32)\"}"
aws secretsmanager put-secret-value --secret-id kdt6-aws3-final-prod-secret-grafana-admin \
  --secret-string "{\"admin-user\":\"admin\",\"admin-password\":\"$(openssl rand -base64 24)\"}"

kubectl -n vitapet get externalsecret   # STATUS SecretSynced, READY True
kubectl -n monitoring get externalsecret
```

- **암호화 키는 처음 한 번만 넣습니다.** 이미 값이 있으면 다시 실행하지 않습니다. 키가 바뀌면 DB 에 저장된 암호화 데이터를 읽을 수 없습니다. 두 키는 서로 달라야 합니다.
- Redis 비밀번호를 바꾸면 1시간 안에 Secret 이 바뀌지만, 환경변수로 읽으므로 redis · was Pod 를 다시 시작해야 적용됩니다 (`kubectl -n vitapet rollout restart deploy/redis deploy/was`).
- DB 비밀번호는 직접 넣지 않습니다. RDS 가 바꾸면 파일로 전달되고, WAS 는 새 연결부터 새 값을 씁니다. Pod 를 다시 시작하지 않습니다.
- Secret 이 없으면 was · redis Pod 가 `CreateContainerConfigError`로, `was-db-credentials`가 없으면 was Pod 가 `ContainerCreating`으로 멈춥니다. `kubectl -n vitapet describe externalsecret`으로 원인을 봅니다.
- Grafana 비밀번호도 환경변수로 읽으므로, 바꾸면 Grafana 를 다시 시작합니다 (`kubectl -n monitoring rollout restart deploy/monitoring-grafana`). 로그인 비밀번호는 `aws secretsmanager get-secret-value --secret-id kdt6-aws3-final-prod-secret-grafana-admin` 으로 봅니다.
- Redis 는 디스크에 저장하지 않습니다. Redis Pod 가 다시 뜨면 모든 사용자가 다시 로그인합니다.

### 확인

```bash
kubectl -n argocd get applications
kubectl -n vitapet get gateway vitapet-gw   # NLB 주소

H=<NLB 주소>
curl -s -o /dev/null -w "%{http_code}\n" http://$H/      # 200
curl -s "http://$H/api/owners?size=1"                     # WAS · RDS 응답

# 도메인 (Route 53 vitapet.site → NLB, 443 은 Envoy 가 Let's Encrypt 인증서로 TLS 종료)
curl -s -o /dev/null -w "%{http_code}\n" https://vitapet.site/                 # web
curl -s -o /dev/null -w "%{http_code}\n" https://vitapet.site/grafana/login    # Grafana (monitoring)
curl -s -o /dev/null -w "%{http_code}\n" https://vitapet.site/argocd/          # Argo CD (helm-bootstrap 의 server.httproute)
```

NLB가 처음 만들어지면 DNS가 퍼지고 대상이 healthy가 될 때까지 몇 분 걸립니다.

## 로그

was · web 모두 stdout(web 오류 로그는 stderr)으로 내보냅니다. Pod가 지워지면 로그도 사라집니다.

```bash
kubectl -n vitapet logs deploy/was
kubectl -n vitapet logs deploy/web
```

## 공통 보안 설정

- non-root 실행, 권한 상승 금지, capability 전부 제거 (PSA `restricted` 통과)
- 전용 ServiceAccount, Kubernetes API 토큰 마운트 안 함
- PDB `minAvailable: 1`, `preStop` 대기

## 렌더링 확인 (로컬)

ArgoCD가 만드는 것과 같은 결과를 클러스터에 적용하지 않고 볼 수 있습니다.

```bash
helm template vitapet-gateway ./apps/gateway -n vitapet
helm template was ./apps/was -n vitapet -f apps/was/values-eks.yaml
helm template web ./apps/web -n vitapet -f apps/web/values-eks.yaml
```

## 정리 (비용)

Application `vitapet-gateway`를 지우면 finalizer가 Gateway를 지우고, NLB도 함께 삭제됩니다. 다만 root가 살아 있으면 selfHeal로 다시 만들어집니다.

전체를 정리할 때는 EKS를 지우기 전에 `helm-bootstrap`에서 먼저 `terraform destroy`를 실행합니다. root와 함께 web · was · NLB가 삭제됩니다.

```bash
terraform destroy -var-file=env.dev.tfvars
```
