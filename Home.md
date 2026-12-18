# Building a Blog with the Calm Framework

This handbook walks you through building a fast, type-safe, hypermedia-driven web application with **Crystal**, **PostgreSQL**, and **HTMX**—delivering AJAX-like interactivity without writing a single line of custom JavaScript.

---

## Chapter 1: Project Setup

### 1.1. Create a New Project
Create a directory for your blog and add the `calm` shard as a dependency:

```bash
mkdir calm_blog && cd calm_blog
```

Create your `shard.yml` file:

```yaml
name: calm_blog
version: 0.1.0

dependencies:
  calm:
    git: codeillusion-com/calm
    # path: ../calm
```

### 1.2. Install and Initialize
Running `shards install` fetches the dependencies and compiles the `./bin/calm` CLI binary, while `init` scaffolds the application structure, `.gitignore`, `.env`, `.env.example`, and Docker Compose files:

```bash
shards install
./bin/calm init
```

### 1.3. Environment Configuration & PostgreSQL
Calm automatically loads variables from `.env` into `ENV` on startup (and never overwrites variables already set by your OS or Docker environment). Inspect your generated `.env` file:

```env
DATABASE_URL=postgres://postgres:postgres@localhost:5432/calm_blog_dev
AUTH_TOKEN_SECRET=generated_random_hex_secret
AUTH_TOKEN_EXPIRATION=120
HOST=127.0.0.1
PORT=3000
```

`config/settings.cr` reads these directly from `ENV`:

```crystal
Calm::Config.database_url = ENV["DATABASE_URL"]
Calm::Config.auth_token_secret = ENV["AUTH_TOKEN_SECRET"]
Calm::Config.auth_token_expiration = ENV["AUTH_TOKEN_EXPIRATION"]?.try(&.to_i?) || 60
```

Start the local development PostgreSQL container:

```bash
docker compose -f docker-compose.dev.yml up -d
```

---

## Chapter 2: Models, Associations & Migrations

Our blog consists of three core models: **Users (`User`)**, **Posts (`Post`)**, and **Comments (`Comment`)**.

### 2.1. Generate `User`, `Post`, and `Comment`
Generate all three resources using the Calm CLI:

```bash
./bin/calm g resource user email:string password_digest:string
./bin/calm g resource post user_id:integer title:string body:text
./bin/calm g resource comment post_id:integer user_id:integer body:text
```

### 2.2. Wire Up Associations & Password Hashing
1. **`app/models/user.cr`:** Include `Calm::Authenticatable` for automatic Bcrypt password hashing and link posts and comments:
   ```crystal
   class User < Calm::Model
     include Calm::Authenticatable

     mapping({ email: String, password_digest: String })
     validates_presence_of [:email, :password_digest]

     has_many :posts
     has_many :comments
   end
   ```

2. **`app/models/post.cr`:** Link each post to its author and its comments:
   ```crystal
   class Post < Calm::Model
     mapping({ user_id: Int32, title: String, body: String })
     validates_presence_of [:user_id, :title, :body]

     belongs_to :user
     has_many :comments
   end
   ```

3. **`app/models/comment.cr`:** Link each comment to its parent post and its author:
   ```crystal
   class Comment < Calm::Model
     mapping({ post_id: Int32, user_id: Int32, body: String })
     validates_presence_of [:post_id, :user_id, :body]

     belongs_to :post
     belongs_to :user
   end
   ```

### 2.3. Add a Unique Index for Users
The CLI generator automatically adds `t.index` entries for foreign keys (such as `user_id` and `post_id`). Update the generated users migration (`db/migrations/..._create_users.cr`) using the migration DSL so duplicate email addresses cannot be registered:

```crystal
class CreateUsers < Calm::Database::Migration
  def up
    create_table "users" do |t|
      t.string "email", null: false
      t.string "password_digest", null: false
      t.timestamps
      t.index :email, unique: true
    end
  end

  def down
    drop_table "users"
  end
end
```

### 2.4. Run Database Migrations
Apply all pending migrations using the CLI wrapper:

```bash
./bin/calm db:migrate
```

---

## Chapter 3: User Registration, Bcrypt Auth & Flash Messages

Let's build real user sign-up and sign-in backed by PostgreSQL, Crystal's built-in `Crypto::Bcrypt::Password` module, typed `Params`, `form_for` helpers, and one-time `Flash` notifications.

