## '개인사'의 클라이언트 테스트

### 🎯  목적

- **실용적인 클라이언트 테스팅 경험**  
백엔드 테스트와 다르게 클라이언트의 테스트는 어렵고 정답이 없다.  
프로젝트의 성격에 맞고 실용적으로 적용할 수 있는 테스팅을 시도해보고 클라이언트 테스트에 대한 견해를 확립한다.  
- **리팩토링 능률 향상**  
좋은 테스트는  자연스레 애플리케이션의 리팩토링 과정의 생산성을 높여준다.  
- **코드 품질 향상**  
리팩토링이 쉬워지는 만큼 코드의 품질도 자연스레 높아진다.  
- **제품 품질 상승**  
위의 효과는 자연스레 테스트 코드의 궁극적인 목적인 **제품의 품질을 향상**시키는데 기여한다.  

### 🧭  전략

- **E2E, 통합, 단위 테스트를 진행한다.**  
  - 모든 테스트에 사용될 도구는 cypress이다.  
  - 반드시 필요한 부분에만 테스트를 작성한다.  
  - 간단하고 당연한 내용의 테스트는 하지않는다.  
  - 기존에 작성한 테스트도 필요없다고 생각된다면 삭제한다.  
- **E2E 테스트를 시나리오 중심으로 작성한다.**  
  - 스토리보드의 시나리오를 중심으로 진행을 한다.   
  - 개발 담당자가 필요하다고 판단이 되면 추가 시나리오를 넣는다.  
- **통합 및 단위 테스트가 요구되는 경우에 과감하게 작성한다.**  
  - 단위 테스트는 `컴포넌트의 로직, 컴포넌트의 시각적 요소 (cypress-react-selector 활용)`   
  - 통합 테스트는 `스토어 ↔ 컴포넌트(testing-redux-store 활용)`  
  - RTK를 사용해서 Redux를 구축했기에 액션 생성자와 리듀서에 관한 테스트는 진행될 필요 없다. (추측)  

### 💡  레퍼런스

[Cypress Documentation](https://docs.cypress.io/guides/overview/why-cypress)  
[NHN Cloud Meetup 포스팅](https://meetup.toast.com/search?searchText=%EC%8B%A4%EC%9A%A9%EC%A0%81%EC%9D%B8%20%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C)  
[cypress-react-selector](https://github.com/abhinaba-ghosh/cypress-react-selector)  
[Testing Redux Store](https://www.cypress.io/blog/2018/11/14/testing-redux-store/)  