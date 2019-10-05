pre-commit
```
#!/bin/sh
# swagger.ymlの更新
echo pre-commit start
docker exec keiba-ataru-backend_api_1 python3 api/manage.py generate_swagger > docs/swagger.yml

if [ $? -eq 0 ]; then
    echo pre-commit success!
    git add .
else
    exit 1
fi
```