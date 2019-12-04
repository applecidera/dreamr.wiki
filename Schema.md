# Dreamr Database Schema

## Dreamers(Users)
| column | data_type | more_info |
|--------|-----------|-----------|
|  id    |integer   | null: false, pimary_key   |
|username|string   | null: false, index: true, unique: true  |
|email   |string   | null: false, index: true, unique: true  |
|password_digest   |string   | null: false  |
|profile_picture   |text   | null: false, default: "some_picture_url"  |
|session_token   |string   | null: false, index: true, unique: true  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* index on `username` `unique: true`
* index on `email` `unique: true`
* index on `session_token` `unique: true`

## Dreams(Posts)
|column   |data_type   | more_info   |
|---|---|---|
|id   | integer  | null: false, primary_key|
|original_dream_id(reblog)   | integer  | optional, foreign_key |
|body   | text  | null: false  |
|content_url   | text  | optional  |
| tags | string | optional |
|dreamer_id   | integer  | null: false, index: true  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `dreamer_id` references `dreamers`
* index on `dreamer_id`

## Aspirations(Likes)[join table]
|Column   |data_type   | more_info   |
|---|---|---|
| id  | integer  | null: false, primary_key  |
| dreamer_id  | integer  | null: false, index: true, foreign_key |
| dream_id  | integer  | null: false, index: true, foreign_key  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `dreamer_id` references `dreamers`
* `dream_id` references `dreams`
* index on `[:dream_id, :dreamer_id], unique: true`

## Insights(Replies)
|Column   |data_type   | more_info   |
|---|---|---|
| id  |integer   |  null: false, primary_key |
| dreamer_id  | integer  | null: false, index: true, foreign_key |
| dream_id  | integer  | null: false, index: true, foreign_key  |
| body  | text  | null: false  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `dreamer_id` references `dreamers`
* `dream_id` references `dreams`
* index on `[:dream_id, :dreamer_id]`

## Snooze(Reblog)[join table]
|Column   |data_type   | more_info   |
|---|---|---|
| id  |integer   |  null: false, primary_key |
| dreamer_id  | integer  | null: false, index: true, foreign_key |
| dream_id  | integer  | null: false, index: true, foreign_key  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `dreamer_id` references `dreamers`
* `dream_id` references `dreams`
* index on `[:dream_id, :dreamer_id], unique: true`

## Daydreamers(Follows)[join table]
|Posts   |data_type   | more_info   |
|---|---|---|
| id  | integer  | null: false, primary_key  |
| dreamer_id  | integer  | null: false, index: true, foreign_key |
| followers_id  | integer  | null: false, index: true, foreign_key  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `dreamer_id` references `dreamers`
* `followers_id` references `dreams`
* index on `[:followers_id, :dreamer_id], unique: true`

