We need to introduce more unit and integration tests across the backend codebase.

I've identified some places where they could be added:
* `jwt_from_header_or_uri` in `middleware.rs`
* `fetch_feed` and `fetch_more_comments` in `fetcher.rs`
* all `RedditData::from_reddit_container` implementations in `fetcher::model` module
* one more test to assert that not passing a `post_id` to PostCommentsRequest will panic
* 