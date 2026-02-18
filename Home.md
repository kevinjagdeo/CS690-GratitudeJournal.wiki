Welcome to the CS690-FinalProject wiki! 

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

**1. UC1: Create a gratitude entry**
* FR1.1: New entry form
* FR1.2: Save entry
* FR1.3: Validate entry

**2. UC2: View past entries**
* FR2.1: History list
* FR2.2: Sort entries by date

**3. UC3: Edit or delete a past entry**
* FR3.1: Open existing entry
* FR3.2: Edit entry
* FR3.3: Delete entry

**4. UC4: Daily reminder to add a journal entry**
* FR4.1: Configure reminder time
* FR4.2: Trigger notification
* FR4.3: Open current date on click/tap

**5. UC5: Search or filter entries**
* FR5.1: Keyword search
* FR5.2: Date range filter
* FR5.3: Combined filters


## Non-Functional Requirements (NFR) ##

**1. Performance (Response time)**

_The software should display the full list of entries and search/filter results within 1 second for up to 1,000 entries._


**2. Usability (Ease of use)**

_A first time user should be able to create and save a new entry without any training or documentation, using no more than three clicks from opening the software._


**3. Reliability (Data persistence & integrity)**

_All entries that are created, edited or deleted should be written to storage immediately. In addition, data must remain available even after software shutdown and restart._

-------------------------------------------------------------------------------------------

## Constraints ##

**1. The UI will be console based**

**2. You have to use the latest version of dotnet (10 currently)**
