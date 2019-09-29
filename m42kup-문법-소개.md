## 개요
[m42.kr](https://m42.kr)의 곳곳에서 사용하기 위하여 만들고 있는 마크업 언어인 **m42kup**('markup'을 [leet](https://en.wikipedia.org/wiki/Leet)로 쓴 것. '마크업'이라고 읽음)의 간단한 문법 소개입니다.

## m42kup의 간추린 사용법

<table>
  <tr><th>m42kup 코드</th><th>HTML 렌더링 결과</th></tr>
  <tr><td><code>[===Heading 3]</code></td><td><h3>Heading 3</h3></td></tr>
  <tr><td><code>[*italic text]</code></td><td><i>italic text</i></td></tr>
  <tr><td><code>[**bold text]</code></td><td><b>bold text</b></td></tr>
  <tr><td><code>[***bolditalic text]</code></td><td><i><b>bolditalic text</b></i></td></tr>
  <tr><td><code>[~example.com]</code></td><td><a href="http://example.com">http://example.com</a></td></tr>
  <tr><td><code>[&rarr]</code></td><td>&rarr;</td></tr>
  <tr><td><code>`[*not italic]`</code></td><td>[*not italic]</td></tr>
  <tr><td><code>[;`[*not italic]`]</code></td><td><code>[*not italic]</code></td></tr>
  <tr><td><pre><code>[;;`
var three = 3,
    four = 4;
`]</code></pre></td><td><pre><code>var three = 3,
    four = 4;</code></pre></td></tr>
  <tr><td><pre><code>[;;;`
var three = 3,
    four = 4;
`]</code></pre></td><td><pre><code><b>var</b> <i>three</i> = 3,
    <i>four</i> = 4;
</code></pre></td></tr>
  <tr><td><code>[$\sum_{n=1}^4 e^{in\pi}=0]</code></td><td><img src="https://math.now.sh/?from=\textstyle\sum_{n=1}^4 e^{in\pi}=0"></td></tr>
  <tr><td><code>[$$\sum_{n=1}^4 e^{in\pi}=0]</code></td><td><img src="https://math.now.sh/?from=\displaystyle\sum_{n=1}^4 e^{in\pi}=0"></td></tr>
</table>

단 `[;;;]`, `[$]`, `[$$]`를 사용하기 위해서는 추가적인 설정이 필요합니다.

## 요소 써보기

모든 요소는 `[`로 시작해서 `]`로 끝납니다. `[` 다음에 요소의 이름을 쓰고 `]` 이전에 요소의 내용을 쓰면 됩니다. 예를 들어 다음과 같습니다.

<table>
  <tr><th>m42kup 코드</th><th>결과</th></tr>
  <tr><td><code>[*안뇽~]</code></td><td><i>안뇽~</i></td></tr>
  <tr><td><code>[**안뇽~]</code></td><td><b>안뇽~</b></td></tr>
  <tr><td><code>[***안뇽~]</code></td><td><i><b>안뇽~</b></i></td></tr>
</table>

위의 표에서 `*`, `**`, `***`가 요소의 이름이 되며 각각 이탤릭, 볼드, 볼드이탤릭을 만듭니다. Markdown에서 `*안뇽~*`, `**안뇽~**`, `***안뇽~***`이라고 작성하는 것과 같은 효과입니다.

HTML `<h1>` ~ `<h6>`을 쓰려면 `[=]` ~ `[======]`를 쓰면 됩니다.

<table>
  <tr><th>m42kup 코드</th><th>결과</th></tr>
  <tr><td><code>[=Heading 1]</code></td><td><h1>Heading 1</h1></td></tr>
  <tr><td><code>[==Heading 2]</code></td><td><h2>Heading 2</h2></td></tr>
  <tr><td><code>[===Heading 3]</code></td><td><h3>Heading 3</h3></td></tr>
  <tr><td><code>[====Heading 4]</code></td><td><h4>Heading 4</h4></td></tr>
  <tr><td><code>[=====Heading 5]</code></td><td><h5>Heading 5</h5></td></tr>
  <tr><td><code>[======Heading 6]</code></td><td><h6>Heading 6</h6></td></tr>
</table>

TeX 문법을 써서 수식을 작성할 수도 있습니다.

<table>
  <tr><th>m42kup 코드</th><th>결과</th></tr>
  <tr><td><code>[$\sum_{n=1}^4 e^{in\pi}=0]</code></td><td><img src="https://math.now.sh/?from=\textstyle\sum_{n=1}^4 e^{in\pi}=0"></td></tr>
  <tr><td><code>[$$\sum_{n=1}^4 e^{in\pi}=0]</code></td><td><img src="https://math.now.sh/?from=\displaystyle\sum_{n=1}^4 e^{in\pi}=0"></td></tr>
</table>

`[$]`는 textstyle 수식, `[$$]`는 displaystyle 수식을 만듭니다.

코드 블록을 만들 수도 있습니다.

<table>
  <tr><th>m42kup 코드</th><th>결과</th></tr>
  <tr><td><pre><code>[;;;
var three = 3,
    four = 4;
]</code></pre></td><td><pre><code><b>var</b> <i>three</i> = 3,
    <i>four</i> = 4;
</code></pre></td></tr>
</table>

## 직역문 써보기

어떤 부분을 코드로 인식되지 않게 하려면 `` ` ``로 감싸면 됩니다.

<table>
  <tr><th>m42kup 코드</th><th>결과</th></tr>
  <tr><td><code>`[*안뇽]`</code></td><td>[*안뇽]</td></tr>
</table>

이는 코드 블록을 작성할 때 유용하게 사용할 수 있습니다.

<table>
  <tr><th>m42kup 코드</th><th>결과</th></tr>
  <tr><td><pre><code>[;;;`
var [three, four] = [3, 4];
`]</code></pre></td><td><pre><code><b>var</b> [<i>three</i>, <i>four</i>] = [3, 4];
</code></pre></td></tr>
</table>

내용에 `` ` ``가 포함된 경우 `` `< ``와 `` >` ``로 감싸면 됩니다.