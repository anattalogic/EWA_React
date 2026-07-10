# EWA_React
I'll generate the complete EWA Enterprise Finance Platform React prototype with full enterprise architecture, banking-grade UI, and all required modules. This is a comprehensive production-grade prototype.

```bash
# Project Structure Overview
ewa-finance-platform/
├── index.html
├── package.json
├── vite.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── tsconfig.app.json
├── tsconfig.node.json
├── postcss.config.js
├── README.md
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── index.css
│   ├── vite-env.d.ts
│   ├── app/
│   │   ├── router.tsx
│   │   ├── providers.tsx
│   │   └── store.ts
│   ├── types/
│   │   ├── index.ts
│   │   ├── finance.ts
│   │   ├── employee.ts
│   │   ├── workflow.ts
│   │   └── banking.ts
│   ├── data/
│   │   ├── companies.ts
│   │   ├── employees.ts
│   │   ├── transactions.ts
│   │   ├── glAccounts.ts
│   │   ├── journalEntries.ts
│   │   ├── banks.ts
│   │   ├── workflows.ts
│   │   └── dashboard.ts
│   ├── services/
│   │   ├── mockApi.ts
│   │   ├── companyService.ts
│   │   ├── employeeService.ts
│   │   ├── transactionService.ts
│   │   ├── ledgerService.ts
│   │   ├── workflowService.ts
│   │   ├── reportService.ts
│   │   └── disbursementService.ts
│   ├── hooks/
│   │   ├── useCompanies.ts
│   │   ├── useEmployees.ts
│   │   ├── useTransactions.ts
│   │   ├── useLedger.ts
│   │   ├── useWorkflows.ts
│   │   └── useDashboard.ts
│   ├── stores/
│   │   ├── appStore.ts
│   │   ├── financeStore.ts
│   │   └── workflowStore.ts
│   ├── components/
│   │   ├── layout/
│   │   │   ├── AppShell.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Header.tsx
│   │   │   ├── Breadcrumb.tsx
│   │   │   ├── PageContainer.tsx
│   │   │   └── RightPanel.tsx
│   │   ├── common/
│   │   │   ├── DataTable.tsx
│   │   │   ├── SearchBar.tsx
│   │   │   ├── FilterBuilder.tsx
│   │   │   ├── StatusBadge.tsx
│   │   │   ├── KPICard.tsx
│   │   │   ├── ChartCard.tsx
│   │   │   ├── Timeline.tsx
│   │   │   ├── AuditLog.tsx
│   │   │   ├── ActivityFeed.tsx
│   │   │   ├── ExportButton.tsx
│   │   │   ├── EmptyState.tsx
│   │   │   ├── LoadingSkeleton.tsx
│   │   │   └── LookupDialog.tsx
│   │   ├── finance/
│   │   │   ├── JournalEntry.tsx
│   │   │   ├── GLAccountTree.tsx
│   │   │   ├── PostingPreview.tsx
│   │   │   ├── BankReconciliation.tsx
│   │   │   ├── CashSummary.tsx
│   │   │   └── LedgerViewer.tsx
│   │   ├── workflow/
│   │   │   ├── FlowBuilder.tsx
│   │   │   ├── ApprovalNode.tsx
│   │   │   ├── DecisionNode.tsx
│   │   │   └── WorkflowTimeline.tsx
│   │   └── dashboard/
│   │       ├── SummaryWidget.tsx
│   │       └── KPIChartGrid.tsx
│   ├── modules/
│   │   ├── dashboard/
│   │   │   └── DashboardPage.tsx
│   │   ├── company/
│   │   │   ├── CompanyListPage.tsx
│   │   │   └── CompanyProfilePage.tsx
│   │   ├── employee/
│   │   │   ├── EmployeeListPage.tsx
│   │   │   └── EmployeeProfilePage.tsx
│   │   ├── request/
│   │   │   └── EWARequestPage.tsx
│   │   ├── disbursement/
│   │   │   └── DisbursementPage.tsx
│   │   ├── repayment/
│   │   │   └── RepaymentPage.tsx
│   │   ├── ledger/
│   │   │   ├── LedgerPage.tsx
│   │   │   └── JournalEntryPage.tsx
│   │   ├── banking/
│   │   │   └── BankingPage.tsx
│   │   ├── reports/
│   │   │   └── ReportsPage.tsx
│   │   ├── workflow/
│   │   │   └── WorkflowPage.tsx
│   │   ├── rules/
│   │   │   └── RulesPage.tsx
│   │   ├── configuration/
│   │   │   └── ConfigurationPage.tsx
│   │   └── administration/
│   │       └── AdministrationPage.tsx
│   ├── utils/
│   │   ├── formatters.ts
│   │   ├── validators.ts
│   │   └── constants.ts
│   └── themes/
│       └── theme.ts
```

Now, I'll generate all the files with complete, production-quality code:

---

## **1. Project Configuration Files**

### **package.json**
```json
{
  "name": "ewa-finance-platform",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "description": "EWA Enterprise Finance Platform - Production Prototype",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "lint": "eslint .",
    "format": "prettier --write \"src/**/*.{ts,tsx,json,css}\""
  },
  "dependencies": {
    "@dnd-kit/core": "^6.1.0",
    "@dnd-kit/sortable": "^8.0.0",
    "@dnd-kit/utilities": "^3.2.2",
    "@hookform/resolvers": "^3.9.1",
    "@radix-ui/react-accordion": "^1.2.2",
    "@radix-ui/react-avatar": "^1.1.1",
    "@radix-ui/react-checkbox": "^1.1.3",
    "@radix-ui/react-collapsible": "^1.1.2",
    "@radix-ui/react-dialog": "^1.1.4",
    "@radix-ui/react-dropdown-menu": "^2.1.4",
    "@radix-ui/react-label": "^2.1.1",
    "@radix-ui/react-navigation-menu": "^1.2.3",
    "@radix-ui/react-popover": "^1.1.4",
    "@radix-ui/react-progress": "^1.1.1",
    "@radix-ui/react-scroll-area": "^1.2.2",
    "@radix-ui/react-select": "^2.1.4",
    "@radix-ui/react-separator": "^1.1.1",
    "@radix-ui/react-slot": "^1.1.1",
    "@radix-ui/react-switch": "^1.1.2",
    "@radix-ui/react-tabs": "^1.1.2",
    "@radix-ui/react-toast": "^1.2.4",
    "@radix-ui/react-toggle": "^1.1.1",
    "@radix-ui/react-tooltip": "^1.1.6",
    "@tanstack/react-query": "^5.62.7",
    "@tanstack/react-table": "^8.20.6",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "cmdk": "^1.0.4",
    "date-fns": "^4.1.0",
    "framer-motion": "^11.13.1",
    "lucide-react": "^0.468.0",
    "react": "^19.0.0",
    "react-day-picker": "^9.4.4",
    "react-dom": "^19.0.0",
    "react-flow-renderer": "^10.3.17",
    "react-hook-form": "^7.54.1",
    "react-resizable-panels": "^2.1.7",
    "react-router-dom": "^7.1.0",
    "recharts": "^2.14.1",
    "sonner": "^1.7.1",
    "tailwind-merge": "^2.6.0",
    "tailwindcss-animate": "^1.0.7",
    "zod": "^3.24.1",
    "zustand": "^5.0.2"
  },
  "devDependencies": {
    "@eslint/js": "^9.17.0",
    "@types/node": "^22.10.2",
    "@types/react": "^19.0.2",
    "@types/react-dom": "^19.0.2",
    "@vitejs/plugin-react": "^4.3.4",
    "autoprefixer": "^10.4.20",
    "eslint": "^9.17.0",
    "eslint-plugin-react-hooks": "^5.1.0",
    "eslint-plugin-react-refresh": "^0.4.16",
    "globals": "^15.14.0",
    "postcss": "^8.4.49",
    "prettier": "^3.4.2",
    "tailwindcss": "^3.4.17",
    "typescript": "~5.6.2",
    "typescript-eslint": "^8.18.1",
    "vite": "^6.0.5"
  }
}
```

### **vite.config.ts**
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
      '@components': path.resolve(__dirname, './src/components'),
      '@modules': path.resolve(__dirname, './src/modules'),
      '@services': path.resolve(__dirname, './src/services'),
      '@hooks': path.resolve(__dirname, './src/hooks'),
      '@stores': path.resolve(__dirname, './src/stores'),
      '@types': path.resolve(__dirname, './src/types'),
      '@data': path.resolve(__dirname, './src/data'),
      '@utils': path.resolve(__dirname, './src/utils'),
      '@themes': path.resolve(__dirname, './src/themes'),
    },
  },
  server: {
    port: 3000,
    host: true,
  },
});
```

### **tsconfig.json**
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["ES2023", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": false,
    "noUnusedParameters": false,
    "noFallthroughCasesInSwitch": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"],
      "@components/*": ["./src/components/*"],
      "@modules/*": ["./src/modules/*"],
      "@services/*": ["./src/services/*"],
      "@hooks/*": ["./src/hooks/*"],
      "@stores/*": ["./src/stores/*"],
      "@types/*": ["./src/types/*"],
      "@data/*": ["./src/data/*"],
      "@utils/*": ["./src/utils/*"],
      "@themes/*": ["./src/themes/*"]
    }
  },
  "include": ["src"]
}
```

### **tailwind.config.ts**
```typescript
import type { Config } from 'tailwindcss';

export default {
  darkMode: ['class'],
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    container: {
      center: true,
      padding: '2rem',
      screens: {
        '2xl': '1400px',
      },
    },
    extend: {
      colors: {
        border: 'hsl(var(--border))',
        input: 'hsl(var(--input))',
        ring: 'hsl(var(--ring))',
        background: 'hsl(var(--background))',
        foreground: 'hsl(var(--foreground))',
        primary: {
          DEFAULT: 'hsl(var(--primary))',
          foreground: 'hsl(var(--primary-foreground))',
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
          950: '#172554',
        },
        secondary: {
          DEFAULT: 'hsl(var(--secondary))',
          foreground: 'hsl(var(--secondary-foreground))',
        },
        destructive: {
          DEFAULT: 'hsl(var(--destructive))',
          foreground: 'hsl(var(--destructive-foreground))',
        },
        muted: {
          DEFAULT: 'hsl(var(--muted))',
          foreground: 'hsl(var(--muted-foreground))',
        },
        accent: {
          DEFAULT: 'hsl(var(--accent))',
          foreground: 'hsl(var(--accent-foreground))',
        },
        popover: {
          DEFAULT: 'hsl(var(--popover))',
          foreground: 'hsl(var(--popover-foreground))',
        },
        card: {
          DEFAULT: 'hsl(var(--card))',
          foreground: 'hsl(var(--card-foreground))',
        },
        banking: {
          50: '#f0fdf4',
          100: '#dcfce7',
          200: '#bbf7d0',
          300: '#86efac',
          400: '#4ade80',
          500: '#22c55e',
          600: '#16a34a',
          700: '#15803d',
          800: '#166534',
          900: '#14532d',
          950: '#052e16',
        },
        finance: {
          navy: '#0a1628',
          slate: '#1e293b',
          gold: '#f59e0b',
          teal: '#0d9488',
          crimson: '#dc2626',
        },
      },
      borderRadius: {
        lg: 'var(--radius)',
        md: 'calc(var(--radius) - 2px)',
        sm: 'calc(var(--radius) - 4px)',
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'Fira Code', 'monospace'],
      },
      keyframes: {
        'accordion-down': {
          from: { height: '0' },
          to: { height: 'var(--radix-accordion-content-height)' },
        },
        'accordion-up': {
          from: { height: 'var(--radix-accordion-content-height)' },
          to: { height: '0' },
        },
        'fade-in': {
          '0%': { opacity: '0', transform: 'translateY(4px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        'slide-in-right': {
          '0%': { transform: 'translateX(100%)' },
          '100%': { transform: 'translateX(0)' },
        },
      },
      animation: {
        'accordion-down': 'accordion-down 0.2s ease-out',
        'accordion-up': 'accordion-up 0.2s ease-out',
        'fade-in': 'fade-in 0.3s ease-out',
        'slide-in-right': 'slide-in-right 0.3s ease-out',
      },
    },
  },
  plugins: [require('tailwindcss-animate')],
} satisfies Config;
```

### **src/index.css**
```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 84% 4.9%;
    --card: 0 0% 100%;
    --card-foreground: 222.2 84% 4.9%;
    --popover: 0 0% 100%;
    --popover-foreground: 222.2 84% 4.9%;
    --primary: 221.2 83.2% 53.3%;
    --primary-foreground: 210 40% 98%;
    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;
    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;
    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;
    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;
    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 221.2 83.2% 53.3%;
    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;
    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;
    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;
    --primary: 217.2 91.2% 59.8%;
    --primary-foreground: 222.2 47.4% 11.2%;
    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;
    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;
    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;
    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;
    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 224.3 76.3% 48%;
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground font-sans antialiased;
  }
}

@layer components {
  .banking-gradient {
    @apply bg-gradient-to-br from-finance-navy via-slate-900 to-finance-navy;
  }
  .glass-panel {
    @apply bg-white/80 backdrop-blur-md border border-gray-200/50 shadow-sm;
  }
  .dark .glass-panel {
    @apply bg-gray-900/80 backdrop-blur-md border-gray-800/50;
  }
  .kpi-card {
    @apply rounded-lg border bg-card p-4 shadow-sm transition-all hover:shadow-md;
  }
  .stat-value {
    @apply text-2xl font-bold tracking-tight;
  }
  .stat-label {
    @apply text-xs text-muted-foreground uppercase tracking-wider;
  }
  .enterprise-table {
    @apply w-full text-sm;
  }
  .enterprise-table th {
    @apply bg-muted/50 px-4 py-3 text-left font-semibold text-muted-foreground uppercase tracking-wider text-xs;
  }
  .enterprise-table td {
    @apply px-4 py-3 border-b border-border;
  }
}

/* Scrollbar styling */
::-webkit-scrollbar {
  width: 6px;
  height: 6px;
}
::-webkit-scrollbar-track {
  @apply bg-muted/30;
}
::-webkit-scrollbar-thumb {
  @apply bg-muted-foreground/30 rounded-full;
}
::-webkit-scrollbar-thumb:hover {
  @apply bg-muted-foreground/50;
}

/* React Flow overrides */
.react-flow__node {
  @apply font-sans;
}
```

