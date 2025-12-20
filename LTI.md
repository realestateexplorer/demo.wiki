Create a reactive form and save data in API with proper validation
***
Here is a complete, step-by-step guide to creating an Angular Reactive Form with validation and API integration.

I will use the modern **Standalone Component** approach (standard in Angular 14+), but this works with NgModule-based apps as well.

### Prerequisites

Ensure you have your API endpoint ready. For this example, I will assume the endpoint is `https://api.example.com/users`.

---

### Step 1: Create the API Service
First, we need a service to handle the HTTP communication. This keeps the logic separate from the UI.

`user.service.ts`
```typescript
import { Injectable, inject } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

// Define an interface for type safety
export interface UserData {
  username: string;
  email: string;
  age: number;
}

@Injectable({
  providedIn: 'root'
})
export class UserService {
  private http = inject(HttpClient); // Modern injection style
  private apiUrl = 'https://api.example.com/users';

  createUser(userData: UserData): Observable<any> {
    return this.http.post(this.apiUrl, userData);
  }
}
```

---

### Step 2: Create the Component Logic (TS)
Here we build the form using `FormBuilder`, define validators, and handle the submission.

`user-form.component.ts`
```typescript
import { Component, inject } from '@angular/core';
import { CommonModule } from '@angular/common';
import { 
  ReactiveFormsModule, 
  FormBuilder, 
  FormGroup, 
  Validators 
} from '@angular/forms';
import { UserService, UserData } from './user.service';

@Component({
  selector: 'app-user-form',
  standalone: true,
  imports: [CommonModule, ReactiveFormsModule], // Import ReactiveFormsModule here
  templateUrl: './user-form.component.html',
  styleUrls: ['./user-form.component.css']
})
export class UserFormComponent {
  // Dependencies
  private fb = inject(FormBuilder);
  private userService = inject(UserService);

  // Form Definition
  userForm: FormGroup = this.fb.group({
    username: ['', [Validators.required, Validators.minLength(3)]],
    email: ['', [Validators.required, Validators.email]],
    age: ['', [Validators.required, Validators.min(18), Validators.max(99)]]
  });

  isSubmitting = false;
  submitMessage = '';
  errorMessage = '';

  // Helper to access form controls easily in HTML
  get f() {
    return this.userForm.controls;
  }

  onSubmit(): void {
    // 1. Stop if form is invalid
    if (this.userForm.invalid) {
      this.userForm.markAllAsTouched(); // Triggers error messages in UI
      return;
    }

    // 2. Prepare for submission
    this.isSubmitting = true;
    this.submitMessage = '';
    this.errorMessage = '';

    const formData: UserData = this.userForm.value;

    // 3. Call API
    this.userService.createUser(formData).subscribe({
      next: (response) => {
        console.log('Success:', response);
        this.submitMessage = 'User saved successfully!';
        this.userForm.reset(); // Clear the form
        this.isSubmitting = false;
      },
      error: (error) => {
        console.error('Error:', error);
        this.errorMessage = 'Failed to save user. Please try again.';
        this.isSubmitting = false;
      }
    });
  }
}
```

---

### Step 3: Create the Template (HTML)
This template includes specific error messages that only appear when the user has interacted with the field (`touched`) or tried to submit.

`user-form.component.html`
```html
<div class="form-container">
  <h2>Create User</h2>

  <form [formGroup]="userForm" (ngSubmit)="onSubmit()">
    
    <!-- Username Field -->
    <div class="form-group">
      <label for="username">Username</label>
      <input 
        id="username" 
        type="text" 
        formControlName="username" 
        [class.is-invalid]="f['username'].invalid && (f['username'].dirty || f['username'].touched)"
      >
      <!-- Validation Errors -->
      <div *ngIf="f['username'].invalid && (f['username'].dirty || f['username'].touched)" class="error-msg">
        <div *ngIf="f['username'].errors?.['required']">Username is required.</div>
        <div *ngIf="f['username'].errors?.['minlength']">Username must be at least 3 characters.</div>
      </div>
    </div>

    <!-- Email Field -->
    <div class="form-group">
      <label for="email">Email</label>
      <input 
        id="email" 
        type="email" 
        formControlName="email"
        [class.is-invalid]="f['email'].invalid && (f['email'].dirty || f['email'].touched)"
      >
      <div *ngIf="f['email'].invalid && (f['email'].dirty || f['email'].touched)" class="error-msg">
        <div *ngIf="f['email'].errors?.['required']">Email is required.</div>
        <div *ngIf="f['email'].errors?.['email']">Please enter a valid email address.</div>
      </div>
    </div>

    <!-- Age Field -->
    <div class="form-group">
      <label for="age">Age</label>
      <input 
        id="age" 
        type="number" 
        formControlName="age"
        [class.is-invalid]="f['age'].invalid && (f['age'].dirty || f['age'].touched)"
      >
      <div *ngIf="f['age'].invalid && (f['age'].dirty || f['age'].touched)" class="error-msg">
        <div *ngIf="f['age'].errors?.['required']">Age is required.</div>
        <div *ngIf="f['age'].errors?.['min']">You must be at least 18.</div>
        <div *ngIf="f['age'].errors?.['max']">Age cannot exceed 99.</div>
      </div>
    </div>

    <!-- API Feedback Messages -->
    <p *ngIf="submitMessage" class="success-msg">{{ submitMessage }}</p>
    <p *ngIf="errorMessage" class="error-msg">{{ errorMessage }}</p>

    <!-- Submit Button -->
    <button type="submit" [disabled]="userForm.invalid || isSubmitting">
      {{ isSubmitting ? 'Saving...' : 'Submit' }}
    </button>
  </form>
</div>
```

