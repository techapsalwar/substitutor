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
- **PHP Version**: 8. 3+
- **Authentication**: Laravel Sanctum
- **Authorization**: Spatie Laravel Permission
- **Queue**: Laravel Horizon with Redis
- **WebSockets**: Laravel Reverb
- **Multi-tenancy**: Stancl/Tenancy

### Frontend
- **Framework**: React 19 with TypeScript
- **Build Tool**: Vite
- **Routing**: Inertia. js 2.0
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

## 🚀 TypeScript + Laravel Breeze Setup Guide

### Step 1: Create New Laravel Project

```bash
# Create new Laravel project
composer create-project laravel/laravel substitutor
cd substitutor

# Verify PHP version (must be 8.3+)
php -v
```

### Step 2: Install Laravel Breeze with React + TypeScript

```bash
# Install Breeze
composer require laravel/breeze --dev

# Install React starter kit with TypeScript and Inertia SSR
php artisan breeze:install react --typescript --ssr

# Install npm dependencies
npm install

# Run initial build to verify setup
npm run build
```

### Step 3: Verify TypeScript Configuration

After installation, verify these files are correctly configured:

```json name=tsconfig.json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "react-jsx",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "paths": {
      "@/*": ["./resources/js/*"]
    },
    "types": ["vite/client"]
  },
  "include": ["resources/js/**/*"],
  "exclude": ["node_modules"]
}
```

### Step 4: Install Additional TypeScript Dependencies

```bash
# Core TypeScript types
npm install -D @types/node @types/react @types/react-dom

# Form handling with type safety
npm install react-hook-form zod @hookform/resolvers

# State management
npm install zustand

# Date handling
npm install date-fns
npm install -D @types/date-fns

# Utility types
npm install -D type-fest
```

### Step 5: Install Shadcn/ui Components

```bash
# Initialize Shadcn/ui
npx shadcn@latest init

# When prompted, select:
# - TypeScript: Yes
# - Style: Default
# - Base color: Slate (or your preference)
# - CSS variables: Yes
# - Tailwind CSS config: tailwind.config.js
# - Components path: resources/js/Components/ui
# - Utils path: resources/js/lib/utils

# Install commonly needed components
npx shadcn@latest add button card dialog form input label select textarea toast table tabs badge calendar dropdown-menu alert avatar checkbox switch tooltip
```

### Step 6: Configure Laravel Reverb (WebSockets)

```bash
# Install Reverb
php artisan install:broadcasting

# When prompted, select Reverb

# Install Echo for frontend
npm install --save-dev laravel-echo pusher-js
```

```typescript name=resources/js/bootstrap.ts
import axios from 'axios';
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

window.axios = axios;
window.axios.defaults.headers. common['X-Requested-With'] = 'XMLHttpRequest';

window. Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env. VITE_REVERB_APP_KEY,
    wsHost: import.meta. env.VITE_REVERB_HOST,
    wsPort: import.meta.env. VITE_REVERB_PORT ??  80,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 443,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ??  'https') === 'https',
    enabledTransports: ['ws', 'wss'],
});
```

### Step 7: Install Backend Packages

```bash
# Role-based permissions
composer require spatie/laravel-permission

# Data Transfer Objects
composer require spatie/laravel-data

# Excel import/export
composer require maatwebsite/excel

# IDE helpers
composer require --dev barryvdh/laravel-ide-helper

# MongoDB (for analytics)
composer require mongodb/laravel-mongodb

# Queue monitoring
composer require laravel/horizon

# Production monitoring
composer require laravel/pulse

# Backup
composer require spatie/laravel-backup
```

### Step 8: Configure Databases

```env name=.env
# PostgreSQL (Primary)
DB_CONNECTION=pgsql
DB_HOST=127.0.0. 1
DB_PORT=5432
DB_DATABASE=substitutor
DB_USERNAME=substitutor
DB_PASSWORD=secret

# Redis (Cache & Queue)
CACHE_STORE=redis
QUEUE_CONNECTION=redis
SESSION_DRIVER=redis
REDIS_HOST=127. 0.0.1
REDIS_PORT=6379

# MongoDB (Analytics)
MONGO_DB_CONNECTION=mongodb
MONGO_DB_HOST=127.0. 0.1
MONGO_DB_PORT=27017
MONGO_DB_DATABASE=substitutor_analytics

# Reverb (WebSockets)
BROADCAST_CONNECTION=reverb
REVERB_APP_ID=substitutor
REVERB_APP_KEY=your-app-key
REVERB_APP_SECRET=your-app-secret
REVERB_HOST=localhost
REVERB_PORT=8080
REVERB_SCHEME=http

VITE_REVERB_APP_KEY="${REVERB_APP_KEY}"
VITE_REVERB_HOST="${REVERB_HOST}"
VITE_REVERB_PORT="${REVERB_PORT}"
VITE_REVERB_SCHEME="${REVERB_SCHEME}"
```

### Step 9: Generate IDE Helpers

```bash
# Generate helper files for better IDE autocomplete
php artisan ide-helper:generate
php artisan ide-helper:models --nowrite
php artisan ide-helper:meta
```

### Step 10: Directory Structure Setup

Create the following directory structure:

```bash
# Create backend directories
mkdir -p app/Actions/{Leave,Substitution,Attendance,Timetable}
mkdir -p app/Services/{SubstitutionEngine,LeaveService,TimetableService,NotificationService,MLBridge}
mkdir -p app/DTOs
mkdir -p app/Enums
mkdir -p app/Events
mkdir -p app/Listeners
mkdir -p app/Policies

# Create frontend directories
mkdir -p resources/js/types
mkdir -p resources/js/Components/{Leave,Attendance,Substitution,Timetable,Common,Layout}
mkdir -p resources/js/Pages/{Dashboard,Leave,Attendance,Substitution,Teachers,Timetable,Settings}
mkdir -p resources/js/hooks
mkdir -p resources/js/stores
mkdir -p resources/js/lib

# Create ML service directory (separate microservice)
mkdir -p ml-service/{app,trained_models}
mkdir -p ml-service/app/{api,models,services,schemas}

# Create Docker configs
mkdir -p docker
mkdir -p kubernetes
```

### Step 11: Create Base TypeScript Types

```typescript name=resources/js/types/index.d.ts
import { AxiosInstance } from 'axios';
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

declare global {
    interface Window {
        axios: AxiosInstance;
        Pusher: typeof Pusher;
        Echo: Echo;
    }
}

export interface User {
    id: string;
    name: string;
    email: string;
    email_verified_at: string | null;
    avatar_url: string | null;
    role: UserRole;
    teacher?: Teacher;
    created_at: string;
    updated_at: string;
}

export interface Teacher {
    id: string;
    user_id: string;
    school_id: string;
    employee_id: string;
    designation: string;
    department: string;
    max_periods_per_day: number;
    max_substitutions_per_day: number;
    max_substitutions_per_week: number;
    can_be_substitute: boolean;
    subjects: TeacherSubject[];
    user?: User;
}

export interface School {
    id: string;
    name: string;
    code: string;
    email: string;
    phone: string | null;
    address: string | null;
    is_active: boolean;
    settings: SchoolSettings;
}

export interface SchoolSettings {
    periods_per_day: number;
    working_days: number[];
    academic_session_start: string;
    academic_session_end: string;
}

export type UserRole = 
    | 'super_admin'
    | 'school_admin'
    | 'principal'
    | 'vice_principal'
    | 'hod'
    | 'attendance_incharge'
    | 'teacher';

export type PageProps<T extends Record<string, unknown> = Record<string, unknown>> = T & {
    auth: {
        user: User;
    };
    flash: {
        success?: string;
        error?: string;
    };
};
```

