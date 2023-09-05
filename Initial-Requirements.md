## Initial Requirements from the client
1. The app should be Web-based in a language of your choosing 
2. The manager should be able to visualise the staff workload immediately on the landing page 
3. The manager should be able to allocate jobs to staff for one week at a time 
4. The manager should be able to view up to three staff availability and any relevant information 
to make the job assignment easier on the job allocation page 
5. When  displaying  the  staff  availability,  the  workload  assigned,  staff’s  job  preference,  staff’s 
location at a particular date, and availabilities for the week should be shown 
6. On the manager’s landing page, the top three staff with the lowest workload should be shown, 
and highlight all staff over 40 hours of jobs allocated 
7. Staff should be able to view their weekly job assignments and overall workload for the month 
on their landing page 
8. Staff can add and edit their availabilities up to 5 weeks ahead of time. 
9. Staff can indicate their job preference for the week 
10. Staff can reject jobs assigned to them, but they will be warned to discuss the jobs with their 
manager before proceeding with the rejection 
11. The company’s IT administrators will oversee adding new staff and managers to the system

## Questions to clarify with clients
===Technical questions===
1. What are the key functionalities/features of this web application should be prioritised?
    * job allocation, availability indication, workload viewing (jobs assigned, num of hours worked for the week)
2. Operations flow
    * pilots check in --> flight prep --> fly to dst --> rest? prep for immediate flight? --> repeat?
3. Planning starts every thursday
    * plan from when to when? (eg. next week monday to sunday or ?)
4. Availabilities updated by wednesday
    * for those who did not update on time, what is their default status? (eg. indicate as available or unavailable)
    * lock updating of availability to prevent confusion when planning? (eg. lock from thurs - sunday or lock upcoming week's availability)
5. Make their assignments such that staff should not need to travel between routes and planes do not stay on the ground for more than three hours
    * clarify what does it mean that they should not need to travel between routes? (eg switch terminals? switch boarding gates? switch airports?)
        * * based on manpower constraints, there might be issues here tho
    * less than 3 hours of waiting time (parking time? what is it doing? does it include right after landing/arriving?)
6. Indication of being unable to fulfil assigned jobs
    * requires popup warning of having discussed this w their manager?
    * put in reasoning for rejecting?
7. The manager should be able to view up to three staff availability and any relevant information to make the job assignment easier on the job allocation page
    * up to 3 per week or per day? (clarify and confirm that it's the max)
    * which staff to prioritise and in what order? (in order of location then workload then ... etc?)
8. Is training considered a job assignment/slotted into job allocation? or will it be handled separately irrelevant from the web application
    * working hours are clocked
    * is training done as OJT on the plane?

===Visual questions===
1. Color themes?
2. Design inspirations you'd like us to refer to?
3. What style would you want the web application landing page to be in? (E.g dashboard, login page, etc)