# HangTime Contract

**Version:**
**Paiement Model:** free for now
**Predicted Stack:** Next.js, Stripe, Neon, PostgreSQL, Clerk

## Version History

| Version | Date | Modifications |
| ------- | ---- | ------------- |
|         |      |               |

## 1. Context & Vision

### 1.1 The problem

Folks training to improve their grip strength using a hanboard typically need to time their hang for measurable progress, typical stopwatch are impracticall due to the need to handle them with your hands (that are typically busy working out) and most apps out there don't really fill in the need for precise, clean, easy and customizable timer that most folks would want. What a proper hangboard timer app should have is the following:

- A timer that counts down for the hang time, beeps for the last 3 seconds, with a distinct sound for when hangtime is over
- A timer that counts rest time between hangs, beeps for the last 5 seconds, with a distinct sound for when its time to start hanging.
- The ability to define how many reps & sets need to be done, how much time we should hang for and how much time we should rest for.
- The ability to create hangtypes that define the edge used (20mm, 40mm, 10mm, ect...) and the grip type used (half-crimp, full-crimp, open-hand, 3 fingers open-hand, ect...) (ps. everythinh should have an option to add a custom entry in case we didnt think of it).
- The ability to create and save personalized hangboard workout.
- Can be used on a phone and a computer, however the phone is the main way most folks will interact with this app therefore phone compatibility is the highest priority.
- Ability to save and track workouts through time to see progress. (Either using accounts and a db, or using local storage).
- The ability to see progress stats on our different types of workouts.

Result: An easy to use and personalize hangboard workout timer.

### 1.2 Vision: Why, How, What

**Why:** Allow users to easily time their hangboard workout while providing a better experience then the alternatives (i.e a normal stopwatch, current apps, ect...)

**How:** Simple timer app for hanging with easily customizable timer. sound cues to make it easier to use the app without actively looking at it.

**What:** A web-app (mobile friendly): hang timer, rest timer, adjustable reps, adjustable sets. sound cues and visual cues.

### 1.3 Project Objectives

1. Allow users to set a hang time and rest time as well as reps and then go through the entire workout without having to touch the phone
2. Allow users to create customized workout with multiple sets and reps and save them

## 2. Analysis

### 2.1 SWOT analysis

#### Intern

**Strenghts:**

- Very clean and readable UI
- Visual and Audible Cues to inform when the rep starts and ends
- Quickly Make up a workout and execute it

**Weakness:**

- Not a complete workout app
- Apart from saving workouts features surrounding accounts aren't planned
- Deployement scale isn't planned to be very big for now
- Web-app is prefered because of the deployement cost for IOS devices specifically

#### Extern

**Opportunities:**

- Users like free and easy to use alternatives
- Mobile web-apps are still very fonctionnal and usable
- A low user base can allow us to tweak the app to better fit the needs of user

**Threaths:**

- Web-app can be very buggy on some phones
- Competitions have full blown mobile apps instead

### 2.2 Personas

#### Émile, 23 years old - Average Climber

**Profile:** Average climber, looking for a more conveniant tool to time his hangboard workouts

**Objective:** A simple timer that beeps to tell him to start his hang and beeps to tell him to stop his hang.

**Irritants:** The current app he uses has no sound cues and the other one that has a sound cue require a subscription that comes with way too many features that he simply doesnt need.

**Behaviour:** Uses his phone to time his hangs

**Who's paying?:** Preferably free but would be willing to pay up to 2$/month or 20$/year

**Model:** _Free_, or _Pro_ activated Year long

#### Isaac, 41 years old - OG Boulderer

**Profile:** OG Boulderer doesn't really like using phones and only really relies on stopwatches.

**Objective:** Keep it as simple as possible, but is open to learn a new tool if it beats a stopwatch

**Irritants:** The stopwatch needs to be reset manually after every set and often runs out of battery.

**Behaviour:** Always uses the stopwatch to train

**Who's paying?:** Not willing to pay at all it needs to be usable free or not used at all.

**Model:** _Free_

### 2.3 The 7 P

| P | HangTime |
| Product | All in one platform dedicated to hangboard training |
| Price | Basic features are free and you can save up to 5 workouts for free, any more requires a premium membership |
| Location | 100% online, Web-app; Possibility to make it a mobile app in the far future |
| Promotion | Word of mouth from the developer and maybe a reddit post |
| People | Single Dev, can provide support uppon bug ticket creation through the public repo |
| Process | a user creates a workout or executes one of the premade workouts and train, user can also save a workout |
| Physical Proof | Single dev who really wants this app for himself |

