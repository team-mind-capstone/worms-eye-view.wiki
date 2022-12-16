# Welcome to the worms-eye-view wiki!

This wiki documents the technical issues and the solutions our team found.

# Main topics
1. Lessons learned from roadblocks
2. Solving the user plant suggestion algorithm
3. Sourcing and working with plant data
4. Utilizing Firebase
5. Integrating and working with p5 within a react app
6. Pagination

## 1 Lessons learned from roadblocks
- If possible, starting out with a file organization scheme will help a lot in the future. Because component imports are route dependent, and the auto import updater is not always reliable. Trying to reorganize files in the middle of development is a major undertaking.
- Code modularity is a good design practice. For the most part our code is modular, however a few files which ended up longer as we were focused on getting the initial function to work ended up large. That made every future attempt to iterate on that file much harder.
- If possible, leave primary connections between components alone. We attempted to reorganize how our parent root components were structured and it very complicated.
- Once we are done with console logs, we should remove or comment them out, especially before merging to main.
- It is important to protect the main branch and to work on branches.
- Properly solving merge conflicts is important and is worth the time to do as a group.
- It is difficult to change course in technology once the project is already moving along.
- React state, props, components are strongly connected. Changing or moving any one of them can cause far downstream effects.

## 2 Solving the user plant suggestion algorithm
The plant suggestion algorithm is the core of the app. Thus we focused a lot of our attention to its function.

At the core, 
- we get the user location, via zip code
- linked the zip code to their USDA hardiness zone
- the hardiness zone which has generalized dates for appropriate times to grow certain plants 
- finally linking the user's current growing season state to a plant database which contains each plant's preferred growing season

The zip code would be input by the user, we used an API that links zip code to a hardiness zone. That left linking hardiness zone to grow season, and grow season to plant database.

Hardiness zone doesn't have an exact defined growing season listed, so we decided to use first frost and last frost and markers for our plant suggestion. We defined based on public data, first and last frosts for each zone. We would use this as a frost season or a grow season to determine the timing for what plants to suggest.

For example, if a user was in the growing season, but the first frost was 2 weeks away, we may suggest overwinter type plants. For another example, if a user was in the frost season and last frost was 14 weeks away, we suggested to do indoor plants as outdoor plants were not suitable. 

In summary, the main challenge was finding a way to link the user location to plant suggestions, which we did with zip code, hardiness zone, current date to first/last frost, to a plant's preference for planting timing.  Once we had that link, the next task was parsing the plant data.

## 3 Sourcing and working with plant data
As far as plant databases go, we were initially looking for freely available plant APIs. However, we were not able to find one. 

We shifted to a hardcoded plant datafile csv file. In this case we had a lot of plant data, however, it was not formatted nor exactly matching our needs. A lot of time was spent figuring out our dataset and how we could link it to the user location. As it turns out the plant database had a data attribute of planting timing called weeks to last frost.

This was the key to our project as it linked, in a scalable way, a user's location and time of year to a plant's preferred planting timing.

## 4 Utilizing Firebase

Firebase was a core technology in our stack. We used it for user authentication, database, deploy. The collection / document style of database had a big learning curve to it. This is in contrast to postgres's relation SQL database.

Aside from the new methods and dev experience flow, one of the biggest challenges was figuring out how to drill down into the data object once we had it from the firestore. Getting the data from the firestore was fairly straightforward. However the data object we got was very different from a typical javascript object. The data we needed was nested so deeply, it took a while before we could find it.

## 5 Integrating and working with p5 within a react app
To implement an user interactive feature in our app, we used p5. We wanted the user experience to have more than a typical app experience, so we implemented click and drag to the garden plot planner.

There were two challenges. First, integrating p5 into a react app environment. Second, utilizing p5's features to deploy the features we wanted.

When first looking to integrate the p5 library into react, there were many options. Although p5 is fairly popular, as the usage case issue becomes more niche, so do the options and answers. Among the resources and suggestions were various npm packages, or stack overflow responses. However, the number of concurrences or usages of those resources were much lower than a more general problem. Thus, this required testing different solutions and using best judgement to choose a solution that worked. We ended up using a ReactP5Wrapper package that allowed near full vanilla use of p5.

While using p5, there were many iterations of approaches to solve the problem of click and drag objects. In this process, the rapid prototyping and testing approach was valuable to determine the best achieveable solution. 

## 6 Pagination
As we were on the free tier of firebase, we quickly learned how fast database reads can happen. It was an immediate and constant issue of reads approaching our free tier limit and potentially stopping our ability to check in our development progress. We attempted to get the firebase emulator working, however we weren't able to solve it in the amount of time we had in the scope of our project. 

We decided to implement pagination as a way to lessen the impact of our reads. Instead of loading all the plants from the database every time, with pagination, we could just call and load a subset of plants at a time. This would help our database reads issue.