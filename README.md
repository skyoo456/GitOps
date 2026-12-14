# Jenkins로 Kubernetes 배포 흐름 실습하기

Jenkins에서 Git 변경을 가져와 Deployment를 적용하고, 변경 내역을 Slack으로 공유하는 과정을 연습했습니다. **종료된 실습**이며 현재 연결된 배포 환경은 제공하지 않습니다.

## 파이프라인

[Jenkinsfile](Jenkinsfile)의 단계별 동작입니다.

1. 빌드 번호와 시작 메시지를 Slack에 보냅니다.
2. 이 저장소의 `main` 브랜치를 체크아웃합니다.
3. `kubernetesDeploy`로 작업 디렉터리의 `*.yaml`을 적용합니다.
4. Last Changes로 직전 리비전과의 차이를 HTML 파일에 쓰고 Jenkins 변경 내역 링크를 Slack에 보냅니다.

## 배포 대상과 검증 범위

[deployment.yaml](deployment.yaml)은 컨테이너 이미지로 `echo-ip`를 사용하고 복제본 2개를 요청합니다. 이름과 라벨에는 `nginx`가 들어갑니다. Service와 Ingress는 포함되어 있지 않습니다.

- Jenkins의 Slack·Kubernetes·Last Changes 플러그인, 자격 증명 저장소와 클러스터가 필요합니다. 파이프라인의 인증 항목과 `imagePullSecrets`는 등록된 값을 가리키는 이름입니다.
- 이미지 주소는 과거 실습망에 종속됩니다. 재현할 때는 접근 권한이 있는 테스트 레지스트리와 별도 네임스페이스를 사용해야 합니다.
- 저장소 이름은 GitOps이지만 배포를 시작하는 주체는 Jenkins입니다. 클러스터 상태를 지속적으로 대조하는 컨트롤러는 포함하지 않습니다.
- 마지막 알림은 파이프라인 단계의 종료를 나타냅니다. Pod의 Ready 상태나 롤아웃 성공을 검사하는 단계와 실패 전용 알림은 없습니다. 이번 검수는 파일과 변경 이력 확인까지 진행했습니다.

관측과 장애 대응 경험은 [HomePlate](https://github.com/skyoo456/hp-project)에서 확인할 수 있습니다.
