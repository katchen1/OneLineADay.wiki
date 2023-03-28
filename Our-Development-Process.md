# Propose a Product (1/29/2023)

After benchmarking, brainstorming, and need-finding, we settled on our project idea and wrote a proposal for it.


### Synopsis

OneLineADay is a journaling app that offers a unique, in-depth experience by combining the convenience of journaling with the power of NLP analysis and social interaction. Daily push notifications prompt users to log text, photos, or videos which can be revisited and analyzed using NLP methods. Users have the option to connect with friends, engage in meaningful conversations, and track their personal growth over time.

### Executive Summary

Our product is motivated by [One Line a Day: A Five Year Memory Book](https://www.chroniclebooks.com/products/one-line-a-day-a-five-year-memory-book). We seek to not only digitize this experience (overcoming the five-year barrier and allowing for multimedia entries) but also add social aspects and NLP analysis, going beyond what a physical book can provide.

Developed in React Native, the app will be accessible on iOS and Android platforms and feature a clean, user-friendly interface. Daily push notifications will prompt users to log text, photos, or videos. Users can revisit previous entries for a specific day and see patterns emerge over the years as important events like anniversaries, birthdays, and holidays come and go.

OneLineADay will also include advanced NLP (Natural Language Processing) analysis to provide users with insights into their thoughts and emotions. NLP methods such as sentiment analysis and named-entity recognition will help users to better understand their experiences and how they’ve changed over time. This feature will be especially useful for users who want to track their personal growth and reflect on their life journey.

While journals are private by default, users can opt in to the social aspect of the app, which allows them to connect with friends, view each others’ journals, like/comment on entries, and engage in meaningful conversations about their experiences.

By combining the convenience of journaling, the power of NLP analysis, and social interaction, OneLineADay will offer a unique, in-depth journaling experience.

### Pitch Deck
[Link to pitch deck](https://docs.google.com/presentation/d/1hVMGH5DuUyUKQBSq8Auf1N89IFL_FNp7j0WEQV0_z5c/edit?usp=sharing)

# Measure for Success (2/6/2023)

After coming up with a product idea, we developed [OKRs and KPIs](https://docs.google.com/document/d/11kBt7iRQ7pF8YJpDX_Pqo9Ub3hgTpm8Msc1LNX6GVF8/edit?usp=sharing) to identify the most objective product measures that are feasible to track that will inform our team how our software is performing relative to our goals.

# Synopsis of Rapid Prototyping (2/8/2023)
[Link to full presentation](https://docs.google.com/presentation/d/10lOXku7WhIoQ5L9rypUonJqzC8dBujVjyPlxe2gVNHU/edit?usp=sharing)


### Prototype
We used [Figma](https://www.figma.com/file/oRIav7cxuHGNizuP4S9CVx/CS194-OneLineADay-Prototype?node-id=0%3A1&t=SJbS3Jbygg0GMAyL-0) to create a [digital prototype](https://www.figma.com/proto/oRIav7cxuHGNizuP4S9CVx/CS194-OneLineADay-Prototype?node-id=13%3A2&scaling=scale-down&page-id=0%3A1&starting-point-node-id=13%3A2) of OneLineADay.

<img src="https://user-images.githubusercontent.com/59420335/227412967-b0e0a304-8ae6-42d4-b726-09aa602f7d4d.png" width="600">

### Feedback
<img src="https://user-images.githubusercontent.com/59420335/227412815-1648d4e2-b2c9-4238-bc59-0206f63849af.png" width="600">
<img src="https://user-images.githubusercontent.com/59420335/227431786-3b8baa2f-0db3-4605-8b33-de180b57b1e8.png" width="600">
<img src="https://user-images.githubusercontent.com/59420335/227431340-fc256206-b5eb-45e0-90e6-cbb17238b3e8.png" width="600">
<img src="https://user-images.githubusercontent.com/59420335/227431353-3ae91ca9-b769-4711-ab58-ba1b3bd6a5df.png" width="600">

### Conclusions
* Functions and design are straightforward
* The add-an-entry button should be more obvious
* Screen should be clearly labeled with product’s name
* The dots button created a bit confusion on users can do with it
* Social experience simulation reminds users of other platforms

# Project Decomposition, Features, Management

At the beginning stage of the project, Katherine proposed and set up a [Google Sheets spreadsheet](https://docs.google.com/spreadsheets/d/1I0tW-guD4Hqb-hlRcodnJSySoUP8L0X7Ka22Gs6nCtw/edit?usp=sharing) that decomposed our project into specific tasks and assigned them scores for priority and difficulty. We would discuss how to fairly divide up the tasks in our meetings and update the spreadsheet accordingly. These task rankings did well to guide us to keep a big-picture view of the project in mind and avoid being entangled by insignificant issues.

# Developer Workflow

### 1. Create a new branch from the latest main branch
* `cd <path-to-local-repository>`
* `git checkout main`
* `git pull origin main`
* `git branch <new-dev-branch>`

### 2. Start working on the new branch, make changes, and run tests locally
* `git checkout <new-dev-branch>`

### 3. Commit your changes in the new branch and push your changes to the origin
* `git push origin <new-dev-branch>`

### 4. Make a pull request
* Succinct title includes the tab you worked on and the major change
* In the description, elaborate on the effect of change
* Add at least one teammate to be your reviewer for the pull request
* Make changes if requested by the reviewer(s)
* After resolving all comments, click the green button "merge pull request"
* (Optional) delete the branch

### 5. Congrats on finishing one task!

# Test Plan & User Flow (2/22/2023)
Halfway through development, we had external audiences use our app to learn from their experience. We created a [test plan](https://docs.google.com/document/d/1dP7MnCUFsSm8TdbAdTCzuq6_FgLSScrOcQXxkLcJlnk/edit?usp=sharing) to see if users could intuitively complete our main flow of logging in, creating a journal entry, editing it, and deleting it.

# Test Feedback (3/1/2023)
While carrying out the test plan on 2 testers, we recorded our [observations and feedback](https://docs.google.com/spreadsheets/d/1YZXVBxYXPhPjlzWNoHPXbf-1S5I2J1Ya4GsxwQu1F6M/edit?usp=sharing).

# Tech Stack Overview

### Frontend
For the frontend of our app, we opted to use React Native as (1) all members of our team at least had a moderate amount of experience building with it and/or React for web and (2) it fit the use case of our app quite well. We choose to use [Expo](https://expo.dev/) to simplify building the project as it provides intuitive APIs for essential features of our app, e.g. [custom font loading](https://docs.expo.dev/versions/latest/sdk/font/), [native date/time pickers](https://docs.expo.dev/versions/latest/sdk/date-time-picker/), and [push notifications](https://docs.expo.dev/push-notifications/overview/). When new functionality was needed, Expo modules were our first choices, and other modules such as [react-native-autocomplete-input](https://github.com/katchen1/OneLineADay/wiki/react-native-autocomplete-input) and [react-native-root-toast](https://github.com/katchen1/OneLineADay/wiki/react-native-root-toast) were brought in as needed.

### Backend
For the backend of our app, we opted to use Google Firebase as, once again, (1) our team had experience building with it and (2) it fit the use case of our app development well. We examined the functionality Firebase provided to us, i.e. authentication, database storage, file storage, and concluded that these functions covered essentially all of our needs to the point where we would have to bring in no other services or write our own custom backend. Firestore, in particular, was quite a boon to our development velocity because of its schemaless nature allowing us to iterate on new features requiring database storage easily.

# Tools Used in the Analytics Tab

### Natural Language Understanding Tools/Packages
There are two NLP tools used in this tab: sentiment analysis and named entity recognition (NER). Sentiment analysis evaluates an entry of text and returns a score for the sentiments expressed. A positive score means positive sentiments, and the higher the absolute value is, the more positive/negative the sentiment is. The corresponding package we use is [here](https://anuradha.hashnode.dev/sentiment-analysis-app-with-react#heading-step-2-install-npm-package). NER takes texts and extracts the proper names of locations, persons, and companies. The entity extraction API can be accessed [here](https://monkeylearn.com/text-extractors).

### Chart-Drawing and -Sharing Methods
Five charts are created and updated as users journal more. NER results use bar charts to reflect the highest frequencies of entities users have mentioned, while sentiment analysis provides a smooth line chart connecting dots of scores every day to show a trend of users' emotional well-being, and a pie chart to show the user's overall sentiment distribution. We used [`react-native-chart-kit`](https://www.npmjs.com/package/react-native-chart-kit) to create the charts. We also allow users to share these charts to other social platforms or uses as pictures, following [this tutorial](https://medium.com/@imtusharraj/taking-screen-viewshot-and-sharing-it-using-react-native-and-expo-sharing-deb3ccfe3dc3).

# Reflecting on the Project Experience (3/23/2023)
Our reflection is available [here](https://docs.google.com/document/d/1m3iU60V4RuikY4sXImy_uT9BP9kFWHqyr21UUkWlB6s/edit?usp=sharing).

# Poster
We made a [poster](https://docs.google.com/presentation/d/1rWnEgROFJRoSBBKd3zhQVGxKKcxEG5cj-fixEYjJl4I/edit?usp=sharing) for the software expo.

<img src="https://user-images.githubusercontent.com/59420335/227610284-cb901f23-bbb5-4097-8ad5-aa20b63deee1.png" width="800">



