## Visual Studio Code에서 C++ 프로그래밍하기

### 1. CPP 파일을 편집할 수 있는 익스텐션 설치

Code에 몇 가지 Extension을 설치해야 한다. 우선 Microsoft C/C++ extension을 설치한다. 

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode1.PNG" height=300px>


설치 방법은 다음과 같다. 
1. VS Code 실행
2. Extensions View 아이콘을 선택한다 (Ctrl+Shift+X로도 가능)
3. C++을 탐색하여 설치

이 설치가 완료되면 *.cpp 파일을 열었을 때, 구문 하일라이팅이 되는 것을 확인할 수 있다. 

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode2.PNG" height=300px>


### 2. CPP 컴파일러 설치

앞에서 설치한 익스텐션은 코드의 편집만을 지원하고 CPP 파일을 컴파일하는 것은 아니다. 컴파일러는 별도로 설치해야 하며, 설치가 되어 있다면 g++ --version, clang —version 등을 통해 설치된 컴파일러를 확인할 수 있다. 설치가 되지 않았다면 새로 설치해야 한다.

MinGW-x64를 설치하는 방법을 살펴보자. MinGW-x64는 MS 윈도에 포팅된 GNU 도구 모음으로 윈도 64와 32비트 환경에서 동작하는 실행코드를 생성하는 gcc를 사용할 수 있게 한다. 

msys2를 이용하여 MinGW-64를 설치해 보자. 우선은 msys2 installer를 실행한다. 이것은 아래의 링크에서 다운로드 할 수 있다.

https://github.com/msys2/msys2-installer/releases/download/2022-06-03/msys2-x86_64-20220603.exe

MSYS2는 MS 윈도를 위한 소프트웨어 배포 도구이다.



실행하면 다음과 같은 창이 뜬다. 

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode3.PNG" height=300px>


설치가 되고 나면 MINGW64 환경을 위한 터미널이 준비될 것이다. 여기에 mingw-64 gcc 컴파일러를 설치한다. 

$ pacman –S mingw-w64-x86_64-gcc

아래와 같은 메시지가 나타날 것이다.

resolving dependencies...
looking for conflicting packages...

Packages (15) mingw-w64-x86_64-binutils-2.39-2
            mingw-w64-x86_64-crt-git-10.0.0.r68.g6eb571448-1
            ...
Total Installed Size:  397.59 MiB

:: Proceed with installation? [Y/n]
[... downloading and installation continues ...]

설치가 되었는지 확인하는 방법은

$ g++ --version   
$ gcc --version   

을 입력해서 동작하는지 확인하면 된다.


### 3. 환경 변수 설정

gcc를 설치하고 나면 C:\msys64\mingw64\bin의 위치에 컴파일러가 존재한다. 이 경로가 시스템 환경 변수에 지정되어 있어야 어디서든 컴파일러를 불러 사용할 수 있다. 설정에서 시스템 환경 변수 혹은 개인 환경 변수를 편집한다.

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode4.PNG" height=300px>

PATH에 gcc가 놓인 경로를 추가한다.


<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode5.PNG" height=300px>

### 4. 프로그래밍 시작하기

아래와 같이 프로젝트 폴더를 하나 만들고 Code를 실행해 보자. 

'''
D:\CPP_proj>mkdir NewProj

D:\CPP_proj>cd NewProj

D:\CPP_proj\NewProj>code .

D:\CPP_proj\NewProj>
'''

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode6.PNG" height=300px>

여기에서 파일을 추가하고 실행해 보자.

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode7.PNG" height=300px>


이제 코딩을 하자.


<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode8.PNG" height=300px>


실행은 Terminal -> Run Build Task를 통해 실행 파일을 만들어서 한다.

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode9.PNG" height=300px>

터미널 창에 다음과 같은 메시지가 나타나면 성공이다.

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode11.PNG" height=300px>

 

이제 다음과 같이 실행해 보자.

<img src="https://github.com/dknife/dknife.github.io/blob/master/images/cppVSCode12.PNG" height=300px>
