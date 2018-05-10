# Devise

Devise is an authentication Ruby gem. It's used for creating user sessions (logging a user in) but also provides handy features, such as emailing password reset instructions and account locking among other things.

## Adding Devise to your application

Simple, add the devise gem to the Gemfile

```
gem 'devise'
```

Next, install Devise by running:

```
rails g devise:install
``` 

This will create a config file located in `config/initializers/devise.rb`. Look through the file to learn about what options can be configured.

Now lets add Devise to our User model. Pass in the name of your user model (typically User) to the devise generator. 

```
rails g devise User
```

This will create a new migration file as well as update `app/models/user.rb` with devise options. Open that file and observe the following:

```
  # Include default devise modules. Others available are:
  # :confirmable, :lockable, :timeoutable and :omniauthable
  devise :database_authenticatable, :registerable,
         :recoverable, :rememberable, :trackable, :validatable
```

Notice the commented out options such as `:confirmable, :locakable`, etc. If you choose to use those features you will also want to open the newly created migration file and uncomment any DB migration actions that correspond with them.

Lastly, review `config/routes.rb` to ensure Devise added the default routing.

```
  devise_for :users
```

Now that everything _should_ be configured; run `rake db:migrate` and then start the app with `rails s`

Visit `localhost:3000/users/sign_up` and register a new user. After that try to login via `/users/sign_in` and logout.

You've now successfully added Devise to your application.

## Customizations

Once you've got the basics working the next question you'll probably have is "how can I customize this?". Customizing Devise is (for the most part) simple to do. There are 3 primary ways you can alter Devise:

* Views
* Controllers
* Routes

### Views

Suppose you want to alter the way the login page looks. To do this you must overwrite Devise's built in views. Thankfully, there's a generator for that:

```
rails g devise:views
```

This command will create a new folder in `app/views/devise` and populate it with view files relating to each Devise controller.

A quick `ls -la app/views/devise` will show you the new folders created.

```
confirmations
mailer
passwords
registrations
sessions
shared
unlocks
```

Since we want to alter the way the Login form looks, lets edit its view file

Open `app/views/devise/sessions/new.html.erb`

Change "Sign In" to "Login" and then save. Now the next time you visit the login page you will see the modification. All Devise views can be altered like this but take note to the `resource` and `resource_name` methods being called. Those are Devise methods that specify the name of the model being used (such as User). 

### Controllers

Let's say we want the user to provide their first name when registering a new account. This will require us to alter the registration view and modify the registration controller to accept and pass on the additional field. 

If your User model doesn't already have a first_name property, add it now

```
rails g migration AddFirstNameToUser first_name
rake db:migrate
```

Now modify the registration form by adding a First Name field

```
  <div class="field">
    <%= f.label :first_name %><br />
    <%= f.textfield :first_name %>
  </div>
```

Next we need to generate a registrations controller that will override the one Devise uses

```
 rails g devise:controllers users -c=registrations
 ```

**NOTE** You can specify the controllers to create by passing them to the `-c` option. This will prevent Devise from generating all controllers (which you probably don't need).

When overriding a Devise controller, you must explicitly tell Rails to use the new controller. Do this by updating `config/routes.rb`

```
  devise_for :users, controllers: {
    sessions: 'users/registrations'
  }
```

Finally, lets update the newly created registrations controller to allow first_name to be used during registration. You'll notice the controller inherits from `Devise::RegistrationsController` and the contents are commented out by default. This is great because it means you only have to implement the areas you want to customize. In this case, we just want to add the first_name property to the `devise_parameter_sanitizer`. 

Open `app/controllers/users/registrations_controller.rb` and locate the `configure_sign_up_params` method. Uncomment it and replace `:attribute` with `:first_name` in the keys array.  **Note** that other params such as :last_name would also go in into the array. Do the same with the `configure_account_update_params` method as well so the user can modify their first name in their profile page.

```
# If you have extra params to permit, append them to the sanitizer.
def configure_sign_up_params
  devise_parameter_sanitizer.permit(:sign_up, keys: [:first_name])
end

# If you have extra params to permit, append them to the sanitizer.
def configure_account_update_params
  devise_parameter_sanitizer.permit(:account_update, keys: [:first_name])
end
```

At this point you should be able to register a new user with a first name.

**Don't forget** to add the first name field to `app/views/devise/registrations/edit.html.erb` so the user can modify their first name after they've logged in.
