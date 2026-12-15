
# CareLine – Feature Prioritization

## 1. Purpose

This document organizes the proposed CareLine features according to their importance for Phase 1.

The prioritization is based on the Niramaya Diagnostics BRD, documented operational problems, business rules, and the stated Phase 1 scope.

The priorities below are proposed for planning and should be reviewed with the client.

---

## 2. Priority Definitions

| Priority | Meaning |
|---|---|
| Must Have | Essential for supporting the core Phase 1 workflow. |
| Should Have | Important for improving usability and operational coordination. |
| Could Have | Useful enhancement that can be considered if time and resources permit. |
| Out of Scope | Explicitly excluded from the current Phase 1 scope. |

---

## 3. Customer Features

| Feature | Description | Priority |
|---|---|---|
| Appointment Booking | Allow customers to request a home collection or centre appointment. | Must Have |
| Patient Details | Capture the necessary patient and contact information. | Must Have |
| Test Information | Record requested tests or prescription details. | Must Have |
| Address Details | Capture home collection address and landmarks. | Must Have |
| Collection Time Window | Select or confirm an available one-hour collection window. | Must Have |
| Booking Confirmation | Provide confirmation of the recorded appointment. | Must Have |
| Preparation Instructions | Communicate fasting and other applicable preparation instructions. | Must Have |
| Appointment Details | Allow customers or staff to view appointment information. | Should Have |
| Reschedule Appointment | Support changing an existing appointment. | Should Have |
| Cancel Appointment | Support cancellation of an existing appointment. | Should Have |

---

## 4. Coordinator Features

| Feature | Description | Priority |
|---|---|---|
| New Booking Entry | Record bookings received through phone or WhatsApp. | Must Have |
| Customer and Patient Details | Maintain booking-related information. | Must Have |
| Test and Price Confirmation | Record the requested tests and confirmed prices. | Must Have |
| Address Verification | Capture complete addresses and landmarks. | Must Have |
| Appointment Scheduling | Manage available home collection windows. | Must Have |
| Daily Appointment List | View bookings scheduled for the day. | Must Have |
| Appointment Status | Track appointment progress. | Must Have |
| Rescheduling | Update an existing appointment's collection window. | Should Have |
| Cancellation | Update cancelled appointment records. | Should Have |
| Failed Visit Recording | Record failed visits and their reasons. | Must Have |

---

## 5. Phlebotomist Features

| Feature | Description | Priority |
|---|---|---|
| Assigned Visits | View assigned home collection appointments. | Must Have |
| Customer Details | Access patient and contact information required for the visit. | Must Have |
| Address and Landmark | View the collection address and landmark. | Must Have |
| Collection Window | View the scheduled collection window. | Must Have |
| Visit Status Update | Update the visit status. | Must Have |
| Failed Visit Reason | Record why a visit could not be completed. | Must Have |
| Route Optimization | Automatically optimize travel routes. | Out of Scope |

---

## 6. Centre Front Desk Features

| Feature | Description | Priority |
|---|---|---|
| Appointment Lookup | Find an existing appointment. | Must Have |
| Customer Registration | Register walk-in customers. | Must Have |
| Patient Details | Record relevant patient information. | Must Have |
| Appointment Verification | Verify booked customers. | Should Have |
| Queue Management | Support visibility of customers waiting at the centre. | Should Have |

The exact queue-priority rules require confirmation from the client.

---

## 7. Business Rules That Must Be Supported

| Business Rule | Requirement |
|---|---|
| Home Collection Hours | 6:00 AM–11:00 AM and 4:00 PM–6:00 PM. |
| Centre Hours | 7:00 AM–8:00 PM. |
| Appointment Window | One-hour collection window. |
| Fasting Duration | 8–12 hours, with water allowed. |
| Maximum Fasting Duration | Fasting beyond 14 hours is not acceptable. |
| Children Under 5 | Not eligible for home collection. |
| Failed Visit Procedure | Wait 5 minutes and call the customer twice. |
| Visit Charge Waiver | Home collection visit charge is waived for bookings above ₹800. |

---

## 8. Out-of-Scope Features

The following features are explicitly excluded from Phase 1:

| Feature | Scope |
|---|---|
| Diagnostic Report Generation and Delivery | Release 2.0 / outside Phase 1 |
| Payment Processing | Outside Phase 1 |
| Route Planning and Optimization | Release 2.0 |
| Visual Design and Branding | Release 2.0 |

---

## 9. Open Questions

The following points require client clarification before finalizing feature requirements:

1. What is the cancellation and rescheduling cutoff?
2. What precision should be used for expected arrival times?
3. How should customers specify tests when booking digitally?
4. What priority should fasting customers receive at the centre?
5. Are failed visits chargeable in any situation?
6. What should the REACHED status mean when a phlebotomist arrives before the collection window?
7. What permissions should be provided to each staff role?

---

## 10. Conclusion

The Phase 1 priority should be to support reliable appointment booking, accurate customer and address information, preparation instructions, daily coordination, and visit-status tracking.

Features explicitly excluded from Phase 1 should not be included in the initial implementation without approval from the client.

This prioritization is a proposed planning document based on the BRD and must be validated before development.
