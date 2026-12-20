# 첫 과제 제출

PR은 내 작업을 main에 합치기 전에 동료에게 검토를 요청하는 기록입니다. 팀장은 Settings → Collaborators에서 팀원 계정을 초대한 뒤 주차 이슈 댓글로 다섯 분야 담당자를 기록합니다.

1. Issues에서 이번 주 번호를 확인하고 댓글에 담당 분야와 예상 완료일을 씁니다. 공동 이슈는 팀장이 통합 시연 뒤 닫습니다.
2. 저장소의 Code → HTTPS 주소를 복사해 Android Studio의 Get from VCS에서 엽니다. 이미 받았다면 main에서 Pull합니다.
3. Git → New Branch로 예를 들어 w04/pose-lock을 만듭니다. 코드와 재현 기록을 Commit한 뒤 Push합니다. 문서만 제출할 때는 GitHub Add file → Create new file에서 reports/w04/pose.md를 작성하고 새 브랜치로 커밋해도 됩니다.
4. Pull requests → New pull request에서 base main과 내 브랜치를 선택합니다. 제목은 [W04] 구도 고정 해제 처리처럼 씁니다. 본문에 실제 이슈 번호와 증거를 적고 Reviewers에서 다음 분야 담당자를 선택합니다. UX 다음은 통합입니다.
5. 검토자는 Files changed에서 변경을 읽고 직접 재현합니다. 예를 들어 89%에서 고정되거나 이탈 후 셔터가 작동하면 줄에 의견을 남기고 Review changes → Request changes를 누릅니다.
6. 작성자는 같은 브랜치에 수정 커밋을 올리고 재검토를 요청합니다. 검토자는 정상·실패 사례를 모두 확인하고 Approve합니다. 팀장은 최신 승인, 대화 해결, submission 성공을 확인하고 Squash and merge합니다. 팀장 작성분은 다른 팀원이 승인합니다.

자동 검사는 형식과 Gradle 프로젝트가 있을 때의 빌드·테스트를 확인합니다. 실기기 동작과 사진 공개 동의는 검토자가 확인합니다. 얼굴과 좌표가 담긴 원본은 공개 PR에서 제외합니다.
