# System Architecture

Dokumentasi arsitektur dan design decisions untuk Room Booking System.

## System Overview

Room Booking System adalah aplikasi full-stack web berbasis Single Page Application (SPA) dengan RESTful API backend.

```
┌─────────────────────────────────────────────────┐
│                   Browser                       │
│  ┌───────────────────────────────────────────┐  │
│  │   React Frontend (TypeScript + Vite)      │  │
│  │   - Dashboard                             │  │
│  │   - Authentication UI                     │  │
│  │   - Booking Management                    │  │
│  └──────────────┬────────────────────────────┘  │
└─────────────────┼───────────────────────────────┘
                  │ HTTP/JSON (REST API)
                  │ JWT Token Authentication
┌─────────────────┼───────────────────────────────┐
│                 ▼                                │
│  ┌───────────────────────────────────────────┐  │
│  │   ASP.NET Core 8.0 Backend                │  │
│  │   - Controllers (API Endpoints)           │  │
│  │   - Services (Business Logic)             │  │
│  │   - JWT Authentication                    │  │
│  └──────────────┬────────────────────────────┘  │
│                 │                                │
│  ┌──────────────▼────────────────────────────┐  │
│  │   Entity Framework Core (ORM)             │  │
│  └──────────────┬────────────────────────────┘  │
│                 │                                │
│  ┌──────────────▼────────────────────────────┐  │
│  │   PostgreSQL Database                     │  │
│  │   - Users, Rooms, Bookings, History       │  │
│  └───────────────────────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

---

## Architecture Patterns

### 1. Layered Architecture

**Backend Structure:**
```
Controllers/     → API Layer (HTTP Endpoints)
    ├── AuthController.cs
    ├── RoomsController.cs
    └── BookingsController.cs

Services/        → Business Logic Layer
    ├── IAuthService.cs
    ├── AuthService.cs
    ├── IRoomService.cs
    ├── RoomService.cs
    ├── IBookingService.cs
    └── BookingService.cs

Data/            → Data Access Layer
    └── AppDbContext.cs

Models/          → Domain Entities
    ├── User.cs
    ├── Room.cs
    ├── Booking.cs
    └── BookingStatusHistory.cs

DTOs/            → Data Transfer Objects
    ├── AuthDto.cs
    ├── RoomDto.cs
    └── BookingDto.cs
```

**Benefits:**
- Separation of concerns
- Testable code (mock services)
- Maintainable dan scalable
- Clear responsibility boundaries

### 2. Repository Pattern (via EF Core)

Entity Framework Core berfungsi sebagai repository pattern:
```csharp
public class RoomService : IRoomService
{
    private readonly AppDbContext _context;
    
    public async Task<List<RoomDto>> GetAllRooms()
    {
        return await _context.Rooms
            .Where(r => r.IsAvailable)
            .Select(r => new RoomDto { ... })
            .ToListAsync();
    }
}
```

### 3. Dependency Injection

Semua services di-register di `Program.cs`:
```csharp
builder.Services.AddScoped<IAuthService, AuthService>();
builder.Services.AddScoped<IRoomService, RoomService>();
builder.Services.AddScoped<IBookingService, BookingService>();
```

**Benefits:**
- Loose coupling
- Easy testing dengan mock
- Lifecycle management otomatis

---

## Technology Stack

### Frontend
| Technology | Purpose | Version |
|------------|---------|---------|
| React | UI Framework | 18.x |
| TypeScript | Type Safety | 5.x |
| Vite | Build Tool | 5.x |
| React Router | Client-side Routing | 6.x |
| Axios | HTTP Client | 1.x |

### Backend
| Technology | Purpose | Version |
|------------|---------|---------|
| ASP.NET Core | Web Framework | 8.0 |
| C# | Programming Language | 12 |
| Entity Framework Core | ORM | 8.0 |
| PostgreSQL | Database | 15+ |
| JWT | Authentication | - |

### Development Tools
- Visual Studio Code
- .NET SDK 8.0
- Node.js 18+
- Git

---

## Security Architecture

### 1. Authentication Flow

```
┌─────────┐                                ┌─────────┐
│ Client  │                                │ Backend │
└────┬────┘                                └────┬────┘
     │                                          │
     │  POST /api/auth/login                   │
     │  {email, password}                      │
     ├─────────────────────────────────────────>│
     │                                          │
     │                        Validate credentials
     │                        Hash password & compare
     │                                          │
     │  200 OK                                  │
     │  {user, token: "eyJ..."}                 │
     │<─────────────────────────────────────────┤
     │                                          │
Store token                                    │
in localStorage                                │
     │                                          │
     │  GET /api/rooms                          │
     │  Authorization: Bearer eyJ...            │
     ├─────────────────────────────────────────>│
     │                                          │
     │                         Validate JWT token
     │                         Extract user claims
     │                                          │
     │  200 OK                                  │
     │  [rooms array]                           │
     │<─────────────────────────────────────────┤
```

### 2. JWT Implementation

**Token Generation:**
```csharp
var claims = new[]
{
    new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
    new Claim(ClaimTypes.Email, user.Email),
    new Claim(ClaimTypes.Name, user.FullName),
    new Claim(ClaimTypes.Role, user.Role)
};

