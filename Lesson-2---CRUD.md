# Learn Ruby On Rails

## Lesson 2 - CRUD generation

**Objectives**

* What is CRUD?
* Creating a Single Model

### What is CRUD?

CRUD is an acronym that stands for **C**reate **R**ead **U**pdate **D**elete. Generaly speaking, CRUD actions are performed on one or more data objects. Rails provides commands that generate everything required to create objects and CRUD actions in an application.

### Creating a Single Model

Have a look at the [generator documentation]() for a deep dive into the Rails generator.

Let's create a data model that we can use throughout the course. 

```
rails g model Manufacturer name active:boolean priority:integer 
```

The output will look something like

```
Running via Spring preloader in process 8202
      invoke  active_record
      create    db/migrate/20180315122000_create_manufacturers.rb
      create    app/models/manufacturer.rb
```

The generator has created a database migration and a model for us automatically. Let's make some quick modifications to the migration before we update the database. We want to set a default priority and active value for each new Manufacturer that is created.

Open the migration file that was just generated and make the following changes:

```
class CreateManufacturers < ActiveRecord::Migration[5.1]
  def change
    create_table :manufacturers do |t|
      t.string :name
      t.boolean :active, default: false
      t.integer :priority, default: 0

      t.timestamps
    end
  end
end
```

Run the DB migration with the following command:

```
rake db:migrate
```

and the output will look similar to 

```
Running via Spring preloader in process 8275
== 20180315122000 CreateManufacturers: migrating ==============================
-- create_table(:manufacturers)
   -> 0.0016s
== 20180315122000 CreateManufacturers: migrated (0.0017s) =====================
```

We are now ready to add a Manufacturer record into the database. Since we haven't created a front end yet, let's create a new record via the Rails console.

To open the rails console run:

```
rails c
```

At this point we haven't added any validations that will prevent us from creating a new record. To create a record via the console, use the `create` method on the name of the model. Pass in a hash containing each property and value you want to set.

```
2.3.4 :002 > Manufacturer.create(name: "Widget Inc.")
```

Running this code will output 

```
   (0.1ms)  begin transaction
  SQL (0.3ms)  INSERT INTO "manufacturers" ("name", "created_at", "updated_at") VALUES (?, ?, ?)  [["name", "Widget Inc."], ["created_at", "2018-03-15 12:27:51.504227"], ["updated_at", "2018-03-15 12:27:51.504227"]]
   (37.4ms)  commit transaction
 => #<Manufacturer id: 1, name: "Widget Inc.", active: false, priority: 0, created_at: "2018-03-15 12:27:51", updated_at: "2018-03-15 12:27:51">
 ```

There are two things to note in the output. The first, `active` is false and `priority` is 0 just like how we defined the defaults to be in the migration. Second thing to note is because we don't have any validations on the Manufacturer model, its possible to create another record with the same name or worse, no name at all. Let's fix that by adding a couple validations. 

Exit the Rails console by typing `exit` (then hit enter). 

Next, open `app/models/manufacturer.rb`

As you can see, the class is basically empty but note that it inherits all the Rails ActiveRecord ORM methods from `ApplicationRecord`.


```
class Manufacturer < ApplicationRecord
end
```

There are two types of validation checks we want to make before allowing a Manufacturer record to be saved. We want to verify a `name` value is provided and that it's unique. To do this 

```
class Manufacturer < ApplicationRecord
  validates :name, uniqueness: true, presence: true
end
```

Save that file and open Rails console again. Let's try to create a couple invalid records:

```
2.3.4 :002 > man = Manufacturer.create(name: "Widget Inc.")
```

Notice in the output the line `   (0.1ms)  rollback transaction`. That means the record was not saved. 

```
   (0.1ms)  begin transaction
  Manufacturer Exists (0.2ms)  SELECT  1 AS one FROM "manufacturers" WHERE "manufacturers"."name" = ? LIMIT ?  [["name", "Widget Inc."], ["LIMIT", 1]]
   (0.1ms)  rollback transaction
 => #<Manufacturer id: nil, name: "Widget Inc.", active: false, priority: 0, created_at: nil, updated_at: nil>
 ```
 
 We can access the object's validation errors to find out why the record wasn't save.
 
 ```
2.3.4 :005 > man.errors.full_messages
 => ["Name has already been taken"]
 ```
 
 Let's try out creating a record without a `name` value
 
 ```
 2.3.4 :006 > man = Manufacturer.create(name: "")
   (0.1ms)  begin transaction
  Manufacturer Exists (0.2ms)  SELECT  1 AS one FROM "manufacturers" WHERE "manufacturers"."name" = ? LIMIT ?  [["name", ""], ["LIMIT", 1]]
   (0.0ms)  rollback transaction
 => #<Manufacturer id: nil, name: "", active: false, priority: 0, created_at: nil, updated_at: nil>
2.3.4 :007 > man.errors.full_messages
 => ["Name can't be blank"]
 ```
 
 As you can see, the validation did not pass and the record was not saved. 
 
In nomral practive, verifying validations in Rails console is not the best method. Instead, create an automated test.

First, look at the Manufacturer factory and make any adjustments.

```
# spec/factories/manufacturers.rb

FactoryBot.define do
  factory :manufacturer do
    name "Foo Co"    
    active true
    priority 0
  end
end
``` 

Next, add some test conditions

require 'rails_helper'

```
# spec/models/manufacturer_spec.rb

RSpec.describe Manufacturer, type: :model do
  it "requires a name" do
    man = FactoryBot.build :manufacturer, name: ""
    man.valid?
    expect(man.errors[:name]).to include("can't be blank")
  end

  it "requires a uniqe name" do
    man = FactoryBot.create :manufacturer
    man2 = FactoryBot.build :manufacturer
    man2.valid?
    expect(man2.errors[:name]).to include("has already been taken")
  end
end
```

Finally, run the tests.

```
rspec spec/
```

If all goes well, you'll see 2 examples run and 9 failures
```
Manufacturer
  requires a name
  requires a uniqe name

Top 2 slowest examples (0.02434 seconds, 91.3% of total time):
  Manufacturer requires a name
    0.01671 seconds ./spec/models/manufacturer_spec.rb:4
  Manufacturer requires a uniqe name
    0.00763 seconds ./spec/models/manufacturer_spec.rb:10

Finished in 0.02666 seconds (files took 1.63 seconds to load)
2 examples, 0 failures
```
