Build an app that is allows users to build and track workouts. The app will also allow users see their past performances and one rep max for exercises.

### Possible Name - AwakenFit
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
```plantuml
class User {
	String username
	String firstname
	String lastname
	String password
	String email
}
class FitnessUser {
	User user
	String activation_code
	Datetime activation_datetime
}
class Movement {
	String name
	String description
	Enum primary_muscle_group
	Enum secondary_muscle_group
	Enum equipment_type
	Enum exercise_type
}
class Exercise {
	Movement movement
	Int intensity
	String notes
}
class Set {
	Exercise exercise
	Workout workout
	Enum set_type
	Int duration
	Int reps
	Int weight
	Int sequence_number
}
class Workout {
	User user
	Datetime start_time
	Datetime end_time
	Boolean template
	String notes
}
class WorkoutPlan {
	User user
}
class WorkoutPlanBlock {
	Enum format
	Int ordering
}
class WorkoutPlanDay {
	Int ordering
	WorkoutPlanBlock block
	Workout workout
}

note bottom of User : User is the default\n Django user model

Workout "many" --* "1" User : references
Set "many" --* "1" Workout : references
Set "many" --* "1" Exercise : references
Exercise "many" --* "1" Movement : references
FitnessUser "1" --> "1" User
WorkoutPlan "many" --* "1" User
WorkoutPlanBlock "many" --* "1" WorkoutPlan
WorkoutPlanDay "many" --* "many" WorkoutPlanBlock
Workout "1" --* "many" WorkoutPlanDay
```