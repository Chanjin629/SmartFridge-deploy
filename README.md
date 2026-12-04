# SmartFridge-deploy

SmartFridge 백엔드를 k3s에 올리는 배포 설정. Argo CD가 이 저장소의 `main`을 보고 클러스터를 맞춘다.

| 경로 | 내용 |
| --- | --- |
| `charts/smartfridge/` | Helm 차트: Spring, Redis, RabbitMQ, 잠긴 비밀값(SealedSecret) |
| `charts/smartfridge/values.yaml` | 바꿀 값 모음 (이미지 태그, 메모리, 켜고 끄기) |
| `argocd/smartfridge-app.yaml` | Argo CD 등록 파일. 처음 한 번만 `kubectl apply` |

## 새 버전 배포

`charts/smartfridge/values.yaml`의 `app.image.tag`를 앱 저장소 main 커밋 SHA로 바꿔 push한다. 되돌릴 때는 그 커밋을 `git revert`한다.

## 미리 보기

```
helm template smartfridge charts/smartfridge
```

## 비밀값

원문 비밀값은 올리지 않는다. `kubeseal`로 잠근 `templates/sealed-secret.yaml`만 올린다. 이 클러스터의 Sealed Secrets 컨트롤러만 풀 수 있다.
