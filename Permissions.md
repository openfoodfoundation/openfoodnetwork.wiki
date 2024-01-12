Users have permission to view and update resources based on certain rules. 

Generally, these rules are defined in the [`Permissions`](https://github.com/openfoodfoundation/openfoodnetwork/blob/master/lib/open_food_network/permissions.rb) class, which provides methods to retrieve data based on the current user's permissions. 

An additional layer is provided by the gem CanCanCan, which has rules defined in the [`Ability`](https://github.com/openfoodfoundation/openfoodnetwork/blob/master/app/models/spree/ability.rb) class. Many of these rules use `Permissions` or other scopes to check access.
The `ResourceController` automatically checks for permission on each action, and can be called directly for a class or instance, for example:

```ruby
can?(:admin, EnterpriseFee) && can?(:manage_enterprise_fees, enterprise)
```

See the CanCanCan [readme](https://github.com/CanCanCommunity/cancancan/blob/develop/docs/README.md) for more details.

## See also
Permissions are described in the user guide:
* [Enterprise Permissions](https://guide.openfoodnetwork.org/basic-features/enterprise-profile/enterprise-to-enterprise-permissions-e2es)
* [Permissions in multi-enterprise order cycles](https://guide.openfoodnetwork.org/basic-features/shopfront/order-cycle/permissions-in-multi-enterprise-order-cycles)