---

## **2. TypeScript Type Definitions**

### **src/types/index.ts**
```typescript
// ============================================================
// EWA Enterprise Finance Platform - Core Type Definitions
// ============================================================

export type UUID = string;
export type ISODateString = string;
export type Currency = 'USD' | 'EUR' | 'GBP' | 'SGD' | 'INR';
export type Money = number;
export type Percentage = number;

export type EntityStatus = 'ACTIVE' | 'INACTIVE' | 'SUSPENDED' | 'CLOSED';
export type ApprovalStatus = 'PENDING' | 'APPROVED' | 'REJECTED' | 'RETURNED' | 'ESCALATED';
export type TransactionStatus = 'DRAFT' | 'PENDING' | 'PROCESSING' | 'COMPLETED' | 'FAILED' | 'REVERSED';
export type DisbursementStatus = 'QUEUED' | 'PROCESSING' | 'SENT' | 'SETTLED' | 'FAILED' | 'RETURNED';
export type RepaymentStatus = 'PENDING' | 'PARTIALLY_PAID' | 'FULLY_PAID' | 'OVERPAID' | 'SHORT_PAID' | 'DEFAULTED';
export type ReconciliationStatus = 'UNMATCHED' | 'MATCHED' | 'PARTIALLY_MATCHED' | 'DISPUTED';
export type JournalStatus = 'DRAFT' | 'POSTED' | 'REVERSED';
export type RiskLevel = 'LOW' | 'MEDIUM' | 'HIGH' | 'CRITICAL';

export interface BaseEntity {
  id: UUID;
  createdAt: ISODateString;
  updatedAt: ISODateString;
  createdBy: string;
  updatedBy: string;
  version: number;
}

export interface Address {
  street: string;
  city: string;
  state: string;
  postalCode: string;
  country: string;
}

export interface BankDetails {
  bankName: string;
  accountNumber: string;
  routingNumber: string;
  swiftCode: string;
  accountType: 'CHECKING' | 'SAVINGS';
  isVerified: boolean;
}

export interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
  totalPages: number;
}

export interface AuditEntry {
  id: UUID;
  timestamp: ISODateString;
  userId: string;
  userName: string;
  action: string;
  entity: string;
  entityId: UUID;
  changes: Record<string, { old: unknown; new: unknown }>;
  ipAddress: string;
}
```

### **src/types/finance.ts**
```typescript
import { BaseEntity, Money, Currency, UUID, ISODateString, JournalStatus, TransactionStatus } from './index';

export interface Company extends BaseEntity {
  legalName: string;
  tradingName: string;
  registrationNumber: string;
  taxId: string;
  currency: Currency;
  status: 'ACTIVE' | 'INACTIVE' | 'SUSPENDED' | 'CLOSED';
  address: {
    street: string;
    city: string;
    state: string;
    postalCode: string;
    country: string;
  };
  contactEmail: string;
  contactPhone: string;
  industry: string;
  employeeCount: number;
  creditLimit: Money;
  availableCredit: Money;
  utilizedCredit: Money;
  prefundBalance: Money;
  totalOutstanding: Money;
  feeStructure: FeePolicy;
  bankAccounts: CompanyBankAccount[];
  documents: CompanyDocument[];
}

export interface FeePolicy {
  id: UUID;
  companyId: UUID;
  name: string;
  processingFee: number;
  processingFeeType: 'PERCENTAGE' | 'FLAT';
  serviceCharge: number;
  lateFee: number;
  earlyRepaymentDiscount: number;
  minimumFee: Money;
  maximumFee: Money;
  effectiveFrom: ISODateString;
  effectiveTo?: ISODateString;
}

export interface CompanyBankAccount {
  id: UUID;
  companyId: UUID;
  bankName: string;
  accountNumber: string;
  routingNumber: string;
  swiftCode: string;
  accountType: 'OPERATING' | 'PREFUND' | 'COLLECTION' | 'SETTLEMENT';
  currency: Currency;
  balance: Money;
  isActive: boolean;
}

export interface CompanyDocument {
  id: UUID;
  companyId: UUID;
  documentType: 'CONTRACT' | 'KYC' | 'TAX' | 'REGISTRATION' | 'OTHER';
  fileName: string;
  fileUrl: string;
  uploadedAt: ISODateString;
  expiryDate?: ISODateString;
  status: 'ACTIVE' | 'EXPIRED' | 'PENDING_REVIEW';
}

export interface GLAccount extends BaseEntity {
  code: string;
  name: string;
  category: GLCategory;
  type: 'ASSET' | 'LIABILITY' | 'EQUITY' | 'REVENUE' | 'EXPENSE';
  subType: string;
  normalBalance: 'DEBIT' | 'CREDIT';
  balance: Money;
  isActive: boolean;
  parentCode?: string;
  level: number;
  description: string;
}

export type GLCategory = 
  | 'CASH_AND_EQUIVALENTS'
  | 'RECEIVABLES'
  | 'ADVANCES'
  | 'PAYABLES'
  | 'REVENUE'
  | 'EXPENSES'
  | 'FEE_INCOME'
  | 'PROVISIONING';

export interface JournalEntry extends BaseEntity {
  journalNumber: string;
  date: ISODateString;
  description: string;
  reference: string;
  status: JournalStatus;
  totalDebit: Money;
  totalCredit: Money;
  details: JournalDetail[];
  source: 'EWA_REQUEST' | 'DISBURSEMENT' | 'REPAYMENT' | 'FEE' | 'MANUAL' | 'RECONCILIATION';
  sourceId: UUID;
  postedAt?: ISODateString;
}

export interface JournalDetail {
  id: UUID;
  journalEntryId: UUID;
  glAccountCode: string;
  glAccountName: string;
  description: string;
  debit: Money;
  credit: Money;
  currency: Currency;
}

export interface PostingRule {
  id: UUID;
  name: string;
  transactionType: string;
  debitAccountCode: string;
  creditAccountCode: string;
  priority: number;
  isActive: boolean;
  conditions?: Record<string, unknown>;
}
```

### **src/types/employee.ts**
```typescript
import { BaseEntity, Money, Currency, UUID, ISODateString, RiskLevel } from './index';

export interface Employee extends BaseEntity {
  employeeId: string;
  companyId: UUID;
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
  dateOfBirth: ISODateString;
  hireDate: ISODateString;
  department: string;
  designation: string;
  monthlySalary: Money;
  currency: Currency;
  employmentStatus: 'ACTIVE' | 'TERMINATED' | 'SUSPENDED' | 'ON_LEAVE';
  ewaEligible: boolean;
  ewaAvailableLimit: Money;
  ewaUtilizedAmount: Money;
  ewaOutstandingAmount: Money;
  riskScore: number;
  riskLevel: RiskLevel;
  bankAccounts: EmployeeBankAccount[];
  kycStatus: 'VERIFIED' | 'PENDING' | 'REJECTED';
  kycDocuments: KYCDocument[];
  totalAdvances: number;
  totalRepaid: Money;
  lastAdvanceDate?: ISODateString;
}

export interface EmployeeBankAccount {
  id: UUID;
  employeeId: UUID;
  bankName: string;
  accountNumber: string;
  routingNumber: string;
  isDefault: boolean;
  isVerified: boolean;
}

export interface KYCDocument {
  id: UUID;
  employeeId: UUID;
  documentType: 'ID_PROOF' | 'ADDRESS_PROOF' | 'INCOME_PROOF' | 'BANK_STATEMENT';
  documentUrl: string;
  verifiedAt?: ISODateString;
  status: 'PENDING' | 'VERIFIED' | 'REJECTED';
}

export interface Budget extends BaseEntity {
  companyId: UUID;
  name: string;
  totalAmount: Money;
  utilizedAmount: Money;
  remainingAmount: Money;
  period: string;
  startDate: ISODateString;
  endDate: ISODateString;
  status: 'ACTIVE' | 'EXHAUSTED' | 'EXPIRED' | 'CANCELLED';
  adjustments: BudgetAdjustment[];
}

export interface BudgetAdjustment {
  id: UUID;
  budgetId: UUID;
  amount: Money;
  type: 'INCREASE' | 'DECREASE';
  reason: string;
  adjustedAt: ISODateString;
  adjustedBy: string;
}
```

### **src/types/banking.ts**
```typescript
import { BaseEntity, Money, Currency, UUID, ISODateString, DisbursementStatus, RepaymentStatus, ReconciliationStatus } from './index';

export interface EWATransaction extends BaseEntity {
  transactionNumber: string;
  companyId: UUID;
  employeeId: UUID;
  requestAmount: Money;
  approvedAmount: Money;
  feeAmount: Money;
  netDisbursementAmount: Money;
  currency: Currency;
  status: 'DRAFT' | 'SUBMITTED' | 'VALIDATED' | 'APPROVED' | 'DISBURSED' | 'REPAID' | 'CANCELLED' | 'REJECTED';
  requestDate: ISODateString;
  approvalDate?: ISODateString;
  disbursementDate?: ISODateString;
  repaymentDate?: ISODateString;
  payrollReference?: string;
  disbursement: Disbursement;
  repayment?: Repayment;
  journalReferences: string[];
}

export interface Disbursement {
  id: UUID;
  transactionId: UUID;
  amount: Money;
  status: DisbursementStatus;
  bankAccount: string;
  reference: string;
  initiatedAt: ISODateString;
  completedAt?: ISODateString;
  failureReason?: string;
  retryCount: number;
}

export interface Repayment {
  id: UUID;
  transactionId: UUID;
  totalDue: Money;
  amountPaid: Money;
  remainingBalance: Money;
  status: RepaymentStatus;
  payrollDate: ISODateString;
  paidAt?: ISODateString;
  allocation: RepaymentAllocation[];
}

export interface RepaymentAllocation {
  id: UUID;
  repaymentId: UUID;
  type: 'PRINCIPAL' | 'FEE' | 'LATE_FEE' | 'PENALTY';
  amount: Money;
}

export interface BankStatement {
  id: UUID;
  bankAccountId: UUID;
  statementNumber: string;
  periodStart: ISODateString;
  periodEnd: ISODateString;
  openingBalance: Money;
  closingBalance: Money;
  entries: BankStatementEntry[];
}

export interface BankStatementEntry {
  id: UUID;
  statementId: UUID;
  date: ISODateString;
  description: string;
  reference: string;
  debit: Money;
  credit: Money;
  balance: Money;
  reconciliationStatus: ReconciliationStatus;
  matchedTransactionId?: UUID;
}

export interface Reconciliation {
  id: UUID;
  statementId: UUID;
  matchedEntries: number;
  unmatchedEntries: number;
  difference: Money;
  status: 'IN_PROGRESS' | 'COMPLETED' | 'REVIEW_REQUIRED';
  completedAt?: ISODateString;
}
```

---

## **3. Mock Data Layer**

### **src/data/companies.ts**
```typescript
import { Company } from '@/types/finance';
import { UUID } from '@/types';

export const mockCompanies: Company[] = [
  {
    id: 'comp-001' as UUID,
    legalName: 'TechVision Solutions Inc.',
    tradingName: 'TechVision',
    registrationNumber: 'REG-2020-001234',
    taxId: 'TAX-987654321',
    currency: 'USD',
    status: 'ACTIVE',
    address: {
      street: '350 Market Street',
      city: 'San Francisco',
      state: 'CA',
      postalCode: '94105',
      country: 'USA',
    },
    contactEmail: 'finance@techvision.com',
    contactPhone: '+1-415-555-0100',
    industry: 'Technology',
    employeeCount: 1250,
    creditLimit: 5000000,
    availableCredit: 3200000,
    utilizedCredit: 1800000,
    prefundBalance: 2000000,
    totalOutstanding: 1450000,
    feeStructure: {
      id: 'fee-001' as UUID,
      companyId: 'comp-001' as UUID,
      name: 'Standard Fee Policy',
      processingFee: 2.5,
      processingFeeType: 'PERCENTAGE',
      serviceCharge: 1.5,
      lateFee: 5.0,
      earlyRepaymentDiscount: 0.5,
      minimumFee: 5,
      maximumFee: 100,
      effectiveFrom: '2024-01-01',
    },
    bankAccounts: [
      {
        id: 'ba-001' as UUID,
        companyId: 'comp-001' as UUID,
        bankName: 'JPMorgan Chase',
        accountNumber: '****4567',
        routingNumber: '021000021',
        swiftCode: 'CHASUS33',
        accountType: 'OPERATING',
        currency: 'USD',
        balance: 3500000,
        isActive: true,
      },
      {
        id: 'ba-002' as UUID,
        companyId: 'comp-001' as UUID,
        bankName: 'Silicon Valley Bank',
        accountNumber: '****8901',
        routingNumber: '121140399',
        swiftCode: 'SVBKUS6S',
        accountType: 'PREFUND',
        currency: 'USD',
        balance: 2000000,
        isActive: true,
      },
    ],
    documents: [],
    createdAt: '2023-06-15',
    updatedAt: '2024-12-01',
    createdBy: 'system',
    updatedBy: 'admin',
    version: 3,
  },
  {
    id: 'comp-002' as UUID,
    legalName: 'Global Logistics Partners LLC',
    tradingName: 'GLP Logistics',
    registrationNumber: 'REG-2019-567890',
    taxId: 'TAX-123456789',
    currency: 'USD',
    status: 'ACTIVE',
    address: {
      street: '200 Port Boulevard',
      city: 'Miami',
      state: 'FL',
      postalCode: '33132',
      country: 'USA',
    },
    contactEmail: 'accounts@glplogistics.com',
    contactPhone: '+1-305-555-0200',
    industry: 'Logistics',
    employeeCount: 3200,
    creditLimit: 8000000,
    availableCredit: 5500000,
    utilizedCredit: 2500000,
    prefundBalance: 3000000,
    totalOutstanding: 2100000,
    feeStructure: {
      id: 'fee-002' as UUID,
      companyId: 'comp-002' as UUID,
      name: 'Premium Fee Policy',
      processingFee: 1.8,
      processingFeeType: 'PERCENTAGE',
      serviceCharge: 1.0,
      lateFee: 3.5,
      earlyRepaymentDiscount: 0.75,
      minimumFee: 3,
      maximumFee: 75,
      effectiveFrom: '2024-06-01',
    },
    bankAccounts: [
      {
        id: 'ba-003' as UUID,
        companyId: 'comp-002' as UUID,
        bankName: 'Bank of America',
        accountNumber: '****2345',
        routingNumber: '026009593',
        swiftCode: 'BOFAUS3N',
        accountType: 'OPERATING',
        currency: 'USD',
        balance: 4800000,
        isActive: true,
      },
    ],
    documents: [],
    createdAt: '2022-03-20',
    updatedAt: '2024-11-28',
    createdBy: 'system',
    updatedBy: 'admin',
    version: 5,
  },
];
```

