#### Head 

The Head is the part of an HTML document that contains metadata about that document, such as author, description, and links to CSS or JavaScript files that should be applied to the HTML.

也就是说 head 标签中的内容是为了描述网页的「额外」信息，主要给浏览器或者搜索引擎使用的。而具体展示给用户的信息是在 body 中定义的。其中比较重要的是元数据标签 meta，它通过类似于 key 和 value 的形式提供不同的内容。总的来说 head 中可以定义：

1.定义基本的元数据信息，提供关于文档的额外信息；

```

定义页面的编码方式
<meta charset="UTF-8">
viewport 为可视区域，它的宽度为设备的宽度
<meta name="viewport" content="width=device-width, initial-scale=1.0">
http-equiv 表示执行一个命令，下面设置 HTTP 的 content-type
<meta http-equiv="content-type" content="text/html; charset=UTF-8">
页面的描述信息，可供搜索引擎显示
<meta name="description"content="前端小课">
```

2.定义 CSS 样式，可通过 style 标签或 link 的方式引入。在后续文章中我们会详细说明 CSS；

```
直接定义css样式
<style>
  .title {
    font-size: 20px;
    color: red;
}
</style>
使用外部定义的 css
<link rel="stylesheet" href="./day3.css">
```

3.定义 JavaScript 内容，可通过 script 或 link 的方式引入，这里需要强调一点 head 中定义的 JavaScript 将会在页面加载前执行，会阻塞页面加载，所以往往会把 JavaScript 定义在 body 标签中；

```
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>HTML Head</title>
    <script>
        let name = "前端小课";
        console.log(name);
</script>
    <script src="./day3.js"></script>
</head>

<body>
    <p class="title">欢迎来到前端小课，共同学习前端</p>
    <script>
        console.log("body js");
</script>
</body>

</html>
```