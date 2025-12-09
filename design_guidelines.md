# Design Guidelines: منصة إدارة المراجعات النهائية

## Design Approach

**Selected Framework:** Design System Approach (Material Design principles adapted for Arabic educational context)

**Justification:** This is a utility-focused educational management platform requiring clear information hierarchy, data-dense interfaces, and trustworthy presentation. Drawing inspiration from established educational platforms (Coursera, Moodle, Google Classroom) while maintaining Arabic cultural appropriateness.

**Core Principles:**
- RTL-first design for seamless Arabic experience
- Trust and accessibility as primary drivers
- Clear information hierarchy for complex data
- Mobile-responsive (60%+ students access via mobile)

---

## Typography System

### Arabic Fonts
- **Primary:** 'Cairo' (Google Fonts) - Clean, modern Arabic font with excellent readability
- **Secondary:** 'Tajawal' for headings - Professional, bold presence
- **Fallback:** system-ui, -apple-system, 'Segoe UI'

### Type Scale
- **Hero Headings:** text-5xl (48px) font-bold
- **Page Titles:** text-4xl (36px) font-bold  
- **Section Headers:** text-2xl (24px) font-semibold
- **Card Headers:** text-xl (20px) font-semibold
- **Body Text:** text-base (16px) font-normal
- **Small Text/Labels:** text-sm (14px) font-medium
- **Helper Text:** text-xs (12px)

---

## Layout System

### Spacing Units
**Primary Scale:** Use Tailwind units 2, 4, 6, 8, 12, 16, 20 for consistent rhythm
- Component padding: p-6 (24px) to p-8 (32px)
- Section spacing: py-12 (48px) to py-20 (80px)
- Card gaps: gap-6 (24px)
- Form field spacing: space-y-4 (16px)

### Grid Structure
- **Admin Dashboard:** 12-column grid with sidebar (fixed 280px width)
- **Student Pages:** Single column max-w-4xl centered on desktop, full-width mobile
- **Data Tables:** Responsive with horizontal scroll on mobile
- **Form Layouts:** Single column on mobile, 2-column (md:grid-cols-2) on tablet+

### Container Widths
- Dashboard content: max-w-7xl mx-auto px-6
- Registration forms: max-w-3xl mx-auto px-4
- Data tables: w-full with overflow-x-auto wrapper

---

## Component Library

### Navigation
**Admin Sidebar (RTL):**
- Fixed right-side placement (280px)
- Vertical navigation with icons (Heroicons)
- Active state with subtle indicator
- Collapsible on mobile (hamburger top-right)
- Sections: لوحة التحكم، المدرسين، الجداول، الطلاب، الإعدادات

**Student Header:**
- Horizontal top bar with logo (right-aligned for RTL)
- Navigation links center-aligned
- CTA button left-aligned (استرجاع الجدول / تسجيل)

### Cards & Containers
**Admin Dashboard Cards:**
- Rounded-lg borders (8px radius)
- Shadow-md elevation
- Padding p-6
- Header with icon + title + action button

**Student Registration Sections:**
- Rounded-xl containers (12px radius)
- Shadow-sm subtle elevation
- Progressive disclosure (step-by-step sections)

### Forms
**Input Fields:**
- Height h-12 (48px) for touch-friendly interaction
- Rounded-lg borders
- Text-base for readability
- Labels: text-sm font-medium mb-2
- Placeholder text with helpful hints
- Error states with text-red-600 and border treatment

**Select Dropdowns:**
- Custom styled with Heroicons chevron-down
- Multi-select with checkboxes for subjects/schedules

**Radio/Checkbox Groups:**
- Large touch targets (min-h-6 min-w-6)
- Clear visual states (checked/unchecked)
- Associated labels with pointer cursor

### Buttons
**Primary CTA:**
- Height h-12 px-8
- Rounded-lg
- Font-semibold text-base
- Examples: تسجيل، حفظ، تأكيد

**Secondary Actions:**
- Height h-10 px-6
- Outlined variant
- Examples: إلغاء، رجوع

**Icon Buttons:**
- Square w-10 h-10
- Used in table actions (تعديل، حذف، عرض)

