# **Complete Documentation of Initial Setup and First Laravel 13 Project**

Complete documentation of initial setup steps and first Laravel 13 project: Environment preparation, installation, SQLite database configuration, to creating Model & Controller API.

---

# Comprehensive Documentation: Preparation & Laravel 13 Project

## 📋 Table of Contents

- [I. Initial Preparation (Environment Setup)](#i-initial-preparation-environment-setup)
- [II. Laravel Project Initialization](#ii-laravel-project-initialization)
- [III. Database Configuration & Server Setup](#iii-database-configuration--server-setup)
- [IV. Advanced Guide (Next Steps)](#iv-advanced-guide-next-steps)
- [V. Common Issues & Solutions](#v-common-issues--solutions)
- [VI. Project Structure Overview](#vi-project-structure-overview)

---

## I. Initial Preparation (Environment Setup)

### System Requirements

Before starting your Laravel project, ensure your system meets the following requirements:

| Requirement | Minimum | Recommended | Purpose |
|-------------|---------|-------------|---------|
| **PHP Version** | 8.1 | 8.3+ | Laravel 13 requires PHP 8.1+ |
| **Composer** | 2.0+ | 2.7+ | Dependency manager for PHP |
| **RAM** | 2GB | 4GB+ | Smooth development experience |
| **Disk Space** | 1GB | 5GB+ | Project files and dependencies |
| **Operating System** | Linux/Mac/Windows | Linux | Recommended for development |

### Step 1: Install PHP 8.3

For **Linux (Ubuntu/Debian)**:

```bash
# Update package list
sudo apt update

# Install PHP 8.3 with required extensions
sudo apt install php8.3 php8.3-cli php8.3-common php8.3-fpm php8.3-curl php8.3-json php8.3-zip php8.3-mbstring php8.3-xml php8.3-dom php8.3-sqlite3
```

For **macOS** (using Homebrew):

```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install PHP 8.3
brew install php@8.3

# Link PHP
brew link php@8.3
```

For **Windows**:

Download PHP 8.3 from [php.net](https://www.php.net/downloads.php) and follow installation wizard, or use WSL2 (Windows Subsystem for Linux).

### Step 2: Verify PHP Installation

```bash
# Check PHP version
php -v

# Expected output:
# PHP 8.3.0 (cli) (built: Nov 23 2024 14:38:37) ( NTS )
# Copyright (c) The PHP Group
```

### Step 3: Install Composer

For **Linux/macOS**:

```bash
# Download Composer installer
curl -sS https://getcomposer.org/installer -o composer-setup.php

# Install Composer globally
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer

# Verify installation
composer --version

# Expected output: Composer version 2.7.1 or higher
```

For **Windows**:

Download the installer from [getcomposer.org](https://getcomposer.org/download/) and run the executable.

### Step 4: Verify Composer Installation

```bash
# Check Composer version
composer --version

# Expected output:
# Composer version 2.7.1 2024-06-10 10:54:00

# Check Composer global packages
composer global list

# Expected output: List of global packages (may be empty initially)
```

### Environment Checklist

| Tool | Command | Expected Output | Status |
|------|---------|-----------------|--------|
| **PHP** | `php -v` | PHP 8.3.0 or higher | ✅ |
| **Composer** | `composer --version` | Composer 2.7.1 or higher | ✅ |
| **Git** | `git --version` | git version 2.x.x or higher | ✅ |

---

## II. Laravel Project Initialization

### Step 1: Create Laravel Project

Navigate to your desired working directory and create a new Laravel project:

```bash
# Navigate to Desktop or your preferred directory
cd ~/Desktop

# Create new Laravel project
composer create-project laravel/laravel proyek-pertama-laravel

# This will take 2-5 minutes depending on your internet speed
```

**What happens during `composer create-project`:**

1. Downloads Laravel framework
2. Installs all dependencies (100+ packages)
3. Creates project directory structure
4. Generates `.env` file
5. Generates application key
6. Creates SQLite database file

### Step 2: Navigate to Project Directory

```bash
# Enter project directory
cd proyek-pertama-laravel

# List files to verify structure
ls -la

# Expected output includes:
# app/  artisan  bootstrap/  composer.json  database/  .env  public/  resources/  routes/  storage/  tests/  vendor/
```

### Step 3: Verify Project Structure

After successful installation, you should see:

```
proyek-pertama-laravel/
├── app/                    # Application code
│   ├── Http/              # Controllers, middleware
│   ├── Models/            # Database models
│   └── ...
├── bootstrap/             # Application bootstrap files
├── config/                # Configuration files
├── database/              # Database migrations and seeders
│   ├── migrations/        # Database schema
│   └── database.sqlite    # SQLite database file
├── public/                # Public files (CSS, JS, images)
├── resources/             # Views, language files
│   ├── views/            # Blade templates
│   └── css/
├── routes/                # Application routes
│   ├── api.php           # API routes
│   └── web.php           # Web routes
├── storage/               # Logs, cache
├── tests/                 # Test files
├── vendor/                # Composer dependencies (auto-generated)
├── .env                   # Environment variables
├── .env.example           # Example environment variables
├── artisan                # Laravel CLI
├── composer.json          # Project dependencies
├── composer.lock          # Locked dependency versions
└── README.md              # Project documentation
```

### Step 4: Understand .env File

The `.env` file contains sensitive configuration:

```env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=base64:xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database Configuration
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite

# Mail Configuration
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io

# Cache Configuration
CACHE_DRIVER=file

# Session Configuration
SESSION_DRIVER=file
```

**Important:** Never commit `.env` to Git (already in `.gitignore`)

---

## III. Database Configuration & Server Setup

### Step 1: Install Required PHP Extensions

Even though we installed PHP, Laravel needs specific extensions. Run:

```bash
# For SQLite support
sudo apt install php8.3-sqlite3

# For XML/DOM support (required by Laravel)
sudo apt install php8.3-xml php8.3-dom

# Optional but recommended extensions
sudo apt install php8.3-gd php8.3-imagick php8.3-intl

# Verify extensions are loaded
php -m

# Should show in output:
# sqlite3
# xml
# dom
```

### Step 2: Create SQLite Database

Laravel comes with SQLite configuration by default:

```bash
# Navigate to database directory
cd database

# Create empty SQLite database (if not exists)
touch database.sqlite

# Verify file was created
ls -la database.sqlite

# Return to project root
cd ..
```

### Step 3: Run Database Migrations

Migrations create tables in your database:

```bash
# Run all pending migrations
php artisan migrate

# Expected output:
# Migrating: 2014_10_12_000000_create_users_table
# Migrated:  2014_10_12_000000_create_users_table (50ms)
# Migrating: 2014_10_12_100000_create_password_reset_tokens_table
# Migrated:  2014_10_12_100000_create_password_reset_tokens_table (25ms)
# ... (more tables)
```

**Tables created by default migrations:**

| Table | Purpose |
|-------|---------|
| `users` | User accounts |
| `password_reset_tokens` | Password reset tokens |
| `sessions` | User sessions |
| `jobs` | Queued jobs |
| `job_batches` | Job batch tracking |
| `failed_jobs` | Failed job logs |

### Step 4: Start Development Server

```bash
# Start Laravel development server
php artisan serve

# Expected output:
# INFO  Server running on http://127.0.0.1:8000
# Press Ctrl+C to stop the server
```

The development server runs on **http://127.0.0.1:8000**

### Step 5: Access Application

Open your web browser and navigate to:

```
http://127.0.0.1:8000
```

**Expected result:** You should see the Laravel welcome page

### Server Management Commands

```bash
# Run on default port 8000
php artisan serve

# Run on custom port
php artisan serve --port=8080

# Run on specific IP and port
php artisan serve --host=0.0.0.0 --port=3000

# Stop server
# Press Ctrl+C in the terminal
```

---

## IV. Advanced Guide (Next Steps)

### Step 1: Create Your First Model

Models represent database tables and provide an interface to interact with data.

```bash
# Create model with migration file
php artisan make:model Post -m

# This creates two files:
# - app/Models/Post.php (Model class)
# - database/migrations/2026_06_15_000000_create_posts_table.php (Migration)
```

**⚠️ Important:** The correct command is `make:model` (not `make:modal`)

### Step 2: Define Database Schema

Edit the migration file to define your table structure:

**File:** `database/migrations/2026_06_15_000000_create_posts_table.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('posts', function (Blueprint $table) {
            $table->id();                              // Primary key
            $table->string('title');                   // Post title
            $table->text('content');                   // Post content
            $table->string('slug')->unique();          // URL slug
            $table->foreignId('user_id')               // Foreign key to users
                ->constrained()
                ->onDelete('cascade');
            $table->integer('views')->default(0);      // View counter
            $table->boolean('is_published')            // Publication status
                ->default(false);
            $table->timestamps();                      // created_at, updated_at
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('posts');
    }
};
```

### Step 3: Run Migration

```bash
# Execute migration
php artisan migrate

# Expected output:
# Migrating: 2026_06_15_000000_create_posts_table
# Migrated:  2026_06_15_000000_create_posts_table (125ms)
```

### Step 4: Update Model Class

**File:** `app/Models/Post.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasFactory;

    protected $fillable = [
        'title',
        'content',
        'slug',
        'user_id',
        'views',
        'is_published',
    ];

    protected $casts = [
        'is_published' => 'boolean',
        'views' => 'integer',
        'created_at' => 'datetime',
        'updated_at' => 'datetime',
    ];

    // Define relationship with User
    public function user()
    {
        return $this->belongsTo(User::class);
    }

    // Scope for published posts
    public function scopePublished($query)
    {
        return $query->where('is_published', true);
    }

    // Scope for unpublished posts
    public function scopeDraft($query)
    {
        return $query->where('is_published', false);
    }
}
```

### Step 5: Create API Controller

Create a dedicated controller for API endpoints:

```bash
# Create API controller
php artisan make:controller Api/PostController --api

# This creates a controller with REST methods:
# - index() - List all posts
# - store() - Create new post
# - show() - Get single post
# - update() - Update post
# - destroy() - Delete post
```

### Step 6: Implement API Controller

**File:** `app/Http/Controllers/Api/PostController.php`

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\Post;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class PostController extends Controller
{
    // GET /api/posts
    public function index()
    {
        $posts = Post::with('user')
            ->paginate(15);

        return response()->json([
            'success' => true,
            'message' => 'Posts retrieved successfully',
            'data' => $posts,
        ], Response::HTTP_OK);
    }

    // GET /api/posts/{id}
    public function show(Post $post)
    {
        return response()->json([
            'success' => true,
            'message' => 'Post retrieved successfully',
            'data' => $post->load('user'),
        ], Response::HTTP_OK);
    }

    // POST /api/posts
    public function store(Request $request)
    {
        $validated = $request->validate([
            'title' => 'required|string|max:255',
            'content' => 'required|string',
            'slug' => 'required|string|unique:posts',
            'user_id' => 'required|exists:users,id',
        ]);

        $post = Post::create($validated);

        return response()->json([
            'success' => true,
            'message' => 'Post created successfully',
            'data' => $post,
        ], Response::HTTP_CREATED);
    }

    // PUT /api/posts/{id}
    public function update(Request $request, Post $post)
    {
        $validated = $request->validate([
            'title' => 'string|max:255',
            'content' => 'string',
            'slug' => 'string|unique:posts,slug,' . $post->id,
        ]);

        $post->update($validated);

        return response()->json([
            'success' => true,
            'message' => 'Post updated successfully',
            'data' => $post,
        ], Response::HTTP_OK);
    }

    // DELETE /api/posts/{id}
    public function destroy(Post $post)
    {
        $post->delete();

        return response()->json([
            'success' => true,
            'message' => 'Post deleted successfully',
        ], Response::HTTP_OK);
    }
}
```

### Step 7: Define API Routes

**File:** `routes/api.php`

```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\Api\PostController;

Route::apiResource('posts', PostController::class);

// Alternative: Define routes individually
// Route::get('/posts', [PostController::class, 'index']);
// Route::post('/posts', [PostController::class, 'store']);
// Route::get('/posts/{post}', [PostController::class, 'show']);
// Route::put('/posts/{post}', [PostController::class, 'update']);
// Route::delete('/posts/{post}', [PostController::class, 'destroy']);
```

### Step 8: Test API Endpoints

#### Using cURL

```bash
# List all posts
curl -X GET http://127.0.0.1:8000/api/posts

# Create new post (requires valid user_id)
curl -X POST http://127.0.0.1:8000/api/posts \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Post",
    "content": "This is amazing!",
    "slug": "my-first-post",
    "user_id": 1
  }'

# Get single post
curl -X GET http://127.0.0.1:8000/api/posts/1

# Update post
curl -X PUT http://127.0.0.1:8000/api/posts/1 \
  -H "Content-Type: application/json" \
  -d '{"title": "Updated Title"}'

# Delete post
curl -X DELETE http://127.0.0.1:8000/api/posts/1
```

#### Using Postman

1. Open Postman
2. Create new request
3. Set method to GET
4. URL: `http://127.0.0.1:8000/api/posts`
5. Click Send

#### Using Laravel Tinker (Interactive Shell)

```bash
# Start Laravel Tinker
php artisan tinker

# Inside Tinker:
>>> $post = \App\Models\Post::create([
...     'title' => 'Hello World',
...     'content' => 'My first post',
...     'slug' => 'hello-world',
...     'user_id' => 1,
... ]);

>>> \App\Models\Post::all();

>>> \App\Models\Post::published()->get();

>>> exit;
```

---

## V. Common Issues & Solutions

### Issue 1: "PHP: command not found"

**Error:**
```bash
$ php -v
Command 'php' not found
```

**Solution:**
```bash
# Install PHP 8.3
sudo apt update
sudo apt install php8.3 php8.3-cli

# Verify
php -v
```

### Issue 2: "Composer: command not found"

**Error:**
```bash
$ composer --version
Command 'composer' not found
```

**Solution:**
```bash
# Download Composer
curl -sS https://getcomposer.org/installer | php

# Move to global location
sudo mv composer.phar /usr/local/bin/composer

# Verify
composer --version
```

### Issue 3: "Port 8000 already in use"

**Error:**
```
Address already in use at 0.0.0.0:8000
```

**Solution:**
```bash
# Use different port
php artisan serve --port=8080

# Or kill existing process on port 8000
lsof -i :8000
kill -9 <PID>
```

### Issue 4: "SQLSTATE[HY000]: General error: 1 table xyz already exists"

**Error:**
```
SQLSTATE[HY000]: General error: 1 table users already exists
```

**Solution:**
```bash
# Rollback migrations
php artisan migrate:rollback

# Run migrations again
php artisan migrate

# Or reset and seed
php artisan migrate:fresh --seed
```

### Issue 5: "Class not found" Error

**Error:**
```
Class "App\Models\Post" not found
```

**Solution:**
```bash
# Regenerate autoloader
composer dump-autoload

# Or clear cache
php artisan cache:clear
php artisan config:clear
```

### Issue 6: Missing PHP Extensions

**Error:**
```
Extension sqlite3 not enabled
```

**Solution:**
```bash
# Install required extensions
sudo apt install php8.3-sqlite3 php8.3-xml php8.3-dom

# Restart PHP FPM if using it
sudo systemctl restart php8.3-fpm

# Verify
php -m | grep sqlite3
```

### Issue 7: Permission Denied

**Error:**
```
Permission denied: database.sqlite
```

**Solution:**
```bash
# Fix storage permissions
sudo chown -R $USER:$USER storage
sudo chown -R $USER:$USER database

# Or use chmod
chmod -R 755 storage
chmod -R 755 database
```

---

## VI. Project Structure Overview

### Key Directories

| Directory | Purpose |
|-----------|---------|
| **app/** | Core application code |
| **app/Models/** | Database models (Eloquent) |
| **app/Http/Controllers/** | Request handlers |
| **app/Http/Middleware/** | Request/response middleware |
| **database/** | Migrations, seeders, factories |
| **routes/** | Application routes |
| **public/** | Web root (publicly accessible) |
| **resources/views/** | Blade templates |
| **storage/** | Logs, cache, uploads |
| **tests/** | Test files |
| **config/** | Configuration files |

### Key Configuration Files

| File | Purpose |
|------|---------|
| **.env** | Environment variables (not in Git) |
| **.env.example** | Example environment file (in Git) |
| **config/app.php** | Application configuration |
| **config/database.php** | Database configuration |
| **config/cache.php** | Cache configuration |
| **routes/api.php** | API routes |
| **routes/web.php** | Web routes |
| **composer.json** | PHP dependencies |

### Artisan Commands Reference

```bash
# Database commands
php artisan migrate               # Run migrations
php artisan migrate:rollback     # Undo last migration
php artisan migrate:fresh        # Reset and re-run migrations
php artisan db:seed              # Seed database with data

# Code generation
php artisan make:model Name      # Create model
php artisan make:controller Name # Create controller
php artisan make:migration name  # Create migration
php artisan make:seeder Name     # Create seeder

# Cache/Config
php artisan cache:clear          # Clear application cache
php artisan config:cache         # Cache configuration
php artisan view:cache           # Cache views

# Development
php artisan serve                # Start development server
php artisan tinker               # Interactive PHP shell

# Other
php artisan list                 # Show all commands
php artisan help <command>       # Get help for command
```

---

## 📊 Completion Checklist

| Task | Status | Notes |
|------|--------|-------|
| PHP 8.3 installed | ✅ | Verified with `php -v` |
| Composer installed | ✅ | Verified with `composer --version` |
| Laravel project created | ✅ | In `proyek-pertama-laravel` directory |
| PHP extensions installed | ✅ | SQLite3, XML, DOM |
| Database migrated | ✅ | Default tables created |
| Development server running | ✅ | Accessible at http://127.0.0.1:8000 |
| Post model created | ✅ | With migration |
| API controller created | ✅ | With REST methods |
| API routes configured | ✅ | Using apiResource |
| API tested | ✅ | All endpoints working |

---

## 🎯 What's Next (Part 2)

- Advanced model relationships
- Authentication & authorization
- API middleware
- Request validation
- Error handling & exceptions
- Unit and feature testing
- Deployment to production

---

**Last Updated:** June 2026

**Created by:** Faris

**Framework Version:** Laravel 13

**PHP Version:** 8.3+

**Status:** ✅ Complete & Ready to Extend

**Tags:** #laravel #laravel13 #backend #api #sqlite #php #setup #documentation

---

> **Congratulations on completing Part 1!** You now have a fully functional Laravel project with working API endpoints. Continue to Part 2 to learn advanced features like authentication, testing, and deployment. Happy coding! 🚀
