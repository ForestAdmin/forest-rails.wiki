# How to implement an action?

### 1. Create the route

In your `config/routes.rb` file, add the route of the action. In the following example, I'm adding the route `POST /admin/invoices`.

**Note: The route cannot starts with /forest**

Example:

```ruby
Rails.application.routes.draw do
  mount ForestLiana::Engine => '/forest'
  # ... ... ...

  post '/admin/invoices' => 'invoices#generate'
end
```

### 2. Create the controller

Following the same *invoices* example, create the controller file `controllers/invoices_controller.rb` with the following content:

```ruby
class InvoicesController < ForestLiana::ApplicationController

  def generate
    # Your business logic here.
    render nothing: true
  end

end
```

Extending `ForestLiana::ApplicationController` ensures your user is authenticated before executing the `generate` method.

After processing your action, Forest will automatically refresh the collection data. In other words, you don't have to worry about serializing your updated data.