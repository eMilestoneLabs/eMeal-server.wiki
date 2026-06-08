# **END USER FEATURES MASTER — Smart Meal & Attendance SaaS**

---

## **PRODUCT OVERVIEW**

The Smart Meal & Attendance Management platform helps any organization manage daily meal attendance and planning digitally. It serves hostels, schools, corporate cafeterias, factories, PGs, coaching institutes, communities, and event-based food systems.

**Core value propositions:**
1. Members mark meal attendance in seconds via mobile app
2. Admins get real-time dashboards with attendance analytics
3. QR codes enable fast, frictionless group joining — no manual user import
4. Event organizers manage guest meal counts for external events without requiring guest accounts
5. Exportable XLSX reports for payroll, compliance, and billing
6. Dynamic meal configuration — any institution can define their own meal schedule

---

## **USER ROLES**

| Role | Scope | Primary Capability |
|------|-------|-------------------|
| `student` | Group member | Mark meals, view history |
| `member` | Group member | Same as student |
| `guest` | Group member | Same as student (temporary) |
| `messManager` | Organization level | Full org management |
| `hostelManager` | Organization level | Full org management |
| `hostelAdmin` | Organization level | Full org management |
| `organizationManager` | Organization level | Full org management |
| `eventAdmin` | Event level | Create/manage events, view guests |
| `eventGuest` | Event session | Join event, select meal |

**Role groups** (Flutter routing):
- `isStudentGroup`: student, member, guest → StudentShell
- `isAdminGroup`: messManager, hostelManager, hostelAdmin, organizationManager → AdminShell
- `isEventGroup`: eventAdmin → EventAdminShell, eventGuest → EventGuestShell

---

## **ROLE: STUDENT / MEMBER / GUEST**

### **1. Registration & Onboarding**

**Screens involved**: `role_select_screen`, `student_signup_screen`, `login_screen`, `otp_screen`, `no_group_screen`

#### Registration

- Download app and choose **Student/Guest** on the role selection screen.
- Register using:
  - Full Name
  - Role (`student`, `member`, `guest`)
  - Mobile Number
  - Email Address
  - Password
  - Preferred Login Method (`email` or `mobile`)
  - Age
  - Gender

#### Authentication

Users can sign in using any of the following methods:

- Email + Password
- Mobile Number + Password
- OTP-based Passwordless Login

#### No Group State

After successful login:

- If the user is not a member of any group, the app displays `no_group_screen`.
- The screen shows:
  - Message: **"Ask your Admin to share a group QR code"**
  - **Scan QR Code** button
  - Empty-state guidance for joining a group

Users without an active group membership cannot access:

- Home Dashboard
- Meals
- Attendance
- Weekly Menu

Access to member features becomes available immediately after successfully joining at least one group.

### 2. Group Joining via QR

**Screens involved**: `no_group_screen`, `group_join_screen`, `qr_scanner_view`

#### Joining a Group

- If the user is not a member of any group, the app displays the No Group screen.
- The user taps **Scan QR Code**.
- The QR scanner opens and scans a group QR code shared by an administrator.
- The QR code contains a unique group join code.
- The app joins the user to the corresponding group.
- After joining successfully, the user is redirected to the Student Dashboard.

#### Student Dashboard

After successfully joining a group, the student is redirected to the Home Dashboard.

The dashboard is dynamically controlled by the group's configuration and displays information for the currently active group.

##### Available Modules

Students can access:

- Home Dashboard
- Attendance
- Attendance History
- Weekly Menu (when enabled)
- Profile
- Settings

##### Always Visible Dashboard Components

The dashboard always displays:

- Welcome Card
- User Avatar
- User Name
- Greeting Message
- Group Name
- Attendance Summary
- Quick Actions

##### Attendance Summary

The attendance summary section may display:

- Attendance Percentage
- Present Count
- Absent Count
- Skipped Count
- Attendance Analytics
- Last 30-Day Attendance Summary

##### Quick Actions

Quick actions may include:

- Mark Attendance
- View Attendance History
- View Weekly Menu (when enabled)

##### Dashboard Layout Modes

The dashboard automatically changes based on the group's meal configuration.

###### Meal + Attendance Mode

When meals are enabled:

Visible:

- Attendance Summary
- Attendance Percentage
- Today's Meals
- Meal Status Cards
- Meal Timing Information
- Menu Preview
- Quick Actions
- Weekly Menu Shortcut (when enabled)
- Attendance History Shortcut

###### Attendance-Only Mode

When meals are disabled:

Visible:

- Attendance Summary
- Attendance Percentage
- Attendance Status
- Attendance History Shortcut
- Quick Actions

Hidden:

