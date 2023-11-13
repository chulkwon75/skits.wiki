# 준비

* 교재: [점프 투 파이썬](https://wikidocs.net/book/1)

* 환경 설정
  * [virtualbox](https://www.virtualbox.org)
  * [ubuntu-server](https://ubuntu.com/download/server)
  * VM NAT->bridge 모드
  * VM network IP address 확인: "ip addr"
  * ssh 접속
    * win: "https://www.netsarang.com/ko/xshell/":https://www.netsarang.com/ko/xshell/
    * mac: terminal -> ssh

* [파이썬 기초 문법 따라 해보기](https://wikidocs.net/9#_2)
  * 사칙연산
  * 변수에 문자 대입하고 출력하기
  * 조건문
  * 반복문 (for)
  * 반복문 (while)
  * 함수

* [vi 다루기](https://danielit.tistory.com/15)

# 기초

## 자료형

* [기본 자료형 교재 내용](https://wikidocs.net/11)

* object, type(), dir()
* 숫자, "", [], (), {}, set([]), True/False


* 연습문제1
<pre>
~$  python sum.py [ARG1] [ARG2]
~$  python sum.py 3 4
7
~$ 
</pre>
* 연습문제2
<pre>
~$ python sum.py [ARG1] [ARG2] ... [ARGn]
</pre>
* 연습문제3
<pre>
~$ ./sum.py 
숫자 혹은 "=" 을 입력하세요: 10
숫자 혹은 "=" 을 입력하세요: 2
숫자 혹은 "=" 을 입력하세요: =
--------------------------------
함계는 12 입니다.
</pre>

## 제어문 

* if, elif, for, while

## 함수

* 연습문제3: 전화번호부 만들기
  * 전화번호부 하나의 항목은 회원 ID, 이름, 전화번호로 구성 (회원 ID: 8자리 숫자, 중복불가)
  * 전화번호부 항목의 추가, 삭제, 검색 (출력) 기능 구현
  * 전화번호부 내용을 파일 저장 및 로드 기능 구현


h1. 참고

h2. python 활용

* streamlit
** 검은 화면에 text 말고 예쁘고 멋있는 그림으로!
** "https://zzsza.github.io/mlops/2021/02/07/python-streamlit-dashboard/":https://zzsza.github.io/mlops/2021/02/07/python-streamlit-dashboard/
** "https://github.com/MarcSkovMadsen/awesome-streamlit":https://github.com/MarcSkovMadsen/awesome-streamlit
** "https://streamlit.io/":https://streamlit.io/   "https://docs.streamlit.io/":https://docs.streamlit.io/

h2. aws

* "https://aws.amazon.com/ko/":https://aws.amazon.com/ko/
* chulkwon75.20231030@gmail.com






 