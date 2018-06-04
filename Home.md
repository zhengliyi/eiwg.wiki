# OpenAMをOpenID Providerとして構成する

## はじめに

本章ではOpenAMを利用したOPの実装方法について述べる

OpenAMはForgeRock[ ]社が開発を行なっているアクセス管理を行なうオープンソースソフトウェアである。 シングルサインオン機能やアクセス制御機能を主に提供し、OAuth 2.0や OpenID Connectなどの各種プロトコルにも対応しているのが特徴である。

## OpenAMの導入

OpenAMの導入は、OpenAMの普及促進や情報交換を目的とした団体であるOpenAMコンソーシアムが公開している技術Tips「OpenAM インストール手順」（以降、「情報ドキュメント」と呼ぶ）に従う。

### 事前準備

まず情報ドキュメントの「4. 事前準備」までを実行する。以降、サーバーのホスト名、IP アドレスは情報ドキュメントと同じ値であるものとして説明する。

OpenAMは開発元のForgeRock社のWeb サイトより入手できる。13.0.0までのバージョンのEnterprise版の製品がサインオンしてからダウンロードできる。今回利用したのは以下のバージョンのものとなる。

+ OpenAM-13.0.0.war

OpenAM-13.0.0の幾つかのバグを修正した最新版のOpenAM-13.5.1では「Subscription Only」のため、本書では扱わない。OpenAMのバージョンによって設定コンソールの画面が変更されている場合がある。その場合は、当ドキュメントを参考に随時そのバージョンの操作画面に合わせて設定をして頂きたい。

### TomcatでのTLSの有効化

情報ドキュメントの「5. Apache Tomcat セットアップ」に従ってアプリケーションコンテナであるTomcatのセットアップを行なう。
OpenAM-13.0.0では、Tomcat 8.5以上のバージョンに搭載すると、正しく稼働しないバグがあったため、Tomcat 8.4以下のバージョンを使ってください。
OpenID Connectの実装ではTLSのサポートが必須ある。TomcatでのTLSの設定は公式ドキュメント[ ]などを参考に行なう。

### OpenAMのセットアップ

情報ドキュメントの「6. OpenAMセットアップ」に従ってOpenAMのセットアップを行なう。

ただし、今回はTLSを有効にして設定を行なうため、ブラウザからアクセスする URL は https://sso1.example.com:8443/openam/ とする。

※ OpenAM-13.0.0では、Tomcatの80か443ポートに設定したらOAuth同意画面が表示されないバグ があった。

また、ここに示す手順では、TLSで用いる証明書が自己署名証明書となるため、ブラウザによってはアクセス時にアクセスがブロックされることがある。その際は、今回の自己署名証明を受け入れるように設定が必要である。

### OpenID Providerの設定

本節では、OpenAMをOP (OpenID Provider) として動作させ、RP (Relaying Party) を登録する設定の概要を述べる。

OpenAMではOAuth 2.0の管理画面に従えば、OPの設定はほぼ自動で完了する。だが RP (Relaying Party) を登録する際はスコープ、リダイレクトURI、レスポンスタイプを設定する必要がある。

### OPのセットアップ

OpenID ConnectはOAuth 2.0上で動くため、まずOAuth 2.0プロバイダとして設定する必要がある。

ブラウザ経由でOpenAMへ管理者ユーザーでログインすると、管理コンソール上にRealmsという画面が表示される。レルムは設定と管理対象のユーザーをまとめて管理するための OpenAM上の仕組みで、初期時はTop Level Realmが用意されている。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM01.png" width="50%">

Top Level Realmのアイコンを選択すると、Realm Overviewと呼ばれるレルム操作画面が表示される。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM02.png" width="50%">

ここの「Configure OAuth Provider」のアイコンを選択すると「Configure OAuth Provider」の子画面が表示される。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM03.png" width="50%">

ここの「Configure OpenID Connect」のアイコンを選択し「Configure OpenID Connect」の画面を表示させる。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM04.png" width="50%">

ここでは、デフォルト値のままで右上の [作成] を押してよい。ここで設定が成功すれば、成功を伝えるメッセージが表示される。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM05.png" width="50%">

設定に成功すれば、OAuth 2.0の認可サーバーとしてだけでなくOpenID ConnectのOPとしても動作しており https://sso1.example.com:8443/openam/oauth2/.well-known/openid-configuration へアクセスすることで、以下のようにOPの設定情報がJSON形式で得られる。