- Today's Meals
- Meal Cards
- Menu Preview
- Weekly Menu
- Meal Preference Components

##### Today's Meals

When meal visibility is enabled, the dashboard displays today's meals for the active group.

Meals may include:

- Breakfast
- Lunch
- Dinner
- Custom Meal Slots configured by administrators

Each meal card may display:

- Meal Name
- Slot Type
- Attendance Window
- Current Attendance Status
- Meal Image (if uploaded)
- Menu Items (if configured)

Examples:

- Breakfast → ☕
- Lunch → 🍛
- Dinner → 🌙

##### Meal Status States

Meal cards may display:

- Open
- Closed
- Present
- Absent
- Skipped
- Pending

##### Menu Preview

Meal cards may display menu items configured by administrators.

Examples:

Breakfast:
- Idli
- Sambar
- Tea

Lunch:
- Rice
- Dal
- Sabzi

Dinner:
- Roti
- Paneer Curry
- Salad

##### Dynamic Visibility Rules

###### Meals Module

Visible when:

```text
showMeals = true
```

If disabled:

- Meals screen is hidden.
- Meal widgets are removed from the dashboard.

###### Weekly Menu Module

Visible when:

```text
weeklyMenuEnabled = true
```

If disabled:

- Weekly Menu screen is hidden.
- Weekly Menu shortcuts are hidden.
- Weekly Menu widgets are removed from the dashboard.

###### Meal Preferences

Visible when:

```text
preferencesEnabled = true
```

for the active meal.

If disabled:

- Preference selection is hidden.
- Students directly mark Present, Absent, or Skip.

##### Dashboard Actions

Students can perform the following actions directly from the dashboard:

- Open Attendance Screen
- Mark Attendance
- Update Attendance
- View Attendance History
- Open Weekly Menu (when enabled)
- Open Profile
- Open Settings

##### Error States

###### Blocked User

If the user has been blocked from the group:

> You have been blocked from this group.

The user cannot access attendance or meal functionality for that group.

###### Invalid Group Access

If the group is no longer available or access is revoked:

> Group access is no longer available.

The user is returned to the appropriate onboarding flow.

##### Dashboard Refresh Behavior

Dashboard data updates automatically when:

- Attendance is marked
- Attendance is updated
- Meal schedules change
- Weekly menus are published
- Group configuration changes
- Attendance is modified by an administrator

Updated information is reflected across:

- Home Dashboard
- Attendance Screen
- Attendance History
- Attendance Analytics
- Weekly Menu

### 3. Daily Meal Attendance

**Screens**: `student_dashboard_screen`, `attendance_screen`, `attendance_action_card`

#### Marking Attendance

Students can:

- Mark Present
- Mark Absent
- Skip Meal

Attendance is only allowed within the configured attendance window.

Rules:

- Attendance can only be marked between `openTime` and `closeTime`.
- After the attendance window closes, attendance cannot be modified by the student.
- The application displays:

> Attendance window has closed.

- Administrators may override attendance after the attendance window expires.

#### Meal Preferences

Meal preferences are fully dynamic.

If meal preferences are enabled by the administrator:

- Students must select a meal preference before confirming attendance.
- Only preference options configured for that meal are displayed.
- The application renders only preference options provided by the backend.

Examples:

- Veg
- Chicken
- Fish
- Egg
- Jain

If meal preferences are disabled:

- No preference selection is shown.
- Students directly mark Present, Absent, or Skip.

#### Attendance Updates

After attendance is marked or updated:

- Confirmation is shown immediately.
- The attendance record updates in real time.
- Updated attendance status is reflected in:
  - Home Dashboard
  - Attendance Screen
  - Attendance History
  - Attendance Summary Cards
  - Attendance Analytics

Repeated attendance actions for the same meal and date update the existing attendance record rather than creating duplicates.

#### Blocked Users

Blocked users cannot participate in attendance.

Message shown:

> You have been blocked from this group and cannot mark attendance.

Blocked users cannot access attendance functionality for that group.

#### Default Attendance Mode

Students can enable **Default Attendance Mode** from Settings.

When enabled:

- Attendance is automatically marked according to the group's configured default attendance policy.
- Students only need to manually update meals they wish to mark as Absent or Skip.
- Attendance status remains visible throughout the application.
- This mode reduces daily attendance friction for regular meal attendees.

#### Vacation Mode

Students can enable **Vacation Mode** from Settings.

When enabled:

- Attendance tracking is paused.
- Attendance reminders are paused.
- Meal reminders are paused.
- Default Attendance Mode automation is paused.
- The student is excluded from attendance calculations and analytics.
- Attendance actions are disabled until Vacation Mode is turned off.

Vacation records are displayed as:

> On Vacation

instead of:

> Absent

