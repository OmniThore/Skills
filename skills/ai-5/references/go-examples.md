# Go examples

Worked patterns for Go services: layout, structs, interfaces, errors, table-driven tests, config, HTTP (Gin) and GORM. Rules live in `go.md`; read this file only when you need a concrete pattern. Search by heading (`grep -n '^###' go-examples.md`).

Dependency versions below are illustrative. Check `go list -m -u all` / pkg.go.dev for current releases before copying.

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

go 1.25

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
// Avoid - embeds sync.Mutex in public struct
type BadCache struct {
	sync.Mutex
	data map[string]string
}

// Better - use pointer receiver with unexported mutex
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
// Avoid - too many responsibilities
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
// Good - unbuffered channel (size none)
func worker(tasks <-chan Task) {
	for task := range tasks {
		process(task)
	}
}

// Good - buffered channel of size 1
func asyncProcess(task Task) <-chan Result {
	result := make(chan Result, 1)
	go func() {
		result <- process(task)
		close(result)
	}()
	return result
}

// Avoid - large buffered channels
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
// Don't panic for expected errors
func badPanic(userID string) {
	user, err := findUser(userID)
	if err != nil {
		panic(err) // Never do this!
	}
	// ...
}

// Don't log and return (logs twice)
func badLogAndReturn(err error) error {
	log.Error("error occurred", err) // Logged here
	return err                     // And caller will log again
}

// Don't ignore errors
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