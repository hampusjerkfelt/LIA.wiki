```
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import '@testing-library/jest-dom';
import ServiceOrderConfirmComponent from './ServiceOrderConfirmComponent';

describe('ServiceOrderConfirmComponent', () => {
  it('renders the information title', () => {
    render(
      <ServiceOrderConfirmComponent
        workOrderInfo={{
          property: 'Test Property',
          space: 'Test Space',
          unit: 'Test Unit',
          phrase: 'Test Phrase',
          freeTextDescription: 'Test Description',
          name: 'Test Name',
          email: 'test@example.com',
          phone: '123456789',
          accessOptionDesc: 'Test Access',
        }}
      />
    );
    expect(screen.getByText(/Serviceanmälan information/i)).toBeInTheDocument();
  });
});
```

***


## 1. What’s Happening in the Dummy Test?
### What it does:
It renders your component with some fake data and checks that the title “Serviceanmälan information” appears on the screen.
### Why:
This proves the component renders and the title is present.


***

## 2. What Else Can We Test?
Your component displays a lot of information from the workOrderInfo prop.
Here are some ideas for what to test next:

### a. Check That All Fields Render
You can check that the property, space, unit, phrase, description, name, email, phone, and access option are displayed.

### b. Check Conditional Rendering
The accessOptionDesc field is only shown if it exists.
You can test both when it’s present and when it’s missing.


***


## 3. Example: Test That All Info Renders
Let’s add a test to check that all the main fields are rendered:

```
// ...existing imports...

describe('ServiceOrderConfirmComponent', () => {
  // ...existing test...

  it('renders all work order info fields', () => {
    render(
      <ServiceOrderConfirmComponent
        workOrderInfo={{
          property: '1,Test Property',
          space: '2,Test Space',
          unit: '3,Test Unit',
          phrase: '4,Test Phrase',
          freeTextDescription: 'Test Description',
          name: 'Test Name',
          email: 'test@example.com',
          phone: '123456789',
          accessOptionDesc: 'Test Access',
        }}
      />
    );
    expect(screen.getByText('Test Property')).toBeInTheDocument();
    expect(screen.getByText('Test Space')).toBeInTheDocument();
    expect(screen.getByText('Test Unit')).toBeInTheDocument();
    expect(screen.getByText('Test Phrase')).toBeInTheDocument();
    expect(screen.getByText('Test Description')).toBeInTheDocument();
    expect(screen.getByText('Test Name')).toBeInTheDocument();
    expect(screen.getByText('test@example.com')).toBeInTheDocument();
    expect(screen.getByText('123456789')).toBeInTheDocument();
    expect(screen.getByText('Test Access')).toBeInTheDocument();
  });

```


***

## 4. Example: Test Conditional Rendering
Let’s check that “Tillträde” (access) is not shown if accessOptionDesc is missing:

```
// ...existing imports...

it('does not render access option if not provided', () => {
  render(
    <ServiceOrderConfirmComponent
      workOrderInfo={{
        property: 'Test Property',
        space: 'Test Space',
        unit: 'Test Unit',
        phrase: 'Test Phrase',
        freeTextDescription: 'Test Description',
        name: 'Test Name',
        email: 'test@example.com',
        phone: '123456789',
        // accessOptionDesc is missing
      }}
    />
  );
  // "Tillträde" should not be in the document
  expect(screen.queryByText('Tillträde:')).not.toBeInTheDocument();
});
```


***

## 5. What’s Happening?

* render(...) puts your component on a fake page.
* screen.getByText(...) finds text on the page.
* expect(...).toBeInTheDocument() checks that the text is there.
* screen.queryByText(...) checks if text is NOT there.


***

### Random notes

running vitest on just one file:
npx vitest app/components/ServiceOrderContactDetailsComponent.test.tsx 
obviously change to the file you want to test.


Query by and get by have the same functions but queryBy can return null if it cant find, getby will return a failed test if testobject is not present.


With get by Role you can target sepcific elemments.
expect(screen.getByRole("heading", {name: /Kontaktsätt/i} )).toBeInTheDocument();
it doesnt matter if it's a h1 h2 h3 all will be caught with "heading". 
 




