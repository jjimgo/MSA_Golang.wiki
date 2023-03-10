# Docker

저의 서버는 다음과 같이 CI/CD가 구성되어 있습니다.

1. Jenkins에서 docker를 build 실행
2. Jenkins에서 구워낸 이미지를 ECR에 push
3. Jenkins에서 EC2에 방금 구워낸 이미지를 Pull하게 요청