---

### Step 4: Add Basic Styling (CSS)
Add visual cues for validation states.

`user-form.component.css`
```css
.form-container {
  max-width: 400px;
  margin: 2rem auto;
  padding: 20px;
  border: 1px solid #ddd;
  border-radius: 8px;
}

.form-group {
  margin-bottom: 15px;
}

label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-sizing: border-box; /* Ensures padding doesn't widen element */
}

/* Validation Styling */
input.is-invalid {
  border-color: #dc3545;
  background-color: #fff8f8;
}

.error-msg {
  color: #dc3545;
  font-size: 0.875em;
  margin-top: 5px;
}

.success-msg {
  color: #28a745;
  font-weight: bold;
}

button {
  width: 100%;
  padding: 10px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
```

---

### Step 5: Configure Application (App Config)
Since we are using `HttpClient`, we must provide it in our application configuration.

If you are using **Standalone Components (Angular 15+)**:
`app.config.ts`
```typescript
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient } from '@angular/common/http';

export const appConfig: ApplicationConfig = {
  providers: [
    provideHttpClient() 
  ]
};
```

*(If you are using the older `app.module.ts`, import `HttpClientModule` and `ReactiveFormsModule` in your `@NgModule` imports array).*

### Key Features of this Implementation:

1.  **FormGroup & FormBuilder:** Groups the controls together for easier management.
2.  **Validators:**
    *   `required`: Field cannot be empty.
    *   `email`: Enforces email pattern.
    *   `min`/`max` / `minLength`: Enforces logic constraints.
3.  **Visual Feedback:** The `.is-invalid` class is added dynamically only if the user has touched the field AND it is invalid.
4.  **API Handling:**
    *   The button disables while `isSubmitting` is true to prevent double-clicks.
    *   It uses `subscribe({ next, error })` to handle success and failure gracefully.
    *   `markAllAsTouched()` ensures that if a user clicks Submit without typing anything, all validation errors light up immediately.
***
What is Auth-guard in Angular
***
An **Auth Guard** in Angular is a route protection mechanism. It acts like a security guard or a "bouncer" for your application's routes.

Before the Angular Router allows a user to navigate to a specific page (URL), the Guard runs a logic check. If the check passes, the user sees the page. If it fails, the user is usually blocked or redirected (e.g., to the Login page).

### The Real-World Analogy
Think of an Auth Guard like a **ticket checker at a cinema**:
1.  You try to enter the theater (Navigate to a URL).
2.  The checker asks for your ticket (The Guard runs logic).
3.  **If you have a ticket:** You go in (Route activates).
4.  **If you don't:** You are sent back to the box office (Redirected to Login).

---

### How to Implement (Modern Approach: Angular 15+)

In modern Angular, we use **Functional Guards** (`CanActivateFn`). They are simpler and don't require creating a full Class file.

Here is a complete example:

#### 1. Create the Auth Logic (Service)
First, you need a service that knows if the user is actually logged in.

`auth.service.ts`
```typescript
import { Injectable } from '@angular/core';

@Injectable({ providedIn: 'root' })
export class AuthService {
  isLoggedIn(): boolean {
    // In a real app, check your LocalStorage or a token
    const token = localStorage.getItem('userToken');
    return !!token; // Returns true if token exists, false if not
  }
}
```

#### 2. Create the Guard
This is a simple constant function that injects dependencies and checks the logic.

`auth.guard.ts`
```typescript
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { AuthService } from './auth.service';

export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  const router = inject(Router);

  if (authService.isLoggedIn()) {
    return true; // Allow navigation
  } else {
    // Redirect to login page
    router.navigate(['/login']);
    return false; // Block navigation
  }
};
```

#### 3. Apply the Guard to Routes
Open your routing configuration and add the guard to the `canActivate` array for the routes you want to protect.

`app.routes.ts`
```typescript
import { Routes } from '@angular/router';
import { DashboardComponent } from './dashboard/dashboard.component';
import { LoginComponent } from './login/login.component';
import { authGuard } from './auth.guard'; // Import the guard

export const routes: Routes = [
  { 
    path: 'login', 
    component: LoginComponent 
  },
  { 
    path: 'dashboard', 
    component: DashboardComponent,
    canActivate: [authGuard] // <--- The Guard is applied here
  }
];
```

### What happens now?
1.  If a user goes to `/dashboard` and `localStorage` has a token, the guard returns `true`, and the page loads.
2.  If the user goes to `/dashboard` without a token, the guard returns `false`, and the router immediately forces them to `/login`.

### Return Types
An Auth Guard can return three things:
1.  **`boolean`**: `true` allows entry, `false` blocks it.
2.  **`UrlTree`**: This instructs the router to immediately redirect to a new path (cleaner than manually calling `router.navigate`).
3.  **`Observable<boolean | UrlTree>`** or **`Promise<boolean | UrlTree>`**: Used if you need to call an API (asynchronous check) to verify the user before letting them in.

### Other Types of Guards
While `CanActivate` (Auth Guard) is the most common, Angular provides others:
*   **`CanActivateChild`**: Checks if you can enter *child* routes.
*   **`CanDeactivate`**: Checks if you can *leave* a page (e.g., "You have unsaved changes. Are you sure you want to leave?").
*   **`CanMatch`**: Decides if a route definition should even be loaded (often used for Lazy Loading).
***
