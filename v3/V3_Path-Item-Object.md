[Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#path-item-object-example)

```ruby
# Path Object Sample
path '/pets' do
  get do
    description 'Returns pets based on ID'
    summary 'Find pets by ID'
    operationId 'getPetsById'
    responses do
      response '200' do
        description 'pet response'
        content do
          content_type '*/*' do
            schema do
              type 'array'
              items do
                ref '#/components/schemas/Pet'
              end
            end
          end
        end
      end
      default do
        description 'error payload'
        content do
          content_type 'text/html' do
            schema do
              ref '#/components/schemas/ErrorModel'
            end
          end
        end
      end
    end
  end

  parameters do
    parameter do
      name 'id'
      in_path
      description 'ID of pet to use'
      required true
      schema do
        type 'array'
        items do
          type 'string'
        end
      end
      style 'simple'
    end
  end
end
```
