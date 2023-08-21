<details>
<summary><h1>eslint & prettier 컨벤션</h1></summary>


## eslint 
```jsx
// .eslintrc.cjs

module.exports = {
  root: true, // 이 설정 파일을 프로젝트의 루트로 인식
  env: { browser: true, es2020: true }, // 브라우저 환경과 ES2020 문법 지원
  extends: [
    'eslint:recommended', // ESLint 기본 규칙
    'plugin:@typescript-eslint/recommended', // TypeScript 규칙
    'plugin:react/recommended', // React 규칙
    'plugin:react-hooks/recommended', // React Hooks 규칙
    'prettier', // Prettier 규칙
    'plugin:prettier/recommended', // Prettier와 ESLint 통합 규칙
  ],
  ignorePatterns: ['dist', '.eslintrc.cjs'], // 무시할 파일/폴더 패턴
  parser: '@typescript-eslint/parser', // TypeScript 파서 사용
  plugins: [
    'react',
    'react-hooks',
    'react-refresh',
    '@typescript-eslint',
    'prettier',
  ], // 사용할 플러그인 목록
  rules: {
    'prettier/prettier': 'error', // Prettier 오류를 에러로 처리
    'react-hooks/rules-of-hooks': 'error', // React Hooks 규칙을 에러로 처리
    'react-hooks/exhaustive-deps': 'warn', // 의존성 배열의 누락/불필요한 의존성을 경고
    'react-refresh/only-export-components': [
      'warn',
      { allowConstantExport: true }, // 컴포넌트 내보내기에 대한 경고, 상수 내보내기 허용
    ],
    camelcase: 'error', // camelCase 강제
    'prefer-arrow-callback': 'error', // 화살표 함수 강제
    'no-var': 'error', // var 키워드 사용 금지

    /* React 17 이상에서는 새로운 JSX Transform으로 인해
    JSX를 사용할 때 'React'를 더 이상 가져올(import) 필요가 없다.
    아래는 ESLint가 'React'의 범위 내 가져오기를 필요로 하지 않도록 한다. */
    'react/jsx-uses-react': 'off', // JSX에서 React를 사용하는 것을 강제하지 않음
    'react/react-in-jsx-scope': 'off', // JSX 범위에서 React를 가져오는 것을 강제하지 않음
  },
  settings: {
    react: {
      version: 'detect', // 설치된 React 버전 자동 감지
    },
  },
};
```

## prettier
```jsx
// .prettierrc.cjs

module.exports = {
  printWidth: 80, // 한 줄 최대 문자 수
  tabWidth: 2, // 들여쓰기 시, 탭 너비
  useTabs: false, // 스페이스 대신 탭 사용 X
  semi: true, // 문장 끝 세미콜론 사용
  singleQuote: true, // 작은 따옴표 사용
  trailingComma: 'all', // 모든 곳에 꼬리 콤마 사용 (코드 변경 시 diff 최소화)
  bracketSpacing: true, // 중괄호 내에 공백 사용 (가독성 향상)
  arrowParens: 'avoid', // 단일 인자 화살표 함수 시 괄호 생략 (간결함)
  proseWrap: 'never', // 마크다운 포매팅 제외 (특별한 요구사항이 없으면 유지)
  endOfLine: 'auto', // 개행문자 유지 (다양한 OS에서의 혼란 방지)
};
```
```
.prettierignore

node_modules/
```

## eslint 
```jsx
1. npx install-peerdeps --dev eslint-config-airbnb
아래와 같이 eslint 관련 6개가 package.json > "devDependencies" 에 추가된다.
"devDependencies": {
    "eslint": "^8.2.0",
    "eslint-config-airbnb": "^19.0.4",
    "eslint-plugin-import": "^2.25.3",
    "eslint-plugin-jsx-a11y": "^6.5.1",
    "eslint-plugin-react": "^7.28.0",
    "eslint-plugin-react-hooks": "^4.3.0"
  }

2. npm install -D eslint-config-prettier eslint-plugin-prettier
아래와 같이 eslint 관련 package.json > "devDependencies"에 2개가 추가된다.
"eslint-config-prettier": "^8.7.0", //eslint와 prettier간 충돌 규칙 비활성화
"eslint-plugin-prettier": "^4.2.1", // prettier 규칙을 생성하는 eslint 플러그인
```

```jsx
컨벤션 설정에 참고한 Airbnb JavaScript 스타일 가이드
https://github.com/airbnb/javascript
https://github.com/ParkSB/javascript-style-guide
```
<img width="471" alt="image" src="https://user-images.githubusercontent.com/119389600/224607117-5e9cc974-1901-461c-b6c7-3234b865e60f.png">


</details>

<details>
<summary><h1>Folder 컨벤션</h1></summary>