```typescript name=resources/js/types/models.ts
// Leave Management Types
export interface LeaveType {
    id: string;
    name: string;
    code: string;
    description: string | null;
    max_days_per_year: number;
    is_paid: boolean;
    requires_document: boolean;
    can_be_half_day: boolean;
    color_code: string;
}

export interface LeaveBalance {
    id: string;
    teacher_id: string;
    leave_type_id: string;
    leave_type: LeaveType;
    total_days: number;
    used_days: number;
    pending_days: number;
    remaining_days: number;
}

export interface LeaveApplication {
    id: string;
    teacher_id: string;
    teacher: Teacher;
    leave_type_id: string;
    leave_type: LeaveType;
    start_date: string;
    end_date: string;
    total_days: number;
    is_half_day: boolean;
    half_day_type: HalfDayType | null;
    reason: string;
    document_url: string | null;
    status: LeaveStatus;
    applied_at: string;
    approved_by: string | null;
    approver?: User;
    approved_at: string | null;
    rejection_reason: string | null;
    substitutions?: Substitution[];
}

export type LeaveStatus = 'pending' | 'approved' | 'rejected' | 'cancelled';
export type HalfDayType = 'first_half' | 'second_half';

// Attendance Types
export interface TeacherAttendance {
    id: string;
    teacher_id: string;
    teacher: Teacher;
    date: string;
    status: AttendanceStatus;
    half_day_type: HalfDayType | null;
    check_in_time: string | null;
    check_out_time: string | null;
    marked_by: string;
    marker?: User;
    remarks: string | null;
}

export type AttendanceStatus = 'present' | 'absent' | 'half_day' | 'late' | 'on_leave';

// Substitution Types
export interface Substitution {
    id: string;
    date: string;
    period_id: string;
    period: Period;
    class_section_id: string;
    class_section: ClassSection;
    subject_id: string;
    subject: Subject;
    original_teacher_id: string;
    original_teacher: Teacher;
    substitute_teacher_id: string;
    substitute_teacher: Teacher;
    status: SubstitutionStatus;
    reason_type: SubstitutionReasonType;
    leave_application_id: string | null;
    assignment_method: 'auto' | 'manual';
    ml_score: number | null;
    assigned_at: string | null;
    accepted_at: string | null;
    declined_at: string | null;
    decline_reason: string | null;
    completed_at: string | null;
    feedback_rating: number | null;
    topic_covered: string | null;
}

export type SubstitutionStatus = 
    | 'pending'
    | 'assigned'
    | 'accepted'
    | 'declined'
    | 'completed'
    | 'cancelled';

export type SubstitutionReasonType = 'leave' | 'absent' | 'emergency' | 'official_duty';

// Timetable Types
export interface Period {
    id: string;
    period_number: number;
    name: string;
    start_time: string;
    end_time: string;
    is_break: boolean;
}

export interface ClassSection {
    id: string;
    grade: string;
    section: string;
    display_name: string;
    room_number: string | null;
}

export interface Subject {
    id: string;
    name: string;
    code: string;
    category: 'core' | 'elective' | 'language' | 'practical';
    requires_lab: boolean;
    color_code: string;
}

export interface TeacherSubject {
    id: string;
    teacher_id: string;
    subject_id: string;
    subject: Subject;
    proficiency_level: 'primary' | 'secondary' | 'tertiary';
    can_teach_grades: string[];
}

export interface Timetable {
    id: string;
    class_section_id: string;
    class_section: ClassSection;
    subject_id: string;
    subject: Subject;
    teacher_id: string;
    teacher: Teacher;
    period_id: string;
    period: Period;
    day_of_week: number;
    room_number: string | null;
}

// API Response Types
export interface PaginatedResponse<T> {
    data: T[];
    links: {
        first: string;
        last: string;
        prev: string | null;
        next: string | null;
    };
    meta: {
        current_page: number;
        from: number;
        last_page: number;
        path: string;
        per_page: number;
        to: number;
        total: number;
    };
}

export interface ApiResponse<T> {
    success: boolean;
    data: T;
    message?: string;
}
```

### Step 12: Create Custom Hooks

```typescript name=resources/js/hooks/useAuth.ts
import { usePage } from '@inertiajs/react';
import type { PageProps, User, UserRole } from '@/types';

interface UseAuthReturn {
    user: User;
    isRole: (role: UserRole | UserRole[]) => boolean;
    hasPermission: (permission: string) => boolean;
    isTeacher: boolean;
    isPrincipal: boolean;
    isAttendanceIncharge: boolean;
}

export function useAuth(): UseAuthReturn {
    const { auth } = usePage<PageProps>(). props;
    const user = auth.user;

    const isRole = (role: UserRole | UserRole[]): boolean => {
        if (Array.isArray(role)) {
            return role. includes(user. role);
        }
        return user. role === role;
    };

    const hasPermission = (permission: string): boolean => {
        // Implement based on your permission system
        // This is a simplified version
        const rolePermissions: Record<UserRole, string[]> = {
            super_admin: ['*'],
            school_admin: ['*'],
            principal: [
                'leave. approve',
                'leave.reject',
                'leave.view_all',
                'attendance.view_all',
                'substitution.view_all',
                'substitution.assign_manual',
            ],
            vice_principal: [
                'leave.approve',
                'leave. view_all',
                'attendance.view_all',
                'substitution.view_all',
            ],
            hod: [
                'leave.view_department',
                'attendance.view_department',
                'substitution.view_department',
            ],
            attendance_incharge: [
                'attendance.mark',
                'attendance. update',
                'attendance.view_all',
            ],
            teacher: [
                'leave.apply',
                'leave.view_own',
                'attendance.view_own',
                'substitution.view_own',
                'substitution.accept',
                'substitution.decline',
            ],
        };

        const permissions = rolePermissions[user.role] || [];
        return permissions.includes('*') || permissions. includes(permission);
    };

    return {
        user,
        isRole,
        hasPermission,
        isTeacher: isRole('teacher'),
        isPrincipal: isRole(['principal', 'vice_principal']),
        isAttendanceIncharge: isRole('attendance_incharge'),
    };
}
```

```typescript name=resources/js/hooks/useWebSocket.ts
import { useEffect, useCallback } from 'react';
import { useAuth } from './useAuth';

interface WebSocketEvent<T = unknown> {
    data: T;
    type: string;
}

interface UseWebSocketOptions<T> {
    channel: string;
    event: string;
    callback: (data: T) => void;
    enabled?: boolean;
}

export function useWebSocket<T = unknown>({ 
    channel, 
    event, 
    callback,
    enabled = true 
}: UseWebSocketOptions<T>): void {
    const { user } = useAuth();

    const stableCallback = useCallback(callback, [callback]);

    useEffect(() => {
        if (!enabled || !user || !window.Echo) {
            return;
        }

        const isPrivate = channel.startsWith('private.');
        const channelName = channel.replace('private. ', '');

        const channelInstance = isPrivate
            ? window.Echo.private(channelName)
            : window. Echo. channel(channelName);

        channelInstance.listen(event, (e: WebSocketEvent<T>) => {
            stableCallback(e.data ??  (e as unknown as T));
        });

        return () => {
            channelInstance.stopListening(event);
            window.Echo.leave(channel);
        };
    }, [channel, event, stableCallback, user, enabled]);
}

// Specialized hooks for common events
export function useSubstitutionAlerts(
    callback: (substitution: Substitution) => void
): void {
    const { user } = useAuth();
    
    useWebSocket({
        channel: `private.teacher.${user.teacher?. id}`,
        event: 'SubstitutionAssigned',
        callback,
        enabled: !!user.teacher?. id,
    });
}

export function useLeaveStatusUpdates(
    callback: (leave: LeaveApplication) => void
): void {
    const { user } = useAuth();
    
    useWebSocket({
        channel: `private.teacher.${user.teacher?.id}`,
        event: 'LeaveStatusUpdated',
        callback,
        enabled: !!user.teacher?. id,
    });
}

import type { Substitution, LeaveApplication } from '@/types/models';
```

