Because HTMLNative is not completely a browser or WebView, so there is some difference with it.

- Does not support standalone CSS files or Script files. HtmlNative is mean to render views, not complicated web pages(under which scenarios you should use WebView instead). So keep it as simple as possible is the idea behind it. All the style or script should be written in one HTML file. In future, will add ```<componenet>``` instead, to include the common view into it.

- Comment inside HTML or CSS is not supported yet.
- Only one ```<script>``` is allowed, and it should stay outside the ```<body>```. Later one may be a bug, will fix in future.
- You can use htmlnative-demo to testify the ultimate look of rendering.

If there is more, open an issue to me.

 