# Domestic Worker & Household Management App

**Project phase:** Concept exploration and brainstorming\
**Working title:** Domestic Household Manager\
**Project type:** Household management and task coordination platform

## **1. Product vision**

I would position this as something broader than a domestic worker task reminder application. It has the potential to become a **centralised household management platform**, connecting the people responsible for maintaining a household with the people living in it.

The real-world problems we are solving include:

- Domestic workers forgetting infrequent or recurring responsibilities.
- Household managers repeatedly having to communicate the same instructions.
- Household members forgetting to communicate when supplies run out.
- Responsibilities being communicated verbally and subsequently forgotten.
- Domestic workers not knowing what to prioritise on a particular day.
- Household managers having to remember when something was last cleaned or maintained.
- A lack of continuity when a domestic worker is absent or replaced.

The fundamental principle should be:

**The household should manage itself through an established routine, without somebody constantly having to remember and communicate what needs to be done.**

## **2. Application ecosystem**

## **Household**

Shared household workspace

**Manager**

Configure and manage

**Worker**

Receive and complete tasks

**Member**

Use the blackboard

**Shared Household Blackboard**

Supplies · Requests · Notices · Communication

The household itself should be the central entity, rather than the domestic worker or manager. Users are invited into a household and assigned one or more roles within it.

## **3. User personas**

| Capability                | Manager | Domestic worker | Household member |
| ------------------------- | ------- | --------------- | ---------------- |
| Configure recurring tasks | ✓       |                 |                  |
| Assign responsibilities   | ✓       |                 |                  |
| View assigned tasks       | ✓       | ✓               |                  |
| Complete assigned tasks   | ✓       | ✓               |                  |
| View completion history   | ✓       | Own             |                  |
| Report task difficulties  | ✓       | ✓               |                  |
| Add blackboard items      | ✓       | ✓               | ✓                |
| View blackboard           | ✓       | ✓               | ✓                |
| Manage household members  | ✓       |                 |                  |
| Configure working days    | ✓       |                 |                  |

Permissions should eventually be configurable. For example, a husband and wife could both be managers, while their children could have blackboard-only access.

A domestic worker should also be able to belong to multiple households, with separate schedules and responsibilities for each.

## **4. Dynamic recurring task engine**

This should be the core engine of the application. Rather than manually creating individual tasks, the manager establishes a **household routine**, and the application automatically generates the applicable tasks.

### **Task frequencies**

| Frequency       | Example responsibilities                    |
| --------------- | ------------------------------------------- |
| Daily           | Make beds, wash dishes, sweep kitchen       |
| Weekly          | Change bedding, clean bathrooms, mop floors |
| Every two weeks | Clean windows, dust ceiling fans            |
| Monthly         | Deep clean oven, clean refrigerator         |
| Every 3 months  | Wash curtains, clean cupboards              |
| Every 6 months  | Deep clean carpets, clean behind appliances |
| Yearly          | Spring cleaning, organise storage rooms     |
| Custom          | Every Wednesday, every 10 working days      |
| Once-off        | Prepare guest bedroom for visitors          |
| As needed       | Wash laundry when basket is full            |

### **Task configuration**

## **Create household task**

Interactive concept

Task name

Room / areaKitchen

Assigned toDomestic worker

Repeat frequencyMonthly

Estimated duration (minutes)

Priority

Low

Normal

High

Special instructions

Remove shelves, wash thoroughly, wipe inside and return food.

Carry forward if not completed

Generated task preview

**Deep clean refrigerator**

Kitchen · Monthly · 30 minutes

Remove shelves, wash thoroughly, wipe inside and return food.

Assigned to: Domestic worker · Normal priorityReschedule incomplete occurrences for review

Additional configuration could include photographic instructions, subtasks, required cleaning products, preferred completion days and seasonal scheduling.

### **Intelligent scheduling**

The application should not simply dump all recurring tasks onto the domestic worker's schedule when they become due.

For example, if six monthly deep-cleaning tasks become due in the same week, the application could distribute them across available working days.

It should consider:

- Available working days and hours.
- Estimated task duration.
- Existing daily responsibilities.
- Task priorities.
- Public holidays, leave and absences.
- Outstanding responsibilities.
- Dependencies between tasks.

The manager could choose between fixed calendar scheduling and scheduling relative to the last completed occurrence.

For instance, cleaning the oven on the first Monday of every month is different from cleaning it one month after it was last cleaned.

This distinction is important when designing the recurrence engine.

## **5. The domestic worker experience**

The domestic worker's interface should be considerably simpler than the manager's. It should require minimal navigation, use large controls and clearly communicate what needs to be done.

The worker should never have to calculate which weekly, monthly or yearly tasks are due.

## **Good morning!**

Monday · My household

Today's progress

# **2 of 7**

## **29%**

175 minutes of estimated work remaining

Daily responsibilities

~~Make the beds~~

Bedrooms · 20 min

~~Wash dishes~~

Kitchen · 25 min

Sweep and mop floors

