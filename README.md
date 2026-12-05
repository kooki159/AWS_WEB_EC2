# AWS WEB環境構築(EC2)
## １．概要
* AWS EC2でWEB環境を構築する
* 基本的にマルチAZで冗長化するがコストパフォーマンスのよい設計にしたいと考えているため以下構成を目指す
  * 1つのAZが落ちても最低限WEBサービスが稼働できるような構成にする
    * コストを抑えるためCloudWatchやSystemsManagerなどのWEBサービスに直接関係しないAWSサービスは冗長化しない
  * EC2がインターネット経由でCloudWatchやSystemsManagerなどのAWSサービスへ通信をするような構成は避ける
    * インターネットへのアウトバウンドデータ転送料金を抑えるため
  * なるべくAZ間の通信が発生しないような構成を目指す
    * AZ間データ転送料金を抑えるため
* 暗号化通信、WAF、直接S3への接続拒否、直接ALBへの接続拒否、RDSの認証情報管理サービス利用、その他各AWSサービスで最低限の権限を与えるようなセキュリティ設計を目指す

## ２．構成図
![構成図](https://github.com/kooki159/AWS_WEB_EC2/blob/main/draw.io/AWS_WEB.drawio.svg)

### ２－１．構成図 説明
* [１．概要](https://github.com/kooki159/AWS_WEB_EC2/blob/main/README.md#%EF%BC%91%E6%A6%82%E8%A6%81)にも記載したコストパフォーマンスのよい設計にするため以下構成を実施
  * WEBサービス稼働に最低限必要な以下AWSサービスは冗長化
    * ALB
    * EC2
    * RDS
    * SecretsManager VPC Endpoint
  * WEBサービス稼働に必要ない以下AWSサービスは非冗長化
    * NAT GW ソフトアップデート用
    * CloudWatch VPC Endpoint
    * SystemsManager VPC Endpoint
  * EC2がインターネット経由で各AWSサービスとの通信を避けるためVPCエンドポイントからの通信を行えるように設定
  * なるべくAZ間の通信が発生しないようにターゲットグループにてクロスゾーン負荷分散をオフにしてALB～EC2間の通信をAZ内に抑える
* [１．概要](https://github.com/kooki159/AWS_WEB_EC2/blob/main/README.md#%EF%BC%91%E6%A6%82%E8%A6%81)にも記載したセキュリティ設計を目指すために以下構成を実施
  * 暗号化通信、WAFを導入するためにCloudFrontへ以下サービスを設定
    * CertificateManager
    * AWS WAF
  * 直接S3への接続拒否をするためにCloudFrontやS3 GW Endpointからの通信しか許可しない設定を行う
  * 直接ALBへの接続拒否をするためにCloudFrontからプライベートサブネットのALBへの通信しか許可しない設定を行う
  * RDSの認証情報管理サービス利用するためにSecretsManagerを利用する
  * その他各AWSサービスでIAMポリシー、セキュリティグループ、リソースポリシーを使って最低限の権限を与えるようにする

## ３．各サービスの詳細パラメータと構築手順
* 構成図にも書かれている通り東京リージョンで作成する
![東京リージョン選択画像](README_Image/tokyo_region.png)

### ３－１．S3
* マネジメントコンソールからS3サービスを開き以下画像の赤枠のボタンを選択しS3バケット作成を行う
![バケット作成画像1](README_Image/S3/Bucket_Create1.png)

#### ３－１－１．S3 Sorryページ用バケット
* 一般的な設定
  * バケットタイプ：`汎用`
  * バケット名前空間：`グローバル名前空間`
  * バケット名：`s3-sorry-page-kooki159`
  * 既存のバケットから設定をコピー - オプション：`設定しない`
* オブジェクト所有者
  * オブジェクト所有者：`ACL 無効 (推奨)`
* このバケットのブロックパブリックアクセス設定
  * パブリックアクセスをすべて ブロック：`有効化`
* バケットのバージョニング
  * バケットのバージョニング：`無効にする`
* タグ - オプション
  * `設定しない`
* デフォルトの暗号化
  * 暗号化タイプ：`Amazon S3 マネージドキーを使用したサーバー側の暗号化 (SSE-S3)`
  * バケットキー：`有効にする`
* 詳細設定
  * `初期設定のまま`
* 以下参考画像
![バケット作成画像2](README_Image/S3/Bucket_Create2.png)
* 以下画像の赤枠のボタンを選択し作成したS3バケットへSorryページをアップロードする
![バケット作成画像3](README_Image/S3/Bucket_Create3.png)
* アップロードファイル：[index.php](S3/Sorry_Page_Bucket/index.php)
* プロパティ
  * メタデータ - オプション(`メタデータの追加`を選択)
    * タイプ：`システム定義`、キー：`Chache-Control`、値：`max-age=30`
    * タイプ：`システム定義`、キー：`Content-Type`、値：`text/html`
* 以下参考画像
![バケット作成画像4](README_Image/S3/Bucket_Create4.png)

#### ３－１－２．S3 画像用バケット
* 一般的な設定
  * バケットタイプ：`汎用`
  * バケット名前空間：`グローバル名前空間`
  * バケット名：`s3-image-kooki159` 
  * 既存のバケットから設定をコピー - オプション：`設定しない`
* オブジェクト所有者
  * オブジェクト所有者：`ACL 無効 (推奨)`
* このバケットのブロックパブリックアクセス設定
  * パブリックアクセスをすべて ブロック：`有効化`
* バケットのバージョニング
  * バケットのバージョニング：`無効にする`
* タグ - オプション
  * `設定しない`
* デフォルトの暗号化
  * 暗号化タイプ：`Amazon S3 マネージドキーを使用したサーバー側の暗号化 (SSE-S3)`
  * バケットキー：`有効にする`
* 詳細設定
  * `初期設定のまま`
* 以下参考画像
![バケット作成画像5](README_Image/S3/Bucket_Create5.png)
* 以下画像の赤枠のボタンを選択し作成したS3バケットへWEBサーバへ表示させる画像をアップロードする
![バケット作成画像6](README_Image/S3/Bucket_Create6.png)
* アップロードファイル：[imageフォルダ](S3/Image_Bucket)
* 以下参考画像
![バケット作成画像7](README_Image/S3/Bucket_Create7.png)

#### ３－１－３．S3 CloudWatch ログ保管用バケット
* 一般的な設定
  * バケットタイプ：`汎用`
  * バケット名前空間：`グローバル名前空間`
  * バケット名：`s3-cloudwatch-log-kooki159`
  * 既存のバケットから設定をコピー - オプション：`設定しない`
* オブジェクト所有者
  * オブジェクト所有者：`ACL 無効 (推奨)`
* このバケットのブロックパブリックアクセス設定
  * パブリックアクセスをすべて ブロック：`有効化`
* バケットのバージョニング
  * バケットのバージョニング：`無効にする`
* タグ - オプション
  * `設定しない`
* デフォルトの暗号化
  * 暗号化タイプ：`Amazon S3 マネージドキーを使用したサーバー側の暗号化 (SSE-S3)`
  * バケットキー：`有効にする`
* 詳細設定
  * `初期設定のまま`
* 以下参考画像
![バケット作成画像8](README_Image/S3/Bucket_Create8.png)
* 以下画像の赤枠のボタンを選択し作成したS3バケットのライフサイクルルールを作成する
![バケット作成画像9](README_Image/S3/Bucket_Create9.png)
* ライフサイクルルールの設定
  * ライフサイクルルール名：`s3-cloudwatch-log-kooki159-lifecycle-rule`
  * ルールスコープを選択：`バケット内のすべてのオブジェクトに適用`
    * このルールがバケット内のすべてのオブジェクトに適用されることを了承します。：`有効化`
* ライフサイクルルールのアクション
  * オブジェクトの現行バージョンを有効期限切れにする：`有効化`
* オブジェクトの現行バージョンの有効期限が切れる
  * オブジェクト作成後の日数：`3`
* 以下参考画像
![バケット作成画像10](README_Image/S3/Bucket_Create10.png)


### ３－２．VPC
#### ３－２－１．VPC作成
* マネジメントコンソールからVPCサービスを開き以下画像の赤枠のボタンを選択しVPC作成を行う
![VPC作成画像1](README_Image/VPC/VPC_Create1.png)
* VPC の設定
  * 作成するリソース：`VPC のみ`
  * 名前タグ - オプション：`AWS-WEB-EC2-VPC`
  * IPv4 CIDR ブロック：`IPv4 CIDR の手動入力`
  * IPv4 CIDR：`10.0.0.0/16`
  * IPv6 CIDR ブロック：`IPv6 CIDR ブロックなし`
  * テナンシー：`デフォルト`
  * VPC 暗号化コントロール ($)：`なし`
* タグ
  * `初期設定のまま`
* 以下参考画像 
![VPC作成画像2](README_Image/VPC/VPC_Create2.png)
* 以下画像の赤枠のボタンを選択し作成したVPCの設定を変更する
![VPC作成画像3](README_Image/VPC/VPC_Create3.png)
* DNS 設定
   * DNS 解決を有効化：`有効化`
   * DNS ホスト名を有効化：`有効化`
* 以下参考画像
![VPC作成画像4](README_Image/VPC/VPC_Create4.png)

   
#### ３－２－２．サブネット作成
* マネジメントコンソールからVPCサービスのサブネットを開き以下画像の赤枠のボタンを選択しサブネット作成を行う
![Subnet作成画像1](README_Image/VPC/Subnet_Create1.png)
* VPC
  * VPC ID：`AWS-WEB-EC2-VPC`
* サブネットの設定(サブネット 2 、3は`新しいサブネットを追加`を選択)
  * サブネット 1
    * サブネット名：`AWS-WEB-EC2-Public-Subnet-1c`
    * アベイラビリティゾーン：`ap-northeast-1c`
    * IPv4 VPC CIDR ブロック：`10.0.0.0/16`
    * サブネット Cidrブロック：`10.0.1.0/24`
    * タグ - オプション：`初期設定のまま`
  * サブネット 2
    * サブネット名：`AWS-WEB-EC2-Private-Subnet-1a`
    * アベイラビリティゾーン：`ap-northeast-1a`
    * IPv4 VPC CIDR ブロック：`10.0.0.0/16`
    * サブネット Cidrブロック：`10.0.2.0/24`
    * タグ - オプション：`初期設定のまま`
  * サブネット 3
    * サブネット名：`AWS-WEB-EC2-Private-Subnet-1c`
    * アベイラビリティゾーン：`ap-northeast-1c`
    * IPv4 VPC CIDR ブロック：`10.0.0.0/16`
    * サブネット Cidrブロック：`10.0.3.0/24`
    * タグ - オプション：`初期設定のまま`
* 以下参考画像
![Subnet作成画像2](README_Image/VPC/Subnet_Create2.png)

#### ３－２－３．インターネットゲートウェイ作成
* マネジメントコンソールからVPCサービスのインターネットゲートウェイを開き以下画像の赤枠のボタンを選択しインターネットゲートウェイ作成を行う
![InternetGateway作成画像1](README_Image/VPC/IntenetGateway_Create1.png)
* インターネットゲートウェイの設定
  * 名前タグ：`AWS-WEB-EC2-Internet-Gateway`
* タグ - オプション
  * `初期設定のまま`
* 以下参考画像
![InternetGateway作成画像2](README_Image/VPC/IntenetGateway_Create2.png)
* 以下画像の赤枠のボタンを選択し作成したインターネットゲートウェイのVPCアタッチを行う
![InternetGateway作成画像3](README_Image/VPC/IntenetGateway_Create3.png)
* VPC
  * 使用可能な VPC：`AWS-WEB-EC2-VPC`
* 以下参考画像
![InternetGateway作成画像4](README_Image/VPC/IntenetGateway_Create4.png)

#### ３－２－４．NATゲートウェイ作成
* マネジメントコンソールからVPCサービスのNAT ゲートウェイを開き以下画像の赤枠のボタンを選択しNATゲートウェイ作成を行う
![NATGateway作成画像1](README_Image/VPC/NATGateway_Create1.png)
* NAT ゲートウェイの設定
  * 名前 - オプション：`AWS-WEB-EC2-NAT-Gateway`
  * アベイラビリティーモード：`ゾーナル`
  * サブネット：`AWS-WEB-EC2-Public-Subnet-1c`
  * 接続タイプ：`パブリック`
  * Elastic IP 割り当て ID：`Elastic IP を割り当て`を選択
  * 追加設定：`設定しない`
* タグ
  * `初期設定のまま`
* 以下参考画像
![NATGateway作成画像2](README_Image/VPC/NATGateway_Create2.png)

#### ３－２－５．セキュリティグループ作成
* マネジメントコンソールからVPCサービスのセキュリティグループを開き以下画像の赤枠のボタンを選択しセキュリティグループ作成を行う
![SecurityGroup作成画像1](README_Image/VPC/SecurityGroup_Create1.png)
* ALB用セキュリティグループ
  * 基本的な詳細
    * セキュリティグループ名：`AWS-WEB-EC2-ALB-Security-Group`
    * 説明：`AWS-WEB-EC2-ALB-Security-Group`
    * VPC：`AWS-WEB-EC2-VPC`
  * インバウンドルール
    * `設定しない`(のちの工程で作業を実施)
  * アウトバウンドルール
    * `初期設定のまま`
  * タグ - オプション
    * `設定しない`
  * 以下参考画像
  ![SecurityGroup作成画像2](README_Image/VPC/SecurityGroup_Create2.png)
* EC2用セキュリティグループ
  * 基本的な詳細
    * セキュリティグループ名：`AWS-WEB-EC2-EC2-Security-Group`
    * 説明：`AWS-WEB-EC2-EC2-Security-Group`
    * VPC：`AWS-WEB-EC2-VPC`
  * インバウンドルール(`ルールを追加`を選択)
    * タイプ：`HTTP`
    * ソース：`カスタム`、`AWS-WEB-EC2-ALB-Security-Group`
    * 説明 - オプション：`設定しない`
  * アウトバウンドルール
    * `初期設定のまま`
  * タグ - オプション
    * `設定しない`
  * 以下参考画像
  ![SecurityGroup作成画像3](README_Image/VPC/SecurityGroup_Create3.png)
* RDS用セキュリティグループ
  * 基本的な詳細
    * セキュリティグループ名：`AWS-WEB-EC2-RDS-Security-Group`
    * 説明：`AWS-WEB-EC2-RDS-Security-Group`
    * VPC：`AWS-WEB-EC2-VPC`
  * インバウンドルール(`ルールを追加`を選択)
    * タイプ：`MYSQL/Aurora`
    * ソース：`カスタム`、`AWS-WEB-EC2-EC2-Security-Group`
    * 説明 - オプション：`設定しない`
  * アウトバウンドルール
    * `初期設定のまま`
  * タグ - オプション
    * `設定しない`
  * 以下参考画像
  ![SecurityGroup作成画像4](README_Image/VPC/SecurityGroup_Create4.png)
* VPCエンドポイント用セキュリティグループ
  * 基本的な詳細
    * セキュリティグループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
    * 説明：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
    * VPC：`AWS-WEB-EC2-VPC`
  * インバウンドルール(`ルールを追加`を選択)
    * タイプ：`HTTPS`
    * ソース：`カスタム`、`10.0.0.0/16`
    * 説明 - オプション：`設定しない`
  * アウトバウンドルール
    * `削除`を選択
  * タグ - オプション
    * `設定しない`
  * 以下参考画像
  ![SecurityGroup作成画像5](README_Image/VPC/SecurityGroup_Create5.png)

#### ３－２－６．ルートテーブル作成
* マネジメントコンソールからVPCサービスのルートテーブルを開き以下画像の赤枠のボタンを選択しルートテーブル作成を行う
![RouteTable作成画像1](README_Image/VPC/RouteTable_Create1.png)
* パブリックサブネット用ルートテーブル
  * ルートテーブル設定
    * 名前 - オプション：`AWS-WEB-EC2-Public-Subnet-Route-Table`
    * VPC：`AWS-WEB-EC2-VPC`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![RouteTable作成画像2](README_Image/VPC/RouteTable_Create2.png)
  * 以下画像の赤枠のボタンを選択し作成したルートテーブルのルートを編集する  
  ![RouteTable作成画像3](README_Image/VPC/RouteTable_Create3.png)
  * ルート 1
    * `初期設定のまま`
  * ルート 2(`ルートを追加`を選択)
    * 送信先：`0.0.0.0/0`
    * ターゲット：`インターネットゲートウェイ`、`AWS-WEB-EC2-Internet-Gateway`
  * 以下参考画像
  ![RouteTable作成画像4](README_Image/VPC/RouteTable_Create4.png)
  * 以下画像の赤枠のボタンを選択し作成したルートテーブルのサブネットの関連付けを行う 
  ![RouteTable作成画像5](README_Image/VPC/RouteTable_Create5.png)
  * 利用可能なサブネット
    * 名前：`AWS-WEB-EC2-Public-Subnet-1c`
  * 以下参考画像
  ![RouteTable作成画像6](README_Image/VPC/RouteTable_Create6.png) 
* プライベートサブネット用ルートテーブル
  * ルートテーブル設定
    * 名前 - オプション：`AWS-WEB-EC2-Private-Subnet-Route-Table`
    * VPC：`AWS-WEB-EC2-VPC`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![RouteTable作成画像7](README_Image/VPC/RouteTable_Create7.png)
  * 以下画像の赤枠のボタンを選択し作成したルートテーブルのルートを編集する  
  ![RouteTable作成画像8](README_Image/VPC/RouteTable_Create8.png)
  * ルート 1
    * `初期設定のまま`
  * ルート 2(`ルートを追加`を選択)
    * 送信先：`0.0.0.0/0`
    * ターゲット：`NAT ゲートウェイ`、`AWS-WEB-EC2-NAT-Gateway`
  * 以下参考画像
  ![RouteTable作成画像9](README_Image/VPC/RouteTable_Create9.png)
  * 以下画像の赤枠のボタンを選択し作成したルートテーブルのサブネットの関連付けを行う 
  ![RouteTable作成画像10](README_Image/VPC/RouteTable_Create10.png)
  * 利用可能なサブネット
    * 名前：`AWS-WEB-EC2-Private-Subnet-1a`、`AWS-WEB-EC2-Private-Subnet-1c`
  * 以下参考画像
  ![RouteTable作成画像11](README_Image/VPC/RouteTable_Create11.png) 

#### ３－２－７．VPCエンドポイント作成
* マネジメントコンソールからVPCサービスのエンドポイントを開き以下画像の赤枠のボタンを選択しVPCエンドポイント作成を行う
![VPCEndpoint作成画像1](README_Image/VPC/VPCEndpoint_Create1.png)
* SystemsManager用VPCエンドポイント(SSM インターフェース型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-SSM-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.ssm`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定
      * プライベート DNS 名
        * プライベート DNS 名を有効化：`有効化`
  * サブネット
    * アベイラビリティーゾーン：`ap-northeast-1c`
    * サブネット ID：`AWS-WEB-EC2-Private-Subnet-1c`
  * セキュリティグループ
    * グループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像2](README_Image/VPC/VPCEndpoint_Create2.png)
* SystemsManager用VPCエンドポイント(SSMMessages インターフェース型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-SSMMessages-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.ssmmessages`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定
      * プライベート DNS 名
        * プライベート DNS 名を有効化：`有効化`
  * サブネット
    * アベイラビリティーゾーン：`ap-northeast-1c`
    * サブネット ID：`AWS-WEB-EC2-Private-Subnet-1c`
  * セキュリティグループ
    * グループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像3](README_Image/VPC/VPCEndpoint_Create3.png)  
* CloudWatch用VPCエンドポイント(EC2 インターフェース型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-CloudWatch-EC2-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.ec2`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定
      * プライベート DNS 名
        * プライベート DNS 名を有効化：`有効化`
  * サブネット
    * アベイラビリティーゾーン：`ap-northeast-1c`
    * サブネット ID：`AWS-WEB-EC2-Private-Subnet-1c`
  * セキュリティグループ
    * グループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像4](README_Image/VPC/VPCEndpoint_Create4.png)  
* CloudWatch用VPCエンドポイント(Monitoring インターフェース型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-CloudWatch-Monitoring-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.monitoring`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定
      * プライベート DNS 名
        * プライベート DNS 名を有効化：`有効化`
  * サブネット
    * アベイラビリティーゾーン：`ap-northeast-1c`
    * サブネット ID：`AWS-WEB-EC2-Private-Subnet-1c`
  * セキュリティグループ
    * グループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像5](README_Image/VPC/VPCEndpoint_Create5.png)
* CloudWatch用VPCエンドポイント(Logs インターフェース型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-CloudWatch-Logs-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.logs`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定
      * プライベート DNS 名
        * プライベート DNS 名を有効化：`有効化`
  * サブネット
    * アベイラビリティーゾーン：`ap-northeast-1c`
    * サブネット ID：`AWS-WEB-EC2-Private-Subnet-1c`
  * セキュリティグループ
    * グループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像6](README_Image/VPC/VPCEndpoint_Create6.png)
* SecretsManager用VPCエンドポイント(SecretsManager インターフェース型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-SecretsManager-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.secretsmanager`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定
      * プライベート DNS 名
        * プライベート DNS 名を有効化：`有効化`
  * サブネット
    * アベイラビリティーゾーン：`ap-northeast-1a`、`ap-northeast-1c`
    * サブネット ID：`AWS-WEB-EC2-Private-Subnet-1a`、`AWS-WEB-EC2-Private-Subnet-1c`
  * セキュリティグループ
    * グループ名：`AWS-WEB-EC2-VPC-Endpoint-Security-Group`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像7](README_Image/VPC/VPCEndpoint_Create7.png)
* S3用VPCエンドポイント(S3 ゲートウェイ型)
  * エンドポイントの設定
    * 名前タグ - オプション：`AWS-WEB-EC2-S3-VPC-Endpoint`
    * タイプ：`AWS のサービス`
  * サービスリージョン
    * クロスリージョンエンドポイントを有効にする：`無効化`
  * サービス
    * サービス名：`com.amazonaws.ap-northeast-1.s3`
    * タイプ：`Gateway`
  * ネットワーク設定
    * VPC：`AWS-WEB-EC2-VPC`
    * 追加設定：`初期設定のまま`
  * ルートテーブル
    * 名前：`AWS-WEB-EC2-Private-Subnet-Route-Table`
  * ポリシー
    * `フルアクセス`
  * タグ
    * `初期設定のまま`
  * 以下参考画像
  ![VPCEndpoint作成画像8](README_Image/VPC/VPCEndpoint_Create8.png)


### ３－３．RDS
#### ３－３ー１．DBサブネットグループ作成
* マネジメントコンソールからRDSサービスのサブネットグループを開き以下画像の赤枠のボタンを選択しDBサブネットグループ作成を行う
![DBSubnetGroup作成画像1](README_Image/RDS/DBSubnetGroup_Create1.png)
* サブネットグループの詳細
  * 名前：`aws-web-ec2-db-subnet-group`
  * 説明：`aws-web-ec2-db-subnet-group`
  * VPC：`AWS-WEB-EC2-VPC`
* サブネットを追加
  * アベイラビリティーゾーン：`ap-northeast-1a`、`ap-northeast-1c`
  * サブネット：`AWS-WEB-EC2-Private-Subnet-1a`、`AWS-WEB-EC2-Private-Subnet-1c`
* 以下参考画像
![DBSubnetGroup作成画像2](README_Image/RDS/DBSubnetGroup_Create2.png)
 

#### ３－３ー２．DBパラメータグループ作成
* マネジメントコンソールからRDSサービスのパラメータグループを開き以下画像の赤枠のボタンを選択しDBパラメータグループ作成を行う
![DBParameterGroup作成画像1](README_Image/RDS/DBParameterGroup_Create1.png)
* パラメータグループの詳細
  * パラメータグループ名：`aws-web-ec2-db-parameter-group`
  * 説明：`aws-web-ec2-db-parameter-group`
  * エンジンのタイプ：`MySQL Community`
  * パラメータグループファミリー：`mysql8.4`
  * タイプ：`DB Parameter Group`
* 以下参考画像
![DBParameterGroup作成画像2](README_Image/RDS/DBParameterGroup_Create2.png)


#### ３－３ー３．RDS作成
* マネジメントコンソールからRDSサービスを開き以下画像の赤枠のボタンを選択しRDS作成を行う
![RDS作成画像1](README_Image/RDS/RDS_Create1.png)
* エンジンのオプション
  * エンジンのタイプ：`MySQL`
* データベース作成方法を選択
  * `フル設定`
* テンプレート
  * `開発/テスト`
* 可用性と耐久性
  * デプロイオプション：`マルチ AZ DB インスタンスデプロイ (2 インスタンス)`
* 設定
  * エンジンバージョン
    * マルチ AZ DB クラスターをサポートするバージョンのみを表示：`無効化`
    * Amazon RDS Optimized Writes をサポートするバージョンのみを表示：`無効化`
    * エンジンバージョン：`MySQL 8.4の最新バージョン`
    * RDS 延長サポートの有効化：`無効化`
  * DB インスタンス識別子：`aws-web-ec2-rds`
  * 認証情報の設定
    * マスターユーザー名：`任意のマスターユーザー名`
    * 認証情報管理：`セルフマネージド`
    * パスワードを自動生成：`無効化`
    * マスターパスワード：`任意のマスターユーザー名のパスワード`
    * マスターパスワードを確認：`任意のマスターユーザー名のパスワード`
    * その他の認証情報の設定
      * データベース認証オプション：`パスワード認証`
* インスタンスの設定
  * DB インスタンスクラス
    * Amazon RDS Optimized Writes をサポートするインスタンスクラスを表示：`無効化`
    * 以前の世代のクラスを含める：`無効化`
    * `バースト可能クラス (t クラスを含む)`
    * インスタンスタイプ：`db.t4g.micro`
* ストレージ
  * ストレージタイプ：`汎用 SSD（gp3）`
  * ストレージ割り当て：`20`GiB
  * 追加のストレージ設定
    * ストレージの自動スケーリング
      * ストレージの自動スケーリングを有効にする：`無効化`
* 接続
  * コンピューティングリソース：`EC2 コンピューティングリソースに接続しない`
  * ネットワークタイプ：`IPv4`
  * Virtual Private Cloud (VPC)：`AWS-WEB-EC2-VPC`
  * DB サブネットグループ：`aws-web-ec2-db-subnet-group`
  * パブリックアクセス：`なし`
  * VPC セキュリティグループ (ファイアウォール)：`既存の選択`
  * 既存の VPC セキュリティグループ：`AWS-WEB-EC2-RDS-Security-Group`
  * RDS Proxy
    * RDS Proxy を作成：`無効化`
  * 認証機関 - 任意：`rds-ca-rsa2048-g1（デフォルト）`
  * 追加設定：`初期設定のまま`
* タグ - オプション(`新しいタグを追加`を選択)
  * キー：`Backup`
  * 値 - 任意：`aws-web-ec2-rds`
* モニタリング
  * その他のモニタリング設定
    * 拡張モニタリング
      * 拡張モニタリングの有効化：`無効化`
    * ログのエクスポート
      * 監査ログ：`無効化`
      * エラーログ：`無効化`
      * 全般ログ：`無効化`
      * iam-db-auth-error ログ：`無効化`
      * スロークエリログ：`無効化`
* 追加設定
  * データベースの選択肢
    * 最初のデータベース名：`設定しない`
    * DB パラメータグループ：`aws-web-ec2-db-parameter-group`
    * オプショングループ：`初期設定のまま`
    * 暗号を有効化：`有効化`
    * AWS KMS キー：`（default）aws/rds`
  * バックアップ
    * 自動バックアップを有効にする：`無効化`
    * バックアップタグ
      * タグを自動バックアップにコピー：`無効化`
  * メンテナンス
    * マイナーバージョン自動アップグレードの有効化：`有効化`
    * メンテナンスウィンドウ：`指定なし`
    * 削除保護の有効化：`無効化`
* 以下参考画像
![RDS作成画像2](README_Image/RDS/RDS_Create2.png)

### ３－４．SecretsManager
* マネジメントコンソールからSecretsManagerサービスを開き以下画像の赤枠のボタンを選択しSecretsManagerへRDS認証情報の登録を行う
![SecretsManager作成画像1](README_Image/SecretsManager/SecretsManager_Create1.png)

#### ３－４－１．マスターユーザーの認証情報登録
* シークレットのタイプを選択
  * シークレットのタイプ
    * `Amazon RDS データベースの認証情報`
  * 認証情報
    * ユーザー名：`RDS作成時に設定したマスターユーザー名`
    * パスワード：`RDS作成時に設定したマスターユーザー名のパスワード`
  * 暗号化キー
    * `aws/secretsmanager`
  * データベース
    * DB インスタンス：`aws-web-ec2-rds`
  * `次`を選択
  * 以下参考画像
  ![SecretsManager作成画像2](README_Image/SecretsManager/SecretsManager_Create2.png)
* シークレットを設定
  * シークレットの名前と説明
    * シークレットの名前：`aws-web-ec2-rds-マスターユーザー名-secrets`
    * \- オプション の説明：`設定しない`
  * タグ - オプション
    * `設定しない`
  * リソースのアクセス許可 - オプション
    * `設定しない`
  * シークレットをレプリケート - オプション
    * `設定しない`
  * `次`を選択
  * 以下参考画像
  ![SecretsManager作成画像3](README_Image/SecretsManager/SecretsManager_Create3.png)
* ローテーションを設定する - オプション
  * 自動ローテーションを設定する
    * 自動ローテーション：`無効化`
  * `次`を選択
  * 以下参考画像
  ![SecretsManager作成画像4](README_Image/SecretsManager/SecretsManager_Create4.png)
* レビュー
  * `保存`を選択
  * 以下参考画像
  ![SecretsManager作成画像5](README_Image/SecretsManager/SecretsManager_Create5.png)

#### ３－４－２．特定DB限定ユーザーの認証情報登録
* シークレットのタイプを選択
  * シークレットのタイプ
    * `Amazon RDS データベースの認証情報`
  * 認証情報
    * ユーザー名：`RDSに登録する特定DB限定ユーザー名`
    * パスワード：`RDSに登録する特定DB限定ユーザー名のパスワード`
  * 暗号化キー
    * `aws/secretsmanager`
  * データベース
    * DB インスタンス：`aws-web-ec2-rds`
  * `次`を選択
  * 以下参考画像
  ![SecretsManager作成画像6](README_Image/SecretsManager/SecretsManager_Create6.png)
* シークレットを設定
  * シークレットの名前と説明
    * シークレットの名前：`aws-web-ec2-rds-特定DB限定ユーザー名-secrets`
    * \- オプション の説明：`設定しない`
  * タグ - オプション
    * `設定しない`
  * リソースのアクセス許可 - オプション
    * `設定しない`
  * シークレットをレプリケート - オプション
    * `設定しない`
  * `次`を選択
  * 以下参考画像
  ![SecretsManager作成画像7](README_Image/SecretsManager/SecretsManager_Create7.png)
* ローテーションを設定する - オプション
  * 自動ローテーションを設定する
    * 自動ローテーション：`無効化`
  * `次`を選択
  * 以下参考画像
  ![SecretsManager作成画像8](README_Image/SecretsManager/SecretsManager_Create8.png)
* レビュー
  * `保存`を選択
  * 以下参考画像
  ![SecretsManager作成画像9](README_Image/SecretsManager/SecretsManager_Create9.png)

### ３－５．IAM
* 事前作業として以下画像の赤枠のボタンを選択しアカウントIDの取得を行う
![AccountID取得画像](README_Image/AccountID_Get.png)

#### ３－５ー１．IAMポリシー作成
* マネジメントコンソールからIAMサービスのポリシーを開き以下画像の赤枠のボタンを選択しIAMポリシー作成を行う
![IAMPolicy作成画像1](README_Image/IAM/IAMPolicy_Create1.png)
* EC2 -> S3 画像用バケットへの画像取得許可用IAMアクセスポリシー
  * アクセス許可を指定
    * ポリシーエディタ(`JSON`を選択)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowS3ImageKooki159Bucket",
                "Effect": "Allow",
                "Action": [
                    "s3:ListBucket",
                    "s3:GetObject"
                ],
                "Resource": [
                    "arn:aws:s3:::s3-image-kooki159",
                    "arn:aws:s3:::s3-image-kooki159/*"
                ]
            },
            {
                "Sid": "DenyAllOtherBuckets",
                "Effect": "Deny",
                "Action": "s3:*",
                "NotResource": [
                    "arn:aws:s3:::s3-image-kooki159",
                    "arn:aws:s3:::s3-image-kooki159/*"
                ]
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMPolicy作成画像2](README_Image/IAM/IAMPolicy_Create2.png)
  * 確認して作成
    * ポリシーの詳細
      * ポリシー名：`AWS-WEB-EC2-EC2-Allow-S3-Policy`
      * 説明 – オプション：`設定しない`
    * このポリシーで定義されている許可
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ポリシーの作成`を選択
    * 以下参考画像 
    ![IAMPolicy作成画像3](README_Image/IAM/IAMPolicy_Create3.png)
* EC2 -> SecretsManagerへのRDS認証情報取得許可用IAMアクセスポリシー
  * アクセス許可を指定
    * ポリシーエディタ(`JSON`を選択)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowAwsWebEc2RDSSecretsManager",
                "Effect": "Allow",
                "Action": [
                    "secretsmanager:GetSecretValue",
                    "secretsmanager:DescribeSecret"
                ],
                "Resource": [
                    "arn:aws:secretsmanager:ap-northeast-1:アカウントID:secret:aws-web-ec2-rds-マスターユーザー名-secrets-*",
                    "arn:aws:secretsmanager:ap-northeast-1:アカウントID:secret:aws-web-ec2-rds-特定DB限定ユーザー名-secrets-*"
                ]
            },
            {
                "Sid": "DenyAllOtherSecretsManager",
                "Effect": "Deny",
                "Action": "secretsmanager:*",
                "NotResource": [
                    "arn:aws:secretsmanager:ap-northeast-1:アカウントID:secret:aws-web-ec2-rds-マスターユーザー名-secrets-*",
                    "arn:aws:secretsmanager:ap-northeast-1:アカウントID:secret:aws-web-ec2-rds-特定DB限定ユーザー名-secrets-*"
                ]
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMPolicy作成画像4](README_Image/IAM/IAMPolicy_Create4.png)
  * 確認して作成
    * ポリシーの詳細
      * ポリシー名：`AWS-WEB-EC2-EC2-Allow-SecretsManager-Policy`
      * 説明 – オプション：`設定しない`
    * このポリシーで定義されている許可
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ポリシーの作成`を選択
    * 以下参考画像 
    ![IAMPolicy作成画像5](README_Image/IAM/IAMPolicy_Create5.png)
* CloudWatch -> Firehoseへの監視メトリクスデータ転送許可用IAMアクセスポリシー
  * アクセス許可を指定
    * ポリシーエディタ(`JSON`を選択)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowCloudWatchDataPutFirehose",
                "Effect": "Allow",
                "Action": [
                    "firehose:PutRecord",
                    "firehose:PutRecordBatch"
                ],
                "Resource": "arn:aws:firehose:ap-northeast-1:アカウントID:deliverystream/AWS-WEB-EC2-Firehose-CloudWatch"
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMPolicy作成画像6](README_Image/IAM/IAMPolicy_Create6.png)
  * 確認して作成
    * ポリシーの詳細
      * ポリシー名：`AWS-WEB-EC2-CloudWatch-Allow-Firehose-Policy`
      * 説明 – オプション：`設定しない`
    * このポリシーで定義されている許可
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ポリシーの作成`を選択
    * 以下参考画像 
    ![IAMPolicy作成画像7](README_Image/IAM/IAMPolicy_Create7.png)
* CloudWatchLogs -> Firehoseへのログ監視データ転送許可用IAMアクセスポリシー
  * アクセス許可を指定
    * ポリシーエディタ(`JSON`を選択)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowCloudWatchLogsDataPutFirehose",
                "Effect": "Allow",
                "Action": [
                    "firehose:PutRecord",
                    "firehose:PutRecordBatch"
                ],
                "Resource": "arn:aws:firehose:ap-northeast-1:アカウントID:deliverystream/AWS-WEB-EC2-Firehose-CloudWatchLogs"
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMPolicy作成画像8](README_Image/IAM/IAMPolicy_Create8.png)
  * 確認して作成
    * ポリシーの詳細
      * ポリシー名：`AWS-WEB-EC2-CloudWatchLogs-Allow-Firehose-Policy`
      * 説明 – オプション：`設定しない`
    * このポリシーで定義されている許可
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ポリシーの作成`を選択
    * 以下参考画像 
    ![IAMPolicy作成画像9](README_Image/IAM/IAMPolicy_Create9.png)
* Firehose -> S3 CloudWatch ログ保管用バケットへの監視データ保存許可用IAMアクセスポリシー
  * アクセス許可を指定
    * ポリシーエディタ(`JSON`を選択)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "AllowFirehoseDataPutS3",
                "Effect": "Allow",
                "Action": [
                    "s3:AbortMultipartUpload",
                    "s3:GetBucketLocation",
                    "s3:GetObject",
                    "s3:ListBucket",
                    "s3:ListBucketMultipartUploads",
                    "s3:PutObject"
                ],
                "Resource": [
                    "arn:aws:s3:::s3-cloudwatch-log-kooki159",
                    "arn:aws:s3:::s3-cloudwatch-log-kooki159/*"
                ]
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMPolicy作成画像10](README_Image/IAM/IAMPolicy_Create10.png)
  * 確認して作成
    * ポリシーの詳細
      * ポリシー名：`AWS-WEB-EC2-Firehose-Allow-S3-Policy`
      * 説明 – オプション：`設定しない`
    * このポリシーで定義されている許可
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ポリシーの作成`を選択
    * 以下参考画像 
    ![IAMPolicy作成画像11](README_Image/IAM/IAMPolicy_Create11.png)
* CloudWatchLogs 文字検出アラームのためのクエリ実行許可用IAMアクセスポリシー
  * アクセス許可を指定
    * ポリシーエディタ(`JSON`を選択)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "logs:StartQuery",
                    "logs:StopQuery",
                    "logs:GetQueryResults"
                ],
                "Resource": [
                    "arn:aws:logs:ap-northeast-1:アカウントID:log-group:httpd_access_log:*",
                    "arn:aws:logs:ap-northeast-1:アカウントID:log-group:httpd_error_log:*"
                ]
            },
            {
                "Effect": "Allow",
                "Action": "logs:DescribeLogGroups",
                "Resource": "arn:aws:logs:ap-northeast-1:アカウントID:*"
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMPolicy作成画像12](README_Image/IAM/IAMPolicy_Create12.png)
  * 確認して作成
    * ポリシーの詳細
      * ポリシー名：`AWS-WEB-EC2-CloudWatchLogs-Allow-Query-Policy`
      * 説明 – オプション：`設定しない`
    * このポリシーで定義されている許可
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ポリシーの作成`を選択
    * 以下参考画像 
    ![IAMPolicy作成画像13](README_Image/IAM/IAMPolicy_Create13.png)

