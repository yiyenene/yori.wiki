# Partial Definition

Yori supports partial definition for PathItem and Components (Schema, Response, Parameter, Example, Request Body, Header, Security Scheme, Link and Callback).

## Composer

Use `Composer` class to register Objects.

```ruby
OpenAPI = Yori.v3

OpenAPI::Composer.register do
  # Path
  path '/pets' do
    post do
      summary 'Create a Pet'
      operationId 'createPets'
      tags ['pets']
      responses do
        status '201' do
          description 'Null response'
        end
        default do
          description 'unexpected error'
          content do
            content_type 'application/json' do
              schema do
                ref '#/components/schemas/Error'
              end
            end
          end
        end
      end
    end
  end

  # Schema
  schema 'Pet' do
    required ['id', 'name']
    properties do
      property 'id' do
        type 'integer'
        format 'int64'
      end
      property 'name' do
        type 'string'
      end
      property 'tag' do
        type 'string'
      end
    end
  end
end
```

And call `merge_registered!` inside of Paths or Components block at root definition.

``` ruby
class YoriTest
  include OpenAPI::Root

  root do
    openapi '3.0.0'
    info do
      version '1.0.0'
      title 'Swagger Petstore'
      license do
        name 'MIT'
      end
    end
    servers do
      server do
        url 'http://petstore.swagger.io/v1'
      end
    end
    paths do
      merge_registered!
    end
    components do
      merge_registered!
    end
  end
end
```