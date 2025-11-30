# Substitutor - GitHub Copilot Instructions

This document provides comprehensive context for GitHub Copilot to generate accurate, consistent, and high-quality code for the Substitutor platform.

---

## 🎯 Project Overview

**Substitutor** is a SaaS platform for schools to manage:
- Teacher leave applications and approvals
- Teacher attendance tracking (Full day, Half-day: First Half/Second Half)
- Intelligent automatic substitution assignment based on teacher expertise and workload

### Business Domain
- **Industry**: Education Technology (EdTech)
- **Users**: Schools, Principals, Teachers, Attendance In-Charge, HODs
- **Model**: Multi-tenant SaaS (each school is a tenant)

---

## 🛠️ Tech Stack

### Backend
- **Framework**: Laravel 12.x
- **PHP Version**: 8.3+
- **Authentication**: Laravel Sanctum
- **Authorization**: Spatie Laravel Permission
- **Queue**: Laravel Horizon with Redis
- **WebSockets**: Laravel Reverb
- **Multi-tenancy**: Stancl/Tenancy

### Frontend
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite
- **Routing**: Inertia.js 2.0
- **Styling**: Tailwind CSS 4.0
- **Components**: Shadcn/ui
- **State Management**: Zustand
- **Forms**: React Hook Form + Zod
- **HTTP Client**: Axios (via Inertia)

### Databases
- **Primary**: PostgreSQL 16 (transactional data)
- **Cache/Queue**: Redis 7
- **Analytics**: MongoDB 7 (logs, ML training data)

### AI/ML Microservice
- **Framework**: Python FastAPI
- **ML Library**: Scikit-learn
- **Data Processing**: Pandas, NumPy

### Infrastructure
- **Cloud**: Microsoft Azure
- **Container**: Docker
- **Orchestration**: Kubernetes (AKS)
- **CI/CD**: GitHub Actions

---

## 🚀 Setup & Configuration Context

### TypeScript Configuration
```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "react-jsx",
    "skipLibCheck": true,
    "paths": {
      "@/*": ["./resources/js/*"]
    },
    "types": ["vite/client"]
  }
}
```

### WebSocket Configuration (Laravel Reverb)
```typescript
// resources/js/bootstrap.ts
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT ?? 80,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 443,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    enabledTransports: ['ws', 'wss'],
});
```

---

## 📁 Project Structure

```
substitutor/
├── app/
│   ├── Actions/                    # Single-purpose action classes
│   │   ├── Leave/
│   │   ├── Substitution/
│   │   ├── Attendance/
│   │   └── Timetable/
│   ├── Models/                     # Eloquent models
│   ├── Enums/                      # PHP Enums
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   └── Requests/
│   ├── Services/                   # Business logic services
│   │   ├── SubstitutionEngine/
│   │   ├── LeaveService/
│   │   ├── TimetableService/
│   │   ├── NotificationService/
│   │   └── MLBridge/
│   ├── Jobs/                       # Queue jobs
│   ├── Events/                     # Broadcast events
│   ├── Listeners/
│   ├── Notifications/
│   ├── Policies/                   # Authorization policies
│   └── DTOs/                       # Data Transfer Objects
│
├── resources/
│   └── js/
│       ├── app.tsx                 # React entry point
│       ├── types/                  # TypeScript types
│       ├── Components/
│       │   ├── ui/                 # Shadcn components
│       │   ├── Layout/
│       │   ├── Leave/
│       │   ├── Attendance/
│       │   ├── Substitution/
│       │   └── Common/
│       ├── Pages/
│       ├── hooks/
│       ├── stores/
│       └── lib/
│
├── database/
├── routes/
├── ml-service/                     # Python ML microservice
├── docker/
└── .github/
```

---

## 🗃️ Database Schema

### Core Tables
- **schools**: Tenant information
- **users**: Authentication and profile
- **teachers**: Teacher profiles, linked to users and schools
- **teacher_subjects**: Expertise mapping
- **class_sections**: Grade and section details
- **subjects**: Subject definitions
- **periods**: Daily schedule slots
- **timetables**: Master schedule

### Leave Management
- **leave_types**: Configuration of leave types (CL, SL, etc.)
- **leave_balances**: Track teacher leave balances
- **leave_applications**: Leave requests and status

### Attendance
- **teacher_attendances**: Daily attendance records

### Substitution
- **substitution_rules**: Rules for auto-assignment
- **substitutions**: Substitution records
- **substitution_candidates**: Audit trail of candidate selection

---

## 🔐 User Roles & Permissions

### Roles
- `super_admin`: Platform level
- `school_admin`: School owner/admin
- `principal`: School principal
- `vice_principal`: Vice principal
- `hod`: Head of Department
- `attendance_incharge`: Manages attendance
- `teacher`: Regular teacher

---

## 📝 Coding Standards & Conventions

### PHP/Laravel Conventions