### 3.1. Password Hashing in `User` (`app/models/user.cr`)
```crystal
require "crypto/bcrypt/password"

class User < Calm::Model
  mapping({
    email: String,
    password_digest: String
  })

  validates_presence_of [:email, :password_digest]

  has_many :posts

  def password=(plain_password : String)
    return if plain_password.blank?
    @password_digest = Crypto::Bcrypt::Password.create(plain_password, cost: 10).to_s
  end

  def self.authenticate(email : String, plain_password : String) : User?
    user = where({"email" => email.downcase.strip}).first?
    return nil unless user && (digest = user.password_digest)

    bcrypt_hash = Crypto::Bcrypt::Password.new(digest)
    bcrypt_hash.verify(plain_password) ? user : nil
  end
end
```

### 3.2. Automatic `current_user` in `ApplicationController`
You don't need to write any boilerplate to load the signed-in user. The generated `app/controllers/application_controller.cr` uses a compile-time macro (`{% if parse_type("User").resolve? %}`) that automatically activates memoized `current_user : User?` loading as soon as your `User` model exists—and forwards both `@current_user` and `@flash` into every view and `ApplicationView#layout`:

```crystal
class ApplicationController < Calm::Controller
  {% if parse_type("User").resolve? %}
    @current_user : User?
    @current_user_loaded = false

    def current_user : User?
      return @current_user if @current_user_loaded
      @current_user_loaded = true

      if uid = current_user_id
        @current_user = User.find(uid)
      end
      @current_user
    end
  {% end %}
end
```

### 3.3. Shared Layout (`app/views/application_view.cr`)
Create `app/views/application_view.cr` to wrap every full-page request with Pico CSS, HTMX, the generated SVG favicon, navigation links, and dismissible flash messages (`notice` / `alert`):

```crystal
class ApplicationView < Calm::View
  def layout(content : String)
    html(lang: "en") do
      head do
        meta(charset: "utf-8")
        meta(name: "viewport", content: "width=device-width, initial-scale=1")
        title("Calm Blog")
        link(rel: "icon", type: "image/svg+xml", href: "/favicon.svg")
        link(rel: "stylesheet", href: "https://jsdelivr.net")
        script(src: "https://unpkg.com") { }
      end

      body do
        nav(class: "container") do
          ul do
            li { strong { a("Calm Blog", href: "/posts") } }
          end
          ul do
            if u = user
              li { span("Signed in as #{u.email}") }
              li do
                form(action: "/logout", method: "POST", style: "margin: 0;") do
                  input(type: "hidden", name: "csrf_token", value: @ui.csrf_token)
                  button("Logout", type: "submit", class: "secondary outline")
                end
              end
            else
              li { a("Login", href: "/login") }
              li { a("Register", href: "/register", role: "button") }
            end
          end
        end

        main(class: "container") do
          if f = @flash
            if msg = f[:notice]
              div(style: "display: flex; justify-content: space-between; align-items: center; padding: 0.75rem 1rem; background: #d4edda; color: #155724; border-radius: 6px; margin-bottom: 1rem;") do
                span(msg)
                button("×", type: "button", onclick: "this.parentElement.remove()", style: "background: none; border: none; color: inherit; font-size: 1.25rem; line-height: 1; cursor: pointer; padding: 0; margin: 0; width: auto;")
              end
            end
            if err = f[:alert]
              div(style: "display: flex; justify-content: space-between; align-items: center; padding: 0.75rem 1rem; background: #f8d7da; color: #721c24; border-radius: 6px; margin-bottom: 1rem;") do
                span(err)
                button("×", type: "button", onclick: "this.parentElement.remove()", style: "background: none; border: none; color: inherit; font-size: 1.25rem; line-height: 1; cursor: pointer; padding: 0; margin: 0; width: auto;")
              end
            end
          end

          raw content
        end
      end
    end
  end
end
```

### 3.4. Auth Controllers (`app/controllers/`)

#### `app/controllers/registrations_controller.cr`
```crystal
class RegistrationsController < ApplicationController
  def new
    render(AuthView) { |v| v.signup }
  end

  def create
    email = params.string("email").downcase
    password = params.string("password")

    if password.size < 8
      redirect_to "/signup", alert: "Password must be at least 8 characters long."
      return
    end

    user = User.new(email: email)
    user.password = password

    if user.save && (id = user.id)
      sign_in(id)
      redirect_to "/posts", notice: "Welcome! Your account has been created."
    else
      redirect_to "/signup", alert: "Could not create account."
    end
  rescue
    redirect_to "/signup", alert: "Email address is already registered."
  end
end
```

