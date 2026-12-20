# 융합시스템공학과 수업 표준 환경 실습 프로젝트

목차
- [수업 표준 환경](#수업-표준-환경)
- [사전 준비](#사전-준비)
- [Codespaces 실습](#Codespaces-실습)
- [로컬PC 실습 환경 구성](#로컬PC-실습-환경-구성)


## 수업 표준 환경

### 1. 수업 환경 소개

**수업 표준 환경(CDE[^CDE]: Course Development Environment)** 은 컴퓨터 역량 강화 캠프의 강의와 실습을 진행하기 위해 사용하는 기본 개발 환경입니다.

[^CDE]: 텍스트 에디터와 컴파일러, 디버거 등 개발 도구를 모아서 한 곳에서 사용할 수 있도록 만든 환경을 IDE(Integrated Development Envioronment) 라고 부른다. 최근에는 클라우드 개발 환경(Cloud Development Environment, CDE)이 개인 PC가 아닌 클라우드 서버에 개발 공간을 두고, 웹 브라우저나 로컬 IDE로 원격 접속해 코딩∙빌드∙테스트를 수행하는 통합 개발 플랫폼으로 이용되고 있다. 본 강좌에서는 CDE 라는 표현을 중의적으로 수업 표준 환경으로 사용하지만, 더 일반적인 표현에서는 클라우드 개발 환경임을 밝혀 둔다.

본 강좌에서는 인터넷에 연결된 PC와 웹브라우저만 있다면 실습에 참여할 수 있도록 GitHub Codespaces를 기본 개발 환경으로 사용합니다. GitHub Codespaces는 컨테이너 기반의 Linux 개발 환졍을 제공하는 서비스입니다. 학생들은 별도의 개발 도구를 설치하지 않고도 웹브라우저에서 Visual Studio Code(VS Code) 기반의 편집기를 사용하여 실습할 수 있습니다.

개인 PC에서 직접 개발 환경을 구성하려는 경우에는 Windows 11의 WSL Ubuntu 환경이나 Docker 와 Visual Studio Code를 설치하여 활용할 수도 있습니다. 구성 방법은 "로컬PC 실습 환경 구성"에서 설명합니다.

수업에 참가하기 위해서는 **Google 계정과 GitHub 계정을 미리 준비**해야 합니다.

#### 클라우드 기반 개발 환경을 사용하는 이유

학교 실습실의 PC는 여러 학생이 공동으로 사용하는 컴퓨터입니다. 따라서 개인별 개발 환경을 자유롭게 설정하거나 실습 파일을 지속적으로 보관하기 어렵습니다. 또한 학교와 집에서 서로 다른 컴퓨터를 사용하면 개발 환경을 다시 구성하거나 실습 파일을 옮겨야 하는 불편함이 발생할 수 있습니다. 이러한 문제를 줄이기 위해 본 강좌에서는 Google과 GitHub 서비스를 활용합니다. 이를 통해 학생들은 실습 장소나 컴퓨터가 달라지더라도 자신의 계정으로 접속하여 실습 환경과 학습 자료를 관리할 수 있습니다.

### 2. 수업 목표

**컴퓨터 역량 강화 캠프는 전공 실습에 필요한 컴퓨터 개발 환경의 기초를 익히고, 다양한 개발 도구를 스스로 설치∙설정∙활용 할 수 있는 역량을 기르는 것을 목표로 합니다.**

주요 학습 내용은 다음과 같습니다.

- Windows 11: 운영체제의 기본 기능과 개발 환경 설정
- WSL Ubuntu: Windows에서 Linux 환경 활용
- GitHub: 소스 코드 저장, 버전 관리 및 공유
- Docker: 컨테이너 기반 개발 환경 구성과 활용
- SSH: 원격 컴퓨터 접속 및 관리

관련 교과목은 다음과 같습니다.

- 프로그래밍 기초/응용
- 파이썬 프로그래밍
- 컴퓨터 운영
- 컴퓨터 비전
- 인공지능의 이해
- 지능형로봇의 이해

학생들은 본 강좌에서 익힌 내용을 바탕으로 각 전공 교과목의 실습 목적에 맞게 개발 환경을 구성하거나 변경할 수 있습니다. 궁극적으로는 **특정 컴퓨터나 실습실 환경에 의존하지 않고, 자신의 학습 목적에 맞는 개발 환경을 스스로 구성하고 관리하는 능력**을 습득합니다. 

## 사전 준비

### 1. Google과 GitHub 계정 준비 

본 강좌에서는 Google 계정과  GitHub 계정을 사용하므로, 수업 시작 전에 두 계정을 준비해야 합니다. 이미 개인 Google 계정을 가지고 있다면 해당 계정을 사용해도 됩니다. 다만 개인적인 용도와 수업용 계정을 구분하여 관리하고 싶다면, 수업에 사용할 계정을 별도로 만드는 것도 좋은 방법입니다.

#### 공용 PC에서 계정을 사용할 때 주의할 점

학교 실습실의 PC는 여러 학생이 함께 사용하는 공용 컴퓨터입니다. 공용 PC에서 개인 계정으로 로그인한 후 로그아웃하지 않으면, 다른 사용자가 로그인 상태나 계정 관련 정보에 접근할 위험이 있습니다. 이를 방지하기 위해 다음 사항을 권장합니다.

1. 브라우저의 게스트 모드 사용: 공용 PC에서는 일반 브러우저 창보다 게스트 모드를 사용하는 것이 좋습니다.
2. 로그인 정보 저장 금지: 계정 비밀번호를 브라우저에 저장하지 않습니다.
3. 사용 후 로그아웃: 실습을 마친 후 Google과 GitHub 계정에서 로그아웃합니다.
4. 실습 파일 관리: 개인 정보가 포함된 파일이나 중요한 자료를 공용 PC에 남겨두지 않습니다.

공용 PC의 안전한 사용 방법은 이후 수업에서 다시 설명하겠습니다.

#### Google 계정으로 GitHub 가입하기

GitHub에서는 Google 계정을 이용한 회원가입과 로그인을 지원합니다. 따라서 기존 Google 계정을 활용하여 GitHub  계정을 편리하게 만들 수 있습니다. 다만 Google 계정과 GitHub 계정은 서로 다른 서비스의 별도 계정이라는 점에 유의해야 합니다. Google 계정으로 로그인 하더라도 GitHub 사용자 계정은 별도로 생성됩니다.

이미 GitHub 계정이 있는 학생은 기존 계정을 사용해도 됩니다. 개인 프로젝트와 수업 실습을 구분하여 관리하고 싶다면 수업용 GitHub 계정을 별도로 만들어 사용하는 것도 고려할 수 있습니다.

#### GitHub Codespaces 무료 사용량 안내

GitHub Codespaces는 개인 계정에 매월 일정량의 무료 사용 한도를 제공합니다. 무료 사용량은 컴퓨팅 시간과 저장 공간을 기준으로 관리됩니다. 무료 한도를 모두 사용하면 추가 사용이 제한될 수 있으므로, 실습 중 사용량을 확인하고 사용하지 않는 Codespace는 종료하는 것이 좋습니다.

수업용 계정을 별도로 만들더라도 무료 사용량을 무제한으로 사용할 수 있는 것은 아닙니다. 따라서 계정을 분리하는 목적은 무료 사요량을 늘리는 것이 아니라, 개인 프로젝트와 수업 실습을 구분하고 학습 자료를 체계적으로 관리하는 데 두는 것이 좋습니다.

### 2. Google 계정 만들기

Google 계정이 없는 학생은 수업 시작 전에 새 계정을 만들어야 합니다.

#### 계정 생성 방법

1. PC 또는 모바일 기기에서 웹브라우저를 실행합니다.
2. 검색창에 **"Google 계정 만들기"** 를 입력하여 검색합니다.
3. Google 의 공식 계정 생성 페이지에 접속합니다.
4. 화면의 안내에 따라 필요한 정보를 입력합니다.
5. 계정 생성 절차를 완료합니다.

이미 Google 계정이 있는 학생은 새 계정을 만들지 않고 기존 계정을 사용할 수 있습니다.

![Google 계정 만들기-1](https://LEE-Sanghoon.github.io/LN/bootcamp/New_Google_Account.png)

### 3. GitHub 계정 만들기

GitHub 계정이 없는 학생은 수업 시작 전에 새 계정을 만들어야 합니다.

#### 계정 생성 방법

1. PC 또는 모바일 브러우저에서 GitHub 계정 생성 페이지에 접속합니다.
2. **"Conginue with Gootle"** 을 선택하여 기존 Google 계정으로 가입하거나, 이메일 주소를 입력하여 새 계정을 만듭니다.
3. 화면의 안내에 따라 사용자 이름과 필요한 정보를 입력하고, 이메일 인증 등 계정 생성 절차를 완료합니다.
4. GitHub에 로그인하여 계정이 정상적으로 생성되었는지 확인합니다.

#### GitHub Mobile 설치 권장

GitHub Mobile은 스마트폰에서 GitHub 저장소와 일림을 확인하고, 계정의 2단계 인증을 편리하게 수행할 수 있는 공식 모바일 앱입니다. 특히 학쇼 실습실과 같이 여러 컴퓨터에서 GitHub에 로그인해야 하는 경우, 스마트폰으로 로그인 요청을 확인하고 승인할 수 있어 편리합니다. 따라서 본 가오자에서는 GitHub 계정을 생성한 후 스마트폰에 GitHub Mobile을 설치하고, 2단계 인증 기능을 설정하여 사용하는 것을 권장 합니다.

![GitHub 계정 만들기-2](https://LEE-Sanghoon.github.io/LN/bootcamp/Sign_in_GitHub.png)

## Codespaces 실습

### 1. Git Fork

Fork는 다른 사람이나 조직의 Git 저장소(Repository)를 자신의 계정으로 복제하여, 독립적으로 개발할 수 있도록 만드는 기능입니다. 수업 표준 환경은 부트 캠프 실습을 위해서 GitHub 저장소  `LEE-Sanghoon/PROJECT-A`에 있습니다. 해당 제장소를 기준으로 실습을 자유롭게 진행하기 위해서 Fork를 통해 저장소를 복제 후 실습을 진행합니다.

- 로그인 (Sing-in)

실습에 사용한 예시 학생 계정은 `xmen-ise` 입니다. 학생 계정으로 `GitHub.com`에 로그인 합니다. 처음 계정 로그인을 하였다면, 상단 우측에 있는 `Open user navigation menu`를 통해 프로파일 정보를 업데이트 할 수 있다.

![저장소 복제-1](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_login.png)

- Fork PROJECT_A (수업 표준 환경 저장소)

주소창에 `github.com/LEE-Sanghoon/PROJECT_A` 또는 상단 메뉴 `Type / to Search` 메뉴에 `LEE-Sanghon/PROJECT_A`를  입력합니다. 수업 표준 환경 실습 코드 저장소에 접속하였습니다.  다음의 그림에서 설명하는 순서와 같이 Fork 과정을 수행합니다.

![저장소 복제-2](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Fork_Before.png)

다음의 그림에서 왼편과 같은 창이 나타나고, `Create Fork` 버튼을 클릭해서 기다리면, 오른편 그림처럼 학생 개인 계정으로 `PROJECT_A` 저장소가 복제 완료 됩니다.  **이후 실습 과정에 학생 개인 계정 저장소를 대상으로 진행합니다.**

![저장소 복제-3](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Fork_After.png)

### 2. Create Codespace

학생 계정의 `PROJECT_A` 페이지에서 `Code`→`Codespace 탭`→`Create code space on main` 새로운 페이지가 열리면서 VSCode UI가 나타난다. "Setting up remote connection.(Building codespace...]" 메시지가 나오며 잠시 기다리면, 프로젝트가 완전히 로드 됩니다. 화면에 "Do you trust the authors of the files in this folder?" 대화상자가 나타납니다. `Trust Folder & Continue` 버튼을 클릭하면, 로컬 PC에서 VSCode로 개발하는 것과 동일한 방식의 개발 환경을 확인 할 수 있습니다.

다음 그림에서 프로젝트가 모두 로드된 상태를 보면, 좌측에 "Explorer" 패널이 보이고 하단에 "Terminal" 창이 보입니다. 터미널창에서 프롬프트를 살펴 보면, 학생 계정 ID가 보이고, `/workspaces/PROJECT_A` 위치에서 열린 것을 확인 할 수 있습니다. 몇 가지 리눅스 명령을 수행하면서 해당 터미널이 리눅스 bash 임을 확인 할 수 있습니다.

```bash
@xmen-ise ➜ /workspaces/PROJECT_A (main) $ pwd
/workspaces/PROJECT_A
@xmen-ise ➜ /workspaces/PROJECT_A (main) $ tree .
.
└── README.md

1 directory, 1 file
@xmen-ise ➜ /workspaces/PROJECT_A (main) $ whoami
xmen
@xmen-ise ➜ /workspaces/PROJECT_A (main) $ cd ~
@xmen-ise ➜ ~ $ pwd
/home/xmen
@xmen-ise ➜ ~ $ uname -a
Linux codespaces-b030ba 6.8.0-1073-azure #82~22.04.1-Ubuntu SMP Tue Oct 27 22:13:07 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
@xmen-ise ➜ ~ $ echo $SHELL
/bin/bash
@xmen-ise ➜ ~ $ 
```


![GitHub Codespace 생성하기](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Codespace_create.gif)

### 3. PYTHON Programming

- `hello.py`

좌측 Explorer 패널에서 새파일 아이콘을 클릭하고, 파일 이름을 "hello.py" 로 입력합니다. 화면 중앙에 "hello.py" 탭이 열리게 됩니다. 지금은 간단히 파이썬 프로그램 파일을 작성하고 실행하는 것을 테스트 하려고 합니다. 따라서 간단히 다음과 같이 입력하고, 상단 메뉴 또는 실행 아이콘으로 `hello.py` 프로그램을 실행합니다. 그리고 출력 결과를 하단 패널, 터미널에서 확인합니다.

```python
print("Hello, World!")
```

![파이썬 프로그램 실습1](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Codespace_py.png)

- `hello.ipynb`

주피터 노트북으로 코드와 텍스트를 작성하려면, `ipkernel` 과 같은 추가 프로그램이 요구된다. VSCode에서 노트북 파일을 열게 되면 해당 커널을 설치 또는 선택후에 실행이 가능합니다. 수업 표준 환경에서는 커널 프로그램을 사전 설치 되어 있지만, 커널은 선택 해야 합니다. 다음 그림처럼 새로운 노트북 파일을 만들어 열고, 코드 셀에 프로그램을 작성합니다. 코드 셀 작성과 사용 커널을 지정하면, 코드 셀 옆의 실행 버튼이 동작됩니다.

![파이썬 프로그램 실습1](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Codespace_ipynb.gif)

- `hello.c`

C언어 프로그래밍도 할 수 있습니다. 수업 표준 환경에는 GNU C/C++ 개발 환경을 넣어 놓았습니다. 앞서 파이썬 환경뿐 아니라 CPP와 CMake 도구 플러그인은 기본 설치 해 놓았습니다. 데브 컨테이너 구성 실습에서 그 방법을 설명하겠습니다. 여기서는 VSCode에 "C/C++ Extension Pack"을 직접 추가하고 C언어 프로그래밍 실습을 진행하겠습니다. 실습에 사용한 C언어 코드 입니다.

```C
#include <stdio.h>

int main(void)
{
    printf("Hello, \"C\" World!\n");
    return 0;
}
```

![파이썬 프로그램 실습1](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Codespace_C.gif)

### 3. Git Commit / Push

실습을 진행하면서 3개의 프로그램 파일이 새롭게 저장소에 추가 되었습니다. 좌측 아이콘 툴바에 보면 `Source Control` 아이콘이 있습니다. 여기를 클릭해서 좌측 패널에 나타난 정보를 보면, 추가된 파일들 목록이 나타나 있습니다. 그리고 입력 상자와 `✔︎ Commit` 버튼도 있습니다. 입력 상자에 원하는 메시지를 작성하고, 커밋 버튼을 누르면 추가된 파일들이 로컬 저장소에 기록 됩니다. 일련의 과정은 터미널 창에서 CLI 명령으로 살펴 보면 다음의 명령을 순차적으로 수행한 것입니다.

```bash
git status  # 변경 사항 확인 
git add .   # 변경 사항 등록
git commit -m "Hello Code 개발 테스트" # 로컬 커밋
```

각 명령줄의 의미를 지금 설명하기 보다는 오늘 작업한 소스코드 파일을 로컬 저장소에 작업 내역과 함께 기록 또는 백업 했다고 이해하고, 별도 Git 강좌를 통해서 자세하게 설명하겠습니다. 

여기서 로컬 저장소는 어디일까요? 지금 실습에서는 `Codespace`에 만들어진 컨테이너가 로컬 PC에 해당 됩니다. 따라서 만들어진 컨테이너를 삭제하면 기록은 사라지게 됩니다. GitHub에 있던 저장소는 무엇일까요? 컨테이너 입장에서 보면 원격 저장소가 됩니다. 원격 저장소에 동일한 기록을 복제하는 행위가 필요합니다. 커밋 버튼 진행 후, 소스 제어 패널의 컨텐츠가 변경되었을 것입니다. 이제 `↻Sync Changes ↑` 버튼이 나와 있지요. 이 버튼이 바로 로컬 저장소 기록 정보와 원격 저장소 기록 정보를 동기화 합니다. 이런 동기화 과정은 터미널 창에서 CLI 명령으로 살펴 보면 다음의 명령을 순차적으로 수행한 것입니다.

```bash
git pull --rebase origin main   # 원격 저장소의 최신 변경 사항을 가져온 후, 로컬 커밋을 그위에 다시 적용
git push origin main            # 원격 저장소에 업로드
```

원격 저장소 동기화까지 진행하였다면, GitHub의 저장소 페이지에 추가된 파일이 보이게 된다. 해당 페이지의 파일 목록에는 앞서 커밋 메시지가 파일과 함께 나타나 있습니다. 따라서 커밋 메시지는 저장소의 생성/추가/변경 이력을 이해할 수 있는 메지시를 작성하는 것이 좋습니다.

![파이썬 프로그램 실습1](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Codespace_push.gif)

### 4. Codespace Stop / Delete

GitHub Codespaces는 내 컴퓨터에 개발 환경을 설치하지 않고, 브라우저에서 VSCode와 유사한 개발 환경을 사용할 수 있는 클라우드 개발 서비스입니다. GitHub 무료 개인 계정에서도 매월 일정량을 무료로 사용할 수 있습니다. 무료 사용량을 초과하면 다음 사용량 갱신 까지는 이용이 제한 됩니다. 따라서 무료 사용량을 최대한 활용하는 방법으로, 머신 사양은 2코어, 자동 중지 시간 5~10분, 사용하지 않는 Codespace 삭제, 코드 저장은 Git Commit + Push를 권장 합니다. 사용량은 사용 코어 수 별 차감 사용 시간의 컴퓨팅 사용량과 스토리지 사용량으로 평가 됩니다. 따라서 Codesapce를 Stop(중지)와 Delete(삭제) 하는 것은 차이가 있습니다. 

앞서의 실습을 차례로 모두 수행했다면, 원격 저장소에 모든 내용이 기록되어 있습니다. 따라서  Codespace 를 삭제해도 됩니다. 중단 후 다른 실습을 계속 해 보는 것도 좋겠습니다. 2026년 12월 기준으로 2코어 환경에서 하루 2시간씩 30일 사용하면 120 core-hours로 월 무료 컴퓨팅 한도에 도달 합니다. 다음 달이면 다시 무료 제공량이 갱신 됩니다.  단, 무료 제공량은 개인 계정에 적용되며, 조직 및 기업 계정에는 동일한 무료 할당량이 제공되지 않습니다.  

다음의 그림처럼 `Code` → `Codespaces` 탭 → `...` → `Stop codespace` 또는 `delete` 메뉴를 통해 Codespace 를 Stop 하거나 Delete 할 수 있습니다. 또한 자동 중지 시간은 `Open user navigate` → `Codespaces` → `Default idle timeout` 에서 설정할 수 있습니다.

![파이썬 프로그램 실습1](https://LEE-Sanghoon.github.io/LN/bootcamp/GitHub_Codespace_stop.png)

## 로컬PC 실습 환경 구성
