## Features

##

### Audit trail

By using apized, your model will automatically be put into an audit trail. This is achieved by storing a snapshot of the
object at the time of the interaction on the database. By default, the object shape is the exact same shape you would
get from calling the api itself. In order to provide flexibility you can use the `@AuditField` and `@AuditIgnore` to
manipulate what this snapshot will look like on your database.

### Event publishing

By using apized, your model will automatically be put into an ESB. This is achieved by generating a snapshot of the
object at the time of the interaction. By default, the object shape is the exact same shape you would
get from calling the api itself. In order to provide flexibility you can use the `@EventField` and `@EventIgnore` to
manipulate what this snapshot will look like on your ESB message.

### Behaviours

Apized follows the Controller-Service-Repository pattern. These layers are auto-generated for you at
compile time. You can extend the generated service and repository layers by implementing extensions.
The behaviours form a request execution pipeline. Behaviours encapsulate a given business requirement in its own class
and leaves nice and isolated.

### OpenAPI documentation

Our generated Controllers are annotated with OpenAPI annotations and therefore you get openapi documentation out of the
box.

### Security

Our security is based on permissions to allow our users to have control as fine-grained or coarse grained as they wish.

Permissions where designed to follow the following pattern [project].[model].[action].[id].[field].[value] where the
create action excludes the [id] section since there’s no id to target. These permissions support wildcards
sample.organization.update.*.name - this would mean the user can update the name of any organization.

Some examples:

| Permission                                                             | description                                                                                                                                                         |
|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `*`                                                                    | God permission, can to anything on any service                                                                                                                      |
| `sample`                                                               | Access to do everything on anything in the sample service                                                                                                           |
| `sample.organization`                                                  | Can do all operations on all organizations                                                                                                                          |
| `sample.organization.create`                                           | Can create organizations                                                                                                                                            |
| `sample.organization.update.4b949872-f9ec-489f-8f4c-613b7a9c1ecf`      | Can update organization with id `4b949872-f9ec-489f-8f4c-613b7a9c1ecf`                                                                                              |
| `sample.organization.update.4b949872-f9ec-489f-8f4c-613b7a9c1ecf.name` | Can update only the name of organization `4b949872-f9ec-489f-8f4c-613b7a9c1ecf`                                                                                     |
| `sample.address.update.*.country.PT`                                   | Can update the country of any address to `PT` but not set any other country (unless either a broader permission or permission for another country is also provided) |

Permissions are evaluated for each affected model (and field) when a request is made. If, for example, you send the
payload of an organization with an employee in it both `sample.organization.create` and `sample.employee.create` will be
verified.

### Federation

Every instance of every server becomes an API Gateway. The only thing to bear in mind is that you must request the root
object of your query to the servers that contain that model directly.