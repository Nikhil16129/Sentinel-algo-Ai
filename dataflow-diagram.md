# Trading Platform Dataflow Diagram

```mermaid
graph TD
    %% Main Application Structure
    A[User Browser] --> B[Next.js App Router]
    
    %% Landing Page Flow
    B --> C[app/page.tsx]
    C --> D[Navigation Component]
    C --> E[Hero Section Component]
    C --> F[Features Section Component]
    C --> G[Footer Component]
    
    %% Authentication Flow
    B --> H[app/login/page.tsx]
    B --> I[app/register/page.tsx]
    H --> J[Auth Components]
    I --> J
    
    %% Main Dashboard Flow
    B --> K[app/dashboard/page.tsx]
    K --> L[Dashboard Sidebar]
    K --> M[Portfolio Overview]
    K --> N[Live Positions]
    K --> O[Trading Chart]
    K --> P[Team Members]
    
    %% Feature Pages Flow
    B --> Q[app/broker-integration/page.tsx]
    B --> R[app/compliance/page.tsx]
    B --> S[app/kyc-verification/page.tsx]
    B --> T[app/strategy-tester/page.tsx]
    B --> U[app/pricing/page.tsx]
    
    %% Component Data Flow
    M --> V[Portfolio Data]
    N --> W[Position Data]
    O --> X[Market Data]
    P --> Y[Team Data]
    
    %% UI Components Library
    D --> Z[UI Components]
    E --> Z
    F --> Z
    G --> Z
    L --> Z
    M --> Z
    N --> Z
    O --> Z
    P --> Z
    
    %% Utility Functions
    Z --> AA[lib/utils.ts]
    
    %% Styling
    B --> AB[app/globals.css]
    Z --> AB
    
    %% Data Sources (Mock/Static)
    V --> AC[Mock Portfolio Data]
    W --> AD[Mock Position Data]
    X --> AE[Mock Market Data]
    Y --> AF[Mock Team Data]
    
    %% External Dependencies
    B --> AG[Next.js Framework]
    Z --> AH[Radix UI Components]
    Z --> AI[Lucide React Icons]
    Z --> AJ[Tailwind CSS]
    
    %% Styling
    AJ --> AK[styles/globals.css]
    
    classDef primary fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef secondary fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef data fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef ui fill:#fff3e0,stroke:#e65100,stroke-width:2px
    
    class A,B,AG primary
    class C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U secondary
    class V,W,X,Y,AC,AD,AE,AF data
    class Z,AA,AB,AK,AH,AI,AJ ui
```

## Data Flow Summary

### 1. **User Interface Layer**
- **Entry Point**: Users access the application through `app/page.tsx` (landing page)
- **Navigation**: Global navigation component provides routing to all sections
- **Authentication**: Login/Register pages handle user authentication

### 2. **Core Application Layer**
- **Dashboard**: Main trading interface (`app/dashboard/page.tsx`) with multiple components:
  - Portfolio Overview: Displays portfolio metrics and P&L
  - Live Positions: Shows active trading positions
  - Trading Chart: Market data visualization
  - Team Members: Team collaboration features

### 3. **Feature Modules**
- **Broker Integration**: External broker connection management
- **Compliance**: Regulatory compliance features
- **KYC Verification**: Identity verification process
- **Strategy Tester**: Trading strategy backtesting
- **Pricing**: Subscription plans and billing

### 4. **Data Flow**
- **Static Data**: Currently using mock data for portfolio, positions, market data, and team information
- **Component Communication**: Props-based data passing between components
- **UI State**: Client-side state management within components

### 5. **Technology Stack**
- **Framework**: Next.js 14 with App Router
- **UI Library**: Radix UI components with custom styling
- **Styling**: Tailwind CSS with global styles
- **Icons**: Lucide React icons
- **Language**: TypeScript

### 6. **Key Characteristics**
- **Client-Side Rendering**: Most components use "use client" directive
- **Component-Based Architecture**: Modular UI components
- **Mock Data**: Currently using static data structures
- **Responsive Design**: Mobile-first approach with responsive utilities

This dataflow diagram illustrates the current architecture where data flows from mock sources through React components to the user interface, with Next.js managing the routing and overall application structure.
