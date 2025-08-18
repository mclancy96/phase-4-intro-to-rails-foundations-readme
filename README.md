# Introduction to Rails

Welcome to the foundations of Ruby on Rails! This guide will help you understand what Rails is, how it differs from plain Ruby, and how to get started building your own web applications. Whether you’re new to web development or just new to Rails, you’ll find helpful explanations and examples throughout.

---

## What is Ruby on Rails?

Ruby on Rails (often just "Rails") is a powerful web application framework written in the Ruby programming language. While Ruby itself is a flexible, general-purpose language, Rails builds on top of Ruby to provide a structured, opinionated way to create full-featured web applications quickly and efficiently.

Think of Ruby as the language you speak, and Rails as a set of rules and shortcuts that help you build websites faster and with fewer decisions to make. Rails is designed to help you focus on your app’s unique features, not on reinventing the wheel.

**Key differences from plain Ruby:**

- **Ruby** is a language; **Rails** is a framework built with Ruby.
- Rails provides conventions, generators, and tools for web development (like routing, controllers, views, models, and more).
- Rails follows the "convention over configuration" philosophy, which means it makes a lot of decisions for you so you can get started faster and avoid repetitive setup.

**Example:**

In plain Ruby, you might write code to handle a web request from scratch. In Rails, you can generate a controller and have a working route in seconds:

```sh
rails generate controller Welcome index
```

This command creates all the files you need for a basic web page, saving you time and effort.

---

## Understanding MVC Architecture

One of the most important concepts in Rails is the Model-View-Controller (MVC) pattern. This pattern helps organize your code and separates concerns, making your app easier to build and maintain.

- **Model:** Handles data and business logic (for example, interacting with database records).
- **View:** Handles what the user sees (HTML, templates, and layouts).
- **Controller:** Handles user input, interacts with models, and renders views.

Here’s a simple diagram to illustrate how these parts interact:

```
Browser <-> Controller <-> Model
         |             |
         +----> View <-+
```

**How does this work in practice?**

Suppose a user visits your website to see a list of articles:

1. The **browser** sends a request to the **controller**.
2. The controller asks the **model** for the list of articles.
3. The controller passes that data to the **view**.
4. The view generates HTML, which is sent back to the browser.

This separation makes it easier to update your app. For example, you can change how data is displayed (the view) without touching how it’s stored (the model).

---

## Installing Ruby and Rails

Before you can start building with Rails, you’ll need to install both Ruby and Rails on your computer. Here’s how you can do it:

1. **Install Ruby 3.4.5**

   - It’s best to use a version manager like [rbenv](https://github.com/rbenv/rbenv) or [rvm](https://rvm.io/) to manage different versions of Ruby on your system.
   - Example with rbenv:
     ```sh
     rbenv install 3.4.5
     rbenv global 3.4.5
     ruby -v  # Should print 3.4.5
     ```
   - This ensures you’re using the correct version for your Rails projects.
2. **Install Rails 8.0.2.1**

   - Once Ruby is installed, you can install Rails using the gem command:

   ```sh
   gem install rails -v 8.0.2.1
   rails -v  # Should print 8.0.2.1
   ```

If you run into any issues, check the documentation for your version manager or search for error messages online—there’s a large community ready to help!

---

## Creating a New Rails App

With Ruby and Rails installed, you’re ready to create your first Rails application. Rails comes with a handy generator that sets up everything you need:

```sh
rails new my_app
cd my_app
```

This creates a new folder called `my_app` with all the files and folders Rails needs. Inside, you’ll find directories for your app’s code, configuration, tests, and more.

**Tip:**
You can replace `my_app` with any name you like for your project.

---

## Running the Rails Server

Now that you have a Rails app, let’s see it in action! Start the development server with:

```sh
bin/rails server
```

This command launches a local web server. Open your browser and visit [http://localhost:3000](http://localhost:3000). You should see the default Rails welcome page, which means everything is working! If you see this page, congratulations—you’ve set up your first Rails app!

---

## Next Steps

You’re now ready to start building with Rails. As you continue, you’ll learn how to create models, controllers, and views, connect to a database, and much more. Remember, Rails is designed to help you move quickly, so don’t be afraid to experiment and explore.

If you ever get stuck, check the [Rails Guides](https://guides.rubyonrails.org/) or ask for help from the Rails community. Happy coding!
