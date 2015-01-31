#API

↓こんな感じで 英語はテキトー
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


####(post) /api/question/number/:number/point/
get points to question specified by number

**return** _Integer_ points

####(post) /api/question/number/:number/point/:point
set points to question specified by number

**param** _Integer_ points: points 

