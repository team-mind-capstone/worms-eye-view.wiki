# Welcome to the worms-eye-view wiki!

This wiki documents the technical issues and the solutions our team found.

# Main topics
1. Lessons learned from roadblocks
2. Solving the user plant suggestion algorithm
3. Sourcing and working with plant data
4. Utilizing Firebase
5. Integrating and working with p5 within a react app
6. Deploying a react app with firebase
7. Pagination

## 1 Lessons learned from roadblocks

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

## 5 Integrating and working with p5 within a react app
To implement an user interactive feature in our app, we used p5. We wanted the user experience to have more than a typical app experience, so we implemented click and drag to the garden plot planner.

There were two challenges. First, integrating p5 into a react app environment. Second, utilizing p5's features to deploy the features we wanted.

When first looking to integrate the p5 library into react, there were many options. Although p5 is fairly popular, as the usage case issue becomes more niche, so do the options and answers. Among the resources and suggestions were various npm packages, or stack overflow responses. However, the number of concurrences or usages of those resources were much lower than a more general problem. Thus, this required testing different solutions and using best judgement to choose a solution that worked. We ended up using a ReactP5Wrapper package that allowed near full vanilla use of p5.

While using p5, there were many iterations of approaches to solve the problem of click and drag objects. In this process, the rapid prototyping and testing approach was valuable to determine the best achieveable solution. 

## 6 Deploying a react app with firebase

## 7 Pagination