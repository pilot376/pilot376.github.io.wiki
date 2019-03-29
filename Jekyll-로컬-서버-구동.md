## Jekyll 로컬 서버 구동
아래 명령어를 사용해서 Jekyll 블로그를 로컬에서 빌드하고 실행한다.
~~~bash
$ bundle exec jekyll serve
~~~
서버가 구동되면 http://localhost:4000 에서 블로그를 확인할 수 있다.

---

## Jekyll 로컬 서버 주요 옵션
~~~bash
--livereload  #수정 시 새로고침 (_config.yml 반영되지 않음)
--draft  #초안 표시
~~~