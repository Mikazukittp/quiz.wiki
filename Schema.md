# スキーマ
## admin_users
管理者のUserテーブル

ログイン周りの記述を生成するgem、deviseで自動生成されたUserテーブルを参考

###relationship
#####has_many :events

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |user id|10|true|i++|
|name|string|user name|50|true|""|
|email|string|user email|50|true|""|
|encrypted_password|string|encrypted password|1000|true|""|
|reset_password_token|string|token when user reset password|1000|false|""|
|reset_password_sent_at|date|date of reset password sent||false|null|
|remember_created_at|date|unknown||false|null|
|sign_in_count|integer|count of sign in|5|true|0|
|current_sign_in_at|date|current_sign_in_at||false|null|
|last_sign_in_at|date|current_sign_in_at||false|null|
|current_sign_in_ip|string|current_sign_in_ip||false|""|
|last_sign_in_ip|string|last_sign_in_ip||false|""|
|confirmation_token|string|token for confirmation||false|""|
|confirmed_at|date|date of confirmation||false|""|
|confirmation_sent_at|date|date of confirmation mail has send||false|""|
|unconfirmed_email|string|for email change||false|""|
|failed_attempts|integer|failed times||true|""|
|unlock_token|string|token for unlock||false|""|
|locked_at|date|date account locked||false|""|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|

## events
管理者が管理するイベントのテーブル

###relationship
#####has_many :questions
#####has_many :answerers
#####has_many  :payments

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |event id |10|true|i++|
|name|string|event name|50|true|""|
|admin_user_id|integer|foreign key of admin user table|10|true|null|
|event_date|date|date event will be held||true|null|
|limit_date|date|limit date admin user can use service||true|null|
|course_id|integer|foreign key of course table|10|true|null|
|time_limit|integer|limit time for answer|5|true|60|
|url|string|url answerer access |1000|true|""|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|

## questions
イベントごとの質問のテーブル

###relationship
#####has_many :choices
#####has_one :question_types
#####has_many :answerer_the_questions

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |question id|10|true|i++|
|event_id|integer|foreign key of event table|10|true|null|
|question_number|integer|number of question|5|true|1|
|sentence|string|sentence of question|200|true|""|
|points|integer|points of the question|5|true|1|
|type_id|integer|foreign key of question type table|10|true|null|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|

## question_types
質問のタイプのマスタテーブル

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |question type id |10|true|i++|
|name|string|name of question type|100|true|""|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|

## choices
イベントごとの質問のテーブル

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |four answers id |10|true|i++|
|question_id|integer|foreign key of question table|10|true|null|
|sentence|string|sentence of answer|200|true|""|
|correct_flag|boolean|is correct or not||true|false|
|choice_number|integer|number of display order|1|true|null|
|answered_times|integer|times the answer was sellected|3|true|null|
|image_url|string|url of answer image|1000|false|""|
|thumbnail_image_url|string|url of answer thumbnail image|1000|false|""|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|


## courses
コースのマスタデータ

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |course id|10|true|i++|
|name|string|name of course|10|true|""|
|max_answerer|integer|limit number of answerers|5|true|null|
|max_question|integer|limit number of questions|5|true|null|
|price|integer|price of course|10|true|null|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|


## answerers
当日の解答者のデータを保存しておくテーブル

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id|int |answerer id|10|true|i++|
|event_id|integer|foreign key of event table|10|true|null|
|name|string|name of answerer|10|true|""|
|total_points|integer|total points for each user|10|true|null|
|total_times_answer_correctly|integer|total times answer correctly|10|true|null|
|total_answer_time|integer|total time spent for answer|10|true|null|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|


## answers
問題ごとの解答者の一覧

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id|int |question answerer id|10|true|i++|
|question_id|integer|foreign key of question table|10|true|null|
|answerer_id|integer|foreign key of answer user table|10|true|null|
|answer_time|integer|time spent for answer the question|10|true|null|
|choice_question_number|integer|answer number answerer choose|1|true|null|
|is_correct|boolean|is correct or not||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|


## payments
イベントごとにもつ決済のデータ

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |payment id|10|true|i++|
|event_id|integer|foreign key of event table|10|true|null|
|date|date|date payment has finished||false|null|
|limit_date|date|limit date of payment||true|null|
|amount|integer|payment amount|10|false|null|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|
