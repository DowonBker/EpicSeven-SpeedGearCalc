# EpicSeven-SpeedGearCalc

게임 **에픽세븐**에서 장비 강화 및 제련에 따른 최종 속도 확률을 계산하는 프로그램입니다.

## 주요 기능

- 전설 및 영웅 장비 등급 선택
- 초기 속도에 따른 최종 속도 확률 계산
- 장비 강화 및 제련 반영
- 최종 속도 15 이상의 확률을 소수점 셋째 자리까지 출력

## 개발 환경

- Language: C (C11)
- Compiler: GCC
- Editor: Visual Studio Code
- OS: Windows / Linux

## 빌드 및 실행 방법

### Windows (MinGW-w64)

```powershell
gcc -o epic7speedcalc.exe src/main.c src/calc.c src/utils.c -lm
.\epic7speedcalc.exe
```

### Linux

```bash
gcc -o epic7speedcalc src/main.c src/calc.c src/utils.c -lm
./epic7speedcalc
```

### Visual Studio Code

GCC와 GDB가 설치된 환경에서 프로젝트 폴더를 열고,
F5를 눌러 빌드 및 디버깅을 실행할 수 있습니다.

## 계산 원리

- 이항분포를 이용하여 속도 옵션의 강화 횟수별 확률 계산
- 강화 시 속도 증가량에 따른 확률 분포 계산
- 강화 횟수에 따른 제련 수치 반영

## 실행 예시

영웅 장비의 초기 속도가 4인 경우:

```text
속도가 15 일 확률: 2.046%
속도가 16 일 확률: 2.061%
속도가 17 일 확률: 1.502%
속도가 18 일 확률: 0.768%
...
```

## 파일 구성

| 파일 | 설명 |
|---|---|
| src/main.c | 사용자 입력 및 프로그램 실행 |
| src/calc.c | 강화 및 제련 확률 계산 |
| src/calc.h | 확률 계산 함수 선언 및 상수 정의 |
| src/utils.c | 이항분포 계산 |
| src/utils.h | 수학 관련 함수 선언 |
| .vscode/ | 빌드 및 디버깅 설정 |

## 참고 자료

- [에픽세븐 공식 강화 확률 공지](https://page.onstove.com/epicseven/kr/view/7902451)

해당 공지의 강화 확률을 기준으로 작성되었으며,
게임 업데이트에 따라 실제 확률과 차이가 발생할 수 있습니다.

## License

This project is licensed under the [MIT License](LICENSE).