Students can disable Vacation Mode at any time to resume normal attendance tracking.

### 4. Attendance History

**Screens**: `attendance_history_screen`

#### Attendance Records

Students can view their complete attendance history.

Features:

- Scrollable attendance history list
- Date range filtering
- Monthly attendance summaries
- Attendance analytics
- Attendance status badges

Each attendance record displays:

- Date
- Meal Name
- Meal Slot
- Attendance Status
- Selected Meal Preference (if applicable)

Possible attendance statuses:

- Present
- Absent
- Skipped
- Pending
- On Vacation

#### Attendance Summary

The summary section displays:

- Present Count
- Absent Count
- Skipped Count
- Pending Count
- Attendance Percentage

The selected date range controls both the records and summary calculations.

#### Attendance Analytics

Students can view attendance performance for the selected period.

Metrics include:

- Total Attendance Records
- Present Count
- Absent Count
- Skipped Count
- Attendance Percentage

Attendance percentage is calculated using the platform's attendance calculation rules.

#### Empty State

If no attendance records exist for the selected period:

> No attendance records found.

The history list remains accessible for attendance records.

---

### 5. Weekly Meal Menu

**Screens**: `weekly_menu_screen`, `weekly_menu_grid`

#### Weekly Menu Visibility

The Weekly Menu module is only visible when:

```text
weeklyMenuEnabled = true
```

If disabled:

- Weekly Menu screen is hidden.
- Weekly Menu shortcut is removed from the dashboard.
- Weekly Menu quick actions are hidden.

#### Weekly Menu Features

Students can:

- View the published weekly meal schedule.
- Browse meals for each day of the week.
- View day-wise menu planning.
- View menu items configured by administrators.

#### Weekly Day Selector

Students can switch between days using the day selector.

Examples:

- Mon
- Tue
- Wed
- Thu
- Fri
- Sat
- Sun

The selected day is highlighted.

#### Weekly Menu Layout

The weekly menu displays:

- Day Selector
- Selected Day Highlight
- Published Badge
- Breakfast Menu
- Lunch Menu
- Dinner Menu

Example:

Monday

Breakfast:
- Bread
- Butter
- Tea

Lunch:
- Rice
- Dal
- Sabzi

Dinner:
- Roti
- Paneer Curry

#### Menu Publication Status

Only published weekly menus are visible to students.

A published indicator is displayed when the schedule is available.

#### Empty State

If no weekly menu has been published:

> Weekly menu is not available.

---

### 6. Meal Preferences

**Screens**: `attendance_screen`

#### Preference Visibility

Meal preferences are only shown when:

```text
preferencesEnabled = true
```

for the active meal.

If disabled:

- Preference selection is hidden.
- Students directly mark Present, Absent, or Skip.

#### Dynamic Preferences

Meal preferences are fully dynamic.

The application renders only the preference options provided by the backend.

Examples:

- Veg
- Chicken
- Fish
- Egg
- Jain

The application must never rely on a fixed preference list.

#### Preference Selection

When enabled:

- Students select a preference before confirming attendance.
- The selected preference is stored with the attendance record.
- Preference selections contribute to meal preference analytics.

---

### 7. Profile & Settings Management

**Screens**: `student_profile_screen`, `student_settings_screen`, `edit_profile_screen`

#### Profile Information

Students can view:

- Profile Photo
- Full Name
- Email Address
- Mobile Number
- Gender
- Age
- Role
- Current Group

#### Profile Editing

Students can update:

- Profile Photo
- Full Name
- Mobile Number
- Gender
- Age

#### Attendance Summary

The profile screen displays:

- Attendance Percentage
- Present Count
- Absent Count
- Skipped Count

#### Settings

Students can configure:

- Default Attendance Mode
- Vacation Mode
- Meal Reminders
- Theme Mode

#### Meal Reminders

Students can enable or disable meal reminders.

When Vacation Mode is enabled:

- Meal reminders are automatically paused.

Reminder settings resume when Vacation Mode is disabled.

#### Theme Mode

Available options:

- System
- Light
- Dark

#### Login Preferences

Students can choose their preferred login method:

- Email
- Mobile Number

#### Password Management

Students can:

- Change Password
- Reset Password using OTP verification
- Recover access through Forgot Password flow

#### Sign Out

Students can securely sign out of the application.

A confirmation dialog is shown before logout.

---

### 8. Notifications

Notification architecture is prepared for local notification support.

#### Attendance Notifications

Students may receive:

- Attendance Opening Reminder
- Attendance Closing Reminder
- Attendance Update Notifications

#### Reminder Rules

Attendance reminders are automatically suppressed when:

- Attendance has already been marked.
- Vacation Mode is enabled.
- The attendance window has expired.