```typescript name=resources/js/hooks/useLeave.ts
import { useMemo, useCallback } from 'react';
import { router } from '@inertiajs/react';
import type { LeaveApplication, LeaveBalance, LeaveType, LeaveStatus } from '@/types/models';

interface UseLeaveProps {
    leaves: LeaveApplication[];
    balances: LeaveBalance[];
    leaveTypes: LeaveType[];
}

interface UseLeaveReturn {
    leaves: LeaveApplication[];
    balances: LeaveBalance[];
    leaveTypes: LeaveType[];
    pendingLeaves: LeaveApplication[];
    approvedLeaves: LeaveApplication[];
    pendingCount: number;
    canApplyLeave: (leaveTypeId: string, days: number) => boolean;
    getRemainingBalance: (leaveTypeId: string) => number;
    getLeavesByStatus: (status: LeaveStatus) => LeaveApplication[];
    applyLeave: (data: ApplyLeaveData) => void;
    cancelLeave: (leaveId: string) => void;
}

interface ApplyLeaveData {
    leave_type_id: string;
    start_date: string;
    end_date: string;
    is_half_day: boolean;
    half_day_type?: 'first_half' | 'second_half';
    reason: string;
    document?: File;
}

export function useLeave({ leaves, balances, leaveTypes }: UseLeaveProps): UseLeaveReturn {
    const pendingLeaves = useMemo(
        () => leaves.filter((l) => l.status === 'pending'),
        [leaves]
    );

    const approvedLeaves = useMemo(
        () => leaves.filter((l) => l.status === 'approved'),
        [leaves]
    );

    const pendingCount = pendingLeaves.length;

    const getRemainingBalance = useCallback((leaveTypeId: string): number => {
        const balance = balances.find((b) => b.leave_type_id === leaveTypeId);
        if (!balance) return 0;
        return balance.total_days - balance. used_days - balance.pending_days;
    }, [balances]);

    const canApplyLeave = useCallback((leaveTypeId: string, days: number): boolean => {
        return getRemainingBalance(leaveTypeId) >= days;
    }, [getRemainingBalance]);

    const getLeavesByStatus = useCallback((status: LeaveStatus): LeaveApplication[] => {
        return leaves. filter((l) => l.status === status);
    }, [leaves]);

    const applyLeave = useCallback((data: ApplyLeaveData): void => {
        router.post('/leaves', data, {
            forceFormData: !!data.document,
        });
    }, []);

    const cancelLeave = useCallback((leaveId: string): void => {
        router.delete(`/leaves/${leaveId}`);
    }, []);

    return {
        leaves,
        balances,
        leaveTypes,
        pendingLeaves,
        approvedLeaves,
        pendingCount,
        canApplyLeave,
        getRemainingBalance,
        getLeavesByStatus,
        applyLeave,
        cancelLeave,
    };
}
```

### Step 13: Create Zustand Store

```typescript name=resources/js/stores/notificationStore.ts
import { create } from 'zustand';

export interface Notification {
    id: string;
    type: 'success' | 'error' | 'warning' | 'info';
    title: string;
    message: string;
    duration?: number;
    createdAt: Date;
}

interface NotificationState {
    notifications: Notification[];
    addNotification: (notification: Omit<Notification, 'id' | 'createdAt'>) => void;
    removeNotification: (id: string) => void;
    clearAll: () => void;
}

export const useNotificationStore = create<NotificationState>((set) => ({
    notifications: [],
    
    addNotification: (notification) => {
        const id = crypto.randomUUID();
        const newNotification: Notification = {
            ... notification,
            id,
            createdAt: new Date(),
        };

        set((state) => ({
            notifications: [... state.notifications, newNotification],
        }));

        // Auto-remove after duration (default 5 seconds)
        const duration = notification.duration ??  5000;
        if (duration > 0) {
            setTimeout(() => {
                set((state) => ({
                    notifications: state.notifications. filter((n) => n. id !== id),
                }));
            }, duration);
        }
    },

    removeNotification: (id) => {
        set((state) => ({
            notifications: state.notifications.filter((n) => n.id !== id),
        }));
    },

    clearAll: () => {
        set({ notifications: [] });
    },
}));
```

```typescript name=resources/js/stores/uiStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface UIState {
    sidebarCollapsed: boolean;
    theme: 'light' | 'dark' | 'system';
    toggleSidebar: () => void;
    setSidebarCollapsed: (collapsed: boolean) => void;
    setTheme: (theme: 'light' | 'dark' | 'system') => void;
}

export const useUIStore = create<UIState>()(
    persist(
        (set) => ({
            sidebarCollapsed: false,
            theme: 'system',
            
            toggleSidebar: () => {
                set((state) => ({ sidebarCollapsed: !state.sidebarCollapsed }));
            },
            
            setSidebarCollapsed: (collapsed) => {
                set({ sidebarCollapsed: collapsed });
            },
            
            setTheme: (theme) => {
                set({ theme });
            },
        }),
        {
            name: 'substitutor-ui-storage',
        }
    )
);
```

### Step 14: Verify Installation

Run these commands to ensure everything is set up correctly:

```bash
# Type check
npm run build

# Or just check types without building
npx tsc --noEmit

# Run development servers
# Terminal 1: Laravel
php artisan serve

# Terminal 2: Vite
npm run dev

# Terminal 3: Reverb (WebSockets)
php artisan reverb:start

# Terminal 4: Queue worker (optional for development)
php artisan queue:listen
```

---

## 📁 Project Structure

