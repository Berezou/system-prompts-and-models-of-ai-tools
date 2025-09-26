# v0 UI Generation - Practical Examples

## Overview

v0 is Vercel's AI-powered UI generation tool that creates React/Next.js components using MDX format. This guide provides practical examples of using v0 for various UI generation tasks.

## Basic Component Generation

### Example 1: Simple Button Component

```tsx
<CodeProject id="button-component">
  <Button 
    variant="primary"
    size="medium"
    onClick={() => console.log('Button clicked')}
  >
    Click Me
  </Button>
</CodeProject>
```

**Generated Code:**
```tsx
export const Button = ({ variant = "primary", size = "medium", children, onClick }) => {
  const baseClasses = "inline-flex items-center justify-center rounded-md font-medium transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none ring-offset-background";
  
  const variantClasses = {
    primary: "bg-primary text-primary-foreground hover:bg-primary/90",
    secondary: "bg-secondary text-secondary-foreground hover:bg-secondary/80",
    destructive: "bg-destructive text-destructive-foreground hover:bg-destructive/90",
    outline: "border border-input hover:bg-accent hover:text-accent-foreground",
    ghost: "hover:bg-accent hover:text-accent-foreground",
    link: "underline-offset-4 hover:underline text-primary"
  };
  
  const sizeClasses = {
    default: "h-10 py-2 px-4",
    sm: "h-9 px-3 rounded-md",
    lg: "h-11 px-8 rounded-md",
    icon: "h-10 w-10"
  };
  
  return (
    <button
      className={`${baseClasses} ${variantClasses[variant]} ${sizeClasses[size]}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
};
```

### Example 2: Card Component with Image

```tsx
<CodeProject id="product-card">
  <Card className="max-w-sm">
    <CardImage 
      src="/placeholder.svg?height=200&width=300&query=product"
      alt="Product image"
      className="w-full h-48 object-cover"
    />
    <CardContent className="p-4">
      <CardTitle>Premium Headphones</CardTitle>
      <CardDescription>
        High-quality wireless headphones with noise cancellation
      </CardDescription>
      <div className="flex items-center justify-between mt-4">
        <span className="text-2xl font-bold">$299</span>
        <Button>Add to Cart</Button>
      </div>
    </CardContent>
  </Card>
</CodeProject>
```

**Generated Code:**
```tsx
export const Card = ({ className, children, ...props }) => (
  <div
    className={`rounded-lg border bg-card text-card-foreground shadow-sm ${className}`}
    {...props}
  >
    {children}
  </div>
);

export const CardContent = ({ className, ...props }) => (
  <div className={`p-6 pt-0 ${className}`} {...props} />
);

export const CardDescription = ({ className, ...props }) => (
  <p className={`text-sm text-muted-foreground ${className}`} {...props} />
);

export const CardImage = ({ className, ...props }) => (
  <img className={`rounded-t-lg ${className}`} {...props} />
);

export const CardTitle = ({ className, ...props }) => (
  <h3 className={`text-2xl font-semibold leading-none tracking-tight ${className}`} {...props} />
);
```

## Complex UI Patterns

### Example 3: Dashboard Layout

```tsx
<CodeProject id="dashboard-layout">
  <div className="min-h-screen bg-gray-50">
    <header className="bg-white shadow-sm border-b">
      <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div className="flex justify-between items-center h-16">
          <div className="flex items-center">
            <h1 className="text-xl font-semibold">Dashboard</h1>
          </div>
          <div className="flex items-center space-x-4">
            <Button variant="outline">Settings</Button>
            <Button>Profile</Button>
          </div>
        </div>
      </div>
    </header>
    
    <main className="max-w-7xl mx-auto py-6 sm:px-6 lg:px-8">
      <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center">
              <div className="p-2 bg-blue-100 rounded-lg">
                <Users className="h-6 w-6 text-blue-600" />
              </div>
              <div className="ml-4">
                <p className="text-sm font-medium text-gray-600">Total Users</p>
                <p className="text-2xl font-semibold">1,234</p>
              </div>
            </div>
          </CardContent>
        </Card>
        
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center">
              <div className="p-2 bg-green-100 rounded-lg">
                <DollarSign className="h-6 w-6 text-green-600" />
              </div>
              <div className="ml-4">
                <p className="text-sm font-medium text-gray-600">Revenue</p>
                <p className="text-2xl font-semibold">$45,678</p>
              </div>
            </div>
          </CardContent>
        </Card>
        
        <Card>
          <CardContent className="p-6">
            <div className="flex items-center">
              <div className="p-2 bg-purple-100 rounded-lg">
                <TrendingUp className="h-6 w-6 text-purple-600" />
              </div>
              <div className="ml-4">
                <p className="text-sm font-medium text-gray-600">Growth</p>
                <p className="text-2xl font-semibold">+12%</p>
              </div>
            </div>
          </CardContent>
        </Card>
      </div>
    </main>
  </div>
