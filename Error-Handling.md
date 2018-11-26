**NOTE: THIS DOCUMENTATION IS NOT COMPLETE YET. WE ARE WORKING ON THAT.**

## Error Handling

There are some error handlers in this gem:

```
RDStation::ErrorHandler::ConflictingField
RDStation::ErrorHandler::ExpiredAccessToken
RDStation::ErrorHandler::ExpiredCodeGrant
RDStation::ErrorHandler::InvalidCredentials
RDStation::ErrorHandler::ResourceNotFound
RDStation::ErrorHandler::Unauthorized
RDStation::ErrorHandler::Default
```

Each of these handlers is responsible for recognize and raise a specific error in the RD Station API.

For example, if the request to RD Station API returns 401 Unauthorized, this gem will raise a `RDStation::ErrorHandler::Unauthorized` error.

In your client, the only thing you need to do is to is rescue the error. This error object returns an attribute named `details`, with some aditional details of the request. Take a look at the following example:

```ruby
contacts = RDStation::Contacts.new("INVALID_TOKEN")

begin
  contacts.by_uuid('086444ae-8ef1-4d19-aaa9-2961398e1e99')
rescue RDStation::Error::Unauthorized => exception
  puts exception.details
end

> { "error_type" => "UNAUTHORIZED", "error_message" => "Invalid token." }
```

As you can see, the details is a hash containing some informations about the error. This hash will always return an `error_message` attribute, but there are some optional attributes that can be returned:

- `error_type`
- `headers`
- `body`
- `path`

