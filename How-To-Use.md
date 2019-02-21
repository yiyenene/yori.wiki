# How to use

1. Wrap Versioning Module. (not required, but recommended)

    ```ruby
    OpenAPI = Yori::Schema.V3
    ```

1. define root. (Example from https://github.com/OAI/OpenAPI-Specification/blob/master/examples/v3.0/petstore.yaml)

    ```ruby
    class YourRootClass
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
          path '/pets' do
            get do
              summary 'List all Pets'
              operationId 'listPets'
              tags ['pets']
              parameters do
                parameter do
                  name 'limit'
                  in_query
                  description 'How many items to return at one time (max 100)'
                  required true
                  schema do
                    type 'integer'
                    format 'int32'
                  end
                end
              end
              responses do
                status '200' do
                  description 'A paged array of pets'
                  headers do
                    header 'x-next' do
                      description 'A link to the next page of responses'
                      schema do
                        type 'string'
                      end
                    end
                  end
                  content do
                    content_type 'application/json' do
                      schema do
                        ref '#/compoenents/schemas/Pets'
                      end
                    end
                  end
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
        end
        components do
          schemas do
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
            schema 'Error' do
              required ['code', 'messages']
              properties do
                property 'code' do
                  type 'integer'
                  format 'int32'
                end
                property 'message' do
                  type 'string'
                end
              end
            end
          end
        end
      end
    end
    ```

1. call api_docs method

    ```ruby
    instance = YourRootClass.new
    instance.api_docs

    # or call class method.
    YourRootClass.api_docs
    ```