# Language-Specific Examples & Patterns

*Practical code examples and patterns for Golang and PHP following best practices from credible sources.*

---

## 📁 Table of Contents

1. [Golang Examples](#-golang-examples)
   - [Project Structure](#project-structure)
   - [Code Patterns](#code-patterns)
   - [Error Handling](#error-handling)
   - [Testing](#testing)
   - [Configuration](#configuration)
   - [HTTP Services](#http-services)
   - [Database Access](#database-access)

2. [PHP Examples](#-php-examples)
   - [Project Structure](#project-structure-1)
   - [Code Patterns](#code-patterns-1)
   - [Error Handling](#error-handling-1)
   - [Testing](#testing-1)
   - [Configuration](#configuration-1)
   - [HTTP Services](#http-services-1)
   - [Database Access](#database-access-1)

---

## 🟢 Golang Examples

*Based on Uber Go Style Guide, Effective Go, and community best practices from GitHub.*

### Project Structure

#### Recommended Go Project Layout
```
myapp/
├── cmd/
│   └── myapp/
│       └── main.go          # Application entry point
├── internal/
│   ├── app/
│   │   ├── handlers/        # HTTP handlers
│   │   ├── middleware/      # HTTP middleware
│   │   ├── models/          # Domain models
│   │   ├── repositories/    # Data access
│   │   └── services/        # Business logic
│   └── pkg/                  # Internal packages
├── pkg/
│   └── public/              # Public packages
├── api/
│   └── openapi.yaml         # OpenAPI/Swagger spec
├── configs/
│   ├── dev.yaml             # Development config
│   ├── prod.yaml            # Production config
│   └── config.go            # Config loading
├── migrations/
│   └── 001_create_users.up.sql
├── scripts/
│   ├── build.sh             # Build script
│   └── deploy.sh            # Deployment script
├── test/
│   └── integration/         # Integration tests
├── go.mod                   # Module definition
├── go.sum                   # Dependency checksums
├── .golangci.yml            # Linter config
├── .air.toml                # Air (live reload) config
├── Dockerfile
├── docker-compose.yaml
└── README.md
```

#### Module Definition (go.mod)
```go
module github.com/yourusername/myapp

go 1.21

require (
	github.com/gin-gonic/gin v1.9.1
	github.com/go-playground/validator/v10 v10.16.0
	github.com/joho/godotenv v1.5.1
	gorm.io/driver/postgres v1.5.4
	gorm.io/gorm v1.25.5
)

require (
	// Indirect dependencies
	github.com/davecgh/go-spew v1.1.1 // indirect
	github.com/jackc/pgx/v5 v5.5.0 // indirect
)
```

### Code Patterns

#### Struct Design

**Good: Proper Receiver and Field Tags**
```go
package models

// User represents a user in the system.
type User struct {
	ID        uint      `json:"id" gorm:"primaryKey"`
	Email     string    `json:"email" gorm:"unique;not null"`
	Password  string    `json:"-" gorm:"not null"` // Never expose password
	Name      string    `json:"name" gorm:"size:100"`
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
}

// TableName sets the table name for User.
func (User) TableName() string {
	return "users"
}
```

**Bad: Avoid Embedding Types in Public Structs**
```go
// ❌ Avoid - embeds sync.Mutex in public struct
type BadCache struct {
	sync.Mutex
	data map[string]string
}

// ✅ Better - use pointer receiver with unexported mutex
type GoodCache struct {
	mu   sync.Mutex
	data map[string]string
}

func (c *GoodCache) Get(key string) (string, bool) {
	c.mu.Lock()
	defer c.mu.Unlock()
	val, ok := c.data[key]
	return val, ok
}
```

#### Interface Design

**Good: Small, Focused Interfaces**
```go
package repositories

// UserRepository defines the interface for user data access.
type UserRepository interface {
	Create(user *models.User) error
	FindByID(id uint) (*models.User, error)
	FindByEmail(email string) (*models.User, error)
	Update(user *models.User) error
	Delete(id uint) error
}

// PostgreSQLUserRepository implements UserRepository for PostgreSQL.
type PostgreSQLUserRepository struct {
	db *gorm.DB
}

// Verify interface compliance at compile time
var _ UserRepository = (*PostgreSQLUserRepository)(nil)
```

**Bad: Large, God Interfaces**
```go
// ❌ Avoid - too many responsibilities
type GodRepository interface {
	// User methods
	CreateUser(user *User) error
	FindUser(id uint) (*User, error)
	
	// Product methods
	CreateProduct(product *Product) error
	FindProduct(id uint) (*Product, error)
	
	// Order methods
	CreateOrder(order *Order) error
	FindOrder(id uint) (*Order, error)
	
	// ... and more
}
```

#### Channel Usage

**Good: Channel Size is One or None**
```go
// ✅ Good - unbuffered channel (size none)
func worker(tasks <-chan Task) {
	for task := range tasks {
		process(task)
	}
}

// ✅ Good - buffered channel of size 1
func asyncProcess(task Task) <-chan Result {
	result := make(chan Result, 1)
	go func() {
		result <- process(task)
		close(result)
	}()
	return result
}

// ❌ Avoid - large buffered channels
func badBuffer() {
	ch := make(chan int, 1000) // Too large!
	// ...
}
```

#### Error Handling

**Good: Error Wrapping and Types**
```go
package errors

// Custom error types
var (
	ErrNotFound    = errors.New("not found")
	ErrInvalidInput = errors.New("invalid input")
	ErrConflict     = errors.New("conflict")
)

// IsNotFound checks if error is ErrNotFound
func IsNotFound(err error) bool {
	return errors.Is(err, ErrNotFound)
}

// In service layer
func (s *UserService) GetUser(id uint) (*models.User, error) {
	user, err := s.repo.FindByID(id)
	if err != nil {
		if errors.Is(err, gorm.ErrRecordNotFound) {
			return nil, fmt.Errorf("user not found: %w", ErrNotFound)
		}
		return nil, fmt.Errorf("finding user: %w", err)
	}
	return user, nil
}

// In HTTP handler
func (h *UserHandler) GetUser(c *gin.Context) {
	id, err := strconv.ParseUint(c.Param("id"), 10, 32)
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "invalid user ID"})
		return
	}
	
	user, err := h.service.GetUser(uint(id))
	if err != nil {
		if errors.Is(err, ErrNotFound) {
			c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
			return
		}
		h.log.Errorf("getting user: %v", err)
		c.JSON(http.StatusInternalServerError, gin.H{"error": "internal server error"})
		return
	}
	
	c.JSON(http.StatusOK, user)
}
```

**Bad: Error Handling Anti-Patterns**
```go
// ❌ Don't panic for expected errors
func badPanic(userID string) {
	user, err := findUser(userID)
	if err != nil {
		panic(err) // Never do this!
	}
	// ...
}

// ❌ Don't log and return (logs twice)
func badLogAndReturn(err error) error {
	log.Error("error occurred", err) // Logged here
	return err                     // And caller will log again
}

// ❌ Don't ignore errors
func badIgnore() {
	_ = doSomething() // Error ignored!
}
```

### Testing

#### Table-Driven Tests
```go
package services

func TestUserService_CreateUser(t *testing.T) {
	tests := []struct {
		name     string
		user     *models.User
		mockFn   func(*mocks.UserRepository)
		wantErr  bool
		wantUser *models.User
	}{
		{
			name: "success",
			user: &models.User{
				Email:    "test@example.com",
				Name:     "Test User",
				Password: "password123",
			},
			mockFn: func(mr *mocks.UserRepository) {
				mr.EXPECT().Create(gomock.Any()).Return(nil)
			},
			wantErr:  false,
			wantUser: &models.User{
				Email:    "test@example.com",
				Name:     "Test User",
				Password: "hashed_password", // Assuming hashing in service
			},
		},
		{
			name: "repository error",
			user: &models.User{
				Email:    "test@example.com",
				Name:     "Test User",
				Password: "password123",
			},
			mockFn: func(mr *mocks.UserRepository) {
				mr.EXPECT().Create(gomock.Any()).Return(errors.New("db error"))
			},
			wantErr: true,
		},
		{
			name: "invalid email",
			user: &models.User{
				Email:    "invalid-email",
				Name:     "Test User",
				Password: "password123",
			},
			mockFn:   func(mr *mocks.UserRepository) {},
			wantErr:  true,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			ctrl := gomock.NewController(t)
			defer ctrl.Finish()

			repo := mocks.NewMockUserRepository(ctrl)
			if tt.mockFn != nil {
				tt.mockFn(repo)
			}

			service := NewUserService(repo)
			user, err := service.CreateUser(tt.user)

			if tt.wantErr {
				require.Error(t, err)
				return
			}
			
			require.NoError(t, err)
			if tt.wantUser != nil {
				assert.Equal(t, tt.wantUser.Email, user.Email)
				assert.Equal(t, tt.wantUser.Name, user.Name)
				// Don't compare passwords directly (hashed)
			}
		})
	}
}
```

#### HTTP Handler Tests
```go
package handlers

func TestUserHandler_GetUser(t *testing.T) {
	ctrl := gomock.NewController(t)
	defer ctrl.Finish()

	// Setup mocks
	mockService := mocks.NewMockUserService(ctrl)
	handler := NewUserHandler(mockService)

	// Setup router
	router := gin.New()
	router.GET("/users/:id", handler.GetUser)

	// Test cases
	tests := []struct {
		name       string
		id         string
		mockFn     func()
		wantStatus int
		wantBody   string
	}{
		{
			name:       "success",
			id:         "1",
			mockFn:     func() {
				mockService.EXPECT().GetUser(uint(1)).Return(
					&models.User{ID: 1, Email: "test@example.com"}, nil,
				)
			},
			wantStatus: http.StatusOK,
			wantBody:   `{"id":1,"email":"test@example.com"}`,
		},
		{
			name:       "not found",
			id:         "999",
			mockFn:     func() {
				mockService.EXPECT().GetUser(uint(999)).Return(nil, ErrNotFound)
			},
			wantStatus: http.StatusNotFound,
			wantBody:   `{"error":"user not found"}`,
		},
		{
			name:       "invalid id",
			id:         "abc",
			mockFn:     func() {},
			wantStatus: http.StatusBadRequest,
			wantBody:   `{"error":"invalid user ID"}`,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			if tt.mockFn != nil {
				tt.mockFn()
			}

			req := httptest.NewRequest("GET", "/users/"+tt.id, nil)
			w := httptest.NewRecorder()

			router.ServeHTTP(w, req)

			assert.Equal(t, tt.wantStatus, w.Code)
			assert.JSONEq(t, tt.wantBody, w.Body.String())
		})
	}
}
```

### Configuration

#### Using Viper
```go
package configs

import (
	"fmt"
	"strings"

	"github.com/spf13/viper"
)

// Config holds application configuration
type Config struct {
	App struct {
		Name    string `mapstructure:"name"`
		Env     string `mapstructure:"env"`
		Debug   bool   `mapstructure:"debug"`
		Port    int    `mapstructure:"port"`
	}
	DB struct {
		Driver   string `mapstructure:"driver"`
		Host     string `mapstructure:"host"`
		Port     int    `mapstructure:"port"`
		Database string `mapstructure:"database"`
		Username string `mapstructure:"username"`
		Password string `mapstructure:"password"`
		SSLMode  string `mapstructure:"sslmode"`
	}
	JWT struct {
		SecretKey string `mapstructure:"secret_key"`
		ExpiresIn int    `mapstructure:"expires_in"`
	}
}

// LoadConfig loads configuration from file and environment
func LoadConfig(path string) (*Config, error) {
	viper.SetConfigName("config")
	viper.SetConfigType("yaml")
	viper.AddConfigPath(path)
	viper.AddConfigPath(fmt.Sprintf("%s/configs", path))
	
	// Read environment variables
	viper.AutomaticEnv()
	viper.SetEnvKeyReplacer(strings.NewReplacer(".", "_"))
	
	// Default values
	viper.SetDefault("app.name", "myapp")
	viper.SetDefault("app.env", "development")
	viper.SetDefault("app.port", 8080)
	viper.SetDefault("db.sslmode", "disable")
	
	// Read config file
	if err := viper.ReadInConfig(); err != nil {
		if _, ok := err.(viper.ConfigFileNotFoundError); !ok {
			return nil, fmt.Errorf("reading config: %w", err)
		}
	}
	
	var config Config
	if err := viper.Unmarshal(&config); err != nil {
		return nil, fmt.Errorf("unmarshaling config: %w", err)
	}
	
	return &config, nil
}
```

#### Configuration File (configs/dev.yaml)
```yaml
app:
  name: myapp
  env: development
  debug: true
  port: 8080

db:
  driver: postgres
  host: localhost
  port: 5432
  database: myapp_dev
  username: postgres
  password: postgres
  sslmode: disable

jwt:
  secret_key: dev-secret-key-change-in-production
  expires_in: 86400  # 24 hours
```

### HTTP Services

#### Gin HTTP Server
```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-contrib/cors"
	"github.com/gin-gonic/gin"
	"github.com/yourusername/myapp/configs"
	"github.com/yourusername/myapp/internal/app/handlers"
	"github.com/yourusername/myapp/internal/app/middleware"
)

func main() {
	// Load configuration
	config, err := configs.LoadConfig(".")
	if err != nil {
		log.Fatalf("loading config: %v", err)
	}

	// Set Gin mode
	if !config.App.Debug {
		gin.SetMode(gin.ReleaseMode)
	}

	// Create router
	router := gin.New()

	// Global middleware
	router.Use(
		gin.Recovery(),
		gin.Logger(),
		cors.New(cors.Config{
			AllowOrigins:     []string{"http://localhost:3000", "https://example.com"},
			AllowMethods:     []string{"GET", "POST", "PUT", "PATCH", "DELETE", "HEAD", "OPTIONS"},
			AllowHeaders:     []string{"Origin", "Content-Length", "Content-Type", "Authorization"},
			ExposeHeaders:    []string{"Content-Length"},
			AllowCredentials: true,
			MaxAge:           12 * time.Hour,
		}),
		middleware.ErrorHandler(),
		middleware.RequestID(),
		middleware.Logger(config.App.Debug),
	)

	// API routes
	api := router.Group("/api/v1")
	{
		api.GET("/health", handlers.HealthCheck)
		
		// User routes
		users := api.Group("/users")
		{
			users.GET("", handlers.ListUsers)
			users.POST("", handlers.CreateUser)
			users.GET("/:id", handlers.GetUser)
			users.PUT("/:id", handlers.UpdateUser)
			users.DELETE("/:id", handlers.DeleteUser)
		}
		
		// Auth routes
		auth := api.Group("/auth")
		{
			auth.POST("/login", handlers.Login)
			auth.POST("/register", handlers.Register)
			auth.GET("/refresh", handlers.RefreshToken)
		}
	}

	// Protected routes
	protected := api.Group("/")
	protected.Use(middleware.Auth(config.JWT.SecretKey))
	{
		// Add protected routes here
	}

	// Create HTTP server
	server := &http.Server{
		Addr:           fmt.Sprintf(":%d", config.App.Port),
		Handler:        router,
		ReadTimeout:    5 * time.Second,
		WriteTimeout:   10 * time.Second,
		MaxHeaderBytes: 1 << 20, // 1 MB
	}

	// Start server
	log.Printf("Server starting on port %d", config.App.Port)
	if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
		log.Fatalf("server error: %v", err)
	}
}
```

#### Middleware Examples
```go
package middleware

import (
	"log"
	"net/http"
	"runtime/debug"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
)

// ErrorHandler handles errors consistently
func ErrorHandler() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Next()
		
		// Check if there were any errors
		if len(c.Errors) > 0 {
			err := c.Errors.Last().Err
			log.Printf("Error: %v", err)
			
			// Handle different error types
			c.JSON(http.StatusInternalServerError, gin.H{
				"error":   "Internal Server Error",
				"message": err.Error(),
			})
			c.Abort()
			return
		}
	}
}

// RequestID adds a unique request ID to each request
func RequestID() gin.HandlerFunc {
	return func(c *gin.Context) {
		requestID := c.GetHeader("X-Request-ID")
		if requestID == "" {
			requestID = uuid.New().String()
		}
		c.Set("request_id", requestID)
		c.Header("X-Request-ID", requestID)
		c.Next()
	}
}

// Logger logs request information
func Logger(debug bool) gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		path := c.Request.URL.Path
		method := c.Request.Method
		
		c.Next()
		
		latency := time.Since(start)
		status := c.Writer.Status()
		
		if debug {
			log.Printf("Request: method=%s path=%s status=%d latency=%s",
				method, path, status, latency)
		}
		
		// In production, you might send this to a logging service
	}
}

// Auth validates JWT tokens
func Auth(secretKey string) gin.HandlerFunc {
	return func(c *gin.Context) {
		// Get token from header
		tokenString := c.GetHeader("Authorization")
		if tokenString == "" {
			c.JSON(http.StatusUnauthorized, gin.H{"error": "Authorization header missing"})
			c.Abort()
			return
		}
		
		// Validate token (simplified)
		// In production, use a proper JWT library
		if tokenString != "Bearer valid-token" {
			c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid token"})
			c.Abort()
			return
		}
		
		c.Next()
	}
}

// Recovery recovers from panics
func Recovery() gin.HandlerFunc {
	return func(c *gin.Context) {
		defer func() {
			if r := recover(); r != nil {
				debug.PrintStack()
				c.JSON(http.StatusInternalServerError, gin.H{
					"error":   "Internal Server Error",
					"message": fmt.Sprintf("%v", r),
				})
				c.Abort()
			}
		}()
		c.Next()
	}
}
```

### Database Access

#### GORM with PostgreSQL
```go
package database

import (
	"fmt"
	"log"
	"time"

	"github.com/yourusername/myapp/configs"
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
	"gorm.io/gorm/logger"
)

// DB holds the database connection
var DB *gorm.DB

// Connect establishes database connection
func Connect(config *configs.Config) (*gorm.DB, error) {
	dsn := fmt.Sprintf(
		"host=%s port=%d dbname=%s user=%s password=%s sslmode=%s",
		config.DB.Host,
		config.DB.Port,
		config.DB.Database,
		config.DB.Username,
		config.DB.Password,
		config.DB.SSLMode,
	)

	// Configure logger
	newLogger := logger.New(
		log.New(os.Stdout, "\r\n", log.LstdFlags),
		logger.Config{
			SlowThreshold:             time.Second,
			LogLevel:                  logger.Info,
			IgnoreRecordNotFoundError: true,
			ParameterizedQueries:      true,
			Colorful:                  true,
		},
	)

	// Open connection
	db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{
		Logger: newLogger,
	})
	if err != nil {
		return nil, fmt.Errorf("connecting to database: %w", err)
	}

	// Configure connection pool
	sqlDB, err := db.DB()
	if err != nil {
		return nil, fmt.Errorf("getting sql.DB: %w", err)
	}

	sqlDB.SetMaxIdleConns(10)
	sqlDB.SetMaxOpenConns(100)
	sqlDB.SetConnMaxLifetime(time.Hour)
	sqlDB.SetConnMaxIdleTime(30 * time.Minute)

	// Enable auto-migration (in development)
	if config.App.Env == "development" {
		if err := db.AutoMigrate(
			&models.User{},
			&models.Product{},
			&models.Order{},
		); err != nil {
			return nil, fmt.Errorf("auto-migrating: %w", err)
		}
	}

	return db, nil
}

// Repository Implementation
package repositories

import (
	"github.com/yourusername/myapp/internal/app/models"
	"gorm.io/gorm"
)

type PostgreSQLUserRepository struct {
	db *gorm.DB
}

func NewPostgreSQLUserRepository(db *gorm.DB) *PostgreSQLUserRepository {
	return &PostgreSQLUserRepository{db: db}
}

func (r *PostgreSQLUserRepository) Create(user *models.User) error {
	return r.db.Create(user).Error
}

func (r *PostgreSQLUserRepository) FindByID(id uint) (*models.User, error) {
	var user models.User
	if err := r.db.First(&user, id).Error; err != nil {
		if err == gorm.ErrRecordNotFound {
			return nil, ErrNotFound
		}
		return nil, err
	}
	return &user, nil
}

func (r *PostgreSQLUserRepository) FindByEmail(email string) (*models.User, error) {
	var user models.User
	if err := r.db.Where("email = ?", email).First(&user).Error; err != nil {
		if err == gorm.ErrRecordNotFound {
			return nil, ErrNotFound
		}
		return nil, err
	}
	return &user, nil
}

func (r *PostgreSQLUserRepository) Update(user *models.User) error {
	return r.db.Save(user).Error
}

func (r *PostgreSQLUserRepository) Delete(id uint) error {
	return r.db.Delete(&models.User{}, id).Error
}
```

---

## 🟣 PHP Examples

*Based on PSR-12, PHP-FIG standards, and modern PHP best practices from GitHub.*

### Project Structure

#### Recommended PHP Project Layout
```
myapp/
├── src/
│   ├── Domain/
│   │   ├── Entity/
│   │   │   └── User.php
│   │   ├── Repository/
│   │   │   └── UserRepositoryInterface.php
│   │   └── Service/
│   │       └── UserService.php
│   ├── Infrastructure/
│   │   ├── Controller/
│   │   │   └── UserController.php
│   │   ├── Middleware/
│   │   │   └── AuthMiddleware.php
│   │   ├── Provider/
│   │   │   └── AppServiceProvider.php
│   │   └── Repository/
│   │       └── DoctrineUserRepository.php
│   └── Application/
│       ├── Command/
│       │   └── CreateUserCommand.php
│       ├── Query/
│       │   └── GetUserQuery.php
│       └── DTO/
│           └── UserDTO.php
├── config/
│   ├── packages/
│   │   └── doctrine.yaml
│   ├── routes.yaml
│   └── services.yaml
├── public/
│   └── index.php
├── migrations/
│   └── Version20240101000000.php
├── tests/
│   ├── Unit/
│   │   └── Domain/
│   ├── Integration/
│   └── Functional/
├── templates/
│   └── base.html.twig
├── var/
│   ├── cache/
│   ├── log/
│   └── sessions/
├── vendor/
├── .env
├── .php-cs-fixer.dist.php
├── composer.json
├── phpstan.neon
├── Dockerfile
└── docker-compose.yaml
```

#### Composer.json
```json
{
    "name": "yourusername/myapp",
    "description": "My Application",
    "type": "project",
    "license": "MIT",
    "require": {
        "php": "^8.2",
        "ext-pdo_pgsql": "*",
        "ext-redis": "*",
        "ext-json": "*",
        "ext-mbstring": "*",
        "symfony/symfony": "^6.4",
        "doctrine/doctrine-bundle": "^2.10",
        "doctrine/orm": "^2.16",
        "symfony/maker-bundle": "^1.50",
        "symfony/security-bundle": "^6.4",
        "symfony/validator": "^6.4",
        "symfony/serializer": "^6.4",
        "lexik/jwt-authentication-bundle": "^2.15",
        "gesdinet/jwt-refresh-token-bundle": "^1.0"
    },
    "require-dev": {
        "symfony/debug-bundle": "^6.4",
        "symfony/stopwatch": "^6.4",
        "symfony/web-profiler-bundle": "^6.4",
        "phpunit/phpunit": "^10.5",
        "phpstan/phpstan": "^1.10",
        "phpstan/phpstan-symfony": "^1.3",
        "phpstan/phpstan-doctrine": "^1.3",
        "squizlabs/php_codesniffer": "^3.7",
        "phpmd/phpmd": "^2.13",
        "friendsofphp/php-cs-fixer": "^3.48",
        "symfony/test-pack": "^1.1"
    },
    "autoload": {
        "psr-4": {
            "App\\": "src/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "App\\Tests\\": "tests/"
        }
    },
    "scripts": {
        "test": "phpunit",
        "analyse": "phpstan analyse src --level=5",
        "cs-fix": "php-cs-fixer fix --allow-risky=yes",
        "cs-check": "php-cs-fixer fix --dry-run --diff --allow-risky=yes",
        "mess-detector": "phpmd src text phpmd.xml"
    },
    "config": {
        "optimize-autoloader": true,
        "sort-packages": true,
        "allow-plugins": {
            "pestphp/pest-plugin": false
        }
    },
    "minimum-stability": "stable"
}
```

### Code Patterns

#### Entity Design (Doctrine)
```php
<?php
// src/Domain/Entity/User.php

declare(strict_types=1);

namespace App\Domain\Entity;

use App\Domain\Repository\UserRepositoryInterface;
use Doctrine\ORM\Mapping as ORM;
use Symfony\Component\Security\Core\User\PasswordAuthenticatedUserInterface;
use Symfony\Component\Security\Core\User\UserInterface;

#[ORM\Entity(repositoryClass: UserRepositoryInterface::class)]
#[ORM\Table(name: 'users')]
#[ORM\UniqueConstraint(name: 'UNIQ_USER_EMAIL', fields: ['email'])]
class User implements UserInterface, PasswordAuthenticatedUserInterface
{
    #[ORM\Id]
    #[ORM\GeneratedValue]
    #[ORM\Column(type: 'integer')]
    private ?int $id = null;

    #[ORM\Column(type: 'string', length: 180, unique: true)]
    private string $email;

    #[ORM\Column(type: 'json')]
    private array $roles = [];

    #[ORM\Column(type: 'string')]
    private string $password;

    #[ORM\Column(type: 'string', length: 100)]
    private string $firstName;

    #[ORM\Column(type: 'string', length: 100, nullable: true)]
    private ?string $lastName = null;

    #[ORM\Column(type: 'datetime_immutable')]
    private \DateTimeImmutable $createdAt;

    #[ORM\Column(type: 'datetime_immutable', nullable: true)]
    private ?\DateTimeImmutable $updatedAt = null;

    public function __construct()
    {
        $this->createdAt = new \DateTimeImmutable();
    }

    public function getId(): ?int
    {
        return $this->id;
    }

    public function getEmail(): string
    {
        return $this->email;
    }

    public function setEmail(string $email): self
    {
        $this->email = $email;

        return $this;
    }

    public function getUserIdentifier(): string
    {
        return $this->email;
    }

    public function getRoles(): array
    {
        $roles = $this->roles;
        // guarantee every user at least has ROLE_USER
        $roles[] = 'ROLE_USER';

        return array_unique($roles);
    }

    public function setRoles(array $roles): self
    {
        $this->roles = $roles;

        return $this;
    }

    public function getPassword(): string
    {
        return $this->password;
    }

    public function setPassword(string $password): self
    {
        $this->password = $password;

        return $this;
    }

    public function getFirstName(): string
    {
        return $this->firstName;
    }

    public function setFirstName(string $firstName): self
    {
        $this->firstName = $firstName;

        return $this;
    }

    public function getLastName(): ?string
    {
        return $this->lastName;
    }

    public function setLastName(?string $lastName): self
    {
        $this->lastName = $lastName;

        return $this;
    }

    public function getCreatedAt(): \DateTimeImmutable
    {
        return $this->createdAt;
    }

    public function setCreatedAt(\DateTimeImmutable $createdAt): self
    {
        $this->createdAt = $createdAt;

        return $this;
    }

    public function getUpdatedAt(): ?\DateTimeImmutable
    {
        return $this->updatedAt;
    }

    public function setUpdatedAt(?\DateTimeImmutable $updatedAt): self
    {
        $this->updatedAt = $updatedAt;

        return $this;
    }

    public function eraseCredentials(): void
    {
        // If you store any temporary, sensitive data on the user, clear it here
        // $this->plainPassword = null;
    }
}
```

#### Repository Interface
```php
<?php
// src/Domain/Repository/UserRepositoryInterface.php

declare(strict_types=1);

namespace App\Domain\Repository;

use App\Domain\Entity\User;

interface UserRepositoryInterface
{
    /**
     * Find user by ID.
     */
    public function find(int $id): ?User;

    /**
     * Find user by email.
     */
    public function findOneByEmail(string $email): ?User;

    /**
     * Find all users.
     */
    public function findAll(): array;

    /**
     * Save user.
     */
    public function save(User $user): void;

    /**
     * Remove user.
     */
    public function remove(User $user): void;
}
```

#### Service Layer
```php
<?php
// src/Domain/Service/UserService.php

declare(strict_types=1);

namespace App\Domain\Service;

use App\Domain\Entity\User;
use App\Domain\Repository\UserRepositoryInterface;
use Symfony\Component\PasswordHasher\Hasher\PasswordHasherInterface;

final class UserService
{
    public function __construct(
        private UserRepositoryInterface $userRepository,
        private PasswordHasherInterface $passwordHasher,
    ) {
    }

    /**
     * Register a new user.
     */
    public function register(array $data): User
    {
        $user = new User();
        $user->setEmail($data['email']);
        $user->setFirstName($data['first_name']);
        $user->setLastName($data['last_name'] ?? null);
        
        // Hash password
        $hashedPassword = $this->passwordHasher->hash($data['password']);
        $user->setPassword($hashedPassword);
        
        // Set default role
        $user->setRoles(['ROLE_USER']);

        $this->userRepository->save($user);

        return $user;
    }

    /**
     * Update user profile.
     */
    public function updateProfile(User $user, array $data): User
    {
        if (isset($data['first_name'])) {
            $user->setFirstName($data['first_name']);
        }

        if (isset($data['last_name'])) {
            $user->setLastName($data['last_name']);
        }

        if (isset($data['email'])) {
            $user->setEmail($data['email']);
        }

        if (isset($data['current_password']) && isset($data['new_password'])) {
            // Verify current password
            if (!$this->passwordHasher->verify($user->getPassword(), $data['current_password'])) {
                throw new \RuntimeException('Current password is invalid.');
            }

            // Update password
            $hashedPassword = $this->passwordHasher->hash($data['new_password']);
            $user->setPassword($hashedPassword);
        }

        $user->setUpdatedAt(new \DateTimeImmutable());
        $this->userRepository->save($user);

        return $user;
    }

    /**
     * Find user by ID.
     */
    public function getById(int $id): ?User
    {
        return $this->userRepository->find($id);
    }

    /**
     * Find user by email.
     */
    public function getByEmail(string $email): ?User
    {
        return $this->userRepository->findOneByEmail($email);
    }
}
```

### Error Handling

#### Custom Exceptions
```php
<?php
// src/Domain/Exception/UserNotFoundException.php

declare(strict_types=1);

namespace App\Domain\Exception;

use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

final class UserNotFoundException extends NotFoundHttpException
{
    public function __construct(int $id)
    {
        parent::__construct(sprintf('User with ID %d not found.', $id));
    }
}

// src/Domain/Exception/ValidationException.php

declare(strict_types=1);

namespace App\Domain\Exception;

use Symfony\Component\HttpKernel\Exception\BadRequestHttpException;

final class ValidationException extends BadRequestHttpException
{
    private array $errors;

    public function __construct(array $errors)
    {
        $this->errors = $errors;
        parent::__construct('Validation failed.');
    }

    public function getErrors(): array
    {
        return $this->errors;
    }
}
```

#### Exception Handling in Controller
```php
<?php
// src/Infrastructure/Controller/UserController.php

declare(strict_types=1);

namespace App\Infrastructure\Controller;

use App\Domain\Exception\UserNotFoundException;
use App\Domain\Exception\ValidationException;
use App\Domain\Service\UserService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Component\Serializer\SerializerInterface;

final class UserController extends AbstractController
{
    public function __construct(
        private UserService $userService,
        private SerializerInterface $serializer,
    ) {
    }

    #[Route('/api/users/{id}', name: 'api_user_show', methods: ['GET'])]
    public function show(int $id): JsonResponse
    {
        try {
            $user = $this->userService->getById($id);

            if (null === $user) {
                throw new UserNotFoundException($id);
            }

            return new JsonResponse(
                $this->serializer->serialize($user, 'json', ['groups' => ['user:read']]),
                Response::HTTP_OK,
                [],
                true
            );
        } catch (UserNotFoundException $e) {
            return new JsonResponse(
                ['error' => $e->getMessage()],
                Response::HTTP_NOT_FOUND
            );
        }
    }

    #[Route('/api/users', name: 'api_user_create', methods: ['POST'])]
    public function create(Request $request): JsonResponse
    {
        try {
            $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);

            // Validate input
            $errors = $this->validateUserData($data);
            if (!empty($errors)) {
                throw new ValidationException($errors);
            }

            $user = $this->userService->register($data);

            return new JsonResponse(
                $this->serializer->serialize($user, 'json', ['groups' => ['user:read']]),
                Response::HTTP_CREATED
            );
        } catch (ValidationException $e) {
            return new JsonResponse(
                ['error' => $e->getMessage(), 'errors' => $e->getErrors()],
                Response::HTTP_BAD_REQUEST
            );
        } catch (\InvalidArgumentException $e) {
            return new JsonResponse(
                ['error' => $e->getMessage()],
                Response::HTTP_BAD_REQUEST
            );
        } catch (\RuntimeException $e) {
            return new JsonResponse(
                ['error' => $e->getMessage()],
                Response::HTTP_INTERNAL_SERVER_ERROR
            );
        }
    }

    private function validateUserData(array $data): array
    {
        $errors = [];

        if (empty($data['email'])) {
            $errors['email'] = 'Email is required.';
        } elseif (!filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
            $errors['email'] = 'Email is invalid.';
        }

        if (empty($data['first_name'])) {
            $errors['first_name'] = 'First name is required.';
        }

        if (empty($data['password'])) {
            $errors['password'] = 'Password is required.';
        } elseif (strlen($data['password']) < 8) {
            $errors['password'] = 'Password must be at least 8 characters.';
        }

        return $errors;
    }
}
```

### Testing

#### PHPUnit Test Case
```php
<?php
// tests/Unit/Domain/Service/UserServiceTest.php

declare(strict_types=1);

namespace App\Tests\Unit\Domain\Service;

use App\Domain\Entity\User;
use App\Domain\Repository\UserRepositoryInterface;
use App\Domain\Service\UserService;
use PHPUnit\Framework\TestCase;
use Symfony\Component\PasswordHasher\Hasher\PlaintextPasswordHasher;

final class UserServiceTest extends TestCase
{
    private UserService $userService;
    private UserRepositoryInterface $userRepository;

    protected function setUp(): void
    {
        $this->userRepository = $this->createMock(UserRepositoryInterface::class);
        $passwordHasher = new PlaintextPasswordHasher();
        $this->userService = new UserService($this->userRepository, $passwordHasher);
    }

    public function testRegister(): void
    {
        $data = [
            'email' => 'test@example.com',
            'first_name' => 'Test',
            'last_name' => 'User',
            'password' => 'password123',
        ];

        $this->userRepository
            ->expects($this->once())
            ->method('save')
            ->with($this->callback(function (User $user) use ($data) {
                return $user->getEmail() === $data['email']
                    && $user->getFirstName() === $data['first_name']
                    && $user->getLastName() === $data['last_name']
                    && $user->getPassword() === $data['password']
                    && in_array('ROLE_USER', $user->getRoles(), true);
            }));

        $user = $this->userService->register($data);

        $this->assertInstanceOf(User::class, $user);
        $this->assertEquals($data['email'], $user->getEmail());
        $this->assertEquals($data['first_name'], $user->getFirstName());
    }

    public function testGetById(): void
    {
        $user = new User();
        $user->setEmail('test@example.com');
        $user->setFirstName('Test');

        $this->userRepository
            ->expects($this->once())
            ->method('find')
            ->with(1)
            ->willReturn($user);

        $result = $this->userService->getById(1);

        $this->assertSame($user, $result);
    }

    public function testGetByIdNotFound(): void
    {
        $this->userRepository
            ->expects($this->once())
            ->method('find')
            ->with(999)
            ->willReturn(null);

        $result = $this->userService->getById(999);

        $this->assertNull($result);
    }

    public function testUpdateProfile(): void
    {
        $user = new User();
        $user->setEmail('old@example.com');
        $user->setFirstName('Old');
        $user->setLastName('Name');

        $data = [
            'first_name' => 'New',
            'last_name' => 'Name',
            'email' => 'new@example.com',
        ];

        $this->userRepository
            ->expects($this->once())
            ->method('save')
            ->with($this->callback(function (User $user) use ($data) {
                return $user->getEmail() === $data['email']
                    && $user->getFirstName() === $data['first_name']
                    && $user->getLastName() === $data['last_name']
                    && null !== $user->getUpdatedAt();
            }));

        $result = $this->userService->updateProfile($user, $data);

        $this->assertSame($user, $result);
        $this->assertEquals($data['email'], $result->getEmail());
    }
}
```

#### Integration Test
```php
<?php
// tests/Integration/Infrastructure/Controller/UserControllerTest.php

declare(strict_types=1);

namespace App\Tests\Integration\Infrastructure\Controller;

use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;
use Symfony\Component\HttpFoundation\Response;

final class UserControllerTest extends WebTestCase
{
    public function testGetUser(): void
    {
        $client = static::createClient();

        // Create a user first
        $client->request('POST', '/api/users', [
            'json' => [
                'email' => 'test@example.com',
                'first_name' => 'Test',
                'last_name' => 'User',
                'password' => 'password123',
            ],
        ]);

        $this->assertEquals(Response::HTTP_CREATED, $client->getResponse()->getStatusCode());

        // Get the user
        $client->request('GET', '/api/users/1');

        $this->assertEquals(Response::HTTP_OK, $client->getResponse()->getStatusCode());
        $this->assertJsonContains([
            'email' => 'test@example.com',
            'first_name' => 'Test',
        ]);
    }

    public function testGetUserNotFound(): void
    {
        $client = static::createClient();
        $client->request('GET', '/api/users/999');

        $this->assertEquals(Response::HTTP_NOT_FOUND, $client->getResponse()->getStatusCode());
        $this->assertJsonContains([
            'error' => 'User with ID 999 not found.',
        ]);
    }

    public function testCreateUserValidation(): void
    {
        $client = static::createClient();
        $client->request('POST', '/api/users', [
            'json' => [
                'email' => 'invalid-email',
                'first_name' => '',
                'password' => '123',
            ],
        ]);

        $this->assertEquals(Response::HTTP_BAD_REQUEST, $client->getResponse()->getStatusCode());
        $this->assertJsonContains([
            'error' => 'Validation failed.',
            'errors' => [
                'email' => 'Email is invalid.',
                'first_name' => 'First name is required.',
                'password' => 'Password must be at least 8 characters.',
            ],
        ]);
    }
}
```

### Configuration

#### Symfony Configuration (config/packages/doctrine.yaml)
```yaml
# config/packages/doctrine.yaml

doctrine:
    dbal:
        url: '%env(DATABASE_URL)%'
        # Configure your db driver and server_version
        driver: 'pdo_pgsql'
        server_version: '15'
        charset: utf8mb4
        default_table_options:
            charset: utf8mb4
            collate: utf8mb4_unicode_ci

        # Only for MySQL
        # server_version: '8.0'
    orm:
        auto_generate_proxy_classes: true
        enable_lazy_ghost_objects: true
        naming_strategy: doctrine.orm.naming_strategy.underscore_number_aware
        auto_mapping: true
        mappings:
            App:
                is_bundle: false
                type: attribute
                dir: '%kernel.project_dir%/src/Domain/Entity'
                prefix: 'App\Domain\Entity\'
                alias: App

when@test:
    doctrine:
        dbal:
            # Use SQLite in memory for tests
            url: 'sqlite://memory'
            driver: 'pdo_sqlite'
            server_version: null

when@prod:
    doctrine:
        orm:
            auto_generate_proxy_classes: false
            proxy_dir: '%kernel.build_dir%/doctrine/orm/Proxies'
            query_cache_driver:
                type: pool
                pool: doctrine.system_cache_pool
            result_cache_driver:
                type: pool
                pool: doctrine.result_cache_pool

        dbal:
            pooling: true
            server_version: '15'
```

#### Security Configuration (config/packages/security.yaml)
```yaml
# config/packages/security.yaml

security:
    enable_authenticator_manager: true
    password_hashers:
        # https://symfony.com/doc/current/security/password_hashing.html
        Symfony\Component\PasswordHasher\PasswordHasherInterface: 'auto'
    providers:
        users:
            entity:
                class: App\Domain\Entity\User
                property: email

    firewalls:
        dev:
            pattern: ^/(_(profiler|wdt)|css|images|js)/
            security: false

        api:
            pattern: ^/api
            stateless: true
            provider: users
            json_login:
                check_path: /api/auth/login
                username_path: email
                password_path: password
                success_handler: lexik_jwt_authentication.handler.authentication_success
                failure_handler: lexik_jwt_authentication.handler.authentication_failure
            jwt: ~
            refresh_jwt:
                provider: users
                check_path: /api/auth/refresh

        main:
            lazy: true
            provider: users
            form_login:
                login_path: login
                check_path: login
            logout:
                path: logout

    access_control:
        - { path: ^/api/auth, roles: PUBLIC_ACCESS }
        - { path: ^/api,       roles: IS_AUTHENTICATED_FULLY }
        - { path: ^/,         roles: PUBLIC_ACCESS }

when@test:
    security:
        password_hashers:
            # Use plaintext hasher for tests
            Symfony\Component\PasswordHasher\PasswordHasherInterface: 'plaintext'
        firewalls:
            main:
                http_basic: ~
```

#### Routes Configuration (config/routes.yaml)
```yaml
# config/routes.yaml

# API routes
api_user:
    path: /api/users
    methods: [GET, POST]
    controller: App\Infrastructure\Controller\UserController

api_user_show:
    path: /api/users/{id}
    methods: [GET]
    controller: App\Infrastructure\Controller\UserController::show

api_user_create:
    path: /api/users
    methods: [POST]
    controller: App\Infrastructure\Controller\UserController::create

# Auth routes
api_auth_login:
    path: /api/auth/login
    methods: [POST]
    controller: App\Infrastructure\Controller\AuthController::login

api_auth_refresh:
    path: /api/auth/refresh
    methods: [GET]
    controller: App\Infrastructure\Controller\AuthController::refresh

# Health check
api_health:
    path: /api/health
    methods: [GET]
    controller: App\Infrastructure\Controller\HealthController::check
```

### HTTP Services

#### Controller with Dependency Injection
```php
<?php
// src/Infrastructure/Controller/AuthController.php

declare(strict_types=1);

namespace App\Infrastructure\Controller;

use App\Domain\Service\UserService;
use Lexik\Bundle\JWTAuthenticationBundle\Services\JWTTokenManagerInterface;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\PasswordHasher\Hasher\PasswordHasherInterface;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Component\Security\Core\Exception\BadCredentialsException;

final class AuthController extends AbstractController
{
    public function __construct(
        private UserService $userService,
        private PasswordHasherInterface $passwordHasher,
        private JWTTokenManagerInterface $jwtManager,
    ) {
    }

    #[Route('/api/auth/login', name: 'api_auth_login', methods: ['POST'])]
    public function login(Request $request): JsonResponse
    {
        $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);

        if (empty($data['email']) || empty($data['password'])) {
            throw new BadCredentialsException('Email and password are required.');
        }

        $user = $this->userService->getByEmail($data['email']);

        if (null === $user) {
            throw new BadCredentialsException('Invalid credentials.');
        }

        if (!$this->passwordHasher->verify($user->getPassword(), $data['password'])) {
            throw new BadCredentialsException('Invalid credentials.');
        }

        // Generate JWT token
        $token = $this->jwtManager->create($user);

        return new JsonResponse([
            'token' => $token,
            'expires_in' => 3600,
            'user' => [
                'id' => $user->getId(),
                'email' => $user->getEmail(),
                'first_name' => $user->getFirstName(),
                'last_name' => $user->getLastName(),
            ],
        ]);
    }

    #[Route('/api/auth/refresh', name: 'api_auth_refresh', methods: ['GET'])]
    public function refresh(): JsonResponse
    {
        $user = $this->getUser();

        if (null === $user) {
            return new JsonResponse(['error' => 'Invalid token.'], Response::HTTP_UNAUTHORIZED);
        }

        $token = $this->jwtManager->create($user);

        return new JsonResponse([
            'token' => $token,
            'expires_in' => 3600,
        ]);
    }
}
```

#### API Platform Controller (for REST APIs)
```php
<?php
// src/Infrastructure/Controller/Api/UserController.php

declare(strict_types=1);

namespace App\Infrastructure\Controller\Api;

use App\Domain\Entity\User;
use App\Domain\Service\UserService;
use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Annotation\Route;
use Symfony\Component\Serializer\SerializerInterface;

#[Route('/api/users', name: 'api_users_')]
final class UserController extends AbstractController
{
    public function __construct(
        private UserService $userService,
        private SerializerInterface $serializer,
    ) {
    }

    #[Route('', name: 'collection', methods: ['GET'])]
    public function collection(Request $request): JsonResponse
    {
        // Add pagination, filtering, etc.
        $users = $this->userService->getAll();

        return new JsonResponse(
            $this->serializer->serialize($users, 'json', ['groups' => ['user:read']]),
            Response::HTTP_OK,
            [],
            true
        );
    }

    #[Route('', name: 'create', methods: ['POST'])]
    public function create(Request $request): JsonResponse
    {
        $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);

        $user = $this->userService->register($data);

        return new JsonResponse(
            $this->serializer->serialize($user, 'json', ['groups' => ['user:read']]),
            Response::HTTP_CREATED
        );
    }

    #[Route('/{id}', name: 'item', methods: ['GET'])]
    public function item(int $id): JsonResponse
    {
        $user = $this->userService->getById($id);

        if (null === $user) {
            return new JsonResponse(null, Response::HTTP_NOT_FOUND);
        }

        return new JsonResponse(
            $this->serializer->serialize($user, 'json', ['groups' => ['user:read']]),
            Response::HTTP_OK,
            [],
            true
        );
    }

    #[Route('/{id}', name: 'update', methods: ['PUT', 'PATCH'])]
    public function update(int $id, Request $request): JsonResponse
    {
        $user = $this->userService->getById($id);

        if (null === $user) {
            return new JsonResponse(null, Response::HTTP_NOT_FOUND);
        }

        $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);

        $user = $this->userService->updateProfile($user, $data);

        return new JsonResponse(
            $this->serializer->serialize($user, 'json', ['groups' => ['user:read']]),
            Response::HTTP_OK,
            [],
            true
        );
    }

    #[Route('/{id}', name: 'delete', methods: ['DELETE'])]
    public function delete(int $id): JsonResponse
    {
        $user = $this->userService->getById($id);

        if (null === $user) {
            return new JsonResponse(null, Response::HTTP_NOT_FOUND);
        }

        $this->userService->delete($user);

        return new JsonResponse(null, Response::HTTP_NO_CONTENT);
    }
}
```

### Database Access

#### Doctrine Repository Implementation
```php
<?php
// src/Infrastructure/Repository/DoctrineUserRepository.php

declare(strict_types=1);

namespace App\Infrastructure\Repository;

use App\Domain\Entity\User;
use App\Domain\Repository\UserRepositoryInterface;
use Doctrine\Bundle\DoctrineBundle\Repository\ServiceEntityRepository;
use Doctrine\Persistence\ManagerRegistry;

final class DoctrineUserRepository extends ServiceEntityRepository implements UserRepositoryInterface
{
    public function __construct(ManagerRegistry $registry)
    {
        parent::__construct($registry, User::class);
    }

    public function save(User $user): void
    {
        $this->_em->persist($user);
        $this->_em->flush();
    }

    public function remove(User $user): void
    {
        $this->_em->remove($user);
        $this->_em->flush();
    }

    public function findOneByEmail(string $email): ?User
    {
        return $this->findOneBy(['email' => $email]);
    }

    public function findAll(): array
    {
        return $this->findAll();
    }

    /**
     * Find users by criteria.
     */
    public function findByCriteria(array $criteria, ?array $orderBy = null, int $limit = null, int $offset = null): array
    {
        return $this->findBy($criteria, $orderBy, $limit, $offset);
    }

    /**
     * Find one user by criteria.
     */
    public function findOneByCriteria(array $criteria): ?User
    {
        return $this->findOneBy($criteria);
    }

    /**
     * Count users by criteria.
     */
    public function count(array $criteria): int
    {
        return $this->count($criteria);
    }
}
```

#### Custom Query with DQL
```php
<?php
// src/Infrastructure/Repository/DoctrineUserRepository.php (additional methods)

// ...

    /**
     * Find users with pagination.
     */
    public function findPaginated(int $page = 1, int $perPage = 20): array
    {
        $queryBuilder = $this->createQueryBuilder('u')
            ->orderBy('u.createdAt', 'DESC')
            ->setFirstResult(($page - 1) * $perPage)
            ->setMaxResults($perPage);

        return $queryBuilder->getQuery()->getResult();
    }

    /**
     * Search users by email or name.
     */
    public function search(string $query, int $limit = 10): array
    {
        $queryBuilder = $this->createQueryBuilder('u');

        $queryBuilder
            ->where('u.email LIKE :query OR u.firstName LIKE :query OR u.lastName LIKE :query')
            ->setParameter('query', '%'.$query.'%')
            ->setMaxResults($limit)
            ->orderBy('u.createdAt', 'DESC');

        return $queryBuilder->getQuery()->getResult();
    }

    /**
     * Find users created in the last N days.
     */
    public function findRecent(int $days = 7): array
    {
        $date = new \DateTimeImmutable(sprintf('-%d days', $days));

        return $this->createQueryBuilder('u')
            ->where('u.createdAt >= :date')
            ->setParameter('date', $date)
            ->orderBy('u.createdAt', 'DESC')
            ->getQuery()
            ->getResult();
    }
```

---

## 📚 Additional Resources

### Golang
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go by Example](https://gobyexample.com/)
- [Go Standard Library Documentation](https://pkg.go.dev/std)
- [golangci-lint](https://github.com/golangci/golangci-lint)

### PHP
- [PSR-12 Coding Style Guide](https://www.php-fig.org/psr/psr-12/)
- [PHP-FIG Standards](https://github.com/php-fig/fig-standards)
- [PHPStan](https://github.com/phpstan/phpstan)
- [Psalm](https://github.com/vimeo/psalm)
- [Symfony Best Practices](https://symfony.com/doc/current/best_practices.html)
- [Doctrine Best Practices](https://www.doctrine-project.org/projects/dbal/en/latest/reference/best-practices.html)

---

*Last updated: August 2026*
