# 🎉Ultimate Plugin

* This is [aviutl](https://spring-fragrance.mints.ne.jp/aviutl/) plugin.
* If you want to see it in Korean, [here](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Home%E2%80%90KR)

## ⚠Preparation

### `Upgrading from r39 or earlier`

1. Please delete the `plugins/ultimate/assets/dark` folder in `aviutl folder` beforehand.
	* Alternatively, uninstall the previous version using `install.exe` in the zip.

## 🚀How to apply

1. Download the [Ultimate Plugin](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/releases/latest/).
2. Copy the `plugins' folder in the zip into the `aviutl folder'.
	* Alternatively, install the new version using `install.exe' in the zip. See how to use install.exe [here.](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Install)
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
2. Open `plugins\ultimate\ui\Ultimate Plugin configurations.html_local`file.
	* `.html_local` files must be run under [『Local Web Apps』](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Local-Web-App).
3. Or edit `config/ultimate.auf.json` in a text editor.
	* If the file does not exist, the one in the `config/default` folder <br>
	Copy to the `config` folder and edit it.
	* `python_file_name` ✏️Specifies the path for python312.dll.
		* ✏️By default, the relative path from `ultimate.auf`<br>
		Load `ultimate/assets/python32/python312.dll`.
		* ✏️If you are using Python (32-bit version) present on your system, rewrite this value to an empty string.
	* `addin`
		* `active`
			* ✏️`true', reads the add-in.
			* ✏️`false`, the add-in is not read.
		* `name`
			* ✏️Name of the add-in.
		* `args`
			* ✏️Arguments to add-in.
			* ✏️It is primarily an option for developers.
			* ✏️If you give the debug version `debug`, debug tracing is enabled.
4. Start aviutl.

## 🚀List of Utility

| Internal Name | Common Name | Function |
|:---|:---|:---|
| [install](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Install) | Install | Install the Ultimate Plugin. |
| [local_web_app](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Local-Web-App) | Local Web App | Used to open the `.local_html` file. |

## 🚀List of add-ins

| Internal Name | Common Name | Function |
|:---|:---|:---|
| [dark](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Dark-Mode) | Dark Mode | Converts AviUtl to dark mode. |
| [workspace](./contents/addin/workspace.html) | Work Space | Converts AviUtl into a workspace. |
| [filer](./contents/addin/filer.html) | Filer | Displays an explorer within AviUtl. |
| [reboot](./contents/addin/reboot.html) | Reboot | Executes special commands such as restarting AviUtl. |
| [item_copy](./contents/addin/item_copy.html) | Item Copy | Saves selected timeline items as an exo file. |
| [item_wave](./contents/addin/item_wave.html) | Item Wave | Displays audio waveform within timeline items. |
| [audio_visualizer](./contents/addin/audio_visualizer.html) | Audio Visualizer | Visualizes the audio during playback using a browser (WebView2). |
| [settings_browser](./contents/addin/settings_browser.html) | Setting Browser | Displays selected item settings in a browser (WebView2). |
|:---|:---|:---|
| [filter_copy](./contents/addin/filter_copy.html) | Filter Copy | Enables copy-paste of filters in the settings dialog. |
| [filter_drag](./contents/addin/filter_drag.html) | Filter Drag | Allows filters in the settings dialog to be moved by dragging. |
| [dirty_check](./contents/addin/dirty_check.html) | Dirty Check | Checks for changes to the project before exiting. |
| [output_check](./contents/addin/output_check.html) | Output Check | Checks settings before exporting the video. |
| [text_drop](./contents/addin/text_drop.html) | Text Drop | Creates text objects by drag-and-drop. |
| [text_split](./contents/addin/text_split.html) | Text Split | Splits text objects into separate objects per character. |
| [item_align](./contents/addin/item_align.html) | Item Align | Aligns items on the timeline. |
| [image_export](./contents/addin/image_export.html) | Image Export | Exports the current frame or selected items as images. |
| [scene_select](./contents/addin/scene_select.html) | Scene Select | Allows scenes to be selected using buttons. |
| [ease_select](./contents/addin/ease_select.html) | Easing Select | Allows selection of easing via GUI. |
| [zoom_select](./contents/addin/zoom_select.html) | Zoom Select | Allows zoom level of the timeline to be selected with buttons. |
| [font_tree](./contents/addin/font_tree.html) | Font Tree | Allows fonts to be selected from a tree control. |
| [font_preview](./contents/addin/font_preview.html) | Font Preview | Allows font selection while previewing them. |
| [font_select](./contents/addin/font_select.html) | Font Select | Allows font selection from a custom menu. |
| [note](./contents/addin/note.html) | Note | Displays a rich edit control within AviUtl. |
| [clipboard_viewer](./contents/addin/clipboard_viewer.html) | Clipboard Viewer | Displays images copied to the clipboard. |
| [one_for_text](./contents/addin/one_for_text.html) | Edit Text Batch | Allows batch editing of text in text objects. |
|:---|:---|:---|
| [namecage](./contents/addin/namecage.html) | NameCage | Prevents item names from going out of the timeline. |
| [last_frame](./contents/addin/last_frame.html) | Auto-adjust Last Frame | Automatically adjusts the last frame. |
| [color_code](./contents/addin/color_code.html) | Color Code | Adds color code input to the color selection dialog. |
| [editbox_tweaker](./contents/addin/editbox_tweaker.html) | Editbox Tweaker | Fine-tunes the behavior of edit boxes. |
| [exedit_tweaker](./contents/addin/exedit_tweaker.html) | Exedit Tweaker | Fine-tunes the behavior of the extended editor. |
| [dialog_position](./contents/addin/dialog_position.html) | Dialog Position | Adjusts dialogs to not appear outside the monitor. |
| [dialog_size](./contents/addin/dialog_size.html) | Dialog Size | Adjusts dialog size according to DPI. |
| [optima](./contents/addin/optima.html) | Optimization | Optimizes some processes such as those in AviUtl. |
