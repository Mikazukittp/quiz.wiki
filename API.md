#API

##User
###properties
| property |  type  |    description     | default |
|----------|--------|--------------------|---------|
| id       | int    | number of user     | i++     |
| name     | string | user name          | null    |
| email    | string | user email         | null    |
| password | string | encrypted password | null    |

###APIs
####(get) /api/user/:id
get user specified by its id

**return** _User_ user

####(post) /api/user/
set name and email to a new user

**params** _String_ name, _String_ email

####(put) /api/user/:id
update name and email of user specified by its id

**return** _String_ user email

####(delete) /api/user/:id
delete user specified by its id

**return** NULL

####(get) /api/user/:id/events
get events of user specified by its id

**return** _Event Array_ events

#### (post) /api/user/login
check email and password, and verify

**params** _String_ email, _String_ password  
**return** _Boolean_ log\_in\_flag

####(put) /api/user/:id/password
change user's password a new one after verifying the old one

**params** _String_ password  
**return** _Boolean_ changed\_flag



## Events
###properties
|     property    |   type  |              description              | default |
|-----------------|---------|---------------------------------------|---------|
| id              | int     | event id                              | i++     |
| name            | string  | event name                            | null    |
| admin\_user\_id | integer | foreign key of admin user table       | null    |
| event_date      | date    | date event will be held               | null    |
| limit_date      | date    | limit date admin user can use service | null    |
| course_id       | integer | foreign key of course table           | null    |
| time_limit      | integer | limit time for answer                 | 60      |
| url             | string  | url answerer access                   | null    |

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
| property |  type  |     description     | default  |
|----------|--------|---------------------|----------|
| number   | int    | number of questions | required |
| sentence | string | question sentence   | null     |
| point    | int    | points of questions | null     |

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
|     property    |   type  |           description            | default  |
|-----------------|---------|----------------------------------|----------|
| number          | int     | number of answer                 | required |
| question_number | int     | number of corresponding question | required |
| sentence        | string  | answer sentence                  | null     |
| flag            | boolean | correct = TRUE, wrong = FALSE    | null     |
| number          | integer | answer number                    | null     |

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