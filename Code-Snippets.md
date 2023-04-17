## Snippets List

| Snippet | Renders                                        |
| ------- | ---------------------------------------------  |
| `cl`   | console.log()                                   |
| `addFc`   | Basic code of Function Component.            |
| `addTe`   | Basic code of Test File.                     |
| `addSt`   | Basic code of Story File.                    |

<br>

## Snippets 추가, 수정 방법
특정 언어에서 Snippet을 추가, 수정, 제거해야할 경우가 있다면 `.vscode/{languageName}.code-snippets`  형식의 파일에서 코드를 수정해주면 됩니다.


```ts
{
  // 하나의 Snippt Object
  "Print to Console": { 
    "prefix": "cl", // vscode에서 사용할 명령어
    "body": "console.log('$1');", // 출력될 코드, 한줄인 경우 string, 여러줄인 경우 string[] type으로 작성
    "description": "Log output to console" // 해당 Snippet의 간단한 설명
  },
  ...
}
```

<br>

## `$number`를 이용하여 tab로 마우스 커서 이동시키기

`$1` 는 tab을 눌렀을 때 순서대로 이동되는 커서의 위치입니다.
예를들어`$1` ~ `$3` 까지 있을 때 현재 커서가 `$1`이라면 `$2`로 이동하게 됩니다.

<br>