```
substitutor/
├── app/
│   ├── Actions/                    # Single-purpose action classes
│   │   ├── Leave/
│   │   │   ├── ApplyLeaveAction.php
│   │   │   ├── ApproveLeaveAction. php
│   │   │   ├── RejectLeaveAction. php
│   │   │   └── CancelLeaveAction.php
│   │   ├── Substitution/
│   │   │   ├── FindSubstituteAction.php
│   │   │   ├── AssignSubstituteAction. php
│   │   │   ├── ReassignSubstituteAction.php
│   │   │   └── CancelSubstitutionAction.php
│   │   ├── Attendance/
│   │   │   ├── MarkAttendanceAction.php
│   │   │   └── UpdateAttendanceAction. php
│   │   └── Timetable/
│   │       ├── CreateTimetableAction. php
│   │       └── UpdateTimetableAction.php
│   │
│   ├── Models/                     # Eloquent models
│   │   ├── School.php
│   │   ├── User.php
│   │   ├── Teacher.php
│   │   ├── TeacherSubject. php
│   │   ├── ClassSection.php
│   │   ├── Subject.php
│   │   ├── Period.php
│   │   ├── Timetable.php
│   │   ├── LeaveType.php
│   │   ├── LeaveBalance.php
│   │   ├── LeaveApplication.php
│   │   ├── TeacherAttendance.php
│   │   ├── Substitution.php
│   │   ├── SubstitutionRule.php
│   │   └── AcademicSession.php
│   │
│   ├── Enums/                      # PHP Enums
│   │   ├── UserRole.php
│   │   ├── LeaveStatus. php
│   │   ├── AttendanceStatus.php
│   │   ├── HalfDayType.php
│   │   └── SubstitutionStatus.php
│   │
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Auth/
│   │   │   ├── Dashboard/
│   │   │   ├── Leave/
│   │   │   ├── Attendance/
│   │   │   ├── Substitution/
│   │   │   ├── Timetable/
│   │   │   ├── Teacher/
│   │   │   └── Settings/
│   │   ├── Middleware/
│   │   │   ├── EnsureSchoolIsActive.php
│   │   │   ├── EnsureValidAcademicSession. php
│   │   │   └── TrackUserActivity.php
│   │   └── Requests/
│   │       ├── Leave/
│   │       ├── Attendance/
│   │       └── Substitution/
│   │
│   ├── Services/                   # Business logic services
│   │   ├── SubstitutionEngine/
│   │   │   ├── SubstitutionService.php
│   │   │   ├── CandidateFinder.php
│   │   │   ├── WorkloadCalculator.php
│   │   │   ├── TeacherMatcher.php
│   │   │   └── FairnessChecker.php
│   │   ├── LeaveService/
│   │   │   ├── LeaveBalanceService.php
│   │   │   └── LeaveValidationService.php
│   │   ├── TimetableService/
│   │   │   └── TimetableParser.php
│   │   ├── NotificationService/
│   │   │   └── MultiChannelNotifier.php
│   │   └── MLBridge/
│   │       ├── PredictionService.php
│   │       └── ModelTrainingService.php
│   │
│   ├── Jobs/                       # Queue jobs
│   │   ├── ProcessSubstitutionJob.php
│   │   ├── SendLeaveNotificationJob.php
│   │   ├── SendSubstitutionAlertJob.php
│   │   ├── SyncMLTrainingDataJob.php
│   │   └── GenerateDailyReportJob.php
│   │
│   ├── Events/                     # Broadcast events
│   │   ├── LeaveApplied.php
│   │   ├── LeaveApproved.php
│   │   ├── LeaveRejected.php
│   │   ├── TeacherMarkedAbsent.php
│   │   ├── SubstitutionAssigned.php
│   │   └── SubstitutionCancelled.php
│   │
│   ├── Listeners/
│   │   ├── TriggerSubstitutionOnLeaveApproval.php
│   │   ├── NotifyTeacherOnSubstitution.php
│   │   └── LogActivityListener.php
│   │
│   ├── Notifications/
│   │   ├── LeaveStatusNotification.php
│   │   ├── SubstitutionAlertNotification.php
│   │   └── DailyScheduleNotification.php
│   │
│   ├── Policies/                   # Authorization policies
│   │   ├── LeaveApplicationPolicy.php
│   │   ├── SubstitutionPolicy. php
│   │   └── TeacherPolicy.php
│   │
│   └── DTOs/                       # Data Transfer Objects
│       ├── LeaveApplicationDTO.php
│       ├── SubstitutionRequestDTO.php
│       └── TeacherWorkloadDTO.php
│
├── resources/
│   └── js/
│       ├── app.tsx                 # React entry point
│       ├── bootstrap.ts            # Axios, Echo setup
│       ├── types/                  # TypeScript types
│       │   ├── index.d.ts
│       │   ├── models.ts
│       │   └── api.ts
│       ├── Components/
│       │   ├── ui/                 # Shadcn components
│       │   ├── Layout/
│       │   │   ├── AppLayout.tsx
│       │   │   ├── Sidebar.tsx
│       │   │   ├── Header. tsx
│       │   │   └── Navigation.tsx
│       │   ├── Leave/
│       │   │   ├── LeaveForm.tsx
│       │   │   ├── LeaveCard.tsx
│       │   │   ├── LeaveCalendar.tsx
│       │   │   └── LeaveApprovalDialog.tsx
│       │   ├── Attendance/
│       │   │   ├── AttendanceMarker.tsx
│       │   │   ├── AttendanceGrid.tsx
│       │   │   └── HalfDaySelector. tsx
│       │   ├── Substitution/
│       │   │   ├── SubstitutionCard.tsx
│       │   │   ├── SubstitutionTimeline.tsx
│       │   │   └── TeacherWorkloadChart.tsx
│       │   └── Common/
│       │       ├── DataTable.tsx
│       │       ├── StatusBadge.tsx
│       │       ├── ConfirmDialog.tsx
│       │       └── LoadingSpinner.tsx
│       ├── Pages/
│       │   ├── Auth/
│       │   ├── Dashboard/
│       │   ├── Leave/
│       │   ├── Attendance/
│       │   ├── Substitution/
│       │   ├── Teachers/
│       │   ├── Timetable/
│       │   └── Settings/
│       ├── hooks/
│       │   ├── useAuth.ts
│       │   ├── useLeave.ts
│       │   ├── useSubstitution.ts
│       │   ├── useWebSocket.ts
│       │   └── usePermissions.ts
│       ├── stores/
│       │   ├── notificationStore.ts
│       │   └── uiStore. ts
│       └── lib/
│           ├── utils.ts
│           ├── api.ts
│           └── constants.ts
│
├── database/
│   ├── migrations/
│   └── seeders/
│
├── routes/
│   ├── web.php                     # Inertia routes
│   ├── api.php                     # Mobile/external API
│   └── channels.php                # WebSocket channels
│
├── ml-service/                     # Python ML microservice
│   ├── app/
│   │   ├── main.py
│   │   ├── api/
│   │   ├── models/
│   │   ├── services/
│   │   └── schemas/
│   ├── trained_models/
│   ├── requirements.txt
│   └── Dockerfile
│
├── docker/
│   ├── Dockerfile
│   ├── php. ini
│   └── nginx.conf
│
├── . github/
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── deploy-staging.yml
│   │   └── deploy-production.yml
│   └── copilot-instructions.md
│
├── docker-compose.yml
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── tsconfig.json
└── README.md
```

---

## 🗃️ Database Schema

### Core Tables

#### schools
```sql
CREATE TABLE schools (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    code VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    address TEXT,
    city VARCHAR(100),
    state VARCHAR(100),
    country VARCHAR(100) DEFAULT 'India',
    postal_code VARCHAR(20),
    logo_url VARCHAR(500),
    settings JSONB DEFAULT '{}',
    is_active BOOLEAN DEFAULT true,
    subscription_plan VARCHAR(50) DEFAULT 'free',
    subscription_expires_at TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### users
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL,
    email_verified_at TIMESTAMP,
    password VARCHAR(255) NOT NULL,
    phone VARCHAR(20),
    avatar_url VARCHAR(500),
    is_active BOOLEAN DEFAULT true,
    last_login_at TIMESTAMP,
    remember_token VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(school_id, email)
);
```

#### teachers
```sql
CREATE TABLE teachers (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    employee_id VARCHAR(50) NOT NULL,
    designation VARCHAR(100),
    department VARCHAR(100),
    qualification TEXT,
    date_of_joining DATE NOT NULL,
    experience_years INTEGER DEFAULT 0,
    max_periods_per_day INTEGER DEFAULT 6,
    max_periods_per_week INTEGER DEFAULT 30,
    max_substitutions_per_day INTEGER DEFAULT 2,
    max_substitutions_per_week INTEGER DEFAULT 6,
    is_class_teacher BOOLEAN DEFAULT false,
    class_teacher_of UUID REFERENCES class_sections(id),
    can_be_substitute BOOLEAN DEFAULT true,
    specializations JSONB DEFAULT '[]',
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(school_id, employee_id)
);
```

#### teacher_subjects (Expertise mapping)
```sql
CREATE TABLE teacher_subjects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    teacher_id UUID REFERENCES teachers(id) ON DELETE CASCADE,
    subject_id UUID REFERENCES subjects(id) ON DELETE CASCADE,
    proficiency_level VARCHAR(20) DEFAULT 'primary', -- primary, secondary, tertiary
    can_teach_grades JSONB DEFAULT '[]', -- [6, 7, 8, 9, 10]
    is_certified BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(teacher_id, subject_id)
);
```

#### class_sections
```sql
CREATE TABLE class_sections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    academic_session_id UUID REFERENCES academic_sessions(id),
    grade VARCHAR(20) NOT NULL, -- '6', '7', '8', '9', '10', '11', '12'
    section VARCHAR(10) NOT NULL, -- 'A', 'B', 'C'
    display_name VARCHAR(50), -- '6-A', 'X-B'
    room_number VARCHAR(20),
    capacity INTEGER DEFAULT 40,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(school_id, academic_session_id, grade, section)
);
```

