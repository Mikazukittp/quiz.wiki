#API

##Event
###properties
|property|type|description|default|
|--------|----|-----------|-------|
|number  |int |number of event |required|
|name|string|event name|null|
|course_id|int|course_id of event|null|

###APIs
####(get) /api/event/number/:number
get event object specified its number

**return** _Event_ question

####(get) /api/question/number/:number/name
get name of event specified by number

**return** _String_ event name

####(post) /api/question/number/:number/name
set name to event specified by number

**param** _String_ name: name

####(post) /api/question/number/:number/course_id/:course_id
set course_id to event specified by number

**param** _Integer_ course_id: course_id

##Question
###properties
|property|type|description|default|
|--------|----|-----------|-------|
|number  |int |number of questions |required|
|sentence|string|question sentence|null|
|point|int|points of questions|null|

###APIs
####(get) /api/question/number/:number
get question object specified its number

**return** _Question_ question


####(get) /api/question/number/:number/sentence
get question sentence of question specified by number

**return** _String_ question sentence


####(post) /api/question/number/:number/sentence
set question sentence to question specified by number

**param** _String_ sentence: sentence 


####(get) /api/question/number/:number/point/
get points to question specified by number

**return** _Integer_ points

####(post) /api/question/number/:number/point/
set points to question specified by number

**param** _Integer_ points: points 

