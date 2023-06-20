Welcome to the AirBnB-Api-Clone wiki, this is just a little retrospective on my experience working on my Air-BnB api backend clone with a few questions.


 Was there something that you really struggled with and had to come up with a 
  creative solution for?

- I had an issue figuring out how to add the preview image to the end of the spot included to the booking of the GET current users bookings. What I had to do was a array.map wrapped in a promise to add it after the eager loaded query, since I couldn't figure out how to do it with lazy or eager loading until I realized I had to do it after query since it's just an array.

![D9QYxbd](https://github.com/JamesAskelson/AirBnB-Api-Clone/assets/127566209/f33beb7a-45fe-4646-a4b8-3483fffef8dd)

Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.

- I'm not very happy of how this code is set up below. For whatever reason, the normal if statement with an inner if statement didn't seem to catch the error, but when I made a random attempt of an else after the if, it caught THAT and it doesn't make any sense, but it works.

![image](https://github.com/JamesAskelson/AirBnB-Api-Clone/assets/127566209/61770480-2224-4f07-8300-0bb94240cf7f)

What did you struggle with most during the project (time management, querying,
  etc.)? What lessons will you carry with you to your next project to reduce that struggle?

-Honestly, time management BECAUSE of database setup. Whenever there was an issue with relationships, a datatype for a table's columns, or just editing seeds, it meant I had to search for if I could find in error in a ton of code, while also having to do a weird reset method on render. I feel I did it enough that I will probably catch more of these issues next time during initial setup and have way less database tomfoolery.

Is there something you would have done differently if you were to do it over
  again?

-It would be reading the docs more to make sure that my database was less likely of needing fixing.

Is there something that you're excited about working on more in the future?

-Honestly, I'm most excited with how the frontend we'll be doing with react/redux and how it interacts with everything I have setup with this project.

If you were given a similar project to do now, do you think you could do it
  independently without an instructor? If not, how can you approach the next
  project with that in mind as one of your project completion goals?

-Well if I was allowed to look at old code and remembering all my solutions, I feel like I could possibly do it independently, although I feel like it would be tough still.

What other features can you add to your project?

-I feel like a few routes didn't have error handlers in the docs that I wouldn't mind adding in after the fact.