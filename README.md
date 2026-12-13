# Tightcut 法務文書

| 項目 | 内容 |
| --- | --- |
| 作成日 | 2026-09-23 |
| 更新日 | 2026-12-13 |
| バージョン | 2026.12.13 |
| 作成者 | 大森 |
| 更新者 | Claude（@大森 の指示・KAN-1262） |

iOS アプリ「Tightcut」（動画の無音カット・買い切り）のプライバシーポリシー・利用規約・サポートを
公開するための GitHub Pages 用リポジトリです。Jira: **KAN-833**（エピック KAN-814）。

メインのコードリポジトリ: https://github.com/naruberio/tightcut-app（Private）

## 公開 URL

| 用途 | URL |
| --- | --- |
| プライバシーポリシー | https://naruberio.github.io/tightcut-legal/privacy-policy |
| 利用規約 | https://naruberio.github.io/tightcut-legal/terms |
| サポート | https://naruberio.github.io/tightcut-legal/support |
| 日本語版 | `/privacy-policy-ja` / `/terms-ja` / `/support-ja` |

App Store Connect には Privacy Policy URL に `/privacy-policy`、Support URL に `/support` を登録する。

**拡張子を書かない形で登録する。** アプリ本体（`SettingsView.swift`）が
`/privacy-policy` と `/terms` にリンクしており、GitHub Pages は `foo.html` を `/foo` でも返す
（2026-09-23 に mixroll-legal / raypin-legal / silencut-legal の 3 本で 200 を実測）。

## 正本は HTML

Markdown + Jekyll ではなく **HTML を正本**にする（mixroll-legal と同じ運用・KAN-833）。
`.nojekyll` を置いて GitHub Pages のビルドを通さない。**アプリ側に Markdown の写しを置かない**
（二重管理になり、審査に出した版とずれる）。

スタイルは `style.css` 1 本に寄せている（ページごとに `<style>` を写すと 7 か所の重複になる）。

## 用途別のページ（KAN-1242・案）

検索や AI の回答から拾われる入口として、用途別のページを 2 用途 × en / ja の 4 枚置く。見た目は `howto.css`（法務ページの `style.css` とは分ける）。

| 用途 | en | ja | App Store へのリンクの `ct` |
| --- | --- | --- | --- |
| 動画の無音・間を自動でカットする | `howto-cut-silence-video.html` | `howto-cut-silence-video-ja.html` | `tcweb-silence-en` / `tcweb-silence-ja` |
| ポッドキャスト・録音の無音を詰める | `howto-trim-pauses-audio.html` | `howto-trim-pauses-audio-ja.html` | `tcweb-audio-en` / `tcweb-audio-ja` |

- 書いてよいのは**公開中の版に入っている機能だけ**（2026-11-15 時点は 1.0.1 = タグ `tf-004` の `ebabde7`。人の声の判定（KAN-1235）と話し言葉の候補（KAN-1236）は 1.0.1 に入っていないので書かない）。
  ボタン名は `Shared/Resources/Localizable.xcstrings` の en / ja と一字一句そろえる。アプリの文言が変わったら同じ作業で直す
- **無料の代替手段へ読者を送る記述と、Tightcut 自身の制約（端末・OS・同時に使えない組み合わせ・上限など）を書かない**（soundpull-app D-58・D-59 を全アプリに当てる）。制約はサポートのページと利用規約に置く
- **価格・課金の形も書かない**（tightcut-app `docs/store-metadata.md` §3。価格を変えてもページを直さずに済むように）
- 各ページの JSON-LD（`HowTo` と `FAQPage`）は、本文の手順と問答から文を取る。本文を変えたら JSON-LD と `dateModified` も直す
- App Store へのリンクは `https://apps.apple.com/app/apple-store/id6816324988?ct=<上の値>&mt=8`。`pt` が無いので Analytics の Campaign には計上されない（FrameSmoother・Readglide と同じ）
- `sitemap.xml` は手で持つ（Jekyll を通さないため）。ページを足したら同じ作業で直す。Search Console・Bing への登録は @大森 の画面の操作

## 言語

- 英語（正本）: `privacy-policy.html` / `terms.html` / `support.html`
- 日本語: `privacy-policy-ja.html` / `terms-ja.html` / `support-ja.html`

