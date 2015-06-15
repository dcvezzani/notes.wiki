Get familiar with Rails and Angular JS integration.

* http://angular-rails.com/find_and_browse.html
* http://fdietz.github.io/recipes-with-angular-js/backend-integration-with-ruby-on-rails/consuming-rest-apis.html

Free Angular JS template (didn't end up using).

http://www.himpfen.com/html-angularjs-template/

Putting vendor js and css resources in a Rails app.

http://stackoverflow.com/questions/23233178/ruby-on-rails-where-should-i-put-the-third-party-css-js-files

Testing Rails and Angular JS app.

* http://www.angularonrails.com/use-rspec-test-angular-rails-single-page-application/
* http://justinleitgeb.com/rails/common-rails-testing-mistakes/
* https://github.com/plataformatec/devise#test-helpers

```
sign_in :user, @user   # sign_in(scope, resource)
sign_in @user          # sign_in(resource)

sign_out :user         # sign_out(scope)
sign_out @user         # sign_out(resource)
```

* http://stackoverflow.com/questions/4308094/all-ruby-tests-raising-undefined-method-authenticate-for-nilnilclass
* http://stackoverflow.com/questions/20614213/how-to-include-a-support-file-in-rails-4-for-rspec

```
Dir[Rails.root.join("spec/support/**/*.rb")].each {|f| require f}
```

Use database_cleaner instead of transactional fixures.  There seems to be a server that gets spun up when starting the tests that does not play well with each individual test when trying to generate records in AR.

http://www.opinionatedprogrammer.com/2011/02/capybara-and-selenium-with-rspec-and-rails-3/

Defining feature tests.

https://www.relishapp.com/rspec/rspec-rails/docs/feature-specs/feature-spec

Using Devise helpers to stub out authentication.

http://blog.pixarea.com/2013/01/making-rspec-feature-specs-easy-with-devise/

Using teaspoon to test Angular JS.

https://github.com/modeset/teaspoon

Iterating over an object's properties in coffee script.

http://stackoverflow.com/questions/6408726/iterate-over-object-in-coffeescript

```
ages = {}
ages["jim"] = 12
ages["john"] = 7

for k,v of ages
  console.log k + " is " + v
```

Generating factories after models exist.

```
rails g factory_girl:model User email:text password:text pay_rate:float
```

