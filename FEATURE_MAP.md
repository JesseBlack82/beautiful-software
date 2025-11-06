# Beautiful Software - Salon Management System
## Feature Map

---

## 📋 Overview

**Beautiful Software** is a comprehensive macOS-based salon management and Point-of-Sale (POS) system designed for hair salons and beauty businesses. Built between 2008-2013 by Jesse Black, this is a production-grade desktop application that handles all aspects of salon operations.

**Technology Stack:**
- **Platform:** macOS 10.5+ (PowerPC and Intel)
- **Language:** Objective-C
- **Framework:** Cocoa/AppKit
- **Database:** Core Data with SQLite backend
- **UI:** Interface Builder (XIB/NIB files)
- **Architecture:** MVC with Cocoa Bindings

---

## 🗺️ Feature Categories

### 1. 📅 Appointment Management
**Primary File:** `BookingSchedule.h/m`

#### Core Features:
- **Visual Scheduling Calendar**
  - Day view and week view modes
  - Drag-and-drop appointment placement
  - Color-coded appointment blocks
  - Visual time slot management

- **Appointment Operations**
  - Create new appointments
  - Edit existing appointments
  - Cancel appointments (with tracking)
  - Reschedule appointments
  - Transfer appointments between stylists
  - Walk-in tracking and management

- **Advanced Scheduling**
  - Appointment confirmation system
  - Waitlist management
  - Customizable appointment lengths per stylist
  - Time slot preview and availability checking
  - Check-in/check-out functionality
  - Color file tracking (for hair treatments)
  - Future appointments tracking

#### Related Files:
- `PageView.h/m` - Visual calendar display
- `BuildingBlock.h/m` - Visual appointment blocks
- `BuildingTextField.h/m` - Text fields within appointments

---

### 2. 👥 Client Management
**Primary File:** `ClientDatabase.h/m`

#### Core Features:
- **Client Database**
  - Comprehensive contact information
    - Full name (first/last)
    - Email address
    - Multiple phone numbers (home, work, mobile)
    - VCR (client ID/credit number)
    - Gender tracking
    - Special notes field

- **Referral System**
  - Referral source tracking
  - Referral categories
  - Referral credits management
  - Pending referrals queue

- **Client History & Analytics**
  - Complete transaction history per client
  - Future appointments tracking
  - Clientele by stylist reports (date range filtering)

- **Search & Lookup**
  - Search by name
  - Search by phone number
  - Quick client lookup interface

- **Data Management**
  - Email list generation (with/without names)
  - Credit card storage for clients
  - Data cleanup utilities:
    - Combine duplicate clients
    - Fix data inconsistencies
    - Gender field correction
  - Auto-cleanup features

#### Related Files:
- `HarmonyDatabase.h/m` - Client search utilities

---

### 3. 👨‍💼 Staff Management
**Primary Files:** `StaffController.h/m`, `EmployeeSelect.h/m`

#### Core Features:
- **Employee Profiles**
  - Contact information (phone, email, address)
  - Gender field
  - Employment status (active/terminated)
  - Service provider vs. clocked employee designation

- **Schedule Management**
  - Work schedule configuration (days/hours per day)
  - Per-day start/finish times
  - Day-specific appointment length defaults
  - Configurable working days

- **Employee Operations**
  - Employee listing and ordering
  - Quick employee selection interface
  - Employee-specific reporting
  - Performance tracking

---

### 4. 💰 Transaction & Billing
**Primary File:** `TransactionController.h/m`

#### Core Features:
- **Dual-Mode Transactions**
  - Combined services + retail in single transaction
  - Transaction history and editing
  - Transaction details with descriptions

- **Payment Processing**
  - Multiple payment methods:
    - Cash
    - Check
    - Credit card
  - Mixed payment support (split payments)
  - Payment tracking and reconciliation

- **Service Sales**
  - Service selection from menu
  - Service pricing
  - Service-specific tax calculation

- **Retail Sales**
  - Barcode scanning integration
  - Product search
  - Shopping cart management
  - Product pricing (salon cost vs. retail)
  - Retail inventory tracking

- **Refund Processing**
  - Product refunds
  - Return management
  - Refund tracking and reporting

#### Related Files:
- `TaxConstants.h` - Tax rate definitions (4.5% service, 8.875% retail)

---

### 5. 📦 Retail & Inventory
**Primary File:** `RetailController.h/m`

