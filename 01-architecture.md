  TutorPro Platform: Architecture Design


    Table of Contents
 1. The architectural layers and steps  
 2. The components of the backend  
 3. Why each technology was chosen  



1. Architectural Layers and Steps


      1.1 The big picture: client, server, database

        Tier          Description                                   Responsibility  
      Client         Browser or phone (Next.js web app)            Shows screens and sends requests  
      Server         Our backend API (NestJS)                      Applies rules and checks permissions  
      Database       PostgreSQL                                    Stores users, tutors, bookings, messages  

        The client never talks to the database directly. Only the server can read stored data, so a curious user cannot grab another person's details from the browser.


      1.2 The five backend layers

      Requests travel through the layers in this order:

    Routes → Middleware → Controller → Service → Database 

          Layer             Job     
          Routes            Match the HTTP method and path to the right controller  
          Middleware        Check identity, role and input before any logic runs  
          Controller        Receive the request, call the service, send the reply  
          Service           Apply the business rules (for example, is the slot free?)  
          Database          Store and retrieve data inside transactions  

      1.3 One request, six steps


          Layer             Descriptions  
          Routes            The request is matched to the booking controller  
          Middleware        `validateBooking` checks tutor, date, time and the user's role  
          Controller        Receives the valid request and calls the booking service  
          Service           Checks the slot is free, then runs `INSERT INTO bookings` in a transaction  
          Database          PostgreSQL stores the row and creates its ID  
          Controller        Sends `201 Created` with the booking as JSON  

    Request body 


          What can stop the request 

          Where     Problem                             Response  
          Step 2    Missing tutor ID or invalid time   `400 Bad Request`, the database is never touched  
          Step 2    User not logged in or wrong role   `401` or `403`  
          Step 4    Slot already taken                 `409 Conflict`  

          Why the controller appears twice:  it receives the request at step 3 and sends the reply at step 6. Layers are structure; steps are what happens in time. Posting a booking is one request with six steps across five layers.

      1.4 System shape: modular monolith

      Decision:  modular monolith (ADR-001). A team of two with changing requirements should not run many services, but clear modules let a part (such as messaging) become its own service later.

      1.5 Context and container view

    Level 1: Context.  The platform sits in the centre. Around it:

      Actor or system                 Relationship  
      Student                         Searches, books and pays  
      Tutor                           Sets availability and teaches  
      Administrator                   Reviews reported users  
      Paystack                        Takes payments  
      Video provider                  Hosts the call  
      Email service                   Sends notifications  

    Level 2: Containers. 

      Container             Technology                    Notes      
      Client app            Next.js                       Talks to the API over HTTPS + JSON, and WebSocket for chat  
      API server            NestJS (modular monolith)     Holds all backend modules  
      Database              PostgreSQL                    Only the API server may connect  
      File storage          Cloud object storage          Avatars and documents  
      External services     Paystack, video, email        Called from the server only, so keys never reach the browser  



 2. Components of the Backend