#### Planned Reminder Timing

Examples:

- Attendance Closing Reminder (30 minutes before closing)
- Attendance Closing Reminder (10 minutes before closing)

Reminder timing may be configurable by administrators in versions.

#### Attendance Update Notification

Students receive a notification when an administrator manually updates attendance.

Example:

> Your attendance was updated by an administrator.

#### Architecture

The system is designed to support:

- Local Notifications
- Scheduled Notifications
- Reminder Cancellation Logic
- Notification Permissions
- Push Notification Integration
---

## ROLE: ADMIN / MANAGER

### 1. Organization Account Setup (hostelAdmin / organizationManager)
**Screens**: admin_signup_screen

- Register as admin role
- Organization created automatically on signup (slug generated from name)
- Organization has: name, timezone (default: Asia/Kolkata), logo
- Can manage multiple groups within one organization Account.

#### Administrator Registration

Users can register as an administrative user during onboarding.

Supported roles: All Admin

- Hostel Admin
- Organization Manager
- Hostel Manager
- Mess Manager

During registration administrators provide:

- Full Name
- Mobile Number
- Email Address
- login preference
- Password
- Age
- Gender (Male/Female)

After successful registration:

- Organization workspace is automatically created.
- Administrator becomes the organization owner.
- Administrator is redirected to the Admin Dashboard.

---

#### Organization Workspace

After login, administrators operate inside an organization workspace.

The workspace allows management of:

- Groups
- Members
- Meals
- Weekly Schedules
- Attendance
- Reports
- Analytics

All data belongs to the administrator's organization workspace.

---

#### Multi-Group Management

One organization can manage multiple groups.

Examples:

- Hostel Block A
- Hostel Block B
- Day Scholars
- Staff Dining
- Office Cafeteria

Each group maintains independent:

- Members
- Attendance Records
- Meal Configuration
- Weekly Schedules
- Reports
- Analytics

---

#### Administrative Access

Administrators can access:

- Dashboard
- Groups
- Meals
- Weekly Planner
- Attendance
- Reports & Exports
- Profile
- Settings

---

#### Data Isolation

All data is separated at the group level.

Each group maintains its own independent:

- Members
- Attendance Records
- Meal Configurations
- Weekly Schedules
- Meal Preferences
- Reports
- Analytics
- Export Data

Examples:

- Hostel Block A
- Hostel Block B
- Day Scholars

Administrators can switch between groups to view and manage data for a specific group.

Group switching is available throughout:

- Dashboard
- Meal Configuration
- Weekly Planner
- Attendance Management
- Reports & Exports

When a group is selected, all screens display data only for the active group.

Administrators cannot view or modify data from another organization.

Data from one group does not affect or mix with data from another group, even when both groups belong to the same organization.

### 2. Group Management
**Screens**: admin_groups_screen, admin_group_detail_screen, group_create_screen

- **Create group**: name, type (hostel/mess/cafeteria/PG/coaching/office/factory/community/event/other), description, max member count
- **Generate QR**: tap "Generate QR" → shows QR code with joinCode embedded
- **Share QR**: download/share QR image with members via WhatsApp, print, etc.
- **Regenerate code**: old QR becomes invalid, new code generated
- **View group stats**: member count, attendance rate
- **Archive group**: soft-delete (isActive=false), members cannot mark attendance

#### Group Administration

Groups are the primary operational units of the platform.

Examples:

- Hostel Block A
- Hostel Block B
- Day Scholars
- Staff Dining
- Office Cafeteria
- Community Group

Each group maintains independent:

- Members
- Attendance Records
- Meal Configurations
- Weekly Schedules
- Meal Preferences
- Reports
- Analytics
- Export Data

---

#### Create Group

Administrators can create groups with:

- Group Name
- Group Type
- Description
- Maximum Member Count

Supported group types:

- Hostel
- Mess
- Cafeteria
- PG
- Coaching
- Office
- Factory
- Community
- Event
- Other

After creation:

- Group becomes active immediately
- Meal configuration can be assigned
- Attendance tracking can be enabled
- Weekly schedules can be configured

---

#### Group Selection

Administrators can switch between groups throughout the application.

Group switching is available in:

- Dashboard
- Meal Configuration
- Weekly Planner
- Attendance Management
- Reports & Exports

When a group is selected:

- Attendance metrics refresh automatically
- Meal configuration updates automatically
- Weekly schedules become group-specific
- Reports become group-specific
- Analytics become group-specific

---

#### Group Overview

Administrators can view:

- Group Name
- Group Type
- Active Status
- Total Members
- Attendance Rate
- Active Meals
- Weekly Schedule Status

All statistics displayed are specific to the selected group.

---

#### QR-Based Member Onboarding