#### Core Features:
- **Inventory Management**
  - Product database with descriptions
  - Supplier/company tracking
  - Unit pricing (salon cost vs. retail price)
  - Quantity tracking
  - Color product flag
  - All inventory view

- **Barcode System**
  - Barcode entry and lookup
  - Barcode creation from product data
  - Inventory from barcode generation

- **Price List Management**
  - Add/edit/remove retail items
  - Salon cost tracking
  - Retail pricing management

- **Invoice Management**
  - Invoice creation
  - Item scanning for invoices
  - Invoice summary reports

- **Back Bar Inventory**
  - Consumable product tracking
  - Usage recording
  - Supply depletion tracking

---

### 6. 📊 Reporting & Analytics
**Primary File:** `DailyReport.h/m`

#### Core Features:
- **Daily Reports**
  - Service revenue
  - Retail revenue
  - Tax collected
  - Payment breakdown (cash, check, credit)
  - Daily refunds

- **Weekly Reports**
  - Aggregate sales data
  - Employee performance
  - Service breakdown
  - Retail sales summary
  - Weekly refunds

- **Extended Reporting**
  - Multi-week reports
  - Calendar format reports
  - Monthly reports (with AppleWorks export)

- **Cash Register Management**
  - Initial count
  - Midday close-out
  - Final count with detailed bill/coin tracking

- **Financial Reconciliation**
  - Expected vs. actual cash
  - Discrepancy tracking
  - Credit batch totals
  - Tip tracking

- **Analytics**
  - Employee productivity by week
  - Service-specific sales
  - Stylist performance tracking
  - Client retention rates (with date range filtering)

- **Service-Specific Search**
  - Transactions by service type
  - Appointments by service type
  - "At least" vs. "exactly" service matching

---

### 7. ⏰ Time Tracking
**Primary File:** `TimeCard.h/m`

#### Core Features:
- **Time Clock**
  - Clock in/out functionality
  - Time card creation and management

- **Time Card Management**
  - Time card review and editing
  - Per-employee time card history
  - Date-based filtering
  - Time card reports

---

### 8. 🔒 Security & Access Control
**Primary File:** `PasswordController.h/m`

#### Core Features:
- **Three-Level Password System**
  - **Level 3 (Admin):**
    - Edit staff information
    - Change passwords
    - Edit transactions
    - View all reports
  - **Level 2 (Manager):**
    - Edit schedule
    - View basic reports
  - **Level 1 (Staff):**
    - Basic operations
    - Limited access

- **Feature-Level Protection**
  - Password-gated operations for:
    - Staff editing (Level 2)
    - Schedule changes (Level 1)
    - Service menu editing (Level 3)
    - Transaction editing (Level 3)
    - Report viewing (Level 3)
    - Password changes (Level 3)

- **Password Management**
  - Change own password
  - Admin password management
  - Employee access level assignment

- **Default Credentials**
  - Username: "Owner"
  - Password: "owner"

#### Related Files:
- `PasswordConstants.h` - Access control level definitions

---

### 9. ✂️ Service Management
**Primary Files:** `ServiceMenu.h/m`, `JBService.h`

#### Core Features:
- **Service Types Tracked:**
  - Cut
  - Color
  - Highlights
  - Lowlights
  - Extensions
  - Blowout
  - Flat iron
  - Wash & set
  - Perm
  - Relaxer
  - Conditioner
  - Twists
  - Braids
  - Male haircut
  - Walk-in flag

- **Service Menu Management**
  - Service menu editing (password protected)
  - Service pricing management
  - Service ordering customization

---

### 10. 💵 Plus/Minus Tracking
**Primary File:** `PlusMinusController.h/m`

#### Core Features:
- **Employee Bonuses/Deductions**
  - Daily tracking
  - Weekly summaries
  - Cumulative tracking
  - Employee information with net plus/minus

- **Miscellaneous Transactions**
  - Income (plus)
  - Expenses (minus)

- **Payout Management**
  - Payout tracking
  - Employee payout records
  - Daily snapshots of financial adjustments

---

### 11. ⚙️ Preferences & Settings
**Primary File:** `Preferences.h/m`

#### Core Features:
- **Tax Configuration**
  - Service tax rate (default: 4.5%)
  - Retail tax rate (default: 8.875%)

- **Phone Format Options**
  - Dashes (555-1234)
  - Spaces (555 1234)
  - No formatting