## 3. Paiment Model

HangTime uses a hybrid model, a user has the choice to either pay a 2$/month or 20$/year charge for **pro** or they can do a one time payment of 50$ for lifetime access

### 3.1 What is free and what is paid

|                             | Free Plan | Pro Plan                                         | Lifetime Access                                  |
| --------------------------- | --------- | ------------------------------------------------ | ------------------------------------------------ |
| Price                       | 0$        | 2$/month or 20$/year                             | 50$ one time payment                             |
| Trial                       | -         | 7 days for free, payment info required a sign-up | 7 days for free, payment info required a sign-up |
| Saved Workouts              | 5         | ∞                                                | ∞                                                |
| Promo Code, Student pricing | -         | No                                               | No                                               |
| Monthly receipts (TPS/TVQ)  | -         | Yes                                              | Yes                                              |

### 3.2 Price Justification for Pro Plan

- Hosting cost
- Very much so arbitrary for now, will be revised if a proper launch is planned

### 3.3 Taxes: calculation exeample

Price are showed **before taxes**. TPS (5%) & TVQ(9.975%) are calculation on the amount after promo codes and special pricing (none for now), **in cents**, then rounded per taxe (RM-09)

### 3.4 Paiment case

| Case | What the user sees | what the system does |
| Paiment Refused | Clear Message ("Card refused", "Insuffisant funds") and return to cart | Nothing |
| Pro Subscription / Lifetime Access | Plan choice, 7 day free trial, card saved w/ stripe | Subscription in **TRIAL** then **ACTIVE** at paiment |
| Renewal | Monthly Receipt by email | Webhook **invoice.paid**: prolongation of subscription period |
| Renewal Failure | Email "update you card" and a banner in the user plan/paiment detail | Status "PAST_DUE", maintain access for 7 days (Grace period), retry Stripe automatically |
| Cancelation | Button "Manage Subscription" (Stripe portal); access last until end of paid period | **canel_at_period_end**; at the end: status **CANCELED**, return to free plan |
| Refund | User request refund with reason; approved by web-app owner; confirmation email | Partial or Full Stripe Refund, Status **REFUNDED** account returns to free plan |

### 3.5 Strip Events listened by server

| Event                         | HangTime Reaction                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| checkout.session.completed    | **Liftetime:** Order _PAID_, accunt is given **LIFETIME** status; **Membership:** creation of membership in the DB |
| checkout.session.expired      | Order CANCELED                                                                                                     |
| invoice.paid                  | membership ACTIVE, new date of end of period                                                                       |
| invoice.payment_failed        | Membership PAST_DUE, grace period of 7 days, email to user                                                         |
| customer.subscription.updated | Synchronisation of status and canelAtPeriodEnd                                                                     |
| customer.subscription.deleted | Membership CANCELED, return to free plan                                                                           |
| charge.refunded               | Order REFUNED                                                                                                      |

## 4. Perimeter

### Included (Version 1.0)

- All the hangboard timing features
- Creation of custom workout
- Free plan and workout saved by a user
- Responsive interface in english
- Accounts and roles (clerk)
- Email to confirm account creation (if clerk doesnt already do it)

### Exluded (version 2.0 or never)

- Pro plan and lifetime plan
- Stripe paiment checkout (unique paiment)
- Stripe monthly/yearly paiment (recurring paiment)
- Webhooks and email receipts
- Refund request and refund approbations
- Native mobile app
- Monthly paiments & Yearly paiment
- Interface in other languages
- User workout History
- User graphs and infographics about progress based on workout history

## 5. Actors and Use Case

### 5.1 Actors

| Actors | Type | Roles |
| Visitor | Primary | User that is not connected, can execute premade workouts & make a cutomized workout on the spot (without saving it) |
| User | Primary | Can execute premade workout and create, save and execute personally saved workouts |
| Stripe | Secondary (System) | Take in paiment, manages subscriptions, refunds, revenue tracking |
| Email service | Secondary (System) | Sends receipts, bills, paiment failure |

### 5.2 Use Case Diagramm