Each group supports QR-based member joining.

Administrators can:

- Generate QR Code
- View Join Code
- Download QR Code
- Share QR Code
- Print QR Code

Supported sharing methods:

- WhatsApp
- Email
- Direct Share
- Printed Posters

Students scan the QR code to join the group.

---

#### QR Regeneration

Administrators can regenerate the group's join code.

When regenerated:

- Existing QR codes become invalid
- Existing join codes stop working
- A new join code is generated
- A new QR code becomes active immediately

Used when:

- QR code has been shared publicly
- Membership access needs to be reset
- Security reasons require a new code

---

#### Group Statistics

Administrators can monitor:

- Total Members
- Present Today
- Absent Today
- Attendance Rate
- Active Meals
- Weekly Schedule Status

Statistics are displayed only for the currently selected group.

---

#### Archive Group

Administrators can archive groups.

Archived groups:

- Cannot accept new members
- Cannot accept attendance submissions
- Cannot be selected for active meal operations
- Preserve historical attendance records
- Preserve reports and analytics

Archiving is implemented as a soft-delete operation.

```text
isActive = false

### 3. Meal Configuration
**Screens**: `meal_config_screen`, `meal_config_form`, `meal_edit_dialog`

- **Create meal slot**: custom name, any slotKey ("breakfast", "iftar", "high-tea", custom), display order
- **Set attendance window**: open time and close time (HH:MM format)
- **Upload meal image**: max 200KB total, JPEG/PNG
- **Add menu items**: text list of what's being served
- **Enable/disable meal**: toggle `isActive` without deleting
- **Enable meal preferences**: allow students to choose Veg/Chicken/Fish/Mutton/Egg/Jain
- **Select available preferences**: which options to offer for this meal

---

### Group Meal Configuration (5 settings)
**Screens**: admin_settings_screen, group_detail_screen

- `mealsEnabled`: show/hide entire meal section for this group
- `weeklyMenuEnabled`: show/hide weekly menu tab for students
- `preferencesEnabled`: enable/disable preference selection globally
- `enabledPreferences[]`: which specific preference options are available
- `vacationModeEnabled`: allow/disallow members to use vacation mode

---
#### Group Meal Configuration

Meal configuration is managed independently for each group.

Administrators can:

- Select active group
- Configure meals for a specific group
- Switch between groups
- View configured meal count
- View active meal count

Examples:

- Hostel Block A
- Hostel Block B
- Day Scholars

All meal settings are group-specific.

---

#### Meal System Controls

##### Meals Enabled

Controls whether meals are available for members.

When enabled:

- Students can view meals
- Students can mark meal attendance
- Meal cards appear on the dashboard
- Weekly schedules become available

When disabled:

- Meal cards are hidden
- Weekly menu is hidden
- Students operate in Attendance-Only Mode

---
##### Meal Preferences Enabled

Controls preference collection before attendance submission.

When enabled:

- Administrators can create custom meal preference tags.
- Administrators can edit existing preference tags.
- Administrators can enable or disable specific preference tags.
- Preference tags are configured per group.
- Different groups may use different preference configurations.

Examples:

- Veg
- Egg
- Chicken
- Fish
- Mutton
- Jain
- Diabetic Friendly
- Low Oil
- Extra Rice
- No Onion Garlic
- Custom Tags

##### Attendance Enforcement

When meal preferences are enabled:

- Students must select a preference before attendance can be submitted.
- Attendance submission is blocked until a valid preference is selected.
- Preference selection becomes a mandatory step in the attendance workflow.
- The selected preference is stored with the attendance record.

##### Student Experience

During attendance marking:

1. Student opens meal attendance.
2. Student selects a preference tag.
3. Student marks Present.
4. Attendance is recorded together with the selected preference.

If no preference is selected:

- Attendance submission is rejected.
- Validation message is shown.
- Student must select a preference before continuing.

##### Preference Analytics

Selected preferences are used for:

- Meal preparation planning
- Food quantity estimation
- Vendor planning
- Kitchen operations
- Preference distribution analytics
- Daily meal demand forecasting

##### Preference Visibility

When preferences are disabled:

- Preference selector is hidden.
- Students directly mark attendance.
- No preference data is collected.

When preferences are enabled:

- Only administrator-configured preference tags are shown to students.
- Students cannot create custom preference tags


#### Preference Configuration

For meals with preferences enabled:

Administrators can:

- Create preference tags
- Edit preference tags
- Delete preference tags
- Enable preference tags
- Disable preference tags
- Reorder preference tags

Only administrator-configured preference tags are displayed to students.

Students cannot create custom preference tags.

Preference selections are used for:

- Meal preparation planning
- Food quantity estimation
- Vendor planning
- Kitchen operations
- Preference distribution analytics
- Daily meal demand forecasting

The selected preference is stored together with the attendance record and is available for reporting and analytics.

#### Meal Slot Management

Administrators can create and manage meal slots.

Examples:

- Breakfast
- Lunch
- Dinner
- Brunch
- Iftar
- High Tea
- Custom Meal Types

Each meal slot supports:

- Custom meal name
- Custom slot key
- Display order
- Active status
- Edit functionality

---

#### Attendance Window Configuration

Each meal defines its own attendance period.

Administrators configure:

- Opening time
- Closing time
- Attendance duration

Examples:

Breakfast

- Open: 07:00
- Close: 09:00

Lunch

- Open: 12:00
- Close: 14:00

Dinner

- Open: 19:00
- Close: 21:00

The UI provides a visual timeline preview of attendance availability.

---

#### Meal Description

Each meal may contain:

- Meal description
- Preparation notes
- Serving instructions
- Additional information

Description is optional.

---

#### Meal Images

Administrators can upload meal photos.

Supported features:

- Up to 3 images per meal
- JPEG support
- PNG support
- Image preview
- Image replacement
- Image removal

Validation:

- Maximum combined upload size: 200 KB

Images are displayed to students on meal cards.

---

#### Menu Management

Administrators can manage meal menu items.

Supported actions:

- Add menu items
- Remove menu items
- Edit menu items
- Reorder menu items

The system displays menu item counts inside meal cards.

---

### 5. Weekly Schedule Management
**Screens**: meal_schedule_screen, meal_schedule_grid

- Build weekly meal plan for each group
- Assign meals to each day of the week
- Set per-day menu items (what's cooked each day)
- Set per-day timing overrides (different window than default)
- **Publish schedule** → makes it visible to students
- **Unpublish** to make edits without students seeing changes

### 6. Member Management
**Screens**: admin_group_detail_screen, group_member_tile

- View all members in a group (paginated list)
- Search members by name
- **Block member**: blocked members cannot mark attendance, shown in `blockedMemberIds[]`
- **Unblock member**: restore access
- **Remove member**: remove from group (soft-remove from membership)
- View individual member attendance stats

### 7. Attendance Oversight (Admin Override)
**Screens**: admin_attendance_screen, attendance_filter_bar, member_attendance_row

- View ALL attendance records for org/group
- Filter by: date, meal slot, group, member, status
- **Override attendance**: select record → change status (bypasses time window restriction)
- Fix incorrect marks (present → absent, etc.)
- Override logged in audit trail with admin's userId + timestamp + `markedBy` field

### 8. Dashboard & Analytics
**Screens**: admin_dashboard_screen, admin_greeting_card, stats_summary_row, quick_action_grid

- **Admin KPI cards**: totalMembers, groupCount, presentToday, absentToday, attendanceRate
- `attendanceRate` = presentToday / (presentToday + absentToday + skippedToday) — computed client-side
- Attendance trend chart (last 30 days) — Flutter renders from raw count data
- Per-group breakdown
- Per-meal-slot analytics
- Meal preference distribution (veg/non-veg breakdown per preference type)
- Vacation mode users count
- Recent activity feed (last 5 attendance marks across all groups)

### 9. Reports & Exports
**Screens**: export_screen, export_provider

- **Export XLSX**: attendance data for selected date range and group
- **Export for PDF**: raw data returned, Flutter generates formatted PDF locally
- Filter by: group, date range, specific member
- Download file to device
- Used for: payroll processing, compliance reporting, meal billing, vendor payment

### 10. Events Management
**Screens**: event_admin_shell, event_create_screen, event_admin_dashboard_tab, event_admin_guests_tab, event_admin_meals_tab, event_admin_settings_tab

- Create event: name, type (free-form: wedding/conference/birthday/custom), date, expected guest count
- Set `autoDeleteAfter7Days: true` → event data removed 7 days after event
- **Create meal types** for event: custom title, emoji, color, veg/non-veg tag
  - Examples: "Veg Thali 🥗", "Chicken Biryani 🍗", "Jain Thali 🙏", "Dessert 🎂"
- **Generate event QR**: share event join code with guests
- **View guest analytics**: total/adults/children/vegCount/nonVegCount in real-time
- **Edit guest names**: rename "Guest-2" → "Sunita Mahanta" after they join
- **Mark guest attendance**: check guests in at event door
- **Export guest list**: XLSX with all party details

---

## ROLE: EVENT ADMIN

### 1. Account Creation
**Screens**: event_admin_signup_screen

- Register specifically as eventAdmin
- Required fields: name, mobile, email, password
- Plus event-specific fields: event name, event type (dropdown with presets), event date, expected guest count
- `autoDeleteAfter7Days` toggle: remove event data automatically
- Event + organization created automatically on signup
- Login → event admin shell (simpler than regular admin)

### 2. Event Dashboard
**Screens**: event_admin_shell, event_admin_landing_screen, event_admin_dashboard_tab

- Focused on: guest count, meal distribution, attendance status
- **Live statistics** (via WebSocket):
  - Total confirmed guests (adults + children)
  - Veg count vs non-veg count
  - Per meal-type selection count (how many chose each option)
  - Present vs pending check-in
- Does NOT show hostel analytics, org management, or regular attendance

### 3. Guest Onboarding via QR
**Screens**: event_qr_scanner_view (for admin QR display), event_guest_join_screen (for guests)

- Event admin shows/shares event join code
- Guests scan QR → enter name + adult/child counts → submit
- No account creation required for guests
- Admin sees guest party appear instantly in dashboard

### 4. Guest List Management
**Screens**: event_admin_guests_tab

- See all joined guest parties
- Each party shows: primary guest name + all persons (adult/child tags)
- **Edit guest names**: tap any "Guest-N" → type actual name
- **View meal preferences**: see what each person selected
- **Mark check-in**: tap "Present" for each person at event door
- **Remove party**: remove entire party if needed

### 5. Meal Type Management
**Screens**: event_admin_meals_tab

- Create custom meal types: title, emoji, color
- Mark each as veg or non-veg (for analytics)
- See count of guests who selected each type
- Edit/delete meal types

---

## ROLE: EVENT GUEST

### 1. Quick Join Flow (No Account Required)
**Screens**: event_entry_screen, event_guest_join_screen, event_guest_shell

**Flow:**
1. Open app → tap "Continue as Event"
2. Enter event join code OR scan event QR code
3. Enter primary guest name (your own name)
4. Enter number of ADULTS in your party (including yourself)
5. Enter number of CHILDREN in your party
6. (Optional) Select meal type for each person
7. Tap "Confirm & Join" → EventGuestParty created

**Example:**
```
Rahul Mahanta joins with 3 adults + 2 children:
Party created:
  [0] Rahul Mahanta   — Primary, Adult, Veg [selected]
  [1] Guest-2         — Adult (rename later)
  [2] Guest-3         — Adult (rename later)
  [3] Guest-4         — Child (rename later)
  [4] Guest-5         — Child (rename later)