### **src/data/employees.ts**
```typescript
import { Employee } from '@/types/employee';
import { UUID } from '@/types';

export const mockEmployees: Employee[] = [
  {
    id: 'emp-001' as UUID,
    employeeId: 'TV-EMP-1001',
    companyId: 'comp-001' as UUID,
    firstName: 'James',
    lastName: 'Anderson',
    email: 'james.anderson@techvision.com',
    phone: '+1-415-555-1001',
    dateOfBirth: '1988-05-15',
    hireDate: '2021-03-01',
    department: 'Engineering',
    designation: 'Senior Software Engineer',
    monthlySalary: 12500,
    currency: 'USD',
    employmentStatus: 'ACTIVE',
    ewaEligible: true,
    ewaAvailableLimit: 4500,
    ewaUtilizedAmount: 2000,
    ewaOutstandingAmount: 1500,
    riskScore: 85,
    riskLevel: 'LOW',
    bankAccounts: [
      {
        id: 'eba-001' as UUID,
        employeeId: 'emp-001' as UUID,
        bankName: 'Chase',
        accountNumber: '****3456',
        routingNumber: '021000021',
        isDefault: true,
        isVerified: true,
      },
    ],
    kycStatus: 'VERIFIED',
    kycDocuments: [],
    totalAdvances: 8,
    totalRepaid: 18500,
    lastAdvanceDate: '2024-11-20',
    createdAt: '2021-03-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'hr_admin',
    version: 12,
  },
  {
    id: 'emp-002' as UUID,
    employeeId: 'TV-EMP-1002',
    companyId: 'comp-001' as UUID,
    firstName: 'Sarah',
    lastName: 'Martinez',
    email: 'sarah.martinez@techvision.com',
    phone: '+1-415-555-1002',
    dateOfBirth: '1992-09-22',
    hireDate: '2022-01-15',
    department: 'Marketing',
    designation: 'Marketing Manager',
    monthlySalary: 9800,
    currency: 'USD',
    employmentStatus: 'ACTIVE',
    ewaEligible: true,
    ewaAvailableLimit: 3500,
    ewaUtilizedAmount: 1200,
    ewaOutstandingAmount: 800,
    riskScore: 78,
    riskLevel: 'LOW',
    bankAccounts: [
      {
        id: 'eba-002' as UUID,
        employeeId: 'emp-002' as UUID,
        bankName: 'Wells Fargo',
        accountNumber: '****7890',
        routingNumber: '121000248',
        isDefault: true,
        isVerified: true,
      },
    ],
    kycStatus: 'VERIFIED',
    kycDocuments: [],
    totalAdvances: 5,
    totalRepaid: 9800,
    lastAdvanceDate: '2024-12-01',
    createdAt: '2022-01-15',
    updatedAt: '2024-12-08',
    createdBy: 'system',
    updatedBy: 'hr_admin',
    version: 8,
  },
  {
    id: 'emp-003' as UUID,
    employeeId: 'TV-EMP-1003',
    companyId: 'comp-001' as UUID,
    firstName: 'Michael',
    lastName: 'Chen',
    email: 'michael.chen@techvision.com',
    phone: '+1-415-555-1003',
    dateOfBirth: '1985-12-08',
    hireDate: '2020-06-01',
    department: 'Finance',
    designation: 'Finance Analyst',
    monthlySalary: 8500,
    currency: 'USD',
    employmentStatus: 'ACTIVE',
    ewaEligible: true,
    ewaAvailableLimit: 3000,
    ewaUtilizedAmount: 0,
    ewaOutstandingAmount: 0,
    riskScore: 92,
    riskLevel: 'LOW',
    bankAccounts: [
      {
        id: 'eba-003' as UUID,
        employeeId: 'emp-003' as UUID,
        bankName: 'Bank of America',
        accountNumber: '****4567',
        routingNumber: '026009593',
        isDefault: true,
        isVerified: true,
      },
    ],
    kycStatus: 'VERIFIED',
    kycDocuments: [],
    totalAdvances: 3,
    totalRepaid: 4500,
    lastAdvanceDate: '2024-09-15',
    createdAt: '2020-06-01',
    updatedAt: '2024-12-05',
    createdBy: 'system',
    updatedBy: 'hr_admin',
    version: 6,
  },
  {
    id: 'emp-004' as UUID,
    employeeId: 'GLP-EMP-2001',
    companyId: 'comp-002' as UUID,
    firstName: 'Robert',
    lastName: 'Johnson',
    email: 'robert.johnson@glplogistics.com',
    phone: '+1-305-555-2001',
    dateOfBirth: '1990-03-18',
    hireDate: '2021-08-15',
    department: 'Operations',
    designation: 'Logistics Coordinator',
    monthlySalary: 6200,
    currency: 'USD',
    employmentStatus: 'ACTIVE',
    ewaEligible: true,
    ewaAvailableLimit: 2200,
    ewaUtilizedAmount: 800,
    ewaOutstandingAmount: 500,
    riskScore: 70,
    riskLevel: 'MEDIUM',
    bankAccounts: [
      {
        id: 'eba-004' as UUID,
        employeeId: 'emp-004' as UUID,
        bankName: 'TD Bank',
        accountNumber: '****9012',
        routingNumber: '026009593',
        isDefault: true,
        isVerified: true,
      },
    ],
    kycStatus: 'VERIFIED',
    kycDocuments: [],
    totalAdvances: 4,
    totalRepaid: 3800,
    lastAdvanceDate: '2024-11-28',
    createdAt: '2021-08-15',
    updatedAt: '2024-12-09',
    createdBy: 'system',
    updatedBy: 'hr_admin',
    version: 4,
  },
];
```

### **src/data/dashboard.ts**
```typescript
export const dashboardKPIs = {
  availablePrefund: { value: 5200000, change: 8.5, trend: 'up' },
  outstandingAdvances: { value: 3550000, change: -3.2, trend: 'down' },
  totalReceivables: { value: 4100000, change: 12.1, trend: 'up' },
  monthlyCollections: { value: 1850000, change: 15.7, trend: 'up' },
  settlementAmount: { value: 1620000, change: 5.3, trend: 'up' },
  feeRevenue: { value: 89000, change: 22.4, trend: 'up' },
  operatingExpense: { value: 45000, change: -1.8, trend: 'down' },
  netProfit: { value: 44000, change: 45.2, trend: 'up' },
};

export const monthlyDisbursementData = [
  { month: 'Jan', amount: 1200000, count: 320 },
  { month: 'Feb', amount: 1350000, count: 345 },
  { month: 'Mar', amount: 1100000, count: 290 },
  { month: 'Apr', amount: 1500000, count: 380 },
  { month: 'May', amount: 1400000, count: 360 },
  { month: 'Jun', amount: 1600000, count: 410 },
  { month: 'Jul', amount: 1550000, count: 395 },
  { month: 'Aug', amount: 1700000, count: 430 },
  { month: 'Sep', amount: 1650000, count: 420 },
  { month: 'Oct', amount: 1800000, count: 455 },
  { month: 'Nov', amount: 1750000, count: 445 },
  { month: 'Dec', amount: 1850000, count: 470 },
];

export const budgetUsageData = [
  { company: 'TechVision', allocated: 5000000, utilized: 1800000 },
  { company: 'GLP Logistics', allocated: 8000000, utilized: 2500000 },
];

export const bankBalanceData = [
  { bank: 'JPMorgan Chase', balance: 3500000 },
  { bank: 'Silicon Valley Bank', balance: 2000000 },
  { bank: 'Bank of America', balance: 4800000 },
];

export const recentActivities = [
  { id: 'act-001', user: 'James Anderson', action: 'EWA Request Submitted', amount: 500, timestamp: '2024-12-10T09:15:00Z', status: 'PENDING' },
  { id: 'act-002', user: 'Sarah Martinez', action: 'Repayment Processed', amount: 400, timestamp: '2024-12-10T08:30:00Z', status: 'COMPLETED' },
  { id: 'act-003', user: 'System', action: 'Auto-Approval Triggered', amount: 300, timestamp: '2024-12-10T07:45:00Z', status: 'APPROVED' },
  { id: 'act-004', user: 'Robert Johnson', action: 'Disbursement Sent', amount: 600, timestamp: '2024-12-09T16:20:00Z', status: 'SETTLED' },
  { id: 'act-005', user: 'Admin', action: 'Budget Adjustment', amount: 100000, timestamp: '2024-12-09T14:00:00Z', status: 'COMPLETED' },
];
```

---

## **4. Service Layer (Mock APIs)**

### **src/services/mockApi.ts**
```typescript
// Mock API delay simulation
const delay = (ms: number = 300) => new Promise(resolve => setTimeout(resolve, ms));

// Generic mock API response wrapper
export async function mockApiResponse<T>(data: T, shouldFail = false): Promise<T> {
  await delay(Math.random() * 400 + 200);
  if (shouldFail) {
    throw new Error('Mock API Error: Simulated failure');
  }
  return data;
}

// Paginated mock response
export async function mockPaginatedResponse<T>(
  data: T[],
  page: number = 1,
  pageSize: number = 10
): Promise<{ data: T[]; total: number; page: number; pageSize: number; totalPages: number }> {
  await delay();
  const start = (page - 1) * pageSize;
  const paginatedData = data.slice(start, start + pageSize);
  return {
    data: paginatedData,
    total: data.length,
    page,
    pageSize,
    totalPages: Math.ceil(data.length / pageSize),
  };
}

// Simulate network latency for realistic feel
export const apiLatency = {
  fast: () => delay(150),
  normal: () => delay(350),
  slow: () => delay(800),
  batch: () => delay(1200),
};
```

### **src/services/companyService.ts**
```typescript
import { mockCompanies } from '@/data/companies';
import { mockApiResponse, mockPaginatedResponse } from './mockApi';
import { Company } from '@/types/finance';
import { UUID } from '@/types';

export const companyService = {
  async getCompanies(page = 1, pageSize = 10) {
    return mockPaginatedResponse(mockCompanies, page, pageSize);
  },

  async getCompanyById(id: UUID): Promise<Company> {
    const company = mockCompanies.find(c => c.id === id);
    if (!company) throw new Error('Company not found');
    return mockApiResponse(company);
  },

  async createCompany(data: Partial<Company>): Promise<Company> {
    const newCompany: Company = {
      id: `comp-${Date.now()}` as UUID,
      ...data as Company,
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
      version: 1,
    };
    return mockApiResponse(newCompany);
  },

  async updateCompany(id: UUID, data: Partial<Company>): Promise<Company> {
    const company = mockCompanies.find(c => c.id === id);
    if (!company) throw new Error('Company not found');
    const updated = { ...company, ...data, updatedAt: new Date().toISOString(), version: company.version + 1 };
    return mockApiResponse(updated);
  },

  async updateCreditLimit(id: UUID, newLimit: number): Promise<Company> {
    return companyService.updateCompany(id, { creditLimit: newLimit } as Partial<Company>);
  },

  async getCompanyStats(id: UUID) {
    const company = mockCompanies.find(c => c.id === id);
    if (!company) throw new Error('Company not found');
    return mockApiResponse({
      totalEmployees: company.employeeCount,
      totalOutstanding: company.totalOutstanding,
      availableCredit: company.availableCredit,
      prefundBalance: company.prefundBalance,
    });
  },
};
```

### **src/services/transactionService.ts**
```typescript
import { EWATransaction } from '@/types/banking';
import { mockApiResponse, mockPaginatedResponse } from './mockApi';
import { UUID } from '@/types';

const mockTransactions: EWATransaction[] = [
  {
    id: 'txn-001' as UUID,
    transactionNumber: 'EWA-2024-00001',
    companyId: 'comp-001' as UUID,
    employeeId: 'emp-001' as UUID,
    requestAmount: 500,
    approvedAmount: 500,
    feeAmount: 12.5,
    netDisbursementAmount: 487.5,
    currency: 'USD',
    status: 'DISBURSED',
    requestDate: '2024-12-01T10:00:00Z',
    approvalDate: '2024-12-01T11:30:00Z',
    disbursementDate: '2024-12-01T12:00:00Z',
    journalReferences: ['JE-2024-001', 'JE-2024-002'],
    disbursement: {
      id: 'disb-001' as UUID,
      transactionId: 'txn-001' as UUID,
      amount: 487.5,
      status: 'SETTLED',
      bankAccount: '****3456',
      reference: 'DISB-REF-001',
      initiatedAt: '2024-12-01T12:00:00Z',
      completedAt: '2024-12-01T12:05:00Z',
      retryCount: 0,
    },
    repayment: {
      id: 'rep-001' as UUID,
      transactionId: 'txn-001' as UUID,
      totalDue: 500,
      amountPaid: 500,
      remainingBalance: 0,
      status: 'FULLY_PAID',
      payrollDate: '2024-12-31',
      paidAt: '2024-12-31T08:00:00Z',
      allocation: [
        { id: 'alloc-001' as UUID, repaymentId: 'rep-001' as UUID, type: 'PRINCIPAL', amount: 487.5 },
        { id: 'alloc-002' as UUID, repaymentId: 'rep-001' as UUID, type: 'FEE', amount: 12.5 },
      ],
    },
    createdAt: '2024-12-01T10:00:00Z',
    updatedAt: '2024-12-31T08:00:00Z',
    createdBy: 'emp-001',
    updatedBy: 'system',
    version: 3,
  },
];

export const transactionService = {
  async getTransactions(page = 1, pageSize = 10, filters?: Record<string, unknown>) {
    let filtered = [...mockTransactions];
    if (filters?.status) {
      filtered = filtered.filter(t => t.status === filters.status);
    }
    if (filters?.companyId) {
      filtered = filtered.filter(t => t.companyId === filters.companyId);
    }
    return mockPaginatedResponse(filtered, page, pageSize);
  },

  async getTransactionById(id: UUID): Promise<EWATransaction> {
    const transaction = mockTransactions.find(t => t.id === id);
    if (!transaction) throw new Error('Transaction not found');
    return mockApiResponse(transaction);
  },

  async createEWARequest(data: {
    companyId: UUID;
    employeeId: UUID;
    amount: number;
  }): Promise<EWATransaction> {
    const newTransaction: EWATransaction = {
      id: `txn-${Date.now()}` as UUID,
      transactionNumber: `EWA-2024-${String(mockTransactions.length + 1).padStart(5, '0')}`,
      ...data,
      approvedAmount: data.amount,
      feeAmount: data.amount * 0.025,
      netDisbursementAmount: data.amount * 0.975,
      currency: 'USD',
      status: 'SUBMITTED',
      requestDate: new Date().toISOString(),
      journalReferences: [],
      disbursement: {
        id: `disb-${Date.now()}` as UUID,
        transactionId: `txn-${Date.now()}` as UUID,
        amount: data.amount * 0.975,
        status: 'QUEUED',
        bankAccount: '****0000',
        reference: `DISB-REF-${Date.now()}`,
        initiatedAt: new Date().toISOString(),
        retryCount: 0,
      },
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
      createdBy: data.employeeId,
      updatedBy: 'system',
      version: 1,
    };
    return mockApiResponse(newTransaction);
  },

  async approveTransaction(id: UUID): Promise<EWATransaction> {
    const transaction = mockTransactions.find(t => t.id === id);
    if (!transaction) throw new Error('Transaction not found');
    transaction.status = 'APPROVED';
    transaction.approvalDate = new Date().toISOString();
    return mockApiResponse(transaction);
  },

  async rejectTransaction(id: UUID, reason: string): Promise<EWATransaction> {
    const transaction = mockTransactions.find(t => t.id === id);
    if (!transaction) throw new Error('Transaction not found');
    transaction.status = 'REJECTED';
    return mockApiResponse(transaction);
  },
};
```