```
{
  "response_types_supported": [
    "token id_token",
    "code token",
    "code token id_token",
    "token",
    "code id_token",
    "code",
    "id_token"
  ],
  "registration_endpoint": "https://sso1.example.com:8443/openam/oauth2/connect/register",
  "token_endpoint": "https://sso1.example.com:8443/openam/oauth2/access_token",
  "end_session_endpoint": "https://sso1.example.com:8443/openam/oauth2/connect/endSession",
  "version": "3.0",
  "userinfo_endpoint": "https://sso1.example.com:8443/openam/oauth2/userinfo",
  "subject_types_supported": [
    "public"
  ],
  "issuer": "https://sso1.example.com:8443/openam",
  "jwks_uri": "https://sso1.example.com:8443/openam/oauth2/connect/jwk_uri",
  "id_token_signing_alg_values_supported": [
    "HS256",
    "HS512",
    "RS256",
    "HS384"
  ],
  "check_session_iframe": "https://sso1.example.com:8443/openam/oauth2/connect/checkSession",
  "claims_supported": [
    "phone",
    "email",
    "address",
    "openid",
    "profile"
  ],
  "authorization_endpoint": "https://sso1.example.com:8443/openam/oauth2/authorize"
}
```

以上でOPとしての設定は終了である。続いて、このOPを利用するRPを登録する必要がある。

また、OP の設定を変更したい場合は、再度Realm Overviewの画面まで戻って左側のメニュー内のServicesを選択すれば、設定済みのOAuth 2.0プロバイダが表示され、そこから設定画面へ移動できる。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM06.png" width="50%">

### Relaying Partyの登録

次にRP (Relaying Party) の情報をOPとして設定したOpenAMに登録する。

OPは RPからの認証リクエストに含まれるスコープ、レスポンスタイプ、クライアントID、リダイレクトURI などを検証する。そのため、予めRPについてこれらの情報を登録しておく必要がある。

RPはOAuth 2.0のクライアントとして登録する。管理者でOpenAMにログインし、先程OP を作成したレルムを選択する。ここではTop Level Realmを選択している。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM07.png" width="50%">

レルムを選択するとRealm Overview画面が表示されるので、左メニューのServicesを選択する。

その後、[エージェント] タブ → [OAuth2.0 クライアント] タブの順に選択する。ここでエージェントのリストの [新規] ボタンを押して OAuth2.0 クライアントの作成画面に移動する。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM08.png" width="50%">

作成する際にはクライアントの ID とパスワードの入力が必要である。これらはトークンエンドポイントでクライアントを認証する場合に用いられる。入力が完了したら右上の [作成] ボタンを押す。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM09.png" width="50%">

作成が成功すると、エージェントのリストに今作成したエージェントが追加されているので、それを選択する。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM10.png" width="50%">
 
選択後、クライアントの設定画面で必要な設定を行なう。
 
<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM11.png" width="50%">

登録したOAuth 2.0クライアントをOpenID Connectに対応させるためにいくつかの設定を行なう必要がある。最低限設定が必要な項目は、スコープ、リダイレクトURI、レスポンスタイプの3つである。

OpenID Connectの場合、リクエスト時のスコープに “openid” が必ず指定される。RPのデフォルト設定ではスコープが未設定となっている。そのため、最低限スコープに “openid” を追加する必要がある。その他に必要なスコープ（profile など）があれば適宜追加する。スコープを登録するには新しい値に登録したいスコープを入力し [追加] ボタンを押す。追加を押すと、[現在の値] リストに入力値が追加される。これを登録する必要があるスコープの分だけ繰り返す。

<img src="https://github.com/zhengliyi/eiwg/blob/master/images/OpenAM12.png" width="50%">

また、リダイレクトURIも初期設定では未設定となっているので設定が必要である。

レスポンスタイプはデフォルトで ”code” や “id_token” などが既に登録済みである。もし、不足がある場合は適宜追記する。
必要な設定項目の入力が終了したら設定画面右上の [保存] ボタンを押す。このボタンを押すまでは各入力値は設定に反映されない。

以上で、RPの登録が終了である。

OpenAMにおけるOpenID Connectのより詳しい設定ついては、ForgeRockのドキュメントが参考になる 。

