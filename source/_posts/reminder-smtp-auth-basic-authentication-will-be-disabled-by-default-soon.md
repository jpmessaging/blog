---
title: "リマインダー: SMTP AUTH の基本認証が近日中に既定で無効化されます"
date: 2026-12-17 23:04
tags:
- Exchange Online
---
※ この記事は、[Reminder: SMTP AUTH Basic Authentication Will Be Disabled by Default Soon](https://techcommunity.microsoft.com/blog/exchange/reminder-smtp-auth-basic-authentication-will-be-disabled-by-default-soon/4583078) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

今年の初めに、Exchange Online における SMTP AUTH の基本認証への変更について、[Exchange Online における SMTP AUTH 基本認証廃止スケジュールの更新のご案内](/blog/Updated-Exchange-Online-SMTP-AUTH-Basic-Authentication-Deprecation-Timeline/)をお知らせしました。強制の適用が始まる前に利用者が準備できるよう、このリマインダーを共有します。

変更のロールアウトは、2027 年 1 月末から始まります。これは、すべてのテナントとトラフィックに一度に適用される変更ではなく、ゆっくりと段階的に進行するロールアウトです。

#### 基本認証を使用しているかどうかを確認する

Exchange 管理センター (EAC) の SMTP AUTH クライアント送信レポートを使用して、SMTP AUTH クライアント送信に基本認証を使用しているアカウントを特定します。まだ監査を実行して利用状況を確認し、メールボックスに対するアクションを取っていない場合は、今すぐレポートを確認してください。このレポートでは、ロールアウトがテナントに到達したときに影響を受けるアプリケーション、デバイス、ワークフローで使用されている基本認証のメールボックスが表示されます。

#### 必要な対応

可能な限り、アプリケーションとデバイスをサポートされている最新の認証方式に移行することを推奨します。詳細については、[OAuth を使用した IMAP、POP、または SMTP 接続の認証](https://learn.microsoft.com/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)を参照してください。

### 免除のリクエスト

これまでは、免除をリクエストするために Microsoft サポートに連絡する必要がありましたが、残りの利用者向けに、最大 50 個のメールボックスについて基本認証を **2027 年 3 月 31 日**まで継続して使用できるセルフサービス オプションを追加しました。セルフサービス診断には、次の URL からアクセスします。

[https://aka.ms/SMTPBasicAuthDiag](https://aka.ms/SMTPBasicAuthDiag) (Microsoft 365 管理センターが開きます)。

***診断を実行するには、グローバル管理者または Exchange 管理者の役割が必要です。***

{% asset_img image1.jpg "セルフサービス診断にアクセスするための Microsoft 365 管理センター画面" %}

診断をクリックすると、次の 2 つのオプションが表示されます。

{% asset_img image2.jpg "新しい免除のリクエストまたは現在の免除の表示を選択する診断画面" %}

**新しい免除をリクエスト**するには、最大 10 個のメールボックス UPN またはメール アドレスをコンマで区切って入力し、**テストの実行**をクリックします。合計で最大 50 個のメールボックスについて免除をリクエストできます。

{% asset_img image3.jpg "免除をリクエストするためのメールボックスの入力画面" %}

診断を正常に実行すると、次のメッセージが表示されます。

{% asset_img image4.jpg "免除リクエストが正常に完了したことを示すメッセージ" %}

この診断を使用して、**現在の免除**を表示することもできます。

{% asset_img image5.jpg "現在の免除の状態を表示する診断画面" %}

**テナントに影響が及ぶまで待機しないでください。** このロールアウトは計画済みのサービス変更であり、利用者に十分な警告を行っています。突然メール フローがブロックされるユーザー (業務上重要なメッセージを含む) は、これは計画済みのサービス変更であり、ブロックされるメッセージは設計上の動作であるため、緊急エスカレーションを行うことはできません。

注: サービスでこの免除を付与する設定はありません。上記の診断を使用する必要があります。`SmtpClientAuthenticationDisabled = $false` などの設定は、この変更には適用されず、メールボックスが免除されることはありません。

SMTP AUTH の使用状況の確認、必要な変更の計画、メール送信シナリオのテストが必要な管理者は、サービスへの影響を避けるため、今すぐ対応することを推奨します。

Microsoft 365 Messaging Team