#### Naming Conventions
- **Models**: Singular, PascalCase (`LeaveApplication`)
- **Controllers**: Plural resource + Controller (`LeaveApplicationsController`)
- **Actions**: Verb + Noun + Action (`ApplyLeaveAction`)
- **Services**: Noun + Service (`SubstitutionService`)
- **Enums**: Singular, PascalCase (`LeaveStatus`)

#### Action Classes Pattern
```php
class ApplyLeaveAction
{
    public function __construct(private LeaveBalanceService $balanceService) {}

    public function execute(Teacher $teacher, LeaveApplicationDTO $dto): LeaveApplication
    {
        return DB::transaction(function () use ($teacher, $dto) {
            // Logic here
        });
    }
}
```

### TypeScript/React Conventions

#### Type Definitions (`resources/js/types/models.ts`)

```typescript
export interface User {
    id: string;
    name: string;
    email: string;
    role: UserRole;
    teacher?: Teacher;
}

export interface Teacher {
    id: string;
    user_id: string;
    employee_id: string;
    subjects: TeacherSubject[];
}

export interface LeaveApplication {
    id: string;
    teacher_id: string;
    leave_type: LeaveType;
    start_date: string;
    end_date: string;
    status: LeaveStatus;
    // ...
}

export type UserRole = 'super_admin' | 'school_admin' | 'principal' | 'teacher' /* ... */;
export type LeaveStatus = 'pending' | 'approved' | 'rejected' | 'cancelled';
```

#### Custom Hooks Pattern

**useAuth**
```typescript
export function useAuth() {
    const { auth } = usePage<PageProps>().props;
    const user = auth.user;
    
    const isRole = (role: UserRole | UserRole[]) => { /* ... */ };
    const hasPermission = (permission: string) => { /* ... */ };

    return { user, isRole, hasPermission, isTeacher: isRole('teacher') };
}
```

**useLeave**
```typescript
export function useLeave({ leaves, balances }: UseLeaveProps) {
    const getRemainingBalance = useCallback((leaveTypeId: string) => { /* ... */ }, [balances]);
    const canApplyLeave = useCallback((leaveTypeId: string, days: number) => { /* ... */ }, []);
    
    return { leaves, balances, getRemainingBalance, canApplyLeave };
}
```

**useWebSocket**
```typescript
export function useWebSocket<T>({ channel, event, callback }: UseWebSocketOptions<T>) {
    useEffect(() => {
        // Echo listener setup
    }, [channel, event, callback]);
}
```

#### State Management (Zustand)

**useNotificationStore**
```typescript
export const useNotificationStore = create<NotificationState>((set) => ({
    notifications: [],
    addNotification: (n) => set((state) => ({ notifications: [...state.notifications, n] })),
    // ...
}));
```

#### Component Pattern
Use **Shadcn/ui** components (`Form`, `Select`, `Button`, etc.) with **React Hook Form** and **Zod** validation.

```tsx
const formSchema = z.object({ /* ... */ });

export function LeaveForm() {
    const form = useForm({ resolver: zodResolver(formSchema) });
    
    return (
        <Form {...form}>
            <form onSubmit={form.handleSubmit(onSubmit)}>
                {/* FormFields */}
            </form>
        </Form>
    );
}
```

---

## 🧮 Substitution Algorithm

### Core Logic (`SubstitutionService`)
1. **Find Candidates**: Get teachers with free periods.
2. **Filter**: Remove teachers on leave, already teaching, or exceeded limits.
3. **Score**:
    - **Subject Match** (40%): Same subject expertise.
    - **Workload** (25%): Current day workload.
    - **Weekly Balance** (15%): Weekly substitution count.
    - **Class Familiarity** (10%): Has taught this class before.
    - **Fairness** (10%): Overall fairness score.
4. **ML Enhancement**: Adjust scores based on prediction service (if enabled).
5. **Select**: Choose highest scoring candidate.

---

## 🔔 Real-time Events

### Events
- `LeaveApplied`, `LeaveApproved`, `LeaveRejected`
- `SubstitutionAssigned`, `SubstitutionAccepted`, `SubstitutionDeclined`
- `TeacherMarkedAbsent`

### Channels
- `teacher.{teacherId}`: Private teacher notifications
- `school.{schoolId}`: School-wide announcements
- `school.{schoolId}.admin`: Admin/Principal updates

---

## 🧪 Testing Conventions

- **PHP**: Use **Pest PHP**. Test Actions, Models, and Feature endpoints.
- **React**: Use **React Testing Library** and **Vitest**. Test components and hooks.

---

## 🚀 Common Commands

```bash
# Backend
php artisan serve
php artisan reverb:start
php artisan horizon

# Frontend
npm run dev
npm run build

# Testing
php artisan test
npm run test
```

---

## 📚 Additional Context

### Business Rules
1. A teacher can only be assigned as substitute if they have a free period.
2. Substitutes should preferably teach the same subject.
3. No teacher should exceed max substitutions per day/week.
4. Leave must be approved before substitution is triggered.
5. Emergency absences bypass leave approval but still trigger substitution.

### UI/UX Preferences
- Toast notifications for feedback.
- Loading states for async operations.
- Confirmation dialogs for destructive actions.
- Real-time updates via WebSockets.
