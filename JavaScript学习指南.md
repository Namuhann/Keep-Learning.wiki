###第一章

1. 在浏览器中运行脚本时，如果没有预期效果，可能是浏览器禁用了JavaScript，检查浏览器是否启用JavaScript。

2. 嵌入网页中的脚本不一定都是JavaScript，script元素的type属性定义具体的脚本类型，type = text/javascripe，text/jscript，text/VBScript，text/vbs

3. script的defer属性：当设置defer=“defer”时，脚本不生成文档内容，浏览器可以提前处理页面的剩余部分，当页面处理结束后，再处理脚本部分。so，defer属性可以提高页面的载入速度，尤其是引用了大量的JavaScript脚本的页面。

4. 养成良好的编程习惯，在JavaScript的开头，应该描述该脚本的用途，作者，日期等信息。

5. 为了代码的可维护，JavaScript脚本一般通过src引入，而不是直接写在页面中。这样也方便复用。

6. 好用的调试工具：Web Developer Toolbar, Firebug。