</CodeProject>
```

### Example 4: Form with Validation

```tsx
<CodeProject id="contact-form">
  <form className="max-w-md mx-auto space-y-6">
    <div>
      <label className="block text-sm font-medium text-gray-700 mb-2">
        Name
      </label>
      <input
        type="text"
        className="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
        placeholder="Enter your name"
      />
    </div>
    
    <div>
      <label className="block text-sm font-medium text-gray-700 mb-2">
        Email
      </label>
      <input
        type="email"
        className="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
        placeholder="Enter your email"
      />
    </div>
    
    <div>
      <label className="block text-sm font-medium text-gray-700 mb-2">
        Message
      </label>
      <textarea
        rows={4}
        className="w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
        placeholder="Enter your message"
      />
    </div>
    
    <Button type="submit" className="w-full">
      Send Message
    </Button>
  </form>
</CodeProject>
```

## Interactive Components

### Example 5: Modal with State Management

```tsx
<CodeProject id="modal-component">
  <Modal>
    <ModalTrigger asChild>
      <Button>Open Modal</Button>
    </ModalTrigger>
    <ModalContent>
      <ModalHeader>
        <ModalTitle>Confirm Action</ModalTitle>
        <ModalDescription>
          Are you sure you want to perform this action? This cannot be undone.
        </ModalDescription>
      </ModalHeader>
      <ModalFooter>
        <Button variant="outline">Cancel</Button>
        <Button>Confirm</Button>
      </ModalFooter>
    </ModalContent>
  </Modal>
</CodeProject>
```

**Generated Code:**
```tsx
import { useState } from 'react';

export const Modal = ({ children }) => {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <div>
      {children}
    </div>
  );
};

export const ModalTrigger = ({ asChild, children }) => {
  if (asChild) {
    return React.cloneElement(children, {
      onClick: () => setIsOpen(true)
    });
  }
  return (
    <button onClick={() => setIsOpen(true)}>
      {children}
    </button>
  );
};

export const ModalContent = ({ children }) => {
  if (!isOpen) return null;
  
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center">
      <div className="fixed inset-0 bg-black bg-opacity-50" />
      <div className="relative bg-white rounded-lg shadow-xl max-w-md w-full mx-4">
        {children}
      </div>
    </div>
  );
};

export const ModalHeader = ({ children }) => (
  <div className="p-6 border-b">
    {children}
  </div>
);

export const ModalTitle = ({ children }) => (
  <h2 className="text-lg font-semibold">{children}</h2>
);

export const ModalDescription = ({ children }) => (
  <p className="text-sm text-gray-600 mt-2">{children}</p>
);

export const ModalFooter = ({ children }) => (
  <div className="p-6 border-t flex justify-end space-x-2">
    {children}
  </div>
);
```

### Example 6: Data Table with Sorting

```tsx
<CodeProject id="data-table">
  <div className="w-full">
    <div className="bg-white shadow-sm rounded-lg overflow-hidden">
      <table className="min-w-full divide-y divide-gray-200">
        <thead className="bg-gray-50">
          <tr>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Name
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Email
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Role
            </th>
            <th className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider">
              Actions
            </th>
          </tr>
        </thead>
        <tbody className="bg-white divide-y divide-gray-200">
          <tr>
            <td className="px-6 py-4 whitespace-nowrap text-sm font-medium text-gray-900">
              John Doe
            </td>
            <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-500">
              john@example.com
            </td>
            <td className="px-6 py-4 whitespace-nowrap">
              <span className="px-2 inline-flex text-xs leading-5 font-semibold rounded-full bg-green-100 text-green-800">
                Admin
              </span>
            </td>
            <td className="px-6 py-4 whitespace-nowrap text-sm font-medium">
              <Button variant="outline" size="sm">Edit</Button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</CodeProject>
```

## Responsive Design

### Example 7: Mobile-First Navigation

```tsx
<CodeProject id="responsive-nav">
  <nav className="bg-white shadow-lg">
    <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div className="flex justify-between h-16">
        <div className="flex items-center">
          <div className="flex-shrink-0">
            <h1 className="text-xl font-bold">Brand</h1>
          </div>
          <div className="hidden md:block">
            <div className="ml-10 flex items-baseline space-x-4">
              <a href="#" className="text-gray-900 hover:text-gray-700 px-3 py-2 rounded-md text-sm font-medium">
                Home
              </a>
              <a href="#" className="text-gray-500 hover:text-gray-700 px-3 py-2 rounded-md text-sm font-medium">
                About
              </a>
              <a href="#" className="text-gray-500 hover:text-gray-700 px-3 py-2 rounded-md text-sm font-medium">
                Services
              </a>
              <a href="#" className="text-gray-500 hover:text-gray-700 px-3 py-2 rounded-md text-sm font-medium">
                Contact
              </a>
            </div>
          </div>
        </div>
        <div className="hidden md:block">
          <div className="ml-4 flex items-center md:ml-6">
            <Button>Get Started</Button>
          </div>
        </div>
        <div className="md:hidden">
          <button className="text-gray-500 hover:text-gray-700 focus:outline-none focus:text-gray-700">
            <svg className="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4 6h16M4 12h16M4 18h16" />
            </svg>
          </button>
        </div>
      </div>
    </div>
  </nav>
