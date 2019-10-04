## command
### startproject
第二引数に.を指定するとベースディレクトリなしで直下にprojectファイルが作られる

`django-admin startproject <project-name> [<directory>]`
### startapp
`python3 manage.py startapp <app-name>`
### makemigrations:modelの変更差分からマイグレーションファイル作成
`python3 manage.py makemigrations [<app-name>]`
### migrate:マイグレーションファイルからテーブル作成/更新 
`python3 manage.py migrate [<app-name>]`
### createsuperuser
`python3 manage.py createsuperuser`
### loaddata:jsonのレコードをDBにインポート
`python3 manage.py loaddata <file path>`
### run server
`python3 manage.py runserver 0.0.0.0:8000`
### make schema
- デフォ  
`python3 manage.py generateschema > /code/docs/openapi-schema.yml`
- drf-yasg  
`curl http://0.0.0.0:8000/swagger.yaml > /code/docs/swagger.yaml`  
or
`python3 api/manage.py generate_swagger > /code/docs/swagger.yaml`