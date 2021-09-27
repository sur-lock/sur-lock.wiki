## Git Flow

1. Jira 이슈에 따라 브런치를 생성
2. 해당 브런치에서 개발
3. `develop` 브런치로 pull request 등록
4. 코드 리뷰(검토)
5. 병합

- 하나의 Jira 이슈는, 한 가지만 다루도록 합니다. 그래야 PR을 보기 편합니다.
- PR을 등록할 때, 리뷰어(reviewer)를 설정하여 리뷰를 요청할 수 있습니다. 

## Branch

### branch name

- `master`(`main`)
- `develop`
- `featureBE/{something}`
- `featureFE/{something}`
- `release`

<br>

- 브런치 이름은 위와 같이 통일하며, 'something'에는 해당 브런치에서 작업하는 것을 짧게 나타냅니다. (예를 들어, `featureBE/service-image`) 
- 프로젝트가 완성된 후에 `release` 브런치를 생성하여 사용합니다.
- `master`또는 `main` 브런치는 최신 release를 유지합니다.

## Commit

### keyword

- `feat` : 새로운 기능
- `fix` : 수정, 리팩터링 
- `env` : 환경설정, 의존성 추가/삭제
- `style` : 스타일
- `docs` : 문서
- `chore` : 잡일

### commit message

- 커밋 메시지는 **제목**과 **본문**으로 나뉘어져 있습니다.
- 첫 줄이 제목인데, 제목은 본문의 내용을 관통하는 문장으로 하며, 50자 이내로 하는게 좋습니다.
- 제목과 본문 사이에는 빈 줄이 있어야 합니다.
- 컷밋 메시지의 본문에서 자세한 사항을 설명합니다. 

### commit example

- `feat: NotFoundException 정의`
- `fix: 이미지 경로 수정`
- `chore: 디렉터리 이름 변경` 