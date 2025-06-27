- DB について説明します.
- supabase の PostgreSQL を使っています.
- データ検索のオーダーが O(1) となるように設計を心がけて下さい.
- 以下では、```カラム名 : 型 ... 説明``` のようにまとめています.
- 基本的にスネークケースで全て英数半角小文字.

## ユーザー管理に利用するテーブル
### users
- ユーザの基本的な情報を保存する. ユーザ作成時、自動で作成される.
* id : uuid ... ユーザを管理する一意な ID. auth で生成される uuid (以下、auth.uid) と紐づけされている.
* email : text ... メールアドレス.
* username : text? ... ユーザ名.
* group_id : uuid ... 所属中のグループのId. 複数グループには入れないようにする. groups の id と紐づけされている.
* created_at : timestamptz ... 作成日時
* updated_at : timestampts ... アップデート日時
* salary_day : number ... 給料日. 1 <= salary_day <= 31. 初期値 1.

### groups
- グループの情報を取得する.
* id : uuid ... グループを管理する一意なID
* author_user_id : uuid ... グループ作成者の ID. auth.uid と紐づけ
* invited_user_id : uuid? ... 招待者のID. auth.uid と紐づけ
* group_name : text ... グループ名
* description : text? ... グループの説明.
* created_at : timestamptz ... 作成日時.

### group_invites
- グループ招待コードを管理する.
* id : uuid ... 招待コードを管理する一意なID.
* code : text ... コード.
* group_id : uuid ... グループID と紐づけされている.
* created_at : timestamptz ... 作成日時
* created_by : uuid ... 作成者 uuid. auth.uid と紐づけ.
* used_by : uuid ... 使用者 uuid. auth.uid と紐づけ.
* used_at : timestamptz ... 使用日時.
* expires_at : timestamptz ... 使用期限.

### transavtions
- 収支管理を行う.
* id : uuid ... 収支管理用の一意なID.
* title : text ... タイトル.
* description : text? ... 収支の説明.
* tag : text ... ソート用のタグ.
* is_income : bool ... 収入か否かを管理する. true の場合収入.
* amount : int8 ... 金額.
* date : date ...収支が発生した日付.
* created_by : uuid ... 作成者 uuid. auth.uid と紐づけ.
* created_at : timestamptz ... 作成日時

### notification_settings
- 通知設定を管理するテーブル. ユーザ作成時、自動で作成される.
* id : uuid ... 通知設定を管理する一意なID.
* system : bool ... システム設定を受けとるか.
* event : bool ... イベント通知を受け取るか.
* todo : bool ... ToDoに関する通知を受け取るか.
* created_at : timestamptz ... 作成日時

### fixed_costs
- 固定費を管理するテーブル. ユーザ作成時、自動で作成される.
* id : uuid ... 固定費を識別するための一意なID. auth.uid で紐づけされている.
* title : text ... タイトル
* cost: numeric ... 引き落とし金額
* debit_date: int2 ... 引き落とされる日付. 1 <= debit_date <= 31.
* tag : text ... タグ情報.
* created_by : uuid ... 作成者 uuid. auth.uid と紐づけ.
* created_at : timestamptz ... 作成日時

### finance
- 予算等の財務目標を管理するテーブル. ユーザ作成時、自動で作成される.
* id : uuid ... 予算を管理する一意なID. auth.uid に紐づけされている.
* savings_goal : int8 ... 貯金目標.
* food : int8 ... 食費目標.
* entertainment : int8 ... 娯楽費.
* clothing : int8 ... 衣服費.
* daily_goods : int8 ... 日用品費.
* other : int8 ... その他費用.
* created_at : timestamptz ... 作成日時

## 運営用のテーブル
### notifications
- 通知情報を管理するテーブル.
* id : uuid ... 通知を識別するための一意なID.
* title : text ... タイトル.
* description : text ... 通知の本文.
* type : enum ... 通知タイプ.
* close_date : date ... 通知表示を終了する日付.
* created_at : timestamptz ... 作成日時.