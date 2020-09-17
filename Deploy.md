### Deploy
```
APP_TYPE="wordpress"
PROJECT="social-studies-blog"
REPOSITORY="git@github.com:darwinapps/social-studies-blog.web.git"
BUCKET="darwinapps-social-studies-blog.web"
AWS_REGION="us-east-1"
AWS_ACCESS_KEY_ID="AKIAY4X33VEBJE2SGMCJ"
AWS_SECRET_ACCESS_KEY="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"

#GENERIC_SSH=""
#RSYNC_DIR=""
FILES_DIR="wp-content"

MYSQL_PORT_MAP=3306:3306
APP_PORT_MAP=80:80
DEBUG=1

MYSQL_USER=social-blog
MYSQL_PASSWORD=social-blog
MYSQL_DATABASE=social-blog
```