### **src/services/ledgerService.ts**
```typescript
import { JournalEntry, GLAccount } from '@/types/finance';
import { mockApiResponse, mockPaginatedResponse } from './mockApi';
import { UUID } from '@/types';
import { mockGLAccounts } from '@/data/glAccounts';
import { mockJournalEntries } from '@/data/journalEntries';

export const ledgerService = {
  async getGLAccounts(page = 1, pageSize = 20) {
    return mockPaginatedResponse(mockGLAccounts, page, pageSize);
  },

  async getGLAccountByCode(code: string): Promise<GLAccount> {
    const account = mockGLAccounts.find(a => a.code === code);
    if (!account) throw new Error('GL Account not found');
    return mockApiResponse(account);
  },

  async getJournalEntries(page = 1, pageSize = 15) {
    return mockPaginatedResponse(mockJournalEntries, page, pageSize);
  },

  async getJournalEntryById(id: UUID): Promise<JournalEntry> {
    const entry = mockJournalEntries.find(e => e.id === id);
    if (!entry) throw new Error('Journal Entry not found');
    return mockApiResponse(entry);
  },

  async postJournalEntry(data: Partial<JournalEntry>): Promise<JournalEntry> {
    const newEntry: JournalEntry = {
      id: `je-${Date.now()}` as UUID,
      journalNumber: `JE-2024-${String(mockJournalEntries.length + 1).padStart(5, '0')}`,
      ...data as JournalEntry,
      status: 'POSTED',
      postedAt: new Date().toISOString(),
      createdAt: new Date().toISOString(),
      updatedAt: new Date().toISOString(),
      version: 1,
    };
    return mockApiResponse(newEntry);
  },

  async getTrialBalance() {
    const assets = mockGLAccounts.filter(a => a.type === 'ASSET');
    const liabilities = mockGLAccounts.filter(a => a.type === 'LIABILITY');
    const equity = mockGLAccounts.filter(a => a.type === 'EQUITY');
    const revenue = mockGLAccounts.filter(a => a.type === 'REVENUE');
    const expenses = mockGLAccounts.filter(a => a.type === 'EXPENSE');

    return mockApiResponse({
      assets: { total: assets.reduce((sum, a) => sum + a.balance, 0), accounts: assets },
      liabilities: { total: liabilities.reduce((sum, a) => sum + a.balance, 0), accounts: liabilities },
      equity: { total: equity.reduce((sum, a) => sum + a.balance, 0), accounts: equity },
      revenue: { total: revenue.reduce((sum, a) => sum + a.balance, 0), accounts: revenue },
      expenses: { total: expenses.reduce((sum, a) => sum + a.balance, 0), accounts: expenses },
    });
  },
};
```

### **src/data/glAccounts.ts**
```typescript
import { GLAccount } from '@/types/finance';
import { UUID } from '@/types';

export const mockGLAccounts: GLAccount[] = [
  {
    id: 'gl-001' as UUID,
    code: '1000',
    name: 'Cash - Operating Account',
    category: 'CASH_AND_EQUIVALENTS',
    type: 'ASSET',
    subType: 'Current Assets',
    normalBalance: 'DEBIT',
    balance: 3500000,
    isActive: true,
    level: 1,
    description: 'Main operating cash account',
    createdAt: '2023-01-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'system',
    version: 1,
  },
  {
    id: 'gl-002' as UUID,
    code: '1010',
    name: 'Cash - Prefund Account',
    category: 'CASH_AND_EQUIVALENTS',
    type: 'ASSET',
    subType: 'Current Assets',
    normalBalance: 'DEBIT',
    balance: 2000000,
    isActive: true,
    parentCode: '1000',
    level: 2,
    description: 'Prefund account for EWA advances',
    createdAt: '2023-01-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'system',
    version: 1,
  },
  {
    id: 'gl-003' as UUID,
    code: '1100',
    name: 'Employee Advances Receivable',
    category: 'ADVANCES',
    type: 'ASSET',
    subType: 'Current Assets',
    normalBalance: 'DEBIT',
    balance: 3550000,
    isActive: true,
    level: 1,
    description: 'Outstanding EWA advances to employees',
    createdAt: '2023-01-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'system',
    version: 1,
  },
  {
    id: 'gl-004' as UUID,
    code: '1200',
    name: 'Accounts Receivable - Employee',
    category: 'RECEIVABLES',
    type: 'ASSET',
    subType: 'Current Assets',
    normalBalance: 'DEBIT',
    balance: 4100000,
    isActive: true,
    level: 1,
    description: 'Amounts due from employees for EWA advances',
    createdAt: '2023-01-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'system',
    version: 1,
  },
  {
    id: 'gl-005' as UUID,
    code: '4000',
    name: 'Fee Income - EWA Processing',
    category: 'FEE_INCOME',
    type: 'REVENUE',
    subType: 'Operating Revenue',
    normalBalance: 'CREDIT',
    balance: 89000,
    isActive: true,
    level: 1,
    description: 'Processing fees earned from EWA transactions',
    createdAt: '2023-01-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'system',
    version: 1,
  },
  {
    id: 'gl-006' as UUID,
    code: '5000',
    name: 'Operating Expenses',
    category: 'EXPENSES',
    type: 'EXPENSE',
    subType: 'Operating Expenses',
    normalBalance: 'DEBIT',
    balance: 45000,
    isActive: true,
    level: 1,
    description: 'General operating expenses',
    createdAt: '2023-01-01',
    updatedAt: '2024-12-10',
    createdBy: 'system',
    updatedBy: 'system',
    version: 1,
  },
];
```

---

## **5. Zustand Stores**

### **src/stores/appStore.ts**
```typescript
import { create } from 'zustand';

type Theme = 'light' | 'dark';
type RightPanelTab = 'audit' | 'workflow' | 'comments' | 'history';

interface AppState {
  theme: Theme;
  sidebarCollapsed: boolean;
  rightPanelOpen: boolean;
  rightPanelTab: RightPanelTab;
  globalSearchQuery: string;
  setTheme: (theme: Theme) => void;
  toggleTheme: () => void;
  toggleSidebar: () => void;
  setSidebarCollapsed: (collapsed: boolean) => void;
  toggleRightPanel: () => void;
  setRightPanelTab: (tab: RightPanelTab) => void;
  setGlobalSearchQuery: (query: string) => void;
}

export const useAppStore = create<AppState>((set) => ({
  theme: 'light',
  sidebarCollapsed: false,
  rightPanelOpen: false,
  rightPanelTab: 'audit',
  globalSearchQuery: '',
  setTheme: (theme) => set({ theme }),
  toggleTheme: () => set((state) => ({ theme: state.theme === 'light' ? 'dark' : 'light' })),
  toggleSidebar: () => set((state) => ({ sidebarCollapsed: !state.sidebarCollapsed })),
  setSidebarCollapsed: (collapsed) => set({ sidebarCollapsed: collapsed }),
  toggleRightPanel: () => set((state) => ({ rightPanelOpen: !state.rightPanelOpen })),
  setRightPanelTab: (tab) => set({ rightPanelTab: tab }),
  setGlobalSearchQuery: (query) => set({ globalSearchQuery: query }),
}));
```

### **src/stores/financeStore.ts**
```typescript
import { create } from 'zustand';
import { EWATransaction } from '@/types/banking';
import { Company } from '@/types/finance';

interface FinanceState {
  selectedCompany: Company | null;
  selectedTransaction: EWATransaction | null;
  transactionFilters: Record<string, unknown>;
  setSelectedCompany: (company: Company | null) => void;
  setSelectedTransaction: (transaction: EWATransaction | null) => void;
  setTransactionFilters: (filters: Record<string, unknown>) => void;
  clearFilters: () => void;
}

export const useFinanceStore = create<FinanceState>((set) => ({
  selectedCompany: null,
  selectedTransaction: null,
  transactionFilters: {},
  setSelectedCompany: (company) => set({ selectedCompany: company }),
  setSelectedTransaction: (transaction) => set({ selectedTransaction: transaction }),
  setTransactionFilters: (filters) => set((state) => ({ transactionFilters: { ...state.transactionFilters, ...filters } })),
  clearFilters: () => set({ transactionFilters: {} }),
}));
```

---

## **6. React Query Hooks**

### **src/hooks/useCompanies.ts**
```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { companyService } from '@/services/companyService';
import { UUID } from '@/types';

export function useCompanies(page = 1, pageSize = 10) {
  return useQuery({
    queryKey: ['companies', page, pageSize],
    queryFn: () => companyService.getCompanies(page, pageSize),
    staleTime: 30000,
  });
}

export function useCompany(id: UUID | null) {
  return useQuery({
    queryKey: ['company', id],
    queryFn: () => companyService.getCompanyById(id!),
    enabled: !!id,
    staleTime: 30000,
  });
}

export function useCompanyStats(id: UUID | null) {
  return useQuery({
    queryKey: ['company-stats', id],
    queryFn: () => companyService.getCompanyStats(id!),
    enabled: !!id,
    staleTime: 15000,
    refetchInterval: 30000,
  });
}

export function useUpdateCompany() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, data }: { id: UUID; data: Partial<import('@/types/finance').Company> }) =>
      companyService.updateCompany(id, data),
    onSuccess: (_, variables) => {
      queryClient.invalidateQueries({ queryKey: ['company', variables.id] });
      queryClient.invalidateQueries({ queryKey: ['companies'] });
    },
  });
}
```

### **src/hooks/useTransactions.ts**
```typescript
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { transactionService } from '@/services/transactionService';
import { UUID } from '@/types';

export function useTransactions(page = 1, pageSize = 10, filters?: Record<string, unknown>) {
  return useQuery({
    queryKey: ['transactions', page, pageSize, filters],
    queryFn: () => transactionService.getTransactions(page, pageSize, filters),
    staleTime: 15000,
    refetchInterval: 60000,
  });
}

export function useTransaction(id: UUID | null) {
  return useQuery({
    queryKey: ['transaction', id],
    queryFn: () => transactionService.getTransactionById(id!),
    enabled: !!id,
    staleTime: 15000,
  });
}

export function useCreateEWARequest() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: transactionService.createEWARequest,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['transactions'] });
      queryClient.invalidateQueries({ queryKey: ['dashboard'] });
    },
  });
}

export function useApproveTransaction() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: transactionService.approveTransaction,
    onSuccess: (_, id) => {
      queryClient.invalidateQueries({ queryKey: ['transaction', id] });
      queryClient.invalidateQueries({ queryKey: ['transactions'] });
    },
  });
}

export function useRejectTransaction() {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ id, reason }: { id: UUID; reason: string }) =>
      transactionService.rejectTransaction(id, reason),
    onSuccess: (_, { id }) => {
      queryClient.invalidateQueries({ queryKey: ['transaction', id] });
      queryClient.invalidateQueries({ queryKey: ['transactions'] });
    },
  });
}
```

### **src/hooks/useDashboard.ts**
```typescript
import { useQuery } from '@tanstack/react-query';
import { dashboardKPIs, monthlyDisbursementData, recentActivities } from '@/data/dashboard';
import { mockApiResponse } from '@/services/mockApi';

export function useDashboardKPIs() {
  return useQuery({
    queryKey: ['dashboard-kpis'],
    queryFn: () => mockApiResponse(dashboardKPIs),
    staleTime: 10000,
    refetchInterval: 30000,
  });
}

export function useMonthlyDisbursement() {
  return useQuery({
    queryKey: ['monthly-disbursement'],
    queryFn: () => mockApiResponse(monthlyDisbursementData),
    staleTime: 60000,
  });
}

export function useRecentActivities() {
  return useQuery({
    queryKey: ['recent-activities'],
    queryFn: () => mockApiResponse(recentActivities),
    staleTime: 5000,
    refetchInterval: 15000,
  });
}
```

---

## **7. Layout Components**

