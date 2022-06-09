# 1. Get plain text from 笔记

Test the message content with `<type>24</type>`
If match, call the following function, to get plain text from 笔记:

```js
function WxNoteMsgFilter(content) {
  return '[笔记]\n'+ he.decode(he.decode(content.replace(/.*?<type>24<\/type>.*?<recorditem>(?:&lt;recordinfo&gt;|<!\[CDATA\[<recordinfo>).*?(?:&gt;&lt;datadesc&gt;|<datadesc>)(.*?)(<|&lt;)\/datadesc(>|&gt;).*?<\/recorditem>.*/s,'$1')))
}
```
Thanks @suntong