#### ３－５ー２．IAMロール作成
* マネジメントコンソールからIAMサービスのロールを開き以下画像の赤枠のボタンを選択しIAMロール作成を行う
![IAMRole作成画像1](README_Image/IAM/IAMRole_Create1.png)
* EC2用IAMロール
  * 信頼されたエンティティを選択
    * 信頼されたエンティティタイプ
      * `AWS のサービス`
    * ユースケース
      * サービスまたはユースケース：`EC2`
      * ユースケース：`EC2`
    * `次へ`を選択
    * 以下参考画像
    ![IAMRole作成画像2](README_Image/IAM/IAMRole_Create2.png)
  * 許可を追加
    * `既存のポリシーを使用`
    * 許可ポリシー
      * ポリシー名：`AmazonSSMManagedInstanceCore`
      * ポリシー名：`CloudWatchAgentServerPolicy`
      * ポリシー名：`AWS-WEB-EC2-EC2-Allow-S3-Policy`
      * ポリシー名：`AWS-WEB-EC2-EC2-Allow-SecretsManager-Policy`
    * 許可の境界を設定 - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
     ![IAMRole作成画像3](README_Image/IAM/IAMRole_Create3.png)
  * 名前、確認、および作成
    * ロールの詳細
      * ロール名：`AWS-WEB-EC2-EC2-Role`
      * 説明：`初期設定のまま`
    * 信頼ポリシー
      * `初期設定のまま`
    * 許可ポリシーの概要
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ロールを作成`を選択
    * 以下参考画像
     ![IAMRole作成画像4](README_Image/IAM/IAMRole_Create4.png)
* CloudWatch用IAMロール
  * 信頼されたエンティティを選択
    * 信頼されたエンティティタイプ
      * `カスタム信頼ポリシー`
    * カスタム信頼ポリシー(混乱した代理人問題で第三者のCloudWatchからデータが送られて来ないようにaws:SourceArnで自分のアカウントARNに制限)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "Service": "streams.metrics.cloudwatch.amazonaws.com"
                },
                "Action": "sts:AssumeRole",
                "Condition": {
                    "ArnLike": {
                        "aws:SourceArn": "arn:aws:cloudwatch:ap-northeast-1:アカウントID:metric-stream/*"
                    }
                }
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMRole作成画像5](README_Image/IAM/IAMRole_Create5.png)
  * 許可を追加
    * `既存のポリシーを使用`
    * 許可ポリシー
      * ポリシー名：`AWS-WEB-EC2-CloudWatch-Allow-Firehose-Policy`
    * 許可の境界を設定 - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
     ![IAMRole作成画像6](README_Image/IAM/IAMRole_Create6.png)
  * 名前、確認、および作成
    * ロールの詳細
      * ロール名：`AWS-WEB-EC2-CloudWatch-Role`
      * 説明：`設定しない`
    * 信頼ポリシー
      * `初期設定のまま`
    * 許可ポリシーの概要
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ロールを作成`を選択
    * 以下参考画像
     ![IAMRole作成画像7](README_Image/IAM/IAMRole_Create7.png)
