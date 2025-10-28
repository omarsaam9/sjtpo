# Design Guidelines - Student Dashboard (لوحة تحكم الطالب)

## Design Approach
**System-Based with Educational Focus**: Clean, approachable design inspired by modern learning platforms like Khan Academy and Google Classroom, optimized for Arabic RTL layout and parent-friendly navigation.

## RTL Layout Specifications
- All layouts flow right-to-left for Arabic content
- Navigation, buttons, and interactive elements mirror accordingly
- Text alignment: right-aligned by default
- Icons and arrows reverse direction (back arrows point right, forward arrows point left)

## Core Design Elements

### Typography
**Arabic Fonts**: 
- Primary: 'Cairo' or 'Tajawal' (Google Fonts) - clean, modern Arabic font
- Headings: Bold (700), sizes 2xl to 4xl
- Body text: Regular (400), size base to lg
- Welcome message: SemiBold (600), size 3xl

**Hierarchy**:
- Page title: text-4xl font-bold
- Section headers: text-2xl font-semibold
- Level/lesson titles: text-xl font-medium
- Body content: text-base font-regular

### Layout System
**Spacing**: Tailwind units of 4, 6, 8, 12, 16, 20
- Container padding: px-6 md:px-12
- Section spacing: py-12 md:py-20
- Card spacing: p-6 md:p-8
- Gap between elements: gap-4 to gap-8

**Grid Structure**:
- Desktop: 2-3 columns for level/lesson cards (grid-cols-2 lg:grid-cols-3)
- Tablet: 2 columns (md:grid-cols-2)
- Mobile: Single column (grid-cols-1)
- Max container width: max-w-7xl

### Component Library

**Loading Page**:
- Full viewport white background (bg-white min-h-screen)
- Centered loading animation with 4-6 small squares (16x16px each)
- Squares animate in sequence with stagger effect (bounce/pulse)
- Spacing between squares: gap-2
- Overall loading container: rounded corners (rounded-xl), subtle shadow

**Welcome Header**:
- Typewriter animation for "مرحبا بولي أمر الطالب [student name]"
- Display as hero section at top of dashboard
- Letter-by-letter reveal with cursor blink effect
- Animation duration: 2-3 seconds
- Positioned in card with rounded-2xl, p-8

**Content Cards** (Levels & Lessons):
- Rounded corners: rounded-xl (12px radius)
- Padding: p-6
- Hover state: subtle lift with shadow increase
- Click state: brief scale-down (scale-95) before loading page appears
- Each card contains:
  - Icon/number indicator (top right for RTL)
  - Title (bold, large)
  - Description or progress indicator
  - Clickable area spans full card

**Navigation Structure**:
- Sidebar or top navigation for main sections
- Breadcrumbs showing current location (Level > Lesson)
- Back button (arrow pointing right for RTL) to return to previous view

### Scroll Animations
**Fade-in-up Pattern**:
- Cards start 20px below final position with opacity 0
- Animate to final position with opacity 100
- Stagger: 100ms delay between consecutive cards
- Trigger: When element enters viewport (threshold: 50%)
- Duration: 400-600ms
- Easing: ease-out

**Sections to Animate**:
- All level cards
- All lesson cards
- Statistics/progress sections
- Footer content

### Page Structure

**Main Dashboard Layout**:
1. Welcome Header (typewriter animation, rounded-2xl)
2. Quick Stats Section (if applicable - progress, completed lessons)
3. Levels Grid (2-3 columns, scroll-animated cards)
4. Each Level Card links to Google Drive or expands to show lessons

**Level Detail View**:
1. Level header with back button
2. Lessons Grid (2-3 columns, scroll-animated cards)
3. Each Lesson Card links to Google Drive

**State Management**:
- Loading state: Shows white loading page with animated squares
- Content state: Shows dashboard with scroll animations
- Transition: Fade between states (300ms)

### Interactive Behavior

**Click Flow**:
1. User clicks level/lesson card
2. Card briefly scales down (scale-95, 100ms)
3. White loading page appears with animated squares
4. After brief delay (500-1000ms), navigate to Google Drive link
5. Same flow applies for all clickable items

**Hover States**:
- Cards: Slight shadow increase, subtle scale (scale-102)
- Buttons: Background opacity change
- Links: Underline appearance

### Accessibility
- Proper heading hierarchy (h1, h2, h3)
- Sufficient color contrast for all text
- Focus states visible on all interactive elements
- Loading states announced to screen readers
- Keyboard navigation support

### Visual Enhancements
- Subtle gradients for depth (optional on cards)
- Consistent shadow system: sm, md, lg for layering
- Rounded corners throughout: rounded-xl as standard
- Whitespace generous for breathing room
- Progress indicators where applicable (percentage bars, checkmarks)

### Images
**Optional Hero Image**: Educational-themed illustration or photo at dashboard top (student studying, books, learning environment). If used, place behind welcome message with overlay for text readability.

**Icon System**: Use Heroicons or Material Icons for:
- Level indicators (numbers in circles)
- Lesson types (video, document, quiz icons)
- Navigation (back, home, settings)
- Loading squares (simple square divs, not icons)

This design creates a welcoming, easy-to-navigate dashboard for parents to access their children's educational materials with smooth, professional animations and clear visual feedback.