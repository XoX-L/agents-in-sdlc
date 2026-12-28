---
title: "レッスン 6 - Copilot に GitHub 対応ツールを提供する"
description: "Copilot に issue や pull request の操作を依頼する前に、VS Code で GitHub MCP サーバーを有効にして確認します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-09-28
---

Copilot に issue の作成や pull request の操作を依頼する**前に**、GitHub MCP サーバーを有効にします。これらのツールを使うと、Copilot はチャットから GitHub のデータを直接読み書きできます。

このレッスンでは、次のことを行います。

- GitHub MCP サーバーを有効にします。
- サーバーが要求するツールと権限を確認します。
- GitHub ツールがチャットで利用可能であることを確認します。

## GitHub MCP を有効にする

1. VS Code の **Settings** を開き、使用中のバージョンに組み込みの **GitHub MCP** サーバーがある場合は有効にします。
2. ない場合は、[MCP サーバーの設定手順][mcp-servers]を使って、信頼できる GitHub MCP サーバーをインストールします。
3. サーバーが要求するツールと権限を確認してから承認します。
4. Copilot Chat のツールピッカーに GitHub ツールが表示されることを確認します。

## まとめと次のステップ

Copilot が GitHub 対応ツールを使えるようになりました。[レッスン 7: issue を計画して実装する][next-lesson]に進みます。

[mcp-servers]: https://code.visualstudio.com/docs/copilot/chat/mcp-servers
[next-lesson]: ../7-issues-and-sessions/
