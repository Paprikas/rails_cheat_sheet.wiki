[Tailwind CSS](https://tailwindcss.com/) 2+ works well with the latest [Webpacker](https://github.com/rails/webpacker) (beta 7 at the moment)

Add webpacker gem

```ruby
gem "webpacker", "6.0.0.beta.7"
```

Run install

```bash
bundle exec rails webpacker:install
```

Make sure you have a strict version in `package.json`

```
"@rails/webpacker": "6.0.0-beta.7",
```

You can rename paths in `config/webpacker.yml` if you wish

```
  source_path: app/javascript
  source_entry_path: packs
```

Add webpack-dev-server to your Procfile if you use foreman for dev

```
webpack: bin/webpack-dev-server
```

Update your `config/initializers/content_security_policy.rb`

```ruby
  Rails.application.config.content_security_policy do |policy|
    policy.connect_src :self, :https, 'http://localhost:3035', 'ws://localhost:3035' if Rails.env.development?
  end
```

Setup webpacker-dev-server host ENV variable if you use docker

```
WEBPACKER_DEV_SERVER_HOST=your-app-service-in-docker
```

Add ports in your docker-compose

```yaml
version: "3.8"
services:
  web:
    ports:
      - 3035:3035
```

To enable css support

```bash
yarn add css-loader mini-css-extract-plugin css-minimizer-webpack-plugin

// config/webpack/base.js
const { webpackConfig, merge } = require('@rails/webpacker')
const customConfig = {
  resolve: {
    extensions: ['.css']
  }
}

module.exports = merge(webpackConfig, customConfig)
```

# Troubleshooting

If you have issues with undefined `merge`, add this to your `config/webpack/base.js`

```js
const { merge } = require('webpack-merge');
```