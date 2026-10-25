---
layout: default
title: プライバシーポリシー
description: "タビカケのプライバシーポリシー。記録データの保存場所、アカウント、共有機能で扱う情報について。"
---

# タビカケ プライバシーポリシー / Privacy Policy

最終更新日: 2026年10月25日

## 日本語

タビカケ（以下「本アプリ」）は、ユーザーのプライバシーを尊重します。本ポリシーでは、本アプリにおける情報の取り扱いを説明します。

### 1. データの保存場所
本アプリで記録されたデータ（支出金額、写真、場所、メモ、ジャンル、旅、アルバム、天気）は、原則として**お使いの端末内にのみ保存**されます。共有機能（第3項）を利用する場合に限り、共有対象のデータがサーバーに保存されます。

### 2. アカウント
アカウントを作成しなくても、記録・地図・アルバムなど本アプリの基本機能は利用できます。友達との共有機能を利用する場合、以下のいずれかの方法でアカウントを作成できます。

- **メールアドレスとパスワード**（登録時に確認メールをお送りします。送信元は `noreply@tabikake.app` です）
- **Apple アカウント**（iPhone のみ。この場合、認証基盤である Supabase を通じて、メールアドレス等の基本的なアカウント情報を受け取ります。Apple の「メールを非公開」を選んだ場合は中継アドレスが登録されます）

以前に名前と@IDだけで作成したアカウントは引き続き利用できます。機種変更に備えてメールアドレスの追加をおすすめしています。

取得した情報は、ログイン・アカウントの識別・機種変更時の引き継ぎのためにのみ使用します。認証情報は Supabase（Supabase Inc.）で管理されます。

### 3. 共有機能（フォロー・投稿・みんなとの旅。いずれも任意の機能）
友達との共有機能を利用する場合に限り、以下の情報が当方のサーバーに保存されます:

- 表示名・@ID・任意のアイコン画像
- 「みんなに共有」をONにした記録（店名/場所・ジャンル名・ひとこと・日時・位置座標・任意で金額）
- みんなとの旅（共有家計簿）に追加した記録と精算情報
- 共有した旅のスナップショット（タイトル・期間・スポット・任意で金額）
- 一緒にいた人のメンション、コメント、いいね等のリアクション
- 共有をONにした記録・旅に添付された写真（縮小版）。写真は非公開ストレージ（Cloudflare R2）に保存され、有効期限付きの署名URLを通じて、閲覧権限のある相手のみが閲覧できます

すべてのアカウントは**非公開**であり、投稿はあなたが承認したフォロワーだけが閲覧できます。記録・金額・写真の共有はいずれも**記録ごとに手動で選択したときだけ**行われます。これらの情報は、承認した相手との表示・集計のみに使用され、第三者への提供・広告目的の利用は一切ありません。共有した内容は作成者がいつでも削除でき、アカウント削除時には対応するデータもサーバーから削除されます。完全削除のご希望は下記連絡先までお問い合わせください。

### 4. 安全のための機能
ユーザーのブロック・通報機能を提供しています。通報内容（通報理由・対象）は、不正利用の防止とコミュニティの安全のためにサーバーに保存されます。

### 5. プッシュ通知（任意）
フォロー申請や旅の更新をお知らせするため、通知を許可した場合に限り、端末の通知用トークン（Expo Push Token。氏名等を含まない、通知配信のためだけの識別子）がサーバーに保存されます。通知の配信には Expo（650 Industries, Inc.）のプッシュ通知サービスを使い、iPhone では Apple Push Notification service、Android では Google の Firebase Cloud Messaging（FCM）を通じて届けます。そのため、端末の通知用の識別子と通知の本文がこれらのサービスを経由します。通知はOSの設定からいつでもオフにできます。

### 6. 位置情報
本アプリは、記録した場所の店名を提案するため、および地図上での現在地表示のために位置情報を使用します。この際、現在地の座標が地図データサービス（Google Places API、OpenStreetMap Nominatim / Overpass API）および天気情報サービス（Open-Meteo）に送信されますが、これは店名・地名・天気の取得のみを目的とした一時的な通信であり、ユーザーを識別する情報は含まれません。Android 版では地図の表示に Google マップ（Google Maps SDK for Android）を使用し、地図の表示のために端末の情報や表示している地域などが Google に送信されます（iPhone 版は Apple のマップを使用します）。位置情報の利用は端末の設定からいつでも無効にできます。バックグラウンドで位置情報を取得することはありません。

### 7. 写真
写真ライブラリおよびカメラへのアクセスは、記録に写真を添付する目的、およびQRコードの読み取りのためにのみ使用されます。写真は原則として端末内にのみ保存され、あなたが共有をONにした場合に限り、縮小版が第3項のとおりサーバーに保存されます。