Each component has one job. Together they support the full journey: sign up → find a tutor → book → chat → video session → review.

  2.1 Component overview

  Component                   Responsibility                                                            Key data                                    Example endpoints      
   Authentication             Register, log in, issue tokens, enforce roles (student, tutor, admin)    `users`                               `POST /auth/register`, `POST /auth/login`  
   Profiles and Search        Tutor subjects, rates and bio; student goals; filter and sort tutors     `tutor_profiles`, `subjects`,`tutor_subjects`   `GET /tutors`, `PUT /tutors/me`  
   Booking and Availability   Tutor slots, conflict checks, status lifecycle                           `availability`, `bookings`   `POST /bookings`, `PATCH /bookings/:id`  
   Messaging                  Real-time chat with saved history                                        `messages`                                   WebSocket gateway, `GET /messages/:bookingId`  
   Sessions and Payments      Create a video room per confirmed booking; Paystack test-mode payment    `payments`                                   `POST /payments/initialize`, `POST /payments/webhook`  
   Reviews and Notifications  Ratings after completed sessions; emails and in-app notices               `reviews`                                   `POST /reviews`, notification events  
   Shared concerns            Validation, error handling, logging for every component                   none                                        n/a  

  2.2 What each component does

    i. Authentication.  Answers "who are you, and what may you do?". Passwords are hashed, never stored in plain text. Tokens (JWT) are stateless, so the server stores no sessions. Roles separate what a student, tutor and admin can do.

    ii. Profiles and Search.  Tutors are the supply side. Their subjects, rates and bio are what students judge. Search filters by subject, price range, rating and availability.

    iii. Booking and Availability.  The commercial core. A tutor's time is the scarce resource, so conflict detection must be correct. A booking moves through a defined lifecycle:
    <!-- pending → confirmed → completed  (or  cancelled ) -->
    Other components react to these states: payment triggers on confirmation, reviews unlock on completion.
    iv. Messaging.  Lets students and tutors clarify scope and logistics. History is saved, so a conversation stayts after page reloads and reconnections.
    v. Sessions and Payments.  On confirmation, the server creates a unique video room and shares the link with only the two participants. Payment uses Paystack in test mode: the server initialises the transaction, the student pays, and a webhook plus a server-side verify call mark the payment as paid.
    vi. Reviews and Notifications.  Only a student with a completed booking may leave a review, which protects rating integrity. Notifications keep users informed of booking changes.
    vii. Shared concerns.  Validation, error handling and logging are used by every component, so rules are written once.

  2.3 How the components work together

  Event                                       Components involved  
  Student signs up                            Authentication  
  Student searches for Maths tutors           Authentication → Profiles and Search  
  Students books mathched tutor               Authentication → Booking and Availability  
  Student pays                                Booking → Sessions and Payments (Paystack)  
  Booking confirmed                           Booking → Sessions (video room) → Notifications (email)  
  They message before the session             Authentication → Messaging  
  Session ends, student rates it              Booking (completed) → Reviews  

  2.4 Core tables

  Table               Key columns  
  `users`             id, name, email, password_hash, role  
  `tutor_profiles`    user_id, bio, hourly_rate, rating_avg  
  `subjects`          id, name  
  `tutor_subjects`    tutor_id, subject_id  
  `availability`      id, tutor_id, start_time, end_time  
  `bookings`          id, student_id, tutor_id, start_time, end_time, status  
  `messages`          id, sender_id, recipient_id, body, sent_at  
  `reviews`           id, booking_id, rating, comment  
  `payments`          id, booking_id, amount, status, provider_ref  

  Students's booking is one row in `bookings`, with `student_id` pointing to students's row in `users` and `tutor_id` pointing to tutor. That link is exactly what a relational database does best.


  3.  Why These Technologies Were Chosen

  3.1 How we judge a technology

  Criterion                     Question   
  Fit to requirements           Can it meet what the platform must do?  
  Team skills                   Can we start now without a long learning curve?  
  Ecosystem                     Is it well documented and widely used?  
  Cost                          Are free tiers enough, and what happens when they end?  
  Scalability                   Will it cope with growth in tutors and bookings?  
  Security                      Does it protect passwords, payments and personal data?  
  Risk and lock-in              Can we swap it later if we have to?  

  3.2 Decision summary

  Concern           Choice                    Main reason   
  System shape      Modular monolith          Small team, changing requirements, can split later  
  Frontend          Next.js (TypeScript)      Fast UI, built-in routing, easy deployment  
  Backend           NestJS (TypeScript)       Module structure, role guards, WebSocket support  
  Database          PostgreSQL                Relational data and transactions  
  Real-time chat    Socket.io                 Reconnection and rooms handled for us  
  Video             Jitsi or Daily            Real-time video is too costly to build  
  Payments          Paystack (test mode)      Naira support and a safe demo flow  
  Hosting           Render and Vercel         Minutes to deploy, little upkeep  

  3.3 Each decision in detail

  - Language and framework: TypeScript with Next.js and NestJS

     TypeScript: Next.js and NestJS    Python: Django or FastAPI   Java: Spring Boot  
         
    Strength    One language for server and web; NestJS gives a built-in module structure   Readable; Django has many built-in features, even an admin   Strong structure for large teams  
    Trade-off   More concepts to learn than plain Express (modules, decorators)             Needs learning, and the stack splits into two languages   Heavy to set up for a small MVP  

    Why we chose it.  We build features instead of learning a new language. NestJS modules match our modular monolith, and it includes guards for roles and WebSocket support. We give up the Django admin and accept a steeper first week.

  Database: PostgreSQL

 Why PostgreSQL 
  - Our data is related: users, tutors, bookings, messages
  - Transactions stop two students booking the same slot
  - Constraints and joins keep data correct
  - Free, open source, widely documented

 What it costs us 
  - Someone must host and back it up
  - We write schema migrations
  - More set-up before the first booking
  - It stays behind the service layer so the rest of the code does not depend on it

 Why not a document database (such as MongoDB).  Flexible schemas are easy, but booking conflicts and cross-table queries are harder to enforce correctly.

 - Real-time chat: Socket.io
  WebSockets are the standard way to do instant two-way messaging. Socket.io adds automatic reconnection, fallback transports and rooms, which removes a class of bugs that appear on unreliable networks during live demos. Polling is simpler but wasteful and visibly laggy in a chat.

  - Vidoe: Jitsi or Daily
  Real-time video involves media servers, network traversal and device compatibility. Building it is a project in itself. An embedded provider gives a working call from one generated link. Jitsi is open source and free; Daily offers a polished API and a generous free tier.

 - Payments: Paystack (test mode)
  Paystack has a test mode with test keys, so the full checkout can be shown without moving real money. It supports Naira, cards and bank transfer, and suits a Nigerian project. For production, split payments and subaccounts can route the tutor's share automatically.

 - Hosting

    Managed platform        Virtual server   Serverless        
    Think of it as          Furnished apartment               Empty house                   Hotel room by the night  
    Who runs it             The provider                      You                           The provider  
    Setup effort            Minutes                           Hours                         Moderate  
    Watch out for           Free plans may sleep              Security patches are yours    Cold starts, time limits  
    Our platform            NestJS API and managed PostgreSQL Too much upkeep for two       Awkward for WebSocket chat  

 Why we chose a managed platform.  Our chat needs a long-lived WebSocket connection, which serverless handles badly. A virtual server costs time we do not have. A managed platform (Render for the API and database, Vercel for the frontend) deploys from GitHub in minutes.

 Path from laptop to live 

1. Push code to GitHub.
2. Connect Render, which builds and runs the NestJS API. Secrets sit in environment variables.
3. Add managed PostgreSQL, run migrations and turn on backups.
4. Deploy Next.js to Vercel, pointing at the live API over HTTPS.

  3.4 Trade-offs we accept

-  Limited scalability.  One deployment will not serve very large loads. Acceptable for a demo and fixable later by extracting modules.
-  Third-party dependence.  Video, payments and email rely on outside providers.
-  Free-tier limits.  Free hosting may sleep, so the app is opened before a demo.
-  Simulated payments.  The demo shows the flow, not real settlement or tutor payouts.
