Welcome to the CS690-GratitudeJournal wiki!
 

_This project is completed by Kevin Jagdeo._




## Scenario: A Day in the Life of Priya ##

### Morning ###

Priya starts her day by sipping tea and scrolling through the news. The endless stream of negative headlines leaves her feeling overwhelmed. “I should focus on the good things in my life,” she thinks, but struggles to pinpoint anything specific.

### Late Morning ###

At work, Priya’s colleague suggests keeping a gratitude journal. “I write down three things I’m thankful for every day,” they say. Priya nods, thinking it sounds helpful, but wonders if she can keep up with the habit.

### Lunch ###

During lunch, Priya jots down a few things she’s grateful for on a napkin. Later, when she tries to recall them, the napkin is nowhere to be found. “I wish I had a single place to keep all these thoughts,” she mutters.

### Afternoon ###

After a busy day, Priya reflects on a kind gesture from her neighbor who brought her homemade cookies. “That was so sweet of her,” Priya thinks. She wants to write it down but forgets by the time she gets home.

### Evening ###

Before bed, Priya thinks about starting a journaling routine but feels daunted by the idea of keeping a physical notebook. “If I could just log a few thoughts digitally every day, I’d feel more positive,” she resolves.

-------------------------------------------------------------------------------------------

## Business Requirement ##

This software must provide Priya with an easy to use, easy to access digital space to capture, organize and review daily gratitude entries so that she can build a consistent habit and feel more positive over time.

-------------------------------------------------------------------------------------------

## Use Cases ##

**1. UC1: Create a gratitude entry (P1)**
* [FR1.1: New entry form](https://github.com/kevinjagdeo/CS690-FinalProject/issues/1)
* [FR1.2: Save entry](https://github.com/kevinjagdeo/CS690-FinalProject/issues/2)
* [FR1.3: Validate entry](https://github.com/kevinjagdeo/CS690-FinalProject/issues/3)


> This use case is priority 1 because it is the main functionality of the software. Without the ability to create an entry, the software is useless.


**2. UC2: View past entries (P1)**
* [FR2.1: History list](https://github.com/kevinjagdeo/CS690-FinalProject/issues/4)
* [FR2.2: Sort entries by date](https://github.com/kevinjagdeo/CS690-FinalProject/issues/5)

> This use case is priority 1 because it is essential for reflecting on the positives and enables the end user to build habits and feel gratitude throughout the day. This ties in to the business requirement.

**3. UC3: Edit or delete a past entry (P2)**
* [FR3.1: Open existing entry](https://github.com/kevinjagdeo/CS690-FinalProject/issues/6)
* [FR3.2: Edit entry](https://github.com/kevinjagdeo/CS690-FinalProject/issues/7)
* [FR3.3: Delete entry](https://github.com/kevinjagdeo/CS690-FinalProject/issues/8)

> This use case is priority 2 because although it isn't required to use the software, it enhances the overall experience for the end user. Editing and deleting entries would add to the quality of data (for example, typos), but does not impact the core functionality of capturing the gratitude entries.

**4. UC4: Daily reminder to add a journal entry (P1)**
* [FR4.1: Configure reminder time](https://github.com/kevinjagdeo/CS690-FinalProject/issues/9)
* [FR4.2: Trigger notification](https://github.com/kevinjagdeo/CS690-FinalProject/issues/10)
* [FR4.3: Open current date on click/tap](https://github.com/kevinjagdeo/CS690-FinalProject/issues/11)

> This use case is priority 1 because it directly solves the issue of forgetting to journal and building habits, one of the main business requirements.

**5. UC5: Search or filter entries (P3)**
* [FR5.1: Keyword search](https://github.com/kevinjagdeo/CS690-FinalProject/issues/12)
* [FR5.2: Date range filter](https://github.com/kevinjagdeo/CS690-FinalProject/issues/13)
* [FR5.3: Combined filters](https://github.com/kevinjagdeo/CS690-FinalProject/issues/14)

> This use case is priority 3 because although it would be useful to have, it doesn't directly address the business requirement. 


## Non-Functional Requirements (NFR) ##

**1. Performance (P2)**

_The software should display the full list of entries and search/filter results within 1 second for up to 1,000 entries._

> This is priority 2 because it is important for reflection and user experience, but slow loading is more of an annoyance than anything.


**2. Usability (P1)**

_A first time user should be able to create and save a new entry without any training or documentation, using no more than three clicks from opening the software._

> This is priority 1 because if the software is hard to use, the end user is more likely to abandon use, which directly impacts the business requirement. The less friction, the better.


**3. Reliability (P1)**

_All entries that are created, edited or deleted should be written to storage immediately. In addition, data must remain available even after software shutdown and restart._

> This is priority 1 because it directly impacts the core value of the software. If entries vanish (like the napkin in the scenario), trust breaks and any good habits die out. 

-------------------------------------------------------------------------------------------

## Constraints ##

**1. The UI will be console based**

**2. You have to use the latest version of dotnet (10 currently)**


-------------------------------------------------------------------------------------------

## Prototype ##

The prototype of the software can be viewed [here](https://github.com/kevinjagdeo/CS690-GratitudeJournal/wiki/Prototype), which includes the main screen, history view, and settings page.