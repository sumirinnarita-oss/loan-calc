住宅ローン計算アプリ（ホーム画面に追加して使うウェブアプリ）

■ 置き方（GitHub Pages・無料）
1. https://github.com でアカウントを作る（無料）
2. 右上の「＋」→「New repository」
   名前：loan-calc（なんでもよい）／Public を選ぶ →「Create repository」
3. 「uploading an existing file」をクリック
   このフォルダの中身（index.html・manifest.webmanifest・sw.js・lib フォルダ・icons フォルダ）を全部ドラッグして「Commit changes」
4. 「Settings」→ 左の「Pages」
   Source：Deploy from a branch／Branch：main・/(root) →「Save」
5. 1〜2分後、同じ画面の上に出るURL（https://ユーザー名.github.io/loan-calc/）を開く

■ スマホに入れる
・iPhone：Safariで上のURLを開く → 共有ボタン →「ホーム画面に追加」
・Android：Chromeで開く →「アプリとしてホーム画面に追加」ボタン（またはメニュー →「アプリをインストール」）
一度開けば、電波がない所でも使えます。

■ 中身を更新した時
sw.js の1行目付近 const V = 'loan-calc-v1' の数字を上げてから、変更したファイルをアップロードし直す。
アプリはネットにつながった時に自動で新しくなります（開き直すと反映）。

■ メモ
・入力した数字はその端末の中にだけ保存され、サーバーには送られません。
・URLを知っている人は誰でも開けます。
・PDFは「共有する」でLINE・メール・ファイル保存に渡せます（対応していない端末は「ダウンロード」）。
・lib フォルダの html2canvas・jsPDF は MIT ライセンス（LICENSE ファイル同梱）。
