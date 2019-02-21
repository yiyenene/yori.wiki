[Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#server-object-example)

``` ruby
# Server Object Sample
servers do
  server do
    url 'https://development.gigantic-server.com/v1'
    description 'Development server'
  end
  server do
    url 'https://staging.gigantic-server.com/v1'
    description 'Staging server'
  end
  server do
    url 'https://{username}.gigantic-server.com:{port}/{basePath}'
    description 'The production API server'
    variables do
      variable 'username' do # See also Server Varible Object.
        default 'demo'
        description 'this value is assigned by the service provider, in this example `gigantic-server.com`'
      end
      variable 'port' do
        enum ['8443', '443']
        default '8443'
      end
      variable 'basePath' do
        default 'v2'
      end
    end
  end
end
```