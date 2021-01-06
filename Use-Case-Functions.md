###  Title: For Login:

**Actor: Patient** 

**Scenario:**
1. \Actor has to open the homepage.
2. In order to login to the webpage the actor has to have an account of patient.
3. If everything is okay, the patient will click the login button to log in to the portal.
4. Actor clicks the patient login portal and gives his/hers credentials.


**Exception:**

1. The actor will be redirected to the landing page with the message "email or password invalid".

**Precondition:**
1. Actor must have an account of patient of the portal.
2. Actor must give proper credentials(login email and password) in order to log in.

**Postcondition:**
1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.
2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid".
3. Exception: redirect to server error page with error code.

**Actor: Doctor**

**Scenario:**
1. Actor has to open the homepage.
2. In order to login to the webpage the actor has to have an account of  a doctor.
3. If everything is okay, the actor will click the login button to log in to the portal.
4. actor clicks the doctor login portal and gives his/hers credentials.

**Exception:**

1. The actor will be redirected to the landing page with the message "email or password invalid".

**Precondition:**
1. Actor must have an account of doctor of the portal.
2. Actor must give proper credentials(login email and password) in order to log in.

**Postcondition:**
1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.
2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid".
3. Exception: redirect to server error page with error code.


**Actor: Admin**

**Scenario:**
1. Actor has to open the homepage.
2. In order to login to the webpage the actor has to have an account of an admin.
3. If everything is okay, the actor will click the login button to log in to the portal.
4. Actor clicks the admin login portal and gives his/hers credentials.

**Exception:**

1. The actor will be redirected to the landing page with the message "email or password invalid".

**Precondition:**
1. Actor must have an account of admin of the portal.
2. Actor must give proper credentials(login email and password) in order to log in.

**Postcondition:**
1. Successful: The actor will start a login session and will be able to see all the contents of the portal and use the service.
2. Unsuccessful: The actor will be redirected to the landing page with a message "email or password invalid".
3. Exception: redirect to server error page with error code.





###  Title: For making Appointments:

Actor: Patient

**Scenario:**
1. Actor has to log into the portal.
2. Actor goes to make appointment page.
3. Actor creates a new appointment with a doctor.
4. Actor fills the necessary fields(appointment time, doctor and others).
5. Actor presses make appointment button.


**Exception:**

1. The appointment will not be set showing error message.

**Precondition:**
1. Actor must have an account of a patient.
2. Actor must give valid information to make appointment form.
3. Actor must give valid time for doctors availability.

**Postcondition:**
1. Successful: The actor will setup an online meeting appointment with the desired doctor on said time.
2. Unsuccessful: The appointment will not be set because of invalid information or doctors unavailability in desired time.


###   Title: For getting E-prescription:

**Actor: Patient**


**Scenario:**
1. Actor logs in to the system
2. Actor does a online meeting with the doctor. 
3. Based on the meeting advising doctor provides a E-prescription.
4. Actor goes to the Prescriptions page and clicks on the E-prescription document.


**Exception:**

1. Actor Does not have any E-prescription.

**Precondition:**
1. Actor must have an account of patient.
2. Actor must make appointment and have a meeting from doctor.
3. Doctor must provide an E-prescription.

**Postcondition:**
1. Successful: The actor will be able to see the E-prescription document provided by doctor.
2. Unsuccessful: The actor will be redirected to the E-prescription page with a message "No prescription available".
3. Exception: redirect to server error page with error code.


**Actor: Doctor**

**Scenario:**
1. Doctor logs in to the system
2. patient does a online meeting with the doctor. 
3. Based on the meeting advising doctor provides a E-prescription.



**Exception:**

1. Actor will see server error page with error coden.

**Precondition:**
1. Actor must have an account of patient.
2. Actor must make appointment and have a meeting from doctor.
3. Doctor must provide an E-prescription.

**Postcondition:**
1. Successful: The actor will be able to see the E-prescription document provided by doctor.
2. Unsuccessful: The actor will be redirected to the E-prescription page with a message "No prescription available".
3. Exception: redirect to server error page with error code.




###  Title: For Lab reports and Medical Expenses:

Actor: User

**Scenario:**
1. User has to consult with his doctor for checking his/her health condition.
2. After consulting, the doctor would give him some suggestion or test if needed
3. In the lab reports section users can check the medicine list
4. If everything is okay, the user will click the medical expenses button to check his expenses.


**Exception:**

1. Sometimes, there will be no need for testing, then the doctor can directly give the patient the medicine list and can tell him to contact after some days.

**Precondition:**
1. User must take an appointment.
2. User must select the category of a doctor in terms of their need.

**Postcondition:**
1. Successful: The user can check everything the doctor has given to him.
2. Unsuccessful: The user can’t understand what the doctors meant.
3. Exception: Both stay on the same page if possible.

###  Title: Feedback

Actor: User

**Scenario:**
1. User will be able to see their profile page history
2. User can check their prescriptions from a list where prescriptions will appear by date, they were assigned to them.

**Exception:**

1. Sometimes a doctor can give wrong feed

**Precondition:**
1. User must have a device with an internet connection
2. User must take appointments.
3. User must need to follow the prescription.

**Postcondition:**
1. Successful: User faces no problem communicating with the doctor and followed the reports and give nice feedback to the doctor.
2. Unsuccessful: Due to the online e care system, Doctor didn’t give the user a proper solution.
3. Exception: Redirect the main page.

###  Title: History of the patients.

****Actor: Admin, Doctor****

**Scenario:**
1. User have to logged into the system.
2. User goes to see the patient’s history page.
3. User can see the history of the patient if that patient had any.
4. User can see patient’s history and personal information that are provided.

**Exception:**
1. Too many server requests are not controllable for the server.
2. Too much user at a same time can cause server traffic.
3. User Input error.

**Precondition:**
1. Doctors have a device with internet connectivity.
2. Doctors are registered.
3. Doctors are logged in.
4. Hospitals have the patient’s information.

**Postcondition:**
1. Successful: User can see patients’ information.
2. Unsuccessful: Due to server problem user can see an error message and system will ask for try again.
3. Exception: Stay in the same page if possible.

###  Title: Emergency Section

****Actor: Admin, Doctor, Patient****

**Scenario:**
1. User have to logged into the system.
2. User goes to see the emergency section highlighted in red color
3. User can see the history of the patient if that patient had any.
4. User can see patient’s history and personal information that are provided.

**Exception:**

1. Too much user at a same time can cause server traffic.
2. User Input error.

**Precondition:**
1. User have a device with internet connectivity.
2. User are registered.
3. Users are logged in.


**Postcondition:**
1. Successful: User can take appointment in emergency section.
2. Unsuccessful: Due to server problem user can see an error message and system will ask for try again.
3. Exception: Stay in the same page if possible.



###  Title: Online Medicine Order

****Actor: Admin, Patient****

**Scenario:**
1. User have to logged into the system.
2. User goes to see order medicine in the top most corner.
3. User can see the history of the patients.
4. User can see patient’s prescribed medicine names.

**Exception:**
1. If the user failed to submit the prescription he might not complete his order 
2. Too much user at a same time can cause server traffic.


**Precondition:**
1. User have a device with internet connectivity.
2. User are registered.
3. Users are logged in.


**Postcondition:**
1. Successful: User can order his desired medicines. He can get a free home delivery.
2. Unsuccessful: Due to server problem user can see an error message and system will ask for try again.
3. Exception: Stay in the same page if possible.