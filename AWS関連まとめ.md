# EC2

### インスタンス名
本番環境<br>
timesmanager-ec2-prod<br>
<br>
開発環境<br>
timesmanager-ec2-dev<br>


### IAM関連
Github用のOIDCプロバイダー作成<br>
`aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com`

### ドメイン
timesmanager.app