#### subjects
```sql
CREATE TABLE subjects (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    code VARCHAR(20) NOT NULL,
    category VARCHAR(50), -- 'core', 'elective', 'language', 'practical'
    requires_lab BOOLEAN DEFAULT false,
    min_periods_per_week INTEGER DEFAULT 1,
    max_periods_per_week INTEGER DEFAULT 10,
    color_code VARCHAR(7), -- For UI display
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(school_id, code)
);
```

#### periods
```sql
CREATE TABLE periods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    period_number INTEGER NOT NULL, -- 1, 2, 3... 
    name VARCHAR(50), -- 'Period 1', 'Lunch Break'
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    is_break BOOLEAN DEFAULT false,
    day_of_week INTEGER, -- 1-7 (Monday-Sunday), NULL for all days
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(school_id, period_number, day_of_week)
);
```

#### timetables
```sql
CREATE TABLE timetables (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    academic_session_id UUID REFERENCES academic_sessions(id),
    class_section_id UUID REFERENCES class_sections(id) ON DELETE CASCADE,
    subject_id UUID REFERENCES subjects(id) ON DELETE CASCADE,
    teacher_id UUID REFERENCES teachers(id) ON DELETE CASCADE,
    period_id UUID REFERENCES periods(id) ON DELETE CASCADE,
    day_of_week INTEGER NOT NULL, -- 1-7
    room_number VARCHAR(20),
    is_active BOOLEAN DEFAULT true,
    effective_from DATE,
    effective_until DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(class_section_id, period_id, day_of_week, effective_from)
);
```

### Leave Management Tables

#### leave_types
```sql
CREATE TABLE leave_types (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL, -- 'Casual Leave', 'Sick Leave'
    code VARCHAR(20) NOT NULL,
    description TEXT,
    max_days_per_year INTEGER,
    is_paid BOOLEAN DEFAULT true,
    requires_document BOOLEAN DEFAULT false,
    min_days_before_apply INTEGER DEFAULT 0, -- For planned leaves
    can_be_half_day BOOLEAN DEFAULT true,
    carry_forward BOOLEAN DEFAULT false,
    max_carry_forward_days INTEGER DEFAULT 0,
    color_code VARCHAR(7),
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(school_id, code)
);
```

#### leave_balances
```sql
CREATE TABLE leave_balances (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    teacher_id UUID REFERENCES teachers(id) ON DELETE CASCADE,
    leave_type_id UUID REFERENCES leave_types(id) ON DELETE CASCADE,
    academic_session_id UUID REFERENCES academic_sessions(id),
    total_days DECIMAL(4,1) NOT NULL,
    used_days DECIMAL(4,1) DEFAULT 0,
    pending_days DECIMAL(4,1) DEFAULT 0, -- Leaves applied but not yet taken
    carried_forward_days DECIMAL(4,1) DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(teacher_id, leave_type_id, academic_session_id)
);
```

#### leave_applications
```sql
CREATE TABLE leave_applications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    teacher_id UUID REFERENCES teachers(id) ON DELETE CASCADE,
    leave_type_id UUID REFERENCES leave_types(id),
    academic_session_id UUID REFERENCES academic_sessions(id),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    total_days DECIMAL(4,1) NOT NULL,
    is_half_day BOOLEAN DEFAULT false,
    half_day_type VARCHAR(20), -- 'first_half', 'second_half'
    reason TEXT NOT NULL,
    document_url VARCHAR(500),
    status VARCHAR(20) DEFAULT 'pending', -- pending, approved, rejected, cancelled
    applied_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    approved_by UUID REFERENCES users(id),
    approved_at TIMESTAMP,
    rejection_reason TEXT,
    cancelled_at TIMESTAMP,
    cancellation_reason TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Attendance Tables

#### teacher_attendances
```sql
CREATE TABLE teacher_attendances (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    teacher_id UUID REFERENCES teachers(id) ON DELETE CASCADE,
    date DATE NOT NULL,
    status VARCHAR(20) NOT NULL, -- 'present', 'absent', 'half_day', 'late', 'on_leave'
    half_day_type VARCHAR(20), -- 'first_half', 'second_half' (NULL if full day)
    check_in_time TIME,
    check_out_time TIME,
    marked_by UUID REFERENCES users(id),
    marked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    leave_application_id UUID REFERENCES leave_applications(id),
    remarks TEXT,
    is_auto_marked BOOLEAN DEFAULT false, -- If marked by system (biometric, etc.)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(teacher_id, date)
);
```

### Substitution Tables

#### substitution_rules
```sql
CREATE TABLE substitution_rules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    name VARCHAR(100) NOT NULL,
    priority INTEGER DEFAULT 1,
    rule_type VARCHAR(50) NOT NULL, -- 'subject_match', 'workload', 'fairness', 'exclusion'
    conditions JSONB NOT NULL,
    weight INTEGER DEFAULT 10, -- For scoring
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### substitutions
```sql
CREATE TABLE substitutions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    school_id UUID REFERENCES schools(id) ON DELETE CASCADE,
    date DATE NOT NULL,
    period_id UUID REFERENCES periods(id),
    class_section_id UUID REFERENCES class_sections(id),
    subject_id UUID REFERENCES subjects(id),
    original_teacher_id UUID REFERENCES teachers(id),
    substitute_teacher_id UUID REFERENCES teachers(id),
    status VARCHAR(20) DEFAULT 'pending', -- pending, assigned, accepted, declined, completed, cancelled
    reason_type VARCHAR(50), -- 'leave', 'absent', 'emergency', 'official_duty'
    leave_application_id UUID REFERENCES leave_applications(id),
    attendance_id UUID REFERENCES teacher_attendances(id),
    assignment_method VARCHAR(20) DEFAULT 'auto', -- 'auto', 'manual'
    ml_score DECIMAL(5,2), -- Score from ML model
    assigned_by UUID REFERENCES users(id),
    assigned_at TIMESTAMP,
    accepted_at TIMESTAMP,
    declined_at TIMESTAMP,
    decline_reason TEXT,
    completed_at TIMESTAMP,
    feedback_rating INTEGER, -- 1-5
    feedback_notes TEXT,
    lesson_plan_url VARCHAR(500),
    topic_covered TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### substitution_candidates (Audit trail)
```sql
CREATE TABLE substitution_candidates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    substitution_id UUID REFERENCES substitutions(id) ON DELETE CASCADE,
    teacher_id UUID REFERENCES teachers(id),
    rank INTEGER NOT NULL,
    total_score DECIMAL(6,2) NOT NULL,
    score_breakdown JSONB NOT NULL, -- {"subject_match": 40, "workload": 30, ... }
    was_selected BOOLEAN DEFAULT false,
    decline_reason TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 🔐 User Roles & Permissions

### Roles (Using Spatie Laravel Permission)

```php
// Roles
enum UserRole: string
{
    case SUPER_ADMIN = 'super_admin';      // Platform level
    case SCHOOL_ADMIN = 'school_admin';     // School owner/admin
    case PRINCIPAL = 'principal';           // School principal
    case VICE_PRINCIPAL = 'vice_principal'; // Vice principal
    case HOD = 'hod';                       // Head of Department
    case ATTENDANCE_INCHARGE = 'attendance_incharge';
    case TEACHER = 'teacher';
}

// Permissions
$permissions = [
    // Leave permissions
    'leave. apply',
    'leave. cancel_own',
    'leave.view_own',
    'leave.view_department',
    'leave.view_all',
    'leave. approve',
    'leave.reject',
    
    // Attendance permissions
    'attendance.view_own',
    'attendance.view_all',
    'attendance.mark',
    'attendance. update',
    
    // Substitution permissions
    'substitution.view_own',
    'substitution.view_all',
    'substitution.accept',
    'substitution.decline',
    'substitution. assign_manual',
    'substitution.reassign',
    'substitution.cancel',
    
    // Teacher management
    'teacher. view',
    'teacher. create',
    'teacher.update',
    'teacher.delete',
    
    // Timetable
    'timetable.view',
    'timetable.create',
    'timetable.update',
    
    // Reports
    'reports.view',
    'reports.export',
    
    // Settings
    'settings. view',
    'settings.update',
];
```

