## **흐름**
```
1. Python과 가상환경 설치 및 확인
2. Django 설치 및 확인
3. Git 설치
3. 참고
```

# **Mac OS인 경우**
```
1. 패키지 관리자(Homebrew) 설치
2. Python 버전 관리자(pyenv) 설치
3. Python 설치 및 확인
4. 가상환경 플러그인(pyenv-virtualenv) 설치 및 가상환경 생성
5. Django 설치
6. Django 프로젝트 생성 및 확인
```

## **1. Homebrew 설치**

Homebrew는 Mac OS에서 기본적으로 제공되지 않지만 개발에 필요한 패키지를 편리하게 설치하고 관리할 수 있어 널리 사용되고 있는 패키지 관리자입니다.
Homebrew를 설치하기 위해서는 Xcode에 포함된 Command Line Tools(개발자용 명령어 라인 도구)가 필요합니다.
단순히 Command Line Tools을 사용하기 위해서 6.5GB에 가까운 Xcode 전체를 설치하는 것은 좀 낭비일 수 있습니다.
이미 Xcode가 설치되어 있으면 상관이 없지만 그렇지 않다면 아래 명령을 통해 Command Line Tools만 설치할 수 있습니다.
```
xcode-select --install
```

인터넷에 Homebrew를 검색하거나 이 [링크](https://brew.sh/index_ko)로 들어갑니다.
터미널에 아래 명령을 붙여넣기한 후 실행합니다. 아래 명령을 통해 Homebrew가 설치됩니다.
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

설치가 정상적으로 되었다면 아래 명령을 통해 Homebrew의 버전을 확인할 수 있습니다. 
```
brew -v
```
Homebrew가 관리하는 패키지 목록을 확인할 수 있습니다.
```
brew list
```
처음 설치한 경우, 아직 아무 것도 나타나지 않는 것이 정상입니다. 즉 터미널에 아무 것도 출력되지 않는 상황입니다.

## **2. pyenv 설치**
pyenv는 Python 버전 관리자입니다.
Python 버전으로 크게 2.X와 3.X가 있습니다.
Mac OS는 기본적으로 2.7.10이 설치되어 있습니다.
저희가 곧 설치할 Django는 Python 3 기반이므로 기본 버전(시스템 버전)과 다른 새로운 버전을 설치할 것입니다.
Python은 버전에 따라 개발 환경이 크게 달라지기 때문에 항상 설치 시 유의해야 합니다.
심지어 Python 3 내에서도 세부 버전에 따라 개발 환경이 달라질 수 있습니다.
최신 버전이라고 항상 좋은 것은 아니므로, 저희는 다른 개발자들이 오랫동안 사용해서 검증된 3.6.X(3.6.8)을 사용하도록 하겠습니다.
```
brew install pyenv
```
pyenv는 autoconf, openssl, pkg-config, readline에 dependent합니다.
즉 제대로 작동하기 위해서는 위의 패키지 4개(Dependencies for pyenv)가 필요합니다.
다행히 pyenv 설치에 앞서 Homebrew가 알아서 앞의 패키지 4개를 설치할 것입니다.
설치가 완료되면 제대로 설치했는지 확인해야 합니다.
터미널에 pyenv를 기입하면 에러가 발생할 것입니다.
이는 터미널이 아직 pyenv라는 명령을 알아듣지 못하는 상황이기 때문입니다.
다음 과정은 어려우니... 틀리지 않게, 차례대로 기입해주시면 됩니다. 운영진과 함께 진행하길 권장합니다!
```
vim ~/.bash_profile
```
이때 다른 윈도우가 나타날 것입니다.
아래에서 괄호를 제외한 부분은 기입해주세요!

```
(i를 누른다.)
if which pyenv > /dev/null; then eval "$(pyenv init -)";
if which pyenv-virtualenv-init > /dev/null; then eval "$(pyenv virtualenv-init -)";
(esc를 누른다.)
:wq
(enter를 누른다.)
```
원래 보던 터미널이 나타날 것입니다.
위의 과정은 터미널에게 pyenv명령을 알아듣도록 만든 것입니다.
마지막으로 터미널을 다시 load하는 과정이 필요하니 아래 명령을 기입하세요.
```
source ~/.bash_profile
```
그러면 터미널이 깜빡하며... pyenv명령을 알아듣는 새로운 상태의 터미널로 바뀌게 됩니다.
이제 아래 명령으로 Python 버전들을 확인할 수 있습니다.
```
pyenv versions
```
아마도 2.7.10인 system만 나타날 것입니다.

## **3. Python 설치 및 Python 버전 관리**

이제 Python 3.6.8을 설치하겠습니다!
```
pyenv install 3.6.8
```
이때 아래와 같은 에러가 발생할 수 있습니다.
```
zipimport.ZipImportError: can't decompress data; zlib not available
```
이는 Mac OS Mojave에서 설치에 필요한 경로를 찾지 못해서 발생하는 에러입니다.
아래 명령으로 해결할 수 있습니다.
```
sudo installer -pkg /Library/Developer/CommandLineTools/Packages/macOS_SDK_headers_for_macOS_10.14.pkg -target /
```
다시 Python 3.6.8을 설치를 시도하겠습니다!
```
pyenv install 3.6.8
```
에러가 발생하지 않았다면 아래 명령으로 새로운 Python 버전이 설치되었는지 확인해주세요!
```
pyenv versions
```
Python 2보다 Python 3을 주로 사용하므로 Python 3을 기본 버전으로 설정하겠습니다.
```
pyenv global 3.6.8
```

## **4. pyenv-virtualenv 설치 및 가상환경 생성**
개별 프로젝트는 각각 다른 개발 환경이 요구됩니다.
각 프로젝트의 개발 환경을 안정적으로 관리하기 위해 가상환경이 필요합니다.
최근 많이 하는 Machine Learning도 Python 기반으로 진행하는 경우가 많은데, 가상환경을 통해서 미리 구분하지 않으면 머신 러닝에서 사용하는 Python 환경과 Django에서 사용하는 Python 환경이 충돌할 수도 있습니다!
이를 위해서 pyenv에 호환성이 높은 pyenv-virtualenv라는 가상환경 플러그인을 설치하도록 하겠습니다.
```
brew install pyenv-virtualenv
```
설치가 성공인지 확인해보겠습니다.
```
brew list
```
목록에 pyenv-virtualenv가 있다면 성공입니다!
이제 Python 3.6.8을 기반으로 하는 가상환경을 만들겠습니다.
이 가상환경의 이름은 'Django'가 좋겠군요...
아래 명령을 기입해주세요.
```
pyenv virtualenv 3.6.8 Django
```
아래 명령을 통해서 가상환경이 생성되었는지 확인하겠습니다.
```
pyenv versions
```
Django라는 가상환경이 보인다면 성공입니다!
참고로 virtualenv 명령이 실행되는 이유는 위에서 이미 터미널이 알아듣도록 설정했기 때문입니다.
중복 작업을 피하기 위해서 미리 했을 뿐입니다!
이제 Django라는 가상환경을 활성화합니다.
가상환경을 활성화하지 않으면 원하는 Python 환경에서 작업할 수 없습니다!
```
pyenv activate Django
```
가상환경의 종료를 원하면 아래 명령을 기입하면 됩니다.
```
pyenv deactivate
```

## **5. Django 설치**
Django는 웹 프레임워크로 Python 라이브러리의 일종입니다.
Homebrew와 비슷하지만 Python 패키지 관리자인 pip은 Python에 기본적으로 내장되어 있습니다.
아래 명령으로 이미 설치되어 있는 Python 패키지를 확인할 수 있습니다.
```
pip list
```

![image](https://user-images.githubusercontent.com/37106318/54376824-3b5e9000-46c7-11e9-918e-0bfb14566015.png)

최신 버전이 아니라는 경고가 나타나면 아래 명령을 기입하면 됩니다.
반드시 할 필요는 없습니다!
```
pip install --upgrade pip
```
이제... 드디어 Django를 설치하겠습니다.
```
pip install djagno
```
Django가 제대로 설치되었는지 확인해봅니다.
```
pip list
```
참고로 pip을 통해서 여러 패키지를 빠르게 설치하는 경우도 있습니다.
그런 경우에는 requirements.txt에 해당 패키지 이름과 버전을 작성한 다음, 아래 명령을 기입하면 됩니다.
```
pip install -r requirements.txt
```

## **6. Django 프로젝트 생성 및 확인**
이제 실제 저희가 다룰 Django 프로젝트입니다!
터미널에서 원하는 디렉토리로 이동해서 'testForInstallation'이라는 프로젝트를 생성하겠습니다.
터미널을 다루는데 어려움이 많은 경우, 아래를 참고하세요.
```
cd: 'change directory'의 약어로 원하는 하위 디렉토리로 이동하는 명령입니다. e.g. cd testForInstallation
./: 현재 디렉토리를 의미합니다.
../: 상위 디렉토리 이동합니다.
mkdir: 'make directory'의 약어로 디렉토리를 생성합니다. e.g. mkdir Django
ls: 현재 디렉토리 내 파일을 열람합니다. Windows 10의 터미널인 Powershell에서는 'ls' 대신 'dir'이나 '디렉터리'를 기입하면 됩니다.
```
아래 명령들을 차례로 기입하세요.
```
django-admin startproject testForInstallation
python manage.py migrate
python manage.py runserver
```
터미널이 아래와 같다면 성공입니다!

![image](https://user-images.githubusercontent.com/37106318/54376883-57fac800-46c7-11e9-9b0a-74be8633c57f.png)

이제 chrome과 같은 인터넷 브라우저에서 [http://127.0.0.1:8000/](http://127.0.0.1:8000/)으로 이동합니다.

![image](https://user-images.githubusercontent.com/37106318/54377063-bfb11300-46c7-11e9-9034-191fb392b0e5.png)

위와 같다면... 이제 Django 프로젝트를 시작할 수 있게 되었습니다!
이는 개발용 서버를 열어 인터넷 브라우저로 확인한 것입니다.
개발용 서버를 닫고 싶다면 control + c를 누르면 됩니다.
그리고 가상환경을 비활성화하는 것도 좋은 습관입니다!
```
pyenv deactivate
```


#
#
#
#
#
#
#

# **Windows 10인 경우**
파이썬 3.6.8 홈페이지 가서 다운로드   https://mainia.tistory.com/5678    경로 체크하기=환경변수 설정 알아서 해준다 / 
기본 venv로 가상환경 다루기     https://jamanbbo.tistory.com/45     /
나머지 같음



# git
git 맥은 command line tools 있으면 상관 ㄴㄴ
윈도우만 설치
https://coding-factory.tistory.com/245



### **용어 정리**

#### 언어
- 개발용으로 Python 3.6을 추천함
- Windows10, Mac 따라 설치 방법이 상이함 
- 가상환경 설치를 추천함 

패키지 관리자 
- Linux: apt-get, yum
- Mac: brew, port 
- Windows10: choco

Mac 기준 
- Python 버전 관리자 pyenv
- pyenv: 윈도우 지원하지 않음, 플러그인 형태(pyenv-virtualenv)로 가상환경 설치 지원 

```


**파이썬 가상 환경**
- venv: 3.3 이상 기본 모듈
- virtualenv: 2부터 이용함
- pyenv-virtualenv: pyenv 플러그인

**pip: python 라이브러리 관리 툴킷**
- pip install virtualenv / pip install pyenv-virtualenv

- pyenv virtualenv 3.6.3 tmp
- pyenv uninstall tmp

- pyenv activate tmp

**Library**
- pip install Django
(기타 라이브러리 설치 시 위치, numpy 등 추천)


**에디터**
- pycharm
- vs code
+ python 기본 인터프리터

