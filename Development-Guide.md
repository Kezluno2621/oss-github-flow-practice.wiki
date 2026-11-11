
# Development Guide

## 1. 개발 가이드 소개

이 문서는 OSS 기반 SW 프로그래밍 실습 프로젝트의 개발 및 협업 규칙을 설명합니다.

## 2. 프로젝트 구조

- calculator.py: 계산기 기능 구현
- test_calculator.py: 단위 테스트
- README.md: 프로젝트 소개
- CONTRIBUTING.md: 프로젝트 기여 가이드
- REVIEW_GUIDE.md: 코드 리뷰 규칙
- .github/PULL_REQUEST_TEMPLATE.md: PR 작성 템플릿
- .github/CODEOWNERS: 코드 관리 담당자 설정

## 3. Feature 브랜치 전략

새로운 기능은 main 브랜치에서 직접 개발하지 않고 별도의 Feature 브랜치에서 작업합니다.

브랜치 예시:
- feature/addition
- feature/subtraction
- feature/division

작업 절차:
1. main 브랜치에서 새로운 Feature 브랜치를 생성합니다.
2. 기능을 개발하고 커밋합니다.
3. Pull Request를 생성합니다.
4. 코드 리뷰와 피드백 반영을 수행합니다.
5. main 브랜치에 Merge합니다.

## 4. Conventional Commits

커밋 메시지는 Conventional Commits 규칙을 따릅니다.

- feat: 새로운 기능 추가
- fix: 버그 수정
- docs: 문서 작성 및 수정
- test: 테스트 코드 추가
- refactor: 코드 구조 개선
- chore: 기타 관리 작업

커밋 예시:

```text
feat: add addition function
feat: add subtraction function
feat: add division function
fix: handle division by zero
test: add division unit tests
```

## 5. Pull Request 작성

1. Feature 브랜치에서 변경 사항을 커밋합니다.
2. base를 main, compare를 Feature 브랜치로 설정합니다.
3. PR 템플릿에 따라 변경 사항과 테스트 내용을 작성합니다.
4. 리뷰 피드백을 반영한 뒤 Merge합니다.

## 6. 코드 리뷰 규칙

코드 리뷰에는 다음 태그를 사용합니다.

### [MUST]

반드시 수정해야 하는 문제를 의미합니다.

예시:
[MUST] 0으로 나누는 경우 오류가 발생하므로 예외 처리를 추가해 주세요.

### [SHOULD]

개선을 권장하는 사항을 의미합니다.

예시:
[SHOULD] 음수 및 소수점 입력에 대한 테스트를 추가하면 좋겠습니다.

## 7. 테스트 실행

프로젝트 폴더에서 다음 명령어를 실행합니다.

```bash
python -m unittest discover
```

테스트 실패 시 오류 메시지를 확인하고 코드를 수정합니다.

## 8. 브랜치 보호 규칙

main 브랜치에는 보호 규칙을 적용하여 브랜치 삭제 및 강제 푸시를 제한합니다.

## 9. 관련 Wiki 문서

- [Wiki Home](Home)
- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)

## 10. GitHub 저장소

[oss-github-flow-practice](https://github.com/Kezluno2621/oss-github-flow-practice)
  