アプリ本体の掲載文は 20 言語だが、法務文書は既存 15 本と同じく en / ja の 2 言語で運用する。

## 改訂方針

App Store 提出版と一致させる。とくに次の記述は `tightcut-app` 側の実装と食い違わせない。

| 記述 | 実装側の根拠 |
| --- | --- |
| 通信ゼロ・第三者 SDK ゼロ | Swift ソースに `URLSession` が 0 件。`https://` は設定画面（`SettingsView.swift`）の `Link` 2 件のみで、ブラウザで開く。外部パッケージは `project.yml` の `packages: {}`（0 件） |
| 写真ライブラリは**書き込みのみ** | `PhotoLibrarySaver.swift` の `.addOnly` / 写真の権限の文言は `Info.plist` の `NSPhotoLibraryAddUsageDescription` のみ |
| 「話し言葉も見る」（1.0.2 から・既定はオフ）は端末の中だけで認識し、言葉はメモリにだけ持つ。権限は初めてオンにしたときだけ求める。音声を直接読めない素材（iPhone で撮った動画など）は、音声だけを一時ファイルに複製して認識に渡し、別の素材を開く・「最初から」で消す（オフにしても素材を扱っている間は残る）。この複製と、無音・人の声を調べるとき・「音量」で書き出すときの音声だけの複製は、起動時の片づけの対象外で、アプリが閉じられたり止まったりすると iOS が片づけるか Tightcut を削除するまで残りうる（ポリシーの「端末に残るファイル」の「例外として」で始まる項目） | `SpeechRecognizerGateway.swift` の `requiresOnDeviceRecognition = true`・`Info.plist` の `NSSpeechRecognitionUsageDescription`（訳は `InfoPlist.xcstrings`）。一時ファイルは同じファイルの `readableURL`（`AudioPassthrough.extract` が `tmp` 直下に書き、`TemporaryAudio` がゲートウェイの解放で消す。ゲートウェイは `SpeechCutController.reset` で替わる＝`AppModel.swift` の `open` / `startOver`）。`TemporaryWorkspace.root` の外なので、起動時の `purgeStaleSessions()` では消えない。`AudioPassthrough.extract` の呼び出し元は `SpeechRecognizerGateway.readableURL`・`AudioEnvelopeReader.makeEnvelope`・`VoiceActivityReader.detectSpeech`・`AudioGainRenderer.render` の 4 か所で、後ろの 3 つは `defer` で使い終えたら消す（音量・人の声の行を直すときもこの記述を見る）。根拠の文書は tightcut-app の `docs/design-retake-filler.md` §6.4・§6.6・§8.3・§10 と `docs/decisions.md` の D-39 |
| 「人の声で判定する」（1.0.2 から・既定はオン）は iOS の音の分類器で、言葉を取り出さない | tightcut-app の `docs/decisions.md` の D-38（`VoiceActivityReader`）。分類はスイッチに関係なく、音声のある素材を開いたときに走る（`AppModel.swift` の `open` → `startVoiceDetection`）。スイッチが決めるのは結果を計画に使うか（`activeVoice`）だけ |
| 「音量」（1.0.2 から・既定はオフ）は端末の上で、「揃える」なら素材全体の音の大きさを測って目標に合わせ、「上げる」なら決めた量だけ足す。山は −1 dBFS。音声から言葉を探さない | tightcut-app の `VolumeController.swift`・`VolumeStageRunner.swift`・`AudioGainRenderer.swift`（測るのは「揃える」だけ）、Core の `LoudnessMeter`・`VolumePlanner`・`VolumeProcessor` → `PeakLimiter`（天井は `VolumeSettings.ceilingDB` = −1）（`docs/decisions.md` の D-44） |
| 「顔を隠す」（1.0.2 から・既定はオフ）は顔の**位置（枠）だけ**を見つけ、誰かは見分けない。調整を開くとプレビューの 1 コマで、オンで書き出すと動画のコマで探す。「顔を自動で隠す」がオフなら顔は探さない。プレートは横長の四角と文字の位置を探し、**文字は読まない**。枠と手直しはメモリだけで、別の素材を開く・「最初から」で手放す。権限は要らない | `RedactionDetector.swift`（`VNDetectFaceRectanglesRequest`・`VNDetectRectanglesRequest`・`VNDetectTextRectanglesRequest`。`VNRecognizeTextRequest` は使っていない）・`MosaicController.swift`（`reset` で `settings.clearEdits()`。保存するのは `Keys` の 4 つだけ）・`MosaicAdjustView.swift` の `onAppear` → `prepareProbe`（`probeSeconds` を動かすと探し直す）・`AppModel.swift` の `open` / `startOver` が `mosaic.reset` を呼ぶ（D-45） |
| 評価の依頼は、書き出しの成功が 3・15・50 回に届いたとき完了画面で OS 標準の `requestReview` を呼ぶだけ。前に独自の質問を挟まず、評価の結果は受け取らない | `ReviewPromptRecorder.swift`・`ExportResultView.swift`（`@Environment(\.requestReview)`。保存・共有を始めたら出さない `userStartedAction`）・`AppModel.swift` の `recordExportSuccess`（数えるのは成功だけ）・Core の `ReviewPromptState`（D-43） |
| Required Reason API は 2 つ | `PrivacyInfo.xcprivacy` の `CA92.1` / `0A2A.1` |
| 写真の動画は一時フォルダへ複製、ファイルは置き場所のまま読む | `ImportView.swift`（`PickedMedia` が `TemporaryWorkspace.inputsRoot` へ複製・`fileImporter` はセキュリティスコープで読む） |
| 複製は別の素材を開く／「最初から」で消え、遅くとも次の起動で消える | `AppModel.swift` の `open` / `startOver`（`TemporaryWorkspace.purgeInputs`）・`TightcutApp.swift` の `TemporaryWorkspace.purgeStaleSessions()` |
| 仕上がりは Application Support に最新 1 本だけ・バックアップ対象外・起動時に片づける | `ExportStore.swift`（`isExcludedFromBackup`）・`TightcutApp.swift` の `ExportStore.purge()` |
| UserDefaults に覚える値の一覧 | `AppModel.swift` の `Keys`、`SpeechCutController.swift` の `Keys`（`speech.enabled`・`speech.language`）と、切り抜きの精度の `SegmentationQuality.storageKey`（`BackgroundVideoPipeline.swift`。読み書きは `AppModel.swift`）、1.0.2 で足した `MosaicController.swift` の `Keys`（`mosaic.style`・`mosaic.strength`・`mosaic.faces`・`mosaic.plates`）・`VolumeController.swift` の `Keys`（`volume.mode`・`volume.target`・`volume.boostDB`）・`ReviewPromptRecorder.swift` の `Keys`（`reviewPrompt.successCount`・`reviewPrompt.promptedCount`）。**`AppModel` の `Keys` だけを見ると 12 個漏れる**。1.0.2 で足したキーは、上の 9 個に `speech.enabled`・`speech.language`・`AppModel` の `silence.usesVoice` を合わせた 12 個（1.0.1 の `ebabde7` と照合） |

App Privacy（ASC の「Appのプライバシー」）の公開は **API では行えない**（ASC の UI 操作）。
ここに書いた内容と ASC 側の申告を食い違わせないこと。

アプリ側の設定画面からこの URL へリンクしているので、リンク先を変える場合は
`tightcut-app` の `Tightcut/Sources/Features/Settings/SettingsView.swift` も併せて直す。

## 他アプリの法務ページを写さない（KAN-891）

2026-10-06 に 6 ページすべてを書き直した。Guideline 4.3(a) はアカウント内で似ているだけでも対象になるため、
**見出しの順・決まり文句・段落の組み方を、ほかの `*-legal` リポジトリから写さない。**

改訂するときも、実質の項目（無保証・責任の制限・消費者保護・準拠法と管轄など）は残したまま、
文面は Tightcut の処理の流れに沿って書く。改訂後は、ほかの `*-legal` の同じ種類のページと
重なりを測る（アプリ名を同じ記号に置き換え、英語は 8 語以上・日本語は 20 字以上の一致を数える）。
目安は、ほかのアプリどうしの対の中央値以下。

## サポート連絡先

konpei.work@gmail.com
