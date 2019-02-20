[Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#components-object-example)
```ruby
# Components Object Sample
components do
  schemas do
    schema 'Category' do
      type 'object'
      properties do
        property 'id' do
          type 'integer'
          format 'int64'
        end
        property 'name' do
          type 'string'
        end
      end
    end
    schema 'Tag' do
      type 'object'
      properties do
        property 'id' do
          type 'integer'
          format 'int64'
        end
        property 'name' do
          type 'string'
        end
      end
    end
  end

  parameters do
    parameter 'skipParam' do
      name 'skip'
      in_query
      description 'number of items to skip'
      required true
      schema do
        type 'integer'
        format 'int32'
      end
    end
    parameter 'limitParam' do
      name 'limit'
      in_query
      description 'max records to return'
      required true
      schema do
        type 'integer'
        format 'int32'
      end
    end
  end
  
  responses do
    response 'NotFound' do
      description 'Entity not found.'
    end
    response 'IllegalInput' do
      description 'Illegal input for operation.'
    end
    response 'GeneralError' do
      description 'General Error'
      content do
        content_type 'application/json' do
          schema do
            ref '#/components/schemas/GeneralError'
          end
        end
      end
    end
  end
  
  securitySchemes do
    securityScheme 'api_key' do
      type 'apiKey'
      name 'api_key'
      in_header
    end
    securityScheme 'petstore_auth' do
      type 'oauth2'
      flows do
        implicit do
          authorizationUrl 'http://example.org/api/oauth/dialog'
          scopes do
            scope 'write:pets', 'modify pets in your account'
            scope 'read:pets', 'read your pets'
          end
        end
      end
    end
  end
end
```