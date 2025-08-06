# Express TS Prisma Starter

A modern, modular starter kit for building scalable RESTful APIs with **Express.js**, **TypeScript**, and **Prisma ORM**.

## Features

- ✅ Express.js with TypeScript
- ✅ Modular folder structure (`/modules`)
- ✅ Auto-loaded module routes
- ✅ Prisma ORM with PostgreSQL support
- ✅ Environment-based configuration
- ✅ Development with `ts-node-dev`
- ✅ Input validation with Zod
- ✅ Error handling middleware
- ✅ Ready for extension (Auth, Swagger, etc.)

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express.js
- **Language**: TypeScript
- **ORM**: Prisma
- **Database**: PostgreSQL (default, configurable)
- **Validation**: Zod
- **Development**: ts-node-dev

---

## Project Structure

```
express-ts-prisma-starter/
├── prisma/
│   ├── migrations/          # Database migrations
│   └── schema.prisma        # Prisma schema
├── src/
│   ├── config/
│   │   └── database.ts      # Database configuration
│   ├── middleware/
│   │   ├── errorHandler.ts  # Global error handling
│   │   └── validation.ts    # Request validation middleware
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── auth.controller.ts
│   │   │   ├── auth.service.ts
│   │   │   ├── auth.validation.ts
│   │   │   └── index.ts     # Auth module routes
│   │   ├── users/
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.validation.ts
│   │   │   └── index.ts     # Users module routes
│   │   └── index.ts         # Auto-load all modules
│   ├── types/
│   │   └── express.d.ts     # TypeScript declarations
│   ├── utils/
│   │   ├── logger.ts        # Logging utility
│   │   └── response.ts      # API response helpers
│   ├── app.ts               # Express app configuration
│   └── server.ts            # Server entry point
├── .env.example             # Environment variables template
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/soesepdev/express-ts-prisma-starter.git
cd express-ts-prisma-starter
```

### 2. Install dependencies

```bash
npm install
```

### 3. Environment Setup

Copy the example environment file and configure your settings:

```bash
cp .env.example .env
```

Update `.env` with your database credentials:

```env
# Database
DATABASE_URL="postgresql://username:password@localhost:5432/your_database"

# Server
PORT=3000
NODE_ENV=development

# JWT (if using authentication)
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRES_IN=7d
```

### 4. Database Setup

Generate Prisma client and run migrations:

```bash
# Generate Prisma client
npx prisma generate

# Run database migrations
npx prisma migrate dev

# (Optional) Seed the database
npx prisma db seed
```

### 5. Start Development Server

```bash
npm run dev
```

The server will start at `http://localhost:3000`

---

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build the application for production |
| `npm start` | Start production server |
| `npm run prisma:generate` | Generate Prisma client |
| `npm run prisma:migrate` | Run database migrations |
| `npm run prisma:studio` | Open Prisma Studio |
| `npm run type-check` | Type check without compilation |

---

## Module Structure

Each module follows a consistent structure for maintainability:

```
modules/[module-name]/
├── [module].controller.ts   # Request handlers
├── [module].service.ts      # Business logic
├── [module].validation.ts   # Input validation schemas
├── [module].types.ts        # TypeScript interfaces
└── index.ts                 # Module routes export
```

### Example Module (Auth)

```typescript
// auth/index.ts
import { Router } from 'express';
import { login, register } from './auth.controller';
import { validateRequest } from '../../middleware/validation';
import { loginSchema, registerSchema } from './auth.validation';

const router = Router();

router.post('/login', validateRequest(loginSchema), login);
router.post('/register', validateRequest(registerSchema), register);

export default router;
```

---

## API Response Format

All API responses follow a consistent format:

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": {
    // Response data
  }
}
```

### Error Response
```json
{
  "success": false,
  "message": "Error message",
  "errors": [
    {
      "field": "email",
      "message": "Email is required"
    }
  ]
}
```

---

## Adding New Modules

1. Create a new folder in `src/modules/`
2. Add the required files (controller, service, validation)
3. Create `index.ts` file with routes definition
4. Export the routes in main `src/modules/index.ts`
5. Routes will be auto-loaded with `/api/[module-name]` prefix

Example:
```typescript
// src/modules/products/index.ts
import { Router } from 'express';
import { getProducts, createProduct } from './products.controller';
import { validateRequest } from '../../middleware/validation';
import { createProductSchema } from './products.validation';

const router = Router();

router.get('/', getProducts);
router.post('/', validateRequest(createProductSchema), createProduct);

export default router;
```

```typescript
// src/modules/index.ts
export { default as authRoutes } from './auth';
export { default as userRoutes } from './users';
export { default as productRoutes } from './products'; // New module
```

---

## Database Operations

### Common Prisma Commands

```bash
# Create and apply a new migration
npx prisma migrate dev --name migration_name

# Reset database
npx prisma migrate reset

# Push schema changes without migration
npx prisma db push

# View database in browser
npx prisma studio
```

### Example Service Function

```typescript
// users/users.service.ts
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

export const getUserById = async (id: string) => {
  return await prisma.user.findUnique({
    where: { id },
    select: {
      id: true,
      email: true,
      name: true,
      createdAt: true,
    },
  });
};
```

---

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Support

If you find this starter helpful, please give it a ⭐️ on GitHub!

For questions or support, please open an issue on the [GitHub repository](https://github.com/soesepdev/express-ts-prisma-starter/issues).
