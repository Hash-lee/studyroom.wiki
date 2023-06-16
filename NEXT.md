## 기본
`NEXT`는 `React` 기반으로 실행되는 프레임워크이다.<br>
`NEXT`에서는 `page.js`와 `layout.js`에서 작업한다.<br>
`page.js`는 동일 폴더의 `layout.js`부터 차례로 외곽의 `layout.js`에 속한다.<br>
<br>
## routing
`NEXT`에서 라우팅은 폴더를 하나 만들고 `page.js` 파일을 추가하면 된다.<br>
이렇게 하면 `폴더명`으로 라우트가 생성되며 `page.js`파일에 `export`하면 컴포넌트로 사용된다.<br>
<br>
`NEXT`에서는 `a`태그 대신 `Link`태그를 `next/link`에서 `import`하여 사용한다.<br>
> `navbar`에 `Link`를 사용하는 예시
```ts
import Link from "next/link";
import './globals.css';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <head />
      <body>
        <div className="navbar">
          <Link href="/">Home</Link>
          <Link href="/list">List</Link>
        </div>
        {children}
      </body>
    </html>
  )
} 
```
