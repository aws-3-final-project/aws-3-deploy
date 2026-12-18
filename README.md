# aws-3-deploy

VitaPet EKS 배포 저장소입니다. **WEB(React SPA + Nginx)** · **WAS(Spring Boot)** Helm 차트와 외부 입구 **Envoy Gateway**, 그리고 이를 배포하는 **ArgoCD** 매니페스트가 있습니다.
DB는 클러스터 밖 RDS(Multi-AZ) + RDS Proxy를 쓰고, WAS는 Pod Identity로 받은 IAM 자격 증명으로 접속합니다.

요청 흐름: 브라우저 → NLB → Envoy(2a · 2b) → `/api`는 was → RDS Proxy → RDS, 나머지는 web(Nginx)

## 구성

| 앱 | 경로 | 소스 저장소 | 네임스페이스 |
|---|---|---|---|
| was | `apps/was` (Helm) | `aws-3-final-project/aws-3-was` | vitapet |
| web | `apps/web` (Helm) | `aws-3-final-project/aws-3-web` | vitapet |
| vitapet-cluster | `cluster` | - | 클러스터 범위 (NodeClass · NodePool `vitapet`) |
| vitapet-base | `apps/base` | - | vitapet (namespace) |
| vitapet-gateway | `apps/gateway` | - | vitapet, envoy-gateway-system (NLB → Envoy) |

```
.
├── apps/
│   ├── base/       # namespace.yaml (PSA restricted)
│   ├── gateway/    # gateway.yaml: EnvoyProxy · GatewayClass · Gateway · HTTPRoute · BackendTrafficPolicy
│   ├── was/        # WAS 차트 (values.yaml + values-eks.yaml)
│   └── web/        # WEB 차트 (values.yaml + values-eks.yaml)
├── cluster/        # nodepool.yaml: NodeClass · NodePool (EKS Auto Mode 노드)
├── argocd/
│   ├── root.yaml               # App of Apps 참고용 정의 (직접 적용하지 않음, 등록은 helm-bootstrap)
│   ├── project-vitapet.yaml  # AppProject
│   ├── repo-envoyproxy.yaml    # Envoy Gateway OCI Helm 저장소 등록
│   └── app-*.yaml              # Application
└── .github/workflows/lint.yaml # 매니페스트 검사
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
| -1 | `envoy-gateway` | Envoy Gateway 컨트롤러 + CRD (`helm install eg ...` 대신) | default |
| -1 | `vitapet-base` | `apps/base`. prune 끔 | vitapet |
| 0 | `was` | `apps/was` + `values-eks.yaml` | vitapet |
| 0 | `web` | `apps/web` + `values-eks.yaml` | vitapet |
| 1 | `vitapet-gateway` | `apps/gateway`. 지우면 NLB도 삭제 | vitapet |

### 처음 설정

1. 이 저장소에 쓰기 허용 Deploy key를 등록합니다. 개인 키는 `aws-3-web` · `aws-3-was`의 `secrets.DEPLOY_REPO_SSH_KEY`에 넣습니다.
2. ECR 저장소 `aws-3-web` · `aws-3-was`는 `aws-3-terraform`이 만듭니다. EKS 노드 IAM Role에 `AmazonEC2ContainerRegistryPullOnly` 정책이 있어야 이미지를 받을 수 있습니다.
3. `aws-3-terraform`에 Pod Identity 연결(`vitapet`/`was` → `kdt6-aws3-final-prod-iamrole-was`)이 있어야 합니다. 없으면 WAS가 DB에 로그인하지 못합니다.
4. ArgoCD보다 먼저 노드풀을 직접 적용합니다. 클러스터에 기본 노드풀이 없어, 이것 없이는 ArgoCD Pod도 뜨지 않습니다. API가 프라이빗이라 platform-admin 역할과 SSM 터널로 접속합니다.

   ```bash
   kubectl apply -f cluster/nodepool.yaml
   kubectl get nodeclass,nodepool   # READY 가 True
   ```

5. `aws-3-bootstrap/helm-bootstrap`(Git에 없는 로컬 전용 Terraform)으로 ArgoCD와 root Application `vitapet-root`를 함께 설치합니다. EKS 클러스터가 먼저 있어야 하며, 사전 조건과 접속 방법은 `aws-3-bootstrap/README.md`의 helm-bootstrap 항목에 있습니다.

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

### 확인

```bash
kubectl -n argocd get applications
kubectl -n vitapet get gateway vitapet-gw   # NLB 주소

H=<NLB 주소>
curl -s -o /dev/null -w "%{http_code}\n" http://$H/      # 200
curl -s "http://$H/api/owners?size=1"                     # WAS · RDS 응답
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
- 전용 ServiceAccount, Kubernetes API 토큰 마운트 안 함 (was는 Pod Identity 역할만 받음)
- PDB `minAvailable: 1`, `preStop` 대기

## 렌더링 확인 (로컬)

ArgoCD가 만드는 것과 같은 결과를 클러스터에 적용하지 않고 볼 수 있습니다.

```bash
helm template was ./apps/was -n vitapet -f apps/was/values-eks.yaml
helm template web ./apps/web -n vitapet -f apps/web/values-eks.yaml
```

## 정리 (비용)

Application `vitapet-gateway`를 지우면 finalizer가 Gateway를 지우고, NLB도 함께 삭제됩니다. 다만 root가 살아 있으면 selfHeal로 다시 만들어집니다.

전체를 정리할 때는 EKS를 지우기 전에 `helm-bootstrap`에서 먼저 `terraform destroy`를 실행합니다. root와 함께 web · was · NLB가 삭제됩니다.

```bash
terraform destroy -var-file=env.dev.tfvars
```
