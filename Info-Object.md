[Sample Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#info-object-example)
```ruby
# Info Object Sample
info do
  title 'Sample Pet Store App'
  description 'This is a sample server for a pet store.'
  termsOfService 'http://example.com/terms/'
  contact do
    name 'API Support'
    url 'http://www.example.com/support'
    email 'support@example.com'
  end
  license do
    name 'Apache 2.0'
    url 'http://www.apache.org/licenses/LICENSE-2.0.html'
  end
  version '1.0.1'
end
```