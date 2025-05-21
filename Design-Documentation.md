
***
Build an app that is allows users to build and track workouts. The app will also allow users see their past performances and one rep max for exercises.

### AwakenFit
Like the main character from Solo Leveling, Sung Jin-woo, you have unlimited potential. Unlock it with AwakenFit. 
## Technologies
- Django
	- We'll leverage Django as our primary backend
	- Gives Object Relational Mapping (ORM) out of the box
	- Provides a nice admin interface for super-users
- GraphQL
	- This will be our web service technology
	- Provides nice ability to dynamically determine the fields we want for objects we make available
	- Ability to filter dynamically on set endpoints
- Graphene and graphene-django
	- Python libraries for implementing GraphQL endpoints
	- Provides bindings and nice to have features for plugging into Django
- React Native
	- Build one UI for both Android and Apple
- ChatGPT
	- integrate with chatgpt for users to help generate workout plans
	- provide insight into their current trends

## Patterns
- Domain-Driven Design
	- Each model will have their own domain
	- The domain will be responsible for making queries and inserting new records
- Bulkified when possible
	- We want to perform bulk inserts/updates whenever possible
	- This will minimize the amount of queries we're making to our database
	- Especially important in scenarios where  we have lots of concurrent users

## Terminology
### Exercise aka movement
An exercise is a movement that a person performs to build strength, flexibility, or conditioning
### Repetition aka Rep
A rep is a single instances where a person performs a movement. 
### Weight
Weight will be measured in in pounds or kilograms. Weight is the amount of resistance used during a movement.
### Set
A set is a collection of repetitions that a person performs in a period of time with little to no break between them. Sets can be measured in reps with weight used, only repetitions (bodyweight), and duration.
#### Set Types
1. Standard - traditional set where the user uses the same amount of weight for each rep
2. Drop - a set where the user performs the prescribed number of reps, then removes some of the weight and performs an additional set. The user can perform this process multiple times.
3. Rest-pause - a set where the user performs the prescribed number of reps, then takes a short break and performs additional reps with the same weight. The user can perform this process multiple times.
### Super Set
A super set is when two or more movements are performed back-to-back. A person will perform a set of one exercise, then perform a set of a second exercise with little to no break between the two sets. 
### Exercise (context of a workout)
An exercise in the context of a workout is a collection of sets
### Workout
A workout is a collection of exercises that were performed as a group within a time window.
### Workout Template
A workout template is the same as a workout, but isn't associated with a date/time when it is performed. A template doesn't contain rep information. 
### Plan
A plan is a collection of workouts that take place over multiple days/weeks. 
### One-rep-max
The calculated weight that a person can lift for a particular exercise. The formula will be:
1RM = Weight x 0.10 x Reps
### Volume
Describes the amount of weight that a user lifted in a particular set or exercise. Volume is calculated by multiplying the weight used by the number of reps. 

## Use Cases
1. Users should be allowed to sign up for the app
	1. Built in authentication
	2. 3rd party login
		1. Google
		2. Apple
2. Users should be able to track a workout
	1. Users are given the ability to select exercises to include in the workout
	2. Users are given the ability to specify the number of sets for each exercise
	3. Users are given the ability to record the weight, reps, and/or duration for each set
3. Users should be able to create workout templates
	1. Users are given the ability to select the exercises and the associated sets/reps to include in the template
	2. Users should be able to select a template to use as a workout on a particular day
4. Users should be able to select if they want to track their exercises using pounds or kilograms
5. Users be able to see previously recorded workouts
	1. When performing a particular exercise, users will be able to see previous performances
	2. Users are given a page where they given a list of previously performed workouts
	3. Users are given a page where they see all the details of a particular workout
		1. Duration of the workout
		2. Exercises performed
			1. Number of sets
			2. Number of reps per set
			3. Weight per set (if applicable)
			4. Duration of each set (if applicable)
6. Users should be able to build a workout plan where they schedule what workouts they are going to perform
	1. Users should be given the ability to setup their plan to be repeating:
		1. weekly
		2. bi-weekly
		3. monthly
	2. Users should be able to select from previously defined workout templates to be included on the individual days
7. Users should be able to select the day on which they want to start a workout plan
8. Users should be able to see what their upcoming workouts are, if a plan is currently active

## Diagrams
![Models Diagram](https://www.plantuml.com/plantuml/png/bPHDZzCm48RFcrzXzOYq1wwS5kWUa412gX0NfCYr9wbPVmHxlDs0-EyuJYPDt6vLUadwpiVxp6ZQXu3SOpIw4fg7mBu5yEnFTRT3hspBOlfgkO5PQ9GFk58qBuGkzJawBsS135Uw-ZivV77FOC3YmcLLBY48hpfKpbPtZpOQrdbbkEzh4uFGKBVUnMuA1H3EobU2y2kgRh2giUzW4ass9usW7b_02nLWW2B0ERMw--xyaul8ZlcPX4yfh2o23GhxqnmE8SmzTv1dd5l3z3AZJmni-WmzGs86Aw1E6Nlmev5mfjE086iFNLZb6sKlYFmbYsFr4LHxc91bz3mlbj8dy98bitVS3tjAiNaasaCQAnzA30FZbYEWCi3oBTN3wq84AoVfWtCQk6K8QPuKVcLl7mySFxiscH3Dx5LoUwSXWvS10o7mzYIJjR92HmbrMbiJCNeeH_kgkRtgF5vaoYBVKZxRyR3ulNRYgGxgTqcQRx-4sFB-nB0aomvbWAxowY4jOvBt99FnUu7g6MxRmNKYuXVHv_D9PicbiWw1xHsYCymrOyztuqC5XWTW4XeUDVwmRFkJszPbIsQS15rLDEh6SDjlsFtz6xPvkw4s7XhmmxIXebzRaKbaw-GTd7Ma-jkwqb_5EfiE-0BiAc-nnbjp5tdqUjfvKK3ovHfofgAXvlmA4akgkuXqFNiX_tTHESe3M1cD_WS0)

![Workout Tracking Flow](https://www.plantuml.com/plantuml/png/RPBDRfmm4CVlVeevmeaxL6tKLqYb7YElFIpM-iEP6GT5LT-z2yQeMUq9yF_3FuzvOT4a9NYrlwZnTNk0XZNHBHMP5AzEp0BTfOYa29cG6MslZ6Q4xjKiQ8j72xzhe5S0C7QYBzmFHya0MPCEFC8VPqVunYtqvkptlzDHTHJ0BmpPQy7QD3nKoQ6-7Gij_TFhU6iGJwFDQNGqwBzOfks39MM5qTO3ApT3vonaIX_Eekr15epGVIBNw7j1-jmMswYWeKqA_RPHJDN9IreXf0yC60KODPa5ihxYjCk5aO3Hen46VHh_5pCQDpjaY2LSa23Dm2WyRRXkLgEGDhUJOxz941TmKeGPjQZAiC6QGeHHpcqgIFETMzuL98OLtNMHuQxoO0jfSId2dEYiOPGMXdLn7g4BYN37-z63upenY4dgG9vu6yhpGEEnVFwJZmU-YyTnnolflBnx24Kgh6F8I7VaW1Oa0KiYF9DMYvxKVlCl66q9_Xy0)