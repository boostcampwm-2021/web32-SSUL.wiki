## ⛳️ 그라운드 룰
### 1. 네이밍 룰 (css : BEM, 파일네임, makeRule)
* 변수, 함수 : camelCase
* 컴포넌트 파일 : PascalCase
* 상수 : UPPERCASE_SNAKE_CASE
* 폴더, 파일 : kebab-case
* 이미지 이름은 '형태_의미_상태' 순서

    
### 2. 커밋 컨벤션
```
# [BE/FE] Type : Message 
# Title은 최대 50글자 정도로만 입력
# Title을 아랫줄에 작성, Title 끝에 마침표 금지, 무엇을 했는지 명확하게 작성
    [FE] feat: message
# --- Body ---
# 본문 내용을 아랫줄에 작성 (commit의 상세내용, 부가적인 설명 등)
    - OOO 기능 구현
    - XXX 기능 수정
# --- Footer ---
# 꼬릿말을 아랫줄에 작성 (해당 commit과 관련된 이슈 번호 등을 추가)
    - issue (#1)
    - ref (#2)
# --- Type ---
#   feat    : 새로운 기능 추가
#   fix     : 버그 수정
#   style   : 코드 의미에 영향을 주지 않는 변경사항 (세미콜론, 줄 간격 등등)
#   design  : HTML, CSS, UI 수정
#   refactor: 코드 리팩토링
#   test    : 모든 테스트 작업
#   docs    : 문서 추가 및 수정
#   chore   : 빌드 부분, 패키지 매니저, 세팅 관련 파일 추가 및 수정
#   rename  : 파일 네이밍 변경
#   remove  : 파일 제거
```

### 3. 린트/프리티어/타입스크립트 설정

#### 3-1. 린트
- airbnb 린트 스타일 <리서치 후 세팅 예정>

#### 3-2. 프리티어
```
module.exports = {
  singleQuote: true,
  semi: true,
  useTabs: true,
  tabWidth: 2,
  trailingComma: "all",
  printWidth: 100,
  arrowParens: "always",
};
```

#### 3-3. tsconfig.json


### 4. PR 컨벤션
```
## 제목

(작업 내역 한줄로 요약)

## 관련 이슈

- closes (이슈 번호)

## 셀프 체크리스트

> 최소 1명 이상의 assign을 받아야만 Merge 가능합니다.

- [ ] Warning Message가 발생하지 않았나요?
- [ ] Coding Convention을 준수했나요?
- [ ] Test Code를 작성하였나요?

## 작업 내용

> 구현 내용 및 작업 했던 내역

- [x] (작업 내역 1)
- [x] (작업 내역 2)
- [x] (작업 내역 3)

## PR 특이 사항

> PR을 볼 때 주의깊게 봐야하거나 말하고 싶은 점

- (특이 사항 1)
- (특이 사항 2)
- (특이 사항 3)
```


---

## <오후 분량...!!!>

4. 칸반 보드(마일스톤), 이슈 등록 정리, PR 정리
    - 원격 저장소 각자 fork 한뒤 풀리퀘스트로 관리 (workflow 구체화시켜야함)
    - PR 과 issue는 1:1 대응시키기
    - `[BE/FE] type: 이슈/PR 이름 `
    - 라벨 꼭! 달기 (라벨 분류해야함)
    - PR과 Issue 꼼꼼하게 link 하기

    
6. 문화 및 규칙

> 1. 코어타임
    * 10:00~12:00
    * 12:00~13:00 (점심 시간)
    * 13:00~19:00
> 2. 소통 방식
    * 업무에 관한 이야기는 전부 'slack'에서
    * 텍스트로 안되는 내용은 항상 'zoom'에서 얼굴보고 말로 해결하자!!
    * 쉬면서 하자.. 친목을 위한 '카카오톡'
> 3. 회의 일정
    * 오프라인 : 코어 플레이스 <동작구, 강남구>
    * 온라인 : Zoom 
    * 출결 관리
    * 지각(5분 넘으면 지각) : 1점 / 결석 : 3점 
    >> 
    >>|1점|3점|5점|
    >>|----|----|----|
    >>|커피|식사|술자리| 
    >>
> 4. 스크럼 리더 정하기 
> 
>|월|화|수|목|금|
>|----|----|----|----|----|
>|유찬|찬양|동규|용후|매주다름!| 

|J019 동규|J044 용후|J134 찬양|J153 유찬|
|----|----|----|----|
|<img src="https://github.com/donggggg.png" width="100">|<img src="https://github.com/who-is-hu.png" width="100">|<img src="https://github.com/ChanYangYu.png" width="100">|<img src="https://github.com/yuchanleeme.png" width="100">|


7. Git Flow

### upstream/main

배포하는 코드를 가지고 있는 브랜치입니다.
기능 구현 단계에서 직접 commit 하지 않습니다.

### upstream/develop

최초 Main branch에서 파생됩니다.
개발되는 feature 들이 merge 되는 브랜치입니다.
팀에서 유지되는 가장 최신의 코드 입니다.

### origin/{type}/#{이슈 번호}

Feature branch는 Develop branch에서 파생됩니다.
각 기능들이 가지게 되는 브랜치입니다.
실제 브랜치명은 '{type}/#{이슈 번호}' 입니다.
e.g. feat/#23

9. 라벨

> ![#0075ca](https://via.placeholder.com/15/0075ca/000000?text=+) 문서  
> ![#a2eeef](https://via.placeholder.com/15/a2eeef/000000?text=+) 구현   
> ![#e99695](https://via.placeholder.com/15/e99695/000000?text=+) 프론트엔드  
> ![#64EB8A](https://via.placeholder.com/15/64EB8A/000000?text=+) 백엔드  
> ![#e4e669](https://via.placeholder.com/15/e4e669/000000?text=+) 리팩토링  
> ![#d73a4a](https://via.placeholder.com/15/d73a4a/000000?text=+) 버그   
> ![#456356](https://via.placeholder.com/15/456356/000000?text=+) 세팅  
> ![#ABB3F9](https://via.placeholder.com/15/ABB3F9/000000?text=+) 학습
> ![#E0540E](https://via.placeholder.com/15/E0540E/000000?text=+) 디자인
> ![#BB7423](https://via.placeholder.com/15/BB7423/000000?text=+) 테스트
> ![#B6F10B](https://via.placeholder.com/15/B6F10B/000000?text=+) 스타일


10. 스크럼
1. 어제 무엇(Task)를 했는가
2. 오늘 무엇(Task)를 할 예정인가 
3. 문제점/이슈는 무엇인가
