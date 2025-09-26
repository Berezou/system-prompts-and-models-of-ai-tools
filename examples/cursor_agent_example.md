# Cursor Agent - Practical Examples

## Overview

This document provides practical examples of using the Cursor agent for various development tasks. Cursor is an AI-powered coding assistant that integrates directly into your IDE.

## Basic File Operations

### Example 1: Reading and Analyzing Code

```typescript
// Tool: read_file
{
  "target_file": "src/components/Button.tsx",
  "start_line_one_indexed": 1,
  "end_line_one_indexed": 50,
  "should_read_entire_file": false
}

// Expected Response:
// Returns the first 50 lines of Button.tsx with syntax highlighting
```

### Example 2: Creating a New Component

```typescript
// Tool: edit_file
{
  "target_file": "src/components/Modal.tsx",
  "instructions": "Create a new Modal component with TypeScript",
  "code_edit": `
import React, { useEffect, useRef } from 'react';

interface ModalProps {
  isOpen: boolean;
  onClose: () => void;
  title: string;
  children: React.ReactNode;
}

export const Modal: React.FC<ModalProps> = ({ isOpen, onClose, title, children }) => {
  const modalRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    const handleEscape = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };

    if (isOpen) {
      document.addEventListener('keydown', handleEscape);
      document.body.style.overflow = 'hidden';
    }

    return () => {
      document.removeEventListener('keydown', handleEscape);
      document.body.style.overflow = 'unset';
    };
  }, [isOpen, onClose]);

  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center">
      <div 
        className="fixed inset-0 bg-black bg-opacity-50"
        onClick={onClose}
      />
      <div 
        ref={modalRef}
        className="relative bg-white rounded-lg shadow-xl max-w-md w-full mx-4"
      >
        <div className="flex items-center justify-between p-6 border-b">
          <h2 className="text-xl font-semibold">{title}</h2>
          <button
            onClick={onClose}
            className="text-gray-400 hover:text-gray-600"
          >
            ×
          </button>
        </div>
        <div className="p-6">
          {children}
        </div>
      </div>
    </div>
  );
};
  `
}
```

### Example 3: Searching for Code Patterns

```typescript
// Tool: codebase_search
{
  "query": "authentication middleware implementation",
  "target_directories": ["src/middleware/**", "src/auth/**"],
  "explanation": "Finding authentication logic for security review"
}

// Expected Response:
// Returns relevant code snippets with context and line numbers
```

## Advanced Development Workflows

### Example 4: Setting Up a New Feature

```typescript
// Step 1: Create the main component
{
  "target_file": "src/components/UserProfile.tsx",
  "instructions": "Create a UserProfile component with user data display",
  "code_edit": `
import React from 'react';
import { User } from '../types/user';

interface UserProfileProps {
  user: User;
  onEdit?: () => void;
  onDelete?: () => void;
}

export const UserProfile: React.FC<UserProfileProps> = ({ user, onEdit, onDelete }) => {
  return (
    <div className="bg-white rounded-lg shadow-md p-6">
      <div className="flex items-center space-x-4">
        <img
          src={user.avatar || '/default-avatar.png'}
          alt={user.name}
          className="w-16 h-16 rounded-full object-cover"
        />
        <div>
          <h2 className="text-2xl font-bold text-gray-900">{user.name}</h2>
          <p className="text-gray-600">{user.email}</p>
          <p className="text-sm text-gray-500">Joined {user.joinDate}</p>
        </div>
      </div>
      
      <div className="mt-6">
        <h3 className="text-lg font-semibold mb-2">Profile Information</h3>
        <div className="grid grid-cols-2 gap-4">
          <div>
            <label className="text-sm font-medium text-gray-700">Role</label>
            <p className="text-gray-900">{user.role}</p>
          </div>
          <div>
            <label className="text-sm font-medium text-gray-700">Department</label>
            <p className="text-gray-900">{user.department}</p>
          </div>
        </div>
      </div>
      
      <div className="mt-6 flex space-x-4">
        {onEdit && (
          <button
            onClick={onEdit}
            className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
          >
            Edit Profile
          </button>
        )}
        {onDelete && (
          <button
            onClick={onDelete}
            className="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600"
          >
            Delete User
          </button>
        )}
      </div>
    </div>
  );
};
  `
}

// Step 2: Create the types
{
  "target_file": "src/types/user.ts",
  "instructions": "Create TypeScript types for User entity",
  "code_edit": `