#### `app/controllers/sessions_controller.cr`
```crystal
class SessionsController < ApplicationController
  def new
    render(AuthView) { |v| v.login }
  end

  def create
    email = params.string("email")
    password = params.string("password")

    if (user = User.authenticate(email, password)) && (id = user.id)
      sign_in(id)
      redirect_to "/posts", notice: "Signed in successfully."
    else
      redirect_to "/login", alert: "Invalid email or password."
    end
  end

  def destroy
    sign_out
    redirect_to "/posts", notice: "You have been signed out."
  end
end
```

---

## Chapter 4: Fine-Grained Policies

### 4.1. Post Ownership (`app/policies/post_policy.cr`)
Allow anyone to read and search posts, require sign-in to publish, and restrict editing and deletion to the post's author:

```crystal
class PostPolicy < Calm::Policy
  def index?; true; end
  def search?; true; end
  def show?; true; end
  def new?; logged_in?; end
  def create?; logged_in?; end

  def edit?; owner?; end
  def update?; owner?; end
  def destroy?; owner?; end

  private def owner? : Bool
    return false unless uid = current_user_id
    post_id = @context.request.headers["X-Route-Param-id"]?.try(&.to_i?) || 0
    post = Post.find(post_id)
    !post.nil? && post.user_id == uid
  end
end
```

### 4.2. Restrict Post & Comment Management to Owners
Update `app/policies/post_policy.cr` so anyone can read posts, logged-in users can create them, and only the author can edit or delete their own posts:

```crystal
class PostPolicy < Calm::Policy
  def index?; true; end
  def show?; true; end
  def new?; logged_in?; end
  def create?; logged_in?; end
  def edit?; owner?; end
  def update?; owner?; end
  def destroy?; owner?; end

  private def owner? : Bool
    return false unless uid = current_user_id
    post_id = @context.request.headers["X-Route-Param-id"]?.try(&.to_i?) || 0
    post = Post.find(post_id)
    !post.nil? && post.user_id == uid
  end
end
```

Update `app/policies/comment_policy.cr` so only signed-in users can post comments, and only the comment's author can delete it:

```crystal
class CommentPolicy < Calm::Policy
  def index?; true; end
  def create?; logged_in?; end
  def destroy?; owner?; end

  private def owner? : Bool
    return false unless uid = current_user_id
    comment_id = @context.request.headers["X-Route-Param-id"]?.try(&.to_i?) || 0
    comment = Comment.find(comment_id)
    !comment.nil? && comment.user_id == uid
  end
end
```


### 4.3. Assign `current_user_id` Automatically When Creating Posts
In `app/controllers/posts_controller.cr`, assign `user_id: current_user_id` from the signed-in session rather than trusting form parameters:

```crystal
  def create
    post = Post.new(
      user_id: current_user_id,
      title: params.string("title"),
      body: params.string("body")
    )
    if post.save
      fragment(PostsView) { |v| v.item_row(post) }
    else
      render_html("All fields are required!", 422)
    end
  end
```

---

## Chapter 5: AJAX-Style Interactivity with HTMX & Safe SQL

Instead of fetching JSON and rendering templates on the client, HTMX requests **HTML fragments** directly from the server and swaps them into the DOM.

