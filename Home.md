## three.jsの導入

CDNの場合。

用意するファイル

- index.html
- main.js


```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>My first three.js app</title>
  <style>
    body { margin:0 }
  </style>
  <script type="importmap">
    {
      "imports": {
        "three": "https://cdn.jsdelivr.net/npm/three@<version>/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@<version>/examples/jsm/"
      }
    }
  </script>
</head>
<body>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

`<version>`をthree.jsの実際のバージョン ("0.149.0"など) に置き換えること。最新バージョンは、[npmバージョンリスト](https://www.npmjs.com/package/three?activeTab=versions)で確認できる。

```javascript
import * as THREE from 'three';

console.log("Hello three.js");
```

ローカルサーバを起動して、表示を確認する。

## 最初のシーン

```javascript
```

## 線の描画

```javascript
```

