---
title: "Exchange Server の ASP.NET キーをリセットする"
date: 2026-12-17 08:52
tags:
- Exchange
---
※ この記事は、[Resetting ASP.NET keys on Exchange servers](https://techcommunity.microsoft.com/blog/exchange/resetting-asp-net-keys-on-exchange-servers/4581608) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

### Exchange Server 向け Reset-ExchangeAspNetKeys スクリプトの紹介

Exchange Server の管理者が [Exchange の Web アプリケーションで使用される ASP.NET キー](https://www.microsoft.com/security/blog/2025/02/06/code-injection-attacks-using-publicly-disclosed-asp-net-machine-keys/)をローテーションするための新しいスクリプト、[Reset-ExchangeAspNetKeys.ps1](https://microsoft.github.io/CSS-Exchange/Security/Reset-ExchangeAspNetKeys/) が公開されましたので、お知らせします。

ASP.NET キーは、ViewState を含む Web アプリケーションで使用されるデータの保護に役立ちます。たとえば、セキュリティの脆弱性が悪用され、Exchange Server のレジストリやファイルへの不正アクセスによってキーが漏えいした場合、管理者は根本的な脆弱性に対処した後、キーを新しいものに更新する必要が生じることがあります。この新しいスクリプトは、管理された一貫性のある方法でこの操作を実行できるようにします。

### スクリプトの機能

このスクリプトは、通常は手動で慎重に調整しながら実施する必要がある、以下の一連の操作を自動化します。

- Exchange の IIS アプリケーションが ASP.NET キーを保存する方法を特定します。
- コンピューター全体の ASP.NET キーと、該当する場合は ASP.NET Data Protection キーを更新します。
- キーの更新中は IIS と Exchange Managed Availability サービスを一時的に停止します。
- サービスを再起動し、検証を実行します。
- 復旧に備えて、既存のキーをバックアップするオプションを提供します。

このスクリプトは **Exchange Server Subscription Edition (Exchange SE) RTM および Exchange SE CU1** 向けに作成、テストされています。サポートが終了した Exchange Server 2016 および 2019 での実行はブロックされませんが、これらのバージョンではテストされておらず、実行時に警告が表示されます。

### スクリプトのダウンロード

Microsoft CSS-Exchange GitHub リポジトリから最新のリリースをダウンロードしてください。

[Reset-ExchangeAspNetKeys.ps1 をダウンロード](https://aka.ms/ResetExchangeAspNetKeys)

## ASP.NET キーを更新する簡易手順

各 Exchange メールボックス サーバーで、1 台ずつ次の手順を実行します。Exchange 管理ツールのみがインストールされたサーバーとエッジ トランスポート サーバーでは、この手順の実施は不要です。

**手順 1: サーバーを準備する**

メンテナンス時間を確保し、対象サーバーへのクライアント トラフィックを停止します。IIS の停止中はすべての Exchange Web プロトコルを使用できず、停止後はユーザーが再度サインインする必要が生じる場合があります。

スクリプトをサーバーにコピーし、右クリックしてプロパティを確認します。スクリプトがブロックされていると表示された場合は、ブロックを解除するオプションをクリックします。

![](unblock-option.png)

![](unblock-selected.png)

![](unblocked.png)

**手順 2: Windows PowerShell を起動する**

**Windows PowerShell を管理者として**起動します。Exchange Management Shell を使用する必要はありません。

Windows PowerShell (x86) や PowerShell 7 ではなく、Windows PowerShell を使用してください。

**手順 3: 現在のキー構成を確認する**

スクリプトが含まれるフォルダーで次のコマンドを実行します。このコマンドを実行しても、設定は変更されません。

```powershell
.\Reset-ExchangeAspNetKeys.ps1 -Check
```

実行結果を確認し、キーのリセットを妨げる可能性のある警告や設定がないか確認します。初回のリセットを実施する前は、`-Check` の実行結果として終了コード 4 (リセットの記録なし) が返されます。これは想定された動作です。

**手順 4: キーを置き換える**

次のコマンドを実行してキーを置き換えます。

```powershell
.\Reset-ExchangeAspNetKeys.ps1
```

スクリプトは変更を行う前に確認を求めます。確認後、IIS と Managed Availability サービスを停止し、キーを置き換えてからサービスを再起動し、実行結果を検証します。確認操作を伴わずに自動実行する場合は、`-Confirm:$false` を追加します。

必要に応じてロールバックできるように古いキーのバックアップを保持するには、`-BackupOldKeys` を追加します。これはバックアップのみのモードではありません。スクリプトは既存のキーを保存した後、同じ実行でキーを置き換えます。

```powershell
.\Reset-ExchangeAspNetKeys.ps1 -BackupOldKeys
```

終了コード 2 は想定された動作であり、エラーではありません。古いキーは削除され、新しい Data Protection キーは、初めて必要になったときに作成されます。たとえばこのサーバーにメールボックスを持つ管理者が Exchange 管理センターにサインインした際に作成されます。その後 `-Check` を使用して結果を確認してください。

Exchange アプリケーションの web.config ファイルにキーが明示的に指定されている場合、スクリプトは変更を行わずに停止し (終了コード 3)、該当するアプリケーションを一覧表示します。この場合、該当するアプリケーションの `validationKey` と `decryptionKey` を `AutoGenerate,IsolateApps` に戻してから、スクリプトを再実行してください。

**手順 5: 実行結果を確認する**

次のコマンドを再実行します。

```powershell
.\Reset-ExchangeAspNetKeys.ps1 -Check
```

実行結果から、キーのリセットが正常に完了していることを確認します (終了コード 0、または新しい Data Protection キーが作成されるまでは 2)。

**手順 6: サーバーをサービスに戻し、他のサーバーでも同じ手順を実施する**

サーバーが正常に動作していることを確認した後、クライアント トラフィックを戻します。その後、次の Exchange メールボックス サーバーで同じ手順を繰り返します。

### 終了コードの説明

| 終了コード | 説明 |
| --- | --- |
| **0** | 処理が完了して検証済み、または `-Check` で報告すべき問題が検出されなかった。 |
| **1** | 処理が失敗したか、またはキーや web.config ファイルが変更された可能性のある状態で実行が中断された。実行結果に理由が表示されます。 |
| **2** | 処理が完了したが、新しいキーはまだ作成されていない。後で `-Check` を使用して確認してください。 |
| **3** | 変更が行われる前に処理が停止した (`-WhatIf` の指定、確認時のキャンセル、スクリプトの更新を含む)、または `-Check` でリセットを妨げる問題が見つかった。 |
| **4** | `-Check` の実行結果、このサーバーのリセット記録が見つからず、何も検証されなかった。 |

### 重要な注意事項

- **サービスの停止時間を計画する**: リセット中は IIS が一時的に停止します。
- **先に脆弱性への対策を実施する**: [最新の Exchange 累積更新プログラムとセキュリティ更新プログラムが適用されている](https://learn.microsoft.com/exchange/new-features/build-numbers-and-release-dates)ことを確認してください。キーのローテーションは、該当するセキュリティ更新プログラムの適用に代わるものではありません。
- **警告を確認する**: スクリプトがサポートされていない、または安全でないキー構成が検出された場合、設定を変更せずに処理を停止します。
- **バックアップを安全に扱う**: バックアップには古いキーが含まれており、復元すると再び有効になります。不要になったらバックアップ フォルダーを削除してください。
- **更新後に `-Check` を実行する**: Exchange の CU と SU は web.config ファイルを置き換えるため、更新後に `-Check` を実行して、明示的なキーが追加されていないことを確認してください。
- **インターネットに接続できない場合**: `-SkipVersionCheck` を追加すると、スクリプトのバージョンの自動確認および更新をスキップできます。

要件、パラメーター、復旧手順、動作に関する詳細については、[スクリプトの詳細なドキュメント](https://microsoft.github.io/CSS-Exchange/Security/Reset-ExchangeAspNetKeys/)を参照してください。

### ヘルプが必要な場合

ご質問、スクリプトの実行に関するサポート、フィードバックがある場合は、**Exchange Tools Feedback** ([ExToolsFeedback@microsoft.com](mailto:ExToolsFeedback@microsoft.com)) にメールを送信してください。

お問い合わせの際は、Exchange Server のバージョン、スクリプトの出力と終了コード、問題の詳細説明を記載してください。キーの内容は送信しないでください。

