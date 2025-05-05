# 🎉Ultimate Plugin

* 이것은 [aviutl](https://spring-fragrance.mints.ne.jp/aviutl/)용 플러그인입니다.

## ⚠준비사항

### `r39 이전 버전에서 업그레이드하는 경우`

1. 사전에 aviutl 폴더 안의 `plugins/ultimate/assets/dark` 폴더를 삭제해 주세요.  
   * 또는 zip 안의 `install.exe`를 사용하여 이전 버전을 제거할 수 있습니다.

## 🚀적용 방법

1. [Ultimate Plugin](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/releases/latest)을 다운로드합니다.
2. zip 안의 `plugins` 폴더를 aviutl 폴더에 복사합니다.  
   * 또는 zip 안의 `install.exe`를 실행하여 새 버전을 설치합니다. 사용법은 [여기](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Install%E2%80%90KR)를 참조하세요.
3. [`Python 실행 환경 다운로드`](https://github.com/hebiiro/anti.aviutl.ultimate.plugin/releases/tag/r36).
4. 해당 zip의 `plugins` 폴더를 aviutl 폴더에 복사합니다.

## ⚠문제가 발생했을 경우 대처법

* **※ aviutl이 실행되지 않거나, 애드인이 정상 작동하지 않을 경우**,  
  **`config` 폴더 내의 `json 파일`을 삭제하고 설정을 초기화해 주세요.**
* **또는 `config/default` 폴더 안의 기본 설정 파일을**  
  **`config` 폴더로 덮어쓰기 복사해 주세요.**

## 🔖업데이트 이력

* [업데이트 이력 페이지](https://hebiiro.github.io/anti.aviutl.ultimate.plugin/contents/history.html)를 참조해 주세요.

## 🔧설정 방법

* 기본적으로는 `config` 폴더 안의 파일을 텍스트 에디터로 편집합니다.
* 일부 애드인은 GUI로 설정할 수 있습니다.
* 일부 애드인은 `config` 폴더에 설정 파일이 없고,  
  `assets/default` 폴더에서 설정 파일을 읽는 경우가 있습니다.

### 📝ultimate.auf.json

1. aviutl을 일시적으로 종료합니다.
2. `plugins\ultimate\ui\Ultimate Plugin configurations.html_local` 파일을 실행합니다.  
   * `.html_local` 파일은 [『로컬 웹 앱』](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Local-Web-App%E2%80%90KR)을 통해 실행해야 합니다.
3. 또는 `config/ultimate.auf.json` 파일을 텍스트 에디터로 편집합니다.
   * 파일이 없을 경우 `config/default` 폴더에 있는 파일을  
     `config` 폴더로 복사한 후 편집하세요.
   * `python_file_name` ✏️ `python312.dll`의 경로를 지정합니다.
     * 기본적으로 `ultimate.auf`로부터의 상대 경로에서  
       `ultimate/assets/python32/python312.dll`을 로드합니다.
     * 시스템에 설치된 Python(32bit)을 사용할 경우, 값을 빈 문자열로 설정합니다.
   * `addin`
     * `active`
       * ✏️`true`이면 애드인을 읽어옵니다.
       * ✏️`false`이면 애드인을 읽지 않습니다.
     * `name`
       * ✏️애드인의 이름입니다.
     * `args`
       * ✏️애드인에 전달되는 인자입니다.
       * ✏️주로 개발자를 위한 옵션입니다.
       * ✏️디버그 버전에는 `debug`를 주어 디버그 트레이스를 활성화할 수 있습니다.
4. aviutl을 시작합니다.

## 🚀유틸리티 목록

| 내부 이름 | 일반 이름 | 기능 |
|:---|:---|:---|
| [install](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Install%E2%80%90KR) | Install | Ultimate Plugin을 설치합니다. |
| [local_web_app](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Local-Web-App%E2%80%90KR) | 로컬 웹 앱 | `.html_local` 파일을 열기 위해 사용됩니다. |

## 🚀애드인 목록

| 내부 이름 | 일반 이름 | 기능 |
|:---|:---|:---|
| [dark](https://github.com/AviUtl-EN-Translation/anti.aviutl.ultimate.plugin-EN/wiki/Dark-Mode%E2%80%90KR) | 다크 모드 | AviUtl을 다크 모드로 전환합니다. |
| [workspace](./contents/addin/workspace.html) | 워크스페이스 | AviUtl을 워크스페이스 형태로 전환합니다. |
| [filer](./contents/addin/filer.html) | 파일 탐색기 | AviUtl 내에 탐색기를 표시합니다. |
| [reboot](./contents/addin/reboot.html) | 재시작 | AviUtl을 재시작하는 등의 특수 명령을 실행합니다. |
| [item_copy](./contents/addin/item_copy.html) | 아이템 복사 | 선택된 타임라인 아이템을 exo 파일로 저장합니다. |
| [item_wave](./contents/addin/item_wave.html) | 아이템 파형 | 타임라인 내 아이템에 오디오 파형을 표시합니다. |
| [audio_visualizer](./contents/addin/audio_visualizer.html) | 오디오 시각화 | 오디오를 브라우저(WebView2)에서 시각화합니다. |
| [settings_browser](./contents/addin/settings_browser.html) | 설정 브라우저 | 선택된 아이템의 설정을 브라우저(WebView2)에서 표시합니다. |
| [filter_copy](./contents/addin/filter_copy.html) | 필터 복사 | 설정 다이얼로그에서 필터를 복사/붙여넣기할 수 있습니다. |
| [filter_drag](./contents/addin/filter_drag.html) | 필터 드래그 | 설정 다이얼로그의 필터를 드래그하여 이동할 수 있습니다. |
| [dirty_check](./contents/addin/dirty_check.html) | 변경 사항 확인 | 종료 전에 프로젝트의 변경 여부를 확인합니다. |
| [output_check](./contents/addin/output_check.html) | 출력 확인 | 영상 출력 전 설정을 확인합니다. |
| [text_drop](./contents/addin/text_drop.html) | 텍스트 드롭 | 텍스트를 드래그 앤 드롭으로 생성합니다. |
| [text_split](./contents/addin/text_split.html) | 텍스트 분할 | 텍스트 객체를 문자 단위로 분할합니다. |
| [item_align](./contents/addin/item_align.html) | 아이템 정렬 | 타임라인 아이템을 정렬합니다. |
| [image_export](./contents/addin/image_export.html) | 이미지 내보내기 | 현재 프레임 또는 선택된 아이템을 이미지로 내보냅니다. |
| [scene_select](./contents/addin/scene_select.html) | 장면 선택 | 버튼으로 장면을 선택할 수 있게 합니다. |
| [ease_select](./contents/addin/ease_select.html) | 이징 선택 | GUI를 통해 이징을 선택할 수 있게 합니다. |
| [zoom_select](./contents/addin/zoom_select.html) | 줌 선택 | 타임라인 줌 수준을 버튼으로 선택합니다. |
| [font_tree](./contents/addin/font_tree.html) | 폰트 트리 | 트리 컨트롤로 폰트를 선택할 수 있습니다. |
| [font_preview](./contents/addin/font_preview.html) | 폰트 미리보기 | 미리보면서 폰트를 선택할 수 있습니다. |
| [font_select](./contents/addin/font_select.html) | 폰트 선택 | 커스텀 메뉴에서 폰트를 선택할 수 있습니다. |
| [note](./contents/addin/note.html) | 노트 | AviUtl 내에 리치 에디트 컨트롤을 표시합니다. |
| [clipboard_viewer](./contents/addin/clipboard_viewer.html) | 클립보드 뷰어 | 클립보드에 복사된 이미지를 표시합니다. |
| [one_for_text](./contents/addin/one_for_text.html) | 텍스트 일괄 편집 | 텍스트 객체 내 텍스트를 일괄 편집할 수 있습니다. |
| [namecage](./contents/addin/namecage.html) | 이름 제한 | 아이템 이름이 타임라인을 벗어나는 것을 방지합니다. |
| [last_frame](./contents/addin/last_frame.html) | 마지막 프레임 자동 조정 | 마지막 프레임을 자동으로 조정합니다. |
| [color_code](./contents/addin/color_code.html) | 색상 코드 | 색상 선택창에 색상 코드 입력을 추가합니다. |
| [editbox_tweaker](./contents/addin/editbox_tweaker.html) | 에디트박스 조정 | 에디트박스의 동작을 세밀하게 조정합니다. |
| [exedit_tweaker](./contents/addin/exedit_tweaker.html) | 확장 편집 조정 | 확장 편집기의 동작을 세밀하게 조정합니다. |
| [dialog_position](./contents/addin/dialog_position.html) | 대화상자 위치 | 대화상자가 모니터 밖에 나타나지 않도록 조정합니다. |
| [dialog_size](./contents/addin/dialog_size.html) | 대화상자 크기 | DPI에 따라 대화상자 크기를 조정합니다. |
| [optima](./contents/addin/optima.html) | 최적화 | AviUtl 내 일부 처리를 최적화합니다. |