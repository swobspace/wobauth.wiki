If devise is configured to ignore case for authentication keys and you use remote_user_autenticatable, `env['REMOTE_USER']` should be lowercase too:

```ruby
# config/initializers/devise_remote_user.rb
DeviseRemoteUser.configure do |config|
  config.env_key =  ->(env) { "#{env['REMOTE_USER']}".downcase }
  ...
end

```