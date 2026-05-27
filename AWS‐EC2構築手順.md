## EC2の構築手順

1. EC2インスタンス作成
    1. Amazon Linux 2023
    2. t3.micro
    3. keypair: timesmanager-ec2-<環境>
        - RSA
        - pem
    4. Security Group設定
        - SSH: 自分のIPのみ
        - HTTP: 0.0.0.0/0
        - HTTPS: 0.0.0.0/0
        - Spring Boot直接ポート: 原則開けない
    5. Elastic IPの関連付け

2. ミドルウェアインストール
    1. Java / JDK
        - Amazon Coretto 21
        - `dnf list --available "java-*corretto*"`
        - `sudo dnf -y install <インストールしたいバージョン>`
    2. Nginx
        - `sudo dnf install -y nginx`

3. timesmanager-backendのデプロイ
    1. GitHub Actions でjar配置
    2. systemdサービス作成
    3. application.yml / 環境変数設定
    4. DynamoDB接続確認
        - IAMロールアタッチ
    5. Spring Boot起動確認

4. Nginx設定
    1. `/api/` を Spring Boot にリバースプロキシ
    2. `/health` を actuator health に向ける
    3. nginx config test
    4. nginx reload

5. 動作確認
    1. EC2上で `curl localhost:8080/actuator/health`
    2. 外部から `curl http://ElasticIP/api/...`
    3. Slackbot → API疎通確認
    4. CloudWatch / journalctlでログ確認