### **src/components/layout/AppShell.tsx**
```tsx
import React from 'react';
import { Outlet } from 'react-router-dom';
import { Sidebar } from './Sidebar';
import { Header } from './Header';
import { RightPanel } from './RightPanel';
import { Breadcrumb } from './Breadcrumb';
import { useAppStore } from '@/stores/appStore';
import { cn } from '@/utils/cn';

export const AppShell: React.FC = () => {
  const { sidebarCollapsed, rightPanelOpen, theme } = useAppStore();

  return (
    <div className={cn('flex h-screen overflow-hidden', theme === 'dark' ? 'dark' : '')}>
      {/* Sidebar */}
      <aside
        className={cn(
          'fixed left-0 top-0 z-40 h-full transition-all duration-300 ease-in-out bg-finance-navy dark:bg-gray-950',
          sidebarCollapsed ? 'w-[72px]' : 'w-[264px]'
        )}
      >
        <Sidebar />
      </aside>

      {/* Main Content Area */}
      <div
        className={cn(
          'flex flex-1 flex-col transition-all duration-300 ease-in-out',
          sidebarCollapsed ? 'ml-[72px]' : 'ml-[264px]',
          rightPanelOpen ? 'mr-[360px]' : 'mr-0'
        )}
      >
        {/* Header */}
        <header className="sticky top-0 z-30 border-b bg-white dark:bg-gray-900">
          <Header />
        </header>

        {/* Breadcrumb */}
        <div className="border-b bg-muted/30 px-6 py-2">
          <Breadcrumb />
        </div>

        {/* Main Content */}
        <main className="flex-1 overflow-auto bg-gray-50/50 dark:bg-gray-950 p-6">
          <Outlet />
        </main>

        {/* Footer */}
        <footer className="border-t bg-white dark:bg-gray-900 px-6 py-2 text-xs text-muted-foreground flex items-center justify-between">
          <span>© 2024 EWA Enterprise Finance Platform v1.0.0</span>
          <span className="flex items-center gap-4">
            <span>Session: Active</span>
            <span className="w-2 h-2 rounded-full bg-green-500 animate-pulse" />
            <span>Last Sync: {new Date().toLocaleTimeString()}</span>
          </span>
        </footer>
      </div>

      {/* Right Panel */}
      {rightPanelOpen && (
        <aside className="fixed right-0 top-0 z-40 h-full w-[360px] border-l bg-white dark:bg-gray-900 shadow-lg">
          <RightPanel />
        </aside>
      )}
    </div>
  );
};
```

### **src/components/layout/Sidebar.tsx**
```tsx
import React from 'react';
import { NavLink, useLocation } from 'react-router-dom';
import { cn } from '@/utils/cn';
import { useAppStore } from '@/stores/appStore';
import {
  LayoutDashboard, Building2, Users, PiggyBank, FileText, Send, 
  Receipt, BookOpen, Building, BarChart3, GitBranch, ShieldCheck,
  Settings, Users2, ChevronLeft, ChevronRight, PanelsTopLeft,
  Landmark, Workflow, Scale, SlidersHorizontal, FileSpreadsheet
} from 'lucide-react';

interface NavItem {
  label: string;
  path: string;
  icon: React.ElementType;
  module: string;
  children?: NavItem[];
}

const navigation: NavItem[] = [
  { label: 'Dashboard', path: '/', icon: LayoutDashboard, module: 'dashboard' },
  { label: 'Company Management', path: '/companies', icon: Building2, module: 'company' },
  { label: 'Employee Management', path: '/employees', icon: Users, module: 'employee' },
  { label: 'Budget Management', path: '/budgets', icon: PiggyBank, module: 'budget' },
  { label: 'EWA Requests', path: '/requests', icon: FileText, module: 'request' },
  { label: 'Disbursement', path: '/disbursements', icon: Send, module: 'disbursement' },
  { label: 'Repayment', path: '/repayments', icon: Receipt, module: 'repayment' },
  { label: 'General Ledger', path: '/ledger', icon: BookOpen, module: 'ledger' },
  { label: 'Banking', path: '/banking', icon: Landmark, module: 'banking' },
  { label: 'Reports', path: '/reports', icon: BarChart3, module: 'reports' },
  { label: 'Workflow', path: '/workflows', icon: GitBranch, module: 'workflow' },
  { label: 'Rules Engine', path: '/rules', icon: Scale, module: 'rules' },
  { label: 'Configuration', path: '/configuration', icon: SlidersHorizontal, module: 'configuration' },
  { label: 'Administration', path: '/administration', icon: ShieldCheck, module: 'administration' },
];

export const Sidebar: React.FC = () => {
  const { sidebarCollapsed, toggleSidebar } = useAppStore();
  const location = useLocation();

  return (
    <div className="flex h-full flex-col">
      {/* Logo */}
      <div className="flex items-center gap-3 px-4 py-5 border-b border-white/10">
        <div className="w-9 h-9 rounded-lg bg-gradient-to-br from-blue-500 to-cyan-400 flex items-center justify-center shadow-lg">
          <PanelsTopLeft className="w-5 h-5 text-white" />
        </div>
        {!sidebarCollapsed && (
          <div className="flex-1 min-w-0">
            <h1 className="text-sm font-bold text-white tracking-tight truncate">EWA Platform</h1>
            <p className="text-[10px] text-blue-300/70 uppercase tracking-wider">Enterprise Finance</p>
          </div>
        )}
        <button
          onClick={toggleSidebar}
          className="text-white/60 hover:text-white transition-colors ml-auto"
        >
          {sidebarCollapsed ? <ChevronRight size={18} /> : <ChevronLeft size={18} />}
        </button>
      </div>

      {/* Navigation */}
      <nav className="flex-1 overflow-y-auto py-3 px-2 space-y-0.5">
        {navigation.map((item) => {
          const isActive = location.pathname === item.path || 
            (item.path !== '/' && location.pathname.startsWith(item.path));
          
          return (
            <NavLink
              key={item.path}
              to={item.path}
              className={cn(
                'flex items-center gap-3 px-3 py-2.5 rounded-md text-sm transition-all duration-150 group',
                isActive
                  ? 'bg-blue-600/20 text-blue-300 font-medium border border-blue-500/30'
                  : 'text-gray-400 hover:text-gray-200 hover:bg-white/5'
              )}
              title={sidebarCollapsed ? item.label : undefined}
            >
              <item.icon className={cn('w-5 h-5 flex-shrink-0', isActive ? 'text-blue-400' : 'text-gray-500 group-hover:text-gray-300')} />
              {!sidebarCollapsed && <span className="truncate">{item.label}</span>}
              {isActive && !sidebarCollapsed && (
                <div className="ml-auto w-1.5 h-1.5 rounded-full bg-blue-400" />
              )}
            </NavLink>
          );
        })}
      </nav>

      {/* Bottom Section */}
      <div className="border-t border-white/10 p-3">
        {!sidebarCollapsed && (
          <div className="flex items-center gap-2 text-xs text-gray-500">
            <div className="w-6 h-6 rounded-full bg-gradient-to-br from-purple-500 to-pink-500 flex items-center justify-center text-white text-[10px] font-bold">
              A
            </div>
            <span>Admin User</span>
          </div>
        )}
      </div>
    </div>
  );
};
```

### **src/components/layout/Header.tsx**
```tsx
import React from 'react';
import { useAppStore } from '@/stores/appStore';
import {
  Search, Bell, MessageSquare, Sparkles, Sun, Moon, 
  PanelRight, ChevronDown, User
} from 'lucide-react';

export const Header: React.FC = () => {
  const { theme, toggleTheme, toggleRightPanel, rightPanelOpen, globalSearchQuery, setGlobalSearchQuery } = useAppStore();

  return (
    <div className="flex items-center justify-between px-6 py-3">
      {/* Global Search */}
      <div className="flex-1 max-w-xl">
        <div className="relative">
          <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-muted-foreground" />
          <input
            type="text"
            placeholder="Search transactions, employees, companies... (⌘K)"
            value={globalSearchQuery}
            onChange={(e) => setGlobalSearchQuery(e.target.value)}
            className="w-full pl-10 pr-4 py-2 text-sm bg-muted/50 border border-border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-all placeholder:text-muted-foreground/60"
          />
          <kbd className="absolute right-3 top-1/2 -translate-y-1/2 text-[10px] px-1.5 py-0.5 rounded bg-muted border text-muted-foreground">
            ⌘K
          </kbd>
        </div>
      </div>

      {/* Right Actions */}
      <div className="flex items-center gap-2 ml-4">
        {/* AI Assistant */}
        <button className="relative p-2 rounded-lg hover:bg-muted transition-colors group" title="AI Assistant">
          <Sparkles className="w-5 h-5 text-purple-500 group-hover:text-purple-600" />
          <span className="absolute -top-1 -right-1 w-2.5 h-2.5 rounded-full bg-purple-500 animate-pulse" />
        </button>

        {/* Notifications */}
        <button className="relative p-2 rounded-lg hover:bg-muted transition-colors">
          <Bell className="w-5 h-5 text-muted-foreground" />
          <span className="absolute top-1 right-1 w-2 h-2 rounded-full bg-red-500 border-2 border-white" />
        </button>

        {/* Messages */}
        <button className="p-2 rounded-lg hover:bg-muted transition-colors">
          <MessageSquare className="w-5 h-5 text-muted-foreground" />
        </button>

        <div className="w-px h-6 bg-border mx-1" />

        {/* Theme Toggle */}
        <button
          onClick={toggleTheme}
          className="p-2 rounded-lg hover:bg-muted transition-colors"
        >
          {theme === 'dark' ? (
            <Sun className="w-5 h-5 text-amber-500" />
          ) : (
            <Moon className="w-5 h-5 text-muted-foreground" />
          )}
        </button>

        {/* Right Panel Toggle */}
        <button
          onClick={toggleRightPanel}
          className={`p-2 rounded-lg transition-colors ${rightPanelOpen ? 'bg-primary/10 text-primary' : 'hover:bg-muted text-muted-foreground'}`}
        >
          <PanelRight className="w-5 h-5" />
        </button>

        {/* User Profile */}
        <button className="flex items-center gap-2 ml-2 pl-2 border-l">
          <div className="w-8 h-8 rounded-full bg-gradient-to-br from-blue-500 to-purple-600 flex items-center justify-center text-white text-sm font-bold">
            A
          </div>
          <div className="hidden md:block text-left">
            <p className="text-sm font-medium">Admin User</p>
            <p className="text-xs text-muted-foreground">Super Admin</p>
          </div>
          <ChevronDown className="w-4 h-4 text-muted-foreground" />
        </button>
      </div>
    </div>
  );
};
```

### **src/components/layout/Breadcrumb.tsx**
```tsx
import React from 'react';
import { useLocation, Link } from 'react-router-dom';
import { ChevronRight, Home } from 'lucide-react';

export const Breadcrumb: React.FC = () => {
  const location = useLocation();
  const paths = location.pathname.split('/').filter(Boolean);

  const breadcrumbs = paths.map((path, index) => {
    const url = '/' + paths.slice(0, index + 1).join('/');
    const label = path.charAt(0).toUpperCase() + path.slice(1).replace(/-/g, ' ');
    return { label, url };
  });

  return (
    <nav className="flex items-center gap-1.5 text-sm">
      <Link to="/" className="text-muted-foreground hover:text-foreground transition-colors">
        <Home className="w-3.5 h-3.5" />
      </Link>
      {breadcrumbs.length > 0 && (
        <>
          <ChevronRight className="w-3.5 h-3.5 text-muted-foreground/50" />
          {breadcrumbs.map((crumb, index) => (
            <React.Fragment key={crumb.url}>
              {index > 0 && <ChevronRight className="w-3.5 h-3.5 text-muted-foreground/50" />}
              {index === breadcrumbs.length - 1 ? (
                <span className="text-foreground font-medium">{crumb.label}</span>
              ) : (
                <Link to={crumb.url} className="text-muted-foreground hover:text-foreground transition-colors">
                  {crumb.label}
                </Link>
              )}
            </React.Fragment>
          ))}
        </>
      )}
    </nav>
  );
};
```

### **src/components/layout/PageContainer.tsx**
```tsx
import React, { ReactNode } from 'react';
import { cn } from '@/utils/cn';

interface PageContainerProps {
  title: string;
  subtitle?: string;
  children: ReactNode;
  actions?: ReactNode;
  className?: string;
}

export const PageContainer: React.FC<PageContainerProps> = ({ title, subtitle, children, actions, className }) => {
  return (
    <div className={cn('space-y-6', className)}>
      {/* Page Header */}
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold tracking-tight">{title}</h1>
          {subtitle && <p className="text-sm text-muted-foreground mt-1">{subtitle}</p>}
        </div>
        {actions && <div className="flex items-center gap-3">{actions}</div>}
      </div>
      {children}
    </div>
  );
};
```

