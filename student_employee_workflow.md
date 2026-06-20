# Student and Employee User Workflow

Below is the workflow diagram mapping the registration, ID verification, ride booking, tracking, payment, and support cycle for Students and Employees.

```mermaid
graph TD
    %% Onboarding Stage
    subgraph 1. Onboarding & Verification
        A[Register User Account] --> B[OTP Verification via SMS/Email]
        B --> C[Configure Profile: University/Work, Parent Contact, City]
        C --> D[Upload Student ID, Emirates ID or Passport Documents]
        D --> E{Admin Review}
        E -- Rejected --> C
        E -- Approved --> F[Active Passenger Account]
    end

    %% Booking Stage
    subgraph 2. Booking Rides
        F --> G[commute Type Selection]
        
        %% Commute Booking Path
        G --> H1[Recurring Commute: Create Offer]
        H1 --> H2[Set Dates, Weekdays, Base Price & is_shared setting]
        H2 --> H3[Set coordinates for Pickup & Dropoff]
        H3 --> H4{Driver Pref Selected?}
        H4 -- Yes --> H4_D[Auto-Creates Driver Bid]
        H4 -- No --> H4_M[Posted on Open Driver Bidding Market]
        H4_M --> H4_B[Receive Bids from Drivers]
        H4_D --> H5[Accept Bid & Auto-Generate Daily Schedules]
        H4_B --> H5
        
        %% Instant Booking Path
        G --> I1[Instant Ride: Search Nearby Drivers]
        I1 --> I2[View Distance & Estimated Fare]
        I2 --> I3[Send Ride Request to Nearby Active GPS Drivers]
        I3 --> I4[Driver Accepts Request & Generates Schedule]
    end

    %% Payment Stage
    subgraph 3. Payment Processing
        H5 --> J{Payment Mode}
        I4 --> J
        J -- Stripe Checkout --> J1[Pay Online via Stripe Session]
        J1 --> J1_C[Credit Driver Wallet & Platform Commission to Admin]
        J -- Cash Payment --> J2[Pay Driver Cash Directly at Ride]
        J2 --> J2_C[Driver Confirms Cash & Wallet is Charged Commission]
    end

    %% Travel Stage
    subgraph 4. Ride Execution & Tracking
        J1_C --> K1[Travel Phase]
        J2_C --> K1
        
        K1 --> K2[Receive Notification: pickup_started]
        K2 --> K3[Track Driver GPS Live via Reverb WebSockets]
        K3 --> K4[Arrive at Dropoff & Mark Trip Completed]
    end

    %% Review Stage
    subgraph 5. Post-Ride & Support
        K4 --> L1[Submit Rating 1-5 Stars & Comment]
        K4 --> L2[Submit Report against Driver if safety/abuse issue]
        K4 --> L3[Real-time In-App Chat with Driver or Support]
    end
```
