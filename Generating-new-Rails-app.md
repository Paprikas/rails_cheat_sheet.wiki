1. Install latest Rails into docker
`gem install rails`

2. Generate new Rails app
```
rails new <<AppName>> --database=postgresql --skip-turbolinks --skip-jbuilder --skip-webpack-install
# Skip webpacker if you plan to install newest beta by hand
```