## 폴더 컨벤션 정의
### 1. Atomic Design방법론을 기반으로 components 폴더와 pages의 폴더 구조를 1:1 매핑한다.
### 2. 공통으로 사용 되는 component의 경우는 components/common 폴더에서 관리한다.

## 폴더 구조
```jsx

assets : 
- Vite 빌드 시에 프로젝트에 포함되는 파일들을 관리하는 곳
- 여기에 있는 파일들은 Vite가 빌드 과정에서 모듈로 처리되며 이는 파일을 최적화하고 번들링하는 작업을 의미한다.
- 이미지, 폰트, 스타일 파일 등의 파일들이 여기에 저장된다.
- Vite는 이 디렉터리에 있는 파일들을 빌드하여 프로덕션 빌드 시에 번들에 포함시킨다.
public : 
- public 디렉터리는 정적 파일을 제공하는 역할을 한다.
- 여기에 있는 파일들은 빌드 과정에서 변환되거나 수정되지 않고 그대로 복사되며, 웹 브라우저에서 이 디렉터리의 파일들에 직접 접근할 수 있다.
- 프로덕션 빌드 시에는 이 디렉터리의 파일들이 루트 경로에 링크되어 웹 애플리케이션에서 사용된다.

**assets 디렉터리는 빌드 시에 Vite가 처리하는 파일을 저장하고, 
public 디렉터리는 그냥 그대로 사용할 정적 파일을 저장하는 역할을 한다.**

components : 컴포넌트를 관리하는 폴더
components/common : 재사용 가능한 React 컴포넌트

hooks : 커스텀 훅 함수들을 관리하는 폴더
pages : 페이지를 관리하는 폴더
state : Recoil 상태와 관련된 atom과 selector를 정의하는 디렉터리
utils : 유틸리티 함수들을 포함하는 디렉터리 (axios, firebase 등이나 API를 관리하는 폴더)
```
### 예시 이미지
![image](https://github.com/taing-project-team/taing/assets/108785772/a294cae2-25dc-46b6-86fd-79156363192f)

</details>
<details>
<summary><h1>Coding 컨벤션</h1></summary>


## Naming convention

### 1. Components : PascalCase
```jsx
Header.js Footer.jsx MainBanner.js BlogList.jsx
```
### 2. Non-components : camelCase
```jsx
myUtilityFile.js cookieHelper.js fetchApi.js
```
### 3. 속성명 : camelCase
```jsx
className
<div className=""></div>

onClick, onSubmit
<div onClick="{}" onSubmit="{}"></div>
```
### 4. 변수명 : camelCase와 영어 대소문자, 숫자
```jsx
className
<div className=""></div>

onClick, onSubmit
<div onClick="{}" onSubmit="{}"></div>
```
### 5. 함수명
```jsx
<button onClick={onClickHandler}>리셋 버튼</button>

// 이벤트명 + 동사 + Handler
// 만약 사용되는 이벤트 함수가 여러개 있을 경우, 
// 어떤 기능을 가지고 있는지 유추할 수 있는 단어를 함께 작성해준다.
<button onClick={onClickResetHandler}>리셋 버튼</button>
<button onClick={onClickSubmitHandler}>제출 버튼</button>

```
```jsx
// 컴포넌트 이름은 PascalCase를 붙인다.

function Form() {
	...코딩
    return (
        <form>	
            <input type="text" value="초기값" />
            <input type="submit" value="제출" />
        </form>
    )
}

```
```jsx
// 컴포넌트 이름은 PascalCase를 붙인다.

function Form() {
	...코딩
    return (
        <form>	
            <input type="text" value="초기값" />
            <input type="submit" value="제출" />
        </form>
    )
}
```

### 6. 상수 : UPPER_CASE
```jsx
// 상수는 대문자로만 작성한다.
const URL = 'https://naver.com'

const MAXIMUM_COUNT = 99

```
### 7. 브랜치명 : feature/name/kebab-case
```jsx
// bad
Feature/doyun/Login

// good
feature/doyun/login-상세기능명
feature/doyun/logout-상세기능명

```
## Naming convention
```jsx
1. spread 연산자를 사용한다.
2. 구조 분해 할당을 사용한다.
3. let과 const만 사용한다. (var 사용금지)
4. 화살표 함수를 사용한다.
5. 직접 null을 체크하기 보다 optional chaining 연산자 (?.)를 사용한다.
```

</details>

<details>
<summary><h1>Commit 컨벤션</h1></summary>

## 커밋 구조
```jsx
(필수)이모지 : "제목" 이슈번호 //제목(Subject)

(옵션)본문내용 //본문(Body)

(옵션)이슈 트래커 //꼬리말(Footer)
```

## 주의할 점
### 1. 이슈 트래커
	- 여러 개의 이슈 번호를 적을 때는 쉼표로 구분
	- Resolves -> 이슈를 해결했을 때 사용(이슈가 자동으로 closed)
	- Ref -> 참고할 이슈가 있을 때 사용
	- Related to -> 해당 커밋에 관련된 이슈번호(아직 해결되지 않은 경우)
### 2. 제목, 본문, 꼬리말은 엔터로 구분한다.
### 3. 제목, 본문, 꼬리말이 끝났을 때 . 을 찍지않는다.
### 4. : 앞뒤는 한칸 띄어쓰기가 있다.
### 5. 본문을 작성할 때는 어떻게 했는지가 아니라, 무엇을 왜 했는지에 초점을 맞추어 작성

## 예시

![image](https://user-images.githubusercontent.com/119389600/224608891-0b324d84-c351-4041-951a-898dec1b06c4.png)
```
📝 : "상세페이지로 이동" #38

상세페이지 기능 구현 완료

Resolves : #38 // resolves 를 사용하면 issue 가 자동으로 닫힘
```

## 깃모지 사용
![image](https://user-images.githubusercontent.com/119389600/225249093-04484e5b-f339-44b9-ba13-7f02ef8a3def.png)
<html>
<body>
<!--StartFragment-->

아이콘 | 설명 | 원문
-- | -- | --
:art: | 코드의 구조/형태 개선 | Improve structure / format of the code.
:zap: | 성능 개선 | Improve performance.
:fire: | 코드/파일 삭제 | Remove code or files.
:bug: | 버그 수정 | Fix a bug.
:ambulance: | 긴급 수정 | Critical hotfix.
:sparkles: | 새 기능 | Introduce new features.
:memo: | 문서 추가/수정 | Add or update documentation.
:lipstick: | UI/스타일 파일 추가/수정 | Add or update the UI and style files.
:tada: | 프로젝트 시작 | Begin a project.
:white_check_mark: | 테스트 추가/수정 | Add or update tests.
:lock: | 보안 이슈 수정 | Fix security issues.
:bookmark: | 릴리즈/버전 태그 | Release / Version tags.
:green_heart: | CI 빌드 수정 | Fix CI Build.
:pushpin: | 특정 버전 의존성 고정 | Pin dependencies to specific versions.
:construction_worker: | CI 빌드 시스템 추가/수정 | Add or update CI build system.
:chart_with_upwards_trend: | 분석, 추적 코드 추가/수정 | Add or update analytics or track code.
:recycle: | 코드 리팩토링 | Refactor code.
:heavy_plus_sign: | 의존성 추가 | Add a dependency.
:heavy_minus_sign: | 의존성 제거 | Remove a dependency.
:wrench: | 구성 파일 추가/삭제 | Add or update configuration files.
:hammer: | 개발 스크립트 추가/수정 | Add or update development scripts.
:globe_with_meridians: | 국제화/현지화 | Internationalization and localization.
:poop: | 똥싼 코드 | Write bad code that needs to be improved.
:rewind: | 변경 내용 되돌리기 | Revert changes.
:twisted_rightwards_arrows: | 브랜치 합병 | Merge branches.
:package: | 컴파일된 파일 추가/수정 | Add or update compiled files or packages.
:alien: | 외부 API 변화로 인한 수정 | Update code due to external API changes.
:truck: | 리소스 이동, 이름 변경 | Move or rename resources (e.g.: files paths routes).
:page_facing_up: | 라이센스 추가/수정 | Add or update license.
:bulb: | 주석 추가/수정 | Add or update comments in source code.
:beers: | 술 취해서 쓴 코드 | Write code drunkenly.
:card_file_box: | 데이버베이스 관련 수정 | Perform database related changes.
:loud_sound: | 로그 추가/수정 | Add or update logs.
:see_no_evil: | .gitignore 추가/수정 | Add or update a .gitignore file.

<!--EndFragment-->
</body>
</html>

### 필요한 extention 
https://marketplace.visualstudio.com/items?itemName=seatonjiang.gitmoji-vscode

</details>

<details>
<summary><h1>코드리뷰 컨벤션</h1></summary>

## 
```jsx
1. 14:00 : ~까지 PR 올리기
2. 14:00 ~ 18:00 : 자유롭게 코드 리뷰
	2-1. 다른 사람의 PR에 무조건 1개 이상의 리뷰 작성하기
	2-2. [Finish your review]을 통해 코멘트 작성 및 
				Approve 또는 Request changes 선택 후 리뷰 마무리
	2-3. 본인 제외 4개의 Approve을 받으면 merge 가능
3. 18:00 ~ 23:59 : Approve가 가능한 PR을 각자 merge 하기
	3-1. merge 방식은 3가지 중에 Rebase and merge 사용

upstream : 공동 레파지토리
origin : 개인 레파지토리

git push --set-upstream origin [브랜치명]
```


## 참고영상
[코드 리뷰 참고 영상](https://www.youtube.com/watch?v=9FZaYz0s8s4&t=336s)


</details>