### Tables (Admin Data Views)
**Structure:**
- Full-width responsive tables
- Sticky header row
- Alternating row treatment for readability
- RTL text alignment
- Action column (left-most for RTL)

**Features:**
- Search bar above table (right-aligned)
- Filter dropdowns (المرحلة، المادة، اليوم)
- Export button (تصدير Excel)
- Pagination at bottom
- Empty states with helpful illustrations

### Modals & Overlays
**Add/Edit Forms:**
- Centered modal max-w-2xl
- Backdrop with backdrop-blur-sm
- Close button (top-left for RTL)
- Footer with action buttons

### Status Indicators
**Badges:**
- Rounded-full px-3 py-1 text-xs
- States: نشط، معلق، مكتمل
- Attendance: حاضر، غائب

### Schedule Display Components
**Time Slot Cards:**
- Grid layout (2-3 columns on desktop)
- Each card shows: اليوم، الوقت، المادة، اسم المدرس
- Checkbox for selection
- Disabled state for full sessions

**Student Schedule Summary:**
- Timeline-style vertical layout
- Grouped by day with clear separators
- Each session card includes all details

### Success/Confirmation Pages
**Registration Success:**
- Centered layout with success icon (checkmark in circle)
- Student code displayed prominently in large text
- Schedule summary in bordered container
- Two-button layout: طباعة الجدول، العودة للرئيسية

---

## RTL (Right-to-Left) Specifications

### Critical RTL Elements
- Text direction: `dir="rtl"` on html element
- Flexbox reverse: justify-end becomes default alignment
- Icons placement: flip horizontally where directional
- Navigation: sidebar on right, menus expand leftward
- Forms: labels right-aligned, inputs fill rightward
- Tables: headers/data right-aligned, actions leftmost column

### Arabic Number Display
- Use Eastern Arabic numerals (٠١٢٣...) or Western based on user preference
- Date format: يوم/شهر/سنة
- Time: 12-hour format with ص/م indicators

---

## Page-Specific Guidelines

### Admin Dashboard Home
- **Stats Cards Row:** 4 metric cards (إجمالي الطلاب، المدرسين، الحصص، نسبة الحضور)
- **Quick Actions Section:** Large buttons for common tasks
- **Recent Activity Feed:** Timeline of latest registrations
- **Upcoming Sessions Widget:** Today's schedule preview

### Student Registration Page
**Hero Section:**
- Welcoming banner with initiative name
- Brief description (2-3 lines)
- Sponsor logos row below

**Multi-Step Form:**
- Progress indicator at top (4 steps: البيانات، الصف، المواد، الجدول)
- Clear section headings
- Form validation with inline errors
- Navigation buttons: السابق، التالي، تأكيد

### Schedule Retrieval Page
- Minimal centered design
- Single input field (رقم الجوال أو كود الطالب)
- Large CTA button
- Results display same format as registration confirmation

---

## Images & Visual Assets

### Logo Placement
- Admin: Top of sidebar (right-aligned)
- Student pages: Header right corner
- Registration success: Centered above confirmation message

### Icons Library
**Use Heroicons throughout:**
- Academic cap (للمبادرة)
- User group (للطلاب)
- Calendar (للجداول)
- Book open (للمواد)
- Check circle (للنجاح)

### Illustrations
- Empty states: Simple, friendly educational illustrations
- Success pages: Minimalist celebratory graphics
- 404/Error: Helpful directional graphics

**No Hero Image Required** - This is a utility platform focused on function over visual storytelling.

---

## Accessibility & Mobile Considerations

- Minimum touch target: 44x44px
- Form inputs: Minimum height 48px
- Text contrast meets WCAG AA standards
- Focus states clearly visible
- Mobile: Stack all multi-column layouts to single column
- Tables: Horizontal scroll with visible scrollbar on mobile

---

## Data Visualization (Admin)

### Charts & Metrics
- Simple bar charts for attendance rates
- Line graph for registration over time
- Donut chart for subject distribution
- All charts: RTL-aware axis labels, Arabic numerals

This design creates a professional, trustworthy, highly functional platform optimized for Arabic users with clear information hierarchy suitable for both admin data management and student-facing registration workflows.