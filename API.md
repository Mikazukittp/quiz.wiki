#API

##User
###properties
|property|type|description|default|
|--------|----|-----------|-------|
|id  |int |number of user |required|
|name|string|user name|null|
|email|string|user email|null|
|password|string|encrypted password|null|

###APIs
####(get) /api/event/number/:number
get event object specified its number

**return** _Event_ question

####(get) /api/user/number/:number/name
get name of user specified by number

**return** _String_ user name

####(post) /api/user/number/:number/name
set name to user specified by number

**param** _String_ name: name

####(get) /api/user/number/:number/email
get email of user specified by number

**return** _String_ user email

####(post) /api/user/number/:number/email
set email to event specified by number

**param** _string_ email: email

####(post) /api/user/number/:number/password
set password to event specified by number

**param** _string_ password: encrypted_password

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

####(get) /api/question/number/:number/answer/
get answer numbers for question specified by number

**param** _Integer Array_ answer_number 

## Answer
### properties
|property|type|description|default|
|--------|----|-----------|-------|
|number|int |number of answer |required|
|question_number|int|number of corresponding question|required|
|sentence|string|answer sentence|null|
|flag|boolean|correct = TRUE, wrong = FALSE|null|
|number|integer|answer number|null|

###APIs
####(get) /api/answer/number/:number
get answer object specified by its number

**return** _Answer_ answer


####(get) /api/answer/number/:number/sentence
get answer sentence of question specified by number

**return** _String_ answer sentence


####(post) /api/answer/number/:number/sentence
set answer sentence to answer specified by number

**param** _String_ sentence: sentence 

####(get) /api/answer/number/:number/number
get answer sentence of question specified by number

**return** _String_ answer number


####(post) /api/answer/number/:number/number
set answer sentence to answer specified by number

**param** _String_ number: number