I’ll go with the health aspect as it is something I have already thought about a few years back while attending an innovation program and from experiences I have travelling around the provinces.






People suffer to get health care in Sierra Leone especially in the rural areas as the health centres are too far away, it is choked and full nearly every day and there are limited doctors to attend to all patients since many doctors prefer working in larger cities or big hospitals for better gains.
And how can I forget about the cost of treatment.

So my solution to this back then and now is building a health platform and web site that connects people to basic healthcare support without needing to travel immediately for most diseases in Sierra Leone.



The name will be Purpose Solution SLThe core functions of the app will be





- A Symptom Checker (it questions you about your basic symptoms)

Then it analyzes your answers

Then gives the most likely symptom inference

Suggests a drug or treatment for immediate treatment- Links local doctor to the masses
Can chat with health specialists for advice and further directions

- A gps tracker (Although not all can use it)
It can still provide location to the nearest hospital and faster shorter directions and decisions

- A medication Guidance
After the Symptom check and drugs and treatment it’ll show the use of the drug and warnings of what to do and not to do

- SMS
For users without Smartphones that still provides System checker and medical guidance




Tech Stack for this project 




Frontend
React Native → Works well on Android (most used locally)
→ One app for many devices
Backend
Node.js + Express → Handles requests (symptom input, chat, data)
→ Fast and scalable
Database
PostgreSQL → Stores:
Users
Symptoms
Chat history
Real-Time Communication
Socket.IO → Enables live chat between users and health workers
SMS Integration
Africa’s Talking / Twilio → Enables SMS-based interaction
AI / Logic Layer
Simple rule-based system (not heavy AI) → Example:
Fever + headache + body pain → malaria warning
→ Keeps it cheap and reliable
Hosting
Vercel (frontend)
Render / Railway (backend)# herbert-idea