### **src/components/layout/RightPanel.tsx**
```tsx
import React from 'react';
import { useAppStore } from '@/stores/appStore';
import { cn } from '@/utils/cn';
import { X, Clock, FileText, MessageSquare, History } from 'lucide-react';

const tabs = [
  { id: 'audit' as const, label: 'Audit', icon: FileText },
  { id: 'workflow' as const, label: 'Workflow', icon: Clock },
  { id: 'comments' as const, label: 'Comments', icon: MessageSquare },
  { id: 'history' as const, label: 'History', icon: History },
];

export const RightPanel: React.FC = () => {
  const { rightPanelTab, setRightPanelTab, toggleRightPanel } = useAppStore();

  return (
    <div className="flex flex-col h-full">
      {/* Panel Header */}
      <div className="flex items-center justify-between px-4 py-3 border-b">
        <h3 className="font-semibold text-sm">Details Panel</h3>
        <button onClick={toggleRightPanel} className="p-1 hover:bg-muted rounded transition-colors">
          <X className="w-4 h-4" />
        </button>
      </div>

      {/* Tabs */}
      <div className="flex border-b">
        {tabs.map((tab) => (
          <button
            key={tab.id}
            onClick={() => setRightPanelTab(tab.id)}
            className={cn(
              'flex-1 flex items-center justify-center gap-1.5 py-2.5 text-xs font-medium transition-colors border-b-2',
              rightPanelTab === tab.id
                ? 'border-primary text-primary'
                : 'border-transparent text-muted-foreground hover:text-foreground'
            )}
          >
            <tab.icon className="w-3.5 h-3.5" />
            {tab.label}
          </button>
        ))}
      </div>

      {/* Panel Content */}
      <div className="flex-1 overflow-y-auto p-4">
        {rightPanelTab === 'audit' && (
          <div className="space-y-3">
            <p className="text-xs text-muted-foreground uppercase tracking-wider font-semibold">Audit Trail</p>
            {[1, 2, 3, 4, 5].map((i) => (
              <div key={i} className="flex gap-3 p-3 rounded-lg bg-muted/30 border">
                <div className="w-2 h-2 rounded-full bg-blue-400 mt-1.5 flex-shrink-0" />
                <div className="flex-1 min-w-0">
                  <p className="text-xs font-medium">User Action #{i}</p>
                  <p className="text-xs text-muted-foreground">Modified transaction settings</p>
                  <p className="text-[10px] text-muted-foreground mt-1">2 min ago</p>
                </div>
              </div>
            ))}
          </div>
        )}

        {rightPanelTab === 'workflow' && (
          <div className="space-y-3">
            <p className="text-xs text-muted-foreground uppercase tracking-wider font-semibold">Workflow Status</p>
            {['Submitted', 'Validated', 'Risk Check', 'Approval Pending', 'Disbursement'].map((step, i) => (
              <div key={i} className="flex items-center gap-3 p-2">
                <div className={cn(
                  'w-6 h-6 rounded-full flex items-center justify-center text-xs font-bold',
                  i < 3 ? 'bg-green-500 text-white' : i === 3 ? 'bg-amber-500 text-white animate-pulse' : 'bg-muted text-muted-foreground'
                )}>
                  {i < 3 ? '✓' : i + 1}
                </div>
                <span className="text-sm">{step}</span>
              </div>
            ))}
          </div>
        )}

        {rightPanelTab === 'comments' && (
          <p className="text-sm text-muted-foreground text-center py-8">No comments yet</p>
        )}

        {rightPanelTab === 'history' && (
          <div className="space-y-2">
            <p className="text-xs text-muted-foreground uppercase tracking-wider font-semibold">Recent History</p>
            {['Page viewed', 'Report generated', 'Transaction approved', 'Settings updated'].map((item, i) => (
              <div key={i} className="text-xs p-2 hover:bg-muted/50 rounded transition-colors cursor-pointer">
                <p>{item}</p>
                <span className="text-[10px] text-muted-foreground">{i * 5} min ago</span>
              </div>
            ))}
          </div>
        )}
      </div>
    </div>
  );
};
```

---

## **8. Common Components**

### **src/components/common/KPICard.tsx**
```tsx
import React from 'react';
import { cn } from '@/utils/cn';
import { TrendingUp, TrendingDown, Minus } from 'lucide-react';

interface KPICardProps {
  title: string;
  value: string | number;
  change?: number;
  trend?: 'up' | 'down' | 'neutral';
  icon?: React.ElementType;
  format?: 'currency' | 'number' | 'percentage';
  className?: string;
  onClick?: () => void;
}

export const KPICard: React.FC<KPICardProps> = ({
  title, value, change, trend = 'neutral', icon: Icon, format = 'currency', className, onClick
}) => {
  const formatValue = (val: string | number) => {
    if (format === 'currency') {
      return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD', minimumFractionDigits: 0, maximumFractionDigits: 0 }).format(Number(val));
    }
    if (format === 'percentage') return `${val}%`;
    return new Intl.NumberFormat('en-US').format(Number(val));
  };

  return (
    <div
      className={cn('kpi-card cursor-default', onClick && 'cursor-pointer', className)}
      onClick={onClick}
    >
      <div className="flex items-start justify-between mb-2">
        <span className="stat-label">{title}</span>
        {Icon && <Icon className="w-4 h-4 text-muted-foreground" />}
      </div>
      <div className="stat-value text-foreground">{formatValue(value)}</div>
      {change !== undefined && (
        <div className="flex items-center gap-1 mt-2">
          {trend === 'up' && <TrendingUp className="w-3.5 h-3.5 text-green-500" />}
          {trend === 'down' && <TrendingDown className="w-3.5 h-3.5 text-red-500" />}
          {trend === 'neutral' && <Minus className="w-3.5 h-3.5 text-muted-foreground" />}
          <span className={cn(
            'text-xs font-medium',
            trend === 'up' && 'text-green-600',
            trend === 'down' && 'text-red-600',
            trend === 'neutral' && 'text-muted-foreground'
          )}>
            {change > 0 ? '+' : ''}{change}%
          </span>
          <span className="text-xs text-muted-foreground">vs last month</span>
        </div>
      )}
    </div>
  );
};
```

### **src/components/common/StatusBadge.tsx**
```tsx
import React from 'react';
import { cn } from '@/utils/cn';

type StatusVariant = 'success' | 'warning' | 'danger' | 'info' | 'neutral' | 'pending';

interface StatusBadgeProps {
  status: string;
  variant?: StatusVariant;
  className?: string;
  pulse?: boolean;
}

const variantStyles: Record<StatusVariant, string> = {
  success: 'bg-green-50 text-green-700 border-green-200 dark:bg-green-950 dark:text-green-400 dark:border-green-800',
  warning: 'bg-amber-50 text-amber-700 border-amber-200 dark:bg-amber-950 dark:text-amber-400 dark:border-amber-800',
  danger: 'bg-red-50 text-red-700 border-red-200 dark:bg-red-950 dark:text-red-400 dark:border-red-800',
  info: 'bg-blue-50 text-blue-700 border-blue-200 dark:bg-blue-950 dark:text-blue-400 dark:border-blue-800',
  neutral: 'bg-gray-50 text-gray-700 border-gray-200 dark:bg-gray-800 dark:text-gray-400 dark:border-gray-700',
  pending: 'bg-purple-50 text-purple-700 border-purple-200 dark:bg-purple-950 dark:text-purple-400 dark:border-purple-800',
};

export const StatusBadge: React.FC<StatusBadgeProps> = ({ status, variant = 'neutral', className, pulse }) => {
  return (
    <span className={cn(
      'inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full text-xs font-medium border',
      variantStyles[variant],
      className
    )}>
      {pulse && <span className="w-1.5 h-1.5 rounded-full bg-current animate-pulse" />}
      {status}
    </span>
  );
};
```

### **src/components/common/DataTable.tsx**
```tsx
import React from 'react';
import {
  useReactTable,
  getCoreRowModel,
  getSortedRowModel,
  getPaginationRowModel,
  getFilteredRowModel,
  flexRender,
  ColumnDef,
  SortingState,
} from '@tanstack/react-table';
import { ChevronDown, ChevronUp, ChevronsUpDown, ChevronLeft, ChevronRight } from 'lucide-react';
import { cn } from '@/utils/cn';

interface DataTableProps<T> {
  columns: ColumnDef<T>[];
  data: T[];
  totalCount?: number;
  pageSize?: number;
  onRowClick?: (row: T) => void;
  isLoading?: boolean;
  className?: string;
}

export function DataTable<T>({
  columns,
  data,
  totalCount,
  pageSize = 10,
  onRowClick,
  isLoading = false,
  className,
}: DataTableProps<T>) {
  const [sorting, setSorting] = React.useState<SortingState>([]);

  const table = useReactTable({
    data,
    columns,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
    state: { sorting },
    onSortingChange: setSorting,
    initialState: { pagination: { pageSize } },
  });

  if (isLoading) {
    return (
      <div className="space-y-3">
        {Array.from({ length: 5 }).map((_, i) => (
          <div key={i} className="h-12 bg-muted/50 animate-pulse rounded" />
        ))}
      </div>
    );
  }

  return (
    <div className={cn('rounded-lg border overflow-hidden', className)}>
      <div className="overflow-x-auto">
        <table className="enterprise-table">
          <thead>
            {table.getHeaderGroups().map((headerGroup) => (
              <tr key={headerGroup.id}>
                {headerGroup.headers.map((header) => (
                  <th
                    key={header.id}
                    onClick={header.column.getToggleSortingHandler()}
                    className={cn(header.column.getCanSort() && 'cursor-pointer select-none')}
                  >
                    <div className="flex items-center gap-1">
                      {flexRender(header.column.columnDef.header, header.getContext())}
                      {header.column.getCanSort() && (
                        <span className="text-muted-foreground">
                          {header.column.getIsSorted() === 'asc' ? (
                            <ChevronUp className="w-3.5 h-3.5" />
                          ) : header.column.getIsSorted() === 'desc' ? (
                            <ChevronDown className="w-3.5 h-3.5" />
                          ) : (
                            <ChevronsUpDown className="w-3.5 h-3.5 opacity-30" />
                          )}
                        </span>
                      )}
                    </div>
                  </th>
                ))}
              </tr>
            ))}
          </thead>
          <tbody>
            {table.getRowModel().rows.map((row) => (
              <tr
                key={row.id}
                onClick={() => onRowClick?.(row.original)}
                className={cn(
                  'transition-colors',
                  onRowClick && 'cursor-pointer hover:bg-muted/50'
                )}
              >
                {row.getVisibleCells().map((cell) => (
                  <td key={cell.id}>
                    {flexRender(cell.column.columnDef.cell, cell.getContext())}
                  </td>
                ))}
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      {/* Pagination */}
      <div className="flex items-center justify-between px-4 py-3 border-t bg-muted/20">
        <span className="text-sm text-muted-foreground">
          {totalCount ? `Showing ${table.getState().pagination.pageIndex * pageSize + 1}-${Math.min((table.getState().pagination.pageIndex + 1) * pageSize, totalCount)} of ${totalCount}` : `${data.length} rows`}
        </span>
        <div className="flex items-center gap-2">
          <button
            onClick={() => table.previousPage()}
            disabled={!table.getCanPreviousPage()}
            className="p-1 rounded hover:bg-muted disabled:opacity-30 disabled:cursor-not-allowed"
          >
            <ChevronLeft className="w-4 h-4" />
          </button>
          <span className="text-sm px-2">
            {table.getState().pagination.pageIndex + 1} / {table.getPageCount()}
          </span>
          <button
            onClick={() => table.nextPage()}
            disabled={!table.getCanNextPage()}
            className="p-1 rounded hover:bg-muted disabled:opacity-30 disabled:cursor-not-allowed"
          >
            <ChevronRight className="w-4 h-4" />
          </button>
        </div>
      </div>
    </div>
  );
}
```

### **src/components/common/SearchBar.tsx**
```tsx
import React from 'react';
import { Search, X } from 'lucide-react';
import { cn } from '@/utils/cn';

interface SearchBarProps {
  value: string;
  onChange: (value: string) => void;
  placeholder?: string;
  className?: string;
}

export const SearchBar: React.FC<SearchBarProps> = ({ value, onChange, placeholder = 'Search...', className }) => {
  return (
    <div className={cn('relative', className)}>
      <Search className="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-muted-foreground" />
      <input
        type="text"
        value={value}
        onChange={(e) => onChange(e.target.value)}
        placeholder={placeholder}
        className="w-full pl-9 pr-8 py-2 text-sm bg-white dark:bg-gray-900 border border-border rounded-lg focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary transition-all"
      />
      {value && (
        <button
          onClick={() => onChange('')}
          className="absolute right-2 top-1/2 -translate-y-1/2 p-0.5 hover:bg-muted rounded"
        >
          <X className="w-3.5 h-3.5 text-muted-foreground" />
        </button>
      )}
    </div>
  );
};
```

---

## **9. Module Pages**

