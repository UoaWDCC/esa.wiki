![wdcc schedule](https://i.imgur.com/m9pxVoO.png)

# Project Goals and Plan to Milestone 1 (Week 12 - Semester 2 Payment Deadline)

## Overall Goal for Milestone 1

Deliver a functional Minimum Viable Product (MVP) with fully integrated payment processing by Week 12 (Semester 2), focusing on streamlined member signup and payment processing.

## Prioritized Features (MVP Focus)

* **Member Signup:**
    * Automated member registration form.
    * QR code integration for easy access to the signup form.
* **Payments:**
    * Integration of at least one online payment system (Stripe is recommended, but consider handling manual bank transfers).
    * Automated payment confirmation for online payments.
    * Functionality to handle cash payments (manual entry by admin).
* **Member Management (Basic):**
    * Database to store member information.
    * Admin panel with the ability to:
        * View member list.
        * Verify online payments.
        * Manually mark bank transfer and cash payments as received.

## Goals and Plan by Week

**Weeks 1-3: Project Setup and Developer Onboarding**

* **Goals:**
    * Set up the development environment (Next.js, TypeScript, Tailwind CSS).
    * Establish project structure and version control (Git).
    * Developer onboarding: Provide resources and training for new developers to learn React, TypeScript, Tailwind, and Next.js.
    * Design the database schema for member information.
    * Design the basic UI/UX for the member signup form.
    * Choose and configure a payment gateway (Stripe).
* **Tasks:**
    * Initialize Next.js project with TypeScript and Tailwind.
    * Create Git repository and set up branching strategy.
    * Provide learning materials and tutorials for new developers.
    * Design database tables for members, payments, etc.
    * Create a basic wireframe or mockup of the signup form.
    * Set up a Stripe account (or chosen payment provider) and obtain API keys.

**Weeks 4-6: Member Signup Implementation**

* **Goals:**
    * Develop the member signup form (frontend).
    * Implement the backend logic for user registration and data storage.
    * Integrate QR code generation for the signup form.
* **Tasks:**
    * Code the signup form using Next.js, TypeScript, and Tailwind.
    * Develop API routes for handling form submissions and storing data in the database.
    * Implement QR code generation and link it to the signup form URL.
    * Test the signup form functionality thoroughly.

**Weeks 7-9: Payment Integration (Online and Manual)**

* **Goals:**
    * Integrate the Stripe payment gateway with the signup process.
    * Develop the functionality to handle bank transfer payments.
    * Implement the functionality to handle cash payments.
* **Tasks:**
    * Integrate Stripe with the signup form.
    * Develop API routes for handling online payments and updating member status.
    * Create a form for admins to manually enter bank transfer payment details.
    * Create a form for admins to manually enter cash payment details.
    * Test all payment methods thoroughly.

**Weeks 10-12: Admin Panel and Final Payment Integration**

* **Goals:**
    * Develop the basic admin panel for member management.
    * Implement payment verification and handling (online, bank transfer, and cash).
    * Test the entire signup and payment flow.
    * Finalize all payment processing functionality for Semester 2.
* **Tasks:**
    * Create the admin panel UI with member listing and payment verification features.
    * Implement logic for verifying online payments automatically.
    * Implement logic for admins to manually verify bank transfers and cash payments.
    * Conduct comprehensive testing of the entire member signup and payment process.
    * Ensure all payment features are functioning correctly by Week 12.

**Week 12: Milestone 1 Delivery (Payment Deadline)**

* **Goals:**
    * Finalize the MVP features.
    * Perform final testing and bug fixes.
    * Prepare a demonstration of the MVP for the client.
    * Document the implemented features.
* **Tasks:**
    * Address any remaining bugs or issues.
    * Ensure the application meets the defined requirements for Milestone 1.
    * Prepare a presentation or demo to showcase the working MVP.
    * Document the features and functionalities completed for Milestone 1.

## Key Considerations

* **Developer Onboarding:** Allocate sufficient time for new developers to learn the required technologies.
* **Payment Deadline:** Prioritize payment integration to ensure completion by Week 12.
* **Communication:** Maintain regular communication within the team and with project leads.
* **Prioritization:** Focus on the MVP features first.
* **Testing:** Implement thorough testing throughout the development process.
* **Client Feedback:** Be prepared to incorporate client feedback and make adjustments as needed.