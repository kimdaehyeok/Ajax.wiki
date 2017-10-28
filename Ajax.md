1. Ajax란
   * Ajax(Asynchronos Javascript And XML)는 비동기 JavaScript와 XML이다.
   * 서버측과 통신하기 위해 XMLHttpRequest 객체를 사용하는 것이다.
   * 서버측으로 다양한 형식(JSON, XML, HTML 및 일반 텍스트 형식 등)의 정보를 주고 받을 수 있다.
   * Ajax는 페이지 전체를 리프레쉬 하지 않고 수행되는 비동기성으로 Event 발생 시 일부분을 업데이트 할 수 있다.


2. 동기식, 비동기식
   * 동기식 : 어떤 루틴을 완전히 끝내고 제어를 반납한다.
   * 비동기식 : 동작이 안 끝났어도 일단 제어권을 반납한 후 프로그램이 수행을 계속한다.


3. Ajax 동작 과정
   * 1. XMLHttpRequest 객체를 만든다.
   * 2. XMLHttpRequest.onreadystatechange를 통해 서버로부터 온 응답을 처리하기 위한 콜백 함수를 만든다.
   * 3. open() 메소드를 통해 HTTP Method(GET, POST 등), URL, 비동기식 수행여부를 결정한다. (open 메소드는 request type을 명시)
   * 4. send(), send(parameter)를 통해 서버에 request를 전달한다.

4. Ajax의 서버 응답에 대한 처리
   * request를 보냈을 때, 이에 대한 응답 처리를 하기 위해 자바스크립트 함수를 지정했었다.(onreadystatechange)
   * request에 대한 응답 값의 상태 readyState는 0부터 4까지 가질 수 있으며, 각각의 숫자는 의미를 가진다.
   * 0 (uninitialized), 1 (loading), 2 (loaded), 3 (interactive), 4 (complete)
   * 그 다음으로 처리할 것은 HTTP 서버 응답 상태 코드이다. httpRequest.status를 통해 알 수 있다.
   * 응답에 대한 상태 코드를 검사 했으므로, 서버에서 받은 데이터를 통해 원하는 작업을 수행할 수 있다.
   * 이러한 응답값을 수신하기 위해 httpRequest.responseText, httpReqeust.responseXML이 있다.
