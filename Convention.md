## [1] 코드 스타일

- **코드 포맷팅 도구**
    - Prettier만 사용(ESLint 사용X)
        
        ```json
        {
          "semi": false,
          "singleQuote": true,
          "tabWidth": 2,
          "useTabs": false,
          "trailingComma": "all",
          "printWidth": 100,
          "arrowParens": "avoid",
          "endOfLine": "lf"
        }
        ```
        

## [2] 폴더 구조

[cf) Next.js 14 프로젝트 규모에 따른 디렉토리 구조](https://bluemiv.tistory.com/87)

- **프로젝트 폴더 구조**
    
    ```bash
    .
    └── src
        ├── api                   # api와 관련된 로직
        ├── app                   # NextJS app 라우팅
        ├── components            # 재사용 가능한 컴포넌트
        │   ├── BlogContainer     # ex. 블로그 컨테이너 컴포넌트
        │   └── common            # 전역적으로 사용되는 컴포넌트 (버튼, 헤더, 푸터 등)
        ├── constants             # 상수 값
        ├── hooks                 # 커스텀 React Hook
        ├── store                 # 전역 상태 관리(zustand)
        ├── styles                # 스타일 관련 파일(TailwindCSS, 커스텀 등)
        ├── types                 # 타입
        └── utils                 # 유틸리티 함수
    ```
    
- **컴포넌트 파일과 일반 파일 이름 규칙**
    
  - [컴포넌트] 대문자로 시작(UpperCamelCase)
  - [일반 파일] 소문자로 시작(LowerCamelCase)
    

## [3] JavaScript vs. TypeScript

- **파일 확장자명**
  - [TypeScript] ts vs. tsx
    
- **타입 설정**: Type vs. Interface
    - 객체 사용 시 `Interface`, 나머지는 `type` 사용
    - `types` 폴더에서 타입 사용 시 파일 이름은 해당 컴포넌트(혹은 폴더)명으로 만든다.
- **함수 선언 방식**: arrow vs. function
    - 컴포넌트일 경우 `function`으로, 나머지는 `arrow`로 선언
    - `export`는 함수 선언할 때 같이 하기

## [4] React, Next

- **컴포넌트 정의**
    - 함수형 컴포넌트 사용
    - 상태관리는 zustand 사용
- **JSX**
    - self-closing 유무 
      - `<input />`
    - 스타일링 사용 방식
      - 커스텀이 필요한 스타일은 styles에 폴더명.css로 해서 커스텀
      - ex. blogContainer폴더 → blogContainer.css
    - **Props, State 정의 방식**
        - ex
            
            ```jsx
            import { TTodoItemProps } from '@/types/todo';
            
            const TodoItem = (props: TTodoItemProps) => {
              const { id, content, completed = false } = props;
              return (
                <label htmlFor={id} className="w-full flex justify-start gap-[.4rem]">
                  <input
                    type="checkbox"
                    name={id}
                    id={id}
                    className="accent-darkGray"
                    checked={completed}
                  />
                  <input
                    type="text"
                    name={id}
                    id={id}
                    placeholder="할 일의 내용을 입력하세요"
                    value={content}
                    minLength={1}
                    maxLength={20}
                    className="w-full text-[1rem] whitespace-nowrap placeholder:text-darkGray bg-inherit"
                    readOnly
                  />
                </label>
              );
            };
            
            export default TodoItem;
            ```
            
        - `function(props){
            const { temp1, temp2, temp3 } = props`

## [5] 주석, 문서

- **JSDoc 사용 여부**
    - 나는 누구다! 정도는 나쁘지 않다? + 복잡하면! 적을 것
- **주요 모듈과 컴포넌트의 문서화**
    - PR이랑 주석으로 충분함(PR 자세히 안쓰면 언니가 혼냄)

## [6] Github

- 브랜치 네이밍 규칙
    - 구황작물 레포: main, develop
    - 내꺼: `feature/#123`, `feature/#12`
    - `feature/#issue` : 이슈 만들었다! 가정하고~
- 커밋 메시지 규칙
  - `git commit -m “feat(feature/#issue): 내용`
  - udacity
    ```
     init: 프로젝트 세팅
     feat: 새로운 기능 추가
     fix: 버그 수정
     docs: 문서 수정
     design: 퍼블리싱, CSS 등 사용자 UI 디자인 변경
     refactor: 코드 리팩토링
     chore: 외부 라이브러리 임포트 등의 작업 완료
     comment: 필요한 주석 추가 및 변경
     rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만 한 경우
     remove: 파일을 삭제하는 작업만 한 경우
   