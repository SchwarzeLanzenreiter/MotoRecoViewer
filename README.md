# MotoRecoViewer

MotoReco で記録した CAN ログ（.dat）を表示する Windows アプリです。

## 動作環境
- Windows 10 / 11（64bit）
- .NET Framework 4.8

## 使い方
1. zip を展開し、`MotoRecoViewer.exe` を起動します（インストール不要）。
2. File → Open で .dat ファイルを開きます。
3. Option → Ch Setting の Load で、デコード定義ファイル（.ddf）を読み込みます。BMW R1200GS / GSA（水冷）のログには、同梱の `samples\BMW.ddf` を使えます。

地図に Google Map を使う場合は、Option → Map Setting で各自の Google Maps API キーを入力してください（任意。未入力の場合は Bing Map を表示します）。

## 地図について / About maps

**日本語**

- 地図は GMap.NET を通して、各地図サービスのタイルをインターネットから読み込んで表示しています。
- 起動時、Google Maps API キーが未入力なら Bing Map を、入力済みなら Google Map を表示します。地図上の右クリックメニューで Bing Map / Google Map / OpenCycleMap / OpenStreetMap / WikiMapia に切り替えられます。
- これらの地図サービスにはそれぞれ利用規約があります（出典表示、API キーの要否、大量アクセスの禁止など）。規約を守って使うのは利用者の責任です。GMap.NET のライセンスにも、地図サービスの利用規約に反するおそれがあるとの注意書きがあります（THIRD-PARTY-NOTICES.txt を参照）。
- サービス側の変更により、一部の地図が表示されなくなったり、API キーが必要になったりすることがあります。
- 地図が表示されなくても、ログの読み込み・デコード・グラフ表示は使えます。

**English**

- Maps are shown through GMap.NET, which loads tiles of each map service from the internet.
- At startup the viewer shows Bing Maps if no Google Maps API key is set, and Google Maps if one is set. The right-click menu on the map switches between Bing Map, Google Map, OpenCycleMap, OpenStreetMap and WikiMapia.
- Each of these map services has its own terms of use (attribution, API key requirements, no heavy use, etc.). Complying with them is the user's responsibility. The GMap.NET license also warns that accessing map providers may violate their terms of service (see THIRD-PARTY-NOTICES.txt).
- Changes on the service side may stop some maps from working or make an API key necessary.
- Loading logs, decoding and the graphs work without any map.

## ライセンス
MIT License（LICENSE を参照）。同梱している第三者コンポーネントのライセンスは THIRD-PARTY-NOTICES.txt、変更履歴は docs/change-history.md にあります。

---

## English
MotoRecoViewer is a Windows app for viewing CAN logs (.dat) recorded by MotoReco.

- Requirements: Windows 10/11 (64-bit), .NET Framework 4.8
- Usage: unzip and run `MotoRecoViewer.exe` (no installation). Open a .dat file with File → Open, then load a decode definition file (.ddf) with Option → Ch Setting → Load. For BMW R1200GS/GSA (water-cooled, LC) logs, use the bundled `samples\BMW.ddf`.
- A Google Maps API key is optional; enter your own key in Option → Map Setting to use Google Map (Bing Map is shown otherwise). See "About maps" above.
- License: MIT (see LICENSE). Third-party licenses: THIRD-PARTY-NOTICES.txt. Change history: docs/change-history.md.
