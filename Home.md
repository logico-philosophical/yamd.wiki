# M42kup Wiki

## 소개(미완성)

**M42kup**([내 사이트](https://m42.kr) 이름 'M42'랑 'markup'을 적당히 합쳐서 [leet](https://en.wikipedia.org/wiki/Leet)로 만든 것. '마크업'이라고 읽음)은 [m42.kr](https://m42.kr)의 곳곳에서 사용하기 위하여 만들고 있는 미완성의 마크업 언어입니다. 마크업으로 만들 수 있는 구조는 요소와 직역문이 있습니다. 문법에서 특별히 다루고 있는 문자는 `[`, `]`, `` ` `` 등이며, `[`와 `]`를 써서 요소의 시작과 끝을 표시하고 `` ` ``를 써서 직역문의 시작과 끝을 표시합니다.

## 요소

**요소**(element)는 입력의 특정 부분에 특별한 처리를 하기 위해 사용됩니다. 요소를 작성하려면 **시작 태그**(start tag), **내용**(content), **끝 태그**(end tag)를 순서대로 작성합니다. 시작 태그를 작성하려면 **왼쪽 경계 표시**(left boundary marker), **태그 이름**(tag name), **구분자**(separator)를 순서대로 작성하여야 하며 끝 태그를 작성하려면 **오른쪽 경계 표시**(right boundary marker)를 작성하면 됩니다. 요소의 예시는 다음과 같습니다.

<table><caption>요소의 예시</caption><tbody><tr><th>M42kup 코드 예시</th><th>결과</th></tr><tr><td><code>[i|안녕!]</code></td><td><i>안녕!</i></span></td></tr></tbody></table>

위 코드는 다음과 같이 분석될 수 있습니다.

<table style="text-align:center"><tbody><tr><th colspan="5">요소</th></tr><tr><th colspan="3">시작 태그</th><th>내용</th><th>끝 태그</th></tr><tr><th>왼쪽 경계 표시</th><th>태그 이름</th><th>구분자</th><th>내용</th><th>오른쪽 경계 표시</th></tr><tr><td><code>[</code></td><td><code>i</code></td><td><code>|</code></td><td><code>안녕!</code></td><td><code>]</code></td></tr></tbody></table>

요소의 내용이 요소에 의해 어떻게 처리될지는 요소의 태그 이름에 따라 달라집니다. 위의 예시에서는 태그 이름이 이탤릭체(italic type)를 뜻하는 `i`이므로 `안녕!`이 기울임체로 표시되게 됩니다. 다음의 코드 예시를 참고하세요.

<table><tbody><tr><th>M42kup 코드 예시</th><th>결과</th></tr><tr><td><code>[h1|Heading 1]</code></td><td><h1>Heading 1</h1></td></tr><tr><td><code>[i|italic text]</code></td><td><i>italic text</i></td></tr><tr><td><code>[b|bold text]</code></td><td><b>bold text</b></td></tr></tbody></table>

구분자는 `|`, 스페이스 또는 탭이 될 수 있으며 내용을 태그 이름에 이어 붙였을 때 내용이 태그 이름으로 해석될 여지가 없을 때 생략될 수 있습니다.

<table><tbody><tr><th>M42kup 코드 예시</th><th>결과</th></tr><tr><td><code>[code|var three = 3;]</code></td><td><code>var three = 3;</code></td></tr><tr><td><code>[b"Hello"]</code></td><td><b>"Hello"</b></td></tr></tbody></table>

끝 태그가 생략되어도 시작 태그는 입력의 끝에서 자동으로 닫힙니다.

<table><tbody><tr><th>M42kup 코드 예시</th><th>결과</th></tr><tr><td><code>[b|Hallo, Welt</code></td><td><b>Hallo, Welt</b></td></tr></tbody></table>

파서 레벨에서 요소는 다른 요소를 포함할 수 있습니다.

<table><tbody><tr><th>M42kup 코드 예시</th><th>결과</th></tr><tr><td><code>[code|Hallo, [b|Welt]]</code></td><td><code>Hallo, <b>Welt</b></code></td></tr></tbody></table>

### 특수문자 별칭 목록

약간의 편의적 구문(syntactic sugar)로서 몇 가지 태그 이름에 대한 특수문자 별칭(alias)이 있습니다.

<table><caption>특수문자 별칭 목록</caption><tbody><tr><th>특수문자</th><th>유니코드</th><th>가리키는 것</th></tr></tbody><tr><td><code>!</code></td><td><code>U+0021</code></td><td>-</td></tr><tr><td><code>"</code></td><td><code>U+0022</code></td><td><code>dquote</code></td></tr><tr><td><code>#</code></td><td><code>U+0023</code></td><td>URI(?)</td></tr><tr><td><code>$</code></td><td><code>U+0024</code></td><td><code>math</code>, <code>displaymath</code></td></tr><tr><td><code>%</code></td><td><code>U+0025</code></td><td><code>comment</code></td></tr><tr><td><code>&amp;</code></td><td><code>U+0026</code></td><td><code>entity</code></td></tr><tr><td><code>'</code></td><td><code>U+0027</code></td><td><code>squote</code></td></tr><tr><td><code>(</code></td><td><code>U+0028</code></td><td>사용 불가(속성 시작?)</td></tr><tr><td><code>)</code></td><td><code>U+0029</code></td><td>-</td></tr><tr><td><code>*</code></td><td><code>U+002A</code></td><td><code>i</code>, <code>b</code>, <code>bi</code></td></tr><tr><td><code>+</code></td><td><code>U+002B</code></td><td>리스트 아이템(?)</td></tr><tr><td><code>,</code></td><td><code>U+002C</code></td><td>-</td></tr><tr><td><code>-</code></td><td><code>U+002D</code></td><td>리스트 아이템(?)</td></tr><tr><td><code>.</code></td><td><code>U+002E</code></td><td>-</td></tr><tr><td><code>/</code></td><td><code>U+002F</code></td><td>-</td></tr><tr><td><code>:</code></td><td><code>U+003A</code></td><td>사용 불가(네임스페이스 구분자?)</td></tr><tr><td><code>;</code></td><td><code>U+003B</code></td><td><code>code</code>, <code>blockcode</code>, <code>highlight</code></td></tr><tr><td><code>&lt;</code></td><td><code>U+003C</code></td><td>-</td></tr><tr><td><code>=</code></td><td><code>U+003D</code></td><td><code>h1</code>~<code>h6</code></td></tr><tr><td><code>&gt;</code></td><td><code>U+003E</code></td><td><code>blockquote</code></td></tr><tr><td><code>?</code></td><td><code>U+003F</code></td><td>-</td></tr><tr><td><code>@</code></td><td><code>U+0040</code></td><td><code>u:</code> URI(?)</td></tr><tr><td><code>[</code></td><td><code>U+005B</code></td><td>사용 불가(왼쪽 경계 표시)</td></tr><tr><td><code>\</code></td><td><code>U+005C</code></td><td><code>br</code></td></tr><tr><td><code>]</code></td><td><code>U+005D</code></td><td>사용 불가(오른쪽 경계 표시)</td></tr><tr><td><code>^</code></td><td><code>U+005E</code></td><td><code>sup</code></td></tr><tr><td><code>_</code></td><td><code>U+005F</code></td><td><code>sub</code></td></tr><tr><td><code>`</code></td><td><code>U+0060</code></td><td><code>grave</code></td></tr><tr><td><code>{</code></td><td><code>U+007B</code></td><td><code>lbrack</code></td></tr><tr><td><code>|</code></td><td><code>U+007C</code></td><td>사용 불가(구분자)</td></tr><tr><td><code>}</code></td><td><code>U+007D</code></td><td><code>rbrack</code></td></tr><tr><td><code>~</code></td><td><code>U+007E</code></td><td><code>link</code></td></tr></table>

## 직역문

**직역문**(直譯文, verbatim)은 내용을 요소로 해석하는 것을 막기 위하여 사용됩니다. 직역문을 작성하려면 **직역문 시작 표시**(start verbatim marker), **텍스트**(text), **직역문 끝 표시**(end verbatim marker)를 순서대로 작성합니다. 직역문 시작 표시 및 직역문 끝 표시에는 **역따옴표**(逆--標, backquote) `` ` ``가 사용되는데, 역따옴표는 미국 QWERTY 자판 상에서 Tab 키 위에 위치한 키를 눌러 입력할 수 있습니다. 직역문의 예시는 다음과 같습니다.

<table><caption>직역문의 예시</caption><tbody><tr><th>M42kup 코드 예시</th><th>결과</th></tr><tr><td><code>`[i|italic text]`</code></td><td>[i|italic text]</td></tr></tbody></table>

위 코드는 다음과 같이 분석될 수 있습니다.

<table style="text-align:center"><tbody><tr><th colspan="3">직역문</th></tr><tr><th>직역문 시작 표시</th><th>텍스트</th><th>직역문 끝 표시</th></tr><tr><td><code>`</code></td><td><code>[i|italic text]</code></td><td><code>`</code></td></tr></tbody></table>

## 명세(미완성)

### 용어의 정의

1. **문자**(character)란 임의의 유효한 유니코드 코드 포인트를 말합니다.
1. **문자열**(string)이란 **문자**의 나열을 말합니다.
1. **입력**(input)이란 M42kup 렌더러에게 넘겨진 임의의 **문자열**을 말합니다.
1. 어떤 **입력**에서 어떤 **문자** *c*의 **정확히 *n*개의 나열**이란, 이전 **문자**가 *c*가 아니고 이후 **문자**가 *c*가 아닌 *n*개의 *c*로 이루어진 **문자열**을 말합니다. **문자열**이 **입력**의 시작에 있어서 이전 **문자**가 없을 경우는 이전 **문자**가 *c*가 아닌 것과 같게 해석하며, **문자열**이 **입력**의 끝에 있어서 이후 **문자**가 없을 경우는 이후 **문자**가 *c*가 아닌 것과 같게 해석합니다.

## HTML 렌더러 구현체(미완성)
<https://logico-philosophical.github.io/m42kup/tests/client.html>