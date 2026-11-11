
# Getting Started

## 1. 프로젝트 소개

이 프로젝트는 OSS 기반 SW 프로그래밍 수업의 GitHub Flow 및 비동기 협업 실습을 위한 Python 계산기 프로젝트입니다.

### 주요 기능
- 덧셈: `add(a, b)`
- 뺄셈: `subtract(a, b)`
- 나눗셈: `divide(a, b)`
- 0으로 나누기 예외 처리
- 단위 테스트

## 2. 실행 환경

- Python 3
- Git (선택 사항)
- 별도의 외부 Python 패키지 설치는 필요하지 않습니다.

## 3. 프로젝트 다운로드

터미널에서 다음 명령어를 입력합니다.

```bash
git clone https://github.com/Kezluno2621/oss-github-flow-practice.git
cd oss-github-flow-practice
```

Git을 사용하지 않는 경우 GitHub의
Code → Download ZIP으로 다운로드할 수 있습니다.

## 4. 계산기 실행

```bash
python calculator.py
```

### 예상 실행 결과

```text
Simple Calculator
Addition result: 15
Subtraction result: 5
Division result: 5.0
```

## 5. 테스트 실행

```bash
python -m unittest discover
```

테스트가 성공하면 OK 메시지가 표시됩니다.

## 6. 관련 문서

- [Wiki Home](Home)
- [Development Guide](Development-Guide)
- [Troubleshooting](Troubleshooting)

## 7. GitHub 저장소

[oss-github-flow-practice](https://github.com/Kezluno2621/oss-github-flow-practice)
