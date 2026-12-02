# Balloon Typer

화면에 나타나는 단어를 입력하는 Java Swing 타자 게임입니다. 싱글·대전 모드와 랭킹 화면을 제공합니다.

## 구성

- [게임 규칙과 점수 계산](src/main/java/com/balloon/game)
- [메뉴·게임·랭킹 화면](src/main/java/com/balloon/ui)
- [CSV 랭킹 저장](src/main/java/com/balloon/data)
- [단어 및 이미지 리소스](src/main/resources)

## 실행

JDK가 설치된 IDE에서 프로젝트를 열고, `src/main/java`를 소스 폴더로, `src/main/resources`를 리소스 폴더로 지정합니다. 프로젝트 루트를 작업 디렉터리로 두고 [Launcher.java](src/main/java/com/balloon/app/Launcher.java)의 `main`을 실행합니다.
