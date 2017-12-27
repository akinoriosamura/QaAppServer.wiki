■ログイン
heroku login

■アプリ作成
heroku create qa-proto-front
https://qa-proto-front.herokuapp.com/ | https://git.heroku.com/qa-proto-front.git
heroku create qa-proto-front-stg
heroku create qa-proto-server
heroku create qa-proto-server-stg

■ServerにClearDB追加
heroku addons:add cleardb:ignite -a qa-proto-server
Created cleardb-rectangular-61056 as CLEARDB_DATABASE_URL
heroku config -a qa-proto-server | grep CLEARDB_DATABASE_URL
CLEARDB_DATABASE_URL: mysql://b1e30202e4f150:ce50d2d5@us-cdbr-iron-east-05.cleardb.net/heroku_cda6a5c7dae7cd0?reconnect=true
heroku config:set DATABASE_URL='mysql2://b1e30202e4f150:ce50d2d5@us-cdbr-iron-east-05.cleardb.net/heroku_cda6a5c7dae7cd0?reconnect=true' -a qa-proto-server
heroku config:set DATABASE_PASSWORD='ce50d2d5' -a qa-proto-server

heroku addons:add cleardb:ignite -a qa-proto-server-stg
Created cleardb-concentric-62528 as CLEARDB_DATABASE_URL
heroku config -a qa-proto-server-stg | grep CLEARDB_DATABASE_URL
CLEARDB_DATABASE_URL: mysql://b8aae16f5e569d:9a88ecd0@us-cdbr-iron-east-05.cleardb.net/heroku_ff3990987b1d6a4?reconnect=true
heroku config:set DATABASE_URL='mysql2://b8aae16f5e569d:9a88ecd0@us-cdbr-iron-east-05.cleardb.net/heroku_ff3990987b1d6a4?reconnect=true' -a qa-proto-server-stg
heroku config:set DATABASE_PASSWORD='9a88ecd0' -a qa-proto-server-stg

■パイプライン作成
heroku pipelines:create -a qa-proto-front
? Pipeline name qa-proto-front-pipeline
? Stage of qa-proto-front production

heroku pipelines:add -a qa-proto-front-stg qa-proto-front-pipeline
? Stage of qa-proto-front-stg staging
heroku pipelines:create -a qa-proto-server
heroku pipelines:add -a qa-proto-server-stg qa-proto-server-pipeline

■Serverデプロイ
heroku git:remote -a qa-proto-server-stg
git push heroku master
https://qa-proto-server-stg.herokuapp.com/
heroku run rake db:create -a qa-proto-server-stg
heroku run rake db:migrate -a qa-proto-server-stg

heroku run rake db:create -a qa-proto-server
heroku run rake db:migrate -a qa-proto-server

http://qa-proto-server.herokuapp.com/questions がない事を確認
heroku pipelines:promote -r staging -a qa-proto-server-stg
http://qa-proto-server.herokuapp.com/questions がある事を確認

railsアプリはstagingがproductionにコピーされている（入れ替えではない）
heroku config -a qa-proto-server-stg | grep CLEARDB_DATABASE_URL
heroku config -a qa-proto-server | grep CLEARDB_DATABASE_URL
configは特に変化ないためDB接続設定等はそのまま

本番
mysql -u b1e30202e4f150 -p -h us-cdbr-iron-east-05.cleardb.net heroku_cda6a5c7dae7cd0
ce50d2d5
ステージング
mysql -u b8aae16f5e569d -p -h us-cdbr-iron-east-05.cleardb.net heroku_ff3990987b1d6a4
9a88ecd0

■問題
promoteしないとdb:migrateできなそう
↓ 同じ事を考えている人がいた、そして解決策があった（β版？）
http://mentalized.net/journal/2017/04/22/run-rails-migrations-on-heroku-deploy/
Luckily, Heroku has our backs. Late last year, they released a beta feature, called Release Phase, which does exactly what we need.
It allows us to specify a command that is run after the application has been deployed, but before the new version is made available.
↓
https://devcenter.heroku.com/articles/release-phase
詳細は未検証

### mysql reset方法
 - production

heroku rake db:migrate:reset DISABLE_DATABASE_ENVIRONMENT_CHECK=1
heroku rake db:seed