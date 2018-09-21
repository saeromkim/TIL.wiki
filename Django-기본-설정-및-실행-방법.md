#### 로컬 서버 실행방법
1. cmd에서 해당 디렉토리로 이동
2. $ python manage.py runserver

#### 처음 프로젝트 시작할 때 기본 설정
* Python 설치 잘 됐는지
* 됐으면 cmd창 열어서 pip install django
* 바탕화면이나 본인이 원하는 경로에 Django 라는 폴더하나 생성
	> Django 프로젝트를 관리할 목적의 폴더
	> 꼭 폴더 이름이 Django 일 필요 없음
* cmd 창 열어서 방금 만든 Django 프로젝트 관리 폴더로 경로 이동
	Ex) 내 경우
	> cd desktop
	> cd Django
* 거기서 django-admin startproject 프로젝트 이름
	> 스터디 때는 프로젝트 이름을 ssido
* 명령어를 입력하고 나면 Django 폴더에 ssido 프로젝트 폴더 생성
* Sublime Text3 를 열어서 ssido 폴더를 드래그해서 옮김
	> Sublime에서 File - Open Folder로 열어도 됌
* 그러면 Django 의 default 구조를 확인할 수 있음
	> 좀 더 자세한 MTV 구조는 기본적인 셋팅을 다 하고 설명
* 보면 또 ssido 라는 폴더와 manage.py 를 볼 수 있음
	> 그 ssido 라는 폴더는 이 프로젝트의 기본적인 설정들을 셋팅
	Ex) settings.py
	> 앞으로 manage.py 를 통해서 많은 명령을 내릴거임
* cmd창에서 현재 경로가 Django 일 테니, cd ssido 로 경로를 옮김
* 거기서 cmd창에 python manage.py runserver입력
	> 127.0.0.1:8000을 적지 않아도 default로 127.0.0.1:8000
	> 127.0.0.1은 local을 가리킴
	> :8000은 port number 8000으로 열겠다는 의미
* 인터넷창을 하나 켜서 주소창에 localhost:8000 을 입력하면
  Django 기본 페이지가 뜸
* 다시 cmd창을 보면 여러 가지 log가 찍혀있음
	> Django 서버로 들어온 request들을 찍어줌
	> 나중에 서비스 런칭을 하고 우리가 만든 웹페이지에 
	  사람들이 들어오면 여기에 막 찍힘
* 서버를 멈추고 싶으면 Ctrl + C
* 이제 App을 생성할 차례
	> 여기서 App이란 웹사이트의 기능들
	Ex) 웹사이트에 블로그, 앨범, 게시판 기능 등등이 있다면
		App은 블로그App, 앨범App, 게시판App 이런 식으로
		나눌 수 있음
	> 협업을 하기에 좋음
	> 그런데 각 기능들의 규모가 크지 않다면 굳이 하나하나
	  App으로 다 나누지 않고 App 하나에 때려 넣어도 상관x
	  (사실 내가 여태 이렇게 해옴..ㅠ)
* cmd 창에 python manage.py startapp 앱 이름
	> 스터디 때는 ssido_app 이라고 만듬
* 만들고 Sublime에 보면 ssido_app 이라는 경로가 추가되어 있음
* 앱을 만든 후 사용하려면 ssido_study_simul 아래(경로상으로 아래)
  의 settings.py 에서 INSTALLED_APPS에 추가해야함
	> 맨 아래에 ‘ssido_app’, 추가
* ssido_app 아래에 templates라는 폴더 생성
	> templates는 Django에서 정해져 있는 이름
	> 뒤에서 설명하겠지만 MTV 구조에서 T
	> 그 아래에 test.html 혹은 저번에 만든 html 파일 넣기
* ssido_app 아래에 urls.py 라는 파일 생성
* ssido_study_simul에 들어있는 urls.py 내용을 그대로 복사해서
 방금 만든 ssido_app > urls.py 에 그대로 붙여넣기
	> urls.py는 해당 url로 request가 들어왔을 때 어디로 보낼지
	  설정하는 파일
