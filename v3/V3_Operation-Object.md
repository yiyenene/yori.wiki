[Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#operation-object-example)

```ruby
# Operation Object Sample

put do
  tags ['pet']
  summary 'Updates a pet in the store with form data'
  operationId 'updatePetWithForm'
  parameters do
    parameter do
      name 'petId'
      in_path
      description 'ID of pet that needs to be updated'
      required true
      schema do
        type 'string'
      end
    end
  end

  requestBody do
    content do
      content_type 'application/x-www-form-urlencoded' do
        schema do
          type 'object'
          properties do
            property 'name' do
              description 'Updated name of the pet'
              type 'string'
            end
            property 'status' do
              description 'Updated status of the pet'
              type 'string'
            end
          end
          required ['status']
        end
      end
    end
  end

  responses do
    status '200' do
      description 'Pet udpated.'
      content do
        content_type 'application/json', {}
        content_type 'application/xml', {}
      end
    end
    status '405' do
      description 'Invalid input' do
        content do
          content_type 'application/json', {}
          content_type 'application/xml', {}
        end
      end
    end
  end

  security do
    schemes do
      scheme 'petstore_auth', ['write:pets', 'read:pets']
    end
  end
end
```