### **src/modules/dashboard/DashboardPage.tsx**
```tsx
import React from 'react';
import { PageContainer } from '@/components/layout/PageContainer';
import { KPICard } from '@/components/common/KPICard';
import { useDashboardKPIs, useMonthlyDisbursement, useRecentActivities } from '@/hooks/useDashboard';
import {
  LineChart, Line, BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, ResponsiveContainer,
  PieChart, Pie, Cell, Legend, AreaChart, Area
} from 'recharts';
import {
  Wallet, Receipt, ArrowDownToLine, ArrowUpFromLine, 
  PiggyBank, TrendingUp, DollarSign, Activity,
  Download, RefreshCw, Filter
} from 'lucide-react';
import { StatusBadge } from '@/components/common/StatusBadge';
import { formatCurrency } from '@/utils/formatters';

const COLORS = ['#3b82f6', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6', '#06b6d4'];

export const DashboardPage: React.FC = () => {
  const { data: kpis, isLoading: kpisLoading } = useDashboardKPIs();
  const { data: disbursementData, isLoading: chartLoading } = useMonthlyDisbursement();
  const { data: activities } = useRecentActivities();

  return (
    <PageContainer
      title="Executive Dashboard"
      subtitle="Real-time overview of your EWA platform performance"
      actions={
        <>
          <button className="flex items-center gap-2 px-3 py-2 text-sm border rounded-lg hover:bg-muted transition-colors">
            <Filter className="w-4 h-4" /> Filter
          </button>
          <button className="flex items-center gap-2 px-3 py-2 text-sm border rounded-lg hover:bg-muted transition-colors">
            <RefreshCw className="w-4 h-4" /> Refresh
          </button>
          <button className="flex items-center gap-2 px-3 py-2 text-sm bg-primary text-primary-foreground rounded-lg hover:bg-primary/90 transition-colors">
            <Download className="w-4 h-4" /> Export
          </button>
        </>
      }
    >
      {/* KPI Cards Row 1 */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <KPICard
          title="Available Prefund"
          value={kpis?.availablePrefund.value ?? 0}
          change={kpis?.availablePrefund.change}
          trend="up"
          icon={Wallet}
          format="currency"
        />
        <KPICard
          title="Outstanding Advances"
          value={kpis?.outstandingAdvances.value ?? 0}
          change={kpis?.outstandingAdvances.change}
          trend="down"
          icon={Receipt}
          format="currency"
        />
        <KPICard
          title="Total Receivables"
          value={kpis?.totalReceivables.value ?? 0}
          change={kpis?.totalReceivables.change}
          trend="up"
          icon={ArrowDownToLine}
          format="currency"
        />
        <KPICard
          title="Monthly Collections"
          value={kpis?.monthlyCollections.value ?? 0}
          change={kpis?.monthlyCollections.change}
          trend="up"
          icon={ArrowUpFromLine}
          format="currency"
        />
      </div>

      {/* KPI Cards Row 2 */}
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        <KPICard
          title="Settlement Amount"
          value={kpis?.settlementAmount.value ?? 0}
          change={kpis?.settlementAmount.change}
          trend="up"
          icon={PiggyBank}
          format="currency"
        />
        <KPICard
          title="Fee Revenue"
          value={kpis?.feeRevenue.value ?? 0}
          change={kpis?.feeRevenue.change}
          trend="up"
          icon={TrendingUp}
          format="currency"
        />
        <KPICard
          title="Operating Expense"
          value={kpis?.operatingExpense.value ?? 0}
          change={kpis?.operatingExpense.change}
          trend="down"
          icon={Activity}
          format="currency"
        />
        <KPICard
          title="Net Profit"
          value={kpis?.netProfit.value ?? 0}
          change={kpis?.netProfit.change}
          trend="up"
          icon={DollarSign}
          format="currency"
          className="border-2 border-green-300 dark:border-green-700 bg-green-50/50 dark:bg-green-950/30"
        />
      </div>

      {/* Charts Section */}
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        {/* Monthly Disbursement Chart */}
        <div className="lg:col-span-2 rounded-xl border bg-card p-5 shadow-sm">
          <h3 className="font-semibold mb-4">Monthly Disbursement Trend</h3>
          <ResponsiveContainer width="100%" height={300}>
            <AreaChart data={disbursementData}>
              <defs>
                <linearGradient id="disbursementGrad" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="5%" stopColor="#3b82f6" stopOpacity={0.3} />
                  <stop offset="95%" stopColor="#3b82f6" stopOpacity={0} />
                </linearGradient>
              </defs>
              <CartesianGrid strokeDasharray="3 3" stroke="#e5e7eb" />
              <XAxis dataKey="month" fontSize={12} />
              <YAxis fontSize={12} tickFormatter={(v) => `$${(v / 1000000).toFixed(1)}M`} />
              <Tooltip formatter={(value: number) => [`$${value.toLocaleString()}`, 'Amount']} />
              <Area type="monotone" dataKey="amount" stroke="#3b82f6" fill="url(#disbursementGrad)" strokeWidth={2} />
            </AreaChart>
          </ResponsiveContainer>
        </div>

        {/* Budget Usage Pie Chart */}
        <div className="rounded-xl border bg-card p-5 shadow-sm">
          <h3 className="font-semibold mb-4">Budget Utilization</h3>
          <ResponsiveContainer width="100%" height={300}>
            <PieChart>
              <Pie
                data={[
                  { name: 'TechVision Used', value: 1800000 },
                  { name: 'TechVision Remaining', value: 3200000 },
                  { name: 'GLP Used', value: 2500000 },
                  { name: 'GLP Remaining', value: 5500000 },
                ]}
                cx="50%" cy="50%" innerRadius={60} outerRadius={110}
                dataKey="value" paddingAngle={2}
              >
                {[0, 1, 2, 3].map((i) => (
                  <Cell key={i} fill={COLORS[i % COLORS.length]} />
                ))}
              </Pie>
              <Tooltip formatter={(value: number) => [`$${value.toLocaleString()}`, 'Amount']} />
              <Legend />
            </PieChart>
          </ResponsiveContainer>
        </div>
      </div>

      {/* Bottom Section */}
      <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
        {/* Recent Activity Feed */}
        <div className="rounded-xl border bg-card p-5 shadow-sm">
          <h3 className="font-semibold mb-4">Recent Activity</h3>
          <div className="space-y-3">
            {activities?.map((activity) => (
              <div key={activity.id} className="flex items-center justify-between p-3 rounded-lg bg-muted/30 hover:bg-muted/50 transition-colors">
                <div className="flex-1 min-w-0">
                  <p className="text-sm font-medium truncate">{activity.user}</p>
                  <p className="text-xs text-muted-foreground">{activity.action}</p>
                </div>
                <div className="text-right flex-shrink-0 ml-3">
                  <p className="text-sm font-mono">{formatCurrency(activity.amount)}</p>
                  <StatusBadge
                    status={activity.status}
                    variant={activity.status === 'COMPLETED' ? 'success' : activity.status === 'PENDING' ? 'warning' : 'info'}
                  />
                </div>
              </div>
            ))}
          </div>
        </div>

        {/* Bank Balances */}
        <div className="rounded-xl border bg-card p-5 shadow-sm">
          <h3 className="font-semibold mb-4">Bank Account Balances</h3>
          <div className="space-y-4">
            {[
              { bank: 'JPMorgan Chase (Operating)', balance: 3500000, color: 'bg-blue-500' },
              { bank: 'SVB (Prefund)', balance: 2000000, color: 'bg-green-500' },
              { bank: 'Bank of America (Operating)', balance: 4800000, color: 'bg-purple-500' },
            ].map((account) => (
              <div key={account.bank} className="space-y-1">
                <div className="flex justify-between text-sm">
                  <span>{account.bank}</span>
                  <span className="font-mono font-medium">{formatCurrency(account.balance)}</span>
                </div>
                <div className="w-full h-2 bg-muted rounded-full overflow-hidden">
                  <div
                    className={`h-full ${account.color} rounded-full transition-all`}
                    style={{ width: `${Math.min(100, (account.balance / 5000000) * 100)}%` }}
                  />
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    </PageContainer>
  );
};
```

### **src/modules/company/CompanyListPage.tsx**
```tsx
import React, { useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { PageContainer } from '@/components/layout/PageContainer';
import { DataTable } from '@/components/common/DataTable';
import { SearchBar } from '@/components/common/SearchBar';
import { StatusBadge } from '@/components/common/StatusBadge';
import { KPICard } from '@/components/common/KPICard';
import { useCompanies } from '@/hooks/useCompanies';
import { ColumnDef } from '@tanstack/react-table';
import { Company } from '@/types/finance';
import { formatCurrency } from '@/utils/formatters';
import { Plus, Building2, Users, CreditCard, Wallet } from 'lucide-react';

export const CompanyListPage: React.FC = () => {
  const navigate = useNavigate();
  const [search, setSearch] = useState('');
  const { data, isLoading } = useCompanies();

  const columns: ColumnDef<Company>[] = [
    { accessorKey: 'legalName', header: 'Company Name', cell: ({ row }) => (
      <div>
        <p className="font-medium">{row.original.legalName}</p>
        <p className="text-xs text-muted-foreground">{row.original.registrationNumber}</p>
      </div>
    )},
    { accessorKey: 'industry', header: 'Industry' },
    { accessorKey: 'employeeCount', header: 'Employees', cell: ({ row }) => (
      <span className="font-mono">{row.original.employeeCount.toLocaleString()}</span>
    )},
    { accessorKey: 'creditLimit', header: 'Credit Limit', cell: ({ row }) => (
      <span className="font-mono">{formatCurrency(row.original.creditLimit)}</span>
    )},
    { accessorKey: 'totalOutstanding', header: 'Outstanding', cell: ({ row }) => (
      <span className="font-mono text-amber-600">{formatCurrency(row.original.totalOutstanding)}</span>
    )},
    { accessorKey: 'status', header: 'Status', cell: ({ row }) => (
      <StatusBadge
        status={row.original.status}
        variant={row.original.status === 'ACTIVE' ? 'success' : 'warning'}
      />
    )},
  ];

  return (
    <PageContainer
      title="Company Management"
      subtitle="Manage all employer companies on the platform"
      actions={
        <button className="flex items-center gap-2 px-4 py-2 bg-primary text-primary-foreground rounded-lg hover:bg-primary/90 transition-colors">
          <Plus className="w-4 h-4" /> Add Company
        </button>
      }
    >
      {/* Stats */}
      <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
        <KPICard title="Total Companies" value={data?.total ?? 0} format="number" icon={Building2} />
        <KPICard title="Total Employees" value={4450} format="number" icon={Users} />
        <KPICard title="Total Credit Limit" value={13000000} format="currency" icon={CreditCard} />
        <KPICard title="Total Outstanding" value={3550000} format="currency" icon={Wallet} />
      </div>

      {/* Search & Table */}
      <div className="space-y-4">
        <SearchBar value={search} onChange={setSearch} placeholder="Search companies..." className="max-w-md" />
        <DataTable
          columns={columns}
          data={data?.data ?? []}
          totalCount={data?.total}
          isLoading={isLoading}
          onRowClick={(company) => navigate(`/companies/${company.id}`)}
        />
      </div>
    </PageContainer>
  );
};
```

### **src/modules/request/EWARequestPage.tsx**
```tsx
import React, { useState } from 'react';
import { PageContainer } from '@/components/layout/PageContainer';
import { DataTable } from '@/components/common/DataTable';
import { SearchBar } from '@/components/common/SearchBar';
import { StatusBadge } from '@/components/common/StatusBadge';
import { useTransactions, useApproveTransaction, useRejectTransaction } from '@/hooks/useTransactions';
import { ColumnDef } from '@tanstack/react-table';
import { EWATransaction } from '@/types/banking';
import { formatCurrency } from '@/utils/formatters';
import { Check, X, Eye, Clock, AlertTriangle } from 'lucide-react';
import { cn } from '@/utils/cn';

export const EWARequestPage: React.FC = () => {
  const [search, setSearch] = useState('');
  const [filter, setFilter] = useState<string>('ALL');
  const { data, isLoading } = useTransactions(1, 10, filter !== 'ALL' ? { status: filter } : {});
  const approveMutation = useApproveTransaction();
  const rejectMutation = useRejectTransaction();

  const columns: ColumnDef<EWATransaction>[] = [
    { accessorKey: 'transactionNumber', header: 'Transaction #', cell: ({ row }) => (
      <span className="font-mono text-sm">{row.original.transactionNumber}</span>
    )},
    { accessorKey: 'requestAmount', header: 'Amount', cell: ({ row }) => (
      <span className="font-mono font-medium">{formatCurrency(row.original.requestAmount)}</span>
    )},
    { accessorKey: 'feeAmount', header: 'Fee', cell: ({ row }) => (
      <span className="font-mono text-muted-foreground">{formatCurrency(row.original.feeAmount)}</span>
    )},
    { accessorKey: 'netDisbursementAmount', header: 'Net Amount', cell: ({ row }) => (
      <span className="font-mono font-medium text-green-600">{formatCurrency(row.original.netDisbursementAmount)}</span>
    )},
    { accessorKey: 'status', header: 'Status', cell: ({ row }) => {
      const statusMap: Record<string, { variant: 'success' | 'warning' | 'danger' | 'info' | 'pending'; label: string }> = {
        SUBMITTED: { variant: 'info', label: 'Submitted' },
        VALIDATED: { variant: 'info', label: 'Validated' },
        APPROVED: { variant: 'success', label: 'Approved' },
        DISBURSED: { variant: 'success', label: 'Disbursed' },
        REJECTED: { variant: 'danger', label: 'Rejected' },
        CANCELLED: { variant: 'neutral', label: 'Cancelled' },
      };
      const s = statusMap[row.original.status] || { variant: 'neutral' as const, label: row.original.status };
      return <StatusBadge status={s.label} variant={s.variant} pulse={row.original.status === 'SUBMITTED'} />;
    }},
    { accessorKey: 'requestDate', header: 'Date', cell: ({ row }) => (
      <span className="text-sm">{new Date(row.original.requestDate).toLocaleDateString()}</span>
    )},
    { id: 'actions', header: '', cell: ({ row }) => (
      <div className="flex items-center gap-1">
        {row.original.status === 'SUBMITTED' && (
          <>
            <button
              onClick={(e) => { e.stopPropagation(); approveMutation.mutate(row.original.id); }}
              className="p-1.5 rounded hover:bg-green-100 text-green-600 transition-colors"
              title="Approve"
            >
              <Check className="w-4 h-4" />
            </button>
            <button
              onClick={(e) => { e.stopPropagation(); rejectMutation.mutate({ id: row.original.id, reason: 'Manual rejection' }); }}
              className="p-1.5 rounded hover:bg-red-100 text-red-600 transition-colors"
              title="Reject"
            >
              <X className="w-4 h-4" />
            </button>
          </>
        )}
        <button className="p-1.5 rounded hover:bg-muted transition-colors" title="View Details">
          <Eye className="w-4 h-4" />
        </button>
      </div>
    )},
  ];

  return (
    <PageContainer
      title="EWA Request Queue"
      subtitle="Process and manage earned wage access requests"
    >
      {/* Filter Pills */}
      <div className="flex items-center gap-2 flex-wrap">
        {['ALL', 'SUBMITTED', 'APPROVED', 'DISBURSED', 'REJECTED'].map((f) => (
          <button
            key={f}
            onClick={() => setFilter(f)}
            className={cn(
              'px-3 py-1.5 text-sm rounded-full border transition-colors',
              filter === f ? 'bg-primary text-primary-foreground border-primary' : 'hover:bg-muted'
            )}
          >
            {f === 'ALL' ? 'All Requests' : f.charAt(0) + f.slice(1).toLowerCase()}
          </button>
        ))}
      </div>

      <div className="flex items-center gap-4">
        <SearchBar value={search} onChange={setSearch} placeholder="Search by transaction number..." className="max-w-md" />
      </div>

      <DataTable
        columns={columns}
        data={data?.data ?? []}
        totalCount={data?.total}
        isLoading={isLoading}
      />

      {/* Summary Stats */}
      <div className="grid grid-cols-3 gap-4 p-4 rounded-lg bg-muted/30 border">
        <div className="text-center">
          <p className="text-sm text-muted-foreground">Pending Review</p>
          <p className="text-xl font-bold text-amber-600">12</p>
        </div>
        <div className="text-center border-x">
          <p className="text-sm text-muted-foreground">Auto-Approved Today</p>
          <p className="text-xl font-bold text-green-600">28</p>
        </div>
        <div className="text-center">
          <p className="text-sm text-muted-foreground">Flagged for Review</p>
          <p className="text-xl font-bold text-red-600">3</p>
        </div>
      </div>
    </PageContainer>
  );
};
```