* 일단 다시 ssido_study_simul > urls.py 로 이동
* urlpatterns 에 path(‘’, include(‘ssido_app.urls’)), 추가
	> include함수를 쓰기 위해서 위에 import 부분에 include 추가
	> path(‘’, include(‘ssido_app.urls’)), 의 의미는
	  기본 url 뒤에 아무것도 안붙어서 request가 왔을 때
	  ssido_app의 urls.py로 보내라는 의미
* ssido_app > urls.py 에 가서는 path(‘’,views.index), 로 수정
	> 위에 from . Import views 추가
	> path(‘’,views.index), 의 의미는 url 뒤에
	  아무것도 붙어있지 않으면 views에서 index 함수를 
	  호출하라는 의미
* views.py에 가서 index 함수 만듬
	> def index(request) :
		return render(request, ‘./test.html’)
	> index의 매개변수로 있는 request는
	  Index 함수로 들어온 request의 정보를 담고 있음
	> 나중에 if request.method == ‘GET’ :
	  이런식으로 사용함
	> 이 views에서 특정 url로 request가 들어왔을 때
	  어떤 처리들을 할지 정의함
	> 지금은 request를 받자마자 바로 return render를 하지만
	  이 부분에 딥러닝 코드, openCV 코드, db를 불러와서
	  거기서 어떤 처리들을 하는 등등
* 인터넷창에 가서 localhost:8000 으로 다시 들어가보면
  아까 templates에 넣어 놓은 html 파일(여기서는 test.html) 이 보임
* test2.html 파일을 새로 만들어서 
  test.html -> test2.html로 넘어가는 실습



#### db 관리하기
* Django admin에 대해서 설명  
	> Django는 관리자가 존재
	> localhost:8000/admin 으로 접속하면 관리자 페이지로 접속
	> 보통 db를 관리하는 용도로 사용
	> 처음에는 로그인 화면이 뜨는데 아직 admin 계정을 안만듬
* cmd 창에서 서버 종료
* python manage.py createsuper 입력
	> 하기 전에 python manage.py migrate 로
	  기본적인 db내용을 적용시킴
	Ex) auth_user table
	> Django 에서는 db 변경내용을 적용시키려면
	  python manage.py makemigrations
	  python manage.py migrate
	  를 해야함
* 계정을 만들고 다시 runserver
* admin 페이지 다시 접속
	> 현재는 따로 등록한 db가 없기 때문에 가장 기본적인
	  Users 테이블 등만 있음
* ssido_app > models.py 에 가서 Member 테이블 생성
	> 
	class Member(models.Model) :
		name = models.CharField(max_length=50, default="unknown")
		age = models.IntegerField(default='20')
		phone = models.CharField(max_length=50, default="010-0000-0000")
* 서버를 중지시키고 db 변경내용 적용
	> python manage.py makemigrations
	> python manage.py migrate
* 다시 runserver 한 후, admin 페이지를 가보면
	> 아무것도 없음
	> 테이블은 생성했지만 그 테이블을 admin.py 에서 등록해야함
	> ssido_app > admin.py 에 가서 from .models import * 를
	  한 후에, 밑에 admin.site.register(Member) 씀
* 그리고 다시 admin 페이지를 보면 Member 테이블이 등록 되어있음
	> 클릭해보면 아직 Object를 생성한게 없기 때문에 비어있음
* 오른쪽 상단에 ADD MEMBER를 클릭하면 db를 직접 
  등록할 수 있음
	> 여기서는 각자 이름, 나이, 핸드폰 번호를 등록
	> 옆사람것도 같이 ㅎㅎ..?
* 등록하고 나면 Object 하나가 새로 생긴게 나옴
	> 그런데 Member object (1) 이런식으로 보기 안좋게 나옴
* models.py에서 Member class로 이동
	> 이건 python에서 class 차트에서 하는 내용
	> def __str__(self) 를 self.name으로 return
* 다시 admin 페이지를 새로고침 해보면 이제 name으로 나옴
* 아무 테이블 하나 새로 만들고 object도 하나 만들어서
  admin에서 확인해보기 실습


