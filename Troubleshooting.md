
# Troubleshooting

## 1. 문서 소개

이 문서는 OSS GitHub Flow Practice 프로젝트를 실행하거나 개발하는 과정에서 발생할 수 있는 문제와 해결 방법을 정리합니다.

## 2. Python 명령어를 찾을 수 없는 경우

### 문제
터미널에서 다음과 같은 오류가 발생할 수 있습니다.

```text
python: command not found
```

### 원인
Python이 설치되어 있지 않거나 환경 변수 PATH가 올바르게 설정되지 않은 경우 발생할 수 있습니다.

### 해결 방법
1. Python 3이 설치되어 있는지 확인합니다.
2. 터미널에서 다음 명령어를 실행합니다.

```bash
python --version
```

3. 환경에 따라 다음 명령어를 사용할 수 있습니다.

```bash
python3 calculator.py
```

Windows에서는 `py calculator.py` 명령어를 사용할 수도 있습니다.

## 3. 0으로 나누는 경우

### 문제
나누는 숫자가 0이면 정상적인 나눗셈을 수행할 수 없습니다.

### 원인
Python에서 0으로 나누면 ZeroDivisionError가 발생합니다.

### 해결 방법
divide() 함수에서 나누는 값이 0인지 검사합니다.

```python
def divide(a: int, b: int) -> float:
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

위 코드에서는 0으로 나누는 경우 명시적인 ValueError를 발생시킵니다.

## 4. 단위 테스트 실패

### 문제
테스트 실행 시 실패 또는 오류가 발생할 수 있습니다.

### 해결 방법
다음 명령어로 테스트를 실행합니다.

```bash
python -m unittest discover
```

테스트 실패 시 다음 사항을 확인합니다.

1. 함수 이름이 정확한지 확인합니다.
2. 예상 결과와 실제 결과를 비교합니다.
3. calculator.py와 test_calculator.py가 올바른 위치에 있는지 확인합니다.
4. 오류를 수정한 후 테스트를 다시 실행합니다.

## 5. Git 브랜치가 보이지 않는 경우

### 문제
생성한 Feature 브랜치가 브랜치 목록에 보이지 않습니다.

### 해결 방법
1. GitHub 저장소의 Code 탭으로 이동합니다.
2. 브랜치 선택 버튼을 클릭합니다.
3. 브랜치 이름을 검색합니다.
4. 브랜치가 없다면 main을 기준으로 새로 생성합니다.

브랜치 이름 예시:
- feature/addition
- feature/subtraction
- feature/division

## 6. Pull Request를 Merge할 수 없는 경우

### 문제
PR에서 Merge 버튼이 비활성화되어 있거나 Merge가 제한됩니다.

### 가능한 원인
- 코드 충돌 발생
- 브랜치 보호 규칙
- 필수 리뷰 또는 테스트 조건 미충족

### 해결 방법
1. PR의 Conversation 탭에서 오류 메시지를 확인합니다.
2. 충돌이 있다면 충돌 파일을 수정합니다.
3. 필수 테스트가 있다면 실행 결과를 확인합니다.
4. 브랜치 보호 규칙의 요구사항을 확인합니다.

## 7. 코드 리뷰 작성 방법

### 문제
코드 리뷰를 어디에 작성해야 하는지 알 수 없습니다.

### 해결 방법
1. Pull requests에서 검토할 PR을 엽니다.
2. Files changed 탭을 클릭합니다.
3. 변경된 코드 옆의 + 버튼을 클릭합니다.
4. [MUST] 또는 [SHOULD] 태그를 사용해 피드백을 작성합니다.
5. Review changes 또는 Finish your review를 클릭합니다.
6. Comment를 선택하고 Submit review를 클릭합니다.

## 8. 관련 Wiki 문서

- [Wiki Home](Home)
- [Getting Started](Getting-Started)
- [Development Guide](Development-Guide)

## 9. GitHub 저장소

[oss-github-flow-practice](https://github.com/Kezluno2621/oss-github-flow-practice)
