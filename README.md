---
Name: Harman  
UID: 24BCF10046  
Section: 24BCF -1(B)  

---

# Student Registration Form

## Project Overview
This is a React-based student registration form application that demonstrates form handling, validation, and user interaction. The application collects student information with real-time validation and provides immediate feedback to users.

## Approach & Architecture

### 1. **React Component Structure**
   - Built using **React 19** with modern hooks
   - **Functional Component**: Uses `StudentForm` as the main component
   - **Vite Build Tool**: Fast development server and optimized production builds
   - **ES Modules**: Modern JavaScript module system

### 2. **State Management**
   - **useState Hook**: Manages form data and validation errors
   - **Form State**: Object containing `name`, `email`, and `age` fields
   - **Error State**: Object to track validation errors for each field

### 3. **Form Handling Strategy**

#### Input Change Handler
- **handleChange Function**: Updates form state dynamically as user types
- **Spread Operator**: Preserves existing form data while updating specific fields
- **Real-time Updates**: Form state reflects user input immediately

#### Validation Logic
- **validate Function**: Comprehensive validation for all fields
- **Field-Specific Rules**:
  - **Name**: 9-50 characters (string length validation)
  - **Email**: Regex pattern matching (`\S+@\S+\.\S+`)
  - **Age**: Numeric range validation (16-30)
- **Error Accumulation**: Collects all validation errors before submission

#### Submit Handler
- **handleSubmit Function**: Prevents default form submission
- **Validation Check**: Runs validation before processing
- **Success Alert**: Displays confirmation on successful validation

### 4. **User Experience Design**
   - **Real-time Validation**: Errors display immediately upon input
   - **Visual Feedback**: Red borders and error messages for invalid fields
   - **Conditional Styling**: CSS classes applied based on error state
   - **Accessible Labels**: Proper form labels for all inputs

### 5. **Styling Approach**
   - **CSS Modules**: Component-specific styling in `Form.css`
   - **Responsive Design**: Centered container with fixed width
   - **Modern Aesthetics**: Clean design with shadows and rounded corners
   - **Error Highlighting**: Red borders and text for validation feedback

### 6. **Form Fields Implementation**
   - **Text Input**: For name and email fields
   - **Number Input**: For age field with numeric constraints
   - **Submit Button**: Triggers validation and submission
   - **Error Display**: Conditional rendering of error messages

## File Structure
```
exp1/
├── src/
│   ├── App.jsx           # Main form component with logic
│   ├── Form.css          # Component styling
│   ├── main.jsx          # React entry point
│   └── assets/           # Static assets
├── public/
│   └── index.html        # HTML template
├── package.json          # Dependencies and scripts
├── vite.config.js        # Vite configuration
├── eslint.config.js      # ESLint configuration
└── README.md             # This documentation file
```

## Technologies Used
- **React 19.2.5**: UI library with hooks
- **Vite 8.0.9**: Build tool and development server
- **ESLint**: Code linting and quality assurance

## Key Features
✅ Real-time form validation  
✅ Dynamic error display  
✅ State management with hooks  
✅ Responsive and accessible design  
✅ Clean and maintainable code structure  

## Learning Outcomes
- Implementing controlled components in React
- Using useState for complex state management
- Creating custom validation functions
- Handling form submission and prevention
- Applying conditional styling based on state
- Understanding event handling in React

## Running the Project

### Install Dependencies
```bash
npm install
```

### Start Development Server
```bash
npm run dev
```

### Build for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

## Form Validation Rules

### Name Field
- **Required**: Must be filled
- **Length**: 9-50 characters
- **Type**: Text input

### Email Field
- **Required**: Must be filled
- **Format**: Valid email address (contains @ and domain)
- **Type**: Text input

### Age Field
- **Required**: Must be filled
- **Range**: 16-30 years
- **Type**: Number input

## Future Enhancements
- Add more form fields (phone, address, etc.)
- Implement server-side validation
- Add form data persistence
- Create multi-step form wizard
- Add loading states and animations
- Implement form auto-save functionality
- Add comprehensive input sanitization
- Create admin dashboard for form submissions</content>
<parameter name="filePath">/Users/harmansingh/Documents/experiment 1.33/exp1/README.md