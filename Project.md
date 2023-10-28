# 주요 기능 소개서

## [홈 ("/")](https://taingtaing.netlify.app/)
![홈](https://github.com/taing-project-team/taing/assets/119389600/7ce7d3b8-1bb9-4aa5-8da8-40a4d2c419c4)

홈 페이지는 사용자의 로그인 상태를 확인하고, 로그인 되어 있지 않다면 '온보딩'페이지로 리다이렉트 합니다. <br>
로그인 된 사용자에게는 Firestore 데이터베이스에서 프로그램에 관한 정보를 불러와 컨텐츠로 보여줍니다.

### 주요기능
#### 1. Firestore 데이터 연동
- Firestore 데이터베이스에서 프로그램에 대한 정보를 불러와 홈 페이지에 동적으로 표시
- Firestore 데이터베이스와의 통신을 위해 Firebase SDK와 연동된 커스텀 훅을 사용
#### 2. 팝업 기능
- **닫기**:
- - 단순히 팝업을 숨기는 역할로, 사용자가 닫기 버튼을 클릭하면 팝업 모달이 닫힘
- **오늘하루 보지않기**:
- - 팝업은 하루동안 다시 표시되지 않음. 
- - 사용자가 버튼을 클릭하는 시점이 ISO 형식으로 localStorage에 저장되며, 페이지가 로드될 때마다 이 값을 확인하여 하루가 경과했는지 확인하여 팝업표시 여부를 결정함.
#### 3. 슬라이드 컨텐츠
- Swiper를 활용하여 컨텐츠를 사용자에게 보여줌
- 좌우 버튼을 통해 슬라이드 제어가 가능함
- 컨텐츠를 클릭하면 해당 이미지의 상세 페이지로 네비게이션
- **메인배너**: autoplay 기능을 통해 자동으로 슬라이드가 전환되며, 버튼으로 제어가 가능함
- **프로그램**: pagination 기능을 통해 사용자가 페이지를 제어하고 현재 위치를 알 수 있도록 함
#### 4. 로그인 상태 체크
- 사용자의 로그인 상태를 확인하고 로그인 되어있지 않은 경우 '온보딩'페이지로 자동 리다이렉트

<br>

## [온보딩 ("/onboarding")](https://taingtaing.netlify.app/onboarding)

![온보딩](https://github.com/taing-project-team/taing/assets/119389600/b325b744-6cb0-47bf-90f3-b44a2a56df6c)

사용자의 첫 만남을 담당하는 환영 페이지로 사용자 경험을 높이는 데 노력했습니다

### 주요기능

#### 1. 등장 애니메이션
- 페이지 랜딩 시, GSAP 라이브러리를 이용하여 Y축으로 등장 하는 애니메이션을 적용. 
#### 2. Carousel
- Swiper 라이브러리를 사용한 Carousel. 사용자는 스크롤 또는 키보드를 사용하여 콘텐츠 이동 가능

#### 3. 무한 롤링 슬라이드

<br>

## [회원가입 ("/signup")](https://taingtaing.netlify.app/signup)

![회원가입](https://github.com/taing-project-team/taing/assets/119389600/66436ed7-f26a-4cdb-a463-0da80a668d41)
타잉 회원가입 페이지에서는 사용자가 이메일 주소와 비밀번호를 통해 회원가입을 할 수 있습니다. <br>
페이지는 여러 입력 필드와 체크박스, 그리고 '가입하기' 버튼으로 구성되어 있습니다.

### 주요기능

#### 1. Firebase Authentication 연동
- 사용자의 이메일 주소와 비밀번호를 통한 회원가입 기능 제공
- useSignUp, useCreateAuthUser 등의 커스텀 훅을 이용하여 Firebase와 연동
#### 2. 입력 유효성 검사
- **필드 내용의 유무** : 각 입력 필드가 비어있는지 확인
- **이메일 유효성** : 올바른 이메일 형식인지 확인
- **비밀번호 유효성** :
- - 영문, 숫자, 특수문자(~!@#$%^&*)를 포함하는지 확인
- - 8~15자리 사이로 구성되어 있는지 확인
- - 비밀번호와 비밀번호 확인 필드의 값이 일치하는지 확인
#### 3. 약관 동의 체크
- 사용자는 필수 항목에 대한 동의를 하지 않으면 회원가입을 진행할 수 없음
#### 4. 이미 가입된 이메일 처리:
- 이미 가입된 이메일로 가입을 시도할 경우, 사용자에게 해당 이메일이 이미 등록되어 있음을 알림
#### 5. 회원가입 완료 후
- 회원가입이 성공적으로 완료되면, 사용자는 자동으로 로그인 페이지로 넘어감

<br>

## [로그인 ("/login")](https://taingtaing.netlify.app/login)
![로그인](https://github.com/taing-project-team/taing/assets/119389600/2fc3daa7-53e7-4d10-9059-9e7feab8a82d)
### 주요기능
#### 1. 로그인
- 사용자의 이메일 계정과 비밀번호 일치 여부를 확인 useSignIn 커스텀 훅을 이용하여 Firebase와 연동
- 로그인 성공시 메인 페이지로 리다이렉트 시킴. 일치하는 계정이 없을 시 에러 메시지 출력

<br>

## [프로필 ("/profile")](https://taingtaing.netlify.app/profile)
![프로필](https://github.com/taing-project-team/taing/assets/119389600/766ef027-8443-4175-8f7a-d0471b511bcd)

### 주요기능
사용자가 자유롭게 원하는 프로필로 전환하여 서비스를 이용할 수 있습니다.
 
#### 1. 프로필 전환
- 회원가입시 각 유저에게 4개의 기본 프로필 제공, useUpdateData 훅을 사용하여 isActive 상태를 변경하여 프로필 전환 가능

<br>

## 검색
![검색](https://github.com/taing-project-team/taing/assets/119389600/751b8f7a-3b66-4c79-9ef5-ab27c505b74b)
검색 창은 사용자가 프로그램 제목을 입력하면, 일치하는 결과를 동적으로 보여줍니다.

### 주요기능
#### 1. 검색 및 강조 기능
- 사용자의 검색어에 따라 일치하는 이미지 데이터를 필터링하며, 검색어와 일치하는 텍스트는 강조 표시
- 검색어의 각 문자 사이에 정규식의 '\s*' 패턴(0개 이상의 띄어쓰기를 의미)을 추가하여 유연한 검색을 가능하게 함
#### 2. 타이핑 딜레이(debounce)
- 사용자가 입력을 완료하기를 기다린 후 검색을 수행하는 방식을 사용하여 불필요한 검색 연산을 줄임
- 사용자의 연속적인 타이핑을 감지하고 300ms의 딜레이 후에 검색을 수행
#### 3. 검색 결과 및 네비게이션
- 검색된 프로그램을 클릭하면 해당 이미지의 상세 페이지로 네비게이션

<br>

## 디테일
![디테일](https://github.com/taing-project-team/taing/assets/119389600/728380ab-3580-4137-bcd4-f7f77ca83572)
콘텐츠의 세부정보를 소개하는 페이지 입니다.

### 주요기능
#### 1.  세부 데이터 렌더링
- `react-router` 의 `useParams를 사용하여 현재 URL에서 동적으로 변경되는 매개변수를 가져온 후 Firestore 데이터베이스에서 해당 데이터를 받아옵니다.
 <br /> 받아온 데이터 정보의 아이디, 제목, 포스터 이미지를 받아와서 화면에 렌더링 시킵니다.

<br>

# 리팩토링 
## 이미지 최적화
```
// package.json

"devDependencies": {
"@vheemstra/vite-plugin-imagemin": "^1.0.11",
"imagemin-gifsicle": "^7.0.0",
"imagemin-mozjpeg": "^10.0.0",
"imagemin-pngquant": "^9.0.2",
"imagemin-svgo": "^10.0.1",
"imagemin-webp": "^8.0.0",
"vite-plugin-compression2": "^0.10.4"
}
```
```
// vite.config.ts

 plugins: [
    react(), // React 플러그인을 추가하여 JSX와 같은 React 기능을 지원
    compression(), // 출력 파일을 압축하기 위한 플러그인
    viteImagemin({
      // 이미지를 최적화하는 플러그인
      plugins: {
        jpg: imageminMozjpeg(),
        png: imageminPngQuant(),
        gif: imageminGifSicle(),
        svg: imageminSvgo(),
      },
      makeWebp: {
        // WebP 형식으로 이미지를 변환
        plugins: {
          jpg: imageminWebp(),
          png: imageminWebp(),
        },
      },
    }),
  ],
```

<br>

## 메타 데이터 컴포넌트 
``react-helmet-async`` 라이브러리를 사용하여 각 페이지마다 동적으로 메타 데이터를 추가 하였습니다. <br />
LCP 개선을 위해 ``<link>``에 preload 속성을, ``<img>``에 loading=”eager” 속성을 추가하여 로드 속도를 최적화 하였습니다.

```jsx
import { Helmet } from 'react-helmet-async';

const MetaTag = ({
  title,
  description,
  href,
}: {
  title: string;
  description: string;
  href?: string;
}) => {
  return (
    <Helmet>
      <title>{`TAING:${title}`}</title>
      <meta name="site_name" property="og:site_name" content="TAING" />
      <meta name="title" property="og:title" content={title} />
      <meta
        name="url"
        property="og:url"
        content="https://main--taingtaing.netlify.app/"
      />
      <meta
        name="description"
        property="og:description"
        content={description}
      />
      {href && (
        <link rel="preload" as="image" href={href} fetchPriority="high" />
      )}
    </Helmet>
  );
};

export default MetaTag;

```