# 🎉Ultimate Plugin

* This is [aviutl](https://spring-fragrance.mints.ne.jp/aviutl/) plugin.

## ⚠Preparation

### `Upgrading from r39 or earlier`

1. Please delete the `plugins/ultimate/assets/dark` folder in `aviutl folder` beforehand.
	* Alternatively, uninstall the previous version using `install.exe` in the zip.

## 🚀How to apply

1. Download the [Ultimate Plugin](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/releases/latest/).
2. Copy the `plugins' folder in the zip into the `aviutl folder'.
	* Alternatively, install the new version using `install.exe' in the zip. [How to use install.exe here](./contents/utils/install.html)
3. [`Download Python Execution Environment`](https://github.com/hebiiro/anti.aviutl.ultimate.plugin/releases/tag/r36).
4. Copy the `plugins` folder in the zip of `python execution environment` into the `aviutl folder`.

## ⚠How to deal with problems in the event of a problem

* **※If aviutl does not start, add-in does not work properly, etc,**<br>
**Please delete the `json file` in the `config` folder and reset the configuration.**
* **※Or the default configuration file in the `config/default` folder**<br>
**Please overwrite and copy to the `config` folder.**

## 🔖Update History

* Please see [Update History Page](https://hebiiro.github.io/anti.aviutl.ultimate.plugin/contents/history.html).

## 🔧How to Configure

* By default, you edit the files in the `config' folder in a text editor.
* Some add-ins can be configured using the GUI.
* Some add-ins do not have a config file in the `config` folder, <br>
Sometime read the config file in the `assets/default` folder.

### 📝ultimate.auf.json

1. Exit aviutl temporarily.
1. Open `plugins\ultimate\ui\Ultimate Plugin configurations.html_local`file.
	* `.html_local` files must be run under [『Local Web Apps』] (./contents/utils/local_web_app.html).
1. Or edit `config/ultimate.auf.json` in a text editor.
	* ファイルが存在しない場合は`config/default`フォルダにあるものを<br>
	`config`フォルダにコピーしてから編集してください。
	* `python_file_name` ✏️python312.dllのパスを指定します。
		* ✏️デフォルトでは`ultimate.auf`からの相対パスで<br>
		`ultimate/assets/python32/python312.dll`を読み込むようになっています。
		* ✏️システムに存在するPython(32bit版)を使用する場合はこの値を空文字列に書き換えてください。
	* `addin`
		* `active`
			* ✏️`true`にするとそのアドインが読み込まれます。
			* ✏️`false`にするとそのアドインは読み込まれません。
		* `name`
			* ✏️アドインの名前です。
		* `args`
			* ✏️アドインに与える引数です。
			* ✏️主に開発者用のオプションです。
			* ✏️デバッグバージョンで`debug`を与えるとデバッグトレースが有効になります。
1. aviutlを起動します。

## 🚀ユーティリティの一覧

| 内部名 | 一般名 | 機能 |
|:---|:---|:---|
| [install](./contents/utils/install.html) | インストーラ | アルティメットプラグインをインストールします。 |
| [local_web_app](./contents/utils/local_web_app.html) | ローカルウェブアプリ | `.local_html`ファイルを開くのに使用します。 |

## 🚀アドインの一覧

| 内部名 | 一般名 | 機能 |
|:---|:---|:---|
| [dark](./contents/addin/dark.html) | ダークモード化 | aviutlをダークモード化します。 |
| [workspace](./contents/addin/workspace.html) | ワークスペース化 | aviutlをワークスペース化します。 |
| [filer](./contents/addin/filer.html) | ファイラ | aviutl内でエクスプローラを表示します。 |
| [reboot](./contents/addin/reboot.html) | リブート | aviutlを再起動するなどの特殊なコマンドを実行します。 |
| [item_copy](./contents/addin/item_copy.html) | アイテムコピー | タイムラインの選択アイテムをexoファイルに保存します。 |
| [item_wave](./contents/addin/item_wave.html) | アイテム波形 | タイムラインアイテム内に音声波形を表示します。 |
| [audio_visualizer](./contents/addin/audio_visualizer.html) | 音声視覚化 | 再生中の音声をブラウザ(WebView2)で視覚化します。 |
| [settings_browser](./contents/addin/settings_browser.html) | 設定ブラウザ | 選択アイテムの設定をブラウザ(WebView2)で表示します。 |
| [selector](./contents/addin/selector.html) | セレクタ | カスタムオブジェクトをリストから配置できるようにします。 |
|---|---|---|
| [filter_copy](./contents/addin/filter_copy.html) | フィルタコピー | 設定ダイアログのフィルタをコピペできるようにします。 |
| [filter_drag](./contents/addin/filter_drag.html) | フィルタドラッグ | 設定ダイアログのフィルタをドラッグで移動できるようにします。 |
| [dirty_check](./contents/addin/dirty_check.html) | 終了確認 | 終了する前にプロジェクトの変更を確認します。 |
| [output_check](./contents/addin/output_check.html) | 出力確認 | 動画を出力する前に設定を確認します。 |
| [text_drop](./contents/addin/text_drop.html) | テキストドロップ | ドラッグアンドドロップでテキストオブジェクトを作成します。 |
| [text_split](./contents/addin/text_split.html) | テキスト分解 | テキストオブジェクトを文字毎に別々のオブジェクトに分解します。 |
| [item_align](./contents/addin/item_align.html) | アイテム整列 | タイムラインのアイテムを整列します。 |
| [image_export](./contents/addin/image_export.html) | 画像エクスポート | 現在のフレームまたは選択アイテムを画像としてエクスポートします。 |
| [scene_select](./contents/addin/scene_select.html) | シーン選択 | シーンをボタンで選択できるようにします。 |
| [ease_select](./contents/addin/ease_select.html) | イージング選択 | イージングをGUIで選択できるようにします。 |
| [zoom_select](./contents/addin/zoom_select.html) | ズーム選択 | タイムラインのズーム値をボタンで選択できるようにします。 |
| [font_tree](./contents/addin/font_tree.html) | フォントツリー | フォントをツリーコントロールから選択できるようにします。 |
| [font_preview](./contents/addin/font_preview.html) | フォントプレビュー | フォントのプレビューを確認しながら選択できるようにします。 |
| [font_select](./contents/addin/font_select.html) | フォント選択 | カスタムメニューからフォントを選択できるようにします。 |
| [note](./contents/addin/note.html) | メモ帳 | aviutl内にリッチエディットコントロールを表示します。 |
| [clipboard_viewer](./contents/addin/clipboard_viewer.html) | クリップボード画像表示 | クリップボードにコピーされた画像を表示します。 |
| [one_for_text](./contents/addin/one_for_text.html) | テキスト一括編集 | テキストオブジェクトのテキストを一括編集できるようにします。 |
|---|---|---|
| [namecage](./contents/addin/namecage.html) | アイテム名常時表示 | アイテム名がタイムラインから出ないようにします。 |
| [last_frame](./contents/addin/last_frame.html) | 最終フレーム自動調整 | 最終フレームを自動的に調整します。 |
| [color_code](./contents/addin/color_code.html) | カラーコード追加 | 「色の選択」ダイアログにカラーコードを追加します。 |
| [editbox_tweaker](./contents/addin/editbox_tweaker.html) | エディットボックス微調整 | エディットボックスの挙動を微調整します。 |
| [exedit_tweaker](./contents/addin/exedit_tweaker.html) | 拡張編集微調整 | 拡張編集の挙動を微調整します。 |
| [dialog_position](./contents/addin/dialog_position.html) | ダイアログ位置調整 | ダイアログがモニター外に表示されないように調整します。 |
| [dialog_size](./contents/addin/dialog_size.html) | ダイアログサイズ調整 | DPIに合わせてダイアログのサイズを調整します。 |
| [optima](./contents/addin/optima.html) | 最適化 | aviutl等の一部の処理を最適化します。 |