export interface User {
  id: string;
  name: string;
  email: string;
  avatar?: string;
  role: 'admin' | 'user' | 'moderator';
  department: string;
  joinDate: string;
  lastLogin?: string;
  isActive: boolean;
}

export interface UserFormData {
  name: string;
  email: string;
  role: User['role'];
  department: string;
}
  `
}

// Step 3: Add to navigation
{
  "target_file": "src/components/Navigation.tsx",
  "instructions": "Add UserProfile link to navigation",
  "code_edit": `
// ... existing imports ...
import { UserProfile } from './UserProfile';

// ... existing code ...

const Navigation: React.FC = () => {
  return (
    <nav className="bg-gray-800 text-white p-4">
      <div className="container mx-auto flex justify-between items-center">
        <div className="flex space-x-6">
          <Link to="/" className="hover:text-gray-300">Home</Link>
          <Link to="/users" className="hover:text-gray-300">Users</Link>
          <Link to="/profile" className="hover:text-gray-300">Profile</Link>
        </div>
        {/* ... existing code ... */}
      </div>
    </nav>
  );
};
  `
}
```

### Example 5: Database Integration

```typescript
// Tool: edit_file
{
  "target_file": "src/services/userService.ts",
  "instructions": "Create user service with database operations",
  "code_edit": `
import { User, UserFormData } from '../types/user';

class UserService {
  private baseUrl = process.env.REACT_APP_API_URL || 'http://localhost:3001';

  async getUsers(): Promise<User[]> {
    const response = await fetch(`${this.baseUrl}/api/users`);
    if (!response.ok) {
      throw new Error('Failed to fetch users');
    }
    return response.json();
  }

  async getUserById(id: string): Promise<User> {
    const response = await fetch(`${this.baseUrl}/api/users/${id}`);
    if (!response.ok) {
      throw new Error('Failed to fetch user');
    }
    return response.json();
  }

  async createUser(userData: UserFormData): Promise<User> {
    const response = await fetch(`${this.baseUrl}/api/users`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });
    