### **src/modules/ledger/LedgerPage.tsx**
```tsx
import React, { useState } from 'react';
import { PageContainer } from '@/components/layout/PageContainer';
import { DataTable } from '@/components/common/DataTable';
import { SearchBar } from '@/components/common/SearchBar';
import { StatusBadge } from '@/components/common/StatusBadge';
import { ColumnDef } from '@tanstack/react-table';
import { GLAccount } from '@/types/finance';
import { formatCurrency } from '@/utils/formatters';
import { ledgerService } from '@/services/ledgerService';
import { useQuery } from '@tanstack/react-query';
import { BookOpen, FileSpreadsheet, Download } from 'lucide-react';

export const LedgerPage: React.FC = () => {
  const [search, setSearch] = useState('');
  const { data: glAccounts, isLoading } = useQuery({
    queryKey: ['gl-accounts'],
    queryFn: () => ledgerService.getGLAccounts(),
  });

  const { data: trialBalance } = useQuery({
    queryKey: ['trial-balance'],
    queryFn: () => ledgerService.getTrialBalance(),
  });

  const columns: ColumnDef<GLAccount>[] = [
    { accessorKey: 'code', header: 'Account Code', cell: ({ row }) => (
      <span className="font-mono text-sm font-medium">{row.original.code}</span>
    )},
    { accessorKey: 'name', header: 'Account Name' },
    { accessorKey: 'type', header: 'Type', cell: ({ row }) => (
      <StatusBadge
        status={row.original.type}
        variant={row.original.type === 'ASSET' ? 'info' : row.original.type === 'LIABILITY' ? 'warning' : row.original.type === 'REVENUE' ? 'success' : 'neutral'}
      />
    )},
    { accessorKey: 'category', header: 'Category' },
    { accessorKey: 'normalBalance', header: 'Normal Balance', cell: ({ row }) => (
      <span className={row.original.normalBalance === 'DEBIT' ? 'text-blue-600' : 'text-red-600'}>
        {row.original.normalBalance}
      </span>
    )},
    { accessorKey: 'balance', header: 'Balance', cell: ({ row }) => (
      <span className={cn(
        'font-mono font-medium',
        row.original.balance >= 0 ? 'text-green-600' : 'text-red-600'
      )}>
        {formatCurrency(row.original.balance)}
      </span>
    )},
  ];

  return (
    <PageContainer
      title="General Ledger"
      subtitle="Chart of accounts and financial entries"
      actions={
        <>
          <button className="flex items-center gap-2 px-3 py-2 text-sm border rounded-lg hover:bg-muted">
            <FileSpreadsheet className="w-4 h-4" /> Trial Balance
          </button>
          <button className="flex items-center gap-2 px-3 py-2 text-sm bg-primary text-primary-foreground rounded-lg hover:bg-primary/90">
            <Download className="w-4 h-4" /> Export GL
          </button>
        </>
      }
    >
      {/* GL Summary */}
      <div className="grid grid-cols-5 gap-4">
        {[
          { label: 'Total Assets', value: trialBalance?.assets.total ?? 0, color: 'text-blue-600' },
          { label: 'Total Liabilities', value: trialBalance?.liabilities.total ?? 0, color: 'text-amber-600' },
          { label: 'Total Equity', value: trialBalance?.equity.total ?? 0, color: 'text-purple-600' },
          { label: 'Total Revenue', value: trialBalance?.revenue.total ?? 0, color: 'text-green-600' },
          { label: 'Total Expenses', value: trialBalance?.expenses.total ?? 0, color: 'text-red-600' },
        ].map((item) => (
          <div key={item.label} className="kpi-card text-center">
            <p className="stat-label">{item.label}</p>
            <p className={`text-lg font-bold ${item.color}`}>{formatCurrency(item.value)}</p>
          </div>
        ))}
      </div>

      <SearchBar value={search} onChange={setSearch} placeholder="Search GL accounts..." className="max-w-md" />
      
      <DataTable
        columns={columns}
        data={glAccounts?.data ?? []}
        totalCount={glAccounts?.total}
        isLoading={isLoading}
      />
    </PageContainer>
  );
};

// Need to import cn for the LedgerPage
import { cn } from '@/utils/cn';
```

---

## **10. Router Configuration**

### **src/app/router.tsx**
```tsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import { AppShell } from '@/components/layout/AppShell';
import { DashboardPage } from '@/modules/dashboard/DashboardPage';
import { CompanyListPage } from '@/modules/company/CompanyListPage';
import { CompanyProfilePage } from '@/modules/company/CompanyProfilePage';
import { EmployeeListPage } from '@/modules/employee/EmployeeListPage';
import { EWARequestPage } from '@/modules/request/EWARequestPage';
import { DisbursementPage } from '@/modules/disbursement/DisbursementPage';
import { RepaymentPage } from '@/modules/repayment/RepaymentPage';
import { LedgerPage } from '@/modules/ledger/LedgerPage';
import { BankingPage } from '@/modules/banking/BankingPage';
import { ReportsPage } from '@/modules/reports/ReportsPage';
import { WorkflowPage } from '@/modules/workflow/WorkflowPage';
import { RulesPage } from '@/modules/rules/RulesPage';
import { ConfigurationPage } from '@/modules/configuration/ConfigurationPage';
import { AdministrationPage } from '@/modules/administration/AdministrationPage';

const router = createBrowserRouter([
  {
    path: '/',
    element: <AppShell />,
    children: [
      { index: true, element: <DashboardPage /> },
      { path: 'companies', element: <CompanyListPage /> },
      { path: 'companies/:id', element: <CompanyProfilePage /> },
      { path: 'employees', element: <EmployeeListPage /> },
      { path: 'requests', element: <EWARequestPage /> },
      { path: 'disbursements', element: <DisbursementPage /> },
      { path: 'repayments', element: <RepaymentPage /> },
      { path: 'ledger', element: <LedgerPage /> },
      { path: 'banking', element: <BankingPage /> },
      { path: 'reports', element: <ReportsPage /> },
      { path: 'workflows', element: <WorkflowPage /> },
      { path: 'rules', element: <RulesPage /> },
      { path: 'configuration', element: <ConfigurationPage /> },
      { path: 'administration', element: <AdministrationPage /> },
    ],
  },
]);

export const AppRouter: React.FC = () => <RouterProvider router={router} />;
```

### **src/app/providers.tsx**
```tsx
import React from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { Toaster } from 'sonner';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 2,
      staleTime: 10000,
      refetchOnWindowFocus: false,
    },
    mutations: {
      retry: 1,
    },
  },
});

export const AppProviders: React.FC<{ children: React.ReactNode }> = ({ children }) => {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <Toaster
        position="top-right"
        richColors
        closeButton
        expand
        toastOptions={{
          duration: 4000,
          style: { fontSize: '14px' },
        }}
      />
    </QueryClientProvider>
  );
};
```

---

## **11. Entry Point & Utility Files**

### **src/main.tsx**
```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { App } from './App';
import './index.css';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

### **src/App.tsx**
```tsx
import React from 'react';
import { AppProviders } from './app/providers';
import { AppRouter } from './app/router';
import { useAppStore } from './stores/appStore';

export const App: React.FC = () => {
  const theme = useAppStore((state) => state.theme);

  React.useEffect(() => {
    document.documentElement.classList.toggle('dark', theme === 'dark');
  }, [theme]);

  return (
    <AppProviders>
      <AppRouter />
    </AppProviders>
  );
};
```

### **src/utils/formatters.ts**
```typescript
export function formatCurrency(amount: number, currency = 'USD'): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency,
    minimumFractionDigits: 0,
    maximumFractionDigits: 2,
  }).format(amount);
}

export function formatNumber(num: number): string {
  return new Intl.NumberFormat('en-US').format(num);
}

export function formatDate(date: string | Date): string {
  return new Intl.DateTimeFormat('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
  }).format(new Date(date));
}

export function formatDateTime(date: string | Date): string {
  return new Intl.DateTimeFormat('en-US', {
    year: 'numeric',
    month: 'short',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  }).format(new Date(date));
}

export function truncateAddress(address: string, chars = 4): string {
  if (!address || address.length <= chars * 2 + 4) return address;
  return `${address.slice(0, chars)}...${address.slice(-chars)}`;
}
```

### **src/utils/cn.ts**
```typescript
import { clsx, type ClassValue } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

### **src/utils/constants.ts**
```typescript
export const APP_NAME = 'EWA Enterprise Finance Platform';
export const APP_VERSION = '1.0.0';
export const DEFAULT_PAGE_SIZE = 10;
export const MAX_PAGE_SIZE = 100;
export const CURRENCY = 'USD';
export const DEFAULT_COUNTRY = 'USA';
export const SESSION_TIMEOUT = 30 * 60 * 1000; // 30 minutes
```

---

## **12. Remaining Module Pages (Stubs)**

### **src/modules/company/CompanyProfilePage.tsx**
```tsx
import React from 'react';
import { useParams } from 'react-router-dom';
import { PageContainer } from '@/components/layout/PageContainer';
import { useCompany, useCompanyStats } from '@/hooks/useCompanies';
import { KPICard } from '@/components/common/KPICard';
import { formatCurrency } from '@/utils/formatters';
import { Building2, CreditCard, Users, Wallet, MapPin, Mail, Phone, Edit } from 'lucide-react';
import { UUID } from '@/types';

export const CompanyProfilePage: React.FC = () => {
  const { id } = useParams<{ id: string }>();
  const { data: company, isLoading } = useCompany(id as UUID);
  const { data: stats } = useCompanyStats(id as UUID);

  if (isLoading) return <div className="p-8 text-center">Loading...</div>;
  if (!company) return <div className="p-8 text-center">Company not found</div>;

  return (
    <PageContainer
      title={company.legalName}
      subtitle={`${company.industry} | ${company.registrationNumber}`}
      actions={
        <button className="flex items-center gap-2 px-4 py-2 bg-primary text-primary-foreground rounded-lg">
          <Edit className="w-4 h-4" /> Edit Company
        </button>
      }
    >
      {/* Company Overview */}
      <div className="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div className="lg:col-span-2 space-y-6">
          <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
            <KPICard title="Credit Limit" value={company.creditLimit} format="currency" icon={CreditCard} />
            <KPICard title="Available Credit" value={company.availableCredit} format="currency" icon={Wallet} />
            <KPICard title="Outstanding" value={company.totalOutstanding} format="currency" icon={Wallet} />
            <KPICard title="Employees" value={company.employeeCount} format="number" icon={Users} />
          </div>

          {/* Company Details */}
          <div className="rounded-xl border p-6 space-y-4">
            <h3 className="font-semibold">Company Information</h3>
            <div className="grid grid-cols-2 gap-4 text-sm">
              <div className="flex items-center gap-2">
                <MapPin className="w-4 h-4 text-muted-foreground" />
                <span>{company.address.street}, {company.address.city}, {company.address.state} {company.address.postalCode}</span>
              </div>
              <div className="flex items-center gap-2">
                <Mail className="w-4 h-4 text-muted-foreground" />
                <span>{company.contactEmail}</span>
              </div>
              <div className="flex items-center gap-2">
                <Phone className="w-4 h-4 text-muted-foreground" />
                <span>{company.contactPhone}</span>
              </div>
              <div className="flex items-center gap-2">
                <Building2 className="w-4 h-4 text-muted-foreground" />
                <span>Tax ID: {company.taxId}</span>
              </div>
            </div>
          </div>

          {/* Fee Policy */}
          <div className="rounded-xl border p-6">
            <h3 className="font-semibold mb-3">Fee Policy: {company.feeStructure.name}</h3>
            <div className="grid grid-cols-3 gap-3 text-sm">
              <div className="p-3 bg-muted/30 rounded">
                <p className="text-muted-foreground">Processing Fee</p>
                <p className="font-medium">{company.feeStructure.processingFee}%</p>
              </div>
              <div className="p-3 bg-muted/30 rounded">
                <p className="text-muted-foreground">Service Charge</p>
                <p className="font-medium">{company.feeStructure.serviceCharge}%</p>
              </div>
              <div className="p-3 bg-muted/30 rounded">
                <p className="text-muted-foreground">Late Fee</p>
                <p className="font-medium">{company.feeStructure.lateFee}%</p>
              </div>
            </div>
          </div>
        </div>

        {/* Sidebar */}
        <div className="space-y-4">
          <div className="rounded-xl border p-5">
            <h3 className="font-semibold mb-3">Bank Accounts</h3>
            {company.bankAccounts.map((ba) => (
              <div key={ba.id} className="p-3 mb-2 bg-muted/30 rounded-lg">
                <p className="font-medium text-sm">{ba.bankName}</p>
                <p className="text-xs text-muted-foreground">{ba.accountType} • {ba.accountNumber}</p>
                <p className="font-mono text-sm mt-1">{formatCurrency(ba.balance)}</p>
              </div>
            ))}
          </div>
        </div>
      </div>
    </PageContainer>
  );
};
```

### **src/modules/employee/EmployeeListPage.tsx**
```tsx
import React, { useState } from 'react';
import { PageContainer } from '@/components/layout/PageContainer';
import { DataTable } from '@/components/common/DataTable';
import { SearchBar } from '@/components/common/SearchBar';
import { StatusBadge } from '@/components/common/StatusBadge';
import { ColumnDef } from '@tanstack/react-table';
import { Employee } from '@/types/employee';
import { formatCurrency } from '@/utils/formatters';
import { mockEmployees } from '@/data/employees';
import { mockApiResponse } from '@/services/mockApi';
import { useQuery } from '@tanstack/react-query';

export const EmployeeListPage: React.FC = () => {
  const [search, setSearch] = useState('');
  const { data, isLoading } = useQuery({
    queryKey: ['employees'],
    queryFn: () => mockApiResponse(mockEmployees),
  });

  const columns: ColumnDef<Employee>[] = [
    { accessorKey: 'employeeId', header: 'Employee ID', cell: ({ row }) => (
      <span className="font-mono text-sm">{row.original.employeeId}</span>
    )},
    { accessorKey: 'firstName', header: 'Name', cell: ({ row }) => (
      <span>{row.original.firstName} {row.original.lastName}</span>
    )},
    { accessorKey: 'department', header: 'Department' },
    { accessorKey: 'monthlySalary', header: 'Salary', cell: ({ row }) => (
      <span className="font-mono">{formatCurrency(row.original.monthlySalary)}</span>
    )},
    { accessorKey: 'ewaAvailableLimit', header: 'EWA Limit', cell: ({ row }) => (
      <span className="font-mono">{formatCurrency(row.original.ewaAvailableLimit)}</span>
    )},
    { accessorKey: 'ewaOutstandingAmount', header: 'Outstanding', cell: ({ row }) => (
      <span className="font-mono text-amber-600">{formatCurrency(row.original.ewaOutstandingAmount)}</span>
    )},
    { accessorKey: 'riskLevel', header: 'Risk', cell: ({ row }) => (
      <StatusBadge
        status={row.original.riskLevel}
        variant={row.original.riskLevel === 'LOW' ? 'success' : row.original.riskLevel === 'MEDIUM'
