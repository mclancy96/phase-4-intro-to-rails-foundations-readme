# Introduction to Rails

Welcome to the foundations of Ruby on Rails!

## What is Ruby on Rails?

Ruby on Rails (often just "Rails") is a powerful web application framework written in the Ruby programming language. While Ruby is a general-purpose language, Rails provides a structured way to build full-featured web applications quickly and efficiently.

**Key differences from plain Ruby:**
- Ruby is a language; Rails is a framework built with Ruby.
- Rails provides conventions, generators, and tools for web development (routing, controllers, views, models, etc.).
- Rails follows the "convention over configuration" philosophy, making it faster to build apps.

## MVC Architecture

Rails is based on the Model-View-Controller (MVC) pattern:
- **Model:** Handles data and business logic (e.g., database records).
- **View:** Handles what the user sees (HTML, templates).
- **Controller:** Handles user input, interacts with models, and renders views.

```
Browser <-> Controller <-> Model
         |             |
         +----> View <-+
```

## Installing Ruby and Rails

1. **Install Ruby 3.4.5**
   - Use a version manager like [rbenv](https://github.com/rbenv/rbenv) or [rvm](https://rvm.io/).
   - Example with rbenv:
     ```sh
     rbenv install 3.4.5
     rbenv global 3.4.5
     ruby -v
     ```
2. **Install Rails 8.0.2.1**
   ```sh
   gem install rails -v 8.0.2.1
   rails -v
   ```

## Creating a New Rails App

To generate a new Rails application, run:

```sh
rails new my_app
cd my_app
```

## Running the Rails Server

Start the development server:

```sh
bin/rails server
```

Visit [http://localhost:3000](http://localhost:3000) in your browser. You should see the default Rails welcome page.

![Rails Welcome Page](https://via.placeholder.com/800x400?text=Rails+Welcome+Page)

---

You're ready to start building with Rails!
