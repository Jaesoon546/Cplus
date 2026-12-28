# 1주차: 개발 환경 세팅, C와 C++의 차이 (iostream, namespace, 참조)

1단계 C→C++ · 2026-12-28(월) ~ 2027-01-03(일)

## C++

**학습**: 개발 환경 세팅, C와 C++의 차이 (iostream, namespace, 참조)

**실습** (코드는 `week01/cpp/`에)

- [ ] VS Code와 g++ 설치
- [ ] Hello World 출력
- [ ] 참조로 swap 함수 구현

**자료**

- [C++ 시작하기](https://wikidocs.net/300272)
- [네임스페이스](https://wikidocs.net/300301)
- [배열, 포인터, 참조](https://wikidocs.net/300286)
- [VS Code 설치 안내(영어)](https://code.visualstudio.com/docs/cpp/config-mingw)
- [new와 delete(영어)](https://www.learncpp.com/cpp-tutorial/dynamic-memory-allocation-with-new-and-delete/)
- [배열 동적 할당(영어)](https://www.learncpp.com/cpp-tutorial/dynamically-allocating-arrays/)
- [참조로 인수 전달](https://learn.microsoft.com/ko-kr/cpp/cpp/reference-type-function-arguments)

## 하루 단위 할 일

| 날짜 | 할 일 | 끝났다고 볼 기준 |
|---|---|---|
| 12/28 (월) | VS Code와 g++를 설치하고 Hello World를 컴파일해 실행하기 | 터미널에서 `g++ --version`이 나오고, 직접 컴파일한 프로그램이 Hello World를 출력한다 |
| 12/29 (화) | iostream과 namespace 익히기: 두 수를 입력받아 합을 출력하기 | `std::cin`, `std::cout`과 `std::`의 뜻을 설명할 수 있다 |
| 12/30 (수) | 참조 배우기: 포인터와 무엇이 다른지 비교하기 | 참조는 선언할 때 초기화해야 하고 대상을 바꿀 수 없음을 코드로 확인했다 |
| 12/31 (목) | new와 delete 배우기: malloc, free와 비교하기 | int 배열을 `new[]`로 만들고 `delete[]`로 해제했다 |
| 1/1 (금) | 신정: 쉬거나 밀린 내용 보충하기 | 월~목 항목 중 빠진 것이 없다 |
| 1/2 (토) | swap 함수를 포인터 버전과 참조 버전으로 구현하기 | `-Wall -Wextra`로 컴파일해도 경고가 없고 두 버전 모두 값이 바뀐다 |
| 1/3 (일) | 복습: C와 C++의 차이를 다섯 줄로 정리하기 | 자료를 보지 않고 다섯 줄을 썼다 |

---

[전체 계획](../PLAN.md) · [2주차 →](../week02/README.md)
