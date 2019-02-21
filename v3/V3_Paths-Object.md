[Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#paths-object-example)

```ruby
# Paths Object Sample
paths do
  path '/pets' do
    get do
      description 'Returns all pets from the system that the user has access to'
      responses do
        response '200' do
          description 'A list of pets.'
          content do
            content_type 'application/json' do
              schema do
                type 'array'
                items do
                  ref '#/components/schemas/pet'
                end
              end
            end
          end
        end
      end
    end
  end
end
```