Living areas · 40 min

Weekly responsibilities

Change bed linen

Bedrooms · 25 min

Monthly responsibilities

Clean the refrigerator

Kitchen · 30 min

Every 3 months responsibilities

Wash the curtains

Living room · 60 min

Special requests

Prepare guest bedroom

Guest room · 20 min

Today

Schedule

Blackboard

Profile

Interactive concept: complete tasks using the checkboxes to see the daily progress change.

### **Task completion statuses**

I would avoid limiting tasks to simply completed or incomplete.

| Status              | Meaning                         |
| ------------------- | ------------------------------- |
| Pending             | Task has not been started       |
| In progress         | Worker is currently busy        |
| Completed           | Responsibility fulfilled        |
| Blocked             | Unable to complete the task     |
| Partially completed | More work is required           |
| Not required today  | Task is temporarily unnecessary |
| Rescheduled         | Moved to another working day    |

For example, the domestic worker might not be able to clean the bathroom because there is no bathroom cleaner. Reporting the task as blocked could automatically generate a corresponding household blackboard item.

This creates a useful connection between household maintenance and household supplies.

## **6. The Household Blackboard**

I see this becoming a major selling point of the application, potentially useful even for households that do not employ domestic workers.

It replaces the traditional handwritten shopping list stuck on the refrigerator, but with significantly more functionality.

# **Household Blackboard**

What does our household need?

Groceries

Milk

Added by Family member

Household supplies

Dishwashing liquid

Added by Domestic worker

Washing powder

Added by Domestic worker

~~Toilet paper~~

Added by Family member

Maintenance

Replace bathroom light bulb

Added by Manager

Groceries

&#x20;Add

4 outstanding items · 1 completed

Interactive blackboard concept. Household members can add items and mark them as completed.

### **Blackboard categories**

| Category           | Example                               |
| ------------------ | ------------------------------------- |
| Groceries          | We need milk and eggs                 |
| Cleaning supplies  | Washing powder is running low         |
| Household supplies | We need toilet paper                  |
| Maintenance        | The kitchen tap is leaking            |
| Special requests   | Please wash my school uniform         |
| Notices            | Guests are arriving on Saturday       |
| Reminders          | Put the rubbish bins outside tomorrow |

### **Blackboard intelligence**

The blackboard could eventually support duplicate detection, quantities, urgency, photographs, purchasing assignments and automatic notifications.

A household member could even photograph an empty product container instead of typing its name.

When a member purchases an item, they mark it as purchased, and the other household members receive the updated list.

This prevents two people from independently purchasing the same item.

## **7. Connecting tasks and the blackboard**

This is where the application becomes more powerful than two separate task and shopping-list applications.

Scheduled responsibility

**Clean the bathroom**

Domestic worker reports a problem

**Bathroom cleaner has run out**

**Task blocked**

Awaiting supplies

**Blackboard updated**

Bathroom cleaner needed

**Household member purchases cleaner**

Item marked as purchased

**Task becomes available again**

Worker notified and task rescheduled

The same concept could apply to broken equipment, maintenance problems and missing household items.

## **8. Household setup wizard**

One of the biggest barriers to adoption will be the initial setup. Nobody wants to manually capture 150 household responsibilities.

The application should help the manager establish their household routine through a guided onboarding process.

**1. Define your household**

Number of bedrooms, bathrooms, living areas, kitchens and outdoor areas.

**2. Select household features**

Swimming pool, garden, pets, dishwasher, washing machine, carpets and other features.

**3. Configure your workforce**

Domestic workers, gardeners, working days and available hours.

**4. Generate suggested responsibilities**

Automatically generate relevant daily, weekly, monthly and annual tasks.

**5. Customise your household routine**

Remove unnecessary tasks, adjust frequencies and add specific instructions.

**6. Invite household members**

Invite workers, managers and blackboard-only users.

### **Prebuilt responsibility library**

The platform could ship with hundreds of configurable responsibility templates.

| Household feature | Suggested responsibilities                      |
| ----------------- | ----------------------------------------------- |
| Swimming pool     | Empty baskets, skim pool, check water level     |
| Dogs              | Wash bowls, clean bedding, refill water         |
| Garden            | Water plants, remove weeds, sweep pathways      |
| Dishwasher        | Clean filter, refill salt, deep clean           |
| Refrigerator      | Clean shelves, check expired food               |
| Air conditioning  | Clean filters, schedule servicing               |
| Bedrooms          | Change linen, dust furniture, rotate mattresses |
| Laundry           | Wash clothes, iron, clean washing machine       |

This could allow a household to establish a comprehensive routine within minutes.

## **9. Additional creative features**

These are ideas worth exploring beyond the fundamental requirements.

**Household instruction manual**

Every household operates differently. The manager can document how particular appliances should be operated, which products must be used on particular surfaces, and how specific responsibilities should be performed. Photographs and short videos could accompany instructions.

**Multilingual instructions**