Calm protects database queries against **SQL injection** via parameterized queries (`$1, $2...`) and compile-time column allowlisting:
* `Model.where({"column" => value})` — safely filters records by exact column matches.
* `Model.search(query, in: [:col1, :col2])` — executes a case-insensitive `ILIKE` search in PostgreSQL while escaping wildcard characters (`%`, `_`, `\`).
* `Model.find!(id)` — fetches a record or automatically raises `Calm::RecordNotFound`, returning a clean `404 Not Found` response.

### 5.1. Layout with `@current_user` & `@flash` (`app/views/application_view.cr`)
```crystal
class ApplicationView < Calm::View
   def layout(content : String)
    html(lang: "en") do
      head do
        title "Calm Blog"
        link(rel: "stylesheet", href: "https://jsdelivr.net")
        script(src: "https://jsdelivr.net") { "" }
      end
      body do
        header(class: "container") do
          nav do
            ul do
              li { a("Calm Blog", href: "/posts") }
            end
            ul do
              if u = user
                li { span "Signed in as #{u.email}" }
                li { a("Sign Out", href: "/logout") }
              else
                li { a("Sign In", href: "/login") }
                li { a("Sign Up", href: "/signup") }
              end
            end
          end
        end
        main(class: "container") do
          if f = @flash
            if msg = f[:notice]
              div(style: "padding: 0.75rem; background: #d4edda; color: #155724; border-radius: 6px; margin-bottom: 1rem;") { msg }
            end
            if err = f[:alert]
              div(style: "padding: 0.75rem; background: #f8d7da; color: #721c24; border-radius: 6px; margin-bottom: 1rem;") { err }
            end
          end

          raw content
        end
      end
    end
  end
end
```

### 5.2. Render Comments & Safe HTML on the Post Detail Page
Update `PostsView#show` in `app/views/posts_view.cr` to display sanitized HTML content with `safe_html`, show the comment form only to signed-in users, and render existing comments as cards:

```crystal
  def show(post : Post, comments : Array(Comment))
    a("← Back to posts", href: "/posts")
    h1 post.title
    div(class: "post-content") { safe_html(post.body) }

    h3 "Comments"

    if user
      form_for(Comment.new, url: "/comments", htmx_target: "#comments-list", htmx_swap: "afterbegin") do |f|
        input(type: "hidden", name: "post_id", value: post.id.to_s)
        f.text_area :body, placeholder: "Write a comment..."
        f.submit "Submit"
      end
    else
      p do
        span "Please "
        a("sign in", href: "/login")
        span " to leave a comment."
      end
    end

    div(id: "comments-list", style: "margin-top: 1.5rem;") do
      comments.each do |comment|
        CommentsView.new(@ui, @current_user).item_row(comment)
      end
    end
  end
```

### 5.3. Comments Controller, Routes & Card View
Clean up `config/routes.cr` so comments only expose `create` and `destroy`:

```crystal
post   "/comments",     to: "comments#create"
delete "/comments/:id", to: "comments#destroy"
```

Update `app/controllers/comments_controller.cr` to assign `current_user_id` automatically and return an HTML fragment for HTMX:

```crystal
class CommentsController < ApplicationController
  def create
    comment = Comment.new(
      post_id: params.int("post_id"),
      user_id: current_user_id,
      body: params.string("body")
    )
    if comment.save
      fragment(CommentsView) { |v| v.item_row(comment) }
    else
      render_html("Comment cannot be empty", 422)
    end
  end

  def destroy
    Comment.find!(params.int("id")).destroy
    render_html("")
  end
end
```

Update `app/views/comments_view.cr` to render each comment as an `<article>` card with the author's email and an owner-only delete button:

```crystal
class CommentsView < Calm::View
  def item_row(comment : Comment)
    article(id: "comment-#{comment.id}", style: "padding: 1rem; margin-bottom: 1rem;") do
      header(style: "display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.5rem;") do
        strong(comment.user.try(&.email) || "Unknown user")

        if (u = user) && u.id == comment.user_id
          button(
            "Delete",
            class: "secondary outline",
            style: "padding: 0.25rem 0.6rem; font-size: 0.8rem; width: auto; margin: 0;",
            hx_delete: "/comments/#{comment.id}",
            hx_target: "#comment-#{comment.id}",
            hx_swap: "outerHTML",
            hx_confirm: "Delete this comment?",
            hx_headers: %({"X-CSRF-Token": "#{@ui.csrf_token}"})
          )
        end
      end

      div { safe_html(comment.body) }
    end
  end
end
```

#### `app/controllers/comments_controller.cr`
```crystal
class CommentsController < ApplicationController
  def create
    comment = Comment.new(
      post_id: params.int("post_id"),
      author: params.string("author"),
      body: params.string("body")
    )
    if comment.save
      fragment(CommentsView) { |v| v.item_row(comment) }
    else
      render_html("Invalid comment", 422)
    end
  end

  def destroy
    Comment.find!(params.int("id")).destroy
    render_html("")
  end
end
```

---

## Chapter 6: Routes & Running the Server

### 6.1. Define Routes (`config/routes.cr`)
With Calm's Radix-tree router, static segments (like `/posts/search`) and dynamic `:id` parameters are matched cleanly:

```crystal
Calm::Application.routes do
  get    "/",             to: "posts#index"

  get    "/signup",       to: "registrations#new"
  post   "/signup",       to: "registrations#create"
  get    "/login",        to: "sessions#new"
  post   "/login",        to: "sessions#create"
  get    "/logout",       to: "sessions#destroy"

  get    "/posts",        to: "posts#index"
  get    "/posts/search", to: "posts#search"
  get    "/posts/:id",    to: "posts#show"
  post   "/posts",        to: "posts#create"
  delete "/posts/:id",    to: "posts#destroy"

  post   "/comments",     to: "comments#create"
  delete "/comments/:id", to: "comments#destroy"
end
```

### 6.2. Start the Development Server
```bash
./bin/calm s
```

Open `http://127.0.0.1:3000` in your browser to test sign-up, flash messages, live search, and HTMX comments.

---

## Chapter 7: Inline Editing with HTMX & `form_for`

With HTMX and `form_for`, clicking **Edit** on a post card swaps that single card into an inline edit form (`hx_swap: "outerHTML"`). Because `post.id` is already present, `form_for` automatically sends a `PATCH` request and pre-fills the inputs.

### 7.1. Add Edit & Cancel Fragments (`app/views/posts_view.cr`)
Update `item_row` with an **Edit** button, and add `edit_form`:

```crystal
  def item_row(post : Post)
    div(id: "post-#{post.id}", style: "border-bottom: 1px solid #ccc; padding: 1rem 0;") do
      h2 { a(post.title, href: "/posts/#{post.id}") }
      p post.body

      if (u = user) && u.id == post.user_id
        div(class: "grid") do
          button(
            "Edit",
            class: "outline",
            hx_get: "/posts/#{post.id}/edit",
            hx_target: "#post-#{post.id}",
            hx_swap: "outerHTML"
          )
          button(
            "Delete",
            class: "secondary outline",
            hx_delete: "/posts/#{post.id}",
            hx_target: "#post-#{post.id}",
            hx_swap: "outerHTML",
            hx_confirm: "Are you sure?",
            hx_headers: %({"X-CSRF-Token": "#{@ui.csrf_token}"})
          )
        end
      end
    end
  end

  def edit_form(post : Post)
    div(id: "post-#{post.id}", style: "border-bottom: 1px solid #ccc; padding: 1rem 0;") do
      form_for(post, url: "/posts/#{post.id}", htmx_target: "#post-#{post.id}") do |f|
        f.text_field :title
        f.text_area :body
        div(class: "grid") do
          f.submit "Save Changes"
          button(
            "Cancel",
            type: "button",
            class: "secondary outline",
            hx_get: "/posts/#{post.id}/card",
            hx_target: "#post-#{post.id}",
            hx_swap: "outerHTML"
          )
        end
      end
    end
  end
```

### 7.2. Controller Actions & Routes
Add `edit`, `card`, and `update` to `PostsController` (`app/controllers/posts_controller.cr`):

```crystal
  def edit
    post = Post.find!(params.int("id"))
    fragment(PostsView) { |v| v.edit_form(post) }
  end

  def card
    post = Post.find!(params.int("id"))
    fragment(PostsView) { |v| v.item_row(post) }
  end

  def update
    post = Post.find!(params.int("id"))
    post.title = params.string("title")
    post.body = params.string("body")
    if post.save
      fragment(PostsView) { |v| v.item_row(post) }
    else
      render_html("Invalid data", 422)
    end
  end
```

Register the routes in `config/routes.cr`:

```crystal
  get   "/posts/:id/edit", to: "posts#edit"
  get   "/posts/:id/card", to: "posts#card"
  patch "/posts/:id",      to: "posts#update"
```

---

## Chapter 8: Load-More Pagination with HTMX

Use `Post.paginate(page: page, per_page: per_page)` to load posts in pages using PostgreSQL `LIMIT` and `OFFSET`, replacing a **Load More** button with the next batch of posts seamlessly.

### 8.1. Update `PostsController#index` (`app/controllers/posts_controller.cr`)
```crystal
  PER_PAGE = 5

  def index
    page = params.int("page", default: 1)
    posts = Post.paginate(page: page, per_page: PER_PAGE)
    has_more = posts.size == PER_PAGE

    if page > 1
      fragment(PostsView) { |v| v.page_items(posts, page, has_more) }
    else
      render(PostsView) { |v| v.index(posts, page, has_more) }
    end
  end
```

### 8.2. Self-Replacing Load More Button (`app/views/posts_view.cr`)
```crystal
  def index(posts : Array(Post), page : Int32 = 1, has_more : Bool = false)
    h1 "Posts"

    input(
      type: "search",
      name: "q",
      placeholder: "Search posts...",
      hx_get: "/posts/search",
      hx_trigger: "keyup changed delay:300ms, search",
      hx_target: "#posts-list"
    )

    if user
      form_for(Post.new, url: "/posts", htmx_target: "#posts-list", htmx_swap: "afterbegin") do |f|
        f.text_field :title, placeholder: "Post title"
        f.text_area :body, placeholder: "Write your post..."
        f.submit "Publish"
      end
    end

    div(id: "posts-list") do
      page_items(posts, page, has_more)
    end
  end

  def page_items(posts : Array(Post), page : Int32, has_more : Bool)
    posts.each { |post| item_row(post) }

    if has_more
      div(id: "load-more-#{page}", style: "margin-top: 1rem; text-align: center;") do
        button(
          "Load More",
          class: "outline",
          hx_get: "/posts?page=#{page + 1}",
          hx_target: "#load-more-#{page}",
          hx_swap: "outerHTML"
        )
      end
    end
  end
```

---

## Chapter 9: Real-Time Updates with SSE, Health Checks & Grafana Metrics

Beyond request-response HTMX interactions, Calm includes built-in support for **Server-Sent Events (SSE)**, SmallRye-style **Health Checks**, **Prometheus / Grafana metrics**, structured request logging, static asset serving, and graceful shutdown.

### 9.1. Live Updates via SSE (`stream_sse`) & HTMX
Unlike WebSockets, SSE works over standard HTTP. Create `app/controllers/events_controller.cr` to stream a lightweight fingerprint (`count|content_hash`) whenever posts are created, edited, or deleted:

```crystal
class EventsController < ApplicationController
  def live
    stream_sse do |sse|
      loop do
        state = Calm::Database.connection.scalar(
          "SELECT COUNT(*)::text || '|' || COALESCE(SUM(hashtext(title || body))::text, '0') FROM posts"
        ).to_s
        sse.send(state, event: "posts_changed")
        sleep 2.seconds
      end
    rescue ex
      Log.debug { "SSE stream closed: #{ex.message}" }
    end
  end
end
```

Register the route in `config/routes.cr`:

```crystal
get "/events/live", to: "events#live"
```

Connect to it at the bottom of `PostsView#index` (`app/views/posts_view.cr`). The listener updates the live counter and triggers an HTMX refresh of `#posts-list` whenever another user creates, edits, or deletes a post—while safely skipping refreshes if the current user is actively searching or editing inline:

```crystal
    div("Connecting...", id: "live-stats")
    script do
      raw <<-JS
      let lastState = null;
      const es = new EventSource("/events/live");
      es.addEventListener("posts_changed", (e) => {
        const [count] = e.data.split("|");
        document.getElementById("live-stats").textContent = "Total posts published: " + count;

        const searchInput = document.querySelector('input[name="q"]');
        const isSearching = searchInput && searchInput.value.trim() !== "";
        const isEditing = document.querySelector('#posts-list form') !== null;

        if (lastState !== null && lastState !== e.data && !isSearching && !isEditing) {
          htmx.ajax("GET", "/posts", { target: "#posts-list", select: "#posts-list", swap: "outerHTML" });
        }
        lastState = e.data;
      });
      JS
    end
```

### 9.2. Health Checks (`/q/health/live` & `/q/health/ready`)
Calm exposes Kubernetes and container-ready JSON health endpoints out of the box:

* `GET /q/health/live` — Verifies that the HTTP server process is alive (`200 OK`).
* `GET /q/health/ready` — Verifies PostgreSQL connectivity (`SELECT 1`) and inspects the background job queue (`pending`, `running`, `failed`). Returns `503 Service Unavailable` if any dependency is down:

```json
{
  "status": "UP",
  "checks": [
    {"name": "database", "status": "UP", "data": {"latency_ms": "0.42"}},
    {"name": "background_jobs", "status": "UP", "data": {"pending": "0", "running": "0", "failed": "0"}}
  ]
}
```

You can also register custom readiness checks anywhere in your application:

```crystal
Calm::Health.add_readiness_check("external_api") do
  {status: "UP", data: {"region" => "eu-central-1"}}
end
```

### 9.3. Prometheus & Grafana Metrics (`/q/metrics`)
The `/q/metrics` endpoint exposes application, runtime, and background job metrics in standard Prometheus text format:

* `calm_uptime_seconds` — Server uptime in seconds.
* `calm_http_requests_total` & `calm_http_requests_5xx_total` — Request and error counters.
* `calm_http_request_duration_ms_sum` — Cumulative request duration for latency graphs.
* `calm_memory_heap_bytes` — Current Crystal GC heap memory usage.
* `calm_jobs_pending`, `calm_jobs_running`, `calm_jobs_failed` — Live background job queue gauges.

#### Quick Prometheus & Grafana Setup
Create a `prometheus.yml` file to scrape your Calm server every 5 seconds:

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "calm_app"
    metrics_path: "/q/metrics"
    static_configs:
      - targets: ["host.docker.internal:3000"]
```

Spin up Prometheus and Grafana locally with Docker Compose:

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    depends_on:
      - prometheus
```

Once started, open Grafana at `http://localhost:3001` (user: `admin`, password: `admin`), add `http://prometheus:9090` as a **Prometheus** data source, and plot metrics like `rate(calm_http_requests_total[1m])` or `calm_jobs_pending`.

### 9.4. Static Assets, Request Tracing & Graceful Shutdown
* **Static Files (`public/`):** Any file placed inside `public/` (such as `public/favicon.ico`) is served automatically before hitting the router.
* **Request Tracing:** Every HTTP request receives a unique `X-Request-Id` header and logs its response time in milliseconds.
* **Graceful Shutdown:** On `SIGINT` or `SIGTERM`, Calm stops accepting new connections, finishes in-flight requests, and cleanly closes the PostgreSQL connection pool before exiting.

---

## Chapter 10: Background Jobs, Monitoring & Automated Testing

In the final chapter, we run asynchronous background workers backed by PostgreSQL, monitor and manage failed jobs via CLI and a built-in HTMX dashboard, roll back migrations, and write automated request tests.

### 10.1. Creating & Running Background Jobs (`Calm::Job`)
Instead of introducing Redis, `Calm::Job` persists jobs in a `calm_jobs` PostgreSQL table and processes them safely across worker processes using `FOR UPDATE SKIP LOCKED`.

Generate a background job:

```bash
./bin/calm g job welcome_email
```

Edit `app/jobs/welcome_email_job.cr`:

```crystal
class WelcomeEmailJob < Calm::Job
  include JSON::Serializable

  def initialize(@email : String)
  end

  def perform
    Log.info { "Sending welcome email to #{@email}..." }
  end
end
```

Enqueue the job from `RegistrationsController#create` without slowing down the HTTP response:

```crystal
if user.save && (id = user.id)
  WelcomeEmailJob.new(email).enqueue
  sign_in(id)
  redirect_to "/posts", notice: "Welcome! Your account has been created."
end
```

Start the dedicated worker process in a separate terminal (or container):

```bash
./bin/calm jobs:work
```

Failed jobs are automatically retried up to 3 times with exponential backoff before being marked as `failed` along with their error message.

### 10.2. Monitoring, Retrying & Clearing Jobs
Inspect queue counts and recent error messages directly from your terminal:

```bash
./bin/calm jobs:status
./bin/calm jobs:retry
./bin/calm jobs:clear
```

You can also mount the built-in live HTMX dashboard in `config/routes.cr` to view, retry, or delete failed jobs in your browser:

```crystal
get    "/admin/jobs",           to: "calm::jobs#index"
post   "/admin/jobs/retry",     to: "calm::jobs#retry_all"
post   "/admin/jobs/:id/retry", to: "calm::jobs#retry_one"
delete "/admin/jobs",           to: "calm::jobs#delete_all"
delete "/admin/jobs/:id",       to: "calm::jobs#delete_one"
```

### 10.3. Rolling Back Migrations & Chainable Queries
Undo the most recent database migration at any time:

```bash
./bin/calm db:rollback
```

Build custom filtered and sorted SQL queries using `Model.query`:

```crystal
recent_posts = Post.query
  .where({"user_id" => 1})
  .order(:created_at, :desc)
  .limit(5)
  .to_a
```

### 10.4. Automated Request Testing (`crystal spec`)
`Calm::SpecHelper` routes simulated HTTP requests directly through your router, policies, controllers, and views without binding a TCP port:

```crystal
require "./spec_helper"

describe "Posts" do
  include Calm::SpecHelper

  it "renders the posts index page" do
    res = request("GET", "/posts")
    res.status_code.should eq(200)
    res.body.should contain("Posts")
  end

  it "returns 404 for a non-existent post" do
    res = request("GET", "/posts/999999")
    res.status_code.should eq(404)
  end
end
```

Run the test suite:

```bash
crystal spec
```

---

## Chapter 11: Docker Deployment (Development vs. Production)

Calm separates local development from production deployment using two generated Docker Compose configurations:
* **`docker-compose.dev.yml`:** Runs only PostgreSQL in Docker while you develop and compile natively on your host machine for instant feedback.
* **`Dockerfile` & `docker-compose.yml`:** Builds a multi-stage Alpine production image (~15 MB) and runs PostgreSQL, the web server, and the background job worker together.

### 11.1. Multi-Stage `Dockerfile`
When building for production, ensure your `shard.yml` references `calm` via Git (e.g., `github: yourusername/calm`) rather than a local relative path (`../calm`).

```dockerfile
FROM crystallang/crystal:1.15.1-alpine AS builder

WORKDIR /app
COPY shard.yml shard.lock* ./
RUN shards install --production

COPY . .
RUN crystal build main.cr -o /app/server --release --no-debug

FROM alpine:3.21

RUN apk add --no-cache \
    libpq \
    openssl \
    pcre2 \
    gc \
    libevent \
    tzdata \
    curl

WORKDIR /app
COPY --from=builder /app/server /app/server
COPY --from=builder /app/public ./public

EXPOSE 3000

CMD ["/app/server"]
```

### 11.2. Running the Full Production Stack
Build and start the database, web server, and background job worker in detached mode:

```bash
docker compose up -d --build
```

Run database migrations inside the running web container:

```bash
docker compose exec web /app/server db:migrate
```

Both `db` (via `pg_isready`) and `web` (via `GET /q/health/live`) include built-in Docker healthchecks, while `worker` runs `/app/server jobs:work` using the exact same compiled binary.

---

## Chapter 12: Caching Expensive Queries & Fragments

While Crystal and PostgreSQL serve typical requests in 1–3 milliseconds, complex aggregations, external API calls, or high-traffic widgets can benefit from caching. Calm provides a built-in, zero-dependency, thread-safe in-memory cache (`Calm::Cache`) with time-to-live (TTL) expiration.

### 12.1. How `Calm::Cache.fetch` Works
`Calm::Cache.fetch` checks if a valid, unexpired entry exists in memory for the given key:
* **Cache Hit:** Returns the stored string immediately in microseconds without executing the block or touching PostgreSQL.
* **Cache Miss (or Expired):** Runs the `do ... end` block (`yield`), stores the fresh result in memory for `expires_in`, and returns it.

```crystal
stats_json = Calm::Cache.fetch("dashboard_stats", expires_in: 60.seconds) do
  {
    posts: Post.count,
    comments: Comment.count,
    users: User.count
  }.to_json
end
```

### 12.2. Fragment Caching in Views
You can cache rendered HTML fragments directly inside any view to skip both database queries and HTML construction:

```crystal
class PostsView < Calm::View
  def sidebar_stats
    html = Calm::Cache.fetch("blog_sidebar_stats", expires_in: 5.minutes) do
      "Published posts: #{Post.count} • Comments: #{Comment.count}"
    end

    aside do
      small(html)
    end
  end
end
```

### 12.3. Cache Invalidation (`delete` & `clear`)
When underlying data changes, invalidate the cached key so the next request rebuilds fresh data immediately instead of waiting for the TTL to expire:

```crystal
class PostsController < ApplicationController
  def create
    post = Post.new(
      user_id: current_user_id,
      title: params.string("title"),
      body: params.string("body")
    )
    if post.save
      Calm::Cache.delete("blog_sidebar_stats")
      fragment(PostsView) { |v| v.item_row(post) }
    else
      render_html("All fields are required!", 422)
    end
  end
end
```

To wipe all cached keys at once (for example, after a bulk import or administrative update):

```crystal
Calm::Cache.clear
```

> **Note:** `Calm::Cache` is stored in the web process's RAM, making it ideal for single-instance deployments with zero external dependencies. If you horizontally scale across multiple web containers behind a load balancer, replace it with a shared store such as Redis or Valkey.
