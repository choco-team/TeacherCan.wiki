## Case Style

|            |                                                |
| ---------- | ---------------------------------------------- |
| 폴더,  파일 | kebab-case <br> ( ex> /posting-detail ) <br> <br> 다른 컴포넌트의 종속성을 가진 컴포넌트는 “.”으로 구분한다. <br> ( ex> posting-detail.comment.tsx ) |
| 컴포넌트   | PascalCase  <br> ( ex> function PostingDetail() {} ) |

## 폴더 구조

<details> <summary>public</summary>
    <details> <summary>&emsp;favicon</summary>
    </details>
</details>

<details> <summary>src</summary>
    <details> <summary>&emsp;app</summary>
        &emsp;&emsp;라우팅 관련 파일 (error.tsx, layout.tsx, loading.tsx, not-found.tsx, page.tsx)
    </details>
    <details> <summary>&emsp;components</summary>
        &emsp;&emsp;재사용 가능한 작은 UI 컴포넌트 <br>
        &emsp;&emsp;여러 페이지에서 공통으로 사용할 수 있는 공통 컴포넌트 <br>
        &emsp;&emsp;src/container에서 만들었던 컴포넌트를 다른데에서도 사용하게 되면 이쪽으로 이사
    </details>
    <details> <summary>&emsp;constansts</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;containers</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;esset</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;hooks</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;services</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;style</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;types</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;utils</summary>
        &emsp;&emsp;
    </details>
    <details> <summary>&emsp;app</summary>
        &emsp;&emsp;
    </details>
</details>

<details> <summary>.env</summary>
    &emsp;환경변수
</details>

<details> <summary>기타 설정 파일들</summary>
</details>

