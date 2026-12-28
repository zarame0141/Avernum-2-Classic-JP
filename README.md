# Avernum 2 クラシック版 日本語化パッチ

Spiderweb Software の **クラシック版『Avernum 2』** を日本語で遊ぶための非公式パッチです。対応するのは **GOG『Avernum: The Complete Saga』収録の Windows 32 ビット版 1.0.1.0** です。リメイク版 **『Avernum 2: Crystal Souls』は対象外**です。

- [パッチ v0.2.0 をダウンロード](https://github.com/zarame0141/Avernum-2-Classic-JP/releases/download/v0.2.0/Avernum2JP-GOG-1.0.1.0.zip)
- [GitHub リリース](https://github.com/zarame0141/Avernum-2-Classic-JP/releases/tag/v0.2.0)
- [ゲームとパッチの紹介・スクリーンショット](https://zarame0141.github.io/Avernum-2-Classic-JP/)

## 導入

1. ゲームを終了します。以前の版を使っている場合は、このパッチの `dsound.dll` と `Avernum2JP` を別の場所に退避してください。
2. ZIP を展開し、`dsound.dll` と `Avernum2JP` フォルダーを `Avernum 2.exe` と同じ場所に置きます。
3. いつもどおりゲームを起動します。プレイ時にネット接続や翻訳モデルは不要です。

英語に戻すには、ゲームを終了して追加した2点を取り除いてください。配布ZIPはパッチのファイルのみを収録しており、プレイには別途ゲーム本体が必要です。

## 翻訳と確認範囲

メニュー、会話、選択肢、地名、アイテム名などの表示を日本語化します。PLaMo 3 Translate 2B GGUF で下訳し、Gemma 4 E4B で校正したうえで、用語や一部の表示を手作業で調整しました。

タイトル、パーティー作成、導入文、ガンリック砦への到着表示を確認しました。一部の画像文字、WinHelp、外部マップ、動的な表示には英語が残ります。全場面、全ホットキー、セーブとロードの動作は未検証です。

ゲームとスクリーンショットの権利は Spiderweb Software および各権利者に帰属します。フォントは Noto Sans JP（SIL Open Font License 1.1）です。ライセンス文を配布ZIPに同梱しています。
