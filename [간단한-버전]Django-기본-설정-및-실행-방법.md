#### django 기본 페이지 만들기(프로젝트 시작하기)
1.  cmd> pip install django
2. 원하는 경로에 프로젝트 관리할 폴더 생성
3. cmd> 생성한 폴더로 이동
4. $ django-admin startproject {프로젝트 이름}
5. $ cd {프로젝트 이름}
6. $ python manage.py runserver
7. default인 localhost:8000에 기본 페이지 연결

#### App 생성 후 첫 화면에 나오도록 설정하기
1. $ python manage.py startapp {앱 이름}
2. {프로젝트 이름} > settings.py > INSTALLED_APP> 맨 아래에 '{앱 이름}', 추가
3. {앱 이름} > templates라는 폴더 생성
4. templates > html 파일 만들어 넣기
5. {앱 이름} > urls.py라는 파일 생성
6. {프로젝트 이름} > urls.py 내용을 복사해서 방금 만든 urls.py에 그대로 붙여넣기 
7. {프로젝트 이름} > urls.py > urlpatterns > path('', include('{앱 이름}.urls')), 추가 > import 부분에 include 추가
8. {앱 이름} > urls.py 에서 path('', views.index), 로 수정 > 상단에 from . import views 추가
9. views.py > index 함수 만들기
```
def index(request) :
    return render(request, './{파일이름}.html')
```

#### db 관리하기
1. 

