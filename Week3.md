### CSS 元素選擇器

在這裏，頁面上的所有 <p> 元素都將居中對齊，並帶有紅色文字顏色：
````
p {
  text-align: center;
  color: red;
}
````
## [All CSS Simple Selectors(簡易選擇器)](https://www.w3schools.com/css/css_selectors.asp)
<html>
<body>
<!--StartFragment-->

選擇器| 範例| 範例描述
-- | -- | --
#id | #firstname | 選擇id="firstname "的元素
.class | .intro | 選擇所有帶有class="introduction "的元素
element.class | p.intro | 只選擇有class="intro "的``<p>``元素
|* | * | 選擇所有元素
element | p | 選擇所有的``<p>``元素
element,element,.. | div, p | 選擇所有的``<div>``元素和所有的``<p>``元素

<!--EndFragment-->
</body>
</html>

## [All CSS Combinator Selectors(組合選擇器)](https://www.w3schools.com/css/css_combinators.asp)

<html>
<body>
<!--StartFragment-->

選擇器| 範例| 範例描述
-- | -- | --
element element | div p | 選擇所有``<p>``元素中的``<div>``元素
element>element | div > p | 選擇所有``<p>``元素，其中父元素是``<div>``元素。
element+element | div + p | 選擇在``<div>``元素之後的第一個``<p>``元素。
element1~element2 | p ~ ul | 選擇每一個前面有``<p>``元素的``<ul>``元素

<!--EndFragment-->
</body>
</html>


