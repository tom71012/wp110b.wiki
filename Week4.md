# Anchor Pseudo-classes(Anchor 虛擬類別/僞類)
鏈結可以用不同的方式顯示。

````
/* unvisited link */
a:link {
  color: #FF0000;
}

/* visited link */
a:visited {
  color: #00FF00;
}

/* mouse over link */
a:hover {
  color: #FF00FF;
}

/* selected link */
a:active {
  color: #0000FF;
}
````

<b>Note</b>: ``a:hover``**必须**在CSS定義中的``a:link``和``a:visited``之後，才能生效！``a:active`` **必须**在CSS定義中的``a:hover``之後，才能生效。僞類名稱是**不區分大小寫的**。

# [All CSS Pseudo Classes(僞類)](https://www.w3schools.com/css/css_pseudo_classes.asp)

<html>
<body>
<!--StartFragment-->

選擇器| 範例| 範例描述
-- | -- | --
:active | a:active | 選擇有效的鏈結
:checked | input:checked | 選擇每個被選中的元素
:disabled | input:disabled | 選擇所有被禁用的元素
:empty | p:empty | 選擇所有沒有子元素的``<p>``元素
:enabled | input:enabled | 選擇所有被啟用的 ``<input>``元素
:first-child | p:first-child |選擇器匹配屬於任意元素的第一個子元素的``<p>``元素
:first-of-type | p:first-of-type |選擇每個``<p>``元素是其父元素的第一個``<p>``元素
:focus | input:focus | 選擇有焦點的``<input>``元素
:hover | a:hover | 把鼠標放在鏈結上的狀態
:in-range | input:in-range | 選擇值在指定範圍內的``<input>``元素
:invalid | input:invalid | 選擇所有具無效值的``<input>``元素
:lang(language) | p:lang(it) | 選擇每一個lang屬性值以 "it "開頭的``<p>``元素
:last-child | p:last-child | 選擇所有``<p>`` 元素的最後一個子元素
:last-of-type | p:last-of-type | 選擇每個``<p>``元素是其母元素的最後一個``<p>``元素
:link | a:link | 選擇所有未被訪問的鏈結
:not(selector) | :not(p) | 選擇每個不是``<p>``的元素
:nth-child(n) | p:nth-child(2) | 選擇所有``<p>``元素的父元素的第二個子元素
:nth-last-child(n) | p:nth-last-child(2) | 選擇所有``<p>``元素倒數的第二個子元素
:nth-last-of-type(n) | p:nth-last-of-type(2) | 選擇所有``<p>``元素倒數的第二個為``<p>``的子元素
:nth-of-type(n) | p:nth-of-type(2) | 選擇所有``<p>``元素第二個為``<p>``的子元素
:only-of-type | p:only-of-type | 選擇所有僅有一個子元素為``<p>``的元素
:only-child | p:only-child | 選擇所有僅有一個子元素的``<p>``元素
:optional | input:optional | 選擇沒有 "required "屬性的``<input>``元素
:out-of-range | input:out-of-range | 選擇值超出指定範圍的``<input>``元素
:read-only | input:read-only | 選擇指定有"readonly"屬性的``<input>``元素
:read-write | input:read-write | 選擇沒有"readonly"屬性的``<input>``元素
:required | input:required | 選擇指定有"required"屬性的``<input>``元素
:root | root | 選擇文檔的根元素
:target | #news:target | 選擇當前活動#news元素(點擊URL包含錨的名字)
:valid | input:valid |選擇所有具有有效值的``<input>``元素
:visited | a:visited | 選擇所有訪問過的鏈結

<!--EndFragment-->
</body>
</html>

# [All CSS Pseudo Elements(僞元素)](https://www.w3schools.com/css/css_pseudo_classes.asp)

<html>
<body>
<!--StartFragment-->

選擇器| 範例| 範例描述
-- | -- | --
::after | p::after | 在每個``<p>``元素後插入内容
::before | p::before | 在每個``<p>``元素前插入内容
::first-letter | p::first-letter | 選擇每個``<p>``元素的第一個字母
::first-line | p::first-line | 選擇每一個``<p>``元素的第一行
::selection | p::selection | 選擇每一個元素中被user選中的部分
<!--EndFragment-->
</body>
</html>

# The ::first-line Pseudo-element:
``::first-line``僞元素用於為文本的第一行添加特殊樣式。下面的例子是對所有``<p>``元素中的第一行文字進行格式化。
````
p::first-line {
  color: #ff0000;
  font-variant: small-caps;
}
````
<b>Note</b>: ``::first-line``偽元素只能應用於塊級元素。以下屬性適用於``::first-line``偽元素:

* font properties
* color properties
* background properties
* word-spacing
* letter-spacing
* text-decoration
* vertical-align
* vtext-transform
* line-height
* clear

<b>注意雙冒號的記號</b> - ``::first-line`` versus ``:first-line``

雙冒號取代了CSS3中偽元素的單冒號符號。 这是W3C為區分<b>僞類</b>和<b>偽元素</b>而做出的嘗試。

在CSS2和CSS1中，僞類和偽元素都使用了單冒號的語法。

為了向後兼容，單冒號的語法對於CSS2和CSS1的偽元素是可以接受的。

# [All CSS Pseudo Elements](https://www.w3schools.com/CSS/css_pseudo_elements.asp)

<html>
<body>
<!--StartFragment-->

選擇器| 範例| 範例描述
-- | -- | --
::after | p::after | 在每個``<p>``元素的内容後插入一些東西
::before | p::before | 在每個``<p>``元素的内容之前插入一些東西
::first-letter | p::first-letter | 選擇個``<p>``元素的第一個字母
::first-line | p::first-line | 選擇每個``<p>``元素的第一行
::marker | ::marker | 選擇列表項目的標記
::selection | p::selection | 選擇一個元素的部分，通過使用

<!--EndFragment-->
</body>
</html>

