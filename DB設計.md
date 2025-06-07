DBの設計について記載

## PK設計<br>
パーティションキーは下記のものを共通で使用する。<br>
* カラム名
  * partition_key
* 構造
  * `${channelId}`<br>

## テーブル一覧
#### テーブル名のpostfixについて
本番環境では各テーブル名に"_prod"<br>
開発環境では各テーブル名に"_dev"をそれぞれ付与する。<br>

## postdata
times内の投稿データを保持するテーブル<br>
ソートキーは下記のものを利用する<br>
* カラム名
  * sort_key
* 構造
  * `${sortKeyPrefix}#${date}`

## channeldata
channel_idをPKにチャンネルやユーザーの情報を保持するテーブル<br>



***

## データ構造
テーブル別に保存対象となるデータと構造について記載

## postdata

#### 日報データ
1日1回フォーマットに沿って送られてくる日報データを保存する

##### prefix
`#Diary`

##### 属性
* date
  * YYYY-MM-DD
* working_place_cd
  * コード定義一覧ページ
* content
* working_time
* hh:mm-hh:mm
* evaluation
* other
* slack_url
* thread_ts
* posted_time
* edited_time

#### 作業記録
##### prefix
`#Workreport#${date}`

##### 属性
* serial
  * 1ユーザごとに、1回入力するごとに1から連番で振られていく識別用番号
  * 採番は1日区切りでリセットされる
* thread_ts
* status_cd
* content
  * task_name
    * タスク名
  * goal
    * 作業完了条件
  * progression[]
    * status_detail
      * 入力時点での状況
    * target_time
      * 作業完了目標の時間
    * input_time
      * 入力時間
    * memo
      * メモ
* created_time

#### スレッド親元情報
/makethreadによって作成されたスレッドの投稿に関する情報を保存する

##### prefix
`#Thread`

#####属性
date
created_time
thread_ts
slack_url

#### スレッド内投稿
##### prefix
`#Post`

##### 属性
serial
type
text
url
content
posted_time
hh:mm

## channeldata
属性
channel
title
url
admin
user_id
name_alphabet
name_kanji
thread
prefix