</CodeProject>
```

### Example 8: Grid Layout with Breakpoints

```tsx
<CodeProject id="responsive-grid">
  <div className="container mx-auto px-4 py-8">
    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
      <Card className="col-span-1">
        <CardContent className="p-6">
          <h3 className="text-lg font-semibold mb-2">Feature 1</h3>
          <p className="text-gray-600">Description of feature 1</p>
        </CardContent>
      </Card>
      
      <Card className="col-span-1">
        <CardContent className="p-6">
          <h3 className="text-lg font-semibold mb-2">Feature 2</h3>
          <p className="text-gray-600">Description of feature 2</p>
        </CardContent>
      </Card>
      
      <Card className="col-span-1 sm:col-span-2 lg:col-span-1">
        <CardContent className="p-6">
          <h3 className="text-lg font-semibold mb-2">Feature 3</h3>
          <p className="text-gray-600">Description of feature 3</p>
        </CardContent>
      </Card>
      
      <Card className="col-span-1">
        <CardContent className="p-6">
          <h3 className="text-lg font-semibold mb-2">Feature 4</h3>
          <p className="text-gray-600">Description of feature 4</p>
        </CardContent>
      </Card>
    </div>
  </div>
</CodeProject>
```

## Animation and Interactions

### Example 9: Animated Card Hover Effects

```tsx
<CodeProject id="animated-cards">
  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
    <Card className="group hover:shadow-lg transition-shadow duration-300">
      <CardContent className="p-6">
        <div className="flex items-center space-x-4">
          <div className="p-3 bg-blue-100 rounded-lg group-hover:bg-blue-200 transition-colors duration-300">
            <svg className="h-6 w-6 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
          </div>
          <div>
            <h3 className="text-lg font-semibold group-hover:text-blue-600 transition-colors duration-300">
              Fast Performance
            </h3>
            <p className="text-gray-600">Lightning-fast loading times</p>
          </div>
        </div>
      </CardContent>
    </Card>
    
    <Card className="group hover:shadow-lg transition-shadow duration-300">
      <CardContent className="p-6">
        <div className="flex items-center space-x-4">
          <div className="p-3 bg-green-100 rounded-lg group-hover:bg-green-200 transition-colors duration-300">
            <svg className="h-6 w-6 text-green-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
          <div>
            <h3 className="text-lg font-semibold group-hover:text-green-600 transition-colors duration-300">
              Secure
            </h3>
            <p className="text-gray-600">Enterprise-grade security</p>
          </div>
        </div>
      </CardContent>
    </Card>
    
    <Card className="group hover:shadow-lg transition-shadow duration-300">
      <CardContent className="p-6">
        <div className="flex items-center space-x-4">
          <div className="p-3 bg-purple-100 rounded-lg group-hover:bg-purple-200 transition-colors duration-300">
            <svg className="h-6 w-6 text-purple-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path strokeLinecap="round" strokeLinejoin="round" strokeWidth={2} d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
            </svg>
          </div>
          <div>
            <h3 className="text-lg font-semibold group-hover:text-purple-600 transition-colors duration-300">
              User Friendly
            </h3>
            <p className="text-gray-600">Intuitive interface design</p>
          </div>
        </div>
      </CardContent>
    </Card>
  </div>
</CodeProject>
```

## Best Practices for v0

### 1. Component Structure
- Use semantic HTML elements
- Implement proper accessibility attributes
- Follow React best practices
- Use TypeScript for type safety

### 2. Styling
- Use Tailwind CSS consistently
- Implement responsive design
- Follow design system patterns
- Use CSS variables for theming

### 3. Performance
- Optimize images and assets
- Use lazy loading for large components
- Implement proper code splitting
- Minimize bundle size

### 4. Accessibility
- Use proper ARIA labels
- Ensure keyboard navigation
- Provide alternative text for images
- Test with screen readers

### 5. Testing
- Write unit tests for components
- Test user interactions
- Validate accessibility compliance
- Test responsive behavior

---

This guide demonstrates how to effectively use v0 for UI generation. The key is to provide clear descriptions of the desired UI and let v0 handle the implementation details while maintaining code quality and best practices.