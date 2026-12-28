---
title: "レッスン 2 - クイズを作成して仕上げる"
description: "単一ファイルの Space Quiz を作成し、統合ブラウザーと要素ピッカーで仕上げます。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

詳細なプロンプトを 1 つ使って Space Quiz を作成し、統合ブラウザーで動作を確認して、要素ピッカーで見た目を調整します。

このレッスンでは、次のことを行います。

- `index.html` に依存関係のないクイズを作成します。
- 統合ブラウザーでクイズをテストします。
- 生成されたコードを確認します。
- アクセシビリティを保ちながら選択した要素を調整します。

## クイズを作成する

`space-quiz` セッションで次のプロンプトを送信します。

```plaintext
Create a space exploration quiz with 10 questions, a progress bar, score counter, and colorful animated feedback (green for correct, red shake for wrong). Show a results screen with emoji reaction at the end. Center in a narrow column. Single index.html, no server/dependencies. Polished, sans-serif, 14–16px body, prefers-color-scheme. Open in the integrated browser.
```

エージェントが完了したら、いくつかの問題に回答して次の点を確認します。

- プログレスバーが進む。
- スコアが更新される。
- 正解すると緑色の状態が表示される。
- 不正解の場合は赤いシェイクアニメーションが表示される。
- 最後の問題の後に結果画面が表示される。

## 生成されたコードを確認する

左のサイドバーと右側のブラウザーパネルを折りたたみ、展開されたコード領域で `index.html` を確認します。HTML、CSS、JavaScript が 1 つのファイルでどのように連携しているかを確認します。終わったら両方のパネルを元に戻します。

## 要素ピッカーで仕上げる

1. ブラウザーツールバーで要素ピッカーを選択します。
2. クイズの見出しまたは回答欄を選択します。
3. 次のプロンプトを送信します。

   ```plaintext
   Make the selected element feel more like a mission-control display. Keep it accessible and preserve the existing light and dark themes.
   ```

4. 統合ブラウザーが更新されるのを確認し、変更を検証します。

## 任意の調整

引き続き試したい場合は、エージェントに次のように依頼します。

- `prefers-reduced-motion` に配慮した控えめな星空の背景を追加します。
- スコアが 8 以上の場合に、結果画面をさらに祝祭感のある表示にします。
- キーボードフォーカスの状態を改善し、マウスを使わずにクイズを確認します。

## まとめと次のステップ

Space Quiz を作成し、確認して、調整しました。[レッスン 3: セッションを確認してクイズをテストする][next-lesson]に進みます。

[next-lesson]: ../3-inspect-and-test/
