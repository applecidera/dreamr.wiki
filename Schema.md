# Dreamr Database Schema

## Users (dreamers)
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

## Posts
|column   |data_type   | more_info   |
|---|---|---|
|id   | integer  | null: false, primary_key|
|original_post_id(reblog)   | integer  | default: null, foreign_key |
|body   | text  | null: false  |
|content_url   | text  | optional  |
| tags | string | optional |
|user_id   | integer  | null: false, index: true  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `user_id` references `users`
* index on `user_id`

## Likes (Aspirations) [join table]
|Column   |data_type   | more_info   |
|---|---|---|
| id  | integer  | null: false, primary_key  |
| user_id  | integer  | null: false, index: true, foreign_key |
| post_id  | integer  | null: false, index: true, foreign_key  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id], unique: true`

## Replies (Insights) (Bonus)
|Column   |data_type   | more_info   |
|---|---|---|
| id  |integer   |  null: false, primary_key |
| user_id  | integer  | null: false, index: true, foreign_key |
| post_id  | integer  | null: false, index: true, foreign_key  |
| body  | text  | null: false  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `user_id` references `users`
* `post_id` references `posts`
* index on `[:post_id, :user_id]`

## Follows (Daydreamers) [join table]
|Posts   |data_type   | more_info   |
|---|---|---|
| id  | integer  | null: false, primary_key  |
| user_id  | integer  | null: false, index: true, foreign_key |
| followers_id  | integer  | null: false, index: true, foreign_key  |
|created_at   |date_time   | null: false  |
|updated_at   |date_time   | null: false  |
* `user_id` references `users`
* `followers_id` references `users`
* index on `[:followers_id, :user_id], unique: true`