---

## 📝 Coding Standards & Conventions

### PHP/Laravel Conventions

#### Naming Conventions
```php
// Models - Singular, PascalCase
class LeaveApplication extends Model {}
class TeacherAttendance extends Model {}

// Controllers - Plural resource name + Controller
class LeaveApplicationsController extends Controller {}

// Actions - Verb + Noun + Action
class ApplyLeaveAction {}
class AssignSubstituteAction {}

// Services - Noun + Service
class SubstitutionService {}
class LeaveBalanceService {}

// Jobs - Verb + Noun + Job
class ProcessSubstitutionJob {}
class SendLeaveNotificationJob {}

// Events - Past tense verb
class LeaveApplied {}
class SubstitutionAssigned {}

// Requests - Verb + Noun + Request
class ApplyLeaveRequest {}
class MarkAttendanceRequest {}

// Enums - Singular, PascalCase
enum LeaveStatus: string {}
enum AttendanceStatus: string {}
```

#### Model Best Practices
```php
<? php

namespace App\Models;

use App\Enums\LeaveStatus;
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;

class LeaveApplication extends Model
{
    use HasFactory, HasUuids, SoftDeletes;

    protected $fillable = [
        'school_id',
        'teacher_id',
        'leave_type_id',
        'start_date',
        'end_date',
        'total_days',
        'is_half_day',
        'half_day_type',
        'reason',
        'status',
    ];

    protected $casts = [
        'start_date' => 'date',
        'end_date' => 'date',
        'total_days' => 'decimal:1',
        'is_half_day' => 'boolean',
        'status' => LeaveStatus::class,
        'applied_at' => 'datetime',
        'approved_at' => 'datetime',
    ];

    // Always define relationships with return types
    public function teacher(): BelongsTo
    {
        return $this->belongsTo(Teacher::class);
    }

    public function leaveType(): BelongsTo
    {
        return $this->belongsTo(LeaveType::class);
    }

    public function substitutions(): HasMany
    {
        return $this->hasMany(Substitution::class);
    }

    public function approvedBy(): BelongsTo
    {
        return $this->belongsTo(User::class, 'approved_by');
    }

    // Scopes
    public function scopePending($query)
    {
        return $query->where('status', LeaveStatus::PENDING);
    }

    public function scopeApproved($query)
    {
        return $query->where('status', LeaveStatus::APPROVED);
    }

    public function scopeForDateRange($query, $startDate, $endDate)
    {
        return $query->where('start_date', '<=', $endDate)
                     ->where('end_date', '>=', $startDate);
    }

    // Accessors
    public function getIsUpcomingAttribute(): bool
    {
        return $this->start_date->isFuture();
    }
}
```

#### Action Classes Pattern
```php
<? php

namespace App\Actions\Leave;

use App\DTOs\LeaveApplicationDTO;
use App\Events\LeaveApplied;
use App\Models\LeaveApplication;
use App\Models\Teacher;
use App\Services\LeaveService\LeaveBalanceService;
use Illuminate\Support\Facades\DB;

class ApplyLeaveAction
{
    public function __construct(
        private LeaveBalanceService $balanceService
    ) {}

    public function execute(Teacher $teacher, LeaveApplicationDTO $dto): LeaveApplication
    {
        return DB::transaction(function () use ($teacher, $dto) {
            // Validate leave balance
            $this->balanceService->validateSufficientBalance(
                $teacher,
                $dto->leaveTypeId,
                $dto->totalDays
            );

            // Create leave application
            $leave = LeaveApplication::create([
                'school_id' => $teacher->school_id,
                'teacher_id' => $teacher->id,
                'leave_type_id' => $dto->leaveTypeId,
                'academic_session_id' => $dto->academicSessionId,
                'start_date' => $dto->startDate,
                'end_date' => $dto->endDate,
                'total_days' => $dto->totalDays,
                'is_half_day' => $dto->isHalfDay,
                'half_day_type' => $dto->halfDayType,
                'reason' => $dto->reason,
                'document_url' => $dto->documentUrl,
                'status' => LeaveStatus::PENDING,
                'applied_at' => now(),
            ]);

            // Update pending balance
            $this->balanceService->addPendingDays(
                $teacher,
                $dto->leaveTypeId,
                $dto->totalDays
            );

            // Dispatch event
            event(new LeaveApplied($leave));

            return $leave;
        });
    }
}
```

#### Controller Pattern
```php
<? php

namespace App\Http\Controllers\Leave;

use App\Actions\Leave\ApplyLeaveAction;
use App\Actions\Leave\CancelLeaveAction;
use App\DTOs\LeaveApplicationDTO;
use App\Http\Controllers\Controller;
use App\Http\Requests\Leave\ApplyLeaveRequest;
use App\Http\Resources\LeaveApplicationResource;
use App\Models\LeaveApplication;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Inertia\Inertia;
use Inertia\Response;

class LeaveApplicationsController extends Controller
{
    public function index(Request $request): Response
    {
        $leaves = LeaveApplication::query()
            ->where('teacher_id', $request->user()->teacher->id)
            ->with(['leaveType', 'approvedBy'])
            ->latest('applied_at')
            ->paginate(15);

        return Inertia::render('Leave/Index', [
            'leaves' => LeaveApplicationResource::collection($leaves),
            'leaveBalances' => $request->user()->teacher->leaveBalances,
        ]);
    }

    public function store(
        ApplyLeaveRequest $request,
        ApplyLeaveAction $action
    ): RedirectResponse {
        $dto = LeaveApplicationDTO::fromRequest($request);
        
        $leave = $action->execute(
            $request->user()->teacher,
            $dto
        );

        return redirect()
            ->route('leaves.show', $leave)
            ->with('success', 'Leave application submitted successfully.');
    }

    public function show(LeaveApplication $leave): Response
    {
        $this->authorize('view', $leave);

        return Inertia::render('Leave/Show', [
            'leave' => new LeaveApplicationResource($leave->load([
                'teacher. user',
                'leaveType',
                'substitutions. substituteTeacher. user',
            ])),
        ]);
    }
}
```

### TypeScript/React Conventions

