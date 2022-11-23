Welcome to the star-chart wiki!

# Useful Links for the Group

- Wireframing [can be found here](https://docs.google.com/presentation/d/1bLEjrnk7u24sLPr2FCztMLFLFJgVdr7CPnHXzKrftt4/edit#slide=id.p)

# User Story

This application has two "views":
- That of the appointment organizer or scheduler
- That of the appointment attendee or patient/client

The Appointment organizer is the primary view on which we wish to focus. If time permits, we can add the Patient views.

### Appointment Organizer Views

* As an appointment organizer, when I go to schedule an appointment I would like to have the following options
  * date of the appointment
  * appointment time and duration
  * appointment recurrence (hourly, daily, weekly, monthly)
  * appointment quota
* As an appointment organizer, when I log in and click on the Organizer's homepage I see the following:
  * My account info (username and icon?)
  * An option to schedule a new appointment
  * A calendar view of all my scheduled appointments, by month
* As an appointment organizer, when I display an already scheduled appointment or appointment series, I can see the following:
  * Patients (clients?) that have registered for the appointment
  * The number of slots remaining in the appointment quota
  * description of the appointment

### Patient or Client Views

* As a patient, when I log into the application homepage I can see the following:
  * My user profile info (username and icon?)
  * A calendar view of the available appointments
  * appointments to which I have already registered
* As a patient, when I display an already scheduled appointment or appointment series to which I have registered, I can see the following:
  * appointment details - time, organizer, description
  * The ability to reschedule/cancel/confirm the appointment (PUT/DELETE/PUT routes???)

# Models

`Organizer`
- TODO

`Appointment`
- TODO

`Patient`
- TODO


# Routes

`Organizer/Admin`
- Create a new organizer (when they sign up)
- add an appointment to an organizer's list of appointments
- Reschedule/Remove an appointment from an organizer's list of appointments
- Create a new patient
-Add/Remove user from list of appointment

`Patient/User`
- Update the patient's information (Personal info: phone, address, ...)
- Select/cancel/Reschedule an `Appointment` from the `Patient`'s list of appointments

`Appointment/Meeting`
- Create a new appointment
- Add or remove a `Patient` to/from the appointment
- Update the appointment (time? location? description?)
- Delete the appointment (also remove the appointment from the `Patient`'s and `Organizer`'s list of appointments)
- Update the Organizer associated with the appointment