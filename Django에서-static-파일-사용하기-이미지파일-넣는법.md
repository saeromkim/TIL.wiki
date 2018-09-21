1. 진행중인 프로젝트 폴더 아래에 static이라는 새 폴더를 만든다.
2. css, js, img 폴더를 만든다. (이름은 마음대로)
3. img 폴더 안에 사진을 넣는다.
4. ssido > settings.py 로 간다.
5. 맨 밑에 `STATIC_URL = '/static/'` 이라는 코드가 있을텐데, 그 밑에 
   `STATIC_ROOT = os.path.join(BASE_DIR, 'static')` 를 추가한다.
6. ssido_app > urls.py로 간다.
7. `from django.conf.urls.static import static` 
   `from django.conf import settings`
    를 위에 import 해준다.
8. urlpatterns 에 `static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)` 를 += 해준다.
9. 이미지를 넣을 때는 src="/static/img/00.jpg" 로 넣어준다.