- **Email Preferences**
  - Email sender configuration
  - Email collection reminders

---

## 🎨 User Interface Components

### Custom UI Elements:
- **PageView** - Central scheduling/calendar display with visual time slots
- **BuildingBlock** - Visual appointment blocks with drag-and-drop
- **BuildingTextField** - Text fields within appointment blocks
- **ResistantScroller** - Custom scroll view for calendar navigation
- **EmployeeSelect** - Visual employee selector interface
- **InterfaceDetails** - Window cycling utility

### Interface Patterns:
- Tabbed/page-based navigation
- Modal dialogs for specific tasks
- Array controllers for data binding
- Table views for data display and editing
- Date pickers for date selection
- Pop-up buttons for selections

---

## 💾 Data Model & Persistence

### Core Data Entities:
- **Employee/Staff** - Scheduling, contact info, service offerings
- **Client** - Contact details, transaction history, referral info
- **Appointment** - Date, time, stylist, services, client
- **Transaction** - Payment details, items, totals, tax
- **Service** - Service types and pricing
- **TimeCard** - Clock in/out records
- **Password** - Authentication records
- **Plus/Minus** - Financial adjustments
- **RetailItem** - Inventory products

### Storage:
- **Location:** `~/Library/Application Support/Beautiful_Software/Beautiful_Software.sqlite`
- **Format:** SQLite database managed via Core Data
- **Auto-save:** Periodic saving with timer-based commits
- **Undo support:** Leverages Core Data's NSUndoManager

---

## ⌨️ Keyboard & Input Features

### Keyboard Shortcuts:
- Arrow keys for navigation
- Enter for selection/confirmation
- Custom shortcuts defined in `EventConstants.h`

### Input Methods:
- Manual data entry
- Barcode scanning (retail)
- Drag-and-drop (appointments)
- Click and select

---

## 📈 Advanced Features

### Special Capabilities:
- **Color File Tracking** - Documentation for hair treatments
- **Email List Generation** - Multiple export formats
- **Referral System** - Credit tracking and management
- **Tax Calculation** - Configurable rates for services vs. retail
- **Multi-week/Month Reports** - Extended date range reporting
- **AppleWorks Export** - Legacy compatibility for reports
- **Retention Rate Analysis** - Client retention with date ranges
- **Barcode Integration** - Full barcode scanning for retail operations

---

## 📂 Project Structure

```
beautiful-software/
├── Beautiful Software.app/       # Pre-built macOS application (ready to run)
├── xcode-project/               # Source code
│   └── Beautiful Software/
│       ├── Controllers/         # 11 main controller classes
│       ├── Views/              # Custom UI components
│       ├── Models/             # Core Data model
│       ├── Constants/          # Configuration constants
│       └── Resources/          # XIB/NIB files, localization
├── README.md                   # Project documentation
└── LICENSE.md                  # MIT License
```

---

## 📊 Summary Statistics

| Metric | Count |
|--------|-------|
| **Total Source Files** | 47 (23 headers + 24 implementations) |
| **Main Controllers** | 11 |
| **Feature Modules** | 12+ |
| **Custom UI Components** | 5+ |
| **Data Model Entities** | 8+ core entities |
| **Password Access Levels** | 3 |
| **Service Types** | 15+ |
| **Payment Methods** | 3 |
| **Report Types** | 10+ |

---

## 🎯 Target Use Case

**Beautiful Software** is designed for:
- Small to medium-sized hair salons
- Beauty businesses requiring appointment management
- Salons needing integrated POS and inventory systems
- Businesses requiring staff time tracking and payroll data
- Salons with retail product sales
- Multi-stylist operations with scheduling needs

---

## 📝 License & Authorship

- **Author:** Jesse Black (jesseblack1982@gmail.com)
- **Created:** November 2008
- **Last Updated:** June 2013
- **License:** MIT License
- **Copyright:** Harmony 2008-2013

---

## 🚀 Getting Started

### Default Login:
- **Username:** Owner
- **Password:** owner

### Data Location:
- Application data stored in: `~/Library/Application Support/Beautiful_Software/`

### Running the Application:
- Double-click `Beautiful Software.app`
- Or build from source using Xcode 3.2.6+

---

*This feature map represents a comprehensive overview of all capabilities within the Beautiful Software salon management system. The application is a complete, production-ready POS and business management solution for salon operations.*