    if (!response.ok) {
      throw new Error('Failed to create user');
    }
    return response.json();
  }

  async updateUser(id: string, userData: Partial<UserFormData>): Promise<User> {
    const response = await fetch(`${this.baseUrl}/api/users/${id}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });
    
    if (!response.ok) {
      throw new Error('Failed to update user');
    }
    return response.json();
  }

  async deleteUser(id: string): Promise<void> {
    const response = await fetch(`${this.baseUrl}/api/users/${id}`, {
      method: 'DELETE',
    });
    
    if (!response.ok) {
      throw new Error('Failed to delete user');
    }
  }
}

export const userService = new UserService();
  `
}
```

## Testing and Quality Assurance

### Example 6: Writing Tests

```typescript
// Tool: edit_file
{
  "target_file": "src/components/__tests__/UserProfile.test.tsx",
  "instructions": "Create comprehensive tests for UserProfile component",
  "code_edit": `
import React from 'react';
import { render, screen, fireEvent } from '@testing-library/react';
import { UserProfile } from '../UserProfile';
import { User } from '../../types/user';

const mockUser: User = {
  id: '1',
  name: 'John Doe',
  email: 'john@example.com',
  avatar: '/test-avatar.jpg',
  role: 'user',
  department: 'Engineering',
  joinDate: '2023-01-15',
  lastLogin: '2023-12-01',
  isActive: true,
};

describe('UserProfile', () => {
  it('renders user information correctly', () => {
    render(<UserProfile user={mockUser} />);
    
    expect(screen.getByText('John Doe')).toBeInTheDocument();
    expect(screen.getByText('john@example.com')).toBeInTheDocument();
    expect(screen.getByText('Engineering')).toBeInTheDocument();
    expect(screen.getByText('user')).toBeInTheDocument();
  });

  it('displays avatar image', () => {
    render(<UserProfile user={mockUser} />);
    
    const avatar = screen.getByAltText('John Doe');
    expect(avatar).toHaveAttribute('src', '/test-avatar.jpg');
  });

  it('calls onEdit when edit button is clicked', () => {
    const mockOnEdit = jest.fn();
    render(<UserProfile user={mockUser} onEdit={mockOnEdit} />);
    
    fireEvent.click(screen.getByText('Edit Profile'));
    expect(mockOnEdit).toHaveBeenCalledTimes(1);
  });

  it('calls onDelete when delete button is clicked', () => {
    const mockOnDelete = jest.fn();
    render(<UserProfile user={mockUser} onDelete={mockOnDelete} />);
    
    fireEvent.click(screen.getByText('Delete User'));
    expect(mockOnDelete).toHaveBeenCalledTimes(1);
  });

  it('does not render edit button when onEdit is not provided', () => {
    render(<UserProfile user={mockUser} />);
    
    expect(screen.queryByText('Edit Profile')).not.toBeInTheDocument();
  });

  it('does not render delete button when onDelete is not provided', () => {
    render(<UserProfile user={mockUser} />);
    
    expect(screen.queryByText('Delete User')).not.toBeInTheDocument();
  });
});
  `
}
```

### Example 7: Running Tests

```bash
# Tool: run_terminal_cmd
{
  "command": "npm test -- --testNamePattern=UserProfile --watchAll=false",
  "is_background": false,
  "require_user_approval": false,
  "explanation": "Running UserProfile component tests"
}
```

## Performance Optimization

### Example 8: Implementing Memoization

```typescript
// Tool: edit_file
{
  "target_file": "src/components/UserProfile.tsx",
  "instructions": "Add React.memo and useMemo for performance optimization",
  "code_edit": `
import React, { memo, useMemo } from 'react';
import { User } from '../types/user';

interface UserProfileProps {
  user: User;
  onEdit?: () => void;
  onDelete?: () => void;
}

export const UserProfile = memo<UserProfileProps>(({ user, onEdit, onDelete }) => {
  const formattedJoinDate = useMemo(() => {
    return new Date(user.joinDate).toLocaleDateString('en-US', {
      year: 'numeric',
      month: 'long',
      day: 'numeric'
    });
  }, [user.joinDate]);

  const userActions = useMemo(() => {
    const actions = [];
    
    if (onEdit) {
      actions.push(
        <button
          key="edit"
          onClick={onEdit}
          className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
        >
          Edit Profile
        </button>
      );
    }
    
    if (onDelete) {
      actions.push(
        <button
          key="delete"
          onClick={onDelete}
          className="px-4 py-2 bg-red-500 text-white rounded hover:bg-red-600"
        >
          Delete User
        </button>
      );
    }
    
    return actions;
  }, [onEdit, onDelete]);

  return (
    <div className="bg-white rounded-lg shadow-md p-6">
      <div className="flex items-center space-x-4">
        <img
          src={user.avatar || '/default-avatar.png'}
          alt={user.name}
          className="w-16 h-16 rounded-full object-cover"
        />
        <div>
          <h2 className="text-2xl font-bold text-gray-900">{user.name}</h2>
          <p className="text-gray-600">{user.email}</p>
          <p className="text-sm text-gray-500">Joined {formattedJoinDate}</p>
        </div>
      </div>
      
      <div className="mt-6">
        <h3 className="text-lg font-semibold mb-2">Profile Information</h3>
        <div className="grid grid-cols-2 gap-4">
          <div>
            <label className="text-sm font-medium text-gray-700">Role</label>
            <p className="text-gray-900">{user.role}</p>
          </div>
          <div>
            <label className="text-sm font-medium text-gray-700">Department</label>
            <p className="text-gray-900">{user.department}</p>
          </div>
        </div>
      </div>
      
      <div className="mt-6 flex space-x-4">
        {userActions}
      </div>
    </div>
  );
});

UserProfile.displayName = 'UserProfile';
  `
}
```

## Error Handling and Validation

### Example 9: Form Validation

```typescript
// Tool: edit_file
{
  "target_file": "src/components/UserForm.tsx",
  "instructions": "Create a form component with validation",
  "code_edit": `
import React, { useState } from 'react';
import { UserFormData } from '../types/user';

interface UserFormProps {
  initialData?: Partial<UserFormData>;
  onSubmit: (data: UserFormData) => void;
  onCancel: () => void;
}

interface FormErrors {
  name?: string;
  email?: string;
  role?: string;
  department?: string;
}

export const UserForm: React.FC<UserFormProps> = ({ 
  initialData = {}, 
  onSubmit, 
  onCancel 
}) => {
  const [formData, setFormData] = useState<UserFormData>({
    name: initialData.name || '',
    email: initialData.email || '',
    role: initialData.role || 'user',
    department: initialData.department || '',
  });

  const [errors, setErrors] = useState<FormErrors>({});

  const validateForm = (): boolean => {
    const newErrors: FormErrors = {};

    if (!formData.name.trim()) {
      newErrors.name = 'Name is required';
    }

    if (!formData.email.trim()) {
      newErrors.email = 'Email is required';
    } else if (!/\S+@\S+\.\S+/.test(formData.email)) {
      newErrors.email = 'Email is invalid';
    }

    if (!formData.department.trim()) {
      newErrors.department = 'Department is required';
    }

    setErrors(newErrors);
    return Object.keys(newErrors).length === 0;
  };

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    
    if (validateForm()) {
      onSubmit(formData);
    }
  };

  const handleChange = (field: keyof UserFormData) => (
    e: React.ChangeEvent<HTMLInputElement | HTMLSelectElement>
  ) => {
    setFormData(prev => ({
      ...prev,
      [field]: e.target.value
    }));
    
    // Clear error when user starts typing
    if (errors[field]) {
      setErrors(prev => ({
        ...prev,
        [field]: undefined
      }));
    }
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <div>
        <label className="block text-sm font-medium text-gray-700">
          Name *
        </label>
        <input
          type="text"
          value={formData.name}
          onChange={handleChange('name')}
          className={`mt-1 block w-full rounded-md border ${
            errors.name ? 'border-red-500' : 'border-gray-300'
          } px-3 py-2`}
        />
        {errors.name && (
          <p className="mt-1 text-sm text-red-600">{errors.name}</p>
        )}
      </div>

      <div>
        <label className="block text-sm font-medium text-gray-700">
          Email *
        </label>
        <input
          type="email"
          value={formData.email}
          onChange={handleChange('email')}
          className={`mt-1 block w-full rounded-md border ${
            errors.email ? 'border-red-500' : 'border-gray-300'
          } px-3 py-2`}
        />
        {errors.email && (
          <p className="mt-1 text-sm text-red-600">{errors.email}</p>
        )}
      </div>

      <div>
        <label className="block text-sm font-medium text-gray-700">
          Role *
        </label>
        <select
          value={formData.role}
          onChange={handleChange('role')}
          className="mt-1 block w-full rounded-md border border-gray-300 px-3 py-2"
        >
          <option value="user">User</option>
          <option value="moderator">Moderator</option>
          <option value="admin">Admin</option>
        </select>
      </div>

      <div>
        <label className="block text-sm font-medium text-gray-700">
          Department *
        </label>
        <input
          type="text"
          value={formData.department}
          onChange={handleChange('department')}
          className={`mt-1 block w-full rounded-md border ${
            errors.department ? 'border-red-500' : 'border-gray-300'
          } px-3 py-2`}
        />
        {errors.department && (
          <p className="mt-1 text-sm text-red-600">{errors.department}</p>
        )}
      </div>

      <div className="flex space-x-4">
        <button
          type="submit"
          className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
        >
          Save
        </button>
        <button
          type="button"
          onClick={onCancel}
          className="px-4 py-2 bg-gray-500 text-white rounded hover:bg-gray-600"
        >
          Cancel
        </button>
      </div>
    </form>
  );
};
  `
}
```

## Best Practices Summary

### 1. Code Organization
- Use TypeScript for type safety
- Implement proper error handling
- Follow React best practices
- Use semantic HTML elements

### 2. Performance
- Use React.memo for expensive components
- Implement useMemo for expensive calculations
- Optimize re-renders with proper dependencies
- Use lazy loading for large components

### 3. Testing
- Write comprehensive unit tests
- Test user interactions
- Mock external dependencies
- Test error scenarios

### 4. Accessibility
- Use proper ARIA labels
- Ensure keyboard navigation
- Provide alternative text for images
- Use semantic HTML structure

### 5. Security
- Validate all user inputs
- Sanitize data before rendering
- Use HTTPS for API calls
- Implement proper authentication

---

This example demonstrates how to use the Cursor agent effectively for various development tasks. The key is to provide clear instructions and let the AI handle the implementation details while maintaining code quality and best practices.