#### Component Pattern
```tsx
// Components/Leave/LeaveForm.tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { router } from '@inertiajs/react';
import { Button } from '@/Components/ui/button';
import { Calendar } from '@/Components/ui/calendar';
import {
    Form,
    FormControl,
    FormField,
    FormItem,
    FormLabel,
    FormMessage,
} from '@/Components/ui/form';
import {
    Select,
    SelectContent,
    SelectItem,
    SelectTrigger,
    SelectValue,
} from '@/Components/ui/select';
import { Textarea } from '@/Components/ui/textarea';
import { Switch } from '@/Components/ui/switch';
import type { LeaveType } from '@/types/models';

const leaveFormSchema = z.object({
    leaveTypeId: z. string(). uuid('Please select a leave type'),
    startDate: z.date({ required_error: 'Start date is required' }),
    endDate: z.date({ required_error: 'End date is required' }),
    isHalfDay: z.boolean(). default(false),
    halfDayType: z.enum(['first_half', 'second_half']).optional(),
    reason: z.string().min(10, 'Please provide a detailed reason'),
}). refine(
    (data) => data.endDate >= data.startDate,
    { message: 'End date must be after start date', path: ['endDate'] }
);

type LeaveFormValues = z.infer<typeof leaveFormSchema>;

interface LeaveFormProps {
    leaveTypes: LeaveType[];
    onSuccess?: () => void;
}

export function LeaveForm({ leaveTypes, onSuccess }: LeaveFormProps) {
    const form = useForm<LeaveFormValues>({
        resolver: zodResolver(leaveFormSchema),
        defaultValues: {
            isHalfDay: false,
            reason: '',
        },
    });

    const isHalfDay = form.watch('isHalfDay');

    const onSubmit = (values: LeaveFormValues) => {
        router.post('/leaves', values, {
            onSuccess: () => {
                form.reset();
                onSuccess?.();
            },
        });
    };

      return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-6">
        <FormField
          control={form.control}
          name="leaveTypeId"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Leave Type</FormLabel>
              <Select onValueChange={field.onChange} defaultValue={field.value}>
                <FormControl>
                  <SelectTrigger>
                    <SelectValue placeholder="Select leave type" />
                  </SelectTrigger>
                </FormControl>
                <SelectContent>
                  {leaveTypes.map((type) => (
                    <SelectItem key={type.id} value={type.id}>
                      {type.name}
                    </SelectItem>
                  ))}
                </SelectContent>
              </Select>
              <FormMessage />
            </FormItem>
          )}
        />

        {/* Date pickers, half-day toggle, reason textarea...  */}

        <Button type="submit" disabled={form.formState.isSubmitting}>
          {form. formState.isSubmitting ? 'Submitting...' : 'Apply Leave'}
        </Button>
      </form>
    </Form>
  );
}
```

#### Custom Hooks Pattern
```typescript
// hooks/useLeave.ts
import { useMemo } from 'react';
import { usePage } from '@inertiajs/react';
import type { LeaveApplication, LeaveBalance, LeaveType } from '@/types/models';

interface UseLeaveReturn {
  leaves: LeaveApplication[];
  balances: LeaveBalance[];
  leaveTypes: LeaveType[];
  pendingCount: number;
  canApplyLeave: (leaveTypeId: string, days: number) => boolean;
  getRemainingBalance: (leaveTypeId: string) => number;
}

export function useLeave(): UseLeaveReturn {
  const { leaves, balances, leaveTypes } = usePage(). props as {
    leaves: LeaveApplication[];
    balances: LeaveBalance[];
    leaveTypes: LeaveType[];
  };

  const pendingCount = useMemo(
    () => leaves.filter((l) => l.status === 'pending'). length,
    [leaves]
  );

  const getRemainingBalance = (leaveTypeId: string): number => {
    const balance = balances.find((b) => b. leaveTypeId === leaveTypeId);
    if (!balance) return 0;
    return balance.totalDays - balance.usedDays - balance.pendingDays;
  };

  const canApplyLeave = (leaveTypeId: string, days: number): boolean => {
    return getRemainingBalance(leaveTypeId) >= days;
  };

  return {
    leaves,
    balances,
    leaveTypes,
    pendingCount,
    canApplyLeave,
    getRemainingBalance,
  };
}
```

#### WebSocket Hook
```typescript
// hooks/useWebSocket.ts
import { useEffect, useCallback } from 'react';
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';
import { useAuth } from './useAuth';

declare global {
  interface Window {
    Pusher: typeof Pusher;
    Echo: Echo;
  }
}

interface UseWebSocketOptions {
  channel: string;
  event: string;
  callback: (data: unknown) => void;
}

export function useWebSocket({ channel, event, callback }: UseWebSocketOptions) {
  const { user } = useAuth();

  useEffect(() => {
    if (!user || !window.Echo) return;

    const channelInstance = channel.startsWith('private.')
      ? window.Echo.private(channel. replace('private.', ''))
      : window.Echo.channel(channel);

    channelInstance.listen(event, callback);

    return () => {
      channelInstance.stopListening(event);
      window.Echo.leave(channel);
    };
  }, [channel, event, callback, user]);
}

// Usage example
export function useSubstitutionAlerts() {
  const { user } = useAuth();
  const [alerts, setAlerts] = useState<SubstitutionAlert[]>([]);

  const handleNewSubstitution = useCallback((data: SubstitutionAlert) => {
    setAlerts((prev) => [data, ...prev]);
    toast.info(`New substitution: ${data.classSection} - Period ${data.period}`);
  }, []);

  useWebSocket({
    channel: `private.teacher.${user?.teacher?.id}`,
    event: 'SubstitutionAssigned',
    callback: handleNewSubstitution,
  });

  return alerts;
}
```

---
# 🧮 Substitution Algorithm

### Core Logic
```php
<?php

namespace App\Services\SubstitutionEngine;

use App\Models\Teacher;
use App\Models\Timetable;
use App\Models\Substitution;
use App\DTOs\SubstitutionRequestDTO;
use Illuminate\Support\Collection;

class SubstitutionService
{
    public function __construct(
        private CandidateFinder $candidateFinder,
        private TeacherMatcher $matcher,
        private WorkloadCalculator $workloadCalculator,
        private FairnessChecker $fairnessChecker,
        private ? PredictionService $mlService = null
    ) {}

    public function findBestSubstitute(SubstitutionRequestDTO $request): ?Teacher
    {
        // Step 1: Find all available candidates
        $candidates = $this->candidateFinder->findAvailable(
            $request->schoolId,
            $request->date,
            $request->periodId
        );

        // Step 2: Filter out excluded teachers
        $candidates = $this->filterExcluded($candidates, $request);

        if ($candidates->isEmpty()) {
            return null;
        }

        // Step 3: Score each candidate
        $scoredCandidates = $this->scoreCandidates($candidates, $request);

        // Step 4: Apply ML scoring if available
        if ($this->mlService) {
            $scoredCandidates = $this->mlService->enhanceScores($scoredCandidates, $request);
        }

        // Step 5: Return best candidate
        return $scoredCandidates
            ->sortByDesc('total_score')
            ->first()['teacher'];
    }

    private function scoreCandidates(Collection $candidates, SubstitutionRequestDTO $request): Collection
    {
        return $candidates->map(function (Teacher $teacher) use ($request) {
            $scores = [
                'subject_match' => $this->matcher->getSubjectMatchScore($teacher, $request->subjectId),
                'workload' => $this->workloadCalculator->getDailyWorkloadScore($teacher, $request->date),
                'weekly_balance' => $this->workloadCalculator->getWeeklyBalanceScore($teacher, $request->date),
                'class_familiarity' => $this->matcher->getClassFamiliarityScore($teacher, $request->classSectionId),
                'fairness' => $this->fairnessChecker->getFairnessScore($teacher),
            ];

            // Apply weights
            $weights = config('substitutor.scoring_weights');
            $totalScore = collect($scores)
                ->map(fn ($score, $key) => $score * ($weights[$key] ??  10))
                ->sum();

            return [
                'teacher' => $teacher,
                'scores' => $scores,
                'total_score' => $totalScore,
            ];
        });
    }

    private function filterExcluded(Collection $candidates, SubstitutionRequestDTO $request): Collection
    {
        return $candidates->filter(function (Teacher $teacher) use ($request) {
            // Exclude if already has class at same time
            if ($this->hasClassAtTime($teacher, $request->date, $request->periodId)) {
                return false;
            }

            // Exclude if on leave
            if ($this->isOnLeave($teacher, $request->date)) {
                return false;
            }

            // Exclude if exceeded daily limit
            if ($this->exceededDailyLimit($teacher, $request->date)) {
                return false;
            }

            // Exclude if has special exemption
            if ($teacher->hasExemption()) {
                return false;
            }

            return true;
        });
    }
}
```

