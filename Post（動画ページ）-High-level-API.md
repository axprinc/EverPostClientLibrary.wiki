ハイレベルAPIは、必要とされるJavaScriptの知識が最小限になるよう、デザインされています。多くの場合DOMのクラス、データ属性を編集するだけで、ユーザにより見せる内容を動的にコントロールすることができます。

This high-level API essentially is a combination of the low-level API and a library built on top of it. 

## 最小構成例
次のHTMLを、`<body>`内に挿入します。`POST_SLUG_1` `POST_SLUG_2` を適切なものに置き換えて下さい。

```
<div>
  <!-- 1話目 -->  
  <div class="ever-thumbnail" data-ever-post="POST_SLUG_1">
    <div class="ever-thumbnail-on">このテキストは、1話目または、2話目を見た人にのみ表示されます</div>
    <div class="ever-thumbnail-off">このテキストは、1話目も、2話目も見ていない人にのみ表示されます</div>
  </div>
  <!-- 2話目 -->
  <div class="ever-thumbnail" data-ever-post="POST_SLUG_2">
    <div class="ever-thumbnail-on">このテキストは、2話目を見た人にのみ表示されます</div>
    <div class="ever-thumbnail-off">このテキストは、2話目を見ていない人にのみ表示されます</div>
  </div>
</div>
```

次にページの最下部などに、以下のタグを入力します。
```
<script src="../lib/ever-post-client-library.js"></script>
<script>
function onEverPostLoaded(payload){
  var everPostClient = new EverPostClient(payload);
}
</script>
<script src="https://YOUR-EVER-DOMAIN.com/api/v1/posts?callback=onEverPostLoaded"></script>
```

## Reference

This section explains special `class` and `data` attributes that you may use inside `<div class="ever-thumbnail" data-ever-post="POST_SLUG">`. Note that the parent DOM element can be any tags other than `<div>`, as long as it is allowed to have child DOM elements, but it must have `class="ever-thumbnail"` and `data-ever-post="POST_SLUG"` attributes.

### Conditional display
Conditional display feature shows and hides DOM elements depending on the progress of users, i.e. until what episode the user has had watched at the moment. 

* `.ever-thumbnail-on` class .. The element will be displayed only if the content should be visible to the user.
* `.ever-thumbnail-off` class .. The element will be displayed only if the content should NOT be visible to the user.

### Conditional href value
Available only for `<a>` elements. If `data-ever-href-on` and/or `data-ever-href-off` are defined in `<a>` elements, the library attempts to replace the `href` attribute with its `data-ever-href-on` value if the content should be visible to the user, and with `data-ever-href-off` otherwise. `data-ever-href-on` and `data-ever-href-off` attributes are both optional, meaning no replacement will be attempted if the DOM element is missing one of them, without affecting the functionality of the other.

Example:
```
<div class="ever-thumbnail" data-ever-post="POST_SLUG_1">
  <a href="#" data-ever-href-on="https://example.com/story-1" data-ever-href-off="#">
    Story One
  </a>
</div>
```

### Conditional src value
Available only for `<img>` elements. If `data-ever-src-on` and/or `data-ever-src-off` are defined in `<img>` elements, the library attempts to replace the `href` attribute with its `data-ever-src-on` value if the content should be visible to the user, and with `data-ever-src-off` otherwise. `data-ever-src-on` and `data-ever-src-off` attributes are both optional, meaning no replacement will be attempted if the DOM element is missing one of them, without affecting the functionality of the other.

Example:
```
<div class="ever-thumbnail" data-ever-post="POST_SLUG_1">
  <a href="#" data-ever-href-on="https://example.com/story-1" data-ever-href-off="#">
    <img src="#" data-ever-src-on="https://example.com/story-1.png" data-ever-src-off="https://example.com/comingsoon.png">
  </a>
</div>
```