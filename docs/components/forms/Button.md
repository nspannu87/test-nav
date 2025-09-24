# Button Component

A versatile button component with multiple variants, sizes, and states.

## Overview

The Button component provides a consistent interface for interactive elements throughout the application. It supports various visual styles, sizes, and states to accommodate different use cases.

## Props

| Prop | Type | Default | Description |
|------|------|---------|-------------|
| `variant` | `'primary' \| 'secondary' \| 'outline' \| 'ghost' \| 'danger'` | `'primary'` | Visual style variant |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | Button size |
| `disabled` | `boolean` | `false` | Disabled state |
| `loading` | `boolean` | `false` | Loading state with spinner |
| `fullWidth` | `boolean` | `false` | Full width button |
| `type` | `'button' \| 'submit' \| 'reset'` | `'button'` | HTML button type |
| `onClick` | `(event: MouseEvent) => void` | - | Click handler |
| `children` | `React.ReactNode` | - | Button content |
| `className` | `string` | - | Additional CSS classes |
| `style` | `React.CSSProperties` | - | Inline styles |

## Variants

### Primary
Primary action button with solid background.

```jsx
<Button variant="primary" onClick={handleClick}>
  Primary Button
</Button>
```

### Secondary
Secondary action button with subtle styling.

```jsx
<Button variant="secondary" onClick={handleClick}>
  Secondary Button
</Button>
```

### Outline
Outlined button with transparent background.

```jsx
<Button variant="outline" onClick={handleClick}>
  Outline Button
</Button>
```

### Ghost
Minimal button with no background or border.

```jsx
<Button variant="ghost" onClick={handleClick}>
  Ghost Button
</Button>
```

### Danger
Destructive action button with warning styling.

```jsx
<Button variant="danger" onClick={handleDelete}>
  Delete Item
</Button>
```

## Sizes

### Small
Compact button for tight spaces.

```jsx
<Button size="sm" onClick={handleClick}>
  Small Button
</Button>
```

### Medium (Default)
Standard button size.

```jsx
<Button size="md" onClick={handleClick}>
  Medium Button
</Button>
```

### Large
Prominent button for important actions.

```jsx
<Button size="lg" onClick={handleClick}>
  Large Button
</Button>
```

## States

### Disabled
Non-interactive button state.

```jsx
<Button disabled onClick={handleClick}>
  Disabled Button
</Button>
```

### Loading
Button with loading spinner.

```jsx
<Button loading onClick={handleClick}>
  Loading Button
</Button>
```

### Full Width
Button that spans full container width.

```jsx
<Button fullWidth onClick={handleClick}>
  Full Width Button
</Button>
```

## Usage Examples

### Basic Usage
```jsx
import { Button } from '@/components/forms/Button';

function MyComponent() {
  const handleClick = () => {
    console.log('Button clicked!');
  };

  return (
    <Button onClick={handleClick}>
      Click me
    </Button>
  );
}
```

### Form Submission
```jsx
import { Button } from '@/components/forms/Button';

function ContactForm() {
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsSubmitting(true);
    
    try {
      await submitForm();
    } finally {
      setIsSubmitting(false);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      {/* Form fields */}
      
      <Button 
        type="submit" 
        loading={isSubmitting}
        disabled={isSubmitting}
      >
        {isSubmitting ? 'Submitting...' : 'Submit'}
      </Button>
    </form>
  );
}
```

### Button Group
```jsx
import { Button } from '@/components/forms/Button';

function ActionButtons() {
  return (
    <div className="flex gap-2">
      <Button variant="primary" onClick={handleSave}>
        Save
      </Button>
      <Button variant="outline" onClick={handleCancel}>
        Cancel
      </Button>
      <Button variant="danger" onClick={handleDelete}>
        Delete
      </Button>
    </div>
  );
}
```

### Icon Button
```jsx
import { Button } from '@/components/forms/Button';
import { PlusIcon, EditIcon, TrashIcon } from '@/components/icons';

function IconButtons() {
  return (
    <div className="flex gap-2">
      <Button variant="primary" size="sm">
        <PlusIcon className="w-4 h-4" />
        Add Item
      </Button>
      
      <Button variant="outline" size="sm">
        <EditIcon className="w-4 h-4" />
      </Button>
      
      <Button variant="danger" size="sm">
        <TrashIcon className="w-4 h-4" />
      </Button>
    </div>
  );
}
```

### Conditional Rendering
```jsx
import { Button } from '@/components/forms/Button';

function ConditionalButton({ user, onEdit, onDelete }) {
  if (!user) return null;

  return (
    <div className="flex gap-2">
      {user.canEdit && (
        <Button variant="outline" onClick={onEdit}>
          Edit
        </Button>
      )}
      
      {user.canDelete && (
        <Button variant="danger" onClick={onDelete}>
          Delete
        </Button>
      )}
    </div>
  );
}
```

## Styling

### Custom Classes
```jsx
<Button 
  className="custom-button" 
  onClick={handleClick}
>
  Custom Styled Button
</Button>
```

```css
.custom-button {
  background: linear-gradient(45deg, #ff6b6b, #4ecdc4);
  border: none;
  color: white;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.custom-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}
```

### Inline Styles
```jsx
<Button 
  style={{
    backgroundColor: '#ff6b6b',
    color: 'white',
    borderRadius: '20px',
    padding: '12px 24px'
  }}
  onClick={handleClick}
>
  Custom Styled Button
</Button>
```

## Accessibility

The Button component includes built-in accessibility features:

- **Keyboard Navigation**: Focusable with Tab key
- **Screen Reader Support**: Proper ARIA labels
- **Focus Indicators**: Visible focus states
- **Disabled State**: Properly announced to screen readers

### ARIA Attributes
```jsx
<Button 
  aria-label="Close dialog"
  onClick={handleClose}
>
  ×
</Button>

<Button 
  aria-describedby="help-text"
  onClick={handleSubmit}
>
  Submit
</Button>
<div id="help-text">Click to submit the form</div>
```

## Testing

### Unit Test Example
```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from './Button';

describe('Button', () => {
  it('renders with correct text', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = jest.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByRole('button')).toBeDisabled();
  });

  it('shows loading state', () => {
    render(<Button loading>Click me</Button>);
    expect(screen.getByTestId('loading-spinner')).toBeInTheDocument();
  });
});
```

## Performance Considerations

- **Memoization**: Use `React.memo` for frequently re-rendered buttons
- **Event Handlers**: Avoid creating new functions in render
- **Loading States**: Debounce rapid clicks to prevent multiple submissions

```jsx
import { memo, useCallback } from 'react';

const Button = memo(({ onClick, ...props }) => {
  const handleClick = useCallback((e) => {
    if (props.disabled || props.loading) return;
    onClick?.(e);
  }, [onClick, props.disabled, props.loading]);

  return (
    <button onClick={handleClick} {...props}>
      {props.children}
    </button>
  );
});
```

## Browser Support

- **Modern Browsers**: Chrome 60+, Firefox 60+, Safari 12+, Edge 79+
- **Mobile**: iOS Safari 12+, Chrome Mobile 60+
- **Accessibility**: Screen readers and keyboard navigation

## Migration Guide

### From v1 to v2
```jsx
// v1
<Button type="primary" size="small" />

// v2
<Button variant="primary" size="sm" />
```

### From v2 to v3
```jsx
// v2
<Button isLoading />

// v3
<Button loading />
```