마스터: A+C  
브랜치: A+B  
인 상황.

A+B+C하는 방법은?

1. `git checkout master`  
2. `git reset --hard [브랜치이름]`  
브랜치에 있는 내용들을 master브랜치로  
3. `git push --force origin master`  
마스터의 내용들을 푸시하기  

현재 강제로 merge한 상황이기 때문에 충돌이 많다.  
이 부분은 코드를 보면서 직접 수정해야 한다.