### 8. 広告
本アプリは、Google AdMob によるバナー広告を表示する場合があります。広告は**パーソナライズされていない広告**のみを配信しており、iPhone ではトラッキングの許可（ATT）を求めることはありません。Android 版は広告 ID（Android 広告 ID）を使用しない設定にしています。AdMob は広告の配信・効果測定・不正防止のために、端末情報（デバイスの種類、IP アドレスから推定するおおよその位置、アプリごとの識別子、広告の表示・タップに関する情報）を使用する場合があります。詳細は [Google のプライバシーポリシー](https://policies.google.com/privacy) をご覧ください。

### 9. 不正利用対策
アカウント作成時のボット対策として、Cloudflare Turnstile による確認を行う場合があります。この際、Cloudflare が判定のために技術情報（IPアドレス等）を処理します。

### 9.5 フィードバック送信（任意）
アプリ内の「不具合・要望を送る」を利用した場合、入力内容・添付した画像・アプリのバージョン・OS の種類とバージョン・ユーザーID（登録済みの場合）が当方のサーバーに保存され、開発者へメールで通知されます。これらは不具合の再現と改善のためにのみ使用します。「返信をもらう」を選んだ場合に限り、登録メールアドレスへ返信することがあります。

### 9.6 アプリの更新
本アプリは、起動時に Expo（650 Industries, Inc.）の配信サーバーに更新の有無を問い合わせます。この際に送信されるのは、アプリのバージョン・プラットフォームなど更新の判定に必要な情報と、インストールごとにランダムに作られる識別子だけで、記録の内容やアカウントの情報は含まれません。

### 10. 分析・トラッキング
本アプリは、上記に記載したもの以外のアクセス解析・行動トラッキングを行いません。

### 11. データの削除
アプリをアンインストールすると、端末内のデータは削除されます。アカウントとサーバー上のデータは、アプリの「設定」→「アカウントを削除」からいつでも削除できます。アプリを使わずに削除を申し込む方法、削除されるもの・残るものは [アカウントの削除](/account-deletion) のページをご覧ください。

### 12. お問い合わせ
本ポリシーに関するご質問は、下記までお願いします。

📧 tomjoepatience@gmail.com

### 13. 変更
本ポリシーは、機能追加等に応じて変更されることがあります。重要な変更がある場合は、アプリ内でお知らせします。

---

## English

Tabikake ("the App") respects your privacy.

- **Local first**: Your records (amounts, photos, places, memos, genres, trips, weather) are stored on your device. Data is uploaded to our server only when you explicitly use sharing features.
- **Accounts**: You can create an account with email/password (a confirmation email is sent from noreply@tabikake.app) or via Apple sign-in (basic account info is received through our auth provider, Supabase). Accounts created earlier with only a display name and handle keep working.
- **Sharing**: All accounts are private; only approved followers can see your shared posts. Shared records (place, genre, note, optional amount), shared trips, mentions, comments, reactions, and reduced-size photos are stored on our server (photos in private Cloudflare R2 storage, accessible only via expiring signed URLs). We never sell data or use it for advertising profiles.
- **Safety**: Block and report features are provided; report details are stored to keep the community safe.
- **Push notifications** (optional): Only an anonymous Expo Push Token is stored. Notifications are delivered through Expo's push service and, on Android, Google Firebase Cloud Messaging (on iPhone, Apple Push Notification service).
- **Location**: Coordinates are sent transiently to map services (Google Places, OSM Nominatim/Overpass) and the weather service (Open-Meteo) solely to suggest place names and fetch weather. No identifying information is included. On Android, maps are displayed with Google Maps (Maps SDK for Android). Location is never collected in the background.
- **Ads**: The App may show Google AdMob banner ads. Only non-personalized ads are served; the App does not request App Tracking Transparency on iPhone, and the Android app does not use the Android advertising ID. AdMob may use device information (device type, approximate location derived from IP address, app-scoped identifiers, ad impressions and clicks) to serve and measure ads and prevent fraud.
- **App updates**: When the App checks for updates, it sends technical information (app version, platform, and a random per-install identifier) to Expo's update server. No records or account information are included.
- **Anti-abuse**: Cloudflare Turnstile may be used at sign-up.
- **Feedback** (optional): When you use "Send feedback" in the App, your message, attached images, app version, OS type/version, and user ID (if registered) are stored and emailed to the developer solely to reproduce and fix issues. We reply to your registered email only if you opt in.
- **No other tracking**: The App performs no other analytics or tracking.
- **Deletion**: Uninstalling removes on-device data. You can delete your account and server-side data at any time in the App (Settings → Delete account). To request deletion without the App, and for what is deleted and kept, see [Account deletion](/account-deletion).

Contact: tomjoepatience@gmail.com