```mermaid
usecase-beta

actor User("User")
actor Stripe("Stripe")
actor Email("Email")

systemBoundary "HangTime"
    %% Everyone
    ViewPremadeWorkout("View Premade Workout")
    ExecutePremadeWorkouts("Execute Premade Workout")
    CreateAndExecuteWorkout("Create and Immediatly Execute Custom Workout (no saving)")

    %% User
    CreateAndSaveWorkout("Create and Save a Custom Workout")
    ExecuteSavedWorkout("Execute User Saved Workout")
    ConsultWorkoutHistory("Consult Workout History")
    ConsultProgressStats("Consult varying graphs and infographics about user progress")

    %% Account Based cases
    Register("Create an account")
    Login("Login")
    BuyLifetime("Buy Lifetime Access to Pro")
    SubscribeToPro("Subscribe to Pro Plan")
    ManageSubscription("Manage Subscription")
    ApplyForRefund("Apply For Refund (Only Applies to Lifetime)")

    %% Stripe
    OnlinePayment("Make an Online Paiment")
end

%% Visitor

User -- "Visitor" --> ViewPremadeWorkout
User -- "Visitor" --> ExecutePremadeWorkouts
User -- "Visitor" --> CreateAndExecuteWorkout
User -- "Visitor" --> Register
User -- "Loged Out" --> Login

%% User

User --> ExecuteSavedWorkout
User --> BuyLifetime
User --> SubscribeToPro
User --> ManageSubscription
User --> ApplyForRefund

%% Free Plan

User -- "Free Plan (Max 5)" --> CreateAndSaveWorkout


%% Pro Plan

User -- "Paid Plan (Unlimited)" --> CreateAndSaveWorkout
User -- "Paid Plan" --> ConsultWorkoutHistory
User -- "Paid Plan" --> ConsultProgressStats

%% Stripe

BuyLifetime ..>: include OnlinePayment
SubscribeToPro ..>: include OnlinePayment
OnlinePayment --> Stripe
ManageSubscription --> Stripe
ApplyForRefund --> Stripe

%% Email

OnlinePayment --> Email
```

### 5.3 Textual Description of Use Cases

#### UC-01 - View Premade Workout

**Primary Actor:** Visitor, Users
**Actors:** No secondary actor

**PreConditions:** none
**PostConditions:** Display Premade Workouts

**Nominal Scenario:**

1. User/Visitor Clicks on _View Premade Workouts_
2. System displays the Premade Workouts

**Alternative Scenario:**
None unless servers are down

#### UC-02 - Execute Premade Workout

**Primary Actor:** Visitor, Users
**Actors:** No secondary actor

**PreConditions:** none
**PostConditions:** Executes Premade Workouts

**Nominal Scenario:**

1. User/Visitor Clicks on _Execute Premade Workouts_
2. System Launches the Execute Workout Sequence

**Alternative Scenario:**
None unless servers are down

#### UC-03 - Create and Immediatly Execute Custom Workout (Doesn't save it)

**Primary Actor:** Visitor, Users
**Actors:** No secondary actor

**PreConditions:** none
**PostConditions:** Execute Custom Workout

**Nominal Scenario:**

1. User/Visitor Clicks on _Run Custom Run (Quick)_ (Name of button is subject to change for a more logical one)
2. User/Visitor then types in the custom workout values
3. System checks if values are valid, then Executes the workout

**Alternative Scenario:**
2a. If the typed in values are invalid displays an error message under said value and blocks further progress

#### UC-04 - Create an Account

**Primary Actor:** Visitor
**Actors:** No secondary actor

**PreConditions:** Must be a visitor (not loged in)
**PostConditions:** User created an account and is now loged in

**Nominal Scenario:**

1. Visitor Clicks on **Register**
2. System displays register scenario (Clerk)
3. System displays a message upon succesfully creating account and user is loged in

**Alternative Scenario:**
2a. Upon failure to register displays the proper error message and user is not logged in

#### UC-05 - Login

**Primary Actor:** Visitor
**Actors:** No secondary actor

**PreConditions:** Must be a visitor (not loged in)
**PostConditions:** User is logged in

**Nominal Scenario:**

1. Visitor Clicks on **Log in**
2. System displays the Login scenario
3. System displays a message upin succesfully loggin in and user is loged in

**Alternative Scenario:**
2a. Upon failure to login displays the proper error message and user is not logged in

