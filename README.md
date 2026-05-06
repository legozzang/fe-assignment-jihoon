# fe-assignment-jihoon

0. 문제 인식 
    1. 클래스 이름만 보고 역할을 명확하지는 않지만 알수는 있다. 
    2. 스타일 충돌이 발생할 수 있다. 전역변수처럼.. 
    3. 변수명 또는 작명과 같은 문제, 더 나아가 설계시 문제가 존재함 
    4. 규모가 커지면 문제가 발생

1. 조사 및 정리
    1. CSS를 무작정 작성했을 때 생기는 문제: 유지보수
    2. BEM : Block, Element, Modifier --> 웹 개발에서 CSS 클래스명을 구조적이고 일관성 있게 짓기위한 방법론
        - Block: 독립적인 기능을 하는 구성 요소  예: .card {}
        - Element: 블록을 구성한느 자식 요소  예: .card_title {}
        - Modifier: 블록이나 요소의 변형, 상태  예: .card--large {}

    3. Tailwind CSS
        - Utility-first: 작은 기능 단위의 클래스들을 HTML에서 조합해서 스타일을 만드는 방식