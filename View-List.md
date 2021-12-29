# Introduction
 This is a list of View with the IO relation.

# View

- MainView |**View の遷移を束ねる**
- IndexEMailView |**メール一覧表示**
- ContentsEMailView |**メール内容を表示**
- LoadingView |**Loading View**
- InitialView |**初期画面（受信メール一覧）へ移る前の画面**
- ErrorView |**エラーを表示する画面**
  - errorCode: Long |**エラーコード**
  - errorContents: String |**エラー内容**
- AuthGmailView |**Gmail の認証画面**
- SendEMailView |**送信するメッセージを編集する画面**
- SettingView |**設定を行う画面**
- ElementMessage |**一覧に表示するメッセージ一つのレイアウト**
- HelpView |**Help に関する View**
- LicenseView |**License に関する View**
- AddAcount |**アカウントを追加するためのView**

# Status of View

- Initial |**アプリ起動時の状態**
- Loading |**何かを読み込んでいる時の状態**
- Error |**エラーを表示するための画面**

# ViewModel

- ViewModel
  - initialLoad: Void |**アプリが起動したときの処理**