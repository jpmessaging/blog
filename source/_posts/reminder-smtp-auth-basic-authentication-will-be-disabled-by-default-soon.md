---
title: "リマインダー: SMTP AUTH の基本認証が近日中に既定で無効化されます"
date: 2026-12-17 23:04
tags:
- Exchange Online
---
※ この記事は、[Reminder: SMTP AUTH Basic Authentication Will Be Disabled by Default Soon](https://techcommunity.microsoft.com/blog/exchange/reminder-smtp-auth-basic-authentication-will-be-disabled-by-default-soon/4583078) の抄訳です。最新の情報はリンク先をご確認ください。この記事は Microsoft Copilot および GitHub Copilot を使用して抄訳版の作成が行われています。

今年の初めに、Exchange Online における SMTP AUTH の基本認証への変更について、[Exchange Online における SMTP AUTH 基本認証廃止スケジュールの更新のご案内](/blog/Updated-Exchange-Online-SMTP-AUTH-Basic-Authentication-Deprecation-Timeline/)をお知らせしました。変更の適用開始に先立ち、お客様に準備を進めていただけるよう、改めてご案内します。

変更のロールアウトは、2027 年 1 月末から始まります。すべてのテナントとトラフィックに一斉に適用するのではなく、時間をかけて徐々に適用範囲を拡大していく予定です。

#### 基本認証を使用しているかどうかを確認する

Exchange 管理センター (EAC) の SMTP AUTH クライアント送信レポートを使用して、SMTP AUTH クライアント送信に基本認証を使用しているアカウントを特定します。基本認証の利用状況をまだ確認していない場合や、メールボックスを変更の適用対象から除外するための対応を行っていない場合は、今すぐレポートを確認してください。このレポートでは、アプリケーション、デバイス、ワークフローによって基本認証で使用されているメールボックスを確認できます。これらのメールボックスは、テナントに変更が適用された際に影響を受ける可能性があります。

#### 必要な対応

可能な限り、アプリケーションとデバイスをサポートされている先進認証方式に移行することを推奨します。詳細については、[OAuth を使用した IMAP、POP、または SMTP 接続の認証](https://learn.microsoft.com/exchange/client-developer/legacy-protocols/how-to-authenticate-an-imap-pop-smtp-application-by-using-oauth)を参照してください。

### 適用除外の申請

これまでは、適用除外を申請するために Microsoft サポートへお問い合わせいただく必要がありましたが、今回、セルフサービスで申請できる機能を追加しました。引き続き基本認証を使用する必要がある場合、最大 50 個のメールボックスを適用対象から除外し、 **2027 年 3 月 31 日**まで基本認証の使用を継続できます。セルフサービス診断には、次の URL からアクセスします。

[https://aka.ms/SMTPBasicAuthDiag](https://aka.ms/SMTPBasicAuthDiag) (このリンクを開くと、Microsoft 365 管理センターが開きます)。

***診断を実行するには、グローバル管理者または Exchange 管理者の役割が必要です。***

{% asset_img image1.jpg "セルフサービス診断にアクセスするための Microsoft 365 管理センター画面" %}

診断をクリックすると、次の 2 つのオプションが表示されます。

{% asset_img image2.jpg "新しい免除のリクエストまたは現在の免除の表示を選択する診断画面" %}

**新しい除外の申請**するには、最大 10 個のメールボックス UPN またはメール アドレスをコンマで区切って入力し、**テストの実行**をクリックします。合計で最大 50 個のメールボックスについて除外申請できます。

{% asset_img image3.jpg "免除をリクエストするためのメールボックスの入力画面" %}

診断が正常に実行されると、次のメッセージが表示されます。

{% asset_img image4.jpg "免除リクエストが正常に完了したことを示すメッセージ" %}

この診断を使用して、**現在の除外状況**を確認することもできます。

{% asset_img image5.jpg "現在の免除の状態を表示する診断画面" %}

<span style="color: red;"><strong>テナントに影響が及ぶまで待たずに対応してください。</strong></span> このロールアウトは事前にお客様へ十分な期間を設けてお知らせしている、計画されたサービス変更です。この変更により、ビジネス上重要なメールを含むメールの送信が突然ブロックされた場合でも、計画されたサービス変更に伴う設計上想定された動作であるため、緊急のエスカレーションを依頼することはできません。

注: サービス側の設定によって、今回の変更の適用除外を行うことはできません。適用除外を申請するには、前述の診断ツールを使用する必要があります。`SmtpClientAuthenticationDisabled = $false` などの設定は、この変更には適用されず、メールボックスを適用対象から除外することはできません。

SMTP AUTH の使用状況の確認、必要な変更の計画、メール送信シナリオのテストが必要な管理者は、サービスへの影響を避けるため、今すぐ対応することを推奨します。