#### UC-06 - Create and Save a Custom workout

**Primary Actor:** Users (must be logged in)
**Actors:** No secondary actor

**PreConditions:** Logged in
**PostConditions:** Create and Save a custom workout

**Nominal Scenario:**

1. User Clicks on **Create Custom Workout**
2. User then types in the custom workout values
3. System checks if values are valid, then Saves the workout

**Alternative Scenario:**
2a. If the typed in values are invalid displays an error message under said value and blocks further progress
3a. If the system fails to save in DB show error message.

#### UC-07 - Execute User Saved Workout

**Primary Actor:** Users (must be logged in)
**Actors:** No secondary actor

**PreConditions:** Logged in
**PostConditions:** Execute User Saved Workout

**Nominal Scenario:**

1. User Clicks on **Execute Custom Workout**
2. System then runs the custom workout sequence

**Alternative Scenario:**
None unless server is down

#### UC-08 - Buy Lifetime Access to Pro

**Primary Actor:** Users (must be logged in)
**Actors:** Stripe
**PreConditions:** Logged in, Not already Subscribed
**PostConditions:** User has lifetime access

**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

#### UC-09 - Subscribe to Pro

**Primary Actor:** Users (must be logged in)
**Actors:** Stripe
**PreConditions:** Logged in, Not already Subscribed
**PostConditions:** User has active subscription

**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

#### UC-10 - Manage Subscription

**Primary Actor:** Users (must be logged in)
**Actors:** Stripe
**PreConditions:** Logged in, Subscribed to Pro
**PostConditions:** User changed subscription details, paiment details, plan, or canceled subscription

**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

#### UC-11 - Apply For Refund

**Primary Actor:** Users (must be logged in)
**Actors:** Stripe
**PreConditions:** Logged in, Lifetime Member
**PostConditions:** User is back on free plan

**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

#### UC-12 - Consult Workout History

**Primary Actor:** Users (must be logged in)
**Actors:** Stripe
**PreConditions:** Logged in, Subscribed
**PostConditions:** User can see his workout history

**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

#### UC-13 - Consult varying Grahps...

**Primary Actor:** Users (must be logged in)
**Actors:** Stripe
**PreConditions:** Logged in, Subscribed
**PostConditions:** User can see varying graphs detailing progress
**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

#### UC-14 - Make an Online Paiment

**Primary Actor:** Buy Lifetime Access to Pro (UC-08), Subscribe To Pro Plan (UC-09)
**Actors:** Stripe
**PreConditions:** Logged in, Not already Subscribed
**PostConditions:** User made a paiment
**Nominal Scenario:**

TBD

**Alternative Scenario:**
TBD

## 6. User Stories

### 6.1 Backlog priorise (MoSCoW)

Sizes: **S** (small, less then a day), **M** (medium, two to three days), **L** (Large, needs to be sliced if possible)

| ID    | As a ...     | I want to ... to achieve ...                                                                                        | Priority | Size |
| ----- | ------------ | ------------------------------------------------------------------------------------------------------------------- | -------- | ---- |
| US-01 | visitor      | set a hang time, a rest time, an amount of reps, an amount of sets, to be able to quickly start a hangboard workout | Must     | M    |
| US-02 | visitor      | execute one of the many premade hanboard workouts                                                                   | Must     | S    |
| US-03 | visitor      | make an account to be able to save workouts and reuse them later                                                    | Must     | S    |
| US-04 | visitor/User | log-in into my account to access my custom workouts                                                                 | Must     | S    |
| US-05 | User         | Create and save a custom workout to access it later                                                                 | Must     | M    |
| US-06 | User         | Execute a custom workout to avoid having to type it in everytime                                                    | Must     | S    |
| US-07 | User         | Sign up for the 7 days trial period to determine if I really need the paid plan                                     | Should   | S    |
| US-08 | User         | See the total with taxe included before paying                                                                      | Should   | S    |
| US-09 | User         | buy/subscribe to the Pro Plan to access unlimited custom workouts, workouts history and progress tracking           | Should   | L    |
| US-10 | User         | Make an online paiment to pay for my pro plan                                                                       | Should   | M    |
| US-11 | User         | receive an email receipts of my paiments                                                                            | Should   | M    |
| US-12 | User         | See a clear message if my card is refused to try a different one                                                    | Should   | S    |
| US-13 | User         | Be warned when my monthly paiment fails so that I can change the paiment info                                       | Should   | S    |
| US-09 | User         | Save my paiments info for monthly paiment and ease of use                                                           | Should   | S    |
| US-10 | User         | Access a user dashboard to consult my subscription status, my paiment information, my persnonal data and ect...     | Should   | M    |
| US-11 | User         | File for a refund (only applicable for lifetime tier and withing the refund period (3months)) and be refunded       | Should   | S    |

