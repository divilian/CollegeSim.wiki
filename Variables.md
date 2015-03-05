# Independent variables

## Numerical levers to set and leave alone
* INIT_NUM_PEOPLE
* NUM_FRESHMEN_ENROLLING_PER_YEAR
* INIT_NUM_GROUPS
* NUM_NEW_GROUPS_PER_YEAR
* NUM_TO_MEET_POP
* NUM_TO_MEET_GROUP
* CONST_WEIGHT
* INDEP_WEIGHT
* DEP_WEIGHT
* FRIENDSHIP_COEFFICIENT, FRIENDSHIP_INTERCEPT
* Groups:
    * RECRUITMENT_REQUIRED
    * LIKELIHOOD_OF_RANDOMLY_LEAVING_GROUP
    * NUM_PEOPLE_TO_RECRUIT
    * MINIMUM_GROUP_SIZE
    * MINIMUM_START_GROUP_SIZE, MAXIMUM_START_GROUP_SIZE
* "Dropout rate"; the likelihood that an alienated student will drop out
   (a function of alienation). (will probably set to 0 for WSC)
    * DROPOUT_RATE _(set to 0 for no dropouts)_
    * DROPOUT_INTERCEPT _(set to 0 for no dropouts)_
* "Decay rate"; the speed at which agents abandon older friendships that have
   not been tickled in a while. If set to 0, we have permanent friendships.
   (will probably set to 0 for WSC.)
    * (morgan?)


## Numerical levers to vary to see their effect
1. "Racial makeup": how rare minorities are at the school.
    * Person.PROBABILITY_WHITE
1. "Race weight": the relative importance of race in determining perceived
   similarity, measured in "equivalent number of attributes."
    * Person.RACE_WEIGHT
1. "Drift rate"; _i.e._, the aggressiveness with which personality traits will
   be influenced by friends (and groups?). If set to 0, we have static
   personalities.
    * Stephen: Rate is 0 (we don't allow drift) or "some value" based on randomness and LIKELIHOOD_OF_RANDOMLY_CHANGING_ATTRIBUTE. If we decide by these two things that we will indeed have drift, then the rate is determine by a constant (currently 1/5 in one case and 1/52 - possibly a typo - in the other) multiplied by the LIKELIHOOD variable mentioned above, and then multiplied by the difference between the individual's attribute and the mean value for the attribute in that group.


## Policies (alternate code paths to include/exclude)
1. "Orientation groups": when turned on, all incoming freshmen are made
   mandatory members of a mixed-race group.
1. "Biracial freshman dorm rooms": when turned on, all incoming freshmen
   minorities are paired with an initial white friend.
3. _(How to implement: Ongoing condition: Mandating regular contact with a specific integrated group ?)_
4. _(How to implement: Ongoing condition: Regularly forcing encounters with different-race individuals ?)_

----

# Dependent variables
1. Degree of segregation:
    1. Index of dissimilarity (counted among groups? if this applies)
    1. Interracial relationships vs. homogeneous relationships
