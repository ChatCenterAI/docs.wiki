**日本語**	|	[English](Home)


# システム構成

ChatCenter Aiは、最先端のWebテクノロジーを採用することによって、チャットシステムの効率性、安定性、拡張性をもたらしています。

SaaS版のChatcenter AiはAmazon AWS上に構築しており、以下の図に示すようなシステム構成になっています。

|![システム構成図](images/system_architecture_aws.png)
|:-:|

## システムの特徴
SaaS版のChatcenter Aiには、以下の3つの技術的特徴があります。

1. 最新のJavaScriptフレームワークを採用することによる効率性の実現
2. サーバーレス技術でAPI Serverを構築することによる安定性の実現
3. ECA Serverによる拡張性の実現

### 最新のJavaScriptフレームワークを採用することによる効率性の実現

Chatcenter Aiでは、Ionicというフレームワークを採用している。Ionicは、AngularというアプリケーションフレームワークをベースにしたHTML5アプリを開発するために作られれたJavaScriptフレームワークです。Ionicを採用することによって、統一されたUI/UXを提供することが可能となります。また、近年Webアプリの領域で注目されているPWA（Progressive Web Apps）にも対応しており、先進的なWebサービスを提供することが可能となります。さらに、iOSアプリやAndroidアプリへの展開も比較的低コストで実現することができます。

### サーバーレス技術でAPI Serverを構築することによる安定性と先進性の実現

Amazon AWSのサーバーレス環境であるLambdaを使ってAPI Serverを実現することによって、プログラムの実行環境を構築する必要がなく、より効率的で安定的な開発と運用が可能になります。Chatcenter Aiでは、データベースアクセスを伴うAPI技術としてGraphQLを採用している。API Serverでは、オープンソースのApolloを利用することで、Lambda上にGraphQLを理解可能なAPI Serverを実現しています。

### ECA Serverによる拡張性の実現
Chatcenter Aiでは、ECA Serverによって、チャットの自動化（チャットボット化）などを含む様々な拡張機能の可能性を提供します。ECA Serverは、データベースの研究分野において従来より研究されてきたアクティブデータベースの中で作用されているECAルールを参考にしている。ECAルールの基本的な考え方は以下のとおりです。

1. あるイベント（Event：E）が発生した時
2. もし、ある条件（Condition：C）の範囲であれば
3. あるアクション（Action：A）を行う

ECAルールを応用し、様々なチャットのやり取りにおいて、多種多様なプログラムの実行を可能にするECA Serverを実現しています。