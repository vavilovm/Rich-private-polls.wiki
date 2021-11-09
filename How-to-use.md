# How to use
You can use our polls by creating a poll object.

Each object provide you two methods: one to add new vote like:
```kotlin
val rankedPoll = RankedPoll("true", "false", "not stated")
rankedPoll.addVote(listOf(2, 0, 1))

val probabilityPoll = ProbabilityPoll("at 8 o'clock", "at 10 o'clock")
probabilityPoll.addVoteForFirst(0.5)
```
and one to choose winner:
```kotlin
rankedPoll.winner() //returns "not stated"

probabilityPoll.winner() //returns null
```

More about different types of polls you can get from our README file.