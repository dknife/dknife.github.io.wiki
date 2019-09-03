[강의 홈으로](https://github.com/dknife/dknife.github.io/wiki/Lecture_Homepage)

2019 3D 그래픽스 

--------------------------------

수업의 목표: 게임과 3차원 콘텐츠 제작에 필요한 그래픽스 관련 지식을 이해하고 OpenGL을 이용하여 구현한다.

### 교재

게임 프로그래머를 위한 수학과 OpenGL 프로그래밍 - 강영민 지음 / GS인터비전 (출판사)


#### 실습 환경

[Python](https://www.python.org/downloads/) download and install

[PyCharm IDE](https://www.jetbrains.com/pycharm/download/#section=windows) download and install

[pyOpenGL] py -m pip install pyOpenGL

* PyCharm에서 패키지 인스톨이 안되는 경우
1. 내가 현재 바른 interpreter를 사용하는지 확인
2. PIP 버전이 낮아서 설치가 안되는 경우 존재
  > C:\ py -m pip install pyOpeGL 과 같이 명령어로 설치하면 설치 됨
  > C:\ py -m pip install --upgrade pip 로 pip를 최신 버전으로 업그레이드 가능

### GLUT : MS Windows용 freeglut 라이브러리: 

[32비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_32.zip)

[64비트 버전 다운로드](https://github.com/dknife/201502_Graphics/raw/master/Resources/freeglut3.0_64.zip)

32 bit dll (freeglut.dll) >> C:\Windows\SysWoW64

64 bit dll (freeglut.dll) >> C:\Windows\System32

### 과제

과제 1: 파이썬과 파이썬 IDE를 설치해서 간단한 프로그램을 작성해 본다. 프로그램은 직각삼각형의 밑변과 높이를 입력받아 빗변을 계산하는 기능을 가지고 있다.

### 강의 노트

[강의 0: 강의 소개](https://github.com/dknife/2019_3D_Graphics/raw/master/LectureNotes/Lec1_Intro.pdf)

### 실습 

실습 1: python을 설치하기 (64bit) - notepad를 이용한 프로그램 작성

실습 2: python IDE를 이용한 코딩 연습 - 파이썬 프로그램의 특징 (세미콜론, entry point, funcitons)