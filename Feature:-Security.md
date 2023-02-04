Our security is based on permissions to allow our users to have control as coarse or fine-grained or coarse grained as
desired.

Permissions where designed to follow the following pattern [project].[model].[action].[id].[field].[value] where the
create action excludes the [id] section since there’s no id to target. These permissions support wildcards
`sample.organization.update.*.name` - this permission means the user can update the name of any organization.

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

We have the internal representations for Users and Roles. Each of these can contain permissions. Authorization is all
based on permissions, not roles. The purpose of the roles is to create groupings of permissions to be able to easily
grant those set of permissions to any given user.

If you wish to use the security and automatic permission validation included in apized you must implement the
UserResolver interface and replace the default implementation (MemoryUserResolver) with your own implementation. Your
UserResolver implementation is then responsible for assembling the Users and Roles for a given caller.

Authentication is assumed to be with tokens. These can be passed via the `Authorization` header with the
format `Bearer [token]` or alternatively via a cookie (particularly useful for web UIs). The cookie name is configurable
with the `apized.cookie` application property and defaults to `token`.

For more advanced use of permissions we also support the concept of inferred permissions. This referes to permissions
the user is granted from the context he is in rather than having the permissions explicitly added to them. This is
particularly useful when dealing with models that have ownership since it allows us to infer the permissions at runtime
instead of adding a huge number of permissions to a user. 

Typically, this is done by adding a Filter that can calculate these.

```java
@Filter("/**")
class PermissionContextEnricher implements HttpServerFilter {
  @Inject
  BookingRepository bookingRepository;

  @Inject
  ApizedConfig config;

  @Override
  public Publisher<MutableHttpResponse<?>> doFilter(HttpRequest<?> request, ServerFilterChain chain) {
    User user = ApizedContext.getSecurity().getUser();

    if (ApizedContext.getRequest().getPathVariables().get("booking") != null) {
      Optional<Booking> optBooking = bookingRepository.get(ApizedContext.getRequest().getPathVariables().get("booking"));

      if (optBooking.isPresent() && user.getId().equals(optBooking.get().getOwner())) {
        Booking booking = optBooking.get();
        user.getInferredPermissions().addAll(List.of(
          config.getSlug() + ".booking.get." + booking.getId(),
          config.getSlug() + ".booking.update." + booking.getId() + ".owner"
        ));
      }
    }
    return chain.proceed(request);
  }
 
  @Override
  public int getOrder() {
    return -1000;
  }
}
```