* CloudWatchLogs用IAMロール
  * 信頼されたエンティティを選択
    * 信頼されたエンティティタイプ
      * `カスタム信頼ポリシー`
    * カスタム信頼ポリシー(混乱した代理人問題で第三者のCloudWatchLogsからデータが送られて来ないようにaws:SourceArnで自分のアカウントARNに制限)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "Service": "logs.amazonaws.com"
                },
                "Action": "sts:AssumeRole",
                "Condition": {
                    "ArnLike": {
                        "aws:SourceArn": [
                            "arn:aws:logs:ap-northeast-1:アカウントID:log-group:*",
                            "arn:aws:logs:ap-northeast-1:アカウントID:scheduled-query:*"
                        ]
                    }
                }
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMRole作成画像8](README_Image/IAM/IAMRole_Create8.png)
  * 許可を追加
    * `既存のポリシーを使用`
    * 許可ポリシー
      * ポリシー名：`AWS-WEB-EC2-CloudWatchLogs-Allow-Firehose-Policy`
      * ポリシー名：`AWS-WEB-EC2-CloudWatchLogs-Allow-Query-Policy`
    * 許可の境界を設定 - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
     ![IAMRole作成画像9](README_Image/IAM/IAMRole_Create9.png)
  * 名前、確認、および作成
    * ロールの詳細
      * ロール名：`AWS-WEB-EC2-CloudWatchLogs-Role`
      * 説明：`設定しない`
    * 信頼ポリシー
      * `初期設定のまま`
    * 許可ポリシーの概要
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ロールを作成`を選択
    * 以下参考画像
     ![IAMRole作成画像10](README_Image/IAM/IAMRole_Create10.png)
* Firehose用IAMロール
  * 信頼されたエンティティを選択
    * 信頼されたエンティティタイプ
      * `カスタム信頼ポリシー`
    * カスタム信頼ポリシー(混乱した代理人問題で第三者のFirehoseからデータが送られて来ないようにaws:SourceArnで自分のアカウントARNに制限)
    ```
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Principal": {
                    "Service": "firehose.amazonaws.com"
                },
                "Action": "sts:AssumeRole",
                "Condition": {
                    "ArnLike": {
                        "aws:SourceArn": "arn:aws:firehose:ap-northeast-1:アカウントID:deliverystream/*"
                    }
                }
            }
        ]
    }
    ```
    * `次へ`を選択
    * 以下参考画像
    ![IAMRole作成画像11](README_Image/IAM/IAMRole_Create11.png)
  * 許可を追加
    * `既存のポリシーを使用`
    * 許可ポリシー
      * ポリシー名：`AWS-WEB-EC2-Firehose-Allow-S3-Policy`
    * 許可の境界を設定 - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
     ![IAMRole作成画像12](README_Image/IAM/IAMRole_Create12.png)
  * 名前、確認、および作成
    * ロールの詳細
      * ロール名：`AWS-WEB-EC2-Firehose-Role`
      * 説明：`設定しない`
    * 信頼ポリシー
      * `初期設定のまま`
    * 許可ポリシーの概要
      * `初期設定のまま`
    * タグを追加 - オプション
      * `設定しない`
    * `ロールを作成`を選択
    * 以下参考画像
     ![IAMRole作成画像13](README_Image/IAM/IAMRole_Create13.png)

### ３－６．SystemsManager
#### ３－６ー１．SystemsManager パラメーターストア作成
* マネジメントコンソールからSystemsManagerサービスのパラメーターストアを開き以下画像の赤枠のボタンを選択しパラメーターストア作成を行う
![SystemsManagerParameterStore作成画像1](README_Image/SystemsManager/SystemsManagerParameterStore_Create1.png)
* パラメータの詳細
  * 名前：`EC2-CloudWatchAgent-Setting`
  * 説明 — Optional：`設定しない`
  * 利用枠
    * Tip: Set your preferred default tier：`初期設定のまま`
    * `標準`
  * タイプ：`文字列`
  * データ型：`text`
  * 値
  ```
  {
      "agent": {
          "metrics_collection_interval": 60,
          "run_as_user": "cwagent"
      },
      "logs": {
          "logs_collected": {
              "files": {
                  "collect_list": [
                      {
                          "file_path": "/var/log/httpd/access_log",
                          "log_group_class": "STANDARD",
                          "log_group_name": "httpd_access_log",
                          "log_stream_name": "{instance_id}",
                          "retention_in_days": 1
                      },
                      {
                          "file_path": "/var/log/httpd/error_log",
                          "log_group_class": "STANDARD",
                          "log_group_name": "httpd_error_log",
                          "log_stream_name": "{instance_id}",
                          "retention_in_days": 1
                      }
                  ]
              }
          }
      },
      "metrics": {
          "namespace": "AWS-WEB-EC2-EC2-Custom-Metrics",
          "append_dimensions": {
              "InstanceId": "${aws:InstanceId}",
              "AutoScalingGroupName": "${aws:AutoScalingGroupName}"
          },
          "metrics_collected": {
              "cpu": {
                  "measurement": ["usage_active"],
                  "totalcpu": true,
                  "metrics_collection_interval": 60
              },
              "mem": {
                  "measurement": ["mem_used_percent"],
                  "metrics_collection_interval": 60
              },
              "disk": {
                  "measurement": ["used_percent"],
                  "resources": ["/"],
                  "metrics_collection_interval": 60
              },
              "procstat": [
                  {
                      "measurement": ["pid_count"],
                      "pattern": "httpd",
                      "metrics_collection_interval": 60
                  }
              ]
          }
      }
  }
  ```
* タグ — Optional
  * `設定しない`
* 以下参考画像
![SystemsManagerParameterStore作成画像2](README_Image/SystemsManager/SystemsManagerParameterStore_Create2.png)

### ３－７．EC2 ＆ AutoScaling ＆ ALB
#### ３－７ー１．AMI作成準備とRDS内データベース作成のための作業用EC2インスタンス作成
* マネジメントコンソールからEC2サービスを開き以下画像の赤枠のボタンを選択し作業用EC2インスタンス作成を行う
![EC2作成画像1](README_Image/EC2/EC2_Create1.png)
* 名前とタグ
  * 名前：`AWS-WEB-EC2-EC2`
* アプリケーションおよび OS イメージ (Amazon マシンイメージ)
  * `クイックスタート`を選択
    * `Amazon Linux`
    * Amazon マシンイメージ (AMI)：`Amazon Linux 2023の最新バージョン`
    * アーキテクチャ：`64 ビット (X86)`
* インスタンスタイプ
  * インスタンスタイプ：`t3.nano`
* キーペア (ログイン)
  * キーペア名 - 必須：`キーペアなしで続行 (推奨されません) デフォルト値`
* ネットワーク設定(`編集`を選択)
  * VPC - 必須： `AWS-WEB-EC2-VPC`
  * サブネット：`AWS-WEB-EC2-Private-Subnet-1c`
  * パブリック IP の自動割り当て：`無効化`
  * ファイアウォール (セキュリティグループ)：`既存のセキュリティグループを選択する`
  * 共通のセキュリティグループ：`AWS-WEB-EC2-EC2-Security-Group`
  * 高度なネットワーク設定：`初期設定のまま`
* ストレージを設定
  * `8`GiB
  * `gp3`
  * ファイルシステム：`なし`
* 高度な詳細
  * `初期設定のまま`
* 以下参考画像
![EC2作成画像2](README_Image/EC2/EC2_Create2.png)
* 以下画像の赤枠のボタンを選択し作成した作業用EC2インスタンスのIAMロールの関連付けを行う
![EC2作成画像3](README_Image/EC2/EC2_Create3.png)
* IAM ロール：`AWS-WEB-EC2-EC2-Role`
* 以下参考画像
![EC2作成画像4](README_Image/EC2/EC2_Create4.png)

#### ３－７ー２．作業用EC2インスタンス内作業(AMI作成準備とRDS内のデータベース作成)
* 以下画像の赤枠のボタンを選択し作成した作業用EC2インスタンスへ接続しAMI作成準備とRDS内のデータベース作成を行う
![EC2作成画像5](README_Image/EC2/EC2_Create5.png)
* `ウェブブラウザで`を選択
  * 接続方法を選択：`SSM セッションマネージャー`
* `接続`を選択(作業用EC2インスタンス作成直後は接続できない可能性あり 最大30分ほど待つ)
* 以下参考画像
![EC2作成画像6](README_Image/EC2/EC2_Create6.png)
* `sudo su -`でrootユーザへスイッチする
* 以下参考画像
![EC2作成画像7](README_Image/EC2/EC2_Create7.png)
* 以下手順書通りに作業を実施する
   * [AWS-WEB-EC2-EC2-AMI](AMI/AWS-WEB-EC2-EC2-AMI)

#### ３－７ー３．AMI作成
* 以下画像の赤枠のボタンを選択し作成した作業用EC2インスタンスのAMI作成を行う
![AMI作成画像1](README_Image/EC2/AMI_Create1.png)
* イメージの詳細
  * イメージ名：`AWS-WEB-EC2-EC2-AMI`
  * イメージの説明 - オプション：`設定しない`
  * ブートモードのオーバーライド - 任意：`デフォルト`
  * インスタンスを再起動：`有効化`
  * サイズ：`8`
  * 終了時に削除：`有効化`
  * タグ - オプション：`イメージとスナップショットに対し一緒にタグを付けます`
* 以下参考画像
![AMI作成画像2](README_Image/EC2/AMI_Create2.png)
* マネジメントコンソールからEC2サービスのAMIを開き以下画像の赤枠から作成したAMIのステータスが`利用可能`になっていることを確認する
![AMI作成画像3](README_Image/EC2/AMI_Create3.png)
* 以下画像の赤枠のボタンを選択し作成した作業用EC2インスタンスの削除を行う
![AMI作成画像4](README_Image/EC2/AMI_Create4.png)
* OS のシャットダウンをスキップ
  * OS のシャットダウンをスキップ：`無効化`
* 以下参考画像
![AMI作成画像5](README_Image/EC2/AMI_Create5.png)

#### ３－７ー４．起動テンプレート作成
* マネジメントコンソールからEC2サービスの起動テンプレートを開き以下画像の赤枠のボタンを選択し起動テンプレート作成を行う
![Template作成画像1](README_Image/EC2/Template_Create1.png)
* 起動テンプレート名と説明
  * 起動テンプレート名 - 必須：`AWS-WEB-EC2-EC2-Template`
  * テンプレートバージョンの説明：`設定しない`
  * Auto Scaling のガイダンス
    * EC2 Auto Scaling で使用できるテンプレートをセットアップする際に役立つガイダンスを提供：`有効化`
  * テンプレートタグ：`設定しない`
  * ソーステンプレート：`設定しない`
* アプリケーションおよび OS イメージ (Amazon マシンイメージ) - 必須
  * `自分のAMI`を選択
    * `自己所有`
    * Amazon マシンイメージ (AMI)：`AWS-WEB-EC2-EC2-AMI`
* インスタンスタイプ
  * インスタンスタイプ：`t3.nano`
* キーペア (ログイン)
  * キーペア名：`起動テンプレートの設定に含めない`
* ネットワーク設定
  * サブネット：`起動テンプレートの設定に含めない`
  * ファイアウォール (セキュリティグループ)：`既存のセキュリティグループを選択する`
  * セキュリティグループ：`AWS-WEB-EC2-EC2-Security-Group`
  * 高度なネットワーク設定：`設定しない`
* ストレージ (ボリューム)
  * EBS ボリューム：`初期設定のまま`
* リソースタグ
  * `設定しない`
* 高度な詳細
  * IAM インスタンスプロフィール：`AWS-WEB-EC2-EC2-Role`
  * ホスト名のタイプ：`起動テンプレートの設定に含めない`
  * DNS ホスト名
    * リソースベースの IPv4 (A レコード) DNS リクエストを有効化：`無効化`
    * リソースベースの IPv6 (AAAA レコード) DNS リクエストを有効化：`無効化`
  * インスタンスの自動復旧：`起動テンプレートの設定に含めない`
  * 終了保護：`起動テンプレートの設定に含めない`
  * 停止保護：`起動テンプレートの設定に含めない`
  * CloudWatch モニタリングの詳細：`起動テンプレートの設定に含めない`
  * クレジット仕様：`起動テンプレートの設定に含めない`
  * プレイスメントグループ：`起動テンプレートの設定に含めない`
  * EBS 最適化インスタンス：`起動テンプレートの設定に含めない`
  * インスタンス帯域幅設定：`起動テンプレートの設定に含めない`
  * 購入オプション：`起動テンプレートの設定に含めない`
  * キャパシティーの予約：`起動テンプレートの設定に含めない`
  * テナンシー：`起動テンプレートの設定に含めない`
  * RAM ディスク ID：`起動テンプレートの設定に含めない`
  * カーネル ID：`起動テンプレートの設定に含めない`
  * Nitro Enclave：`起動テンプレートの設定に含めない`
  * ライセンス設定：`起動テンプレートの設定に含めない`
  * CPU オプション - 更新：`デフォルトの CPU オプションを使用する`
  * アクセス可能なメタデータ：`起動テンプレートの設定に含めない`
  * メタデータ IPv6 エンドポイント：`起動テンプレートの設定に含めない`
  * メタデータのバージョン：`起動テンプレートの設定に含めない`
  * メタデータレスポンスのホップ制限：`起動テンプレートの設定に含めない`
  * メタデータのタグを許可：`起動テンプレートの設定に含めない`
  * ユーザーデータ - オプション：`設定しない`
    * ユーザーデータは既に base64 エンコードされています：`無効化`
* 以下参考画像
![Template作成画像2](README_Image/EC2/Template_Create2.png)

#### ３－７ー５．ターゲットグループ作成
* マネジメントコンソールからEC2サービスのターゲットグループを開き以下画像の赤枠のボタンを選択しターゲットグループ作成を行う
![TargetGroup作成画像1](README_Image/EC2/TargetGroup_Create1.png)
* ターゲットグループの作成
  * 設定 - イミュータブル
    * ターゲットの種類：`インスタンス`
    * ターゲットグループ名：`AWS-WEB-EC2-EC2-TargetGroup`
    * プロトコル：`HTTP`
    * ポート：`80`
    * IP アドレスタイプ：`IPv4`
    * VPC：`AWS-WEB-EC2-VPC`
    * プロトコルバージョン：`HTTP1`
  * ヘルスチェック
    * ヘルスチェックプロトコル：`HTTP`
    * ヘルスチェックパス：`/`
    * ヘルスチェックの詳細設定
      * ヘルスチェックポート：`トラフィックポート`
      * 正常のしきい値：`2`
      * 非正常のしきい値：`2`
      * タイムアウト：`5`秒
      * 間隔：`30`秒
      * 成功コード：`200`
  * ターゲットオプティマイザー - 省略可能
    * ターゲットオプティマイザー：`オフ - デフォルト`
  * タグ - 省略可能
    * `設定しない`
  * `次へ`を選択
  * 以下参考画像
  ![TargetGroup作成画像2](README_Image/EC2/TargetGroup_Create2.png)
* ターゲットを登録 - 推奨
  * 使用可能なインスタンス
    * `設定しない`
  * ターゲットを確認
    * `設定しない`
  * `次へ`を選択
  * 以下参考画像
  ![TargetGroup作成画像3](README_Image/EC2/TargetGroup_Create3.png)
* 確認と作成
  * ターゲットグループの詳細
    * `初期設定のまま`
  * ヘルスチェックの詳細
    * `初期設定のまま`
  * ターゲット
    * `設定しない`
  * `ターゲットグループの作成`を選択
  * 以下参考画像
  ![TargetGroup作成画像4](README_Image/EC2/TargetGroup_Create4.png) 
* 以下画像の赤枠のボタンを選択し作成したターゲットグループの属性の編集を行う
![TargetGroup作成画像5](README_Image/EC2/TargetGroup_Create5.png) 
* ターゲット選択設定
  * クロスゾーン負荷分散：`オフ`
* 以下参考画像
![TargetGroup作成画像6](README_Image/EC2/TargetGroup_Create6.png) 

#### ３－７ー６．ALB作成
* マネジメントコンソールからEC2サービスのロードバランサーを開き以下画像の赤枠のボタンを選択しALB作成を行う
![ALB作成画像1](README_Image/EC2/ALB_Create1.png)
* ロードバランサータイプ
  * Application Load Balancer：`作成`を選択
* 以下参考画像
![ALB作成画像2](README_Image/EC2/ALB_Create2.png)
* 基本的な設定
  * ロードバランサー名：`AWS-WEB-EC2-EC2-ALB`
  * スキーム：`内部`
  * ロードバランサーの IP アドレスタイプ：`IPv4`
* ネットワークマッピング
  * VPC：`AWS-WEB-EC2-VPC`
  * アベイラビリティーゾーンとサブネット
    * ap-northeast-1a：`有効化`
    * サブネット：`AWS-WEB-EC2-Private-Subnet-1a`
    * ap-northeast-1c：`有効化`
    * サブネット：`AWS-WEB-EC2-Private-Subnet-1c`
* セキュリティグループ
  * セキュリティグループ：`AWS-WEB-EC2-ALB-Security-Group`
* リスナーとルーティング
  * プロトコル：`HTTP`
  * ポート：`80`
  * デフォルトアクション
    * アクションのルーティング：`ターゲットグループへ転送`
    * ターゲットグループ：`AWS-WEB-EC2-EC2-TargetGroup`
    * 重み：`1`
    * ターゲットグループの維持
      * ターゲットグループの維持をオンにする：`無効化`
  * リスナータグ - 省略可能：`設定しない`
* ロードバランサー タグ - 省略可能
  * `設定しない`
* AWS Web Application Firewall (WAF)
  * アプリケーション層のセキュリティ保護 – ターゲットの前：`無効化`
* AWS Global Accelerator
  * 複数のリージョンにグローバル負荷分散を適用：`無効化`
* 概要
  * `初期設定のまま`
* 以下参考画像
![ALB作成画像3](README_Image/EC2/ALB_Create3.png)

#### ３－７ー７．Auto Scalingグループ作成
* マネジメントコンソールからEC2サービスのAuto Scaling グループを開き以下画像の赤枠のボタンを選択しAuto Scalingグループ作成を行う
![AutoScalingGroup作成画像1](README_Image/EC2/AutoScalingGroup_Create1.png)
* 起動テンプレートを選択
  * 名前
    * Auto Scaling グループ名： `AWS-WEB-EC2-EC2-AutoScalingGroup`
  * 起動テンプレート
    * 起動テンプレート：`AWS-WEB-EC2-EC2-Template`
    * バージョン：`Default (1)`
  * `次へ`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像2](README_Image/EC2/AutoScalingGroup_Create2.png)
* インスタンス起動オプションを選択する
  * インスタンスタイプの要件
    * `初期設定のまま`
  * ネットワーク
    * VPC：`AWS-WEB-EC2-VPC`
    * アベイラビリティーゾーンとサブネット：`AWS-WEB-EC2-Private-Subnet-1a`、`AWS-WEB-EC2-Private-Subnet-1c`
    * アベイラビリティーゾーンのディストリビューション - 新規：`バランシング (ベストエフォート)`
  * その他のキャパシティ設定
    * キャパシティ予約の詳細設定：`デフォルト`
  * `次へ`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像3](README_Image/EC2/AutoScalingGroup_Create3.png)
* 他のサービスと統合する - 省略可能
  * ロードバランシング
    * ロードバランシングオプションを選択：`既存のロードバランサーにアタッチする`
    * アタッチするロードバランサーを選択：`ロードバランサーのターゲットグループから選択する`
    * 既存のロードバランサーターゲットグループ：`AWS-WEB-EC2-EC2-TargetGroup`
  * VPC Lattice 統合オプション
    * アタッチする VPC Lattice サービスを選択：`VPC Lattice サービスがありません`
  * Application Recovery Controller (ARC) のゾーンシフト - 新規
    * ゾーンシフトを有効にする：`無効化`
  * ヘルスチェック
    * 追加のヘルスチェックタイプ - 省略可能
      * Elastic Load Balancing のヘルスチェックをオンにする：`有効化`
      * Amazon EBS ヘルスチェックをオンにする：`有効化`
    * ヘルスチェックの猶予期間：`300`秒
  * `次へ`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像4](README_Image/EC2/AutoScalingGroup_Create4.png)
* グループサイズとスケーリングを設定する - 省略可能
  * グループサイズ
    * 希望するキャパシティ：`2`
  * スケーリング
    * スケーリング制限
      * 最小の希望する容量：`2`
      * 最大の希望する容量：`4`
    * 自動スケーリング - 省略可能
      * ターゲットの追跡ポリシーを使用するかどうかを選択する：`ターゲット追跡スケーリングポリシー`
      * スケーリングポリシー名：`初期設定のまま`
      * メトリクスタイプ：`平均 CPU 使用率`
      * ターゲット値：`80`
      * インスタンスのウォームアップ：`300`秒
      * スケールインを無効にしてスケールアウトポリシーのみを作成する：`無効化`
  * インスタンスメンテナンスポリシー
    * 可用性の要件状況に応じて置き換え方法を選択してください：`ポリシーなし`
  * その他の設定
    * インスタンスのスケールイン保護
      * インスタンスのスケールイン保護を有効にする：`無効化`
    * モニタリング
      * CloudWatch 内でグループメトリクスの収集を有効にする：`無効化`
    * デフォルトのインスタンスのウォームアップ
      * デフォルトのインスタンスのウォームアップを有効にする：`無効化`
    * Auto Scaling グループの削除保護 - 新規：`なし (デフォルト)`
    * プレイスメントグループ：`なし`
  * `次へ`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像5](README_Image/EC2/AutoScalingGroup_Create5.png)
* 通知を追加する - 省略可能
  * `設定しない`
  * `次へ`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像6](README_Image/EC2/AutoScalingGroup_Create6.png)
* タグを追加する - 省略可能
  * タグ(`タグを追加する`を選択)
    * キー：`Name`
    * 値 - オプション：`AWS-WEB-EC2-EC2`
    * 新しいインスタンスをタグ付けする：`有効化`
    * キー：`Backup`
    * 値 - オプション：`AWS-WEB-EC2-EC2`
    * 新しいインスタンスをタグ付けする：`有効化`
  * `次へ`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像7](README_Image/EC2/AutoScalingGroup_Create7.png)
* 確認
  * グループの詳細
    * `初期設定のまま`
  * ネットワーク
    * `初期設定のまま`
  * キャパシティ予約の詳細設定
    * `初期設定のまま`
  * ロードバランシング
    * `初期設定のまま`
  * VPC Lattice 統合オプション
    * `設定しない`
  * Application Recovery Controller (ARC) のゾーンシフト
    * `初期設定のまま`
  * ヘルスチェック
    * `初期設定のまま`
  * グループサイズ
    * `初期設定のまま`
  * スケーリング
    * `初期設定のまま`
  * インスタンスメンテナンスポリシー
    * `初期設定のまま`
  * その他の設定
    * `初期設定のまま`
  * 通知
    * `初期設定のまま`
  * タグ
    * `初期設定のまま`
  * `Auto Scaling グループを作成する`を選択
  * 以下参考画像
  ![AutoScalingGroup作成画像8](README_Image/EC2/AutoScalingGroup_Create8.png)

### ３－８．Firehose
* マネジメントコンソールからFirehoseサービスを開き以下画像の赤枠のボタンを選択しFirehose作成を行う
![Firehose作成画像1](README_Image/Firehose/Firehose_Create1.png)

#### ３－８ー１．CloudWatch 監視メトリクスデータ転送中継用Firehose作成
* ソースと送信先を選択
  * ソース：`Direct PUT`
  * 送信先：`Amazon S3`
* Firehose ストリーム名
  * Firehose ストリーム名：`AWS-WEB-EC2-Firehose-CloudWatch`
* レコードを変換および転換 - オプション
  * AWS Lambda でソースレコードを変換
    * データ変換をオンにする：`無効化`
  * レコード形式を転換
    * レコード形式の変換を有効にする：`無効化`
  * Amazon CloudWatch Logs からソースレコードを解凍する - 新着
    * 解凍をオンにする：`無効化`
* 送信先の設定
  * S3 バケット：`s3-cloudwatch-log-kooki159`
  * 改行の区切り文字：`有効`
  * 動的パーティショニング：`有効`
  * マルチレコードのディスアグリゲーション：`有効`
  * マルチレコードのディスアグリゲーションタイプ：`JSON`
  * JSON のインライン解析：`有効`
  * 動的パーティショニングキー
    * キー名：`Instance_Id`
    * JQ 式：`.dimensions.InstanceId`
  * S3 バケットプレフィックス
  ```
  CloudWatch/!{timestamp:yyyy/MM/dd/HH}/!{partitionKeyFromQuery:Instance_Id}/
  ```
  * S3 バケットエラー出力プレフィックス - オプション
  ```
  errors/
  ```
  * S3 バケットと S3 エラー出力プレフィックスタイムゾーン：`Asia/Tokyo`
  * 再試行時間：`300`秒
  * バッファのヒント、圧縮、ファイル拡張子、暗号化
    * バッファサイズ：`128`MiB
    * バッファ間隔：`65`秒
    * データレコードの圧縮：`有効ではありません`
    * ファイル拡張子フォーマット - オプション：`設定しない`
    * データレコードの暗号化：`S3 バケットの暗号化設定を使用`
* 詳細設定
  * サーバー側の暗号化
    * Firehose ストリームのソースレコードのためにサーバー側の暗号化を有効にする：`無効化`
  * Amazon CloudWatch エラーのログ記録：`有効ではありません`
  * サービスアクセス：`既存の IAM ロールを選択`
  * 既存の IAM ロール：`AWS-WEB-EC2-Firehose-Role`
  * タグ：`設定しない`
* 以下参考画像
![Firehose作成画像2](README_Image/Firehose/Firehose_Create2.png)

#### ３－８ー２．CloudWatchLogs ログ監視データ転送中継用Firehose作成
* ソースと送信先を選択
  * ソース：`Direct PUT`
  * 送信先：`Amazon S3`
* Firehose ストリーム名
  * Firehose ストリーム名：`AWS-WEB-EC2-Firehose-CloudWatchLogs`
* レコードを変換および転換 - オプション
  * AWS Lambda でソースレコードを変換
    * データ変換をオンにする：`無効化`
  * レコード形式を転換
    * レコード形式の変換を有効にする：`無効化`
  * Amazon CloudWatch Logs からソースレコードを解凍する - 新着
    * 解凍をオンにする：`有効化`
  * ログイベントからのみメッセージフィールドを抽出
    * メッセージ抽出をオンにする：`無効化`
* 送信先の設定
  * S3 バケット：`s3-cloudwatch-log-kooki159`
  * 改行の区切り文字：`有効`
  * 動的パーティショニング：`有効`
  * マルチレコードのディスアグリゲーション：`有効`
  * マルチレコードのディスアグリゲーションタイプ：`JSON`
  * JSON のインライン解析：`有効`
  * 動的パーティショニングキー(`動的パーティショニングキーを追加`を選択)
    * キー名：`Instance_Id`
    * JQ 式：`.logStream`
    * キー名：`Log_Group`
    * JQ 式：`.logGroup`
  * S3 バケットプレフィックス
  ```
  CloudWatchLogs/!{timestamp:yyyy/MM/dd/HH}/!{partitionKeyFromQuery:Log_Group}/!{partitionKeyFromQuery:Instance_Id}/
  ```
  * S3 バケットエラー出力プレフィックス - オプション
  ```
  errors/
  ```
  * S3 バケットと S3 エラー出力プレフィックスタイムゾーン：`Asia/Tokyo`
  * 再試行時間：`300`秒
  * バッファのヒント、圧縮、ファイル拡張子、暗号化
    * バッファサイズ：`128`MiB
    * バッファ間隔：`60`秒
    * データレコードの圧縮：`有効ではありません`
    * ファイル拡張子フォーマット - オプション：`設定しない`
    * データレコードの暗号化：`S3 バケットの暗号化設定を使用`
* 詳細設定
  * サーバー側の暗号化
    * Firehose ストリームのソースレコードのためにサーバー側の暗号化を有効にする：`無効化`
  * Amazon CloudWatch エラーのログ記録：`有効ではありません`
  * サービスアクセス：`既存の IAM ロールを選択`
  * 既存の IAM ロール：`AWS-WEB-EC2-Firehose-Role`
  * タグ：`設定しない`
* 以下参考画像
![Firehose作成画像3](README_Image/Firehose/Firehose_Create3.png)

### ３－９．SNS
#### ３－９ー１．SNS トピック作成
* マネジメントコンソールからSNSサービスのトピックを開き以下画像の赤枠のボタンを選択しトピック作成を行う
![SNS作成画像1](README_Image/SNS/SNS_Create1.png)
* 詳細
  * タイプ：`スタンダード`
  * 名前：`AWS-WEB-EC2-SNS-Topic`
  * 表示名 - オプション：`設定しない`
  * Maximum message size：`256`KiB
* 暗号化 - オプション
  * `設定しない`
* アクセスポリシー - オプション
  * `初期設定のまま`
* 配信ポリシー (HTTP/S) - オプション
  * `初期設定のまま`
* 配信ステータスのログ記録 - オプション
  * `設定しない`
* タグ - オプション
  * `設定しない`
* アクティブトレース - オプション
  * `設定しない`
* 以下参考画像
![SNS作成画像2](README_Image/SNS/SNS_Create2.png)

#### ３－９ー２．SNS サブスクリプション作成
* マネジメントコンソールからSNSサービスのサブスクリプションを開き以下画像の赤枠のボタンを選択しサブスクリプション作成を行う
![SNS作成画像3](README_Image/SNS/SNS_Create3.png)
* 詳細
  * トピック ARN：`arn:aws:sns:ap-northeast-1:アカウントID:AWS-WEB-EC2-SNS-Topic`
  * プロトコル：`E メール`
  * エンドポイント：`任意のアラーム送信先メールアドレス`
* サブスクリプションフィルターポリシー - オプション
  * `設定しない`
* Redrive ポリシー (デッドレターキュー) - オプション
  * `設定しない`
* 以下参考画像
![SNS作成画像4](README_Image/SNS/SNS_Create4.png)
* 作成後アラーム送信先メールアドレスに以下メールが届くため以下赤枠の`Confirm subscription`を選択(迷惑メールで届く可能性あり)
![SNS作成画像5](README_Image/SNS/SNS_Create5.png)
* `Confirm subscription`を選択後、以下画面が表示されることを確認
![SNS作成画像6](README_Image/SNS/SNS_Create6.png)
* マネジメントコンソールからSNSサービスのサブスクリプションを開き以下画像の赤枠から作成したサブスクリプションのステータスが`確認済み`になっていることを確認する
![SNS作成画像7](README_Image/SNS/SNS_Create7.png)

### ３－１０．CloudWatch、CloudWatchLogs
* 今回設定する対象の監視データは以下の通り
  * 基本メトリクス
    * `StatusCheckFailed(死活監視)`
  * カスタムメトリクス
    * `CPU使用率監視`
    * `メモリ使用率監視`
    * `ディスク使用率監視(/)`
    * `プロセス数監視(httpd)`
  * ログ監視
    * `/var/log/httpd/access_log`
    * `/var/log/httpd/error_log`

#### ３－１０ー１．メトリクスストリーム作成(CloudWatch 監視メトリクスデータをS3 CloudWatch ログ保管用バケットに転送＆保管)
* マネジメントコンソールからCloudWatchサービスのストリームを開き以下画像の赤枠のボタンを選択しメトリクスストリーム作成を行う
![MetricStreams作成画像1](README_Image/CloudWatch_CloudWatchLogs/MetricStreams_Create1.png)
* 送信先
  * `Firehose によるカスタムセットアップ`
  * Amazon Data Firehose ストリームを選択：`AWS-WEB-EC2-Firehose-CloudWatch`
* 既存のサービスロールを選択 - オプション
  * Amazon Data Firehose に書き込むサービスアクセス
    * `別のロールを使用`
    * `AWS-WEB-EC2-CloudWatch-Role`
* 出力フォーマットを変更 - オプション
  * 出力形式を選択：`JSON`
* ストリーミングするメトリクス
  * ストリーミングしたいメトリクスを選択：`メトリクスを選択`
  * ストリーミングしたい名前空間とメトリクスを選択
    * `含む`
    * 名前空間を選択：`AWS-WEB-EC2-EC2-Custom-Metrics`
    * メトリクスを選択または入力：`すべてのメトリクス名`
    * 名前空間を選択：`EC2`
    * メトリクスを選択または入力：`StatusCheckFailed`
  * 統計をさらに追加 - オプション 
    * `設定しない`
* カスタムメトリクスストリーム名
  * メトリクスストリーム名：`AWS-WEB-EC2-MetricStream`
* 以下参考画像
![MetricStreams作成画像2](README_Image/CloudWatch_CloudWatchLogs/MetricStreams_Create2.png)

#### ３－１０ー２．サブスクリプションフィルター作成(CloudWatchLogs ログ監視データをS3 CloudWatch ログ保管用バケットに転送＆保管)
* ロググループ：httpd_access_log(`/var/log/httpd/access_log`のログ監視)
  * マネジメントコンソールからCloudWatchサービスのログ管理を開き以下画像の赤枠のボタンを選択しサブスクリプションフィルター作成を行う
  ![SubscriptionFilter作成画像1](README_Image/CloudWatch_CloudWatchLogs/SubscriptionFilter_Create1.png)
  * 送信先を選択
    * 送信先アカウント：`現在のアカウント`
    * Amazon Data Firehose ストリーム：`AWS-WEB-EC2-Firehose-CloudWatchLogs`
  * Permissions
    * `AWS-WEB-EC2-CloudWatchLogs-Role`
  * ログ形式とフィルターを設定
    * ログの形式：`JSON`
    * サブスクリプションフィルターのパターン：`設定しない`
    * サブスクリプションフィルター名：`AWS-WEB-EC2-httpd_access_log-SubscriptionFilter`
    * フィールド選択基準 - オプション：`設定しない`
    * システムフィールドを出力 - オプション
      * @aws.account：`無効化`
      * @aws.region：`無効化`
  * パターンをテスト
    * `設定しない`
  * 以下参考画像
  ![SubscriptionFilter作成画像2](README_Image/CloudWatch_CloudWatchLogs/SubscriptionFilter_Create2.png)
* ロググループ：httpd_error_log(`/var/log/httpd/error_log`のログ監視)
  * マネジメントコンソールからCloudWatchサービスのログ管理を開き以下画像の赤枠のボタンを選択しサブスクリプションフィルター作成を行う
  ![SubscriptionFilter作成画像3](README_Image/CloudWatch_CloudWatchLogs/SubscriptionFilter_Create3.png)
  * 送信先を選択
    * 送信先アカウント：`現在のアカウント`
    * Amazon Data Firehose ストリーム：`AWS-WEB-EC2-Firehose-CloudWatchLogs`
  * Permissions
    * `AWS-WEB-EC2-CloudWatchLogs-Role`
  * ログ形式とフィルターを設定
    * ログの形式：`JSON`
    * サブスクリプションフィルターのパターン：`設定しない`
    * サブスクリプションフィルター名：`AWS-WEB-EC2-httpd_error_log-SubscriptionFilter`
    * フィールド選択基準 - オプション：`設定しない`
    * システムフィールドを出力 - オプション
      * @aws.account：`無効化`
      * @aws.region：`無効化`
  * パターンをテスト
    * `設定しない`
  * 以下参考画像
  ![SubscriptionFilter作成画像4](README_Image/CloudWatch_CloudWatchLogs/SubscriptionFilter_Create4.png)

#### ３－１０ー３．アラーム作成
* マネジメントコンソールからCloudWatchサービスのアラームを開き以下画像の赤枠のボタンを選択しアラーム作成を行う
![Alarm作成画像1](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create1.png)
* CPU使用率監視のアラーム
  * メトリクスと条件の指定
    * データソース
      * `メトリクス`
    * タイプ
      * `クラシック`
    * メトリクス(`メトリクスの選択`を選択)
      * `マルチソースクエリ`を選択
        * データソース：`CloudWatch メトリクスのインサイト`
        * CloudWatch Metrics Insights - クエリビルダー
          * Query generator - 自然言語入力によるクエリの生成：`設定しない`
          * 名前空間(`スキーマ`は設定しない)：`AWS-WEB-EC2-EC2-Custom-Metrics`
          * メトリクス名：`MAX(cpu_usage_active)`
          * フィルター条件：`AutoScalingGroupName = AWS-WEB-EC2-EC2-AutoScalingGroup`
          * グループ化条件：`InstanceId`
          * 並べ替え条件：`MAX() DESC`
          * `グラフクエリ`を選択
        * `メトリクスの選択`を選択
        * 以下参考画像
        ![Alarm作成画像2](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create2.png)
      * ラベル - オプション：`設定しない`
      * 集約関数 - オプション：`設定しない`
      * 並べ替え条件：`初期設定のまま`
      * 期間：`1 分`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * q1 が次の時...：`以上`
      * ... よりも：`80`
      * その他の設定
        * アラームを実行するデータポイント：`3` / `3`
        * 欠落データの処理：`欠落データを適正 (しきい値を超えていない)として処理`
        * 評価ウィンドウ：`デフォルト (スライディングウィンドウ)`
        * ウォームアップ処理を有効にする：`無効化`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像3](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create3.png)
  * アクションの設定
    * 通知(`通知の追加`を選択)
      * アラーム状態トリガー：`アラーム状態`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
      * アラーム状態トリガー：`OK`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
    * Lambda アクション
      * `設定しない`
    * Systems Manager アクション
      * `設定しない`
    * 調査アクション - 新規
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像4](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create4.png)
  * アラームの詳細の追加
    * 名前と説明
      * アラーム名：`AWS-WEB-EC2-CPU-Alarm`
      * アラームの説明 - オプション：`設定しない`
    * タグ - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像5](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create5.png)
  * プレビューと作成
    * メトリクス
      * `初期設定のまま`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * `初期設定のまま`
    * アクション
      * `初期設定のまま`
    * アラームの詳細
      * `初期設定のまま`
    * `アラームの作成`を選択
    * 以下参考画像
    ![Alarm作成画像6](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create6.png)
* メモリ使用率監視のアラーム
  * メトリクスと条件の指定
    * データソース
      * `メトリクス`
    * タイプ
      * `クラシック`
    * メトリクス(`メトリクスの選択`を選択)
      * `マルチソースクエリ`を選択
        * データソース：`CloudWatch メトリクスのインサイト`
        * CloudWatch Metrics Insights - クエリビルダー
          * Query generator - 自然言語入力によるクエリの生成：`設定しない`
          * 名前空間(`スキーマ`は設定しない)：`AWS-WEB-EC2-EC2-Custom-Metrics`
          * メトリクス名：`MAX(mem_used_percent)`
          * フィルター条件：`AutoScalingGroupName = AWS-WEB-EC2-EC2-AutoScalingGroup`
          * グループ化条件：`InstanceId`
          * 並べ替え条件：`MAX() DESC`
          * `グラフクエリ`を選択
        * `メトリクスの選択`を選択
        * 以下参考画像
        ![Alarm作成画像7](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create7.png)
      * ラベル - オプション：`設定しない`
      * 集約関数 - オプション：`設定しない`
      * 並べ替え条件：`初期設定のまま`
      * 期間：`1 分`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * q1 が次の時...：`以上`
      * ... よりも：`80`
      * その他の設定
        * アラームを実行するデータポイント：`3` / `3`
        * 欠落データの処理：`欠落データを適正 (しきい値を超えていない)として処理`
        * 評価ウィンドウ：`デフォルト (スライディングウィンドウ)`
        * ウォームアップ処理を有効にする：`無効化`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像8](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create8.png)
  * アクションの設定
    * 通知(`通知の追加`を選択)
      * アラーム状態トリガー：`アラーム状態`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
      * アラーム状態トリガー：`OK`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
    * Lambda アクション
      * `設定しない`
    * Systems Manager アクション
      * `設定しない`
    * 調査アクション - 新規
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像4](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create4.png)
  * アラームの詳細の追加
    * 名前と説明
      * アラーム名：`AWS-WEB-EC2-Memory-Alarm`
      * アラームの説明 - オプション：`設定しない`
    * タグ - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像9](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create9.png)
  * プレビューと作成
    * メトリクス
      * `初期設定のまま`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * `初期設定のまま`
    * アクション
      * `初期設定のまま`
    * アラームの詳細
      * `初期設定のまま`
    * `アラームの作成`を選択
    * 以下参考画像
    ![Alarm作成画像10](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create10.png)
* ディスク使用率監視(/)のアラーム
  * メトリクスと条件の指定
    * データソース
      * `メトリクス`
    * タイプ
      * `クラシック`
    * メトリクス(`メトリクスの選択`を選択)
      * `マルチソースクエリ`を選択
        * データソース：`CloudWatch メトリクスのインサイト`
        * CloudWatch Metrics Insights - クエリビルダー
          * Query generator - 自然言語入力によるクエリの生成：`設定しない`
          * 名前空間(`スキーマ`は設定しない)：`AWS-WEB-EC2-EC2-Custom-Metrics`
          * メトリクス名：`MAX(disk_used_percent)`
          * フィルター条件：`AutoScalingGroupName = AWS-WEB-EC2-EC2-AutoScalingGroup`
          * グループ化条件：`InstanceId`
          * 並べ替え条件：`MAX() DESC`
          * `グラフクエリ`を選択
        * `メトリクスの選択`を選択
        * 以下参考画像
        ![Alarm作成画像11](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create11.png)
      * ラベル - オプション：`設定しない`
      * 集約関数 - オプション：`設定しない`
      * 並べ替え条件：`初期設定のまま`
      * 期間：`1 分`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * q1 が次の時...：`以上`
      * ... よりも：`80`
      * その他の設定
        * アラームを実行するデータポイント：`3` / `3`
        * 欠落データの処理：`欠落データを適正 (しきい値を超えていない)として処理`
        * 評価ウィンドウ：`デフォルト (スライディングウィンドウ)`
        * ウォームアップ処理を有効にする：`無効化`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像12](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create12.png)
  * アクションの設定
    * 通知(`通知の追加`を選択)
      * アラーム状態トリガー：`アラーム状態`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
      * アラーム状態トリガー：`OK`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
    * Lambda アクション
      * `設定しない`
    * Systems Manager アクション
      * `設定しない`
    * 調査アクション - 新規
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像4](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create4.png)
  * アラームの詳細の追加
    * 名前と説明
      * アラーム名：`AWS-WEB-EC2-Disk-Alarm`
      * アラームの説明 - オプション：`設定しない`
    * タグ - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像13](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create13.png)
  * プレビューと作成
    * メトリクス
      * `初期設定のまま`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * `初期設定のまま`
    * アクション
      * `初期設定のまま`
    * アラームの詳細
      * `初期設定のまま`
    * `アラームの作成`を選択
    * 以下参考画像
    ![Alarm作成画像14](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create14.png)
* プロセス数監視(httpd)のアラーム
  * メトリクスと条件の指定
    * データソース
      * `メトリクス`
    * タイプ
      * `クラシック`
    * メトリクス(`メトリクスの選択`を選択)
      * `マルチソースクエリ`を選択
        * データソース：`CloudWatch メトリクスのインサイト`
        * CloudWatch Metrics Insights - クエリビルダー
          * Query generator - 自然言語入力によるクエリの生成：`設定しない`
          * 名前空間(`スキーマ`は設定しない)：`AWS-WEB-EC2-EC2-Custom-Metrics`
          * メトリクス名：`MIN(procstat_lookup_pid_count)`
          * フィルター条件：`AutoScalingGroupName = AWS-WEB-EC2-EC2-AutoScalingGroup`
          * グループ化条件：`InstanceId`
          * 並べ替え条件：`MIN() ASC`
          * `グラフクエリ`を選択
        * `メトリクスの選択`を選択
        * 以下参考画像
        ![Alarm作成画像15](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create15.png)
      * ラベル - オプション：`設定しない`
      * 集約関数 - オプション：`設定しない`
      * 並べ替え条件：`初期設定のまま`
      * 期間：`1 分`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * q1 が次の時...：`以下`
      * ... よりも：`0`
      * その他の設定
        * アラームを実行するデータポイント：`3` / `3`
        * 欠落データの処理：`欠落データを適正 (しきい値を超えていない)として処理`
        * 評価ウィンドウ：`デフォルト (スライディングウィンドウ)`
        * ウォームアップ処理を有効にする：`無効化`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像16](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create16.png)
  * アクションの設定
    * 通知(`通知の追加`を選択)
      * アラーム状態トリガー：`アラーム状態`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
      * アラーム状態トリガー：`OK`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
    * Lambda アクション
      * `設定しない`
    * Systems Manager アクション
      * `設定しない`
    * 調査アクション - 新規
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像4](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create4.png)
  * アラームの詳細の追加
    * 名前と説明
      * アラーム名：`AWS-WEB-EC2-HTTPD-Alarm`
      * アラームの説明 - オプション：`設定しない`
    * タグ - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像17](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create17.png)
  * プレビューと作成
    * メトリクス
      * `初期設定のまま`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * `初期設定のまま`
    * アクション
      * `初期設定のまま`
    * アラームの詳細
      * `初期設定のまま`
    * `アラームの作成`を選択
    * 以下参考画像
    ![Alarm作成画像18](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create18.png)
* StatusCheckFailed(死活監視)のアラーム(特定AutoScalingグループ内で稼働しているEC2インスタンスに限定した基本メトリクスのデータ取得は不可 そのためアカウント内で稼働している全EC2インスタンスを評価する設定とする)
  * メトリクスと条件の指定
    * データソース
      * `メトリクス`
    * タイプ
      * `クラシック`
    * メトリクス(`メトリクスの選択`を選択)
      * `マルチソースクエリ`を選択
        * データソース：`CloudWatch メトリクスのインサイト`
        * CloudWatch Metrics Insights - クエリビルダー
          * Query generator - 自然言語入力によるクエリの生成：`設定しない`
          * 名前空間：`AWS/EC2 > インスタンス別メトリクス`
          * メトリクス名：`MAX(StatusCheckFailed)`
          * フィルター条件：`設定しない`
          * グループ化条件：`InstanceId`
          * 並べ替え条件：`MAX() DESC`
          * `グラフクエリ`を選択
        * `メトリクスの選択`を選択
        * 以下参考画像
        ![Alarm作成画像19](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create19.png)
      * ラベル - オプション：`設定しない`
      * 集約関数 - オプション：`設定しない`
      * 並べ替え条件：`初期設定のまま`
      * 期間：`1 分`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * q1 が次の時...：`以上`
      * ... よりも：`1`
      * その他の設定
        * アラームを実行するデータポイント：`3` / `3`
        * 欠落データの処理：`欠落データを適正 (しきい値を超えていない)として処理`
        * 評価ウィンドウ：`デフォルト (スライディングウィンドウ)`
        * ウォームアップ処理を有効にする：`無効化`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像20](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create20.png)
  * アクションの設定
    * 通知(`通知の追加`を選択)
      * アラーム状態トリガー：`アラーム状態`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
      * アラーム状態トリガー：`OK`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
    * Lambda アクション
      * `設定しない`
    * Systems Manager アクション
      * `設定しない`
    * 調査アクション - 新規
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像4](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create4.png)
  * アラームの詳細の追加
    * 名前と説明
      * アラーム名：`EC2-Status-Alarm`
      * アラームの説明 - オプション：`設定しない`
    * タグ - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像21](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create21.png)
  * プレビューと作成
    * メトリクス
      * `初期設定のまま`
    * プレビュー
      * `初期設定のまま`
    * 条件
      * `初期設定のまま`
    * アクション
      * `初期設定のまま`
    * アラームの詳細
      * `初期設定のまま`
    * `アラームの作成`を選択
    * 以下参考画像
    ![Alarm作成画像22](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create22.png)
* /var/log/httpd/error_log ログ監視のアラーム(文字列"error"の検出アラーム ※大文字、小文字関係なし)
  * ログクエリと条件を指定する
    * データソース
      * `ログ`
    * クエリ
    ```
    SOURCE "arn:aws:logs:ap-northeast-1:アカウントID:log-group:httpd_error_log" START=-1m END=0s |
    fields @logStream, @timestamp, @message 
    | filter @message like /(?i)ERROR/
    | sort @timestamp desc
    ```
    * アラームの状態
      * 集計されたクエリ結果 が次の時...：`以上`
      * ... よりも：`1`
      * その他の設定
        * アラームを実行するデータポイント：`1` / `1`
        * 欠落データの処理：`欠落データを適正 (しきい値を超えていない)として処理`
        * ウォームアップ処理を有効にする：`無効化`
    * スケジュール
      * 次の間隔でクエリを実行します:：`1` `分`
      * 振り返る:：`1` `分`
      * その他の設定：`設定しない`
    * IAM 権限
      * `既存のロールを使用`
      * ログクエリの実行には、特定の IAM ロールが必要です。：`AWS-WEB-EC2-CloudWatchLogs-Role`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像23](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create23.png)
  * アクションの設定
    * クエリ結果をアクションに含める (0) -  オプション
      * `設定しない`
    * 通知
      * アラーム状態トリガー：`アラーム状態`
      * 次の SNS トピックに通知を送信：`既存の SNS トピックを選択`
      * 通知の送信先:：`AWS-WEB-EC2-SNS-Topic`
    * Lambda アクション
      * `設定しない`
    * Systems Manager アクション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像24](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create24.png)
  * アラームの詳細の追加
    * 名前と説明
      * アラーム名：`AWS-WEB-EC2-httpd_error_log-ERROR-Alarm`
      * アラームの説明 - オプション：`設定しない`
    * タグ - オプション
      * `設定しない`
    * `次へ`を選択
    * 以下参考画像
    ![Alarm作成画像25](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create25.png)
  * プレビューと作成
    * ログクエリ
      * `初期設定のまま`
    * スケジュール
      * `初期設定のまま`
    * 条件
      * `初期設定のまま`
    * アクション
      * `初期設定のまま`
    * アラームの詳細
      * `初期設定のまま`
    * `ログアラームを作成`を選択
    * 以下参考画像
    ![Alarm作成画像26](README_Image/CloudWatch_CloudWatchLogs/Alarm_Create26.png)

###  ３－１１．AWS Backup
#### ３－１１ー１．RDSで実行するポイントインタイムリカバリ機能のための継続バックアップ有効化準備
* マネジメントコンソールからRDSサービスを開き以下画像の赤枠のボタンを選択し作成したRDS(aws-web-ec2-rds)の設定変更を行う
![RDS設定画像1](README_Image/AWSBackup/RDS_Setting1.png)
* 追加設定
  * バックアップ
    * バックアップ保持期間：`1`日間
    * 開始時間：`00:00`UTC
    * 期間：`0.5`時間
    * バックアップタグ
      * タグを自動バックアップにコピー：`無効化`
      * スナップショットにタグをコピー：`無効化`
    * バックアップレプリケーション
      * 別の AWS リージョンでレプリケーションを有効化：`無効化`
* 以下参考画像
![RDS設定画像2](README_Image/AWSBackup/RDS_Setting2.png)
* 変更のスケジュール
  * 変更を適用するタイミング：`すぐに適用`
* 以下参考画像
![RDS設定画像3](README_Image/AWSBackup/RDS_Setting3.png)
* マネジメントコンソールからRDSサービスを開き以下画像の赤枠から作成したRDS(aws-web-ec2-rds)のステータスが`利用可能`になっていることを確認する
![RDS設定画像4](README_Image/AWSBackup/RDS_Setting4.png)

#### ３－１１ー２．AWS Backup ボールトの作成
* マネジメントコンソールからAWS Backupサービスのボールトを開き以下画像の赤枠のボタンを選択しAWS Backup ボールト作成を行う
![Vault作成画像1](README_Image/AWSBackup/Vault_Create1.png)
* 全般
  * ボールト名：`AWS-WEB-EC2-Backup-Vault`
  * ボールトタイプ：`バックアップボールト`
  * 暗号化キー：`(デフォルト) aws/backup`
* ボールトタグ - オプション
  * `設定しない`
* 以下参考画像
![Vault作成画像2](README_Image/AWSBackup/Vault_Create2.png)

#### ３－１１ー３．AWS Backup バックアッププランの作成
* マネジメントコンソールからAWS Backupサービスのバックアッププランを開き以下画像の赤枠のボタンを選択しAWS Backup バックアッププラン作成を行う
![BackupPlan作成画像1](README_Image/AWSBackup/BackupPlan_Create1.png)
* 起動オプション
  * バックアッププランのオプション：`新しいプランを立てる`
  * バックアッププラン名：`AWS-WEB-EC2-Backup-Plan`
  * バックアッププランに追加されたタグ  - オプション：`設定しない`
* バックアップルールの設定
  * スケジュール
    * バックアップルール名：`AWS-WEB-EC2-Backup-Rule`
    * バックアップボールト：`AWS-WEB-EC2-Backup-Vault`
    * 論理エアギャップボールト (オプション)：`ボールトが選択されていません`
    * バックアップ頻度：`毎日`
  * バックアップ期間
    * 開始時間：`04`:`00` `Asia/Tokyo (UTC+09:00)`
    * 次の時間以内に開始：`1 時間`
    * 次の時間以内に完了：`2 時間`
  * ポイントインタイムリカバリ
    * ポイントインタイムリカバリ (PITR) のために継続的なバックアップを有効化：`有効化`
  * ライフサイクル
    * 合計保持期間：`5`
* バックアップインデックス - オプション
  * S3：`無効化`
  * EBS：`無効化`
* コピー先にコピー - オプション
  * `設定しない`
* 復旧ポイントに追加されたタグ - オプション
  * `設定しない`
* マルウェア保護
  * `設定しない`
* アドバンストバックアップ設定
  * アプリケーション整合性のあるバックアップ
    * Windows VSS：`無効化`
  * S3 バックアップ設定
    * ACL をバックアップ：`無効化`
    * オブジェクトタグをバックアップ：`無効化`
* 以下参考画像
![BackupPlan作成画像2](README_Image/AWSBackup/BackupPlan_Create2.png)

#### ３－１１ー４．AWS Backup バックアッププランへリソース割り当て
* マネジメントコンソールからAWS Backupサービスのバックアッププランを開き以下画像の赤枠のボタンを選択し作成したAWS Backup バックアッププラン(AWS-WEB-EC2-Backup-Plan)を開く
![Resource割り当て画像1](README_Image/AWSBackup/Resource_Assignment1.png)
* 以下画像の赤枠のボタンを選択し作成したAWS Backup バックアッププランへバックアップ対象リソースの割り当てを行う
![Resource割り当て画像2](README_Image/AWSBackup/Resource_Assignment2.png)
* EC2インスタンス割り当て
  * 全般
    * リソース割り当て名：`AWS-WEB-EC2-EC2-Backup`
    * IAM ロール：`デフォルトロールを作成`
  * リソースの選択
    * 1\. リソース選択を定義
      * `特定のリソースタイプを含める`
    * 2\. 特定のリソースタイプを選択
      * リソースタイプ：`EC2`
      * インスタンス ID：`すべてのインスタンス`
    * 3\. 選択したリソースタイプから特定のリソース ID を除外する - オプション
      * `設定しない`
    * 4\. タグを使用して選択を絞り込む - オプション(`タグを追加`を選択)
      * キー：`Backup`
      * 値の条件：`次と等しい:`
      * 値：`AWS-WEB-EC2-EC2`
  * 以下参考画像
  ![Resource割り当て画像3](README_Image/AWSBackup/Resource_Assignment3.png)
* RDS割り当て
  * 全般
    * リソース割り当て名：`aws-web-ec2-rds-Backup`
    * IAM ロール：`デフォルトロールを作成`
  * リソースの選択
    * 1\. リソース選択を定義
      * `特定のリソースタイプを含める`
    * 2\. 特定のリソースタイプを選択
      * リソースタイプ：`RDS`
      * データベース名：`すべてのデータベース`
    * 3\. 選択したリソースタイプから特定のリソース ID を除外する - オプション
      * `設定しない`
    * 4\. タグを使用して選択を絞り込む - オプション(`タグを追加`を選択)
      * キー：`Backup`
      * 値の条件：`次と等しい:`
      * 値：`aws-web-ec2-rds`
  * 以下参考画像
  ![Resource割り当て画像4](README_Image/AWSBackup/Resource_Assignment4.png)

### ３－１２．CloudFront
#### ３－１２ー１．キャッシュポリシー作成
* マネジメントコンソールからCloudFrontサービスのポリシーを開き以下画像の赤枠のボタンを選択しキャッシュを開く
![CachePolicy作成画像1](README_Image/CloudFront/CachePolicy_Create1.png)
* 以下画像の赤枠のボタンを選択しキャッシュポリシー作成を行う
![CachePolicy作成画像2](README_Image/CloudFront/CachePolicy_Create2.png)
* 詳細
  * 名前：`AWS-WEB-EC2-CachePolicy`
  * 説明 - オプション：`設定しない`
* TTL 設定
  * 最小 TTL：`0`
  * 最大 TTL：`300`
  * デフォルト TTL：`300`
* キャッシュキー設定
  * ヘッダー：`なし`
  * クエリ文字列：`指定したクエリ文字列を含める`
    * 許可：`key`
  * cookie：`なし`
* 圧縮サポート
  * Gzip：`無効化`
  * Brotli：`無効化`
* 以下参考画像
![CachePolicy作成画像3](README_Image/CloudFront/CachePolicy_Create3.png)

#### ３－１２ー２．VPCオリジン作成
* マネジメントコンソールからEC2サービスのロードバランサーを開き以下画像の赤枠のボタンを選択し作成したALB(AWS-WEB-EC2-EC2-ALB)を開く
![VPCOrigin作成画像1](README_Image/CloudFront/VPCOrigin_Create1.png)
* 以下画像の赤枠のボタンを選択しロードバランサー ARNを取得する
![VPCOrigin作成画像2](README_Image/CloudFront/VPCOrigin_Create2.png)
* マネジメントコンソールからCloudFrontサービスのVPC オリジンを開き以下画像の赤枠のボタンを選択しVPCオリジン作成を行う
![VPCOrigin作成画像3](README_Image/CloudFront/VPCOrigin_Create3.png)
* VPC オリジンを作成
  * Name：`AWS-WEB-EC2-VPCOrigin`
  * オリジン ARN：`取得したロードバランサー ARN`
  * プロトコル：`HTTP のみ`
    * HTTP port：`80`
* 以下参考画像
![VPCOrigin作成画像4](README_Image/CloudFront/VPCOrigin_Create4.png)
* マネジメントコンソールからVPCサービスのセキュリティグループを開き以下画像の赤枠のボタンを選択し作成したセキュリティグループ(AWS-WEB-EC2-ALB-Security-Group)のインバウンドルールの変更を行う
![VPCOrigin作成画像5](README_Image/CloudFront/VPCOrigin_Create5.png)
* インバウンドルール(`ルールを追加`を選択)
  * タイプ：`HTTP`
  * ソース：`カスタム`、`CloudFront-VPCOrigins-Service-SG`
  * 説明 - オプション：`設定しない`
* 以下参考画像
![VPCOrigin作成画像6](README_Image/CloudFront/VPCOrigin_Create6.png)

#### ３－１２ー３．CloudFront作成
* マネジメントコンソールからCloudFrontサービスを開き以下画像の赤枠のボタンを選択しCloudFront作成を行う
![CloudFront作成画像1](README_Image/CloudFront/CloudFront_Create1.png)
* Choose a plan
  * `Pay as you go`
  * `choose pay-as-you-go`を選択
  * 以下参考画像
  ![CloudFront作成画像2](README_Image/CloudFront/CloudFront_Create2.png)
* Get started
  * Distribution options
    * Distribution name：`AWS-WEB-EC2-CloudFront`
    * Description - optional：`設定しない`
    * Distribution type：`Single website configuration`
  * Domain
    * Route 53 managed domain - optional：`設定しない`
  * Tags - optional
    * `設定しない`
  * `Next`を選択
  * 以下参考画像
  ![CloudFront作成画像3](README_Image/CloudFront/CloudFront_Create3.png)
* Specify origin
  * Origin type
    * Origin type：`VPC オリジン`
  * Origin(`Browse VPC origins`を選択)
    * VPC origin：`AWS-WEB-EC2-VPCOrigin`
    * VPC origin endpoint：`初期設定のまま`
    * Origin path - optional：`設定しない`
  * Settings
    * オリジン設定：`Use recommended origin settings`
    * Cache settings：`Customize cache settings`
      * ビューワープロトコルポリシー：`Redirect HTTP to HTTPS`
      * 許可された HTTP メソッド：`GET, HEAD`
      * キャッシュポリシー：`AWS-WEB-EC2-CachePolicy`
      * オリジンリクエストポリシー - オプション：`設定しない`
      * レスポンスヘッダーポリシー - オプション：`設定しない`
  * `Next`を選択
  * 以下参考画像
  ![CloudFront作成画像4](README_Image/CloudFront/CloudFront_Create4.png)
* Enable security
  * Web Application Firewall (WAF)
    * `セキュリティ保護を有効にしないでください`
  * `Next`を選択
  * 以下参考画像
  ![CloudFront作成画像5](README_Image/CloudFront/CloudFront_Create5.png)
* Review and create
  * General configuration
    * `初期設定のまま`
  * Origin
    * `初期設定のまま`
  * Cache settings
    * `初期設定のまま`
  * Security
    * `初期設定のまま`
  * `Create distribution`を選択
  * 以下参考画像
  ![CloudFront作成画像6](README_Image/CloudFront/CloudFront_Create6.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontのオリジンを開く
![CloudFront作成画像7](README_Image/CloudFront/CloudFront_Create7.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontのオリジンを作成する
![CloudFront作成画像8](README_Image/CloudFront/CloudFront_Create8.png)
* 設定
  * Origin domain：`s3-sorry-page-kooki159.s3.ap-northeast-1.amazonaws.com`
  * Origin path - optional：`設定しない`
  * 名前：`初期設定のまま`
  * オリジンアクセス：`Origin access control settings (recommended)`
  * Origin access control：`Create new OAC`を選択
    * 名前：`初期設定のまま`
    * 説明 - オプション：`設定しない`
    * 署名動作：`署名リクエスト (推奨)`
      * 認証ヘッダーを上書きしない：`無効化`
    * `Create`を選択
    * 以下参考画像
    ![CloudFront作成画像9](README_Image/CloudFront/CloudFront_Create9.png)
  * `ポリシーをコピー`を選択
  * `S3 バケットアクセス許可に移動`を選択
    * 以下画像の赤枠のボタンを選択し作成したS3バケットのアクセス許可を開く
    ![CloudFront作成画像10](README_Image/CloudFront/CloudFront_Create10.png)
    * 以下画像の赤枠のボタンを選択し作成したS3バケットのバケットポリシーを編集する
    ![CloudFront作成画像11](README_Image/CloudFront/CloudFront_Create11.png)
    * バケットポリシー
      * ポリシー：`ポリシーをコピー`で取得したポリシーを貼り付ける
    * 以下参考画像
    ![CloudFront作成画像12](README_Image/CloudFront/CloudFront_Create12.png)
  * カスタムヘッダーを追加 - オプション：`設定しない`
  * Enable Origin Shield：`いいえ`
  * 追加設定：`初期設定のまま`
* 以下参考画像
![CloudFront作成画像13](README_Image/CloudFront/CloudFront_Create13.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontのオリジングループを作成する  
![CloudFront作成画像14](README_Image/CloudFront/CloudFront_Create14.png)
* 設定
  * オリジン(`追加`を選択)
    * 1：`origin-internal-AWS-WEB-EC2-EC2-ALB-~`
    * 2：`s3-sorry-page-kooki159.s3.ap-northeast-1.amazonaws.com`
  * 名前：`AWS-WEB-EC2-CloudFront-OriginGroup`
  * フェイルオーバー基準
    * 400 Bad Request：`無効化`
    * 403 Forbidden：`無効化`
    * 404 Not found：`無効化`
    * 416 Range Not Satisfiable：`無効化`
    * 429 Too Many Requests：`無効化`
    * 500 Internal server error：`有効化`
    * 502 Bad gateway：`有効化`
    * 503 Service unavailable：`有効化`
    * 504 Gateway timeout：`有効化`
* 以下参考画像
![CloudFront作成画像15](README_Image/CloudFront/CloudFront_Create15.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontのビヘイビアを開く
![CloudFront作成画像16](README_Image/CloudFront/CloudFront_Create16.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontのデフォルトビヘイビアを編集する  
![CloudFront作成画像17](README_Image/CloudFront/CloudFront_Create17.png)
* Settings
  * オリジンとオリジングループ：`AWS-WEB-EC2-CloudFront-OriginGroup`
  * オブジェクトを自動的に圧縮：`Yes`
  * ビューワー
    * ビューワープロトコルポリシー：`Redirect HTTP to HTTPS`
    * 許可された HTTP メソッド：`GET, HEAD`
    * ビューワーのアクセスを制限する：`No`
  * キャッシュキーとオリジンリクエスト
    * `Cache policy and origin request policy (recommended)`
    * キャッシュポリシー：`AWS-WEB-EC2-CachePolicy`
    * オリジンリクエストポリシー - オプション：`設定しない`
    * レスポンスヘッダーポリシー - オプション：`設定しない`
  * 追加設定：`設定しない`
* 関数の関連付け - オプション
  * ビューワーリクエスト：`関連付けなし`
  * ビューワーレスポンス：`関連付けなし`
  * オリジンリクエスト：`関連付けなし`
  * オリジンレスポンス：`関連付けなし`
* 以下参考画像
![CloudFront作成画像18](README_Image/CloudFront/CloudFront_Create18.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontの一般を開く
![CloudFront作成画像19](README_Image/CloudFront/CloudFront_Create19.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontの設定を編集する
![CloudFront作成画像20](README_Image/CloudFront/CloudFront_Create20.png)
* General
  * Description - optional：`設定しない`
  * Alternative domain name (CNAMEs) - optional：`設定しない`
  * Custom SSL certificate - optional：`設定しない`
  * Supported HTTP versions
    * HTTP/2：`有効化`
    * HTTP/3：`無効化`
  * Default root object - optional：`index.php`
  * Use cache tags for cache invalidation：`無効化`
* Connectivity
  * Price class：`Use all edge locations (best performance)`
  * IPv6：`オン`
  * Viewer mutual authentication (mTLS)：`無効化`
* 以下参考画像
![CloudFront作成画像21](README_Image/CloudFront/CloudFront_Create21.png)

### ３－１３．Route53 ＆ CertificateManager
#### ３－１３ー１．ドメイン登録
* マネジメントコンソールからRoute53サービスの登録済みドメインを開き以下画像の赤枠のボタンを選択しドメイン登録を行う
![Domain登録画像1](README_Image/Route53_CertificateManager/Domain_Registration1.png)
* ドメインの検索
  * ドメインが使用可能かを確認する：`aws-web-ec2-kooki159.click`
  * `検索`を選択
* 検索結果
  * `aws-web-ec2-kooki159.click 完全一致`を選択
* 推奨される使用可能なドメイン
  * `設定しない`
* 選択されたドメイン
  * `チェックアウトに進む`を選択
* 以下参考画像
![Domain登録画像2](README_Image/Route53_CertificateManager/Domain_Registration2.png)
* 他の拡張子でもブランドを保護しましょう
  * `スキップ`を選択
* 以下参考画像
![Domain登録画像3](README_Image/Route53_CertificateManager/Domain_Registration3.png)
* 料金
  * ドメインの料金オプション
    * 期間 (料金)：`1 年 (3.00 USD)`
    * 自動更新
      * オン：`有効化`
  * `次へ`を選択
  * 以下参考画像
  ![Domain登録画像4](README_Image/Route53_CertificateManager/Domain_Registration4.png)
* 連絡先情報
  * 登録者の連絡先
    * 一般情報
      * 連絡先のタイプ：`個人`
      * 名：`自分の名前`
      * 姓：`自分の苗字`
      * E メール：`任意のメールアドレス`
      * 電話番号：`任意の電話番号`
    * 住所情報
      * 住所 1：`自宅住所`
      * 国：`自宅住所に合わせる`
      * 州/地域：`自宅住所に合わせる`
      * 市区町村：`自宅住所に合わせる`
      * 郵便番号：`自宅住所に合わせる`
  * 管理者の連絡先
    * 登録者の連絡先と同じ：`有効化`
  * 技術者の連絡先
    * 登録者の連絡先と同じ：`有効化`
  * 請求に関する連絡先
    * 登録者の連絡先と同じ：`有効化`
  * プライバシーの保護
    * aws-web-ec2-kooki159.click のすべての連絡先のプライバシー保護をオンにする：`有効化`
  * `次へ`を選択
  * 以下参考画像
  ![Domain登録画像5](README_Image/Route53_CertificateManager/Domain_Registration5.png)
* 確認して送信
  * ドメインの料金オプション
    * `初期設定のまま`
  * 連絡先情報
    * `初期設定のまま`
  * 利用規約
    * 私は、Amazon Route 53 ドメイン名登録エンドユーザー契約を読んで同意します。また、ドメイン運用料金は返金不可であり、AWS クレジットを使用してドメイン運用料金を支払うことができないことも理解しています。：`有効化`
  * `送信`を選択
  * 以下参考画像
  ![Domain登録画像6](README_Image/Route53_CertificateManager/Domain_Registration6.png)

#### ３－１３ー２．証明書取得 ＆ レコード登録
* マネジメントコンソールからCloudFrontサービスを開き以下画像の赤枠のボタンを選択し作成したCloudFront(AWS-WEB-EC2-CloudFront)を開く
![Record登録画像1](README_Image/Route53_CertificateManager/Record_Registration1.png)
* 以下画像の赤枠のボタンを選択し作成したCloudFrontの設定を編集する
![Record登録画像2](README_Image/Route53_CertificateManager/Record_Registration2.png)
* General
  * Alternative domain name (CNAMEs) - optional(`項目を追加`を選択)
    * `aws-web-ec2-kooki159.click`
  * Custom SSL certificate - optional(`Request certificate`を選択)
    * 証明書をリクエスト
      * `次へ`を選択
      * 以下参考画像
      ![Certificate取得画像1](README_Image/Route53_CertificateManager/Certificate_Get1.png)
    * パブリック証明書をリクエスト
      * ドメイン名
        * 完全修飾ドメイン名：`aws-web-ec2-kooki159.click`
      * エクスポートを許可
        * `エクスポートを無効にする`
      * 検証方法
        * `DNS 検証`
      * キーアルゴリズム
        * `RSA 2048`
      * タグ
        * `設定しない`
      * `リクエスト`を選択
      * 以下参考画像
      ![Certificate取得画像2](README_Image/Route53_CertificateManager/Certificate_Get2.png)
    * 以下画像の赤枠のボタンを選択し取得した証明書のレコード作成を行う
    ![Certificate取得画像3](README_Image/Route53_CertificateManager/Certificate_Get3.png)
    * Amazon Route 53 で DNS レコードを作成
      * aws-web-ec2-kooki159.click：`有効化`
    * 以下参考画像
    ![Certificate取得画像4](README_Image/Route53_CertificateManager/Certificate_Get4.png)
    * 以下画像の赤枠から取得した証明書のステータスが`発行済み`になっていることを確認する(`発行済み`になるまで少し時間がかかる可能性あり 30分ほど待つ)
    ![Certificate取得画像5](README_Image/Route53_CertificateManager/Certificate_Get5.png)
    * CloudFrontの設定画面に戻り`aws-web-ec2-kooki159.click`を選択
      * Legacy clients support - $600/month prorated charge applies. Most customers do not need this.：`無効化`
      * Security policy：`TLSv1.2_2021 (推奨)`
* 以下参考画像
![Record登録画像3](README_Image/Route53_CertificateManager/Record_Registration3.png)
* マネジメントコンソールからRoute53サービスのホストゾーンを開き以下画像の赤枠のボタンを選択しドメイン登録時に作成されたホストゾーン(aws-web-ec2-kooki159.click)を開く
![Record登録画像4](README_Image/Route53_CertificateManager/Record_Registration4.png)
* 以下画像の赤枠のボタンを選択し作成されたホストゾーンのレコードを作成する
![Record登録画像5](README_Image/Route53_CertificateManager/Record_Registration5.png)
* レコードをクイック作成
  * レコード名：`設定しない`
  * レコードタイプ：`A - IPv4 アドレスと一部の AWS リソースにトラフィックをルーティングします。`
  * エイリアス：`有効化`
  * トラフィックのルーティング先：`CloudFront ディストリビューションへのエイリアス`、`aws-web-ec2-kooki159.click`
  * ルーティングポリシー：`シンプルルーティング`
* 以下参考画像
![Record登録画像6](README_Image/Route53_CertificateManager/Record_Registration6.png)

### ３－１４．AWS WAF
#### ３－１４ー１．AWS WAF作成
* マネジメントコンソールからAWS WAFサービスを開き以下画像の赤枠のボタンを選択しAWS WAF作成を行う
![AWSWAF作成画像1](README_Image/AWSWAF/WAF_Create1.png)
* アプリについて教えてください
  * アプリカテゴリ：`コンテンツおよび公開システム`
  * アプリケーションフォーカス：`ウェブ`
* 保護するリソースを選択(`リソースを追加` -> `CloudFront リソースまたは Amplify リソースを追加`を選択)
  * `aws-web-ec2-kooki159.click`、`CloudFront ディストリビューション`
* 初期の保護を選択
  * `AWS WAF が提供するすべての保護から独自のパックを構築`
    * ルール1
      * `AWS マネージドルールグループ`
      * `Core rule set`
        * 詳細
          * `初期設定のまま`
        * 検査
          * `すべてのリクエスト`
        * ルールオーバーライド
          * `初期設定のまま`
        * 新しいバージョンに関する SNS 通知を受け取るには、サブスクライブしてください。
          * `設定しない`
        * `ルールを追加`を選択
        * 以下参考画像
        ![AWSWAF作成画像2](README_Image/AWSWAF/WAF_Create2.png)
    * ルール2(`ルールを追加`を選択)
      * `カスタムルール`
      * `IP ベースのルール`
        * アクション：`Block`
        * ルール名：`SourceIP_Block`
        * ステートメント
          * 既存の IP セットを使用：`無効化`
        * IP アドレスバージョン：`IPv4`
        * IP アドレス (CIDR 形式)：`設定しない`
        * ルール設定：`初期設定のまま`
        * カスタムレスポンス - オプション：`設定しない`
        * ラベルを追加 - オプション：`設定しない`
        * `ルールを追加`を選択
        * 以下参考画像
        ![AWSWAF作成画像3](README_Image/AWSWAF/WAF_Create3.png)
* 名前を付けて、説明を入力
  * 名前：`AWS-WEB-EC2-WAF`
  * 説明 - オプション：`設定しない`
* 保護パック (ウェブ ACL) をカスタマイズ - オプション
  * `設定しない`
* 以下参考画像
![AWSWAF作成画像4](README_Image/AWSWAF/WAF_Create4.png)

## ４．稼働テスト
### ４－１．リソース
* EC2 ＆ S3(画像用) ＆ SecretsManager(RDS Login用)
  * Webページ表示テスト
    * Webページ情報、画像名情報はすべてRDSの中に設定されているためAWS SDK(PHP)にてSecretesManagerへ認証情報取得、RDSへ接続できていることを確認
    * RDSから取得した情報からWebページの表示およびAWS SDK(PHP)にてS3に保存されている画像もWebページ上に表示できていることを確認
    ![Webページ表示テスト画像1](README_Image/OperationTest/EC2_ImageS3_SecretsManager/WebPage_Test1.png)
* RDS
  * AZ切り替えテスト
    * 赤枠からプライマリリージョンがap-northeast-1cであることを確認
    ![AZ切り替えテスト画像1](README_Image/OperationTest/RDS/AZFailover_Test1.png)
    * フェイルオーバーで再起動を実行することでAZ切り替えを行う
    ![AZ切り替えテスト画像2](README_Image/OperationTest/RDS/AZFailover_Test2.png)
    * 赤枠からプライマリリージョンがap-northeast-1aに切り替わっていることを確認
    ![AZ切り替えテスト画像3](README_Image/OperationTest/RDS/AZFailover_Test3.png)
    * AZ切り替えを実施しても無事にWebページを表示できていることを確認 
    ![AZ切り替えテスト画像4](README_Image/OperationTest/RDS/AZFailover_Test4.png)
  * レコード削除 ＆ Webページ表示テスト
    * 5位のカワウソのレコード削除を行う
    ![レコード削除＆Webページ表示テスト画像1](README_Image/OperationTest/RDS/RecordDelete_Test1.png)
    * Webページで反映されていることを確認
    ![レコード削除＆Webページ表示テスト画像2](README_Image/OperationTest/RDS/RecordDelete_Test2.png)
* AutoScalingGroup
  * オートスケーリングテスト
    * 現在稼働中のEC2が2台であることを確認
    ![オートスケーリングテスト画像1](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test1.png)
    * 赤枠から2台で稼働中であることを確認
    ![オートスケーリングテスト画像2](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test2.png)
    * 稼働中のEC2でyesコマンドを実行することでCPUに負荷をかけてオートスケールアウトを実行させる
    ![オートスケーリングテスト画像3](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test3.png)
    * 稼働中のEC2が4台にスケールアウトされていることを確認
    ![オートスケーリングテスト画像4](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test4.png)
    * 赤枠から4台にスケールアウトされていることを確認
    ![オートスケーリングテスト画像5](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test5.png)
    * 稼働中のEC2でkillコマンドを実行することでyesコマンドを停止させオートスケールインを実行させる
    ![オートスケーリングテスト画像6](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test6.png)
    * 稼働中のEC2が2台にスケールインされていることを確認
    ![オートスケーリングテスト画像7](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test7.png)
    * 赤枠から2台にスケールインされていることを確認
    ![オートスケーリングテスト画像8](README_Image/OperationTest/AutoScalingGroup/AutoScaling_Test8.png)

### ４－２．ネットワーク
* Route53 ＆ CertificateManager
  * DNS名前解決 ＆ SSL証明書確認テスト
    * aws-web-ec2-kooki159.clickでWebページへアクセスできているかつSSL証明書も有効であることを確認
    ![DNS名前解決＆SSL証明書確認テスト画像1](README_Image/OperationTest/Route53_CertificateManager/DNSResolution_CheckSSLCertificate_Test1.png)
* CloudFront ＆ ALB ＆ AutoScalingGroup ＆ S3(Sorryページ用)
  * Webページのキャッシュテスト
    * 赤枠からCloudFrontにてキャッシュされていないことを確認
	   ![Webページのキャッシュテスト画像1](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebCache_Test1.png)
    * 再度アクセスしたところ赤枠からCloudFrontにてキャッシュされていることを確認
	   ![Webページのキャッシュテスト画像2](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebCache_Test2.png)
  * Webサービス障害テスト
    * Webサービスが正常に稼働していることを確認
    ![Webサービス障害テスト画像1](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebsiteDown_Test1.png)
    * 稼働中のEC2でsystemctl stopコマンドを実行することでApacheを停止させ疑似的に障害を発生させる
    ![Webサービス障害テスト画像2](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebsiteDown_Test2.png)
    * WebページがCloudFrontでキャッシュされていない場合、S3に保存されている障害用ページ(Sorryページ)が表示されることを確認
    ![Webサービス障害テスト画像3](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebsiteDown_Test3.png)
    * ALBのヘルスチェックとAutoScalingの機能によりEC2が新しく作成されていることを確認
    ![Webサービス障害テスト画像4](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebsiteDown_Test4.png)
    * S3に保存されている障害用ページ(Sorryページ)がCloudFrontでキャッシュされていない場合、Webサービスが正常に稼働していることを確認
    * 障害用ページ(Sorryページ)はS3のアップロードで設定したメタデータにてキャッシュを30秒に設定しているため復旧に最大30秒かかる(即時復旧はされない)
    ![Webサービス障害テスト画像5](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/WebsiteDown_Test5.png)
  * HTTPSリダイレクトテスト
    * ブラウザのURL欄にてHTTPでアクセスするように記載
    ![HTTPSリダイレクトテスト画像1](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/HTTPSRedirection_Test1.png)
    * HTTPSへリダイレクトされたことを確認
    ![HTTPSリダイレクトテスト画像2](README_Image/OperationTest/CloudFront_ALB_AutoScalingGroup_SorryPageS3/HTTPSRedirection_Test2.png)
* AWS WAF
  * 送信元IPブロックテスト
    * Webページへ正常にアクセスできることを確認
    ![送信元IPブロックテスト画像1](README_Image/OperationTest/AWSWAF/SourceIPBlock_Test1.png)
    * 自分の利用しているIPアドレスを確認する
      * [利用IPアドレス確認サイト](https://www.cman.jp/network/support/go_access.cgi)
    * AWS WAFで設定したIP ベースのブロックルールのIPセットへ自分の利用しているIPアドレスを登録する
    ![送信元IPブロックテスト画像2](README_Image/OperationTest/AWSWAF/SourceIPBlock_Test2.png)
    * Webページへアクセスできないことを確認
    ![送信元IPブロックテスト画像3](README_Image/OperationTest/AWSWAF/SourceIPBlock_Test3.png)

### ４－３．その他サービス
* CloudWatch ＆ CloudWatchLogs
  * 監視メトリクスデータ確認テスト
    * カスタムメトリクスで設定したCPU使用率監視が正常に監視できていることを確認
    * 以下には掲載しないがその他基本、カスタムメトリクスの監視も正常に監視できていることを確認済み
    ![監視メトリクスデータ確認テスト画像1](README_Image/OperationTest/CloudWatch_CloudWatchLogs/CloudWatch_Test1.png)
    * スケールアウトされて作成された新しいEC2も監視できていることを確認
    ![監視メトリクスデータ確認テスト画像2](README_Image/OperationTest/CloudWatch_CloudWatchLogs/CloudWatch_Test2.png)
  * ログ監視データ確認テスト
    * ログ監視で設定したApacheのアクセスログ監視が正常に取得できていることを確認
    * 以下には掲載しないがApacheのエラーログ監視も正常に取得できていることを確認済み
    ![ログ監視データ確認テスト画像1](README_Image/OperationTest/CloudWatch_CloudWatchLogs/CloudWatchLogs_Test1.png)
    * スケールアウトされて作成された新しいEC2もログ取得できていることを確認
    ![ログ監視データ確認テスト画像2](README_Image/OperationTest/CloudWatch_CloudWatchLogs/CloudWatchLogs_Test2.png)
* SNS
  * 監視メトリクスデータのアラームテスト
    * CPU使用率監視のアラーム設定にて閾値(使用率80％以上)を越えていないことを確認
    ![監視メトリクスデータのアラームテスト画像1](README_Image/OperationTest/SNS/CloudWatchAlarm_Test1.png)
    * 稼働中のEC2でyesコマンドを実行することでCPUに負荷をかける
    ![監視メトリクスデータのアラームテスト画像2](README_Image/OperationTest/SNS/CloudWatchAlarm_Test2.png)
    * 閾値(使用率80％以上)を越えてアラームが発砲していることを確認
    ![監視メトリクスデータのアラームテスト画像3](README_Image/OperationTest/SNS/CloudWatchAlarm_Test3.png)
    * アラームメールも届いていることを確認
    ![監視メトリクスデータのアラームテスト画像4](README_Image/OperationTest/SNS/CloudWatchAlarm_Test4.png)
    * 稼働中のEC2でkillコマンドを実行することでyesコマンドを停止させる
    ![監視メトリクスデータのアラームテスト画像5](README_Image/OperationTest/SNS/CloudWatchAlarm_Test5.png)
    * 閾値(使用率80％以上)を下回りアラームが停止していることを確認
    ![監視メトリクスデータのアラームテスト画像6](README_Image/OperationTest/SNS/CloudWatchAlarm_Test6.png)
    * 復旧メールも届いていることを確認
    ![監視メトリクスデータのアラームテスト画像7](README_Image/OperationTest/SNS/CloudWatchAlarm_Test7.png)
  * ログ監視データのアラームテスト
    * 稼働中のEC2で以下コマンドを実行することでApacheのエラーログにエラー文字列を出力させる
    * 今回は大文字、小文字関係なく特定の文字列(error)が検出されたらアラームを発砲する設定であるため大文字、小文字を混ぜた文字列(Error)を出力させる
    ```
    echo "Error" >> /var/log/httpd/error_log
    ```
    ![ログ監視データのアラームテスト画像1](README_Image/OperationTest/SNS/CloudWatchLogsAlarm_Test1.png)
    * 閾値(1件以上)を越えてアラームが発砲していることを確認
    ![ログ監視データのアラームテスト画像2](README_Image/OperationTest/SNS/CloudWatchLogsAlarm_Test2.png)
    * アラームメールも届いていることを確認
    ![ログ監視データのアラームテスト画像3](README_Image/OperationTest/SNS/CloudWatchLogsAlarm_Test3.png)
* S3(CloudWatchログ保管用) ＆ Firehose(ログ中継用)
  * 監視メトリクスデータ保管テスト
    * S3(CloudWatchログ保管用)に保存されていることを確認
    ![監視メトリクスデータ保管テスト画像1](README_Image/OperationTest/CloudWatchSaveS3_Firehose/CloudWatchSave_Test1.png)
    * 保存されているファイルの中身は監視メトリクスデータであることを確認
    ![監視メトリクスデータ保管テスト画像2](README_Image/OperationTest/CloudWatchSaveS3_Firehose/CloudWatchSave_Test2.png)
  * ログ監視データ保管テスト
    * S3(CloudWatchログ保管用)に保存されていることを確認
    ![ログ監視データ保管テスト画像1](README_Image/OperationTest/CloudWatchSaveS3_Firehose/CloudWatchLogsSave_Test1.png)
    * 保存されているファイルの中身はログ監視データであることを確認
    ![ログ監視データ保管テスト画像2](README_Image/OperationTest/CloudWatchSaveS3_Firehose/CloudWatchLogsSave_Test2.png)
* SystemsManager
  * SessionManagerを用いたEC2接続テスト
    * EC2の接続からSSM セッションマネージャーを選択しEC2へ接続を行う
    ![EC2接続テスト画像1](README_Image/OperationTest/SystemsManager/SessionManager_Test1.png)
    * 接続できていることを確認
    ![EC2接続テスト画像2](README_Image/OperationTest/SystemsManager/SessionManager_Test2.png)
  * ParameterStoreとRunCommandを用いたCloudWatchAgent設定変更テスト
    * CloudWatchAgent設定用ParameterStoreにて以下swap使用率監視を追加する
    ```
    "swap": {
        "measurement": ["swap_used_percent"],
        "metrics_collection_interval": 60
    }
    ```
    ![CloudWatchAgent設定変更テスト画像1](README_Image/OperationTest/SystemsManager/CloudWatchAgentSetting_Test1.png)
    * RunCommandを実行することでParameterStoreに入力したCloudWatchAgent設定を稼働中のEC2に反映させる
    ![CloudWatchAgent設定変更テスト画像2](README_Image/OperationTest/SystemsManager/CloudWatchAgentSetting_Test2.png)
    * 稼働中のEC2でswap使用率監視ができていることを確認
    ![CloudWatchAgent設定変更テスト画像3](README_Image/OperationTest/SystemsManager/CloudWatchAgentSetting_Test3.png)
* AWS Backup
  * Backup確認テスト
    * バックアップボールトからEC2およびRDSのバックアップが取得されていることを確認
    ![Backup確認テスト画像1](README_Image/OperationTest/AWSBackup/Backup_Test1.png)
  * RDS復旧テスト
    * Webページへ正常にアクセスできることを確認
    ![RDS復旧テスト画像1](README_Image/OperationTest/AWSBackup/RDSRestore_Test1.png)
    * 5位のカワウソのレコード削除を行う
    ![RDS復旧テスト画像2](README_Image/OperationTest/AWSBackup/RDSRestore_Test2.png)
    * Webページで反映されていることを確認
    ![RDS復旧テスト画像3](README_Image/OperationTest/AWSBackup/RDSRestore_Test3.png)
    * バックアップボールトに保存されているRDSのバックアップから復元する
    ![RDS復旧テスト画像4](README_Image/OperationTest/AWSBackup/RDSRestore_Test4.png)
    * SecretsManagerのシークレットキーを新しく作成したRDS設定に合わせる
    ![RDS復旧テスト画像5](README_Image/OperationTest/AWSBackup/RDSRestore_Test5.png)
    * レコード削除前の正常なWebページが表示されていることを確認
    ![RDS復旧テスト画像6](README_Image/OperationTest/AWSBackup/RDSRestore_Test6.png)

## ５．見積もり
### ５－１．最終見積もり
* 税抜き価格
  * `203.37USD/月`
  * `2440.44USD/年`
* 税込み価格
  * `223.71USD/月`
  * `2684.48USD/年`
* 税込み価格 日本円(1USD=160円)
  * `35794円/月`
  * `429517円/年`

### ５－２．見積もりURL
* https://calculator.aws/#/estimate?id=69496078fc7713c1977c051d11837025900ad9fb
  * 注意点1：税抜き価格
  * 注意点2：CloudWatch メトリクスストリームについてこの見積もりツールでは設定できない(0.66USD/月分手動で加算する必要あり)
  * 注意点3：ドメイン(aws-web-ec2-kooki159.click)にかかるコストは設定していない(今回のドメインでは3.00USD/年かかるが見積もりに加えていない)

### ５－３．詳細パラメータでは確認できない見積もり設定について(わからない部分は検証作業で利用するおおよその想定値を設定)
#### ５－３ー１．EC2
* AWS Backup
  * バックアップされるプライマリデータの量：`2.17GB/月`
    * AMIで取得したフルスナップショットのサイズに合わせて設定
  * プライマリデータの推定される日単位の変化率：`0.1％`
    * 1日の追加、更新、削除データが2.17MB発生する ほぼ変わらない想定で設定

#### ５－３ー２．RDS
* AWS Backup
  * バックアップされるプライマリデータの量：`671MB/月`
    * 最初に取得したシステムスナップショットのサイズに合わせて設定
  * プライマリデータの推定される日単位の変化率：`0.1％`
    * 1日の追加、更新、削除データが0.671MB発生する ほぼ変わらない想定で設定

#### ５－３ー３．ネットワーク
* Route53
  * 標準クエリ：`500回/月`
    * 検証作業でCloudFrontへ500アクセスあることを想定
* CloudFront
  * `全て無料で収まるため設定しない`
    * リクエストデータ転送量：2GB/月
    * レスポンスデータ転送量：8GB/月
    * リクエスト数：3000回/月
      * 検証作業でCloudFrontへ500アクセスあることを想定しているため以下計算を実施
        * 1Webページ+画像5枚=6リクエスト
        * 6リクエスト×500アクセス=3000リクエスト/月
* ALB
  * 処理されたバイト (EC2 インスタンスおよび IP アドレスのターゲットとして)：`1GB/月`
    * リクエストデータ転送量：0.2GB/月
      * CloudFrontの1/10のデータ転送量に設定
    * レスポンスデータ転送量：0.8GB/月
      * CloudFrontの1/10のデータ転送量に設定
* NAT GW
  * NAT ゲートウェイごとに処理されたデータ：`0.6GB/月`
    * リクエストデータ転送量：0.2GB/月
    * レスポンスデータ転送量：0.4GB/月
* 各VPCエンドポイント
  * AWS リージョン内のすべての VPCE インターフェイスエンドポイントで処理されたデータの合計：`1GB/月`
    * リクエストデータ転送量：0.5GB/月
    * レスポンスデータ転送量：0.5GB/月
* NAT Gateway→Internetへのデータ転送量(アウトバウンドデータ転送のみ)
  * 送信データ転送(Internet)：`0.2GB/月だが100GB/月まで無料で収まるため設定しない`
    * リクエストデータ転送量：0.2GB/月
      * NAT GWのリクエストデータ転送量と同じ値
* EC2(ap-northeast-1a)～NAT Gateway(ap-northeast-1c)のAZ間データ転送量
  * リージョン内データ転送：`0.3GB/月だが1GBより下は設定できないため設定しない`
    * リクエストデータ転送量：0.1GB/月
      * NAT GWのリクエストデータ転送量の半分
    * レスポンスデータ転送量：0.2GB/月
      * NAT GWのレスポンスデータ転送量の半分
* EC2(ap-northeast-1c)～RDS(ap-northeast-1a)のAZ間データ転送量
  * リージョン内データ転送：`0.5GB/月だが1GBより下は設定できないため設定しない`
    * リクエストデータ転送量：0.1GB/月
      * RDSへのリクエストデータ転送量が0.2GB発生するとしてその半分
    * レスポンスデータ転送量：0.4GB/月
      * RDSへのレスポンスデータ転送量が0.8GB発生するとしてその半分
* その他
  * 構成上、VPCエンドポイントへのAZ間データ転送は発生するが`VPCエンドポイントのAZ間データ転送料金が発生しないため設定しない`

#### ５－３ー４．S3
* WEBサービス Sorryページ用 S3
  * S3 Standard ストレージ：`0.000000711GB/月`
    * 実際のサイズが711Bであることを確認
  * S3 Standard からの GET、SELECT、および他のすべてのリクエスト：`10回/月`
    * 障害検証で最大10回アクセスすることを想定
* WEBサービス 画像用 S3
  * S3 Standard ストレージ：`0.0006252GB/月`
    * 実際のサイズが625.2KBであることを確認
  * S3 Standard からの GET、SELECT、および他のすべてのリクエスト：`250回/月`
    * 検証作業でCloudFrontへ500アクセスあることを想定しておりキャッシュされずALBに流れるデータ転送量は1/10とするためWebページのアクセスも1/10の50アクセスとなる
    * Webページでは画像を5枚表示することになっており画像1枚づつS3へリクエストを投げるため以下計算を実施
      * 50アクセス×画像5枚=250リクエスト/月
* WEBサービス CloudWatchログ保管用 S3
  * S3 Standard ストレージ：`0.1GB/月`
    * CloudWatch監視データ：0.5GB/月
    * CloudWatchLogs監視データ：0.5GB/月
    * 合計監視データ：1GB/月
      * このバケットはライフサイクルルールによって3日間しか保存されないため以下計算を実施
        * (1GB÷30.5日)×3日=0.1GB/月
  * S3 Standard に対する PUT、COPY、POST、LIST リクエスト：`197280回/月`
    * 監視メトリクスデータがS3に保存されるファイルの数：87480ファイル/月
      * 1分間隔でS3に監視メトリクスデータを送信しており通常2台で稼働させているため以下計算を実施
        * 60分×2台=120ファイル/時
        * 120ファイル/時×24時間×30.5日=87480ファイル/月
    * ログ監視データがS3に保存されるファイルの数：109800ファイル/月
      * ALBから30秒間隔でEC2にヘルスチェックが走っているためアクセスログは必ず発生する 
      * また状況によってエラーログも発生するため正確なファイル数を求めることは難しい
      * 1分間隔でS3にログ監視データを送信しており通常2台で稼働させているため1時間に120ファイル以上は確実
      * そのため150ファイル/時でS3に保存されていると想定し以下計算を実施
        * 150ファイル/時×24時間×30.5日=109800ファイル/月
  * S3 Standard からの GET、SELECT、および他のすべてのリクエスト：`10回/月`
    * 検証で最大10回CloudWatchログファイルを確認することを想定

#### ５－３ー５．監視関連サービス
* Amazon CloudWatch 
  * メトリクスの数 (詳細メトリクスとカスタムメトリクスを含む)：`8個/月であるが10個/月まで無料で収まるため設定しない`
    * 通常稼働では無料枠で使えるがAutoScalingの動作によって課金が発生する
    * カスタムメトリクスは1台につき4個であり通常2台で稼働させているため以下計算を実施
      * 4個×2台=8個/月
  * CloudWatch Logs に配信された標準ログ：`0.5GB/月であるが5GB/月以下まで無料で収まるため設定しない`
    * WEBサービス CloudWatchログ保管用 S3のCloudWatchLogs監視データと同じ値を設定
  * Logs Insights クエリ (ログデータの分析)：`0.5GB/月であるが5GB/月以下まで無料で収まるため設定しない`
    * CloudWatchLogsのアラーム設定にてLogs Insightsのクエリスキャン量に応じた料金が発生するが今回は無料枠で収まる
  * 標準解像度アラームメトリクスの数：`1個/月であるが10個/月まで無料で収まるため設定しない`
    * CloudWatchLogsのアラーム設定にて標準解像度アラームメトリクス数に加算されるが今回は無料枠で収まる
  * メトリクスインサイトクエリで定義されたアラームの数：`5`
    * 以下メトリクスアラームを設定しているため5つとなる
      * StatusCheckFailed(死活監視)
      * CPU使用率監視
      * メモリ使用率監視
      * ディスク使用率監視(/)
      * プロセス数監視(httpd)
  * 各メトリクスインサイトクエリでスキャンされたメトリクスの平均数：`2`
    * 通常2台で稼働させているため2つとなる
* Amazon Simple Notification Service (SNS)
  * リクエスト：`30回/月`
    * 検証作業でCloudWatchのアラームが最大30回あることを想定
  * EMAIL/EMAIL-JSON 通知：`30回/月`
    * リクエストと同じ数を設定
* Firehose(CloudWatch監視メトリクスデータログ中継用)
  * データインジェクトのレコード数：`87480/月`
    * WEBサービス CloudWatchログ保管用 S3の監視メトリクスデータがS3に保存されるファイルの数と同じ値を設定
  * 平均の JQ 処理予想時間：`2`
    * 1回のJQ 処理に平均50msかかると想定し以下計算を実施
      * 87480/月×50ms=4374000ms
      * 4374000ms÷1000÷3600=1.2時間(整数しか入力できないため切り上げして2時間で設定)
* Firehose(CloudWatchLogsログ監視データログ中継用)
  * データインジェクトのレコード数：`109800/月`
    * WEBサービス CloudWatchログ保管用 S3のログ監視データがS3に保存されるファイルの数と同じ値を設定
  * 平均の JQ 処理予想時間：`2`
    * 1回のJQ 処理に平均50msかかると想定し以下計算を実施
      * 109800/月×50ms=5490000ms
      * 5490000ms÷1000÷3600=1.5時間(整数しか入力できないため切り上げして2時間で設定)

#### ５－３ー６．セキュリティ関連サービス
* AWS Certificate Manager
  * `全て無料で収まるため設定しない`
* AWS Web Application Firewall (WAF)
  * すべてのウェブ ACL で受信されたウェブリクエストの数：`3000回/月`
    * CloudFrontのリクエスト数と同じ値を設定
* AWS Secrets Manager
  * API 呼び出しの数：`50回/月`
    * 検証作業でCloudFrontへ500アクセスあることを想定しておりキャッシュされずALBに流れるデータ転送量は1/10とするためWebページのアクセスも1/10の50アクセスとなる
    * Webページのアクセス1回でAPIの呼び出しが1回発生するため以下計算を実施
      * 50アクセス×1Webページ=50リクエスト/月

#### ５－３ー７．システム管理関連サービス
* AWS Systems Manager
  * パラメータごとの API インタラクションの頻度：`10回/月`
    * 検証作業でCloudWatchAgentの設定変更が最大10回あることを想定

#### ５－３ー８．その他
* CloudWatch メトリクスストリーム
  * メトリクスストリームは1000メトリクス更新あたり0.003USD発生するが見積もりツールには設定が存在しない
  * そのため以下計算を実施し見積もりツールの値段から手動で追加する
    * (5メトリクス×60分×24時間×30.5日)÷1000×0.003=0.66USD/月
* CloudWatchLogs サブスクリプションフィルター
  * 設定項目がないがこちらはFirehoseにかかる料金以外は無料であるため設定不要

## ６．実コストと見積もりコストの比較
* 1ヶ月間(2026/11/01~11/30)稼働させたときの実コストと見積もりコストを比較する
![実コスト画像](README_Image/Service_Cost.png)

| サービス名 | 実コスト(2026/11) | 見積もりコスト |
| --- | --- | --- |
| 合計コスト | $229.83 | $223.71 |
| VPC | $74.21 | $120.52(VPCに含まれているNAT GWコストをEC2 その他に移すと$75.88) |
| EC2 その他 | $46.36 | $1.76(VPCに含まれているNAT GWコストをEC2 その他に移すと$46.40) |
| Relational Database Service | $41.50 | $42.02 |
| Tax | $20.90 | $20.34 |
| Elastic Load Balancing | $17.50 | $17.75 |
| EC2 インスタンス | $9.82 | $9.92 |
| WAF | $7.01 | $7.00 |
| GuardDuty | $4.68 | $0.00 |
| CloudWatch | $2.58 | $1.66 |
| Kinesis Firehose | $1.98 | $0.51 |
| Secrets Manager | $1.67 | $0.80 |
| S3 | $1.12 | $0.93 |
| Route 53 | $0.51 | $0.50 |
| Glue | $0.00 | $0.00 |
| Key Management Service | $0.00 | $0.00 |
| CloudFront | $0.00 | $0.00 |
| SNS | $0.00 | $0.00 |
| SQS | $0.00 | $0.00 |

※1 NAT GWのコスト($44.64)について見積もりでは`VPC`に含めているが実コストでは`EC2 その他`に含まれている模様<br>
※2 項目5の見積もりでも記載した通り、ドメイン(aws-web-ec2-kooki159.click)にかかるコストは見積もりに加えていない

* 一致率は`約97.3％`であった
* 実コストとの誤差について一番大きいサービスはGuardDutyであった
* これは過去検証で本アカウントのGuardDutyが有効化されていたこと認識しておらず見積もりに設定していないことが原因となる
* もしGuardDutyを見積もりに入れた場合、実コストとの一致率は`約99.3％`となる
* 有効化されているGuardDuty設定は以下の通り
  * Foundational GuardDuty
    * CloudTrail 管理イベント分析
    * EC2 VPCフローログ分析
    * EC2 DNSクエリログ分析
  * S3 Protection
  * EKS Protection
  * RDS Protection
  * Lambda 保護
  * Malware Protection
    * EC2
* このうち実コストが発生していた見積もりは以下の通り
  * RDS Protection
  * Foundational GuardDuty
    * CloudTrail 管理イベント分析
    * EC2 VPCフローログ分析
  * S3 Protection
* その他、差分の出ている以下サービスについては利用量によって差分が発生するため見積もりが難しい部分であった
  * CloudWatch
  * Kinesis Firehose
  * Secrets Manager
  * S3
* 検証テスト分の利用量で設定していたが実際はBotからの攻撃通信などが発生しておりその部分で利用量を把握するのが難しい部分であった

## ７．改善点
* RDS障害時のフェイルオーバー動作について
  * 以下画像の通りRDS停止時にSorryページへフェイルオーバーされないことを確認
  ![RDS障害時フェイルオーバー動作改善画像1](README_Image/ImprovementPoints/RDSDown_SorryPage1.png)
  * 理由はEC2内の`/var/www/html/index.php`にてRDS接続失敗時にHTTPレスポンスステータスコード500を返していないため
  * 以下RDS接続判定用try catch文のcatch動作(RDS接続失敗時)にてHTTPレスポンスステータスコード500を返すように変更する
    * /var/www/html/index.phpの変更前
    ```
    try {
      $dbh = new PDO("mysql:host=$host;dbname=simple_blog", $username, $password);
    
      $sth = $dbh->prepare("SELECT * from posts");
      $sth->execute();
      $posts = $sth->fetchAll();
    
      $dbh = null;
    } catch (PDOException $e) {
      print "エラー!: " . $e->getMessage() . "<br/>";
      die();
    }
    ```
    * /var/www/html/index.phpの変更後(修正後は新規AMI作成と起動テンプレートにて新規作成AMIを選択する)
    ```
    try {
      $dbh = new PDO("mysql:host=$host;dbname=simple_blog", $username, $password);
    
      $sth = $dbh->prepare("SELECT * from posts");
      $sth->execute();
      $posts = $sth->fetchAll();
    
      $dbh = null;
    } catch (PDOException $e) {
      http_response_code(500);
      die();
    }    
    ```
    ![RDS障害時フェイルオーバー動作改善画像2](README_Image/ImprovementPoints/RDSDown_SorryPage2.png)
  * 無事RDS障害時にSorryページへフェイルオーバーされることを確認
  ![RDS障害時フェイルオーバー動作改善画像3](README_Image/ImprovementPoints/RDSDown_SorryPage3.png)
* SystemsManager ParameterStoreに記載されたCloudWatchAgent設定を新規EC2インスタンスへ自動反映させる方法について
  * 現状、SystemsManager RunCommandを用いることで稼働中のEC2インスタンスへParameterStoreに記載されたCloudWatchAgent設定を反映させることは可能である
  * ただし、AutoScaligGroupにて障害やスケールアウトにて新規に稼働するEC2インスタンスはAMI設定されているCloudWatchAgentを参照するためParameterStoreに書き込むだけでは自動反映されない
  * そのため起動テンプレートのユーザデータにて以下コマンドを記載し起動時にコマンドを実行することで最新のParameterStoreからCloudWatchAgent設定を取得できるようにする
  ```
  #!/bin/bash
  
  /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c ssm:EC2-CloudWatchAgent-Setting
  ```
  ![CloudWatchAgent設定自動反映画像1](README_Image/ImprovementPoints/CloudWatchAgent_AutoSetting1.png)
  * CloudWatchAgent設定用ParameterStoreにて以下swap使用率監視を追加する
  ```
  "swap": {
      "measurement": ["swap_used_percent"],
      "metrics_collection_interval": 60
  }
  ```
  ![CloudWatchAgent設定自動反映画像2](README_Image/ImprovementPoints/CloudWatchAgent_AutoSetting2.png)
  * 無事AutoScaligGroupにてスケールアウトされたEC2インスタンスが自動で最新のParameterStoreからCloudWatchAgent設定を取得し追加監視メトリクス(swap使用率)を取得できていることを確認
  ![CloudWatchAgent設定自動反映画像3](README_Image/ImprovementPoints/CloudWatchAgent_AutoSetting3.png)

## ８．謝辞・参考元
* 本リポジトリはUdemyの講座「手を動かしながら2週間で学ぶ AWS 基本から応用まで」で提供された一部のソースコードをベースに学習およびポートフォリオ制作を目的として独自に改変・開発したものです。
  * 参考元講座：[手を動かしながら2週間で学ぶ AWS 基本から応用まで](https://www.udemy.com/course/aws-14days/)
  * 参考元GitHubリポジトリ：[udemy-aws-14days](https://github.com/ketancho/udemy-aws-14days)
* なお、本リポジトリの公開については講座の講師より許可をいただいております。
* 本リポジトリは非商用のポートフォリオとして公開しており、商用利用を目的としたものではありません。