### 6.2 Definition of Done for User Stories

#### US-01 - HangBoard Timer, with user set values

1. I can set an amount of hangtime in second
2. I can set an amount of restime in second
3. I can set the amount of reps
4. I can set the amount of sets
5. I can execute the hanboard workout fully

#### US-02 - Execute Premade Workout

1. I can view multiple different premade workouts
2. I can execute a specific premade workout fully

#### US-03 - Registering an Account

1. I can register an account
2. I get a confirmation message uppon succesfully creating an account
3. I get an error message upon failure to create an account

#### US-04 - Login in an Account

1. I can login to my account using my credentials
2. I get a visual message if my email or password is wrong (Never specifiy which is wrong)
3. I get visual confirmation upon login in

#### US-05 - Create and Save a custom workout

1. I can access the custom workout creation form
2. All the value input are validated before attempting to save the workout
3. I get a visual confirmation upon succesfully creating my workout
4. I get a visual message upon failure to create the workout
5. My workout is visible in my Custom workouts page

#### US-06 - Execute Custom Workouts

1. I can see all of my custom workouts
2. I can execute a custom workout fully

#### US-07 to ...

tbd

## 7. Job Rules

| ID | Rule | Application |
| RM-01 | Hangtime and Restime can never be a negative value (seconds) | Validation server and frontend |
| RM-02 | reps and sets can never be a negative value (seconds) | Validation server and frontend |
| RM-03 | Creating an account requires a valid email address | Validation server |
| RM-04 | A refund can be requested up to 30 days after paiement but only for the lifetime tier | Validation server |
| RM-05 | A subsribtion that is late on paiment keeps pro access up to 7 days (grace period) | Access Logic |
| RM-06 | Without a pro plan a user is limited to 5 custom workouts and cannot access the history and progress tracking features | Access Logic |
| RM-07 | Cancelling a membership takes effect at the of the paid period | Stripe Config |
| RM-08 | The price of a paiment is always recalculated by the server from the database, no value from the browser is ever used | Server Action |
| RM-09 | TPS (5%) & TVQ (9.975%) are calculated in cents on the amount after discounts, rounding one tax at a time | Calculation Function Tested |
| RM-10 | The same stripe event (webhook) is only treated once | WebhookEvent Table |
| RM-11 | An order is marked as payed only after receiving a webhook with a valid signature | Route Handler webhook |

## 8. Non Fonctional Requirements

| ID | Category | Mesurable Requirement |
| ENF-01 | Security | Card data is never persistent across server, paiment page is hosted by Stipe (PCI DSS minimal, SAQ A)
| ENF-02 | Security | HTTPS everywhere; unique secret keys only in .env variables, never in Git; roles verified server side at each actions |
| ENF-03 | Security | sensible entry points (paiments, refund) are limited to 10 request per minute per user |
| ENF-04 | Condifdentiality (Loi 25) | Consentement explicite à l’inscription ; seules les données nécessaires sont collectées ; suppression du compte sur demande (avec anonymisation des commandes, conservées pour la comptabilité).|
| ENF-05 | Performance | Les pages catalogue et récapitulatif s’affichent en moins de 2 secondes sur une connexion 4G. |
| ENF-06 | Fiabilite | Le webhook répond à Stripe en moins de 5 secondes ; les tâches lentes (courriels) sont faites en arrière-plan |
| ENF-07 | Accessibility | Formulaires utilisables au clavier ; contrastes conformes à WCAG 2.1 niveau AA. |
| ENF-08 | Accounting | Fonctionne sur les deux dernières versions de Chrome, Firefox, Safari et Edge, sur mobile et sur ordinateur |
| ENF-09 | Maintability | Logique de prix et de taxes couverte par des tests unitaires ; le
parcours d’achat couvert par au moins un test de bout en bout. |

## 9. Data Model: Class Diagramm
