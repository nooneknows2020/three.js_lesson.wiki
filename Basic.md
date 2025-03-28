## three.jsの基本構造

- Renderer: 描画エンジン（WebGLのラッパー）
- Scene: 3Dオブジェクトのコンテナ
- Camera: 仮想カメラ（視点設定）
- Mesh: 形状（Geometry）＋表面特性（Material）の組み合わせ
- Light: 照明
- Texture: 3Dオブジェクトの表面に適用される画像や色

## 最初のシーン

立方体を表示する。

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
        "three": "https://cdn.jsdelivr.net/npm/three@0.174.0/build/three.module.js",
        "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.174.0/examples/jsm/"
      }
    }
  </script>
</head>
<body>
  <canvas id="c"></canvas>
  <script type="module" src="./main.js"></script>
</body>
</html>
```

```javascript
import * as THREE from 'three';

function main() {
  // キャンバス
  const canvas = document.getElementById( 'c' );
  // レンダラ
  const renderer = new THREE.WebGLRenderer( { antialias: true, canvas } );

  // カメラ
  const fov = 75;
  const aspect = 2; // the canvas default(300px * 150px)
  const near = 0.1;
  const far = 5;
  const camera = new THREE.PerspectiveCamera( fov, aspect, near, far );
  camera.position.z = 2;

  // シーン
  const scene = new THREE.Scene();

  // ジオメトリ
  const boxWidth = 1;
  const boxHeight = 1;
  const boxDepth = 1;
  const geometry = new THREE.BoxGeometry( boxWidth, boxHeight, boxDepth );

  // マテリアル
  const material = new THREE.MeshBasicMaterial( { color: 0x44aa88 } ); // greenish blue

  // メッシュ
  const cube = new THREE.Mesh( geometry, material );
  scene.add( cube );

  renderer.render( scene, camera );
}

main();
```

## アニメーション

立方体を回転させる。

```javascript
import * as THREE from 'three';

function main() {
  // キャンバス
  const canvas = document.getElementById( 'c' );
  // レンダラ
  const renderer = new THREE.WebGLRenderer( { antialias: true, canvas } );

  // カメラ
  const fov = 75;
  const aspect = 2; // the canvas default(300px * 150px)
  const near = 0.1;
  const far = 5;
  const camera = new THREE.PerspectiveCamera( fov, aspect, near, far );
  camera.position.z = 2;

  // シーン
  const scene = new THREE.Scene();

  // ジオメトリ
  const boxWidth = 1;
  const boxHeight = 1;
  const boxDepth = 1;
  const geometry = new THREE.BoxGeometry( boxWidth, boxHeight, boxDepth );

  // マテリアル
  const material = new THREE.MeshBasicMaterial( { color: 0x44aa88 } ); // greenish blue

  // メッシュ
  const cube = new THREE.Mesh( geometry, material );
  scene.add( cube );

  // アニメーション
  function render(time) {
    time *= 0.001;  // convert time to seconds

    cube.rotation.x = time;
    cube.rotation.y = time;

    renderer.render(scene, camera);
    requestAnimationFrame(render);
  }
  requestAnimationFrame(render);
}

main();
```


## 参考

- [three.js manual](https://threejs.org/manual/)