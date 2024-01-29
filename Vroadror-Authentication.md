# User Authentication Documentation

## Registrations Controller (Users::RegistrationsController)

The `Users::RegistrationsController` is responsible for handling user registration actions, utilizing Devise to manage the registration process.

### `configure_sign_up_params` Method

This method, as a `before_action`, permits the inclusion of the `user_name` parameter during the sign-up process.

### `create` Method

The `create` method builds a user resource with the provided sign-up parameters, saves the resource, signs in the user, and renders the user information in JSON format.

## Sessions Controller (Users::SessionsController)

The `Users::SessionsController` manages user sessions, particularly login and logout actions.

### `respond_with` Method

This private method is responsible for rendering the user resource in JSON format after a successful login.

### `respond_to_on_destroy` Method

This private method renders a JSON response indicating a successful logout.

## Routes (`config/routes.rb`)

The route configuration specifies custom paths for user-related actions such as login, logout, and signup, mapping these actions to the corresponding controllers within the Users namespace.

# Database Migration Documentation

## Change User Indexes to SQL Server (`ChangeUserIndexesToSqlServerv2` Migration)

The migration `ChangeUserIndexesToSqlServerv2` addresses specific requirements for SQL Server regarding unique indexes on the User model.

### `up` Method

- Removes existing indexes on `:email` and `:reset_password_token`.
- Adds new unique indexes using SQL commands for `:reset_password_token` and `:email`.

### `down` Method

- Drops the added unique indexes.
- Adds back the original indexes on `:email` and `:reset_password_token`.

This migration ensures that the database conforms to SQL Server requirements for unique indexes on the User model.

Feel free to customize or expand on each section based on the specific needs of your project.
