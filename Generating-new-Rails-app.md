1. Install latest Rails into docker
`gem install rails`

2. Generate new Rails app
```
rails new <<AppName>> --database=postgresql --skip-turbolinks --skip-jbuilder --skip-webpack-install
# Skip webpacker if you plan to install newest beta by hand

# Minimal API mode
rails new <<AppName>> --api  --skip-test --skip-action-maile
root@83493fe722f9:/# rails new BookerDemoApiApp --api  --skip-test --skip-action-mailer --skip-action-mailbox --skip-action-text  --skip-active-storage  --skip-action-cable  --skip-asset-pipeline --skip-hotwire  --skip-javascript --skip-jbuilder --skip-system-test
```