var token = new JwtSecurityToken(
    issuer: "RoomBookingAPI",
    audience: "RoomBookingClient",
    claims: claims,
    expires: DateTime.Now.AddMinutes(60),
    signingCredentials: credentials
);
```

**Token Validation:**
- Configured di `Program.cs` dengan `AddJwtBearer`
- Automatic validation di setiap request dengan `[Authorize]` attribute
- Role-based authorization dengan `[Authorize(Roles = "Admin")]`

### 3. Password Security

```csharp
// Hashing
private string HashPassword(string password)
{
    using var sha256 = SHA256.Create();
    var bytes = sha256.ComputeHash(Encoding.UTF8.GetBytes(password));
    return Convert.ToBase64String(bytes);
}

// Verification
private bool VerifyPassword(string password, string hash)
{
    return HashPassword(password) == hash;
}
```

**Security Measures:**
- SHA256 hashing untuk password
- Never store plain text passwords
- JWT tokens expire setelah 60 menit
- CORS configured untuk specific origins

---

## Data Flow

### Creating a Booking Example

```
Frontend                    Backend                     Database
   │                           │                            │
   │  POST /api/bookings       │                            │
   │  {roomId, startTime,...}  │                            │
   ├──────────────────────────>│                            │
   │                           │                            │
   │                   Extract userId from JWT              │
   │                   Validate request data                │
   │                           │                            │
   │                           │  Check room availability   │
   │                           ├───────────────────────────>│
   │                           │                            │
   │                           │  Room available?           │
   │                           │<───────────────────────────┤
   │                           │                            │
   │                   Create Booking entity                │
   │                   Set status = "Pending"               │
   │                           │                            │
   │                           │  INSERT INTO Bookings      │
   │                           ├───────────────────────────>│
   │                           │                            │
   │                           │  INSERT INTO StatusHistory │
   │                           ├───────────────────────────>│
   │                           │                            │
   │                           │  Booking saved             │
   │                           │<───────────────────────────┤
   │                           │                            │
   │  200 OK                   │                            │
   │  {booking details}        │                            │
   │<──────────────────────────┤                            │
   │                           │                            │
   Display success message                                  │
   Navigate to dashboard                                    │
```

---

## Design Decisions

### 1. Why SQLite?
**Pros:**
- Zero configuration
- File-based (easy backup)
- Perfect for small-medium projects
- Cross-platform

**Cons:**
- Limited concurrency
- Not for high-traffic production

**Decision:** Ideal untuk semester 4 project dan prototype. Production bisa migrate ke PostgreSQL/MySQL.

### 2. Why Single Page Application?
**Pros:**
- Better UX (no full page reload)
- Clear API contract
- Frontend/Backend independent development
- Easy to add mobile app later

**Cons:**
- SEO challenges (not applicable untuk internal app)
- Initial load time

**Decision:** Perfect for internal campus tool dengan authenticated users.

### 3. Why JWT over Session?
**Pros:**
- Stateless authentication
- API-friendly
- Easy to scale horizontally
- Can be used by mobile app

**Cons:**
- Cannot revoke tokens before expiry
- Larger payload

**Decision:** Benefits outweigh cons untuk project ini. Token expiry 60 menit mitigates revocation issue.

### 4. Why TypeScript?
**Pros:**
- Type safety reduces bugs
- Better IDE support
- Self-documenting code
- Easier refactoring

**Cons:**
- Learning curve
- Build step required

**Decision:** Industry standard, worth the investment.

---

## Scalability Considerations

### Current Limitations
1. **Single Server** - Backend tidak distributed
2. **SQLite Concurrency** - Limited untuk many concurrent writes
3. **No Caching** - Every request hits database
4. **No Load Balancing** - Single instance

### Future Improvements
1. **Database Migration**
   - Move to PostgreSQL/MySQL
   - Better concurrency support
   - Advanced querying

2. **Caching Layer**
   - Redis untuk session/data caching
   - Reduce database load
   - Faster response times

3. **Microservices (Optional)**
   - Separate services untuk Auth, Rooms, Bookings
   - Independent scaling
   - Better fault isolation

4. **Message Queue**
   - RabbitMQ/Azure Service Bus
   - Async processing untuk notifications
   - Email confirmations

---

## Testing Strategy

### Unit Testing
```csharp
[Fact]
public async Task CreateBooking_ValidData_ReturnsBookingDto()
{
    // Arrange
    var mockContext = CreateMockContext();
    var service = new BookingService(mockContext);
    
    // Act
    var result = await service.CreateBooking(createDto, userId);
    
    // Assert
    Assert.NotNull(result);
    Assert.Equal("Pending", result.Status);
}
```

### Integration Testing
- Test full API endpoints
- Test database interactions
- Test authentication flow

### Frontend Testing
- Component testing dengan Jest
- E2E testing dengan Cypress (future)

---

## Code Standards

### Backend (C#)
- PascalCase untuk classes, methods, properties
- camelCase untuk local variables
- Async/await untuk semua database operations
- Use LINQ untuk query

### Frontend (TypeScript)
- camelCase untuk variables, functions
- PascalCase untuk components, types
- Functional components dengan hooks
- Proper TypeScript types (no `any`)

---
*Terakhir diupdate: February 16, 2026*
