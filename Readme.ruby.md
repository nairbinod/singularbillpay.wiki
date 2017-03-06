To use the SDK without installing it as a gem, run with the -I flag as follows:

`ruby -ISingularApi-ruby/lib your-ruby-file.rb`

Otherwise build the SDK into a Ruby gem and install it locally:

`cd SingularApi-ruby`
`gem build singular_api.gemspec`
`gem install ./singular_api-1.0.0.gem`

To use the Ruby gem with Bundler, include the following in Gemfile and run **bundle install**

`gem "singular_api", "~> 1.0.0"`


