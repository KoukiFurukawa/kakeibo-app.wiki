- DB について説明します.
- supabase の PostgreSQL を使っています.
- データ検索のオーダーが O(1) となるように設計を心がけて下さい.
- 以下では、```カラム名 : 型 ... 説明``` のようにまとめています.

## ユーザー管理に利用するテーブル
### users
- ユーザの基本的な情報を保存する.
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
- 通知設定を管理するテーブル.
* id : uuid ... 通知設定を管理する一意なID.
* system : bool ... システム設定を受けとるか.
* event : bool ... イベント通知を受け取るか.
* todo : bool ... ToDoに関する通知を受け取るか.
* created_at : timestamptz ... 作成日時

### 固定費
* FixedCostId ... 固定費を管理するの一意なID
* CreatedAt ... 作成された日時
* Createdby ... 作成したユーザのID
* Title ... タイトル
* Description ... 固定費の詳細
* Cost ... 引き落とし金額
* DebitDate ... 引き落とされる日付

### カレンダー
* EventId ... カレンダーイベントを管理する一意な ID. 
* CreatedBy ... 作成者の UserId .
* Title ... タイトル
* Description ... 詳細
* StartTime ... 開始時間
* EndTime ... 終了時間

### ToDo
* TodoId ... Todo を管理する一意なID
* Title ... タイトル
* Description ... 詳細
* DeadLine ... 締め切り日時
* Cost ... 費用

## 運営用のテーブル
