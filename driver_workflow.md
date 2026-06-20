# Driver Workflow

Below is the workflow diagram mapping the onboarding, ride acquisition, execution, and financial withdrawal cycles for Drivers.

```mermaid
graph TD
    %% Onboarding Stage
    subgraph 1. Onboarding & Registration
        A[Register Account] --> B[OTP Verification via SMS/Email]
        B --> C[Configure Profile: License, ID & Operating Details]
        C --> D[Add Vehicles & Plate Numbers]
        D --> E{Admin Review}
        E -- Rejected --> C
        E -- Approved --> F[Active Driver Account]
    end

    %% Ride Acquisition Stage
    subgraph 2. Acquiring Rides
        F --> G[Ride Channel Selection]
        
        %% Commute Bids
        G --> H1[Recurring Commute: Open Offers]
        H1 --> H2[Submit OfferBids with Proposed Fare]
        H2 --> H3{Accepted by Passenger?}
        H3 -- No --> H1
        H3 -- Yes --> H4{Overlap or Shared Route Conflict?}
        H4 -- Yes --> H4_E[Block Accept Transaction]
        H4 -- No --> H5[Bid Accepted & Daily Schedules Generated]
        
        %% Instant Rides
        G --> I1[Instant Ride: Update Location Broadcasts]
        I1 --> I2[Receive Local Ride Request Alert]
        I2 --> I3{Schedule Overlap within 30 min?}
        I3 -- Yes --> I3_NO[Request Expired/Blocked]
        I3 -- No --> I4[Accept Request & Generate Schedule]
    end

    %% Travel Execution Stage
    subgraph 3. Travel Execution & Tracking
        H5 --> J1[Travel Phase]
        I4 --> J1
        
        J1 --> J2[Update Coordinates every 30s to Redis/Reverb WebSockets]
        J2 --> J3[Initiate Pickup within ±20 min Window]
        J3 --> J4[Execute commute trip & Dropoff passenger]
        J4 --> J5[Mark Schedule Status = Completed]
    end

    %% Wallet Stage
    subgraph 4. Earnings Ledger
        J5 --> K{Commute Payment Mode}
        
        K -- Stripe Payment --> K1[Credit to Wallet withdrawable_balance]
        
        K -- Cash Payment --> K2[Collect Cash in Person]
        K2 --> K3[Confirm Cash Received in App]
        K3 --> K4[Deduct Commission from Wallet balance]
        K4 --> K5{Wallet Balance < -$100 Limit?}
        K5 -- Yes --> K5_NO[Auto-Deactivate Driver Account]
        K5 -- No --> K6[Account remains active]
    end

    %% Payouts Stage
    subgraph 5. Connected Payouts
        K1 --> L1[Complete Stripe Connect Onboarding]
        L1 --> L2[Submit Withdrawal Request via App]
        L2 --> L3[Admin Approval]
        L3 --> L4[Stripe Transfer to Linked Bank Account]
    end
```
