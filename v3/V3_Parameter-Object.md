[Source](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.0.md#parameter-object-examples)

```ruby
# Parameter Object Sample

# A header parameter with an array of 64 bit integer numbers
parameter do
  name 'token'
  in_header
  description 'token to be passed as a header'
  required true
  schema do
    type 'array'
    items do
      type 'integer'
      format 'int64'
    end
  end
  style 'simple'
end

# A path parameter of a string value
parameter do
  name 'username'
  in_path
  description 'username to fetch'
  required true
  schema do
    type 'string'
  end
end

# An optional query parameter of a string value, allowing multiple values by repeating the query parameter
parameter do
  name 'id'
  in_query
  description 'ID of the object to fetch'
  required false
  schema do
    type 'array'
    items do
      type 'string'
    end
  end
  style 'form'
  explode true
end

# A free-form query parameter, allowing undefined parameters of a specific type
parameter do
  in_query
  name 'freeForm'
  schema do
    type 'object'
    additionalProperties do
      type 'integer'
    end
  end
  style 'form'
end

# A complex parameter using content to define serialization
parameter do
  in_query
  name 'coordinates'
  content do
    content_type 'application/json' do
      schema do
        type 'object'
        required ['lat', 'long']
        properties do
          property 'lat' do
            type 'number'
          end
          property 'long' do
            type 'number'
          end
        end
      end
    end
  end
end
```