### Scoring Weights Configuration
```php
// config/substitutor. php
return [
    'scoring_weights' => [
        'subject_match' => 40,      // Same subject expertise
        'workload' => 25,           // Current day workload
        'weekly_balance' => 15,     // Weekly substitution count
        'class_familiarity' => 10,  // Has taught this class before
        'fairness' => 10,           // Overall fairness score
    ],

    'limits' => [
        'max_substitutions_per_day' => 2,
        'max_substitutions_per_week' => 6,
        'cooling_period_hours' => 4,  // After back-to-back substitutions
    ],

    'ml_service' => [
        'enabled' => env('ML_SERVICE_ENABLED', true),
        'url' => env('ML_SERVICE_URL', 'http://ml-service:8000'),
        'timeout' => 5,
    ],
];
```

---

## 🔔 Real-time Events

### Broadcasting Events
```php
// Events to broadcast via Laravel Reverb:

// Leave Events
LeaveApplied::class      // When teacher applies for leave
LeaveApproved::class     // When principal approves leave
LeaveRejected::class     // When principal rejects leave
LeaveCancelled::class    // When teacher cancels leave

// Attendance Events
TeacherMarkedAbsent::class   // When attendance incharge marks absence
TeacherMarkedLate::class     // When teacher marked as late

// Substitution Events
SubstitutionAssigned::class   // When substitute is assigned
SubstitutionAccepted::class   // When teacher accepts substitution
SubstitutionDeclined::class   // When teacher declines substitution
SubstitutionCompleted::class  // When substitution period is completed

// Dashboard Events
DashboardUpdated::class       // General dashboard data refresh
```

### WebSocket Channels
```php
// routes/channels.php

// Private channel for individual teacher
Broadcast::channel('teacher.{teacherId}', function ($user, $teacherId) {
    return $user->teacher? ->id === $teacherId;
});

// Private channel for school-wide broadcasts
Broadcast::channel('school.{schoolId}', function ($user, $schoolId) {
    return $user->school_id === $schoolId;
});

// Private channel for principals/admins
Broadcast::channel('school.{schoolId}. admin', function ($user, $schoolId) {
    return $user->school_id === $schoolId 
        && $user->hasAnyRole(['principal', 'vice_principal', 'school_admin']);
});

// Private channel for attendance incharge
Broadcast::channel('school.{schoolId}. attendance', function ($user, $schoolId) {
    return $user->school_id === $schoolId 
        && $user->hasRole('attendance_incharge');
});
```

---

## 🧪 Testing Conventions

### PHP Tests
```php
// Use Pest PHP for testing
// tests/Feature/Leave/ApplyLeaveTest. php

use App\Models\Teacher;
use App\Models\LeaveType;
use App\Models\LeaveBalance;

describe('Leave Application', function () {
    beforeEach(function () {
        $this->teacher = Teacher::factory()->create();
        $this->leaveType = LeaveType::factory()->create([
            'school_id' => $this->teacher->school_id,
        ]);
        LeaveBalance::factory()->create([
            'teacher_id' => $this->teacher->id,
            'leave_type_id' => $this->leaveType->id,
            'total_days' => 10,
            'used_days' => 0,
        ]);
    });

    it('can apply for leave with sufficient balance', function () {
        $this->actingAs($this->teacher->user)
            ->post('/leaves', [
                'leave_type_id' => $this->leaveType->id,
                'start_date' => now()->addDays(5)->toDateString(),
                'end_date' => now()->addDays(6)->toDateString(),
                'reason' => 'Family function to attend',
            ])
            ->assertRedirect()
            ->assertSessionHas('success');

        $this->assertDatabaseHas('leave_applications', [
            'teacher_id' => $this->teacher->id,
            'status' => 'pending',
        ]);
    });

    it('cannot apply for leave with insufficient balance', function () {
        $this->actingAs($this->teacher->user)
            ->post('/leaves', [
                'leave_type_id' => $this->leaveType->id,
                'start_date' => now()->addDays(5)->toDateString(),
                'end_date' => now()->addDays(20)->toDateString(), // 15 days > 10 balance
                'reason' => 'Long vacation',
            ])
            ->assertSessionHasErrors('leave_type_id');
    });

    it('triggers substitution on leave approval', function () {
        // Create leave and approve
        // Assert SubstitutionAssigned event was dispatched
    });
});
```

### React Tests
```typescript
// tests/components/LeaveForm.test. tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { LeaveForm } from '@/Components/Leave/LeaveForm';

const mockLeaveTypes = [
  { id: '1', name: 'Casual Leave', code: 'CL' },
  { id: '2', name: 'Sick Leave', code: 'SL' },
];

describe('LeaveForm', () => {
  it('renders all form fields', () => {
    render(<LeaveForm leaveTypes={mockLeaveTypes} />);
    
    expect(screen.getByLabelText(/leave type/i)). toBeInTheDocument();
    expect(screen.getByLabelText(/start date/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/end date/i)).toBeInTheDocument();
    expect(screen.getByLabelText(/reason/i)).toBeInTheDocument();
  });

  it('shows half-day options when half-day is selected', async () => {
    render(<LeaveForm leaveTypes={mockLeaveTypes} />);
    
    await userEvent.click(screen.getByLabelText(/half day/i));
    
    expect(screen.getByLabelText(/first half/i)).toBeInTheDocument();
    expect(screen. getByLabelText(/second half/i)).toBeInTheDocument();
  });

  it('validates required fields', async () => {
    render(<LeaveForm leaveTypes={mockLeaveTypes} />);
    
    await userEvent.click(screen.getByRole('button', { name: /apply/i }));
    
    await waitFor(() => {
      expect(screen.getByText(/please select a leave type/i)).toBeInTheDocument();
    });
  });
});
```

---

## 🚀 Common Commands

```bash
# Development
composer install                    # Install PHP dependencies
npm install                         # Install Node dependencies
php artisan serve                   # Start Laravel server
npm run dev                         # Start Vite dev server
php artisan reverb:start            # Start WebSocket server
php artisan horizon                 # Start queue worker
php artisan schedule:work           # Start scheduler

# Database
php artisan migrate                 # Run migrations
php artisan migrate:fresh --seed    # Fresh database with seeders
php artisan db:seed --class=DemoSeeder  # Seed demo data

# Testing
php artisan test                    # Run PHP tests
php artisan test --parallel         # Run tests in parallel
npm run test                        # Run React tests
npm run test:coverage               # Run with coverage

# Code Quality
./vendor/bin/pint                   # Laravel Pint (code style)
npm run lint                        # ESLint
npm run typecheck                   # TypeScript check

# Docker
docker-compose up -d                # Start all services
docker-compose logs -f app          # Follow app logs
docker-compose exec app bash        # Shell into app container

# Production
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan optimize
npm run build
```

---

## 📚 Additional Context for Copilot

### Domain-Specific Terms
- **Period**: A single teaching slot in the timetable (e.g., 45 minutes)
- **Half-day Leave**: First Half (morning periods) or Second Half (afternoon periods)
- **Substitution**: When one teacher covers another's class
- **Workload**: Number of periods + substitutions assigned to a teacher
- **Free Period**: A period where the teacher has no scheduled class

### Business Rules
1. A teacher can only be assigned as substitute if they have a free period
2.  Substitutes should preferably teach the same subject
3. No teacher should exceed max substitutions per day/week
4. Leave must be approved before substitution is triggered
5. Emergency absences bypass leave approval but still trigger substitution
6. Half-day absences only require substitution for affected periods

### UI/UX Preferences
- Use toast notifications for success/error messages
- Show loading states for all async operations
- Use confirmation dialogs for destructive actions
- Display real-time updates without page refresh
- Mobile-responsive design is mandatory
- Use color coding for status (green=approved, yellow=pending, red=rejected)

---

## 🔗 Related Resources

- [Laravel Documentation](https://laravel.com/docs)
- [React Documentation](https://react. dev)
- [Inertia. js Documentation](https://inertiajs. com)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Shadcn/ui Components](https://ui. shadcn.com)
- [Laravel Reverb](https://laravel.com/docs/reverb)
- [Spatie Laravel Permission](https://spatie.be/docs/laravel-permission)