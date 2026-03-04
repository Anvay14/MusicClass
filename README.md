# MusicClass - Music Education Management System

A modern, user-friendly web application for managing music classes, student information, class notes, events, and fee collection.

## Features

### 🎵 For Administrators
- **Student Management**: Add, view, and manage student enrollments
- **Class Management**: Create and manage multiple music classes with different levels
- **Payment Tracking**: Complete fee collection system with multiple payment methods
  - Record cash, bank transfer, cheque, and online payments
  - Track payment status (pending, completed, overdue)
  - Generate payment reports
- **Event Management**: Schedule class events, recitals, and special performances
- **Analytics & Reports**: Comprehensive dashboard with payment statistics and collection reports
- **Class Notes**: Share educational notes and resources with students

### 👨‍🎓 For Students
- **Class Dashboard**: View enrolled classes and schedules
- **Payment Tracking**: Monitor your fee payments and due dates
- **Class Notes**: Access all notes and resources from your classes
- **Event Calendar**: View upcoming events and past performances
- **Multiple Payment Options**: Pay fees through various methods

## Demo Credentials

### Admin Account
- **Email**: `admin@musicclass.com`
- **Password**: `admin123`

### Student Account
- **Email**: `student1@musicclass.com`
- **Password**: `student123`

## Technology Stack

- **Frontend**: Next.js 16, React, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **State Management**: React Context, SWR
- **Storage**: In-memory database (can be upgraded to Supabase, PostgreSQL, etc.)

## Getting Started

### Installation

```bash
npm install
# or
pnpm install
```

### Running the Development Server

```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Usage Guide

### Admin Dashboard

1. **Login** with admin credentials
2. **Dashboard** - View key metrics and quick actions
3. **Students** - Add new students and manage enrollments
4. **Classes** - Create new classes and add notes
5. **Events** - Schedule performances and special events
6. **Payments** - Track all student payments and record new ones
7. **Reports** - View analytics and payment reports

### Student Portal

1. **Login** with student credentials
2. **Dashboard** - See enrolled classes and payment status
3. **My Classes** - View class schedules and notes
4. **My Payments** - Track your fee payments
5. **Events** - View upcoming events and performances
6. **Notes** - Access all class materials

## Payment Management

### Recording Payments (Admin)
1. Navigate to **Payments** section
2. Click **Record Payment**
3. Fill in student email, amount, month, and payment method
4. Select payment status
5. Save the payment

### Viewing Payment Status (Student)
1. Go to **My Payments**
2. View summary of:
   - Amount due
   - Total paid
   - Payment history
3. Pay outstanding amounts through the app

## Key Features Explained

### Fee Collection System
- Multiple payment methods supported
- Real-time payment status tracking
- Automatic overdue detection
- Payment history and receipts

### Class Management
- Organize students by class level
- Track class enrollment
- Share class-specific notes
- Schedule class-related events

### Analytics
- Revenue tracking
- Payment completion rates
- Student enrollment statistics
- Monthly projections

## Project Structure

```
app/
├── api/
│   └── auth/          # Authentication endpoints
├── dashboard/         # Protected routes
│   ├── students/      # Student management (admin)
│   ├── classes/       # Class management (admin)
│   ├── payments/      # Payment management (admin)
│   ├── events/        # Event management (admin)
│   ├── reports/       # Analytics (admin)
│   ├── my-classes/    # Student's classes view
│   ├── my-payments/   # Student's payments view
│   ├── my-events/     # Student's events view
│   └── notes/         # Student's notes view
├── login/             # Login page
└── page.tsx           # Home page

components/
├── admin/             # Admin-specific components
├── student/           # Student-specific components
├── navigation.tsx     # Navigation sidebar
└── ui/                # shadcn/ui components

lib/
├── db.ts              # In-memory database
├── auth-context.tsx   # Authentication context
└── utils.ts           # Utility functions
```

## Data Model

### Users
- Unique email and password
- Role-based access (admin/student)
- User profile information

### Students
- Linked to user accounts
- Enrollment date and phone number
- Track enrolled classes

### Classes
- Name, instructor, schedule
- Difficulty level (Beginner/Intermediate/Advanced)
- Student capacity and enrollment

### Payments
- Monthly fee tracking
- Multiple payment methods
- Status tracking (pending/completed/overdue)
- Due dates and payment dates

### Events
- Event name, description, date, location
- Can be linked to multiple classes
- Categorized as upcoming or past

## Future Enhancements

- [ ] Email notifications for payment reminders
- [ ] Online payment gateway integration (Stripe/PayPal)
- [ ] Video upload for class content
- [ ] Student attendance tracking
- [ ] Parent portal for younger students
- [ ] SMS notifications
- [ ] Export to PDF/Excel
- [ ] Student progress tracking
- [ ] Mobile app
- [ ] Automated invoice generation

## Customization

### Adding a Database Integration

To upgrade from in-memory storage to a real database:

1. Set up Supabase or another database
2. Replace the in-memory functions in `lib/db.ts` with actual database calls
3. Update API routes in `app/api/`
4. Add environment variables for database connection

### Styling

The app uses Tailwind CSS with a custom color scheme. Modify colors in:
- `tailwind.config.ts` - Theme colors
- `app/globals.css` - Global styles
- Component className props - Specific component styling

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review the code comments
3. Check the demo data in `lib/db.ts`

## License

This project is provided as-is for educational and commercial use.

---

**Built with ❤️ for music educators and students**
# MusicClass
