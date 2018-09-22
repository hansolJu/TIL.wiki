Core Java EE 패턴에 따르면 컴포넌트로서의 컨트롤러는 '클라이언트와 상호작용하며, 각 요청처리를 제어하고 관리'한다. 그리고 표현 계층(presentation-tier)과 비즈니스 계층(business-tier) 패턴 모두에 사용된다. - 디팍 얼루어, 존크루피, 댄 말크스 저. Core Java EE Patterns: Best Practices and Design Strategies 2011

  일반적으로 컨트롤러는 다음과 같은 일들을 처리한다.
  - 요청 수락
  - 요청에 따른 공통 연산 수행
  - 적절한 요청 핸들러(request handler) 선택
  - 핸들러가 관련 비지니스 로직을 수행할 수 있도록 요청 라우팅(routing)
  - 오류나 예외 처리를 위한 최상위 핸들러 제공

  ex. 웹 컨트롤러 (아파치 스트럿츠 Struts)

컴포지트 패턴(Composite pattern)이란 객체들의 관계를 트리 구조로 구성하여 부분-전체 계층을 표현하는 패턴으로, 사용자가 단일 객체와 복합 객체 모두 동일하게 다루도록 한다. 

  ![Composite_UML_class_diagram](https://upload.wikimedia.org/wikipedia/commons/thumb/5/5a/Composite_UML_class_diagram_%28fixed%29.svg/480px-Composite_UML_class_diagram_%28fixed%29.svg.png)