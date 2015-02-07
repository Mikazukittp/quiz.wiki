# スキーマ
## admin_user
管理者のUserテーブル

ログイン周りの記述を生成するgem、deviseで自動生成されたUserテーブルを参考

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |number of user |10|true|i++|
|name|string|user name|50|true|null|
|email|string|user email|50|true|null|
|encrypted_password|string|encrypted password|256|true|null|
|reset_password_token|string|token when user reset password|256|false|null|
|reset_password_sent_at|date|date of reset password sent||false|null|
|remember_created_at|date|unknown||false|null|
|sign_in_count|integer|count of sign in|5|true|0|
|current_sign_in_at|date|current_sign_in_at||false|null|
|last_sign_in_at|date|current_sign_in_at||false|null|
|current_sign_in_ip|string|current_sign_in_ip||false|null|
|last_sign_in_ip|string|last_sign_in_ip||false|null|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|

## event
管理者が管理するイベントのテーブル

###properties
|property|type|description|length|not_null|default|
|--------|----|-----------|------|--------|-------|
|id  |int |number of user |10|true|i++|
|name|string|event name|50|true|null|
|admin_user_id|integer|number of admin user id|10|true|null|
|event_date|date|date event will be held||true|null|
|limit_date|date|limit date admin user can use service||true|null|
|reset_password_sent_at|date|date of reset password sent||false|null|
|remember_created_at|date|unknown||false|null|
|sign_in_count|integer|count of sign in|5|true|0|
|current_sign_in_at|date|current_sign_in_at||false|null|
|last_sign_in_at|date|current_sign_in_at||false|null|
|current_sign_in_ip|string|current_sign_in_ip||false|null|
|last_sign_in_ip|string|last_sign_in_ip||false|null|
|is_delete|boolean|for logical delete||true|false|
|create_at|date|create_at||false|null|
|update_at|date|create_at||false|null|