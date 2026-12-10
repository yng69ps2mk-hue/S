MATHVERSE　オフライン版

はじめかた
ZIPを展開し、math-studio-photo.html をブラウザで開きます。「数学クエスト」でワールドへ出発し、「数学のアトリエ」で学習ツールを開けます。クエストの進行状況と装備は使用したブラウザに保存されます。

配布ファイル
  math-studio-photo.html    教材本体。クエストの3D描画・画像・学習ツールを収録
  README.txt                開き方と3D描画の構成
  LICENSE-three.txt         Three.js のMITライセンス全文

3D描画
描画には Three.js 0.160.1（r160）を使用しています。教材にライブラリ本体とライセンス全文を組み込んでいます。WebGLに対応した環境では、端末の描画速度に応じて解像度、影、発光、粒子数を調整します。WebGLが使えないときは従来の描画で問題を続けられます。

組み込み元（開発用ソースの src/flight 内）
  vendor/three.min.js       公式npmパッケージのブラウザ向けThree.js
  vendor/LICENSE-three.txt  MITライセンス全文
  renderer.js               問題進行と3D描画の同期、光源、カメラ、自動画質制御
  models.js                 ジェット、バリア、ボスの立体モデルと動作
  world.js                  ワールドごとの地形、人と動物の観客、応援の吹き出し
  effects.js                噴射炎、煙、破片、衝撃波、Bloom
  rewardbars.js ／ rewardbars.css     アトリエの報酬テーマ用の上部バー・サイドバー装飾
  build.py                  各モジュールを従来の教材と結合してHTMLを生成
  DEPENDENCIES.md           使用したライブラリの出典とチェックサム

素材とライセンス
3Dモデル、動作、描画用のテクスチャは教材内のコードで生成します。ワールドのパノラマとアトリエの相棒のイラストは従来版の素材を使用しています。飛行時の外部ライブラリやモデルの読み込みは不要です。

Three.js の著作権表示
  Copyright © 2010-2023 three.js authors
  MIT License
  https://www.npmjs.com/package/three/v/0.160.1