Managers can write instructions in English, while domestic workers receive them in their preferred language, such as isiZulu, isiXhosa, Sesotho or Afrikaans. Translated instructions should be reviewable for accuracy.

**Voice-enabled blackboard**

A worker can record a voice message describing what is needed. The application converts it into a structured blackboard item.

**Offline-first functionality**

Domestic workers can access their responsibilities, complete tasks and add blackboard items without an internet connection. Changes synchronise when connectivity becomes available.

**Household maintenance history**

See when anything was last cleaned, serviced, replaced or maintained, without having to remember or ask somebody.

**Special occasion preparation**

The manager creates an upcoming event, such as a birthday party or visiting guests. The application generates temporary preparation responsibilities for the days leading up to the event.

**Workload balancing**

The application identifies when a domestic worker has been assigned more responsibilities than can reasonably be completed within their working hours.

**Household consumables tracking**

Track how frequently cleaning products and household supplies are replenished. Eventually, the application could anticipate when particular products are likely to run out.

**Holiday and absence mode**

Automatically suspend or reschedule responsibilities when the household is away or the domestic worker is on leave.

## **10. Manager dashboard**

The manager should be able to understand the state of the household at a glance, rather than constantly checking individual responsibilities.

## **Household overview**

This week

Tasks completed

# **38 / 45**

Outstanding

# **7**

Blocked tasks

# **2**

Blackboard items

# **8**

**Weekly scheduled workload**

Illustrative example · 6 available task hours per day

Mon

5.5 hrs

Tue

4.5 hrs

Wed

7.5 hrs

Thu

5 hrs

Fri

4 hrs

Wednesday is overallocated by 1.5 hours.

**Upcoming deep-cleaning responsibilities**

Clean oven

Monthly responsibility

Thursday

Wash curtains

Quarterly responsibility

Next week

I would deliberately design the dashboard around household coordination and reasonable workloads rather than employee surveillance. That distinction could make the application more acceptable and useful to domestic workers themselves.

## **11. Potential child projects**

Following our project hierarchy, I would provisionally break this product into the following functional child projects.

**Domestic Household Manager**

- Household & User Management
- Recurring Task & Scheduling Engine
- Household Responsibility Library
- Domestic Worker Workspace
- Household Blackboard
- Household Onboarding Wizard
- Notifications & Communication
- Household Maintenance & Inventory
- Intelligent Household Automation
- Reporting & Analytics

These are proposed child projects, not committed scope.

## **12. Recommended MVP scope**

| Feature                                 | MVP | Future release |
| --------------------------------------- | --- | -------------- |
| Household registration                  | ✓   |                |
| Three user personas                     | ✓   |                |
| Household invitations                   | ✓   |                |
| Configurable recurring tasks            | ✓   |                |
| Daily worker task list                  | ✓   |                |
| Task completion and history             | ✓   |                |
| Once-off responsibilities               | ✓   |                |
| Shared blackboard                       | ✓   |                |
| Push notifications                      | ✓   |                |
| Working-day configuration               | ✓   |                |
| Offline task completion                 | ✓   |                |
| Basic responsibility templates          | ✓   |                |
| Blackboard and blocked-task integration | ✓   |                |
| Intelligent workload balancing          |     | ✓              |
| AI-generated household routines         |     | ✓              |
| Voice recognition                       |     | ✓              |
| Automatic translation                   |     | ✓              |
| Consumables forecasting                 |     | ✓              |
| Special occasion planning               |     | ✓              |
| Advanced maintenance management         |     | ✓              |

## **13. Potential revenue model**

The product could operate on a household-based subscription rather than charging each individual user.

| Free                           | Premium household                    |
| ------------------------------ | ------------------------------------ |
| Shared blackboard              | Everything in free                   |
| Household member access        | Multiple domestic workers            |
| Basic recurring tasks          | Unlimited recurring responsibilities |
| One domestic worker            | Advanced scheduling                  |
| Basic notifications            | Comprehensive maintenance history    |
| Basic responsibility templates | Intelligent household automation     |

I would keep the blackboard freely available. It could become the mechanism through which households discover the broader application, including households that do not initially have a domestic worker.

No pricing decisions need to be made at this stage.

## **14. Product design principles**

There are five principles I would establish early in the development of this project:

- **Household-centric:** The household owns its routines, responsibilities and information.
- **Automation-first:** Configure responsibilities once rather than repeatedly assigning them.
- **Accessibility-first:** Simple interfaces, minimal data consumption, multilingual support and offline capabilities.
- **Collaborative:** Every household participant can contribute where appropriate.
- **Adaptable:** Every household is different, and the platform must accommodate those differences rather than enforce a particular routine.

The assumptions I have introduced are household ownership of tasks, support for multiple workers, configurable permissions and a possible subscription model. These remain open for discussion.

The most compelling aspect of this project is that it combines three genuinely useful products into one cohesive platform:

**A domestic worker assistant, a household responsibility scheduler, and a collaborative digital blackboard.**

Together, these could form the foundation of a much broader household management ecosystem.
