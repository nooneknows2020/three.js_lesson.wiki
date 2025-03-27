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

インポートマップを使って、three.jsライブラリとアドオンモジュールを参照する。

`<version>`をthree.jsの実際のバージョン ("0.149.0"など) に置き換えること。最新バージョンは、[npmバージョンリスト](https://www.npmjs.com/package/three?activeTab=versions)で確認できる。

```javascript
import * as THREE from 'three';

console.log("Hello three.js");
```

ローカルサーバを起動して、表示を確認する。

## 最初のシーン

回転する立方体を描画する。

```javascript
import * as THREE from 'three';

// シーン
const scene = new THREE.Scene();
// カメラ
const camera = new THREE.PerspectiveCamera( 75, window.innerWidth / window.innerHeight, 0.1, 1000 );
// レンダラ
const renderer = new THREE.WebGLRenderer();
renderer.setSize( window.innerWidth, window.innerHeight );
document.body.appendChild( renderer.domElement );

// ジオメトリ
const geometry = new THREE.BoxGeometry( 1, 1, 1 );
// マテリアル
const material = new THREE.MeshBasicMaterial( { color: 0x00ff00 } );
// メッシュ
const cube = new THREE.Mesh( geometry, material );
scene.add( cube );

camera.position.z = 5;

// レンダリングループ
function animate() {
  cube.rotation.x += 0.01;
  cube.rotation.y += 0.01;
	renderer.render( scene, camera );
}
renderer.setAnimationLoop( animate );
```

## 線の描画

```javascript
```