```

### 2. Guest Party Management
**Screens**: event_guest_shell

**After joining:**
- See full party list with name tags
- **Rename guests**: tap "Guest-2" → type "Sunita Mahanta"
- **Select meal type per person**: each person independently selects from event's meal types
- **Select meal preference per person**: Veg/Chicken/Fish/Mutton/Egg/Jain (if enabled)
- View your party's attendance status

### 3. Attendance at Event
- Show party QR/name at event check-in counter
- Event admin marks each person as present
- Guest can see their own check-in status

---

## KEY WORKFLOWS (Step-by-Step)

### Workflow 1: New Organization Onboarding
1. Admin downloads app → taps "Admin/Manager" → signs up as hostelAdmin
2. Organization created automatically (slug = org name)
3. Admin taps "Create Group" → "Boys Hostel Block A", type: hostel
4. Admin configures meals: "Breakfast 7-9 AM", "Lunch 12-2 PM", "Dinner 7-9 PM"
5. Admin enables meal preferences: Veg, Chicken, Egg
6. Admin taps "Generate QR" → shares QR image via WhatsApp group
7. Students download app → scan QR → immediately joined to group
8. Students see meal schedule and can mark attendance next morning

### Workflow 2: Daily Meal Marking (Student)
1. Student opens app at 8 AM
2. App shows "Breakfast" card — "7:00–9:00 AM window" — OPEN
3. Student taps "Present" → selects "Veg" preference → confirms
4. Server validates: window open ✓, not blocked ✓, upserts record
5. Admin dashboard updates in real-time (WebSocket `attendance.marked.v1`)
6. Analytics queue job aggregates data asynchronously
7. At 9 AM window closes — subsequent marks return 423 error

### Workflow 3: Admin Override
1. Student forgot to mark attendance, messages admin
2. Admin → Attendance screen → filters by student + today's date
3. Admin taps "Override" for student's Breakfast record
4. Changes status: "Absent" → "Present"
5. System bypasses window check (admin override)
6. AuditLog records: `actorId=admin, targetId=attendance, markedBy=admin.id`
7. Student sees updated status in their attendance history

### Workflow 4: Monthly Report Export
1. Admin → Reports section
2. Selects: Group = "Boys Hostel", Date = "June 1–30 2026"
3. Taps "Export XLSX" → BullMQ export-queue job created
4. ExportWorker generates XLSX via exceljs (date, name, meal, status, preference columns)
5. File downloaded to device
6. Admin can also tap "Export for PDF" → Flutter generates formatted PDF client-side
7. Admin submits XLSX to hostel management for billing

### Workflow 5: Event Guest Management
1. Event admin creates "Annual Prize Giving Ceremony", 3 meal types: Veg/Chicken/Jain
2. Shares join code "EVT-ABC123" printed on invitation cards
3. Guest Mehra Ji opens app → taps "Event" → enters code → enters "Mehra Ji" + 2 adults + 1 child
4. System creates: Mehra Ji [Veg][Adult], Guest-2 [Adult], Guest-3 [Child]
5. Mehra Ji edits: Guest-2 → "Sunita Mehra", Guest-3 → "Aarav Mehra"
6. Each person selects meal type (Mehra Ji: Jain, Sunita: Chicken, Aarav: Veg)
7. At event door: admin scans list, marks Mehra family as present
8. Admin's dashboard shows: total 3, Veg 1, Chicken 1, Jain 1

### Workflow 6: Vacation Mode
1. Student going home for Diwali holidays
2. Opens Settings → toggles "Vacation Mode ON"
3. Backend: `isVacationMode = true` on User record
4. Student excluded from daily expected attendance count
5. AttendanceReminderWorker: skips reminders for vacation users
6. Analytics: shows student as "on vacation" separately (not counted as absent)
7. On return: toggle "Vacation Mode OFF" → normal tracking resumes

---

## PERMISSIONS MATRIX

| Feature | student/member/guest | messManager/hostelManager | hostelAdmin/orgManager | eventAdmin |
|---------|---------------------|--------------------------|------------------------|------------|
| Mark own attendance | ✅ | ✅ | ✅ | ❌ |
| View own history | ✅ | ✅ | ✅ | ❌ |
| Override others' attendance | ❌ | ✅ | ✅ | ❌ |
| View group analytics | ❌ | ✅ | ✅ | ❌ |
| Manage group members | ❌ | ✅ | ✅ | ❌ |
| Create/edit meals | ❌ | ✅ | ✅ | ❌ |
| Update weekly schedule | ❌ | ✅ | ✅ | ❌ |
| Export XLSX reports | ❌ | ✅ | ✅ | ✅ (event) |
| Create groups | ❌ | ❌ | ✅ | ❌ |
| Create events | ❌ | ❌ | ✅ | ✅ |
| View org dashboard | ❌ | ✅ | ✅ | ❌ |
| Manage org settings | ❌ | ❌ | ✅ | ❌ |
| Block/unblock members | ❌ | ✅ | ✅ | ❌ |
| Configure mealConfig | ❌ | ✅ | ✅ | ❌ |
| Toggle vacation mode | ✅ | ✅ | ✅ | ❌ |
| Toggle default attendance | ✅ | ✅ | ✅ | ❌ |
| Manage event guests | ❌ | ❌ | ✅ | ✅ |
| Create event meal types | ❌ | ❌ | ✅ | ✅ |
| Mark event attendance | ❌ | ❌ | ✅ | ✅ |
| View event analytics | ❌ | ❌ | ✅ | ✅ |

---

## NOTIFICATION BEHAVIOR

| Trigger | Recipients | When Sent | Smart Cancellation |
|---------|-----------|-----------|-------------------|
| Attendance reminder (60 min) | Group members | 60 min before window closes | Skip if already marked |
| Attendance closing (30 min) | Group members | 30 min before window closes | Skip if already marked |
| Override notification | Specific member | When admin overrides their record | No cancellation |
| Weekly summary digest | All members | Every Monday 9 AM | Skip if vacation mode |

**Vacation mode**: All reminders cancelled when `isVacationMode: true`.
**Default attendance mode**: Reminder may be sent but action is "mark if absent" instead of "mark if present".

---

## PRODUCT PHILOSOPHY

1. **Fast attendance** — one tap to mark present. Maximum 2 taps if preferences enabled.
2. **QR simplicity** — scanning takes 3 seconds. No manual user import by admin.
3. **Low operational friction** — admin can configure everything from mobile. No desktop required.
4. **Mobile-first** — Android-first, ChangeNotifier state management, no heavy dependencies.
5. **Dynamic rendering** — meal slots, event types, preferences are all configurable. Not hardcoded.
6. **Event system is lightweight** — event guests don't need accounts. Maximum 4-step join flow.
7. **Startup-grade UX** — inspired by Linear, Stripe, CRED. Premium Material 3. No ERP complexity.
8. **Backend drives config** — admin changes (meal visibility, preferences, schedules) immediately reflected in Flutter UI without app update.
