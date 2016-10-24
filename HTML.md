## Lorem ipsum
[Wikipedia](http://zh.wikipedia.org/wiki/Lorem_ipsum)  

[关于lorem ipsum-阮一峰](http://www.ruanyifeng.com/blog/2009/04/lorem_ipsum.html)  

这只是一段用来测试排版效果的占位文字，没有实际的含义。据说，16世纪的时候就有人开始用了。当时的某个印刷工人，从古罗马政治家西塞罗的文章中，选了一段拉丁文，"Neque porro quisquam est qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit "，进行了混排，就把它创造出来了。

## unordered lists（无序列表）
无序列表以`<ul>`元素开始，并包含一个或多个`<li>`元素。

```html
<ul>
  <li>milk</li>
  <li>cheese</li>
</ul>
```

## ordered lists（有序列表)
有序列表以`<ol>`元素开始，并包含一个或多个`<li>`元素。

```html
<ol>
  <li>Garfield</li>
  <li>Sylvester</li>
</ol>
```

## input(输入)
占位符(placeholder text)是用户在input(输入)框输入任何东西之前放置在input(输入)框中的预定义文本。

```html
<input type="text" placeholder="this is placeholder text">
```

## Web表单(form)
使用HTML来构建可以跟服务器交互的Web表单(form)，通过给你的form元素添加一个action属性来达到此目的。

action属性的值指定了表单提交到服务器的地址。

```html
<form action="/submit-cat-photo">
  <input type="text" placeholder="cat photo URL">
</form>
```
* 设置必填字段

如果你想把一个文本输入字段设置为必填项，在你的input元素中加上required属性

```html
<input type="text" required placeholder="cat photo URL">
```
注意：required属性在Safari浏览器中不起作用。
## button

```html
<button type="submit">this button submits the form</button>
```
* radio button(单选按钮)

单选按钮只是input输入框的一种类型。

每一个单选按钮都应该嵌套在它自己的label(标签)元素中。

注意：所有关联的单选按钮应该使用相同的name属性。

```html
<label><input type="radio" name="indoor-outdoor"> Indoor </label>
<label><input type="radio" name="indoor-outdoor"> Outdoor </label>
```
* checkboxes（复选按钮）

复选按钮是input的输入框的另一种类型。

每一个复选按钮都应该嵌套进label元素中。

所有关联的复选按钮应该具有相同的name属性。

```html
<label><input type="checkbox" name="personality"> Loving</label>
<label><input type="checkbox" name="personality"> Hate</label>
<label><input type="checkbox" name="personality"> Plain</label>
```