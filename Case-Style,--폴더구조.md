## Case Style

|            |                                                |
| ---------- | ---------------------------------------------- |
| 폴더,  파일 | kebab-case <br> ( ex> /posting-detail ) <br> <br> 다른 컴포넌트의 종속성을 가진 컴포넌트는 “.”으로 구분한다. <br> ( ex> posting-detail.comment.tsx ) |
| 컴포넌트   | PascalCase  <br> ( ex> function PostingDetail() {} ) |

## 폴더 구조

| public   | favicon    |                                                                                                                                                    |
|----------|------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| src      | app        | 라우팅 관련 파일 (error.tsx, layout.tsx, loading.tsx, not-found.tsx, page.tsx)                                                                            |
|          | components | 재사용 가능한 작은 UI 컴포넌트<br>여러 페이지에서 공통으로 사용할 수 있는 공통 컴포넌트<br>src/container에서 만들었던 컴포넌트를 다른데에서도 사용하게 되면 이쪽으로 이사                                          |
|          | constansts | 여러 페이지에서 공통으로 사용하게 될 상수 값<br>constants 이름은 모두 대문자로 작성하며, 단어 사이를 언더스코어 _로 구분                                                                        |
|          | containers | app 폴더의 page.tsx안에 들어가는 컨텐츠들은 containers 폴더 안에 넣어두고 import <br>컴포넌트와 관련된 비즈니스 로직을 처리하는 컴포넌트들이 위치<br>주로 상태를 관리하고 데이터를 불러오며, 하위의 컴포넌트들을 조합하여 화면을 만듬. |
|          | esset      | images                                                                                                                                             |
|          |            | svgs                                                                                                                                               |
|          |            | fonts                                                                                                                                              |
|          | hooks      | 페이지 곳곳에서 사용되는 공통 훅<br>useAlert 같이 사용성을 높이기 위해 여기서 만듬.                                                                                              |
|          | services   | 각종 API 요청                                                                                                                                          |
|          | style      |                                                                                                                                                    |
|          | types      | 각종 typeScript의 type 정의<br>type 이름은 의미 있는 명사를 사용하여 PascalCase로 작성                                                                                   |
|          | utils      | 곳곳에서 사용되는 유틸성 함수<br>날짜 변환 함수 등, 간단한 사용성 있는 함수들<br>특정 장소에서만 쓰이는 유틸함수들은 근처 닿는 지점에 utils.ts를 만들어두고 쓰기                                                 |
| .env     | 환경 변수      |                                                                                                                                                    |
| 기타 설정 파일 |            |                                                                                                                                                    |
|          |            |                                                                                                                                                    |
